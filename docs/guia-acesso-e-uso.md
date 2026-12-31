# Guia de Acesso e Uso do Ambiente (`k8s-gitops-lab`)

Este guia reúne todas as URLs de acesso e os comandos básicos para ligar, verificar e usar os serviços publicados pelo **Argo CD** no cluster local (`k8s-lab`).

---

## 1. URLs dos Serviços Publicados

O **Traefik** roda como `DaemonSet` nos dois workers (`worker-1` `172.89.0.21` e `worker-2` `172.89.0.22`) escutando diretamente nas portas `80` (HTTP) e `443` (HTTPS). Você pode acessar qualquer serviço usando **qualquer um dos dois IPs**:

| Serviço | URL Principal | Observação |
| --- | --- | --- |
| **VozAtiva (Comunicação Assistiva)** | `http://172.89.0.21/app/` *(ou `https://172.89.0.21/app/`)* | Aplicação principal (`/app` redireciona automaticamente para `/app/`) |
| **Mailpit (Caixa de E-mail do Lab)** | `http://172.89.0.21/mail/` *(ou `https://172.89.0.21/mail/`)* | Recebe os códigos OTP de 6 dígitos (validade 3 min) no cadastro e no login |
| **Argo CD (Painel GitOps)** | `https://172.89.0.21/argocd` | Acesso exclusivamente via HTTPS (`websecure`) por causa do cookie `Secure` |
| **Dashboard do Traefik** | `http://172.89.0.21/dashboard/` | Painel de rotas, entrypoints e middlewares ativos |
| **Nginx Demo** | `http://172.89.0.21/nginx` | Aplicação de demonstração estática |

---

## 2. Como Ligar e Desligar o Laboratório

As VMs do cluster ficam na pasta `k8s-lab`:

```bash
cd /mnt/arquivos/k8s-lab

# Ver estado das VMs (master-1, worker-1, worker-2)
vagrant status

# Subir todo o cluster
vagrant up

# Desligar com segurança ao final do dia
vagrant halt
```

---

## 3. Conferindo se Tudo Está no Ar

```bash
cd /mnt/arquivos/k8s-lab && vagrant ssh master-1 -c "kubectl get nodes && kubectl get applications -n argocd && kubectl get pods -n default"
```

Se `k8s-gitops-lab` e `traefik` estiverem **`Synced` / `Healthy`** e os pods em `default` estiverem **`1/1 Running`**, todos os endereços acima já estarão disponíveis no navegador.
