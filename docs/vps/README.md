# Website Downloader em produção — designsystem.cmkia.com

Como este app roda na VPS da cmkia: quem entra, por onde entra, e o que fazer
quando algo quebra.

| | |
| --- | --- |
| Endereço | https://designsystem.cmkia.com |
| Máquina | VPS Hostinger `187.77.40.205` (`hub.cmkia.com`) |
| Diretório | `/docker/websitedownloader/` |
| Subido em | 15/08/2026 |

## Duas portas de entrada

**Pessoas** entram pelo navegador e caem no Clerk (login pelo Google). Só
`adm@cmkia.com` passa.

**Máquinas** mandam `Authorization: Basic` com o token — sem navegador, sem
Clerk. É o caminho para n8n, script ou outro agente. Veja [API.md](API.md).

O app em si **não tem autenticação nenhuma** no código. Quem autentica é um
`oauth2-proxy` na frente. Isso não é detalhe de implementação: é o que separa
uma ferramenta interna de um proxy aberto para a internet — leia o porquê em
[ARQUITETURA.md](ARQUITETURA.md#por-que-o-app-não-fica-exposto).

## Comandos

| Ação | Comando (a partir de `/docker/websitedownloader/`) |
| --- | --- |
| Ver estado | `docker compose ps` |
| Logs do app | `docker compose logs -f websitedownloader` |
| Logs do login | `docker compose logs -f websitedownloader-auth` |
| Reiniciar | `docker compose restart` |
| Atualizar do GitHub | `cd src && git pull && cd .. && docker compose up -d --build` |
| Saúde | `curl -s localhost -H 'Host: designsystem.cmkia.com'` (ou `/health` por dentro) |

O `/health` do app devolve memória e sessões abertas:

```bash
docker exec websitedownloader python3 -c \
  "import urllib.request;print(urllib.request.urlopen('http://127.0.0.1:8080/health').read().decode())"
# {"queues":0,"rss_mb":46.7,"sessions":0,"status":"ok"}
```

## Quem pode entrar

Liberar mais alguém é uma linha em `authenticated-emails.txt` — o proxy relê o
arquivo sozinho, sem restart:

```bash
echo 'fulano@cmkia.com' >> /docker/websitedownloader/authenticated-emails.txt
```

Tirar o acesso é apagar a linha. O e-mail precisa existir como usuário no Clerk
(`clerk.cmkia.com`).

> Não acrescente `--email-domain` ao compose. No oauth2-proxy o valor `*` libera
> **qualquer** e-mail e tem precedência sobre esta lista. A allowlist sozinha é
> o que segura o acesso.

## Quando algo quebra

| Sintoma | Onde olhar |
| --- | --- |
| 502 no navegador | `docker compose ps` — o app morreu ou está `unhealthy` |
| Volta pro login em loop | cookie do proxy; `docker compose restart websitedownloader-auth` |
| Download trava no "Iniciando navegador" | memória; veja `rss_mb` no `/health` e `docker stats` |
| Download falha só em um site | o alvo bloqueia headless, ou pede JS que não roda offline |
| Certificado vencido | Traefik renova sozinho; veja `docker logs traefik` |

Se o app abrir a tela de **outro sistema** depois do login, é a armadilha de DNS
descrita em [ARMADILHAS.md](ARMADILHAS.md) — não é o Traefik.

## Limites conhecidos

- **Um download por vez, na prática.** O gunicorn roda com 1 worker de propósito
  (cada download abre um Chromium). Downloads simultâneos disputam a mesma
  memória.
- **O ZIP é efêmero.** Sai do disco assim que baixado, e some sozinho em 30
  minutos se ninguém buscar.
- **Sem fila e sem retentativa.** Se o container reiniciar no meio, a sessão se
  perde e o pedido precisa ser refeito.
- **Sem histórico.** O app não guarda o que já foi baixado.

## Documentos

- [ARQUITETURA.md](ARQUITETURA.md) — a cadeia da requisição, a rede e o isolamento
- [API.md](API.md) — usar por token, sem navegador
- [ARMADILHAS.md](ARMADILHAS.md) — o que já mordeu, para não morder de novo
