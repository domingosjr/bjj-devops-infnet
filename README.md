# Guia Kubernetes — Laboratório Infnet (Docker + K8s + Prometheus + Grafana + GitHub Actions)

Este repositório é um **roteiro didático** para entregar o exercício que pede: imagem Docker publicada, cluster Kubernetes com Deployment, NodePort na aplicação, probes, stack de métricas (Prometheus + Grafana), Grafana acessível externamente, pipeline de CI/CD e stress test com captura de tela do dashboard. Os manifests em `k8s/` estão **simplificados para uso acadêmico** (por exemplo **2 réplicas** e Prometheus com **emptyDir** em vez de PVC, para subir mesmo sem StorageClass).

**Sem banco de dados:** o exemplo no manifest usa a imagem **`oliveirarenan1/guia-infnet`** (app na porta **3000**). Para usar **sua** imagem, publique no Docker Hub e altere o campo `image` no `Deployment` `guia-app` em `k8s/deployment.yaml` (mantenha `containerPort`, `port` do Service e probes coerentes com a app).

**Subir tudo do zero:** siga a seção **Passo a passo: executar os YAMLs** abaixo; detalhes extras (Minikube, kind, troubleshooting) estão na **seção 4**.

---

## Passo a passo: executar os YAMLs e subir aplicação, Prometheus e Grafana

Este roteiro é a ordem **mínima** para ter a **aplicação**, o **Prometheus** e o **Grafana** no namespace **`default`**.

### O que cada arquivo faz

| Arquivo | O que sobe no cluster |
|---------|------------------------|
| **`k8s/deployment.yaml`** | **Aplicação** (`Deployment` + `Service` NodePort `guia-app`), **Grafana** (`Deployment` + `Service` NodePort), ConfigMaps do Grafana (datasource Prometheus + dashboard JSON). |
| **`k8s/prometheus.yaml`** | **Prometheus** (`ConfigMap` com `prometheus.yml`, `Deployment`, `Service` ClusterIP na porta 9090). |

O Grafana precisa do **Service** `prometheus` para enxergar a URL `http://prometheus:9090`. Por isso o Prometheus deve existir **depois** de aplicar o primeiro arquivo (ou, no mínimo, antes de você abrir o Grafana e esperar dados). A ordem abaixo aplica o Prometheus logo em seguida e evita esse problema.

### Passo 1 — Pré-requisitos

