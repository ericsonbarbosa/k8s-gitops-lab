# k8s-gitops-lab

Repositório **GitOps** central do laboratório Kubernetes, responsável por declarar o estado desejado das aplicações, banco de dados PostgreSQL e Ingress no cluster (`k8s-lab`) utilizando o **Argo CD** no padrão *App of Apps*.

## Arquitetura do Laboratório

1. **`k8s-lab` (Infraestrutura):** VMs locais (`master-1` `172.89.0.11`, `worker-1` `172.89.0.21` e `worker-2` `172.89.0.22`) com Kubernetes v1.33 + Flannel.
2. **`projeto_acessibilidade` (Monorepo Frontend + Backend API + CI):** Plataforma SaaS **VozAtiva — Comunicação Assistiva** (FastAPI + PostgreSQL + Auth + Trial 10 dias + OAuth Google + TTS Neural + Frontend PWA minificado com `esbuild`).
3. **`k8s-gitops-lab` (Este repositório — CD / Estado Desejado):** Manifestos Kubernetes sincronizados pelo Argo CD.

## Estrutura do Repositório

```text
.
├── bootstrap/
│   └── root-app.yaml                      # Application raiz do Argo CD (aponta para manifests/)
└── manifests/
    ├── traefik-app.yaml                   # Helm chart do Traefik (DaemonSet com hostPort 80/443)
    ├── argocd-config.yaml                 # ConfigMap argocd-cmd-params-cm
    ├── argocd-ingressroute.yaml           # IngressRoute HTTPS (websecure) para /argocd
    ├── postgres.yaml                      # PostgreSQL 16 (PV/PVC persistente no worker-1 + Service)
    ├── mailpit.yaml                       # Servidor SMTP interno + Webmail de testes do lab (/mail/)
    ├── acessibilidade-app.yaml            # Deployment (FastAPI + SPA minificada, UID 10001) e Service
    ├── acessibilidade-ingressroute.yaml   # Redirect /app -> /app/, StripPrefix e IngressRoutes HTTP/HTTPS
    ├── nginx-demo.yaml                    # Deployment e Service ClusterIP do nginx-demo
    └── nginx-ingressroute.yaml            # IngressRoute HTTP para /nginx
```

## Secret Criptográfico no Cluster (Fora do Git)

Por segurança DevSecOps, senhas de banco e chaves JWT **não ficam versionadas no Git**. O secret `acessibilidade-secrets` fica criado diretamente no namespace `default` do cluster:

```bash
DB_PASS=$(openssl rand -hex 20)
JWT_KEY=$(openssl rand -hex 32)
kubectl create secret generic acessibilidade-secrets -n default \
  --from-literal=POSTGRES_USER=vozativa \
  --from-literal=POSTGRES_DB=vozativa \
  --from-literal=POSTGRES_PASSWORD="${DB_PASS}" \
  --from-literal=DATABASE_URL="postgresql+psycopg://vozativa:${DB_PASS}@acessibilidade-postgres-svc:5432/vozativa" \
  --from-literal=JWT_SECRET_KEY="${JWT_KEY}" \
  --from-literal=GOOGLE_CLIENT_ID="" \
  --from-literal=SMTP_HOST="acessibilidade-mailpit-svc" \
  --from-literal=SMTP_PORT="1025" \
  --from-literal=SMTP_USE_TLS="false" \
  --from-literal=SMTP_FROM="no-reply@vozativa.local" \
  --from-literal=SMTP_USER="" \
  --from-literal=SMTP_PASSWORD=""
```

> **Caixa de E-mail do Laboratório (`Mailpit`):** Por padrão no lab, os tokens de verificação de 3 minutos são entregues via SMTP interno no **Mailpit** e podem ser lidos em tempo real em **`http://172.89.0.21/mail/`**. Para enviar para caixas externas reais (ex.: Gmail com *Senha de App*), basta atualizar `SMTP_HOST=smtp.gmail.com`, `SMTP_PORT=587`, `SMTP_USE_TLS=true`, `SMTP_USER` e `SMTP_PASSWORD` no `acessibilidade-secrets`.

Para ativar o botão oficial de **OAuth Google**, basta atualizar a chave `GOOGLE_CLIENT_ID` com o Client ID Web criado no Google Cloud Console:

```bash
kubectl patch secret acessibilidade-secrets -n default \
  --type='json' \
  -p='[{"op":"replace","path":"/data/GOOGLE_CLIENT_ID","value":"'$(echo -n "SEU_CLIENT_ID.apps.googleusercontent.com" | base64 -w0)'"}]'
kubectl rollout restart deployment/acessibilidade-app -n default
```
