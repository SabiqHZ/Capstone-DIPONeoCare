Cara menjalankan Project
setelah melakukan git clone

cd backend
npm ci
# buat .env
npm run dev

cd apps/mobile
npm ci
npx expo start

## Menjalankan dengan ngrok
Di terminal pertama:
```powershell
cd backend
npm run dev
```

Di terminal kedua:
```powershell
cd backend
npm run tunnel
```
Buka panel ngrok di `http://127.0.0.1:4040` untuk melihat URL HTTPS publik.
URL aktif saat konfigurasi ini dibuat: `https://c545-182-255-4-167.ngrok-free.app`
