# 🚀 PROJECT PLAN — Facebook Publisher App (Anti-Detect + Bot)

> **Untuk AI lain yang membaca ini:**
> File ini adalah panduan lengkap proyek. Baca dari atas ke bawah untuk memahami konteks, tujuan, keputusan arsitektur, dan tahapan development. File `memori.md` di folder yang sama berisi catatan diskusi tambahan.

---

## 📌 Ringkasan Proyek (TL;DR)

| | |
|---|---|
| **Nama Proyek** | Hand_R_Alpha_01 |
| **Tipe** | Desktop App (`.exe`) + Web Dashboard |
| **Fungsi Utama** | Otomasi posting video ke Facebook, multi-akun, anti-detect |
| **Target User** | Publisher Facebook yang mengelola banyak akun |
| **Model Bisnis** | Lisensi bulanan (key aktivasi + server master wajib terhubung) |
| **Status** | 🔄 Fase Perencanaan |
| **Bahasa** | Node.js (Electron + Playwright) + Python (backend logic) |
| **Platform** | Windows (utama), Web dashboard (sekunder) |

---

## 🎯 Masalah yang Diselesaikan

Facebook mendeteksi bot dari:
- IP yang tiba-tiba berubah lokasi jauh
- Browser fingerprint yang identik antar akun
- Perilaku klik/scroll yang terlalu rapi/kaku
- Login dari device yang tidak dikenal

**Solusi app ini:** Tiap akun punya identitas browser unik, proxy sendiri, dan berperilaku seperti manusia asli.

---

## 👤 Alur Kerja User (Simple & Clean)

```
┌─────────────────────────────────────────────────────────┐
│                    SETUP AWAL (1x)                       │
│                                                          │
│  1. Input License Key → Validasi ke server master        │
│  2. Input akun Facebook:                                 │
│       • Username / Email                                 │
│       • Password                                         │
│       • Kode 2FA (opsional, jika pakai)                 │
│  3. Assign proxy ke akun                                 │
│  4. App login otomatis ke Facebook                       │
│  5. CAPTCHA muncul?                                      │
│       → AI coba solve dulu                               │
│       → Gagal? → Popup ke user untuk solve manual        │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                   POSTING KONTEN                         │
│                                                          │
│  1. User pilih akun mana yang akan posting               │
│  2. User input konten:                                   │
│       • Link video (YouTube/TikTok/dll) → auto download  │
│         + preview konfirmasi sebelum upload              │
│       • ATAU upload file video langsung                  │
│  3. Tambah caption (manual / generate via AI)            │
│  4. Set jadwal atau posting langsung                     │
│  5. App jalankan otomatis di background                  │
└─────────────────────────────────────────────────────────┘
```

---

## 🏗️ Arsitektur Sistem

```
┌──────────────────────────────────────────────────────────────┐
│                    DESKTOP APP (.EXE)                         │
│                   [Electron + Node.js]                        │
│                                                               │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────┐   │
│  │   UI Layer  │  │ Browser Pool │  │  License Module   │   │
│  │  (React)    │  │ (Playwright) │  │  (HW ID + Check)  │   │
│  └──────┬──────┘  └──────┬───────┘  └────────┬──────────┘   │
│         │                │                    │               │
│  ┌──────▼────────────────▼────────────────────▼──────────┐   │
│  │                  Core Engine (Node.js)                  │   │
│  │  • Account Manager    • Proxy Manager                  │   │
│  │  • Session Manager    • Kill-switch                    │   │
│  │  • Scheduler          • Download Engine (yt-dlp)       │   │
│  └──────────────────────────┬───────────────────────────┘    │
│                             │                                  │
│  ┌──────────────────────────▼───────────────────────────┐    │
│  │               Python Backend (subprocess)              │    │
│  │  • AI Provider Hub    • CAPTCHA Solver                │    │
│  │  • GeoIP Engine       • Behavior Simulator            │    │
│  └───────────────────────────────────────────────────────┘    │
│                                                               │
└──────────────────────────┬───────────────────────────────────┘
                           │ HTTPS
          ┌────────────────▼────────────────┐
          │       SERVER MASTER (VPS)        │
          │                                  │
          │  ┌──────────┐  ┌─────────────┐  │
          │  │ License  │  │   Admin     │  │
          │  │   API    │  │  Dashboard  │  │
          │  └──────────┘  └─────────────┘  │
          │  ┌──────────────────────────┐    │
          │  │    PostgreSQL Database   │    │
          │  │  (lisensi, user, log)    │    │
          │  └──────────────────────────┘    │
          └──────────────────────────────────┘
```

