# Hand-R A(Alpha)0.1 — Facebook Publisher Bot

Aplikasi otomasi posting Facebook berbasis anti-detect browser, multi-akun, dengan AI bot yang berperilaku seperti manusia. Dapat dijual kembali dengan sistem lisensi bulanan.

---

## Tentang Proyek

**Hand-R A(Alpha)0.1** adalah aplikasi desktop (.exe) yang memungkinkan user mengelola banyak akun Facebook sekaligus untuk keperluan publishing konten video secara otomatis. Aplikasi ini dirancang dengan browser sendiri yang meniru fingerprint Chrome dan dikhususkan untuk workflow Facebook Publisher. Platform lain akan dibahas setelah development untuk Facebook selesai.

### Masalah yang Diselesaikan
- Mengelola banyak akun Facebook secara manual itu lambat dan berisiko
- Facebook mendeteksi bot dari fingerprint browser yang sama, IP yang tiba-tiba berubah, dan perilaku klik dan scroll yang kaku
- Posting video ke banyak akun butuh waktu lama jika dilakukan manual

### Solusi
Tiap akun mendapat identitas browser unik, proxy sendiri, dan berperilaku seperti manusia asli — semua berjalan otomatis di background.

---

## Fitur Utama

| Fitur | Keterangan |
|-------|------------|
| Anti-Detect Browser | Fingerprint unik per akun (Canvas, WebGL, UA, Timezone, dll) |
| Proxy Management | Per-akun, smart GeoIP selection, kill-switch otomatis, max 3-5 bot per wilayah |
| Login Otomatis | Username, password, 2FA (TOTP/email) |
| CAPTCHA Handler | AI solver otomatis, fallback manual jika gagal (sekitar 30% kemungkinan manual) |
| Publishing Engine | Input link video atau upload file, preview, posting otomatis |
| Multi-AI Support | Gemini, OpenAI, Grok, Claude, Custom self-hosted (switchable) |
| Multi-Akun | Jalankan banyak akun paralel dengan proxy berbeda |
| Scheduler | Jadwalkan posting dengan interval acak seperti manusia |
| Sistem Lisensi | Aktivasi key bulanan HKXX-XXXX-XXXX-XXXX, validasi online ke server master |
| Tiered Automation | Script untuk aksi rutin (0 token), AI hanya untuk caption dan CAPTCHA |
| Auto-Slot System | Baca layar dan hardware, hitung kapasitas optimal, round-robin otomatis |
| Human Touch Simulation | Sentuhan Gaussian random, drift jari, double-tap natural |
| Self-Learning Script | Bot menyimpan cara kerja baru ke database, makin sedikit butuh AI |
| Shared Bot Memory | Memori bot terbaik dipelajari bot lain via webserver |

---

## Alur Kerja User

