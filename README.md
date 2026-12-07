# PRAKTIKA V1 (Milestone 1)
Local-first. Tanpa backend. Data di IndexedDB (Dexie).

## Jalankan lokal
npm install && npm run dev

## Deploy ke Vercel
1. Push folder ini ke repo GitHub.
2. Vercel > Add New Project > pilih repo. Framework terdeteksi otomatis (Vite): build `npm run build`, output `dist`.
3. `vercel.json` sudah berisi SPA rewrite. Tidak ada environment variable yang diperlukan.
