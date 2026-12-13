                                                                                                                                # k8s-gitops-lab

Repositório GitOps gerenciado pelo **Argo CD** para provisionamento de serviços e aplicações no cluster Kubernetes local (`k8s-lab`).

## Estrutura

```text
.
├── bootstrap/
│   └── root-app.yaml           # Application raiz (App of Apps) apontando para manifests/
└── manifests/
    ├── argocd-config.yaml      # ConfigMap argocd-cmd-params-cm (server.insecure=true, rootpath=/argocd)
    ├── argocd-ingressroute.yaml # IngressRoute Traefik (HTTPS) para /argocd
    ├── traefik-app.yaml        # Application Helm do Traefik v34.3.0 (DaemonSet, hostPort 80/443)
    ├── nginx-demo.yaml         # Deployment (2 réplicas) e Service ClusterIP de exemplo
    ├── nginx-ingressroute.yaml # Middleware stripPrefix (/nginx) e IngressRoute HTTP para nginx-demo
    ├── ci-demo-app.yaml        # Deployment (2 réplicas, probes) e Service ClusterIP da app CI/CD
    └── ci-demo-ingressroute.yaml # Middleware stripPrefix (/app) e IngressRoute HTTP para ci-demo-app
```

## Bootstrap

O provisionamento do cluster via Vagrant (`master.sh`) já instala o Argo CD (`v3.6.3`) e aplica o `bootstrap/root-app.yaml`.

Para aplicar manualmente em um cluster existente:

```bash
kubectl create namespace argocd --dry-run=client -o yaml | kubectl apply -f -
kubectl apply --server-side -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.3/manifests/install.yaml
kubectl apply -f bootstrap/root-app.yaml
```

> **Nota:** o uso de `--server-side` garante a aplicação correta dos CRDs do Argo CD (incluindo `applicationsets.argoproj.io`) sem exceder o limite de tamanho de anotações do `kubectl apply` client-side.

## Rotas expostas (Traefik)

O Traefik roda como `DaemonSet` com `hostPort` `80` (`web`) e `443` (`websecure`) nos nodes workers (`172.89.0.21`, `172.89.0.22`):

| Serviço | Endpoint | Protocolo |
| --- | --- | --- |
| Argo CD UI | `https://<worker-ip>/argocd` | HTTPS (`websecure`) |
| Traefik Dashboard | `http://<worker-ip>/dashboard/` | HTTP (`web`) |
| Nginx Demo | `http://<worker-ip>/nginx` | HTTP (`web`) |
| CI Demo App | `http://<worker-ip>/app` | HTTP (`web`) |

Para obter a senha inicial do usuário `admin` do Argo CD:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```
