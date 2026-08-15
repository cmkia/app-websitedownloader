# Arquitetura em produção

## A cadeia da requisição

```
navegador ou script
   │  https://designsystem.cmkia.com
   ▼
Traefik ......................... TLS (Let's Encrypt), rede traefik-proxy
   │  http://websitedownloader-auth:4180
   ▼
oauth2-proxy .................... AUTENTICA aqui, e so aqui
   │    pessoas  -> OIDC no clerk.cmkia.com, allowlist de e-mail
   │    maquinas -> HTTP Basic (htpasswd), token
   │  http://websitedownloader:8080
   ▼
Flask + gunicorn ................ rede 10.244.0.0/24, sem porta publicada
   │
   ▼
Playwright / Chromium ........... egress filtrado por iptables
```

Nenhuma porta do app é publicada no host. A única entrada é o Traefik na 443.

## Por que o app não fica exposto

O `app.py` não tem rota protegida, nem sessão de usuário, nem conceito de quem
está pedindo. Qualquer um que alcance a porta 8080 manda uma URL e o servidor
busca — **é um SSRF por design**, e é justamente a função da ferramenta.

Numa VPS que também roda Vaultwarden, Postgres, n8n e o dashboard do Traefik
(com `api.insecure=true`), um endpoint desses aberto na internet daria a
qualquer pessoa um jeito de pedir `http://<servico-interno>/...` e receber a
resposta empacotada num ZIP.

Por isso são duas defesas, não uma:

1. **Autenticação na frente** — ninguém chega ao app sem passar pelo Clerk ou
   pelo token.
2. **Egress filtrado** — mesmo autenticado, o container não alcança nada que
   seja "para dentro".

A segunda existe porque a primeira protege contra estranhos, não contra uma URL
maliciosa que você mesmo cole na caixa de texto sem perceber.

## Rede e isolamento

O container do app fica sozinho numa rede dedicada com subnet e IP fixos:

| | |
| --- | --- |
| Rede | `websitedownloader_internal` |
| Subnet | `10.244.0.0/24` |
| IP do app | `10.244.0.10` (fixo, no compose) |
| Quem mais entra | só o `websitedownloader-auth` |

O IP é fixo porque as regras de firewall são presas a ele. **Mudou o IP no
compose, mude em `/usr/local/sbin/wd-egress.sh` junto** — senão o app continua
subindo, só que sem proteção nenhuma, e nada avisa.

### O que o container alcança

| Destino | |
| --- | --- |
| Internet pública | liberado — é o trabalho do app |
| `10/8`, `172.16/12`, `192.168/16` | bloqueado — todas as redes Docker da VPS |
| `169.254.0.0/16` | bloqueado — metadata de nuvem |
| `187.77.40.205` (IP público da própria VPS) | bloqueado — senão daria a volta pelo Traefik |
| A própria máquina (gateway) | bloqueado, via regra em `INPUT` |
| `10.244.0.0/24` | liberado — precisa falar com o proxy |

Uma rede `internal: true` do Docker resolveria o isolamento, mas cortaria a
internet junto — e sem internet o app não serve para nada. Daí o filtro por
destino em vez de corte total.

Duas cadeias fazem isso, e as duas são necessárias:

- **`DOCKER-USER`** pega o tráfego roteado entre containers e para fora.
- **`INPUT`** pega o tráfego do container para a *própria máquina*, que não passa
  por `FORWARD` e escaparia da primeira regra.

O `dns:` público (`1.1.1.1`) no compose é consequência disso: com a máquina
bloqueada, o container não pode depender de um resolvedor local.

### Persistência

As regras vivem em `/usr/local/sbin/wd-egress.sh` (idempotente, pode rodar
quantas vezes quiser) e são reaplicadas no boot pela unidade
`wd-egress.service`, ordenada depois do `docker.service` — o daemon recria as
próprias cadeias ao subir, e o *jump* precisa ser reinstalado depois disso.

Conferir a qualquer momento:

```bash
iptables -S WD-EGRESS
iptables -S DOCKER-USER | grep 10.244
systemctl status wd-egress
```

Testar de dentro do container (deve abrir só a internet):

```bash
docker exec websitedownloader python3 -c "
import socket
for nome, host, porta in [('internet','1.1.1.1',443), ('interno','192.168.64.12',80)]:
    s=socket.socket(); s.settimeout(4)
    try: s.connect((host,porta)); print(nome,'ABRIU')
    except Exception as e: print(nome,'bloqueado')
"
```

## Ajustes sobre o Dockerfile do upstream

O `Dockerfile` do repositório foi escrito para Render e Railway. Três coisas
faltavam para container em VPS, e estão no `docker-compose.yml`:

| Ajuste | Sem ele |
| --- | --- |
| `shm_size: 1gb` | `/dev/shm` fica nos 64MB padrão do Docker e o Chromium quebra em sites pesados |
| `init: true` | sem reaper no PID 1, cada download deixa processo Chromium zumbi até travar o container |
| `mem_limit: 3g` | um download grande compete com Vaultwarden e Postgres na mesma máquina |

O `entrypoint.sh` roda gunicorn com **1 worker e 4 threads** de propósito: cada
download abre um Chromium de 150–300MB e segura corpo de resposta em memória.
Mais workers multiplicariam isso. As threads existem para o SSE do log não
travar enquanto o download roda.

## Ciclo de vida de um download

1. `POST /start-download` cria uma sessão em memória e dispara uma thread.
2. A thread roda o `WebsiteDownloader`, que abre o Chromium, rola a página para
   disparar lazy-load, captura os recursos de rede e reescreve o HTML.
3. Os arquivos crus viram ZIP e o diretório original é apagado na hora.
4. `GET /download-file/<id>` entrega o ZIP e agenda a limpeza da sessão.

Um *janitor* roda a cada 5 minutos e recolhe o que sobrou: sessões completas com
mais de 30 min, sessões com erro com mais de 10 min, sessões travadas em
`processing` com mais de 30 min, e arquivos órfãos no disco sem sessão
correspondente (o caso de um restart no meio do caminho).

Tudo isso vive **em memória do processo**. Reiniciou o container, as sessões em
andamento se perdem.

## Autenticação

| | Pessoas | Máquinas |
| --- | --- | --- |
| Como | OIDC no `clerk.cmkia.com` | HTTP Basic |
| Identidade | e-mail do Clerk | usuário `api` |
| Quem passa | só quem está em `authenticated-emails.txt` | quem tem o token |
| Onde mora o segredo | no Clerk | hash bcrypt em `htpasswd`; token no Vaultwarden |

O OAuth Application no Clerk chama-se **Website Downloader**, com redirect
`https://designsystem.cmkia.com/oauth2/callback` e os scopes `openid`, `email`,
`profile`, `offline_access`. O fluxo usa PKCE `S256`.

As duas identidades são independentes: **o token não passa pela allowlist de
e-mail**. Quem tiver o token entra, mesmo que nenhum e-mail esteja liberado.

Arquivos em `/docker/websitedownloader/`:

| Arquivo | Permissão | O que guarda |
| --- | --- | --- |
| `.env` | `600` root | client id/secret do Clerk e cookie secret |
| `htpasswd` | `600` uid 65532 | hash bcrypt do token da API |
| `authenticated-emails.txt` | `644` | allowlist de e-mails |

O `htpasswd` pertence ao uid `65532` porque o oauth2-proxy roda como não-root e
não conseguiria ler um arquivo `600` do root — o container entra em loop de
restart com `could not open htpasswd file`.
