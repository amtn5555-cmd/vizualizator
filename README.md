# Визуализатор

- `server/worker.js` — сервер (Cloudflare Worker `vizualizator`, https://vizualizator.amtn5555.workers.dev)
- `site/index.html` — сайт (Cloudflare Pages `vizualizator-site`)

Любой пуш в `main` сам выкладывает и сервер, и сайт (`.github/workflows/deploy.yml`).
Нужен один секрет репозитория: `CLOUDFLARE_API_TOKEN` (шаблон токена «Edit Cloudflare Workers»).
Ключи API хранятся только в секретах Cloudflare, в репозиторий их не класть.
