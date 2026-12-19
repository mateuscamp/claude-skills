# Web

Objetivo: app, versão e caminhos.

| Passo | Comando | Ler | Próximo |
|-------|---------|-----|---------|
| 1 | `curl -sD - http://<alvo>/` | headers, HTML, comentários | diretórios |
| 2 | `curl -s http://<alvo>/robots.txt` | caminhos escondidos | gobuster |
| 3 | `gobuster dir -u <url> -w <wordlist>` | 200/301/403 | README/versão |
| 4 | `curl -s <url>/README` | versão do app | exploit |
| 5 | `curl -s <url>/content/` e `/themes/` | autoindex, XMLs | config/usuários |
| 6 | `curl -s <url>/content/private/config.xml` | e-mails, nome, pistas | login |

Status: 200 acessível, 301 redirect, 403 existe/proibido, 404 ausente. Parar: versão + usuário/credencial candidata + caminho de login → `exploit.md`.
