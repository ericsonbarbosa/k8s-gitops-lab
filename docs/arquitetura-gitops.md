# Arquitetura GitOps e Manifestos (`k8s-gitops-lab`)

Este repositório declara o estado desejado do cluster Kubernetes usando o padrão **App of Apps** do **Argo CD**, conectando a infraestrutura (`k8s-lab`) ao código da aplicação (`projeto_acessibilidade`).

---

## 1. Fluxo GitOps de Ponta a Ponta

```mermaid
flowchart LR
    A["Push na main (projeto_acessibilidade)"] --> B["CI Checks + Build Docker + Trivy + Push Docker Hub"]
    B --> C["Job update-gitops atualiza tag em manifests/acessibilidade-app.yaml"]
    C --> D["Argo CD (bootstrap/root-app.yaml) detecta commit na main"]
    D --> E["Sync automático (prune + selfHeal) no cluster k8s-lab"]
```

- O arquivo [`bootstrap/root-app.yaml`](../bootstrap/root-app.yaml) aponta o Argo CD para a pasta `manifests/` na branch `main`.
- As opções `prune: true`, `selfHeal: true` e `CreateNamespace=true` garantem que manifestos removidos do Git sejam apagados no cluster e alterações manuais fora do Git sejam corrigidas automaticamente.

---

## 2. Inventário dos Manifestos (`manifests/`)

### Rede, Ingress & GitOps
- **[`traefik-app.yaml`](../manifests/traefik-app.yaml):** Instala o **Traefik** (Helm chart `34.3.0`) como `DaemonSet` no namespace `traefik` com `hostPort: 80` (`web`) e `443` (`websecure`), dashboard habilitado (`/dashboard`, `/api`) e providers `kubernetesCRD` + `kubernetesIngress`.
- **[`argocd-config.yaml`](../manifests/argocd-config.yaml):** Configura `argocd-cmd-params-cm` com `server.insecure: "true"` (TLS terminado no Traefik) e `server.rootpath: "/argocd"`.
- **[`argocd-ingressroute.yaml`](../manifests/argocd-ingressroute.yaml):** Expõe o `argocd-server:80` em `websecure` (HTTPS) no prefixo `/argocd`.

### Plataforma VozAtiva (`projeto_acessibilidade`)
- **[`postgres.yaml`](../manifests/postgres.yaml):**
  - `PersistentVolume` (`2Gi`, `storageClassName: manual`, `hostPath: /var/lib/k8s-postgres-acessibilidade`, `Retain`) + `PersistentVolumeClaim` `acessibilidade-postgres-pvc`.
  - `Deployment` (`postgres:16-alpine`, `replicas: 1`, `Recreate`) fixado em `worker-1` (`nodeSelector`) + `Service` `acessibilidade-postgres-svc:5432`.
- **[`mailpit.yaml`](../manifests/mailpit.yaml):**
  - `Deployment` (`axllent/mailpit:v1.22.3`) com `MP_WEBROOT=/mail`, expondo SMTP interno (`acessibilidade-mailpit-svc:1025`) e Webmail (`:8025`) via `IngressRoute` HTTP/HTTPS em `/mail`.
- **[`acessibilidade-app.yaml`](../manifests/acessibilidade-app.yaml):**
  - `Deployment` (`replicas: 2`, `runAsNonRoot: true`, `runAsUser: 10001`, `allowPrivilegeEscalation: false`) servindo FastAPI + Frontend minificado na porta `8000`.
  - Lê credenciais do `Secret` `acessibilidade-secrets` (`DATABASE_URL`, `JWT_SECRET_KEY`, `GOOGLE_CLIENT_ID`, `SMTP_*`) e configura `TRIAL_DAYS=10` e `OTP_EXPIRE_SECONDS=180`.
  - Probes `readinessProbe` e `livenessProbe` em `GET /healthz`.
- **[`acessibilidade-ingressroute.yaml`](../manifests/acessibilidade-ingressroute.yaml):**
  - Middleware `redirect-acessibilidade-slash` (`priority: 100`) redirecionando `/app` → `/app/`.
  - Middleware `strip-acessibilidade` (`priority: 50`) removendo o prefixo `/app` antes de encaminhar ao `acessibilidade-app-svc:80` nos entrypoints `web` e `websecure`.

### Demonstração
- **[`nginx-demo.yaml`](../manifests/nginx-demo.yaml)** e **[`nginx-ingressroute.yaml`](../manifests/nginx-ingressroute.yaml):** `Deployment` de 2 réplicas `nginx:alpine` exposto em `/nginx` com `stripPrefix`.

---

## 3. Como o CI Atualiza este Repositório

No workflow `.github/workflows/ci.yml` de `projeto_acessibilidade`, o job `update-gitops` faz checkout deste repositório usando `secrets.GITOPS_REPO_TOKEN`, substitui a tag da imagem em `manifests/acessibilidade-app.yaml` (`ericsonnascimento/projeto-acessibilidade:sha-<commit>`) e realiza `git commit` + `git push` automático na `main`.
