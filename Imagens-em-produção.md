_Atualizado em 23/12/2026._

## Como uma foto chega na tela

A foto só aparece em produção quando quatro peças estão certas ao mesmo tempo: o arquivo existe no servidor, o Django serve a URL, essa URL sai com https e o Next.js aceita o domínio da API. Hoje a única imagem enviada é a `foto` do `Banco` (`api/app/moedas/models/banco.py`, `upload_to="bancos/"`).

1. O arquivo fica em `api/app/uploads/bancos/` (o `MEDIA_ROOT`). A fixture `fixtures/bancos.json` só guarda o caminho, ex.: `"foto": "bancos/nubank.png"`, não a imagem.
2. O serializer do banco devolve a URL absoluta, ex.: `https://<api>/<ROOT_URL>uploads/bancos/nubank.png`.
3. O front recebe essa URL e a passa para `<Image>` do `next/image` (`avatar-banco.tsx`, `despesa-detail.tsx`).
4. O otimizador de imagens da Vercel baixa a foto da API. Ele só faz isso se o host estiver em `images.remotePatterns`, que vem de `IMAGE_PROVIDERS`.
5. O Django responde a URL pela rota `uploads/` em `config/urls.py`.

Se qualquer passo falhar, a imagem quebra. A seção de diagnóstico no fim diz como descobrir qual.

## Backend (Django)

O código já está pronto desde o commit `3129e18`; em produção você só precisa acertar o `.env` e subir a versão nova da API.

| Configuração | Onde | O que faz |
| --- | --- | --- |
| `MEDIA_ROOT = BASE_DIR/uploads` | `settings.py` | Pasta onde os arquivos ficam: `/var/app/uploads` dentro do container |
| `MEDIA_URL = f"/{ROOT_URL}uploads/"` | `settings.py` | Prefixo das URLs das fotos, sob o mesmo `ROOT_URL` da API |
| rota `^{ROOT_URL}uploads/(?P<path>.*)$` → `django.views.static.serve` | `urls.py` | Serve os arquivos em todos os ambientes, não só com `DEBUG=True` |
| `SECURE_PROXY_SSL_HEADER` | `settings.py` | Confia no `X-Forwarded-Proto` do proxy, para as URLs saírem com `https://` |

### Variáveis do `.env` da API que importam aqui

- `ROOT_URL`: sem barra no começo e com barra no fim, ex.: `api/`. Com `/api/` a URL vira `//api/uploads/` e quebra. Vazio também funciona (`/uploads/`).
- `ALLOWED_HOSTS`: precisa ter o domínio público da API.
- `DEBUG=False` em produção. Com `False`, o `run.sh` roda `collectstatic` e sobe o gunicorn.

### O proxy precisa mandar o cabeçalho

O `SECURE_PROXY_SSL_HEADER` só adianta se o proxy na frente da API (nginx, Caddy, Cloudflare Tunnel etc.) enviar `X-Forwarded-Proto: https`. No nginx é `proxy_set_header X-Forwarded-Proto $scheme;`. Não há config de proxy no repositório, então **isso não foi verificado**. Sem ele, a API devolve `http://...` e o navegador ou a Vercel bloqueiam a imagem.

### Limite desta solução

O `serve` do Django não é feito para muito tráfego. Para um app pessoal com poucas fotos de banco está bom. Se um dia houver upload de usuários, vale servir `uploads/` direto pelo proxy ou usar um storage como S3/R2.

## Servidor: a pasta uploads

A pasta `uploads/` está no `.gitignore`, então ela nunca chega ao servidor pelo git: é preciso colocá-la lá à mão e garantir que ela sobreviva a um novo deploy.

Copie a pasta local `api/app/uploads/` para o servidor, por exemplo:

```bash
scp -r api/app/uploads usuario@servidor:/caminho/da/api/app/
```

### Não perca a pasta a cada deploy

O `Dockerfile` faz `COPY ./app /var/app`, então a imagem só leva as fotos que estiverem na pasta no momento do `./build.sh`. Um upload feito depois, dentro de um container rodando, some quando o container é recriado. O jeito mais seguro é montar a pasta como volume:

