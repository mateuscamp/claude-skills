# Enumeração

Objetivo: portas abertas, serviço e versão.

| Passo | Comando | Ler | Próximo |
|-------|---------|-----|---------|
| 1 | `nmap -sV --open -oA scan <ip>` | portas abertas + versão | banner |
| 2 | `nmap -p- --open -oA full <ip>` (segundo plano) | porta fora do padrão | web/serviço |
| 3 | `ncat -nv -w 3 <ip> <porta>` | banner real | confirmar versão |
| 4 | `nmap -sC -p <portas> -oA scripts <ip>` | scripts padrão | web |
| 5 | `nmap -sV --script=http-enum -p <porta web> <ip>` | diretórios comuns | web |

`SERVICE` pelo número é palpite; banner e `-sV` são evidência. Parar: portas e versões confirmadas. 80/443 abertos → `web.md`.
