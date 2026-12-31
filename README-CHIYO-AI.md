# Chiyo AI — GitHub Pages + Cloudflare Worker + Gemini

Susunan:

```text
GitHub Pages (index.html + assets GLB)
        |  POST { message, history }
        v
Cloudflare Worker "chiyo-ai" (worker/chiyo-ai.js)
        |  GEMINI_API_KEY dari secret Worker
        v
Gemini API (gemini-3.5-flash-lite, gratis)
```

## Langkah pasang

1. **Buat API key Gemini gratis** di Google AI Studio (aistudio.google.com)
   > Get API key > Create API key. Tanpa kartu. Jangan kirim key ke chat,
   jangan taruh di repo/HTML.
2. **Deploy Worker** — cara termudah lewat dashboard Cloudflare:
   Workers & Pages > Create > Worker, beri nama `chiyo-ai`, tempel isi
   `worker/chiyo-ai.js`, Deploy.
   Cara CLI: `npx wrangler deploy` dari folder ini.
3. **Pasang secret** di Worker: Settings > Variables and Secrets >
   Add > tipe Secret, nama `GEMINI_API_KEY`, nilai = API key Gemini.
   CLI: `npx wrangler secret put GEMINI_API_KEY`.
4. Catat URL Worker, mis. `https://chiyo-ai.<subdomain>.workers.dev`.
   URL ini yang dipasang ke katalog sebagai endpoint chat Chiyo.
5. **GitHub Pages**: repo berisi `index.html` + `assets/`, aktifkan
   Settings > Pages > Deploy from branch `main`.
6. Setelah Pages tayang, batasi Worker: isi `ALLOWED_ORIGINS` di
   `wrangler.toml` dengan origin Pages (mis. `https://username.github.io`),
   deploy ulang.

## Deploy otomatis dari GitHub (opsional)

Workflow `.github/workflows/deploy-worker.yml` men-deploy Worker tiap push
ke folder `worker/`. Butuh dua secret repo (Settings > Secrets and variables
> Actions):

- `CLOUDFLARE_API_TOKEN` — token API Cloudflare izin Workers Scripts Edit.
- `CLOUDFLARE_ACCOUNT_ID` — Account ID Cloudflare.

`GEMINI_API_KEY` tetap secret di Worker, bukan di GitHub.

## Batas gratis

- Gemini Flash-Lite gratis: sekitar 15 permintaan/menit, 500/hari
  (cek halaman Rate Limit di AI Studio untuk angka akunmu).
- Cloudflare Workers gratis: 100.000 permintaan/hari, tanpa kartu.
- Kalau kuota Gemini habis, Worker membalas pesan sopan + arahan WhatsApp;
  katalog tetap jalan.