---

## 🔐 Sistem Lisensi (Business-Critical)

### Cara Kerja
```
[APP STARTUP]
      │
      ▼
Generate Hardware ID (MAC + CPU ID + Disk Serial)
      │
      ▼
Kirim ke Server: { license_key, hardware_id, app_version }
      │
      ▼
Server cek database:
  ✅ Valid + belum expired + hardware match → LANJUT
  ❌ Expired  → Tampil pesan "Lisensi habis, hubungi admin"
  ❌ HW beda  → Tampil pesan "Lisensi terdaftar di device lain"
  ❌ Server unreachable → APP TIDAK BISA DIBUKA
      │
      ▼
Setiap 30 menit: heartbeat ping ke server (silent di background)
Jika ping gagal 3x berturut-turut → Tampil warning → lock setelah 5 menit
```

### Format License Key
```
HRXX-XXXX-XXXX-XXXX   (contoh: HR01-A3F2-9KL4-MN78)
```

### Tier Lisensi (Rencana)
| Tier | Akun FB | AI Provider | Harga/Bulan |
|------|---------|-------------|-------------|
| Starter | 5 akun | 1 provider | TBD |
| Pro | 20 akun | Semua provider | TBD |
| Business | Unlimited | Semua + Custom AI | TBD |

### Admin Dashboard (Server Master)
- Buat / cabut / perpanjang lisensi
- Lihat hardware ID yang terdaftar per key
- Log aktivitas (kapan app dibuka, dari mana)
- Statistik user aktif

---

## 🧩 Fitur Lengkap per Modul

### 1. Browser Engine (Anti-Detect)
| Fitur | Detail |
|-------|--------|
| Fingerprint spoofing | Canvas, WebGL, AudioContext, Font list, Screen resolution |
| User-Agent | Unik per profil, realistis |
| Timezone & Language | Sesuai lokasi proxy |
| Multi-instance | Tiap akun = Chromium instance terpisah |
| Profil persistent | Cookies, localStorage, session tersimpan |

### 2. Proxy Management
| Fitur | Detail |
|-------|--------|
| Protokol | HTTP, HTTPS, SOCKS4, SOCKS5 |
| Smart selection | Pilih proxy terdekat secara GeoIP dari proxy sebelumnya |
| Kill-switch | Jika koneksi putus → browser langsung ditutup paksa |
| Rotasi | Terjadwal atau trigger manual |
| Provider | User input manual (host:port:user:pass) |

### 3. CAPTCHA Handler
| Skenario | Penanganan |
|----------|------------|
| reCAPTCHA v2 (gambar) | AI vision model → klik otomatis |
| reCAPTCHA v3 (score) | Behavior simulation + token |
| hCaptcha | AI solver + fallback manual |
| FB Checkpoint | Deteksi → notifikasi user → buka jendela manual |
| Sulit / tidak dikenal | **Popup ke user** untuk solve sendiri |

### 4. Publishing Engine
| Fitur | Detail |
|-------|--------|
| Input link video | Download via yt-dlp (YouTube, TikTok, Instagram, dll) |
| Preview konfirmasi | Tampil thumbnail + info video sebelum lanjut |
| Upload file | Drag & drop atau browse file |
| Caption | Manual input atau generate via AI |
| Jadwal | Tanggal + jam spesifik, atau interval otomatis |
| Multi-akun | Post ke banyak akun sekaligus (dengan delay acak antar akun) |

### 5. AI Integration
| Provider | Fungsi |
|----------|--------|
| Google Gemini | Caption generation, CAPTCHA vision |
| OpenAI (GPT-4o) | Caption, analisis konten |
| Grok (xAI) | Caption, reasoning |
| Anthropic (Claude) | Caption, instruksi kompleks |
| Custom self-hosted | Ollama / LM Studio via URL lokal/VPS |
| **Switching** | User bisa ganti provider kapan saja dari Settings |

