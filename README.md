# BANDUL — Banten Peduli

Aplikasi web PWA siaga bencana Provinsi Banten. Lapor darurat 1 ketukan, akses layanan medis & sosial, verifikasi via WhatsApp.

## Deploy ke GitHub Pages

1. Buat repo baru, mis. `bandul-app`
2. Upload 3 file: `index.html`, `manifest.json`, `sw.js`
3. Settings → Pages → Source: `main` branch / `root`
4. Akses: `https://<username>.github.io/bandul-app/`

## Deploy ke Netlify (drag & drop)

1. Buka [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag folder berisi 3 file
3. Done — HTTPS otomatis

## Deploy ke Vercel

```bash
vercel --prod
