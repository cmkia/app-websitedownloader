# Armadilhas

O que já mordeu durante a implantação. Cada uma custou tempo porque o sintoma
apontava para o lugar errado.

## O nome do serviço no compose vira DNS na rede compartilhada

**Sintoma:** depois de logar no Clerk, o navegador abria a **tela de login do
Firefly III** em `designsystem.cmkia.com`. O `curl` respondia certo o tempo
todo. A tabela de routers do Traefik estava limpa — um único router para o
domínio.

**Causa:** o serviço se chamava `app` no `docker-compose.yml`. O nome do serviço
vira alias de DNS em **todas** as redes do container, e o `firefly-app` já
publica o alias `app` na rede compartilhada `traefik-proxy`. Como o oauth2-proxy
está nessa rede, `http://app:8080` resolvia para o Firefly.

```
websitedownloader → 10.244.0.10    (nosso app)
app               → 172.21.0.18    (firefly-app)
```

**Por que engana:** sem autenticação o proxy corta a requisição antes de tocar o
upstream e devolve um 302 perfeito. A verificação por `curl` passa. O erro só
aparece *depois* do login, quando o proxy finalmente encaminha.

**Regra:** nomes de serviço únicos, iguais ao `container_name`, e upstream
apontando para o `container_name` — que o Docker garante ser único na máquina.
Nada de `app`, `web`, `api`, `auth` num compose que toque a `traefik-proxy`.

Para conferir a resolução real, suba um container nas **mesmas** redes de quem
faz a chamada — testar só pela rede interna esconde a colisão:

```bash
cid=$(docker run -d --network websitedownloader_internal busybox sleep 30)
docker network connect traefik-proxy $cid
docker exec $cid nslookup websitedownloader
docker rm -f $cid
```

## O oauth2-proxy não é root e não lê arquivo do root

**Sintoma:** container em loop de restart com
`could not validate htpasswd: could not open htpasswd file`.

**Causa:** o `htpasswd` foi criado com `chmod 600` pertencendo ao root, mas a
imagem roda como uid `65532`.

**Correção:** `chown 65532:65532 htpasswd` — e não afrouxar para `644`, que
exporia o hash sem necessidade. O `authenticated-emails.txt` fica `644` de
propósito: não é segredo.

## `--email-domain=*` desliga a allowlist inteira

Parece que os dois se somam. Não se somam: no validador do oauth2-proxy, um
domínio `*` marca o e-mail como válido **antes** de olhar a lista. O resultado é
o site aberto para qualquer conta do Clerk, sem nenhum aviso no log.

Se precisar liberar um domínio inteiro, aí sim use `--email-domain=cmkia.com` —
mas nunca `*` junto de uma allowlist.

## O Clerk não marca `openid` sozinho

Ao criar um OAuth Application novo no dashboard, ele nasce com `email`,
`profile` e `offline_access` — **sem `openid`**. Sem esse scope o fluxo OIDC não
fecha e o oauth2-proxy falha na troca do código.

Confira contra as outras aplicações da instância: todas têm quatro scopes. E
copie o Client Secret na hora, porque ele só é exibido uma vez.

## As regras de firewall estão presas a um IP fixo

O `wd-egress.sh` filtra por `10.244.0.10`. Se o IP mudar no `docker-compose.yml`
— ou se alguém remover o `ipv4_address` e deixar o Docker sortear —, as regras
deixam de casar e o container passa a alcançar a rede interna inteira.

O app continua funcionando normalmente. Nada quebra, nada avisa. É a pior
categoria de falha: silenciosa e do lado da segurança.

Depois de mexer em rede, teste (deve abrir só a internet):

```bash
docker exec websitedownloader python3 -c "
import socket
s=socket.socket(); s.settimeout(4)
try: s.connect(('192.168.64.12',80)); print('FALHA: alcancou a rede interna')
except Exception: print('ok, bloqueado')
"
```

## O `htpasswd` de teste sai vazio se a variável passar pelo SSH errado

Gerar o hash com a senha interpolada dentro das aspas de um `ssh "..."` produz
um arquivo vazio sem erro visível. Passe o segredo por **stdin** — além de
funcionar, mantém o token fora do `argv` e do histórico do shell:

```bash
ssh root@vps 'read -r T; docker run --rm httpd:2-alpine htpasswd -nbB api "$T" > htpasswd' <<< "$TOKEN"
```