- Cluster Kubernetes acessível pelo `kubectl` (ex.: [Minikube](https://minikube.sigs.k8s.io/) ou outro).
- `kubectl` instalado e contexto apontando para o cluster (`kubectl cluster-info`).
- Opcional: [Docker](https://docs.docker.com/get-docker/) se for buildar/pushar sua própria imagem.

Confira: `kubectl version --client` e `kubectl get nodes`.

### Passo 2 — Iniciar o cluster (exemplo Minikube)

```bash
minikube start --driver=docker
kubectl get nodes
```

*(Outras opções: kind, Docker Desktop Kubernetes, nuvem — veja a seção 4.)*

### Passo 3 — Entrar na pasta do repositório

```bash
cd /caminho/para/guia-kubernetes-infnet
```

Confirme que existem `k8s/deployment.yaml` e `k8s/prometheus.yaml`.

### Passo 4 — Aplicar os manifests (ordem)

**Opção recomendada — script** (aplica os dois arquivos e espera os Deployments ficarem prontos):

```bash
chmod +x scripts/apply-all.sh   # só na primeira vez
./scripts/apply-all.sh
```

**Opção manual — mesma ordem:**

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/prometheus.yaml
kubectl rollout status deployment/guia-app -n default --timeout=180s
kubectl rollout status deployment/prometheus -n default --timeout=180s
kubectl rollout status deployment/grafana -n default --timeout=180s
```

**O que o `kubectl apply` faz:** envia os objetos do YAML para a API do Kubernetes; o control plane cria/atualiza Deployments, Services e ConfigMaps. O **rollout** só termina quando os Pods novos passam nos readiness probes (app e Grafana prontos para tráfego).

### Passo 5 — Conferir se app, Grafana e Prometheus subiram

```bash
kubectl get pods -n default
kubectl get svc -n default
```

Você deve ver algo equivalente a:

- Pods `guia-app-…` em **Running** (um por réplica).
- Pod `grafana-…` em **Running**.
- Pod `prometheus-…` em **Running**.
- Services: `guia-app` e `grafana` com **NodePort**; `prometheus` como **ClusterIP** (porta 9090 só dentro do cluster).

**Descobrir a porta no nó (NodePort):** os Services **não** fixam mais `nodePort` no YAML (assim não há erro *provided port is already allocated* se 30080/30300 já estiverem ocupados). Rode `kubectl get svc -n default` e veja a coluna **PORT(S)** — algo como `3000:3xxxx/TCP`: o segundo número (`3xxxx`) é o NodePort no host.

Se algum Pod não estiver `Running`: `kubectl describe pod -n default <nome-do-pod>` e `kubectl logs -n default deployment/<nome>`.

### Passo 6 — Abrir a **aplicação**

A app escuta na **3000** no container; o Service também usa a porta **3000**. No **nó**, o Kubernetes publica um **NodePort** automático (faixa 30000–32767).

- **Minikube (recomendado):** `minikube service guia-app -n default --url` — imprime a URL correta com a porta já alocada.
- **Manual:** `NODEPORT=$(kubectl get svc guia-app -n default -o jsonpath='{.spec.ports[0].nodePort}')` e abra `http://$(minikube ip):$NODEPORT` (ou IP do nó em outro cluster).
- **Docker Desktop:** muitas vezes `http://localhost:<NODEPORT>` com o `<NodePort>` lido em `kubectl get svc`.
- **Sem depender do NodePort:** `kubectl port-forward -n default svc/guia-app 3000:3000` → `http://localhost:3000`

Teste rápido:

```bash
N=$(kubectl get svc guia-app -n default -o jsonpath='{.spec.ports[0].nodePort}')
curl -sS -o /dev/null -w "%{http_code}\n" "http://$(minikube ip):${N}/"
```

Esperado **200**.

### Passo 7 — Abrir o **Grafana**

- **Minikube:** `minikube service grafana -n default --url` (usa o NodePort alocado automaticamente).
- **Manual:** mesmo padrão do Passo 6 com o Service `grafana` e `kubectl get svc grafana -n default`.

**Login:** usuário `admin`, senha `admin123` (definidos no manifest; troque em produção).

Depois do login: menu **Dashboards** → pasta **Infnet** → **Guia Infnet - Prometheus (lab)**. O painel **Prometheus UP** deve indicar que o datasource está respondendo.

### Passo 8 — (Opcional) Abrir o **Prometheus** na sua máquina

O Prometheus **não** tem NodePort. Para a UI em `localhost`:

```bash
kubectl port-forward -n default svc/prometheus 9090:9090
```

Abra `http://localhost:9090` → **Status** → **Targets**: deve aparecer o job **prometheus** como UP (o servidor coletando ele mesmo).

### Resumo dos comandos (copiar e colar)

```bash
minikube start
cd /caminho/para/guia-kubernetes-infnet
./scripts/apply-all.sh
minikube service guia-app -n default --url
minikube service grafana -n default --url
# opcional: kubectl port-forward -n default svc/prometheus 9090:9090
```

Para **limpar** só os recursos deste laboratório (sem apagar o namespace `default`), use a seção **Comandos para limpar** mais abaixo.

---

## Guia dos manifests Kubernetes (`k8s/`)

As instruções de uso dos YAMLs estão **neste README**. Os arquivos em `k8s/` trazem comentários curtos por recurso; o passo a passo completo (Minikube, testes, URLs) está na **seção 4**.

### O que é cada arquivo

**`k8s/deployment.yaml`** — aplicação + Grafana no namespace **`default`**:

| Recurso | Descrição |
|---------|-----------|
| `Deployment` `guia-app` | 4 réplicas, imagem `oliveirarenan1/guia-infnet`, porta **3000** no container, probes HTTP em `/` |
| `Service` `guia-app` | Porta **3000**; **NodePort** alocado pelo cluster (evita conflito com outras apps no mesmo nó) |
| `ConfigMap` `grafana-datasources` | Prometheus como fonte de dados |
| `ConfigMap` `grafana-dashboard-provider` | Pasta **Infnet** no Grafana |
| `ConfigMap` `grafana-dashboard-json` | Dashboard com métricas do próprio Prometheus (lab) |
| `Deployment` + `Service` `grafana` | **NodePort** automático; login `admin` / `admin123` |

**`k8s/prometheus.yaml`** — métricas (somente ClusterIP, sem NodePort):

| Recurso | Descrição |
|---------|-----------|
| `emptyDir` no Prometheus | Dados do TSDB só na vida do Pod (simples para laboratório) |
| `ConfigMap` `prometheus-config` | `prometheus.yml` (apenas scrape do próprio Prometheus) |
| `Deployment` + `Service` `prometheus` | API em **9090** (só dentro do cluster) |

### Comandos para subir

Ordem recomendada: `deployment.yaml` (app + Grafana) e em seguida `prometheus.yaml` (o namespace **`default`** já existe em todo cluster).

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/prometheus.yaml
```

Ou, na raiz do projeto:

```bash
./scripts/apply-all.sh
```

### Comandos para limpar

Não apague o namespace **`default`**. Remova só os objetos deste laboratório:

```bash
kubectl delete deployment guia-app grafana prometheus -n default
kubectl delete service guia-app grafana prometheus -n default
kubectl delete configmap grafana-datasources grafana-dashboard-provider grafana-dashboard-json prometheus-config -n default
```

Se você usou uma versão antiga do guia com RBAC do Prometheus: `kubectl delete clusterrole,clusterrolebinding prometheus-guia-infnet`

Se ainda existir o namespace dedicado **`guia-infnet`** de um deploy antigo: `kubectl delete namespace guia-infnet`

### Resumo de portas

| Serviço | Tipo | Como acessar |
|---------|------|----------------|
| `guia-app` | NodePort | Porta no nó: veja `kubectl get svc guia-app -n default` (coluna PORT(S), segundo número) ou `minikube service guia-app -n default --url` |
| `grafana` | NodePort | Idem com o Service `grafana` ou `minikube service grafana -n default --url` |
| `prometheus` | ClusterIP | Só dentro do cluster; no PC use `kubectl port-forward -n default svc/prometheus 9090:9090` |

Para **fixar** portas no nó (ex.: enunciado pede 30080), adicione `nodePort: 30080` no Service e garanta que a porta esteja livre (`kubectl get svc -A | grep 30080`).

---

## 1. O que cada pasta faz

| Caminho | Função |
|--------|--------|
| `k8s/deployment.yaml` | App (NodePort), Grafana (dashboards + NodePort) no `default` |
| `k8s/prometheus.yaml` | Prometheus: ConfigMap, Deployment, Service (ClusterIP), emptyDir (sem RBAC nem cAdvisor) |
| `app/` | Exemplos opcionais para adicionar `/metrics` (Prometheus) à aplicação |
| `scripts/apply-all.sh` | Aplica os dois YAMLs na ordem e aguarda rollouts |
| `scripts/stress-test.sh` | Gera carga na API para “mexer” no Grafana |
| `.github/workflows/kubernetes-deploy.yml` | Pipeline de entrega (GitHub Actions) |

Resumo dos recursos: veja a seção **Guia dos manifests Kubernetes** acima. Os YAMLs ainda têm **comentários curtos** em cada bloco.

---

## 2. Checklist do enunciado (marque ao entregar)

- [ ] Imagem personalizada publicada no Docker Hub (`docker push`).
- [ ] **Deployment** com réplicas suficientes (o guia usa **2** por simplicidade; aumente para **4** se o enunciado exigir).
- [ ] Aplicação exposta com **NodePort** (porta no nó alocada automaticamente; use `kubectl get svc` ou `minikube service`).
- [ ] (Se o enunciado exigir BD/cache) incluir Pod + **ClusterIP** para Postgres ou Redis — *neste guia a app é stateless, sem esses recursos.*
- [ ] **Readiness** e **Liveness** na aplicação (mesmo arquivo).
- [ ] **Prometheus** + **Grafana**; Grafana em **NodePort** (porta dinâmica neste guia); Prometheus **ClusterIP**.
- [ ] **Persistência do Prometheus:** no guia simplificado usa-se **emptyDir**; para entrega com **PVC**, volte a declarar um `PersistentVolumeClaim` e monte-o no Deployment do Prometheus.
- [ ] Dashboards no Grafana (aqui: métricas **internas do Prometheus**; para **CPU/memória dos pods** seria preciso cAdvisor/kubelet ou `/metrics` na app).
- [ ] **Pipeline** (GitHub Actions: `.github/workflows/kubernetes-deploy.yml` ou GitLab CI, etc.).
- [ ] **Stress test** + **print** do Grafana antes/depois.

---

## 3. Pré-requisitos

- Docker (build/push da imagem, se for o caso).
- `kubectl` configurado para o seu cluster (Minikube, kind, EKS, GKE, k3s, etc.).
- **StorageClass** só é necessário se você adicionar de volta um **PVC** ao Prometheus; com **emptyDir** do guia atual, não precisa de volume dinâmico.

---

## 4. Instruções detalhadas para subir a aplicação

Esta seção aprofunda **Minikube**, **kind**, URLs e depuração. O **roteiro linear** (do zero até app + Grafana + Prometheus) está na seção **Passo a passo: executar os YAMLs** no início do README.

O objetivo é ter **Pods em Running**, a **app** e o **Grafana** acessíveis via **NodePort** (portas no nó listadas em `kubectl get svc -n default`).

### 4.1 Fluxo resumido

1. Ter `kubectl` + cluster Kubernetes (ex.: Minikube) funcionando.  
2. Aplicar `k8s/deployment.yaml` (app + Grafana no `default`).  
3. Aplicar `k8s/prometheus.yaml` (Prometheus no `default`).  
4. Conferir Pods e Services (`kubectl get pods,svc -n default`).  
5. Abrir a app, o Grafana e, se quiser, o Prometheus via port-forward.

### 4.2 Conferir ferramentas no terminal

```bash
docker --version
kubectl version --client
```

Se usar **Minikube**:

```bash
minikube version
```

Todos os comandos abaixo assumem que o `kubectl` já aponta para o cluster certo (`kubectl config current-context`).

### 4.3 Subir o cluster com Minikube (recomendado para estudo)

```bash
minikube start
```

Aguarde o cluster ficar pronto. Verifique:

```bash
minikube status
kubectl get nodes
```

*(Opcional)* Painel web do Kubernetes:

```bash
minikube dashboard
```

### 4.4 Alternativa: kind

Se você usa [kind](https://kind.sigs.k8s.io/):

```bash
kind create cluster --name guia
kubectl cluster-info --context kind-guia
```

Crie o cluster **antes** de aplicar os YAMLs. Em kind, o acesso a NodePort costuma exigir `kubectl port-forward` ou mapeamento extra; para aulas, Minikube costuma ser mais simples.

### 4.5 Entrar na pasta do projeto

```bash
cd /caminho/para/guia-kubernetes-infnet
```

Confirme que existem `k8s/deployment.yaml` e `k8s/prometheus.yaml`.

### 4.6 Aplicar os manifests (ordem obrigatória)

Equivale ao **Passo 4** da seção **Passo a passo** no topo do README. Todos os recursos ficam no namespace **`default`**.

**Opção A — script (recomendado):**

```bash
chmod +x scripts/apply-all.sh scripts/stress-test.sh   # só na primeira vez
./scripts/apply-all.sh
```

**Opção B — comandos manuais:**

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/prometheus.yaml
kubectl rollout status deployment/guia-app -n default --timeout=180s
kubectl rollout status deployment/prometheus -n default --timeout=180s
kubectl rollout status deployment/grafana -n default --timeout=180s
```

Se aparecer *namespace not found*, ajuste o contexto: `kubectl config set-context --current --namespace=default` ou use `-n default` em todos os comandos.

### 4.7 Verificar se tudo subiu

```bash
kubectl get pods -n default
kubectl get svc -n default
```

**Esperado (exemplo):**

- Dois Pods `guia-app-…` (ou mais, se aumentar `replicas`) com `Running` e `READY 1/1`.  
- Um Pod `prometheus-…` e um `grafana-…` em `Running`.  
- Services `guia-app` (NodePort), `grafana` (NodePort), `prometheus` (ClusterIP).

Se algum Pod não for `Running`:

```bash
kubectl describe pod -n default <nome-do-pod>
kubectl logs -n default deployment/guia-app --tail=50
```

**ImagePullBackOff:** o cluster não conseguiu baixar a imagem (rede ou nome da imagem errado). Confira o campo `image` no `Deployment` `guia-app` em `k8s/deployment.yaml`.

### 4.8 Persistência do Prometheus

Nesta versão do guia **não há PVC**: o TSDB usa **emptyDir** (dados somem se o Pod for recriado). Se você configurar um **PVC** e ele ficar `Pending`, use `kubectl describe pvc -n default` e ajuste `storageClassName` conforme `kubectl get storageclass`.

### 4.9 Abrir a aplicação (NodePort dinâmico)

A app escuta na **porta 3000** no container; o Service usa a porta **3000** internamente. O **NodePort no nó** é atribuído pelo cluster (30000–32767), salvo se você fixar `nodePort` no YAML.

**Minikube** (recomendado — descobre a URL sozinho):

```bash
minikube service guia-app -n default --url
```

**Teste com curl:**

```bash
N=$(kubectl get svc guia-app -n default -o jsonpath='{.spec.ports[0].nodePort}')
curl -sS -o /dev/null -w "%{http_code}\n" "http://$(minikube ip):${N}/"
```

**Docker Desktop:** em geral `http://localhost:<NodePort>` com o número da coluna PORT(S).

**Port-forward fixo na 3000 do PC:** `kubectl port-forward -n default svc/guia-app 3000:3000`

### 4.10 Abrir o Grafana (NodePort dinâmico)

```bash
minikube service grafana -n default --url
```

Ou monte `http://<IP-do-nó>:<nodePort>` lendo `<nodePort>` em `kubectl get svc grafana -n default`.

- **Usuário:** `admin`  
- **Senha:** `admin123` (troque em ambiente real; no manifest está em `GF_SECURITY_ADMIN_PASSWORD`).

Depois do login: **Dashboards** → pasta **Infnet** → **Guia Infnet - Prometheus (lab)**. O painel **Prometheus UP** deve ser **1**; em **Status → Targets** no Prometheus (port-forward) há só o target **prometheus**.

### 4.11 (Opcional) Interface do Prometheus

O Prometheus não usa NodePort. Para depurar targets localmente:

```bash
kubectl port-forward -n default svc/prometheus 9090:9090
```

Abra `http://localhost:9090` → menu **Status** → **Targets**.

### 4.12 Próximo passo (entrega / relatório)

Com a app e o Grafana abertos, rode o **stress test** (seção **9** abaixo) e capture telas do dashboard antes e depois da carga.

---

## 5. Publicar a imagem no Docker Hub

```bash
docker login
# Exemplo: sua aplicação stateless (sem banco)
docker build -t SEU_USUARIO/minha-app:latest -f Dockerfile .
docker push SEU_USUARIO/minha-app:latest
```

No manifest, altere o campo `image` do `Deployment` `guia-app` em `k8s/deployment.yaml` e mantenha **`containerPort` e `port` do Service em 3000** se a app escutar nessa porta.

---

## 6. Acessos (NodePort) — referência rápida

*(Como obter a URL no seu ambiente: veja a **seção 4.9** e **4.10**.)*

Após `kubectl get svc -n default`:

| Serviço | Tipo | Porta NodePort (padrão) | Uso |
|---------|------|-------------------------|-----|
| `guia-app` | NodePort | Service **3000**; NodePort no nó via `kubectl get svc` ou `minikube service guia-app -n default --url` |
| `grafana` | NodePort | NodePort via `kubectl get svc` ou `minikube service grafana -n default --url` |

**Minikube:**

```bash
minikube service guia-app -n default --url
minikube service grafana -n default --url
```

O **Prometheus** não tem NodePort de propósito: enunciado pede que **apenas o Grafana** fique acessível externamente *entre os componentes de monitoramento*. Para depuração, use port-forward:

```bash
kubectl port-forward -n default svc/prometheus 9090:9090
```

---

## 7. Grafana — onde está o dashboard

1. Acesse Grafana (URL com `minikube service grafana -n default --url` ou IP do nó + NodePort de `kubectl get svc`).
2. Login: `admin` / `admin123`.
3. Menu **Dashboards** → pasta **Infnet** → **Guia Infnet - Prometheus (lab)**.

O stack **não usa cAdvisor**: o Prometheus só coleta **ele mesmo** (`localhost:9090`). O Grafana mostra TSDB, scrapes, memória do processo, etc. **Não** há gráficos automáticos de CPU/memória **por pod** sem cAdvisor/kubelet ou métricas na aplicação.

### Opcional: métricas da aplicação (`/metrics`)

Veja `app/server-metrics-snippet.js` e `app/Dockerfile.metrics`. Para scrape dos pods, acrescente um `scrape_config` (por exemplo `kubernetes_sd_configs` com RBAC, ou `static_configs` com `kubectl port-forward` em laboratório) e anotações com a **porta do container** (ex.: `3000`).

---

## 8. Editar o dashboard do Grafana

O JSON fica no `ConfigMap` `grafana-dashboard-json` (chave `guia-infnet.json`) dentro de `k8s/deployment.yaml`. Edite o bloco, depois:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl rollout restart deployment/grafana -n default
```

(Alterações só no Prometheus: edite `k8s/prometheus.yaml` e `kubectl apply -f k8s/prometheus.yaml`.)

---

## 9. Stress test e captura de tela (entrega)

1. Abra o dashboard no Grafana e deixe visível (intervalo **Last 30 minutes**).
2. Em outro terminal, rode (ajuste a URL):

```bash
./scripts/stress-test.sh "$(minikube service guia-app -n default --url | head -1)"
```

3. Tire **prints** adequados ao roteiro (com este stack, o dashboard mostra sobretudo o **Prometheus**; o stress na app **não** aparece como CPU por pod sem cAdvisor/`/metrics`).

Se tiver **hey** instalado, o script também dispara requisições paralelas mais agressivas.

---

## 10. GitHub Actions (pipeline de entrega)

O workflow **Deploy Kubernetes (default namespace)** roda em **push** para `main` ou `master` e também manualmente (**Actions** → workflow → **Run workflow**).

### Configurar o secret `KUBE_CONFIG`

1. No computador onde você já acessa o cluster: copie o conteúdo de `~/.kube/config` (o arquivo inteiro em texto).
2. No GitHub: **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.
3. Nome: `KUBE_CONFIG`, valor: cole o YAML do kubeconfig.

**Atenção didática:** esse arquivo costuma apontar para clusters locais (Minikube) ou expor certificados. Para entrega acadêmica costuma-se usar cluster na nuvem ou um kubeconfig de serviço com permissão mínima. Nunca commite o kubeconfig no repositório.

O workflow instala `kubectl`, aplica `k8s/deployment.yaml` e `k8s/prometheus.yaml`, e executa `kubectl rollout status` nos três Deployments.

### Build Docker no Actions (opcional)

No final de `.github/workflows/kubernetes-deploy.yml` há um job comentado **build-push-image**. Descomente e ajuste `context`/`file` para o diretório onde está o `Dockerfile` da sua app; crie os secrets `DOCKERHUB_USERNAME` e `DOCKERHUB_TOKEN`.

Alternativas aceitas pelo enunciado: **Jenkins**, **GitLab CI**, **Tekton**, etc., desde que reproduzam os dois `kubectl apply` acima.

---

## 11. Problemas comuns

| Sintoma | O que verificar |
|---------|-----------------|
| PVC `Pending` | Só se você usar PVC de novo: `kubectl describe pvc -n default`; definir `storageClassName` |
| App `CrashLoopBackOff` | `kubectl logs -l app=guia-app -n default`; probes e porta batem com a imagem? |
| Objetos antigos (Postgres) | Se já existia a versão com BD: remova Pod/Service `postgres` e Secret `app-db-credentials` no namespace em uso, ou recrie o cluster de laboratório. |
| Grafana sem dados | Datasource aponta para `prometheus:9090`? Target **prometheus** UP? (port-forward 9090) |
| Quero CPU/mem por pod | Reintroduza scrape de cAdvisor/kubelet ou instrumente a app com `/metrics` |

---

## 12. Limpar o laboratório

Use os mesmos comandos da seção **Comandos para limpar** (Deployments, Services e ConfigMaps no `default`). Não delete o namespace `default`.

---

Bons estudos — use os comentários nos YAMLs como roteiro de aula e adapte portas, senhas e imagens ao seu ambiente.
