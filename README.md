# Lab local: migracao de PVC com GitOps (ArgoCD) em Kubernetes

Este laboratorio simula um caso real de producao: trocar um PVC de Jenkins para outro menor, sem downtime longo e com rollback via GitOps.

## Objetivo

- Cenário inicial: Deployment usa PVC antigo de 5Gi.
- Problema: volume superdimensionado e Kubernetes nao suporta shrink de PVC.
- Solucao: criar PVC menor (1Gi), copiar dados com pod temporario, trocar Deployment via commit GitOps, validar, e manter rollback simples.

## 1) Pre-requisitos no Mac

### Ferramentas

- Docker Desktop ativo
- kind
- kubectl
- helm
- argocd CLI
- git

### Instalacao (Homebrew)

```bash
brew update
brew install kind kubectl helm argocd git
```

### Validacao

```bash
docker version
kind version
kubectl version --client
helm version
argocd version --client
git --version
```

## 2) Criar cluster local (kind)

### Criar cluster

```bash
cat <<'EOF' > kind-lab.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: pvc-lab
nodes:
  - role: control-plane
  - role: worker
EOF

kind create cluster --config kind-lab.yaml
kubectl cluster-info --context kind-pvc-lab
kubectl get nodes -o wide
```

### Garantir StorageClass padrao

Em alguns ambientes, o kind ja traz classe padrao. Valide:

```bash
kubectl get storageclass
kubectl get storageclass standard -o yaml
```

Se nao existir classe padrao, instale local-path-provisioner:

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml
kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
kubectl get storageclass
```

## 3) Instalar ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server
kubectl -n argocd rollout status deploy/argocd-repo-server
kubectl -n argocd rollout status statefulset/argocd-application-controller
```

Se aparecer erro como `The CustomResourceDefinition "applicationsets.argoproj.io" is invalid: metadata.annotations: Too long`, reaplique usando server-side apply:

```bash
kubectl apply --server-side -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml --force-conflicts
```

### Acesso local ao UI/API

```bash
kubectl -n argocd port-forward svc/argocd-server 8081:443
```

Em outro terminal, senha inicial e login:

```bash
ARGOCD_INITIAL_PASSWORD=$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d)
argocd login localhost:8081 --username admin --password "$ARGOCD_INITIAL_PASSWORD" --insecure
argocd account get-user-info
```

## 4) Estrutura do repositorio GitOps

Estrutura recomendada:

```text
pvc-gitops-lab-repo/
  argocd/
    application-jenkins-lab.yaml
  apps/
    jenkins-lab/
      kustomization.yaml
      namespace.yaml
      deployment.yaml
      pvc-old.yaml
      pvc-new.yaml
      service.yaml
  jobs/
    seed-jenkins-data-job.yaml
  migration/
    pvc-copy-pod.yaml
```

## 5) Publicar o repositorio (exemplo)

No diretorio do repo local:

```bash
cd /Users/julia/Backoffice/pvc-gitops-lab-repo
git init
git branch -M main
git add .
git commit -m "lab: estado inicial com PVC antigo 5Gi"
git remote add origin https://github.com/seu-usuario/pvc-gitops-lab-repo.git
git push -u origin main
```

Observacao: se o repo for privado, adicione credencial no ArgoCD antes do sync.

## 6) Criar Application no ArgoCD

Ajuste o campo repoURL em argocd/application-jenkins-lab.yaml para seu repositorio real.

Aplicar Application:

```bash
kubectl apply -f argocd/application-jenkins-lab.yaml
argocd app get jenkins-lab
argocd app sync jenkins-lab
argocd app wait jenkins-lab --health --sync
```

Validacoes:

```bash
kubectl -n jenkins-lab get all
kubectl -n jenkins-lab get pvc
kubectl -n jenkins-lab describe pvc jenkins-home-old
```

Esperado: Deployment jenkins-sim rodando e PVC jenkins-home-old Bound com 5Gi.

## 7) Popular dados simulando Jenkins

Aplicar Job de seed:

```bash
kubectl apply -f jobs/seed-jenkins-data-job.yaml
kubectl -n jenkins-lab wait --for=condition=Complete job/seed-jenkins-data --timeout=180s
kubectl -n jenkins-lab logs job/seed-jenkins-data
```

Validar tamanho real usado:

```bash
POD=$(kubectl -n jenkins-lab get pod -l app=jenkins-sim -o jsonpath='{.items[0].metadata.name}')
kubectl -n jenkins-lab exec "$POD" -- sh -c 'du -sh /var/jenkins_home && find /var/jenkins_home -maxdepth 3 -type f | sort | head -20'
```

## 8) Simular o problema de shrink

Mostrar pedido atual do PVC:

```bash
kubectl -n jenkins-lab get pvc jenkins-home-old -o jsonpath='{.spec.resources.requests.storage}{"\n"}'
```

Tentar reduzir (deve falhar):

```bash
kubectl -n jenkins-lab patch pvc jenkins-home-old --type merge -p '{"spec":{"resources":{"requests":{"storage":"1Gi"}}}}'
```

Motivo tecnico: Kubernetes so permite expansao de PVC (quando a StorageClass suporta), nao permite diminuir tamanho por risco de truncamento e corrupcao.

## 9) Migracao para PVC menor

### 9.1 Criar PVC novo de 1Gi

Edite apps/jenkins-lab/kustomization.yaml e inclua pvc-new.yaml em resources.

Exemplo final:

