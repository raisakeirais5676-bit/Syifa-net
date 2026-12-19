# NetGuard (versi lengkap)

Backend Node.js 18+ untuk monitoring ISP/RT-RW Net: PPPoE + trafik (Mikrotik), ONT (GenieACS), tugas & GPS teknisi, notifikasi Telegram.

## Pasang
1. `npm install`
2. `cp .env.example .env`, lalu isi semua nilainya.
3. Di Mikrotik buat user API khusus (group read-only, ditambah izin api):
   `/user group add name=nottik policy=read,api,test`
   `/user add name=nottik-api group=nottik password=...`
   `/ip service enable api` dan batasi `address=` ke IP server saja.
4. `npm start`, buka `http://IP-SERVER:3000`.

## Catatan penting
- Pasang di belakang HTTPS (Nginx/Caddy). Jangan buka port 3000 langsung ke internet.
- Ganti ADMIN_PASS dan SECRET. Login dibatasi 5x gagal per 10 menit.
- GenieACS: buat Virtual Parameter `RXPower` (isi dari redaman optik sesuai vendor ONT) dan sesuaikan `VP_RX`. Path SSID di `server.js` memakai `WLANConfiguration.1`, ubah bila merek ONT berbeda.
- Telegram: buat bot lewat @BotFather, isi `TG_TOKEN` dan `TG_CHAT`.

## Endpoint (semua perlu header `Authorization: Bearer <token>`)
- `POST /api/login` {user, pass}
- `GET /api/pppoe`, `GET /api/traffic/:name`, `GET /api/netwatch`
- `GET /api/ont`, `POST /api/ont/:id/reboot`, `POST /api/ont/:id/ssid` {ssid, password}
- `GET/POST /api/tasks`, `PATCH /api/tasks/:id` {status 0-2}
- `POST /api/tech/location` {name, lat, lng}, `GET /api/tech`

## Frontend
`public/index.html` masih memakai data demo. Untuk memakai data asli, tambahkan layar login yang memanggil `/api/login`, simpan token di variabel JS, lalu ganti array `U` dan `T` dengan hasil `fetch('/api/pppoe')`, `/api/ont`, dan `/api/tasks`.

## Jadi aplikasi Windows (.exe)
**Lewat GitHub (tanpa install apa pun di PC):** unggah folder ini ke repo GitHub, buka tab Actions, jalankan "Build Windows EXE". Setelah selesai (sekitar 5 menit), unduh artifact `NetGuard-Windows` berisi installer dan versi portable.

**Di PC Windows sendiri:** pasang Node.js 20, lalu `npm install` dan `npm run dist`. Hasilnya ada di folder `dist`. Untuk mencoba tanpa build: `npm run app`.

Saat pertama dijalankan, NetGuard membuat file pengaturan di `%APPDATA%\netguard\.env`, menampilkan password admin acak, dan membuka file itu untuk diisi. Data (SQLite) disimpan di folder yang sama.
Windows SmartScreen bisa memberi peringatan karena installer belum ditandatangani (code signing).

## Jadi aplikasi Android (.apk)
Folder `android-app` berisi proyek Capacitor. Di GitHub: tab Actions, jalankan "Build Android APK", lalu unduh artifact `NetGuard-APK` (file `app-debug.apk`). Di HP, izinkan "Pasang aplikasi dari sumber tidak dikenal" lalu pasang.

Saat dibuka, aplikasi meminta alamat server NetGuard (contoh `http://192.168.1.10:3000`) dan mengingatnya. Server harus bisa dijangkau dari HP: satu WiFi/LAN, VPN, atau domain dengan HTTPS. Pada server, `HOST` di `.env` harus `0.0.0.0`.
Untuk mengganti server: hapus data aplikasi dari pengaturan Android.
APK ini bertanda tangan debug. Untuk Play Store perlu build release dengan keystore sendiri.
