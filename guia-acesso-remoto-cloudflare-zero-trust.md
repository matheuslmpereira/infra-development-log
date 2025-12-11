# Guia de Acesso Remoto Seguro usando Cloudflare Zero Trust + SSH

Este documento descreve como configurar um ambiente para acesso remoto seguro a um servidor Linux através do Cloudflare Zero Trust, usando certificados SSH efêmeros, WARP, split tunnel e boas práticas.  
Todas as informações sensíveis foram substituídas por placeholders como `<DOMAIN>`, `<ACCOUNT_ID>`, `<LAN_IP>`, `<TUNNEL_NAME>`, etc.

---

## 1. Visão Geral da Arquitetura

### Objetivo
Permitir acesso seguro ao servidor mesmo estando:
- Em redes externas (4G, Wi‑Fi público, etc.)
- Em casa ou na mesma LAN
- Sem expor o servidor diretamente à internet
- Usando Cloudflare Tunnel + Zero Trust + WARP

### Componentes
- **Servidor Linux** (ex.: Ubuntu)  
- **Cloudflare Tunnel (`cloudflared`)** rodando no servidor  
- **Cloudflare Zero Trust** (políticas, targets, aplicação SSH)  
- **Cliente macOS** com WARP habilitado  
- **SSH com certificados efêmeros gerados pela Cloudflare**

---

## 2. Preparação do Servidor

### Instalar pacotes essenciais
```bash
sudo apt update
sudo apt install -y openssh-server
```

---

## 3. Instalação e configuração do Cloudflared no servidor

### Instalar `cloudflared`
```bash
curl -L https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb -o cloudflared.deb
sudo dpkg -i cloudflared.deb
```

### Autenticar com a Cloudflare
```bash
cloudflared tunnel login
```

### Criar o tunnel
```bash
cloudflared tunnel create <TUNNEL_NAME>
```

### Criar o arquivo de configuração
Arquivo `/etc/cloudflared/config.yml`:

```yaml
tunnel: <TUNNEL_NAME>
credentials-file: /etc/cloudflared/<TUNNEL_NAME>.json

warp-routing:
  enabled: true

ingress:
  - hostname: <SERVER_FRIENDLY_NAME>.<DOMAIN>
    service: ssh://localhost:22
  - service: http_status:404
```

### Habilitar roteamento da LAN
No painel Cloudflare Zero Trust → Networks → Routes:  
Adicionar rota:
```
<LAN_IP>/32  →  <TUNNEL_NAME>
```

---

## 4. Ativar o serviço

```bash
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
```

---

## 5. Gerar SSH CA no Cloudflare

Crie um **API Token** com permissão:

```
Access: SSH Auditing — Edit
```

### Obter public key da CA
```bash
curl -X GET   -H "Authorization: Bearer <API_TOKEN>"   "https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/access/gateway_ca"
```

Resposta esperada:
```
{
  "result": {
    "public_key": "ecdsa-sha2-nistp256 AAAA... open-ssh-ca@cloudflareaccess.org"
  }
}
```

---

## 6. Configurar o servidor SSH para confiar na CA

Criar `/etc/ssh/ca.pub`:

```bash
sudo sh -c "echo '<PUBLIC_CLOUDFLARE_CA>' > /etc/ssh/ca.pub"
sudo chmod 600 /etc/ssh/ca.pub
```

Editar `/etc/ssh/sshd_config` e adicionar NO TOPO:

```
PubkeyAuthentication yes
TrustedUserCAKeys /etc/ssh/ca.pub
```

Reload:

```bash
sudo systemctl reload ssh
```

---

## 7. Criar Target + Aplicação SSH no Zero Trust

### Criar Target
Zero Trust → Access → Targets → Add:

```
Hostname: <SERVER_FRIENDLY_NAME>
IP: <LAN_IP>
Protocol: SSH
Port: 22
```

### Criar aplicação SSH
Zero Trust → Access → Applications → Add → Infrastructure:

```
Name: <SERVER_FRIENDLY_NAME>-ssh
Target hostname: <SERVER_FRIENDLY_NAME>
Protocol: SSH
Port: 22
Allowed users: <LINUX_USERNAME>
```

---

## 8. Configurar Split Tunnel no macOS

Se você quer que **somente 0–31 passem pelo WARP** e o restante fique excluído:

```
192.168.0.0/27       (0–31)     → via WARP
192.168.0.32/27      (32–63)    → excluído
192.168.0.64/26      (64–127)   → excluído
192.168.0.128/25     (128–255)  → excluído
```

Todos os ranges aparecem com placeholders.

---

## 9. Criar perfis diferentes no SSH do macOS

`~/.ssh/config`:

```sshconfig
Host <LOCAL_ALIAS>
  HostName <LAN_IP>
  User <LINUX_USERNAME>
  IdentityFile ~/.ssh/id_ed25519
  UserKnownHostsFile ~/.ssh/known_hosts

Host <CLOUDFLARE_ALIAS>
  HostName <LAN_IP>
  User <LINUX_USERNAME>
  IdentityFile ~/.ssh/id_ed25519
  UserKnownHostsFile ~/.ssh/known_hosts_cf
```

Exemplos:
- `<LOCAL_ALIAS>` → `ubuntu-gpu`
- `<CLOUDFLARE_ALIAS>` → `ubuntu-gpu-cf`

---

## 10. Comportamento final esperado

### Quando o WARP estiver ativo:
```
ssh <CLOUDFLARE_ALIAS>
```

### Quando o WARP estiver desativado:
```
ssh <LOCAL_ALIAS>
```

---

## 11. Custos ao usar WARP

- WARP é gratuito.
- Não existe cobrança por tráfego.
- Não há custo por usar a internet normalmente através do WARP.

---

## 12. Conclusão

A solução permite:
- SSH seguro via certificados efêmeros
- Zero exposição pública
- Acesso híbrido LAN + Cloudflare Tunnel
- Reprodutível para equipes e organizações

---

## 13. Placeholders utilizados

| Placeholder | Significado |
|------------|-------------|
| `<DOMAIN>` | Nome do domínio no Cloudflare |
| `<ACCOUNT_ID>` | ID da conta Cloudflare |
| `<LAN_IP>` | IP interno do servidor |
| `<TUNNEL_NAME>` | Nome do túnel |
| `<API_TOKEN>` | Token de API criado |
| `<SERVER_FRIENDLY_NAME>` | Nome amigável do servidor |
| `<LINUX_USERNAME>` | Usuário Linux |
| `<LOCAL_ALIAS>` | Alias SSH local |
| `<CLOUDFLARE_ALIAS>` | Alias SSH via Cloudflare |

---