```yaml
resources:
  - namespace.yaml
  - pvc-old.yaml
  - pvc-new.yaml
  - deployment.yaml
  - service.yaml
```

Commit e push:

```bash
git add apps/jenkins-lab/kustomization.yaml
git commit -m "feat: adicionar PVC novo 1Gi"
git push
```

Sync e validacao:

```bash
argocd app sync jenkins-lab
argocd app wait jenkins-lab --health --sync
kubectl -n jenkins-lab get pvc
```

### 9.2 Congelar escrita da aplicacao

Escalar para zero para evitar escrita durante copia:

```bash
kubectl -n jenkins-lab scale deploy/jenkins-sim --replicas=0
kubectl -n jenkins-lab rollout status deploy/jenkins-sim
```

### 9.3 Copiar dados com pod temporario + rsync

```bash
kubectl apply -f migration/pvc-copy-pod.yaml
kubectl -n jenkins-lab wait --for=condition=Ready pod/pvc-migrator --timeout=180s
kubectl -n jenkins-lab exec pvc-migrator -- rsync -aHAX --numeric-ids --info=progress2 /source/ /target/
```

Validar integridade por contagem e checksum:

```bash
kubectl -n jenkins-lab exec pvc-migrator -- sh -c 'echo SOURCE: && find /source -type f | wc -l && echo TARGET: && find /target -type f | wc -l'
kubectl -n jenkins-lab exec pvc-migrator -- sh -c 'cd /source && find . -type f -exec sha256sum {} \; | sort > /tmp/src.sha'
kubectl -n jenkins-lab exec pvc-migrator -- sh -c 'cd /target && find . -type f -exec sha256sum {} \; | sort > /tmp/dst.sha'
kubectl -n jenkins-lab exec pvc-migrator -- sh -c 'diff -u /tmp/src.sha /tmp/dst.sha || true'
```

Resultado esperado: diff vazio.

## 10) Troca via GitOps para novo PVC

### 10.1 Alterar Deployment para claim novo

No arquivo apps/jenkins-lab/deployment.yaml, altere:

- de: claimName: jenkins-home-old
- para: claimName: jenkins-home-new

Commit e push:

```bash
git add apps/jenkins-lab/deployment.yaml
git commit -m "feat: apontar jenkins-sim para PVC novo"
git push
```

### 10.2 Sync ArgoCD e subir app

```bash
argocd app sync jenkins-lab
argocd app wait jenkins-lab --health --sync
kubectl -n jenkins-lab scale deploy/jenkins-sim --replicas=1
kubectl -n jenkins-lab rollout status deploy/jenkins-sim
```

Validar que usa PVC novo:

```bash
POD=$(kubectl -n jenkins-lab get pod -l app=jenkins-sim -o jsonpath='{.items[0].metadata.name}')
kubectl -n jenkins-lab get pod "$POD" -o jsonpath='{.spec.volumes[?(@.name=="jenkins-home")].persistentVolumeClaim.claimName}{"\n"}'
kubectl -n jenkins-lab exec "$POD" -- sh -c 'du -sh /var/jenkins_home && ls -la /var/jenkins_home/jobs && ls -la /var/jenkins_home/plugins'
```

## 11) Rollback via GitOps

Para rollback controlado, reverta o claimName para jenkins-home-old no deployment e publique.

```bash
# opcao 1: reverter commit
# git revert <hash-do-commit-da-troca>

# opcao 2: editar manualmente e commitar
# claimName: jenkins-home-old

git add apps/jenkins-lab/deployment.yaml
git commit -m "rollback: voltar jenkins-sim para PVC antigo"
git push

argocd app sync jenkins-lab
argocd app wait jenkins-lab --health --sync
kubectl -n jenkins-lab rollout status deploy/jenkins-sim
```

Validar rollback:

```bash
POD=$(kubectl -n jenkins-lab get pod -l app=jenkins-sim -o jsonpath='{.items[0].metadata.name}')
kubectl -n jenkins-lab get pod "$POD" -o jsonpath='{.spec.volumes[?(@.name=="jenkins-home")].persistentVolumeClaim.claimName}{"\n"}'
```

## 12) Cuidados de seguranca (producao-like)

- Sempre congelar escrita antes de copiar dados (scale 0, maintenance mode, ou lock de escrita).
- Rodar rsync com permissao minima possivel e janela de manutencao aprovada.
- Validar integridade com hash, nao apenas com contagem de arquivos.
- Nunca remover PVC antigo imediatamente. Manter periodo de observacao.
- Controlar acesso ao repo GitOps e exigir revisao por pares.
- Para repos privados no ArgoCD, usar Secret/Repository credential com rotacao.
- Evitar credenciais em texto plano nos manifests.

## 13) Erros comuns e como evitar

- StorageClass sem provisionamento dinamico: PVC fica Pending.
- Falta de espaco no novo PVC: rsync falha com No space left on device.
- Copia sem parar aplicacao: risco de inconsistencias.
- Sync parcial no ArgoCD: app OutOfSync por mudanca nao comitada.
- Permissao/ownership diferente no novo volume: ajustar com fsGroup/runAsUser.
- Esquecer rollback testado: somente mudar e nao validar recuperacao.

## 14) Limpeza do lab

```bash
kubectl delete application jenkins-lab -n argocd --ignore-not-found
kubectl delete ns jenkins-lab --ignore-not-found
kubectl delete ns argocd --ignore-not-found
kind delete cluster --name pvc-lab
```
