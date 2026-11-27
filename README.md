#  Hand-R A(Alpha)0.1 — Facebook Publisher Bot

> Aplikasi otomasi posting Facebook berbasis anti-detect browser, multi-akun, dengan AI bot (yg berperilaku seperti manusia) — bisa dijual lagi dengan sistem lisensi bulanan.

---

##  Tentang Proyek

**Hand-R A(Alpha)0.1** adalah aplikasi desktop (`.exe`) yang memungkinkan user mengelola banyak akun Facebook sekaligus untuk keperluan publishing konten video secara otomatis. Aplikasi ini dirancang dengan browser sendiri yang meniru fingerprint chrome dan masih dikhususkan untuk workflow Facebook Publisher (untuk platform lainnya akan dibahas setelah proses development app ini untuk platform facebook).

### Masalah yang Diselesaikan
- Mengelola banyak akun Facebook secara manual itu lambat dan berisiko
- Facebook mendeteksi bot dari fingerprint browser yang sama, IP yang tiba-tiba berubah, dan perilaku klik dan scrol yang kaku
- Posting video ke banyak akun butuh waktu lama jika dilakukan manual

### Solusi
Tiap akun mendapat **identitas browser unik**, **proxy sendiri**, dan berperilaku seperti manusia asli — semua berjalan otomatis di background.

---

##  Fitur Utama

| Fitur | Keterangan |
|-------|------------|
| Anti-Detect Browser | Fingerprint unik per akun (Canvas, WebGL, UA, Timezone, dll) |
| Proxy Management | Per-akun, smart GeoIP selection, kill-switch otomatis, max 3-5 bot per wilayah |
| Login Otomatis | Username, password, 2FA (TOTP/email) |
| CAPTCHA Handler | AI solver otomatis → fallback manual jika gagal (~30% kemungkinan manual) |
| Publishing Engine | Input link video / upload file → preview → posting otomatis |
| Multi-AI Support | Gemini, OpenAI, Grok, Claude, Custom self-hosted (switchable) |
| Multi-Akun | Jalankan banyak akun paralel dengan proxy berbeda |
| Scheduler | Jadwalkan posting dengan interval acak seperti manusia |
| Sistem Lisensi | Aktivasi key bulanan `HKXX-XXXX-XXXX-XXXX`, validasi online ke server master |
| Tiered Automation | Script untuk aksi rutin (0 token), AI hanya untuk caption & CAPTCHA |
| Auto-Slot System | Baca layar & hardware → hitung kapasitas optimal → round-robin otomatis |
| Human Touch Sim | Sentuhan Gaussian random, drift jari, double-tap natural |

---

##  Alur Kerja User

```
SETUP (1x)
─────────────────────────────────
1. Input License Key → validasi ke server (khusus app yg dijual)
2. Input akun: username + password + 2FA + email terdaftar
   + link email temporary + ID admin + link komentar wajib (spin syntax)
3. Assign wilayah proxy ke akun (dipilih otomatis oleh bot)
   • 1 wilayah max 3–5 bot dengan IP berbeda
   • Web server koordinasi cegah IP duplikat lintas komputer (1 bot tidak akan pernah mengganti atau menghapus wilayahnya sampai akun mati/ chekpoint dan akan digantikan dengan bot lain)
4. App login otomatis → CAPTCHA? → AI solve → gagal? → manual


SESI BOT (tiap sesi, durasi 15–45 menit random)
─────────────────────────────────────────────────
App baca layar & hardware → hitung slot optimal → atur giliran akun

[WARM-UP 10–30 menit — bot mondar-mandir dulu]
  1. Scroll reels publik + like (double tap / pilih emot, bukan semua di-like)
     → Deteksi iklan via DOM (gratis, 0 token) → jika iklan, skip
  2. Scroll beranda
  3. Lihat profil publik (teman, foto, info)
  4. Balas 1–5 chat (template spin syntax, 0 token)
  5. Gabung grup random
  6. Lihat pengaturan FB

[PRIORITY TASK — diselipkan natural di tengah warm-up]
  → Add admin, ubah setting, dll
  → Dibungkus aktivitas: scroll → [PRIORITY] → scroll lagi

[POSTING]
  → Bot pilih akun & waktu terbaik (koordinasi via web server)
  → Download video dari link / upload file → preview konfirmasi
  → Generate caption via AI (1x per video, ~400–800 token)
  → Upload & posting ke Facebook

[SETELAH POSTING]
  → Bot masih mondar-mandir sebentar (tidak langsung tutup)
  → Tutup sesi
  → 5–30 menit kemudian buka lagi
  → Komentar di postingan terakhir (spin syntax + link wajib, 0 token)
```