```bash
docker run -d -v /caminho/no/servidor/uploads:/var/app/uploads -p 8001:80 moedas:<VERSION> ./run.sh
```

O `api/run.sh` do repositório monta `app/` inteiro e abre um shell, o que serve para desenvolvimento. Confira no servidor como a API roda (comando, compose, systemd) e se a pasta está dentro do container em `/var/app/uploads`.

### Permissões e banco de dados

- O processo do gunicorn precisa ler a pasta (e escrever, se você for enviar fotos pelo admin).
- O banco de produção precisa ter os caminhos das fotos. Se os bancos vieram da fixture, já têm: `python3 manage.py loaddata fixtures/bancos.json`. O arquivo e o caminho no banco têm que bater: `bancos/nubank.png` precisa existir em `uploads/bancos/nubank.png`.

## Frontend e Vercel

Na Vercel você só precisa de uma variável, `IMAGE_PROVIDERS`, e de um redeploy depois de mudá-la.

O `frontend/next.config.js` lê `IMAGE_PROVIDERS` (URLs separadas por vírgula) e transforma cada uma em um item de `images.remotePatterns`, com protocolo, host e porta. O `next/image` recusa qualquer foto cujo endereço não bata com um desses itens.

| Ambiente | Valor de `IMAGE_PROVIDERS` |
| --- | --- |
| Produção (Vercel) | `https://<domínio-da-api>` exatamente como aparece nas URLs das fotos |
| Local | `http://localhost:8001` (o exemplo em `frontend/.env-exemple`) |

### Passo a passo na Vercel

1. Abra o projeto → Settings → Environment Variables.
2. Crie `IMAGE_PROVIDERS` no ambiente Production com a URL pública da API, ex.: `https://api.seudominio.com`.
3. Faça um redeploy. O `next.config.js` é lido no build, então mudar a variável sem redeploy não tem efeito.

### Cuidados

- O protocolo tem que bater: se a API devolve `http://` e você cadastrou `https://`, a imagem é recusada. Por isso o cabeçalho do proxy da seção anterior importa.
- A porta também entra no padrão. Se a URL da foto tiver `:8001`, o valor precisa ter `:8001`.
- `dangerouslyAllowLocalIP` só vale fora de produção. Em produção a API precisa ter um endereço público; um IP privado ou `localhost` é bloqueado pelo otimizador.
- O otimizador da Vercel baixa a foto a partir dos servidores dela, então a API precisa ser acessível pela internet, não só do seu navegador.

## Checklist e diagnóstico

Faça os itens na ordem; cada teste diz em qual peça está o problema.

- [ ] API nova (com o commit `3129e18`) rodando em produção
- [ ] `ROOT_URL` sem barra inicial e com barra final; `ALLOWED_HOSTS` com o domínio da API
- [ ] Pasta `uploads/bancos/` no servidor, visível em `/var/app/uploads` dentro do container
- [ ] Proxy enviando `X-Forwarded-Proto: https`
- [ ] `IMAGE_PROVIDERS` na Vercel com a URL https da API
- [ ] Redeploy na Vercel

### Como testar cada peça

| Teste | Resultado esperado | Se falhar |
| --- | --- | --- |
| `curl -I https://<api>/<ROOT_URL>uploads/bancos/nubank.png` | `200` e `Content-Type: image/png` | `404`: pasta ausente ou fora do container, ou API antiga. Erro de host: `ALLOWED_HOSTS` |
| Abrir a lista de bancos da API e ver o campo `foto` | URL começando com `https://` | Começa com `http://`: o proxy não manda `X-Forwarded-Proto`. `null`: o banco no banco de dados não tem foto |
| Abrir o app na Vercel e ver o console/aba Network | Pedido a `/_next/image?url=...` com `200` | `400` com "url parameter is not allowed": `IMAGE_PROVIDERS` errado ou sem redeploy. `500`/timeout: a Vercel não alcança a API |

Se a URL da foto abre direto no navegador mas não no app, o problema está na Vercel. Se nem direto abre, está na API ou no servidor.
