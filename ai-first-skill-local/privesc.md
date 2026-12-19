# Pós-exploração

Objetivo: do acesso atual ao maior privilégio e ao impacto.

| Passo | Comando | Ler | Próximo |
|-------|---------|-----|---------|
| 1 | `id`, `hostname`, `uname -a` | usuário, SO, kernel | sudo |
| 2 | `sudo -l` | comandos NOPASSWD | shell |
| 3 | `find / -perm -4000 -type f 2>/dev/null` | SUID | GTFOBins |
| 4 | `getcap -r / 2>/dev/null` | capabilities | GTFOBins |
| 5 | `crontab -l`, `ls -la /etc/cron*` | jobs graváveis | execução |
| 6 | `find / -writable -type f 2>/dev/null` | arquivos graváveis | serviço |
| 7 | `cat ~/.bash_history`, configs, chaves SSH | credenciais | pivô |
| 8 | `ss -tulpn`, `ps auxww` | serviços internos | pivô |

Sem persistência. Limpe o que criou e diga o que ficou ativo. Parar em root/flag/impacto provado → `report.md`.