---

##  Arsitektur Eksekusi Bot (Tiered)

```
LEVEL 1 — Pure Script (0 token AI)
  Scroll, navigasi, like, join grup, balas chat, add admin

LEVEL 2 — Script + Logic (0 token AI)
  Deteksi iklan via DOM check
  Random probability untuk like/skip
  Sentuhan Gaussian random (offset, drift, duration)

LEVEL 3 — AI Aktif (pakai token)
  Generate caption untuk posting
  Solve CAPTCHA (hanya jika muncul)
  Analisis halaman tidak dikenal (fallback)

Estimasi: ~4.800 token/hari untuk 5 akun (~$0.0004 pakai Gemini Flash)
```

---

##  Browser: Headful (Tampil di Layar)

```
App baca resolusi layar → hitung berapa window muat
App baca RAM & CPU → hitung kapasitas hardware
MAX_CONCURRENT = min(slotByScreen, slotByHardware)

Layar 1920×1080 → 6 slot (3 kolom × 1 baris)
Layar 1366×768  → 2 slot
Jika akun > slot → round-robin bergiliran otomatis

Tiap window = ukuran HP portrait (390×844)
Tiap window punya cursor virtual & touchscreen sendiri
Tidak saling ganggu antar akun
```

---

## Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────────┐
│                    DESKTOP APP (.EXE)                       │
│                   [Electron + Node.js]                      │
│                                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │   UI Layer  │  │ Browser Pool │  │  License Module   │  │
│  │  (React)    │  │ (Playwright) │  │  (HW ID + Check)  │  │
│  └──────┬──────┘  └──────┬───────┘  └─────────┬─────────┘  │
│         │                │                     │            │
│  ┌──────▼────────────────▼─────────────────────▼─────────┐  │
│  │                  Core Engine (Node.js)                 │  │
│  │  • Account Manager    • Proxy Manager                  │  │
│  │  • Session Manager    • Kill-switch                    │  │
│  │  • Scheduler          • Download Engine (yt-dlp)       │  │
│  │  • Seed Task Engine   • Auto-Slot Calculator           │  │
│  └──────────────────────────┬──────────────────────────┘   │
│                             │                               │
│  ┌──────────────────────────▼──────────────────────────┐   │
│  │               Python Backend (subprocess)            │   │
│  │  • AI Provider Hub    • CAPTCHA Solver               │   │
│  │  • GeoIP Engine       • Behavior Simulator           │   │
│  │  • Human Touch Sim    • DOM Fallback Vision          │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS
          ┌────────────────▼─────────────────┐
          │       SERVER MASTER (VPS)        │
          │  • License API + Admin Dashboard │
          │  • PostgreSQL Database           │
          │  • Web Server (koordinasi proxy) │
          └──────────────────────────────────┘
```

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
| Server Lisensi | Node.js / Python FastAPI di VPS |
| Enkripsi | AES-256 + TLS |
| Distribusi | electron-builder → NSIS installer (.exe) |

---

## Fase Development

```
FASE 1  ── Browser Engine Dasar
FASE 2  ── CAPTCHA & Human Behavior
FASE 3  ── Publishing Engine
FASE 4  ── AI Hub (Multi-provider)
FASE 5  ── Electron Packaging (EXE)
FASE 6  ── Web Dashboard (Opsional)
FASE 7  ── Sistem Lisensi & Proteksi  ← Terakhir, sebelum rilis

