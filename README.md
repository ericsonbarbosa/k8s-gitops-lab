# k8s-gitops-lab

Repositório **GitOps** central do laboratório Kubernetes, responsável por declarar o estado desejado das aplicações, banco de dados PostgreSQL, servidor SMTP de testes (Mailpit) e Ingress (Traefik) no cluster (`k8s-lab`) utilizando o **Argo CD** no padrão *App of Apps*.

## 📚 Documentação (`docs/`)

Toda a documentação do repositório está organizada por tema dentro da pasta [`docs/`](./docs):

| Documento | Público / Foco | Conteúdo |
| --- | --- | --- |
| [**Guia de Acesso e Uso**](./docs/guia-acesso-e-uso.md) | Uso do Ambiente | URLs dos serviços (`/app/`, `/mail/`, `/argocd`, `/dashboard/`, `/nginx`), comandos Vagrant e verificação rápida. |
| [**Arquitetura GitOps e Manifestos**](./docs/arquitetura-gitops.md) | Arquitetura / Dev | Padrão *App of Apps*, inventário detalhado de todos os YAMLs em `manifests/`, Traefik, PostgreSQL e integração com o CI. |
| [**Operação, Secrets e Troubleshooting**](./docs/operacao-e-seguranca.md) | DevOps / SRE | Criação e atualização do `acessibilidade-secrets` fora do Git, troca de Mailpit para Gmail SMTP, sync forçado no Argo CD e logs. |

## ⚡ Visão Rápida

- **Bootstrap no cluster:** `kubectl apply -f bootstrap/root-app.yaml`
- **URL da Aplicação Principal:** `http://172.89.0.21/app/` *(ou `172.89.0.22/app/`)*
- **Webmail do Laboratório (Tokens OTP):** `http://172.89.0.21/mail/`
