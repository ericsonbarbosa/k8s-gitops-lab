# k8s-gitops-lab

Repositório **GitOps** central do laboratório Kubernetes, responsável por declarar o estado desejado das aplicações e do Ingress no cluster (`k8s-lab`) utilizando o **Argo CD** no padrão *App of Apps*.

## Arquitetura do Laboratório

O ambiente completo é dividido em três partes integradas:

1. **`k8s-lab` (Infraestrutura):** VMs locais (`master-1` `172.89.0.11`, `worker-1` `172.89.0.21` e `worker-2` `172.89.0.22`) provisionadas com Vagrant + libvirt/KVM, Kubernetes (`kubeadm` v1.33) e Flannel CNI.
2. **`projeto_acessibilidade` (Aplicação Web CAA + CI):** Aplicação web responsiva **VozAtiva — Comunicação Assistiva** (desktop, tablet e celular) com pipeline CI/CD no GitHub Actions ([`.github/workflows/ci.yml`](https://github.com/ericsonbarbosa/projeto_acessibilidade/blob/main/.github/workflows/ci.yml)).
3. **`k8s-gitops-lab` (Este repositório — CD / Estado Desejado):** Manifestos Kubernetes e `Application` do Argo CD sincronizados automaticamente com o cluster.

## Fluxo CI/CD de Ponta a Ponta

```mermaid
flowchart LR
    A["Push na main (projeto_acessibilidade)"] --> B["CI Checks: TruffleHog, ESLint, Node Tests, Hadolint"]
    B --> C["Build Nginx Unprivileged + Trivy Scan + Push Docker Hub (sha-commit / latest)"]
    C --> D["Job update-gitops atualiza manifests/acessibilidade-app.yaml"]
    D --> E["Argo CD detecta commit em k8s-gitops-lab (main)"]
    E --> F["Deploy automático no cluster k8s-lab"]
```

1. **Validações (PR e Push na `main` de `projeto_acessibilidade`):**
   - `commit-lint` *(apenas em PR)*: valida padrão semântico (Conventional Commits).
   - `secret-scan`: varredura de segredos com **TruffleHog**.
   - `code-quality`: lint (**ESLint**) e testes unitários e de acessibilidade (`node --test`).
   - `docker-lint`: validação do `Dockerfile` com **Hadolint**.
2. **Build & Push (apenas em Push na `main`):**
   - Gera a tag imutável `sha-<7-caracteres>`, faz o build da imagem Nginx não-root (`UID 101`), executa scan de CVEs com **Trivy** (`CRITICAL,HIGH` no log) e envia para o Docker Hub.
3. **Atualização GitOps (`update-gitops`):**
   - O workflow faz checkout deste repositório (`k8s-gitops-lab`) usando `GITOPS_REPO_TOKEN`, atualiza o campo `image:` em `manifests/acessibilidade-app.yaml` e realiza `git commit` + `git push`.
4. **Sync no Cluster (Argo CD):**
   - A `Application` raiz (`k8s-gitops-lab`) monitora `manifests/` com `prune: true` e `selfHeal: true`, removendo recursos antigos e aplicando a nova versão automaticamente no cluster.

## Estrutura do Repositório

```text
.
├── bootstrap/
│   └── root-app.yaml                      # Application raiz do Argo CD (aponta para manifests/)
└── manifests/
    ├── traefik-app.yaml                   # Helm chart do Traefik (DaemonSet com hostPort 80/443)
    ├── argocd-config.yaml                 # ConfigMap argocd-cmd-params-cm (server.insecure e rootpath /argocd)
    ├── argocd-ingressroute.yaml           # IngressRoute HTTPS (websecure) para /argocd
    ├── acessibilidade-app.yaml            # Deployment (2 réplicas, Nginx UID 101) e Service de VozAtiva
    ├── acessibilidade-ingressroute.yaml   # Redirect /app -> /app/, StripPrefix e IngressRoutes HTTP/HTTPS
    ├── nginx-demo.yaml                    # Deployment (2 réplicas) e Service ClusterIP do nginx-demo
    └── nginx-ingressroute.yaml            # Middleware strip-nginx e IngressRoute HTTP para /nginx
```

## Rotas Expostas (Traefik)

O Traefik roda como `DaemonSet` nos workers utilizando `hostPort` `80` (`web`) e `443` (`websecure`):

| Path | EntryPoint | Destino | Observação |
| --- | --- | --- | --- |
| `/app/` | `web` (HTTP) e `websecure` (HTTPS) | `acessibilidade-app-svc:80` | **VozAtiva — Comunicação Assistiva** (`/app` redireciona para `/app/`) |
| `/argocd` | `websecure` (HTTPS) | `argocd-server:80` | `tls: {}` para permitir cookie `Secure` |
| `/nginx` | `web` (HTTP) | `nginx-demo-svc:80` | Usa `StripPrefix` (`/nginx`) |
| `/dashboard` e `/api` | `web` (HTTP) | Dashboard do Traefik | Habilitado via Helm `valuesObject` |

## Bootstrap no Cluster

Com o Argo CD instalado no namespace `argocd`, basta aplicar o manifesto raiz:

```bash
kubectl apply -f bootstrap/root-app.yaml
```