> Detail lengkap tiap fase ada di plan.md
```

---

## Sistem Lisensi

Aplikasi ini menggunakan **sistem lisensi online wajib**:
- Setiap user mendapat **License Key** unik (format: `HKXX-XXXX-XXXX-XXXX`)
- Key terikat ke **Hardware ID** komputer user (1 key = 1 device)
- App melakukan **validasi ke server master** saat startup & setiap 30 menit
- Jika server tidak bisa dihubungi → **app tidak bisa dijalankan**
- Model: **Langganan bulanan**

---

##  Status Proyek

> 🚧 **Proyek ini masih dalam fase perencanaan.**
> Development belum dimulai. Semua kode akan ditambahkan setelah perencanaan selesai atau mendapatkan persetujuan dari bang hendra.

---

*Dibuat: 2026-11-15 | Status: Perencanaan* untuk fblanko
*Direvisi: 2026-11-26 | Status: Perencanaan* untuk H.K

> Aplikasi otomasi posting Facebook berbasis anti-detect browser, multi-akun, dengan AI bot (yg berperilaku seperti manusia) — bisa dijual lagi dengan sistem lisensi bulanan.

---

##  Tentang Proyek

**Hand-R A(Alpha)** adalah aplikasi desktop (`.exe`) yang memungkinkan user mengelola banyak akun Facebook sekaligus untuk keperluan publishing konten video secara otomatis. Aplikasi ini dirancang dengan browser sendiri yang meniru fingerprint chrome dan masih dikhususkan untuk workflow Facebook Publisher (untuk platform lainnya akan dibahas setelah proses development app ini untuk platform facebook).

### Masalah yang Diselesaikan
- Mengelola banyak akun Facebook secara manual itu lambat dan berisiko
- Facebook mendeteksi bot dari fingerprint browser yang sama, IP yang tiba-tiba berubah, dan perilaku klik dan scrol yang kaku
- Posting video ke banyak akun butuh waktu lama jika dilakukan manual

### Solusi
Tiap akun mendapat **identitas browser unik**, **proxy sendiri**, dan berperilaku seperti manusia asli — semua berjalan otomatis di background.

---

##  Fitur Utama

| Fitur | Keterangan |
|-------|------------|
|  Anti-Detect Browser | Fingerprint unik per akun (Canvas, WebGL, UA, Timezone, dll) |
|  Proxy Management | Per-akun, smart GeoIP selection, kill-switch otomatis |
|  Login Otomatis | Username, password, 2FA (TOTP/email) | 
| CAPTCHA Handler | AI solver otomatis → fallback manual jika gagal (manusia akan menyelesaikannya manual) kemungkinan mencapai tahap manual sekitar 30%|
|  Publishing Engine | Input link video / upload file → preview → posting otomatis |
|  Multi-AI Support | Gemini, OpenAI, Grok, Claude, Custom self-hosted (switchable) |
|  Multi-Akun | Jalankan banyak akun paralel dengan proxy berbeda |
| Scheduler | Jadwalkan posting dengan interval acak seperti manusia |
| Sistem Lisensi | Aktivasi key bulanan, validasi online ke server master |

---

##  Alur Kerja User

```
SETUP (1x)
─────────────────────────────────
1. Input License Key → validasi ke server (khusus app yg dijual)
2. Input akun: username + password + 2FA + email yg terdaftar dan link untuk mengambil email temporary
3. input informasi: Id admin (akan ditriger ketika view tercapai), link komentar wajib dengan spin syntax random
3. Assign wilayah proxy ke akun (ini dipilih otomatis oleh bot, meskipun berganti-ganti IP tidak akan terdeteksi karena perpindahan wilayah hanya kecil dan ini diatur dan dipilih otomatis oleh bot) untuk 1 wilayah hanya boleh ada 3/5 bot tentunya dengan IP berbeda meskipun memilih wilayah yang sama namun tidak memiliki ip yang sama) (ini akan di atasi oleh webserver berfungsi untuk menghindari Ip sama di komputer berbeda)
4. App login otomatis ke Facebook = CAPTCHA? → AI solve dulu → gagal? → user solve manual


POSTING (tiap sesi)
─────────────────────────────────
1. bot akan memilih akun yang akan posting, bisa diatur manual juga namun rekomendasi tetap akan diberikan oleh bot (bisa diatur berjadwal sesuai pilihan bot yg terorganisir berdasarkan webserver agar tidak ada sesi yg menumpuk)
2. bot masih akan mondar mandir : (sesi ini diatur dari 3-5 menit, dan bisa diatur lagi waktunya)(bot tidak akan pakai jumper link agar menghindari deteksi)
      1.  melihat reels atau postingan publik & like (tidak semua akan di like dan cara like ada beberapa cara seperti ketuk layar 2x atau pilih emot, add 1-5 teman(kadang tidak)),
      2. membalas 1-5 chat (dengan chat aman dan universal tapi masih dengan topik yg sama),
      3. melihat pengaturan facebook dan mengaturnya sesuai dengan perintah user(hanya 1x atau setiap ada perubahan/dijadwalkan termasuk add admin jika diperlukan)
      4. melihat profile publik (melihat daftar teman, foto, dan informasi lainnya).
      5. bergabung di grub random.
      6. scrol-scrol beranda.

