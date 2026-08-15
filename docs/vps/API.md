# Usar por API, com token

O app já era uma API antes de qualquer coisa: a interface web é só um HTML que
conversa com três rotas. Dar acesso a máquina não exigiu mudar uma linha do
código — só ensinar o `oauth2-proxy` a aceitar um segundo tipo de credencial.

## Credencial

`Authorization: Basic base64(api:TOKEN)` — em `curl`, `-u api:TOKEN`.

O token está no Vaultwarden, em **`cmkia` → `[cmkIA] designsystem.cmkia.com`**.
Na VPS só existe o hash bcrypt.

Sem token (ou com token errado) a resposta é **302** para o Clerk, não 401 — o
proxy trata como visitante e manda para o login. Num script, trate qualquer 3xx
como falha de autenticação.

## As três rotas

| Rota | Método | O que faz |
| --- | --- | --- |
| `/start-download` | POST | recebe `{"url": "..."}`, devolve `{"session_id": "..."}` |
| `/download-file/<session_id>` | GET | devolve o ZIP; **404 enquanto não estiver pronto** |
| `/stream/<session_id>` | GET | SSE com o log de progresso, se quiser acompanhar |

## Fluxo mínimo

```bash
TOKEN='...'   # do Vaultwarden
BASE='https://designsystem.cmkia.com'

SID=$(curl -s -u "api:$TOKEN" -X POST "$BASE/start-download" \
      -H 'Content-Type: application/json' \
      -d '{"url":"https://exemplo.com"}' | jq -r .session_id)

# 404 ate ficar pronto — o ZIP so aparece no fim
until curl -sf -u "api:$TOKEN" -o site.zip "$BASE/download-file/$SID"; do
  sleep 5
done

unzip -l site.zip
```

Não existe rota de status: o jeito de saber que terminou é o `/download-file`
parar de dar 404 (ou acompanhar o SSE). Um site grande leva minutos.

## Acompanhando o progresso

```bash
curl -N -s -u "api:$TOKEN" "$BASE/stream/$SID"
```

Fica aberto e vai emitindo `data: ...` a cada etapa, até um evento `done`. O
proxy está com `--flush-interval=100ms` justamente para o log sair na hora, e
não em blocos. A conexão se encerra sozinha em 30 minutos.

## No n8n

Três nós, na ordem:

1. **HTTP Request** — `POST {BASE}/start-download`, Basic Auth, JSON
   `{"url": "{{ $json.url }}"}`. Guarde `session_id`.
2. **Wait** — 15 a 30 segundos, conforme o tamanho típico do alvo.
3. **HTTP Request** — `GET {BASE}/download-file/{{ $json.session_id }}`, Basic
   Auth, resposta como **arquivo/binário**. Ligue *retry on fail* com intervalo,
   porque o 404 inicial é esperado, não é erro.

Guarde o token como credencial do n8n, não no corpo do nó.

## O que esperar

- **O ZIP some depois de baixado.** A rota apaga a sessão logo após entregar.
  Baixou uma vez, acabou — refaça o pedido se precisar de novo.
- **Sessão esquecida expira em 30 minutos.**
- **Um de cada vez.** O gunicorn roda com 1 worker; pedidos paralelos disputam
  memória e ficam mais lentos, ou falham.
- **Sem fila.** Se o container reiniciar no meio, o pedido se perde em silêncio —
  o `/download-file` simplesmente continua em 404 até a sessão sumir.
- **Alguns sites não saem inteiros.** Conteúdo que só aparece após interação, ou
  atrás de login, não é capturado.

## Trocar o token

```bash
cd /docker/websitedownloader
docker run --rm httpd:2-alpine htpasswd -nbB api NOVOTOKEN > htpasswd
chown 65532:65532 htpasswd && chmod 600 htpasswd
docker compose up -d
```

Atualize o item no Vaultwarden junto. O `chown` não é opcional: o oauth2-proxy
roda como uid 65532 e não lê arquivo do root (veja
[ARMADILHAS.md](ARMADILHAS.md)).

## Se quiser fechar mais

Hoje o token dá acesso ao app inteiro, inclusive à interface web. Se um dia isso
incomodar, o caminho é um segundo router no Traefik só para as rotas de API, com
o token separado — mas aí são dois lugares para manter em vez de um. Como o
token é único e fica no cofre, não valia a complexidade agora.