### 6. Human Behavior Simulation
| Perilaku | Implementasi |
|----------|-------------|
| Delay antar aksi | Random Gaussian (bukan fixed interval) |
| Mouse movement | Kurva Bezier, bukan garis lurus |
| Scroll | Natural, sesekali berhenti seolah membaca |
| Typing | Kecepatan bervariasi, sesekali typo + backspace |
| Session timing | Tidak langsung tutup setelah aksi selesai |

---

## 🛠️ Tech Stack Lengkap

| Layer | Teknologi | Versi Target |
|-------|-----------|-------------|
| Desktop wrapper | Electron | v28+ |
| UI Framework | React + TailwindCSS | Latest |
| Browser automation | Playwright | Latest |
| Stealth/fingerprint | playwright-extra + stealth plugin + CDP | Latest |
| Video download | yt-dlp (Python binary) | Latest |
| AI integration | REST API (semua provider) | — |
| Backend logic | Python (FastAPI / subprocess) | 3.11+ |
| Database lokal | SQLite (via better-sqlite3) | — |
| Database server | PostgreSQL | 15+ |
| Server backend | Node.js (Fastify) atau Python (FastAPI) | TBD |
| GeoIP | MaxMind GeoLite2 atau ip-api.com | — |
| Enkripsi | AES-256 (payload lisensi), TLS (transport) | — |
| Obfuscation | bytenode (JS) + PyInstaller (Python) | — |
| Distribusi | electron-builder → NSIS installer (.exe) | — |

---

## 📅 Fase & Urutan Development

> ⚠️ **Baca ini dulu sebelum mulai coding apapun**
> 💡 Sistem lisensi dipasang **TERAKHIR** — saat testing & development semua fitur bebas tanpa kunci

```
╔══════════════════════════════════════════════════════════╗
║  FASE 1 — Browser Engine Dasar       [DEV / TESTING]    ║
╠══════════════════════════════════════════════════════════╣
║  □ Setup Playwright multi-instance                      ║
║  □ Fingerprint spoofing (Canvas, WebGL, UA, Timezone)   ║
║  □ Proxy per-instance + kill-switch                     ║
║  □ Login Facebook otomatis                              ║
║  □ 2FA handler (TOTP/email)                             ║
║  □ Session & cookie management                          ║
╚══════════════════════════════════════════════════════════╝
                           │
                           ▼
╔══════════════════════════════════════════════════════════╗
║  FASE 2 — CAPTCHA & Human Behavior   [DEV / TESTING]    ║
╠══════════════════════════════════════════════════════════╣
║  □ AI CAPTCHA solver (vision model)                     ║
║  □ Manual CAPTCHA popup fallback                        ║
║  □ Gaussian random delay                                ║
║  □ Bezier mouse movement                                ║
║  □ Natural scroll behavior                              ║
╚══════════════════════════════════════════════════════════╝
                           │
                           ▼
╔══════════════════════════════════════════════════════════╗
║  FASE 3 — Publishing Engine          [DEV / TESTING]    ║
╠══════════════════════════════════════════════════════════╣
║  □ yt-dlp integration (download dari link)              ║
║  □ Preview & konfirmasi video sebelum upload            ║
║  □ Upload video ke Facebook                             ║
║  □ Caption input / AI generate                          ║
║  □ Scheduler / antrian posting                          ║
║  □ Multi-akun parallel posting                          ║
╚══════════════════════════════════════════════════════════╝
                           │
                           ▼
╔══════════════════════════════════════════════════════════╗
║  FASE 4 — AI Hub                     [DEV / TESTING]    ║
╠══════════════════════════════════════════════════════════╣
║  □ Gemini API                                           ║
║  □ OpenAI API                                           ║
║  □ Grok API                                             ║
║  □ Claude API                                           ║
║  □ Custom self-hosted endpoint                          ║
║  □ AI switcher UI di Settings                           ║
╚══════════════════════════════════════════════════════════╝
                           │
                           ▼
╔══════════════════════════════════════════════════════════╗
║  FASE 5 — Electron Packaging (EXE)   [DEV / TESTING]    ║
╠══════════════════════════════════════════════════════════╣
║  □ Bundle semua komponen ke Electron                    ║
║  □ UI/UX polish (React + Tailwind)                      ║
║  □ NSIS installer (.exe)                                ║
║  □ Auto-updater                                         ║
╚══════════════════════════════════════════════════════════╝
                           │
                           ▼
╔══════════════════════════════════════════════════════════╗
║  FASE 6 — Web Dashboard              [OPSIONAL]         ║
╠══════════════════════════════════════════════════════════╣
║  □ Next.js web app                                      ║
║  □ Monitor akun & jadwal dari browser                   ║
║  □ Cocok untuk yang pakai VPS                           ║
╚══════════════════════════════════════════════════════════╝
                           │
                           ▼
╔══════════════════════════════════════════════════════════╗
║  FASE 7 — Sistem Lisensi & Proteksi  [RILIS KE USER]   ║
║                                                         ║
║  ⚠️  DIPASANG TERAKHIR — sebelum dijual ke orang lain   ║
╠══════════════════════════════════════════════════════════╣
║  □ Setup VPS + domain untuk server master               ║
║  □ Buat API validasi lisensi (HTTPS)                    ║
║  □ Database lisensi (PostgreSQL)                        ║
║  □ Admin dashboard (web sederhana)                      ║
║  □ Hardware ID generator di sisi app                    ║
║  □ License check module (startup + heartbeat 30 menit)  ║
║  □ Code obfuscation (bytenode + PyInstaller)            ║
╚══════════════════════════════════════════════════════════╝
```

