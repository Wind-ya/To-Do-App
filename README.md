**Todolist App**

Ini adalah aplikasi Todo sederhana (frontend statis + backend Node/Express) yang sudah diintegrasikan dengan realtime updates menggunakan Socket.IO.

**Struktur Singkat**
- `backend/` : kode server Node.js + Express (API untuk tasks), juga menyiapkan Socket.IO.
- `frontend/rekper/` : file frontend statis (HTML/CSS/JS) — halaman tugas berada di `frontend/rekper/task`.

**Teknologi yang Digunakan**
- Backend: `Node.js`, `Express`, `socket.io`.
- Frontend: HTML, CSS, Vanilla JavaScript (service layer `api.js` untuk memanggil API).
- Realtime: `Socket.IO` (server + client). Frontend menggunakan Socket.IO untuk menerima event dan menghentikan polling saat koneksi socket tersedia.
- (Opsional untuk serving) Python `http.server` digunakan untuk menyajikan file statis saat development.

**Apa yang Dilakukan Aplikasi / Cara Kerjanya**
- Frontend memanggil REST API backend untuk operasi CRUD task (GET, POST, PUT, DELETE).
- Terdapat sebuah service layer di `frontend/rekper/task/api.js` yang membungkus panggilan HTTP, meng-unpack respons backend, dan menyediakan mekanisme realtime:
  - Polling berkala (fallback) setiap 5 detik.
  - Socket.IO client: saat terhubung, polling dihentikan dan frontend menerima event `taskCreated`, `taskUpdated`, `taskDeleted` dari server untuk sinkronisasi instan.
- Backend (controller task) akan meng-emmit event Socket.IO setiap kali ada perubahan task (create/update/delete), sehingga semua client yang terhubung menerima update.

**Cara Menjalankan (PowerShell - Windows)**
1) Jalankan backend

```powershell
cd 'c:\Project Todolist\projects\todo-app\backend'
npm install
node src/app.js
```

- Backend akan berjalan di `http://localhost:3000` (default). Pastikan port 3000 tidak dipakai oleh proses lain.

**Database & Migrations (Prisma)**


```powershell
# in backend/
npx prisma generate
# jika Anda sudah menyiapkan database dan ingin membuat migration awal:
npx prisma migrate dev --name init
```

Jika Anda tidak memiliki PostgreSQL terpasang lokal, Anda bisa menjalankannya dengan Docker atau menggunakan layanan database yang Anda pilih.

**Menjalankan dengan Docker (lebih mudah untuk setup lokal)**

1) Pastikan Docker & Docker Compose terpasang di mesin Anda.

2) Mulai stack (Postgres + backend):

```powershell
cd 'c:\Project Todolist\projects\todo-app'
docker compose up --build
```

3) Compose akan meng-expose:
- Postgres: `localhost:5432`
- Backend: `http://localhost:3000`

Catatan: service backend menjalankan `npx prisma generate` lalu `npx prisma db push` sebelum start. `db push` menerapkan schema Prisma langsung ke database (non-migrasi) — ini cepat untuk development. Jika Anda ingin menggunakan migrations, jalankan `npx prisma migrate dev` secara manual di dalam container atau mesin host setelah menyesuaikan schema.

**Refresh Token & Auth flow**

- Endpoints sekarang mengeluarkan dua token:
  - `access token` (JWT) dikembalikan di response JSON dan dipakai pada header `Authorization: Bearer <token>` untuk memanggil protected routes.
  - `refresh token` disimpan sebagai cookie `HttpOnly` bernama `refreshToken`. Endpoint `POST /api/auth/refresh` akan menukar refresh token untuk access token baru (rotasi token). Gunakan `POST /api/auth/logout` untuk menghapus refresh token.

Contoh ringkas:

1) Register

POST `http://localhost:3000/api/auth/register` Body: `{ "email": "you@example.com", "password": "secret" }`

2) Login

POST `http://localhost:3000/api/auth/login` Body: `{ "email": "you@example.com", "password": "secret" }`

3) Refresh token

POST `http://localhost:3000/api/auth/refresh` — server membaca cookie `refreshToken` dan merespon dengan access token baru.

4) Logout

POST `http://localhost:3000/api/auth/logout` — menghapus cookie dan refresh token di database.

2) Sajikan frontend (satu terminal terpisah)

```powershell
cd 'c:\Project Todolist\projects\todo-app\frontend\rekper'
python -m http.server 5500
```

- Buka browser ke `http://localhost:5500/task/index.html` untuk versi halaman task. Jika Anda membuka file langsung tanpa server, beberapa request/SocketIO mungkin terpengaruh karena kebijakan origin.

3) Catatan singkat menjalankan di development
- Gunakan dua terminal: satu untuk backend, satu untuk frontend static server.
- Jika Socket.IO tidak mau terhubung, periksa konsol browser (DevTools) untuk pesan error CORS atau network.

**Perintah berguna (PowerShell)**
- Commit perubahan (sudah dibuat otomatis oleh integrasi yang saya lakukan):

```powershell
cd 'c:\Project Todolist\projects\todo-app'
git status
git log --oneline -n 5
```

**Troubleshooting singkat**
- Jika port 3000 sudah digunakan, hentikan proses yang memakai port tersebut atau ubah port di `backend/src/app.js`.
- Jika socket tidak terkoneksi:
  - Pastikan backend berjalan di `http://localhost:3000`.
  - Periksa bahwa browser dapat mengakses `http://localhost:3000/socket.io/socket.io.js` (frontend memuat client dari server yang sama).

**File penting**
- `frontend/rekper/task/api.js` — service layer REST + polling + socket client.
- `frontend/rekper/task/script.js` — integrasi UI, handling loading/error, render task.
- `backend/src/controllers/taskController.js` — CRUD task dan emit event Socket.IO.
- `backend/src/socket.js` — inisialisasi Socket.IO di server.

**Langkah berikutnya (opsional)**
- Ganti `alert()` menjadi komponen toast/spinner untuk UX lebih baik.
- Tambahkan database persistensi (MySQL) jika belum terkonfigurasi.
- Tambahkan file `README` lebih lengkap termasuk env vars bila Anda ingin menjalankan di server.

Jika mau, saya bisa langsung menambahkan versi README bahasa Inggris, atau menambahkan contoh `docker-compose` untuk development.
