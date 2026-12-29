MOVE ORDER HANDOVER DIGITAL — PWA

Isi folder ini ke root repository GitHub Pages (sejajar dengan index.html lama).
File:
- index.html: aplikasi Anda, ditambahkan metadata PWA dan registrasi service worker.
- manifest.json: identitas aplikasi dan konfigurasi ikon install.
- sw.js: service worker untuk app shell/offline fallback.
- favicon.png, apple-touch-icon.png, icon-192.png, icon-512.png, icon-maskable-512.png: ikon THERMAX.

PUBLISH:
1. Commit/push seluruh isi folder ini ke repository GitHub (replace index.html lama).
2. Pastikan Settings > Pages mengaktifkan deployment dari branch/folder yang benar.
3. Buka URL GitHub Pages melalui HTTPS.
4. Android Chrome: menu ⋮ > Install app / Add to Home screen.
5. iPhone Safari: Share > Add to Home Screen.

CATATAN:
- Aplikasi ini tetap memerlukan koneksi internet untuk Supabase dan library CDN.
- Service worker hanya menyimpan app shell; transaksi, login, database, dan realtime tetap online.
- Jangan pernah memasukkan Supabase service_role key ke frontend. Gunakan anon/publishable key dengan RLS yang benar.
