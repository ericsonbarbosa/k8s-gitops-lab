# Operação, Secrets e Troubleshooting (`k8s-gitops-lab`)

Guia operacional para gerenciar credenciais fora do Git, configurar envio real de e-mails ou Google OAuth, forçar sincronizações no Argo CD e diagnosticar problemas comuns no cluster.

---

## 1. Gerenciamento de Secrets (Fora do Git)

Por segurança DevSecOps, senhas do PostgreSQL, chave JWT e credenciais SMTP **nunca ficam commitadas neste repositório**. Elas residem apenas no `Secret` **`acessibilidade-secrets`** (namespace `default`).

### Criar o Secret do zero (novo cluster)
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

### Trocar do Mailpit (Lab) para Gmail / SMTP Externo Real
```bash
cd /mnt/arquivos/k8s-lab && vagrant ssh master-1 -c '
kubectl patch secret acessibilidade-secrets -n default --type merge -p "{\"stringData\":{
  \"SMTP_HOST\":\"smtp.gmail.com\",
  \"SMTP_PORT\":\"587\",
  \"SMTP_USE_TLS\":\"true\",
  \"SMTP_USER\":\"seuemail@gmail.com\",
  \"SMTP_PASSWORD\":\"sua-senha-de-app-16-digitos\",
  \"SMTP_FROM\":\"seuemail@gmail.com\"
}}"
kubectl rollout restart deployment/acessibilidade-app -n default
'
```

### Configurar `GOOGLE_CLIENT_ID` (quando houver domínio HTTPS)
```bash
cd /mnt/arquivos/k8s-lab && vagrant ssh master-1 -c '
kubectl patch secret acessibilidade-secrets -n default --type merge -p "{\"stringData\":{
  \"GOOGLE_CLIENT_ID\":\"SEU_CLIENT_ID.apps.googleusercontent.com\"
}}"
kubectl rollout restart deployment/acessibilidade-app -n default
'
```

---

## 2. Bootstrap e Comandos do Argo CD

### Aplicar a `Application` raiz em um cluster novo
```bash
kubectl apply -f bootstrap/root-app.yaml
```

### Forçar sincronização imediata (sem esperar os ~3 min padrão)
```bash
cd /mnt/arquivos/k8s-lab && vagrant ssh master-1 -c "kubectl annotate application k8s-gitops-lab -n argocd argocd.argoproj.io/refresh=hard --overwrite"
```

### Conferir qual versão da aplicação está rodando ao vivo
```bash
echo "Esperado: sha-$(git -C /mnt/arquivos/projeto_acessibilidade rev-parse --short=7 HEAD)" && curl -s http://172.89.0.21/app/meta.json; echo
```

---

## 3. Logs e Diagnóstico Rápido

```bash
# Logs da aplicação VozAtiva (API, TTS, SMTP)
cd /mnt/arquivos/k8s-lab && vagrant ssh master-1 -c "kubectl logs -n default -l app=acessibilidade-app --tail=50"

# Logs do PostgreSQL e do Mailpit
cd /mnt/arquivos/k8s-lab && vagrant ssh master-1 -c "kubectl logs -n default -l app=acessibilidade-postgres --tail=30"
cd /mnt/arquivos/k8s-lab && vagrant ssh master-1 -c "kubectl logs -n default -l app=acessibilidade-mailpit --tail=30"
```

### Pontos Conhecidos no Lab
- **Vagrant + `gcr-ssh-agent` (GNOME):** O `Vagrantfile` em `k8s-lab` limpa automaticamente `SSH_AUTH_SOCK` quando aponta para `/gcr/ssh`, evitando o erro `Broken pipe` no `net-ssh`.
- **`argocd-applicationset-controller` em `CrashLoopBackOff`:** Caso apareça no namespace `argocd`, ocorre porque o CRD `ApplicationSet` não foi instalado junto com o Argo CD base — isso não afeta as `Application`s normais (`k8s-gitops-lab` e `traefik`).
- **Mudança de `argocd-config.yaml`:** Alterações no ConfigMap `argocd-cmd-params-cm` exigem `kubectl rollout restart deployment/argocd-server -n argocd` para entrarem em vigor.
