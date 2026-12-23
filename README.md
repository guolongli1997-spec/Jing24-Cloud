# Jing24 Cloud — Cloudflare Workers Project

Production-oriented backend for **<https://jing24.shop>** with:

- Cloudflare Workers / Pages-compatible `wrangler.toml`
- Workers AI binding: `AI`
- D1 database: `DB` for homepage config and posts
- R2 bucket: `MEDIA_BUCKET` for images
- Server-rendered homepage from one dynamic JSON config
- Bearer-protected admin API for site, posts, and media
- OpenAI-style tool definitions in `tools/openai-tools.json`

## Folder structure

```text
jing24-cloudflare/
├── .dev.vars.example
├── .gitignore
├── package.json
├── wrangler.toml
├── migrations/
│   └── 0001_init.sql
├── public/
│   └── index.template.html
├── seed/
│   └── site-config.json
├── src/
│   ├── index.js
│   ├── auth.js
│   ├── config.js
│   ├── render.js
│   ├── utils.js
│   └── routes/
│       ├── ai.js
│       ├── media.js
│       ├── posts.js
│       └── site.js
└── tools/
    └── openai-tools.json
```

## 1. Install and configure

```bash
npm install
cp .dev.vars.example .dev.vars
```

Edit `wrangler.toml` and replace:

```toml
database_id = "REPLACE_WITH_YOUR_D1_DATABASE_ID"
```

Create the D1 database and R2 bucket if they do not exist:

```bash
npx wrangler d1 create jing24_db
npx wrangler r2 bucket create jing24-media
```

Apply the schema locally:

```bash
npm run db:migrate
```

Set the admin secret:

```bash
npx wrangler secret put ADMIN_API_KEY
```

Optional deploy webhook:

```bash
npx wrangler secret put DEPLOY_HOOK_URL
```

Run locally:

```bash
npx wrangler dev --local --port 8787
```

Deploy:

```bash
npm run db:migrate:remote
npm run deploy
```

## 2. Dynamic homepage config

The live config is stored in D1 under `site_config.key = 'homepage'`.

- `GET /api/site/config` returns the complete config.
- On first request, the Worker seeds D1 from `seed/site-config.json`.
- `GET /` fetches `public/index.template.html`, injects the config server-side, and returns HTML with dynamic SEO, hero copy, VPS cards, Jing24Ai cards, model rows, tool strip, and Token FAQ.
- The browser also calls `/api/site/config` so billing-cycle price changes stay in sync without a rebuild.

All prices are placeholders in the seed config:

```json
"[SET_PRICE]"
"[OLD_PRICE]"
```

Update them only through `POST /api/site/edit` or by editing the seed before first launch.

## 3. API routes

Every write/delete endpoint requires:

```http
Authorization: Bearer <ADMIN_API_KEY>
Content-Type: application/json
```

| Method | Path                | Auth | Purpose                                    |
| ------ | ------------------- | ---: | ------------------------------------------ |
| GET    | `/api/health`       |   No | Health check                               |
| GET    | `/api/site/config`  |   No | Read live homepage config                  |
| POST   | `/api/site/edit`    |  Yes | Deep-merge config or edit one path         |
| POST   | `/api/site/deploy`  |  Yes | Publish config live and call optional hook |
| GET    | `/api/posts`        |   No | List published posts                       |
| GET    | `/api/posts/:slug`  |   No | Read a published post                      |
| POST   | `/api/posts/create` |  Yes | Create a post or offer update              |
| DELETE | `/api/posts/:id`    |  Yes | Delete a post                              |
| GET    | `/api/media/:key`   |   No | Public image URL                           |
| POST   | `/api/media/upload` |  Yes | Multipart image upload to R2               |
| DELETE | `/api/media/:key`   |  Yes | Delete an R2 object                        |
| POST   | `/api/ai/generate`  |  Yes | Run a Workers AI model                     |

### Edit one field

```bash
curl -X POST https://jing24.shop/api/site/edit \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path":"vps.0.price","value":"[SET_PRICE]"}'
```

### Deep-merge a patch

```bash
curl -X POST https://jing24.shop/api/site/edit \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"patch":{"seo":{"title":"Cloud Provider in Bangladesh | Jing24 Cloud"},"hero":{"primaryCta":"Deploy Now"}}}'
```

### Publish immediately

```bash
curl -X POST https://jing24.shop/api/site/deploy \
  -H "Authorization: Bearer $ADMIN_API_KEY"
```

### Create a post

```bash
curl -X POST https://jing24.shop/api/posts/create \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title":"New VPS Offer","slug":"new-vps-offer","content":"Offer details","status":"published"}'
```

### Upload an image

```bash
curl -X POST https://jing24.shop/api/media/upload \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -F "file=@offer.webp"
```

The response contains a same-origin public URL:

```json
{"ok":true,"key":"...","url":"https://jing24.shop/api/media/...","size":12345,"contentType":"image/webp"}
```

## 4. AI agent tool definitions

Load `tools/openai-tools.json` as OpenAI-style function tools. It includes:

- `jing24_site_edit`
- `jing24_site_deploy`
- `jing24_posts_create`
- `jing24_posts_delete`
- `jing24_media_upload`
- `jing24_media_delete`
- `jing24_site_config_get`

Your agent should send the bearer token from a secret store, never from prompt text. For media upload, decode `file_base64` and send multipart/form-data to `/api/media/upload`.

## 5. Security notes

- `ADMIN_API_KEY` is read from Worker secrets and never bundled into client code.
- All write/delete routes are registered behind `requireAdmin`.
- JSON bodies are limited to 1 MB; images to 10 MB.
- Media keys are validated against traversal patterns.
- D1 posts enforce unique slugs.
- Add Cloudflare WAF rate limiting for `/api/*` before public launch.
- Keep `DEPLOY_HOOK_URL` secret if it contains credentials.

## 6. Verification

```bash
node --check src/index.js
node --check src/render.js
node --check src/routes/site.js
node --check src/routes/posts.js
node --check src/routes/media.js
curl http://localhost:8787/api/health
curl http://localhost:8787/api/site/config
curl http://localhost:8787/
```
