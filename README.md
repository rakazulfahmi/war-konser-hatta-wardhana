# Hatta Wardhana — Echoes of Legacy
### War Tiket · 30 April 2026 · Auditorium of Pasuruan Customs

## Deploy ke Vercel

### Via GitHub + Vercel Dashboard
```bash
git init
git add .
git commit -m "feat: hatta wardhana echoes of legacy war tiket"
git branch -M main
git remote add origin https://github.com/USERNAME/hatta-wardhana-concert.git
git push -u origin main
```
Lalu buka https://vercel.com/new → Import repo → Deploy.

### Via Vercel CLI
```bash
npm i -g vercel
vercel login
vercel --prod
```

## Switch ke Countdown Tanggal Nyata

Di `index.html`, cari bagian `DEMO MODE` dan ganti dengan:
```js
// Hapus baris DEMO_SEC, endTime, totalMs lama
// Uncomment baris REAL DATE:
const endTime = new Date('2026-04-27T12:30:00+07:00').getTime();
const launchTime = new Date('2026-04-24T00:00:00+07:00').getTime();
const totalMs = endTime - launchTime;
```
