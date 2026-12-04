🛡️ UjianKu — Aplikasi Ujian Anti-Nyontek (Exam Lockdown)

Aplikasi ujian yang mengunci layar dan mendeteksi otomatis setiap percobaan menyontek, lalu mencatatnya ke akun guru yang membuat soal ujian.

Setiap percobaan keluar dari aplikasi, membuka aplikasi lain, copy-paste, atau membuka split screen akan terdeteksi, ditampilkan sebagai peringatan kepada siswa, dan dilaporkan secara real-time ke dashboard guru lengkap dengan waktu kejadian.

Tersedia dalam dua versi:

 Versi Cara jalan Kelebihan

 🌐 Web npm start → buka browser Cepat, tanpa instalasi, lintas perangkat

 🖥️ Aplikasi Desktop (Electron) ./jalankan-aplikasi.sh Kiosk mode, always-on-top, pengawasan tingkat OS

Desain antarmuka memakai tema “Aurora Glass” — glassmorphism, gradien aurora, dan animasi halus.

📸 Tangkapan Layar

 Tampilan Awal (Web) Dashboard Guru Monitor Pelanggaran

 Ruang Siswa Halaman Ujian Aplikasi Desktop

🚀 Cara Menjalankan

A. Versi Web

npm install      # hanya butuh express
npm start        # atau: node server.js

Buka http://localhost:3000.

B. Versi Aplikasi Desktop (Electron)

./jalankan-aplikasi.sh        # otomatis memasang dependensi & menjalankan app

atau secara manual:

npm install
npm run app                   # menjalankan aplikasi desktop

Aplikasi akan membuka jendela kiosk layar penuh, menjalankan server backend-nya sendiri (port 3199), dan menampilkan halaman login.

Catatan Linux: jika dijalankan sebagai root di dalam container/VM, gunakan ./jalankan-aplikasi.sh (sudah menyertakan --no-sandbox).

Akun demo (otomatis dibuat saat pertama dijalankan)

 Peran Username Password

 Guru guru guru123

 Siswa siswa siswa123

 Siswa budi siswa123

Kode ujian contoh: UJI123

🧭 Alur Pemakaian

Guru

- Login sebagai guru → menu Buat Ujian.

- Isi judul, mata pelajaran, durasi, batas peringatan, lalu tulis soal + tandai kunci jawaban.

- Simpan → sistem membuat kode ujian (mis. UJI123). Bagikan kode ini ke siswa.

- Buka menu Monitor Pelanggaran untuk melihat, secara real-time, siapa yang menyontek.

- Klik Ekspor CSV untuk mengunduh rekap pelanggaran.

Siswa

- Login sebagai siswa → masukkan kode ujian → Mulai Ujian.

- Halaman ujian masuk ke mode layar penuh (lockdown). Di versi aplikasi desktop, jendela menjadi kiosk + selalu di atas.

- Kerjakan soal. Jika mencoba keluar/berpindah/menyalin → muncul peringatan merah dan pelanggaran tercatat.

- Setelah batas peringatan tercapai → ujian dikumpulkan otomatis.

🔍 Jenis Pelanggaran yang Dideteksi

 Jenis Teknik Deteksi Bobot

 Keluar dari layar penuh fullscreenchange / OS leave-full-screen 3

 Berpindah aplikasi / tab visibilitychange + OS window blur 5

 Aplikasi kehilangan fokus event blur pada window 2

 Copy event copy + dragstart (dicegah) 4

 Cut event cut (dicegah) 4

 Paste event paste (dicegah) 4

 Klik kanan event contextmenu (dicegah) 1

 Menyeleksi teks event selectstart (dicegah) 1

 Split screen / jendela diperkecil polling ukuran layar + deteksi multi-monitor (OS) 4

 Developer Tools selisih ukuran jendela + blokir pintasan (OS) 5

 Pintasan keyboard terlarang keydown + OS before-input-event (F12, Ctrl+…, Alt+F4) 3

 Buka jendela/tab baru override window.open + OS setWindowOpenHandler 5

 Berbagi / merekam layar override getDisplayMedia (diblokir) 4

 Keluar / menutup halaman beforeunload, pagehide, tombol back + OS close 5

Setiap pelanggaran punya cooldown agar tidak terhitung berulang-ulang secara berlebihan.

Ambang “TERDETEKSI MENYONTEK”: total bobot ≥ 10. Nilai ini bisa diubah di server.js (CHEAT_THRESHOLD).

🖥️ Fitur Penguncian Tingkat OS (Versi Aplikasi Desktop)

Versi Electron menambahkan pengawasan yang tidak mungkin dilakukan browser biasa:

- Kiosk mode — jendela penuh tanpa bingkai, tanpa menu, tidak bisa diperkecil.

- Always-on-top — jendela ujian selalu berada di atas aplikasi lain.

- Blokir Developer Tools — F12 & Ctrl+Shift+I/J/C dicegah di tingkat proses.

- Blokir pintasan berbahaya — Ctrl+R/F5 (muat ulang), Ctrl+W, Ctrl+P/S/U, Alt+F4.

- Blokir jendela/tab baru — setiap percobaan dibuka diblokir & dicatat.

- Blokir navigasi keluar — siswa tidak bisa meninggalkan aplikasi.