```
SETUP (1x)
─────────────────────────────────────────────────────
1. Input License Key, validasi ke server (khusus app yang dijual)
2. Input akun: username + password + 2FA + email terdaftar
   + link email temporary + ID admin + link komentar wajib (spin syntax)
3. Assign wilayah proxy ke akun (dipilih otomatis oleh bot)
   - 1 wilayah max 3-5 bot dengan IP berbeda
   - Bot tidak akan pernah mengganti wilayahnya sampai akun mati atau checkpoint
   - Web server koordinasi untuk mencegah IP duplikat lintas komputer
4. App login otomatis ke Facebook
   - CAPTCHA muncul? AI solve dulu, gagal? user solve manual


SESI BOT (tiap sesi, durasi 15-45 menit random)
─────────────────────────────────────────────────
App baca resolusi layar dan hardware, hitung slot optimal, atur giliran akun

[WARM-UP 10-30 menit, bot mondar-mandir dulu]
  1. Scroll reels publik dan like
     - Cara like: ketuk layar 2x, atau tekan lama untuk pilih emot
     - Tidak semua reels di-like, probabilitas random
     - Deteksi iklan via DOM check (0 token), jika iklan langsung skip
     - Navigasi kembali: cek tombol back milik Facebook dulu,
       jika tidak ada pakai swipe gesture (mobile) atau tombol browser (desktop)
  2. Scroll beranda
  3. Lihat profil publik (teman, foto, informasi lainnya)
  4. Balas 1-5 chat (template spin syntax, 0 token, topik universal)
  5. Gabung grup random
  6. Lihat pengaturan Facebook

[PRIORITY TASK, diselipkan natural di tengah warm-up]
  - Contoh: add admin, ubah setting akun
  - Tidak dikerjakan di awal sesi agar tidak mencurigakan
  - Dibungkus aktivitas: scroll, lalu priority task, lalu scroll lagi
  - Level prioritas: wajib hari ini / jika ada waktu / opsional berulang

[POSTING]
  - Bot pilih akun dan waktu terbaik, koordinasi via webserver
  - Download video dari link atau upload file, tampilkan preview untuk konfirmasi
  - Generate caption via AI (1x per video, sekitar 400-800 token)
  - Upload dan posting ke Facebook
  - Bot tidak memakai jumper link untuk menghindari deteksi

[SETELAH POSTING]
  - Bot masih mondar-mandir sebentar, tidak langsung tutup
  - Tutup sesi
  - 5-30 menit kemudian browser terbuka lagi
  - Bot komentar di postingan terakhir dengan komentar aman + link wajib (spin syntax, 0 token)
```

---

## Arsitektur Eksekusi Bot (Tiered Automation)

```
LEVEL 1 — Pure Script (0 token AI)
  Scroll, navigasi, like, join grup, balas chat, add admin

LEVEL 2 — Script + Logic (0 token AI)
  Deteksi iklan via DOM check
  Random probability untuk like atau skip
  Sentuhan Gaussian random (offset, drift, duration)
  Self-learning: script baru ditemukan AI disimpan ke database,
  berikutnya langsung pakai script tanpa AI lagi

LEVEL 3 — AI Aktif (pakai token)
  Generate caption untuk posting
  Solve CAPTCHA (hanya jika muncul)
  Analisis halaman tidak dikenal, hasilnya disimpan ke script library

Estimasi: sekitar 4.800 token per hari untuk 5 akun
(sekitar $0.0004 menggunakan Gemini Flash)
```

---

## Browser: Headful (Tampil di Layar)

```
App baca resolusi layar, hitung berapa window muat
App baca RAM dan CPU, hitung kapasitas hardware
MAX_CONCURRENT = nilai terkecil antara slot layar dan slot hardware

Contoh:
  Layar 1920x1080  = 6 slot (3 kolom x 1 baris)
  Layar 1366x768   = 2 slot

Jika akun lebih banyak dari slot, round-robin bergiliran otomatis
Durasi sesi tiap akun: Gaussian random 15-45 menit (tidak seragam)

Tiap window = ukuran HP portrait (390x844)
Tiap window punya cursor virtual dan touchscreen sendiri
Tidak saling ganggu antar akun
```

---

## Self-Learning Script Engine

```
Bot temukan situasi baru (contoh: cara pilih emot reaksi)
        |
        v
Cek Script Library di database lokal
        |
        |-- Script ada -> eksekusi langsung (0 token)
        |
        +-- Script tidak ada
                    |
                    v
            Ambil screenshot, kirim ke AI Vision
            AI analisis dan kembalikan instruksi langkah demi langkah
                    |
                    v
            Bot eksekusi instruksi AI
                    |
                    v
            Berhasil -> simpan ke Script Library (tidak perlu AI lagi)
            Gagal    -> coba cara lain -> simpan yang berhasil

Script library bisa disinkronkan ke webserver:
Jika satu bot belajar sesuatu, bot lain langsung dapat script yang sama
tanpa perlu belajar ulang.
```

---

## Arsitektur Sistem

