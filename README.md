#  Hand-R A(Alpha)0.1 — Facebook Publisher Bot

> Aplikasi otomasi posting Facebook berbasis anti-detect browser, multi-akun, dengan integrasi AI — dijual dengan sistem lisensi bulanan.

---

##  Tentang Proyek

**Hand-R Alpha** adalah aplikasi desktop (`.exe`) yang memungkinkan user mengelola banyak akun Facebook sekaligus untuk keperluan publishing konten video secara otomatis. Aplikasi ini dirancang layaknya GoLogin / IX Browser namun dikhususkan untuk workflow Facebook Publisher.

### Masalah yang Diselesaikan
- Mengelola banyak akun Facebook secara manual itu lambat dan berisiko
- Facebook mendeteksi bot dari fingerprint browser yang sama, IP yang tiba-tiba berubah, dan perilaku klik yang kaku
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
| CAPTCHA Handler | AI solver otomatis → fallback manual jika gagal |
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
1. Input License Key → validasi ke server
2. Input akun: username + password + 2FA
3. Assign proxy ke akun
4. App login otomatis ke Facebook
5. CAPTCHA? → AI solve dulu → gagal? → user solve manual

POSTING (tiap sesi)
─────────────────────────────────
1. Pilih akun yang akan posting
2. Input konten:
   • Link video → app download + preview konfirmasi
   • Upload file video langsung
3. Tambah caption (manual / generate via AI)
4. Set jadwal atau posting langsung
5. App jalankan di background ✅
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
FASE 1  ── Server Lisensi & Proteksi      
FASE 2  ── Browser Engine Dasar         
FASE 3  ── CAPTCHA & Human Behavior      
FASE 4  ── Publishing Engine            
FASE 5  ── AI Hub (Multi-provider)       
FASE 6  ── Electron Packaging (EXE)      
FASE 7  ── Web Dashboard (Opsional)      

> Detail lengkap tiap fase ada di [`plan.md`](./plan.md)

---

##  Sistem Lisensi

Aplikasi ini menggunakan **sistem lisensi online wajib**:
- Setiap user mendapat **License Key** unik (format: `HRXX-XXXX-XXXX-XXXX`)
- Key terikat ke **Hardware ID** komputer user (1 key = 1 device)
- App melakukan **validasi ke server master** saat startup & setiap 30 menit
- Jika server tidak bisa dihubungi → **app tidak bisa dijalankan**
- Model: **Langganan bulanan**

---

##  Status Proyek

> 🚧 **Proyek ini masih dalam fase perencanaan.**
> Development belum dimulai. Semua kode akan ditambahkan setelah perencanaan selesai atau mendapatkan persetujuan dari bang hendra.

---

*Dibuat: 2026-11-15 | Status: Perencanaan*untuk fblanko
*Direvisi: 2026-11-23 | Status: Perencanaan*untuk H.K