---

## 📁 Struktur Folder Proyek (Rencana)

```
Hand_R_Alpha_01/
│
├── 📄 plan.md                    ← File ini
├── 📄 memori.md                  ← Catatan diskusi & keputusan
│
├── 📂 app/                       ← Desktop App (Electron)
│   ├── 📂 src/
│   │   ├── 📂 main/              ← Electron main process
│   │   ├── 📂 renderer/          ← React UI
│   │   ├── 📂 browser-engine/    ← Playwright + stealth
│   │   ├── 📂 proxy/             ← Proxy manager + kill-switch
│   │   ├── 📂 license/           ← License check module
│   │   ├── 📂 publisher/         ← Publishing engine
│   │   └── 📂 ai/                ← AI provider hub
│   ├── 📂 python/                ← Python backend scripts
│   │   ├── captcha_solver.py
│   │   ├── behavior_sim.py
│   │   ├── geoip_engine.py
│   │   └── downloader.py         ← yt-dlp wrapper
│   └── 📄 package.json
│
├── 📂 server/                    ← Server Master (VPS)
│   ├── 📂 api/                   ← License validation API
│   ├── 📂 dashboard/             ← Admin web dashboard
│   ├── 📂 database/              ← PostgreSQL schemas & migrations
│   └── 📄 package.json / requirements.txt
│
└── 📂 docs/                      ← Dokumentasi tambahan
```

---

## ❓ Yang Masih Perlu Diputuskan

| Pertanyaan | Status |
|------------|--------|
| VPS sudah ada? Provider apa? | ⏳ Menunggu user |
| Akun Facebook test | ⏳ Menunggu user |
| Nama aplikasi final | ⏳ TBD |
| Harga lisensi per tier | ⏳ TBD |
| Payment gateway (Midtrans/manual transfer) | ⏳ TBD |
| Jumlah instance browser max per user | ⏳ TBD |

---

## 📞 Konteks untuk AI Lain

Jika kamu (AI) membaca file ini untuk melanjutkan pekerjaan:

1. **Jangan mulai Fase 2 sebelum Fase 1 selesai** — lisensi harus ada dulu
2. Semua keputusan arsitektur ada di tabel "Tech Stack" di atas — jangan ganti tanpa konfirmasi user
3. User adalah **owner/developer** proyek ini yang ingin **menjual** aplikasi ini ke orang lain
4. Fingerprint spoofing level: **menengah-tinggi** (bukan fork Chromium penuh)
5. CAPTCHA: AI dulu → fallback manual (jangan skip fallback manual)
6. Browser instance test awal: **5 akun**

---

*Dibuat: 2026-11-24 | Versi: 1.0*