```
+-------------------------------------------------------------+
|                    DESKTOP APP (.EXE)                       |
|                   [Electron + Node.js]                      |
|                                                             |
|  +-----------+  +-------------+  +------------------+      |
|  | UI Layer  |  | Browser Pool|  | License Module   |      |
|  | (React)   |  | (Playwright)|  | (HW ID + Check)  |      |
|  +-----+-----+  +------+------+  +--------+---------+      |
|        |                |                 |                 |
|  +-----v----------------v-----------------v-----------+    |
|  |                Core Engine (Node.js)               |    |
|  |  Account Manager      Proxy Manager                |    |
|  |  Session Manager      Kill-switch                  |    |
|  |  Scheduler            Download Engine (yt-dlp)     |    |
|  |  Seed Task Engine     Auto-Slot Calculator         |    |
|  |  Script Library DB    Priority Task Queue          |    |
|  +------------------------------+----------------------+    |
|                                 |                           |
|  +------------------------------v----------------------+    |
|  |           Python Backend (subprocess)               |    |
|  |  AI Provider Hub      CAPTCHA Solver                |    |
|  |  GeoIP Engine         Behavior Simulator            |    |
|  |  Human Touch Sim      DOM Fallback Vision           |    |
|  +-----------------------------------------------------+    |
+----------------------------------+--------------------------+
                                   | HTTPS
              +--------------------v------------------+
              |           SERVER MASTER (VPS)         |
              |  License API + Admin Dashboard        |
              |  PostgreSQL Database                  |
              |  Webserver (koordinasi proxy & bot)   |
              +---------------------------------------+
```

---

## Fungsi Utama Webserver

1. Menjadi memori integrasi proxy (koordinasi wilayah dan IP antar komputer)
2. Penyimpanan task dan cronjob untuk setiap pemanggilan task bot
3. Menyimpan informasi profil browser tiap akun
4. Menyimpan memori semua bot dan akan dipelajari oleh bot lainnya (khusus bot yang ditandai). Bot akan belajar dari kesalahan atau hasil terbaik sehingga tidak akan mengulangi kesalahan yang sama dan akan mengikuti pola, setting, jam, dan pola-pola lainnya dari bot yang berhasil membawa video FYP

---

## Tech Stack

| Layer | Teknologi |
|-------|-----------|
| Desktop App | Electron |
| UI | React + TailwindCSS |
| Browser Automation | Playwright (headful mode) |
| Fingerprint Spoofing | playwright-extra stealth + CDP patches |
| Video Download | yt-dlp (Python) |
| Backend Logic | Python (FastAPI) |
| AI Integration | REST API — Gemini, OpenAI, Grok, Claude, Custom |
| Database Lokal | SQLite |
| Database Server | PostgreSQL |
| Server Lisensi | Node.js atau Python FastAPI di VPS |
| Enkripsi | AES-256 + TLS |
| Distribusi | electron-builder, NSIS installer (.exe) |

---

## Fase Development

```
FASE 1  -- Webserver (backend, memori bot, koordinasi proxy, cronjob, lisensi)
FASE 2  -- Engine Dasar (browser dengan fingerprint dan kernel seperti Chrome atau Facebook Android)
FASE 3  -- CAPTCHA dan Human Behavior
FASE 4  -- Publishing Engine
FASE 5  -- AI Hub (Multi-provider) dan Self-Learning Script Engine
FASE 6  -- Electron Packaging (EXE)
FASE 7  -- Web Dashboard (Opsional)

Detail lengkap tiap fase ada di plan.md
```

---

## Sistem Lisensi

Aplikasi ini menggunakan sistem lisensi online wajib:
- Setiap user mendapat License Key unik (format: HKXX-XXXX-XXXX-XXXX)
- Key terikat ke Hardware ID komputer user (1 key = 1 device)
- App melakukan validasi ke server master saat startup dan setiap 30 menit
- Jika server tidak bisa dihubungi, app tidak bisa dijalankan
- Model: Langganan bulanan

---

## Status Proyek

Proyek ini masih dalam fase perencanaan. Development belum dimulai. Semua kode akan ditambahkan setelah perencanaan selesai atau mendapatkan persetujuan dari Bang Hendra.

---

Dibuat: 2026-11-15 | Status: Perencanaan | untuk fblanko dan iqbal
Direvisi: 2026-11-28 | Status: Perencanaan | untuk H.K
