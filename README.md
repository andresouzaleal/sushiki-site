# Sushiki — site

Site da **Sushiki** (arte em mesas de sushi, São Paulo — Capital) — `sushiki.com.br`.
Site 100% estático: sem backend, sem banco de dados e **sem nenhum secret/token**
necessário. O formulário de cotação monta a mensagem no navegador do visitante
para envio pelo WhatsApp (11) 99321-3636 — número pessoal do André, provisório
(decisão de 2026-12-30; trocar pelo número comercial quando existir). Instagram
[@sushiki.oficial](https://www.instagram.com/sushiki.oficial/) segue como canal secundário.

Mesmo caminho de publicação do `familiapenha-site`: GitHub + Cloudflare Workers
Builds, deploy automático a cada push na branch `main`.

## Estrutura

- `public/index.html` — página principal (HTML/CSS/JS em um arquivo só)
- `public/assets/img/` — fotos reais das festas (otimizadas), logo e imagem OG
- `public/robots.txt`, `public/sitemap.xml`, `public/404.html`
- `public/favicon.ico`, `favicon-32.png`, `favicon-512.png`, `apple-touch-icon.png`
- `package.json` — scripts `deploy`/`preview` via CLI `cf` (igual ao familiapenha-site)

## Publicação — passo a passo

### 1. Criar o repositório no GitHub

1. Criar repositório **`sushiki-site`** (privado ou público, tanto faz para a Cloudflare).
2. Subir o conteúdo desta pasta para a branch `main`:

   ```bash
   git init
   git add .
   git commit -m "Site Sushiki v1"
   git branch -M main
   git remote add origin https://github.com/<usuario>/sushiki-site.git
   git push -u origin main
   ```

### 2. Conectar na Cloudflare (Workers Builds)

1. Cloudflare Dashboard → **Workers & Pages** → **Create** → **Workers** →
   **Import a repository** (ou conectar o GitHub ao projeto).
2. Selecionar o repositório `sushiki-site`, branch de produção `main`.
3. Configuração de build (igual ao familiapenha-site):
   - **Build command:** (vazio)
   - **Deploy command:** `npx cf deploy ./public`
   - **Preview command:** `npx cf previews deploy ./public`
4. Salvar e fazer o primeiro deploy. Conferir o site no endereço
   `*.workers.dev` gerado antes de ligar o domínio.

### 3. Ligar o domínio

Pré-requisito: `sushiki.com.br` precisa estar como zona na mesma conta
Cloudflare (nameservers apontados para a Cloudflare no Registro.br).

1. No projeto do Worker → **Settings → Domains & Routes → Add → Custom domain**.
2. Adicionar **`sushiki.com.br`** e depois **`www.sushiki.com.br`**.
   A Cloudflare cria os registros DNS e o certificado HTTPS automaticamente.
3. (Opcional) Criar regra de redirecionamento de `www` para o domínio raiz
   (ou o contrário), para o endereço canônico ser um só: `https://sushiki.com.br/`.

### 4. Depois de publicar

- Atualizar o link da bio do Instagram para `https://sushiki.com.br/`.
- Cadastrar o site no Google Search Console e enviar o `sitemap.xml`.
- Criar/confirmar o Perfil da Empresa no Google (Google Business Profile).

## Como atualizar

Alterou, fez commit e push na `main` → a Cloudflare publica automaticamente.
Pull requests geram endereço de preview para revisar antes de aprovar.

## Pendências de conteúdo

- Número comercial de WhatsApp (hoje as cotações vão para o pessoal do André, (11) 99321-3636).
- Confirmar região atendida além da Capital e política de deslocamento.
- Depoimentos/avaliações e vídeos das festas, se houver.