3. upload video reels (manual / generate via AI/ tidak pakai capt)
4. setelah upload bot masih akan mondar mandir lagi (pola mondar mandir akan diacak sesuai dengan waktu yang ditentukan dan akan menutup sesi untuk sementara)
5. 5-30 menit kemudian broser akan terbuka lagi dan bot akan mengomentari positngan terahir dengan komentar aman + link wajib
```

---

## Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────────┐
│                    DESKTOP APP (.EXE)                       │
│                   [Electron + Node.js]                      │
│                                                             │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────┐   │
│  │   UI Layer  │  │ Browser Pool │  │  License Module   │   │
│  │  (React)    │  │ (Playwright) │  │  (HW ID + Check)  │   │
│  └──────┬──────┘  └──────┬───────┘  └─────────┬─────────┘   │
│         │                │                    │             │
│  ┌──────▼────────────────▼────────────────────▼──────────┐  │
│  │                  Core Engine (Node.js)                │  │
│  │  • Account Manager    • Proxy Manager                 │  │
│  │  • Session Manager    • Kill-switch                   │  │
│  │  • Scheduler          • Download Engine (yt-dlp)      │  │
│  └──────────────────────────┬────────────────────────────┘  │
│                             │                               │
│  ┌──────────────────────────▼────────────────────────────┐  │
│  │               Python Backend (subprocess)             │  │
│  │  • AI Provider Hub    • CAPTCHA Solver                │  │
│  │  • GeoIP Engine       • Behavior Simulator            │  │
│  └───────────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS
          ┌────────────────▼─────────────────┐
          │       SERVER MASTER (VPS)        │
          │  License API + Admin Dashboard   │
          │  + PostgreSQL Database           │
          └──────────────────────────────────┘
```

---

## Tech Stack

| Layer | Teknologi |
|-------|-----------|
| Desktop App | Electron |
| UI | React + TailwindCSS |
| Browser Automation | Playwright |
| Fingerprint Spoofing | playwright-extra stealth + CDP patches |
| Video Download | yt-dlp (Python) |
| Backend Logic | Python (FastAPI) |
| AI Integration | REST API — Gemini, OpenAI, Grok, Claude, Custom |
| Database Lokal | SQLite |
| Database Server | PostgreSQL |
| Server Lisensi | Node.js / Python FastAPI di VPS |
| Enkripsi | AES-256 + TLS |
| Distribusi | electron-builder → NSIS installer (.exe) |

---

## Fase Development

```
FASE 1  ── Webserver untuk Lisensi & Proteksi & integrasi (khusus backend, memori, dan pemanggilan bot)    
FASE 2  ── Engine Dasar (browser sendiri dengan fingerprint dan kernel sesuai dengan chrome/ apps facebook android)       
FASE 3  ── CAPTCHA & Human Behavior      
FASE 4  ── Publishing Engine            
FASE 5  ── AI Hub (Multi-provider)       
FASE 6  ── Electron Packaging (EXE)      
FASE 7  ── Web Dashboard (Opsional)      

---

##  Sistem Lisensi

Aplikasi ini menggunakan **sistem lisensi online wajib**: 
- Setiap user mendapat **License Key** unik (format: `HKXX-XXXX-XXXX-XXXX`)
- Key terikat ke **Hardware ID** komputer user (1 key = 1 device)
- App melakukan **validasi ke server master** saat startup & setiap 30 menit
- Jika server tidak bisa dihubungi → **app tidak bisa dijalankan**
- Model: **Langganan bulanan**

---
---

##  fungsi utama webserver

1. menjadi memori integrasi proxy
2. penyimpanan task dan cornjob untuk setiap pemanggilan task bot
3. menyimpan informasi profil browser
4. menyimpan memori semua bot dan akan dipelajari olh bot lainnya (khusus bot yang ditandai agar bot akan belajar dari kesalahan atau hasil terbaik sehingga bot tidak akan melakukan kesalahan yang sama dan akan mengikuti pola, setingan, jam, dan pola-pola lainnya dari bot yang berhasil membawa video fyp) 

---

##  Status Proyek

> 🚧 **Proyek ini masih dalam fase perencanaan.**
> Development belum dimulai. Semua kode akan ditambahkan setelah perencanaan selesai atau mendapatkan persetujuan dari bang hendra.

---

*Dibuat: 2026-11-15 | Status: Perencanaan*untuk fblanko & iqbal
*Direvisi: 2026-11-23 | Status: Perencanaan*untuk H.K
