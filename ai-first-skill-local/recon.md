# Recon

Objetivo: descobrir o que existe antes de tocar no alvo.

| Passo | Comando | Ler | Próximo |
|-------|---------|-----|---------|
| 1 | `whois <domínio>` | dono, faixas, e-mails | DNS |
| 2 | `dig +short <domínio> A AAAA MX TXT` | IPs, e-mail, serviços | subdomínios |
| 3 | `curl -sI http://<alvo>` e `https://` | `Server`, redirect, cookies | web |
| 4 | `whatweb <url>` (se instalado) | tecnologias e versão | enum |
| 5 | `nmap -sV --open <alvo>` | portas abertas | enum |

Parar quando houver IP(s) e tecnologias prováveis. Sem web → vá para `enum.md`.