- Deteksi pindah aplikasi — lewat event fokus jendela tingkat OS.

- Deteksi keluar layar penuh — jendela otomatis dikembalikan ke kiosk.

- Deteksi multi-monitor / split screen — memakai API screen Electron.

- Cegah penutupan paksa — menutup aplikasi saat ujian berlangsung diblokir & dicatat.

Semua kejadian ini dikirim ke halaman ujian melalui IPC (electron/preload.js) lalu dilaporkan ke akun guru — sehingga terintegrasi dengan mesin anti-cheat yang sama.

🏗️ Arsitektur

server.js            Backend Express: auth, ujian, attempt, pelanggaran, ekspor CSV
db.js                Penyimpanan JSON (users, exams, attempts, violations, tokens)
electron/
  main.js            Proses utama aplikasi desktop (kiosk, blokir, deteksi OS)
  preload.js         Jembatan IPC aman (contextBridge) untuk halaman ujian
public/
  index.html         Landing + masuk / daftar
  teacher.html       Dashboard guru (sidebar: buat ujian + monitor pelanggaran)
  student.html       Ruang siswa (join pakai kode)
  exam.html          Halaman ujian terkunci
  js/api.js          Helper bersama (token, fetch, toast)
  js/teacher.js      Logika dashboard guru
  js/student.js      Logika ruang siswa
  js/exam.js         Logika halaman ujian
  js/anticheat.js    ⭐ Mesin deteksi kecurangan (inti) + integrasi OS
  css/style.css      Tampilan (tema "Aurora Glass")
jalankan-aplikasi.sh Launcher aplikasi desktop
data/db.json         Basis data (dibuat otomatis)

Endpoint API utama

 Method Endpoint Keterangan

 POST /api/register Daftar akun (guru/siswa)

 POST /api/login Login → token

 POST /api/exams Guru membuat ujian

 GET /api/exams Daftar ujian guru + ringkasan

 GET /api/exams/:id Detail ujian + status siswa

 GET /api/exams/:id/violations Log pelanggaran (live monitor)

 GET /api/exams/:id/report.csv Ekspor laporan CSV

 GET /api/exam-by-code/:code Siswa mencari ujian dari kode

 POST /api/attempts/start Siswa memulai ujian

 GET /api/attempts/:id/questions Ambil soal (tanpa kunci jawaban)

 POST /api/attempts/:id/answer Simpan jawaban

 POST /api/attempts/:id/submit Kumpulkan ujian + hitung nilai

 POST /api/violations Laporkan pelanggaran (juga via sendBeacon)

📦 Membuat Paket Instalasi (Opsional)

npm run dist:linux     # membuat AppImage
npm run dist:win       # membuat installer Windows (.exe)

Hasil build ada di folder dist/. (Membutuhkan koneksi internet untuk mengunduh komponen electron-builder.)

🐙 Upload ke GitHub

Cara cepat (lewat terminal)

# 1. Inisialisasi repo (sekali saja)
git init
git add .
git commit -m "Initial commit: UjianKu — aplikasi ujian anti-nyontek"

# 2. Buat repo kosong di GitHub (tanpa README), lalu hubungkan:
git branch -M main
git remote add origin https://github.com/USERNAME/ujian-lockdown.git

# 3. Kirim
git push -u origin main

Cara lewat website GitHub

- Buka github.com/new → isi Repository name (mis. ujian-lockdown) → jangan centang "Add a README" → Create repository.

- Di halaman repo, klik uploading an existing file → seret semua file (kecuali node_modules dan dist) → Commit changes.

- Atau lebih praktis: unggah file ujian-lockdown.zip, lalu ekstrak di komputer Anda dan gunakan cara terminal di atas.

Build otomatis (GitHub Actions)

Repo ini sudah menyertakan workflow .github/workflows/build.yml. Setiap kali Anda push ke branch main, GitHub otomatis membangun AppImage dan menyimpannya sebagai artifact. Untuk membuat Release dengan file AppImage yang bisa diunduh publik, cukup buat tag:

git tag v1.0.0
git push origin v1.0.0

GitHub akan otomatis membuat Release v1.0.0 beserta file UjianKu-1.0.0.AppImage.

⚠️ Catatan Penting & Batasan

Versi web tidak dapat sepenuhnya mengunci sistem operasi seperti aplikasi native. Yang bisa dilakukan browser — dan sudah diimplementasikan — adalah memaksa & memantau layar penuh, mendeteksi perpindahan tab/aplikasi, memblokir copy-paste & pintasan, serta mendeteksi split screen — semuanya dilaporkan ke akun guru.

Versi aplikasi desktop (Electron) jauh lebih kuat karena berjalan sebagai aplikasi native: kiosk mode, always-on-top, dan blokir pintasan tingkat OS. Meski demikian, tetap ada keterbatasan platform (mis. kombinasi khusus sistem operasi tertentu, atau perangkat yang benar-benar terpisah).

🧪 Pengujian

Skrip test_e2e.sh menguji alur lengkap via API:

bash test_e2e.sh

Hasil yang diharapkan: guru melihat siswa dengan flagged: true, total pelanggaran, dan log lengkap tiap jenis pelanggaran.
