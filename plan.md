# 🚀 PROJECT PLAN — Facebook Publisher App (Anti-Detect + Bot)

> **Untuk AI lain yang membaca ini:**
> File ini adalah panduan lengkap proyek. Baca dari atas ke bawah untuk memahami konteks, tujuan, keputusan arsitektur, dan tahapan development. File `memori.md` di folder yang sama berisi catatan diskusi tambahan.

---

## 📌 Ringkasan Proyek (TL;DR)

| | |
|---|---|
| **Nama Proyek** | Hand-R A(Alpha)0.1 |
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
SETUP (1x)
─────────────────────────────────────────────────────
1. Input akun Facebook: username + password + 2FA
2. Assign proxy ke akun
3. App login otomatis ke Facebook
4. CAPTCHA? → AI solve dulu → gagal? → user solve manual

POSTING (tiap sesi)
─────────────────────────────────────────────────────
1. Pilih akun yang akan posting
2. Input konten:
   • Link video → app download + preview konfirmasi
   • Upload file video langsung
3. Tambah caption (manual / generate via AI)
4. Set jadwal atau posting langsung
5. App jalankan di background ✅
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
└──────────────────────────┬───────────────────────────────────┘
                           │ HTTPS
          ┌────────────────▼────────────────┐
          │       SERVER MASTER (VPS)        │
          │  License API + Admin Dashboard   │
          │  + PostgreSQL Database           │
          └──────────────────────────────────┘
```

---

## 🛠️ Tech Stack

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

## 📅 URUTAN FASE

```
FASE 1  ── Browser Engine Dasar        ← MULAI DARI SINI
FASE 2  ── CAPTCHA & Human Behavior
FASE 3  ── Publishing Engine
FASE 4  ── AI Hub
FASE 5  ── Electron Packaging (EXE)
FASE 6  ── Web Dashboard (Opsional)
FASE 7  ── Sistem Lisensi              ← TERAKHIR, sebelum rilis ke user
```

> 💡 Lisensi dipasang paling akhir. Selama development & testing = bebas tanpa kunci.

---
---

# 📋 DETAIL RENCANA PER FASE

---

## FASE 1 — Browser Engine Dasar

> **Tujuan:** App bisa login ke Facebook otomatis dengan identitas browser unik per akun dan proxy masing-masing.
> **Prasyarat:** Node.js terinstall, akun Facebook test tersedia.

### 1.1 Setup Proyek Node.js

| Tugas | Detail |
|-------|--------|
| Init project | `npm init` di folder `app/` |
| Install Playwright | `npm install playwright playwright-extra puppeteer-extra-plugin-stealth` |
| Install dependency | `npm install better-sqlite3 node-fetch dotenv` |
| Struktur folder | Buat folder `src/main`, `src/browser-engine`, `src/proxy`, `src/accounts` |
| Config file | Buat `config.json` untuk setting global (timeout, delay, dll) |

### 1.2 Fingerprint Spoofing

Tiap akun harus punya identitas browser yang berbeda dan realistis.

| Komponen Fingerprint | Cara Spoof | Library |
|---------------------|-----------|---------|
| User-Agent | Random UA dari database UA nyata | `ua-parser-js` |
| Canvas fingerprint | Inject noise kecil ke pixel rendering | `puppeteer-extra-plugin-stealth` |
| WebGL fingerprint | Spoof renderer & vendor string | CDP + custom script inject |
| AudioContext | Tambah noise kecil ke output audio | Custom JS inject |
| Screen resolution | Set per profil (1366x768, 1920x1080, dll) | Playwright `viewport` |
| Timezone | Sesuaikan dengan lokasi proxy | `Intl.DateTimeFormat` spoof |
| Language | Set header `Accept-Language` sesuai proxy | Playwright `locale` |
| Platform | Windows / Mac tergantung UA | CDP override |
| Font list | Batasi/randomize font yang ter-expose | Custom JS inject |

**Flow fingerprint generation:**
```
Buat Profil Baru
      │
      ▼
Generate semua nilai fingerprint secara random (tapi realistis)
      │
      ▼
Simpan ke database lokal (SQLite) — profil ini PERMANEN per akun
      │
      ▼
Setiap kali browser dibuka → load fingerprint yang sama
(konsistensi = kunci agar FB tidak curiga)
```

### 1.3 Multi-Instance Browser

```
AccountManager
      │
      ├── Akun A → BrowserInstance_A (profil A, proxy A, fingerprint A)
      ├── Akun B → BrowserInstance_B (profil B, proxy B, fingerprint B)
      └── Akun C → BrowserInstance_C (profil C, proxy C, fingerprint C)
```

| Tugas | Detail |
|-------|--------|
| Browser pool | Kelola daftar instance yang sedang aktif |
| Profil persistent | Simpan `userDataDir` per akun (cookies, localStorage) |
| Max instance | Configurable — default 5, bisa dinaikkan sesuai RAM |
| Instance lifecycle | Open → Login → Idle/Active → Close |

### 1.4 Proxy Per-Instance

| Tugas | Detail |
|-------|--------|
| Format input | `host:port:username:password` |
| Protokol | HTTP, HTTPS, SOCKS5 |
| Assign ke akun | 1 akun = 1 proxy tetap (tidak berubah-ubah) |
| Validasi proxy | Cek koneksi proxy sebelum buka browser |
| Simpan di DB | Proxy tersimpan per profil akun |

### 1.5 Kill-Switch Jaringan

> Jika koneksi internet putus sebelum proxy terhubung = IP asli bisa bocor → BAHAYA

```
[Monitor koneksi berjalan di background]
      │
      ├── Koneksi OK → lanjut normal
      │
      └── Koneksi PUTUS
              │
              ▼
        Langsung tutup semua browser instance
              │
              ▼
        Log event "killed: network lost"
              │
              ▼
        Tampil notifikasi ke user
              │
              ▼
        Tunggu koneksi kembali → tanyakan user: "Buka ulang browser?"
```

| Tugas | Detail |
|-------|--------|
| Network monitor | Ping setiap 5 detik ke server kecil (misalnya 1.1.1.1) |
| Kill trigger | Jika 2x ping berturut-turut gagal → kill semua instance |
| Recovery | Setelah koneksi kembali → notifikasi user, biarkan user yang putuskan buka ulang |

### 1.6 Login Facebook Otomatis

```
Buka browser instance dengan fingerprint & proxy
      │
      ▼
Navigasi ke facebook.com
      │
      ▼
Isi email/username → delay acak → isi password → delay acak → klik login
      │
      ▼
Deteksi hasil:
  ✅ Berhasil → simpan session/cookie → tandai akun "aktif"
  ⚠️ CAPTCHA muncul → lempar ke modul CAPTCHA Handler (Fase 2)
  ❌ Password salah → notifikasi user
  ❌ Akun terkunci → notifikasi user + tandai akun "bermasalah"
```

| Tugas | Detail |
|-------|--------|
| Selector FB | Cari elemen input email, password, tombol login (robust, tidak hardcode 1 selector) |
| Typing simulation | Ketik karakter satu per satu dengan delay acak (bukan `fill()` langsung) |
| Session simpan | Setelah login sukses, export cookies → simpan ke SQLite |
| Re-use session | Buka browser berikutnya → inject cookies dulu (tidak perlu login ulang) |
| Deteksi expired | Jika FB redirect ke login page padahal sudah ada session → trigger login ulang |

### 1.7 2FA Handler

| Tipe 2FA | Penanganan |
|----------|-----------|
| TOTP (Google Authenticator) | User input secret key saat setup → app generate kode otomatis |
| Email OTP | Deteksi halaman OTP → notifikasi user untuk input kode manual |
| SMS OTP | Notifikasi user untuk input kode manual |
| Trusted device prompt | Klik "Percayai perangkat ini" otomatis |

### 1.8 Database Lokal (SQLite)

**Tabel yang dibuat di Fase 1:**

```sql
-- Profil akun
CREATE TABLE accounts (
  id INTEGER PRIMARY KEY,
  email TEXT,
  password TEXT ENCRYPTED,
  totp_secret TEXT ENCRYPTED,
  proxy_id INTEGER,
  fingerprint_id INTEGER,
  status TEXT,  -- active, locked, checkpoint, error
  last_login DATETIME,
  cookies TEXT  -- JSON string
);

-- Profil fingerprint
CREATE TABLE fingerprints (
  id INTEGER PRIMARY KEY,
  account_id INTEGER,
  user_agent TEXT,
  screen_width INTEGER,
  screen_height INTEGER,
  timezone TEXT,
  language TEXT,
  webgl_vendor TEXT,
  webgl_renderer TEXT,
  canvas_noise REAL,
  audio_noise REAL
);

-- Proxy
CREATE TABLE proxies (
  id INTEGER PRIMARY KEY,
  host TEXT,
  port INTEGER,
  username TEXT,
  password TEXT ENCRYPTED,
  protocol TEXT,  -- http, socks5
  country TEXT,
  city TEXT,
  lat REAL,
  lon REAL,
  last_check DATETIME,
  status TEXT  -- active, dead
);
```

### ✅ Checklist Fase 1 Selesai

- [ ] Node.js project terbentuk dengan dependency terinstall
- [ ] Fingerprint spoofing berjalan (Canvas, WebGL, UA, Timezone, Language)
- [ ] Multi-instance browser bisa dibuka bersamaan (5 instance test)
- [ ] Proxy per-instance berjalan dan tervalidasi
- [ ] Kill-switch berjalan saat jaringan diputus
- [ ] Login Facebook otomatis berhasil (setidaknya 1 akun)
- [ ] Session/cookie tersimpan dan bisa dipakai ulang
- [ ] 2FA TOTP berjalan otomatis
- [ ] Database SQLite terbentuk dengan struktur tabel yang benar

---

## FASE 2 — CAPTCHA & Human Behavior

> **Tujuan:** App bisa melewati CAPTCHA secara otomatis dan bergerak seperti manusia.
> **Prasyarat:** Fase 1 selesai.

### 2.1 Deteksi CAPTCHA

Sebelum solve, harus bisa deteksi dulu jenis CAPTCHA apa yang muncul.

| Jenis CAPTCHA | Cara Deteksi | Prioritas |
|--------------|-------------|----------|
| reCAPTCHA v2 (kotak centang) | Cari iframe `recaptcha` | Tinggi |
| reCAPTCHA v2 (pilih gambar) | Deteksi elemen `.rc-imageselect` | Tinggi |
| reCAPTCHA v3 (invisible) | Pantau score dari response | Menengah |
| hCaptcha | Cari iframe `hcaptcha.com` | Tinggi |
| FB Checkpoint | URL mengandung `checkpoint` | Tinggi |
| FB Confirm Identity | Deteksi halaman verifikasi foto | Menengah |

### 2.2 AI CAPTCHA Solver

```
CAPTCHA terdeteksi
      │
      ▼
Screenshot area CAPTCHA
      │
      ▼
Kirim ke AI vision model (Gemini Vision / GPT-4o)
Prompt: "Ini CAPTCHA. Identifikasi semua [gambar target].
         Kembalikan koordinat kotak yang harus diklik."
      │
      ▼
AI kembalikan jawaban
      │
      ▼
Klik koordinat yang diberikan AI (dengan delay acak)
      │
      ▼
Verifikasi apakah CAPTCHA selesai
  ✅ Selesai → lanjut
  ❌ Gagal → coba 1x lagi → masih gagal → fallback manual
```

| Tugas | Detail |
|-------|--------|
| Screenshot module | Tangkap hanya area CAPTCHA (bukan full page) |
| AI prompt template | Buat prompt yang tepat per jenis CAPTCHA |
| Retry logic | Max 2x percobaan AI, lalu fallback |
| Logging | Simpan log setiap CAPTCHA encounter (berhasil/gagal) |

### 2.3 Manual CAPTCHA Fallback

Jika AI gagal solve:

```
Popup muncul di UI:
┌────────────────────────────────────────────┐
│  ⚠️  CAPTCHA perlu diselesaikan manual      │
│                                            │
│  Akun: user@email.com                      │
│  [Tampilkan browser akun ini]              │
│                                            │
│  Selesaikan CAPTCHA lalu klik:             │
│  [✅ Sudah Selesai]  [⏭ Skip akun ini]     │
└────────────────────────────────────────────┘
```

| Tugas | Detail |
|-------|--------|
| Popup UI | Modal di Electron yang tampil saat CAPTCHA gagal di-AI |
| Buka browser visible | Tampilkan browser instance yang biasanya headless |
| Tunggu konfirmasi | App pause untuk akun ini, akun lain tetap jalan |
| Timeout | Jika 5 menit tidak ada respons → skip akun ini |

### 2.4 Human Behavior Simulation

> Ini yang membedakan bot terdeteksi vs tidak terdeteksi.

**A. Random Delay (Gaussian Distribution)**

```javascript
// Bukan ini (terlalu kaku):
await page.waitForTimeout(2000);

// Tapi ini (seperti manusia):
function humanDelay(min, max) {
  // Gaussian random — kebanyakan nilai di tengah, jarang di ekstrem
  const mean = (min + max) / 2;
  const std = (max - min) / 6;
  return Math.max(min, Math.min(max, gaussianRandom(mean, std)));
}
await page.waitForTimeout(humanDelay(800, 3000));
```

**B. Mouse Movement (Kurva Bezier)**

```
Dari titik A ke titik B:
- Bukan garis lurus langsung
- Pakai kurva Bezier dengan 2 control point random
- Kecepatan tidak konstan (kadang lambat, kadang cepat)
- Sesekali "tersendat" sebentar di tengah jalan
```

**C. Typing Simulation**

```
Mengetik "Hello@gmail.com":
- Tiap karakter punya delay berbeda (30-150ms)
- Sesekali typo + backspace (simulasi salah ketik)
- Jeda lebih panjang setelah karakter khusus (@, .)
- Kadang pause sebentar di tengah kata seolah berpikir
```

**D. Scroll Behavior**

```
- Scroll tidak langsung ke bawah penuh
- Scroll sedikit → berhenti → scroll lagi
- Sesekali scroll ke atas sebentar (seperti membaca ulang)
- Kecepatan scroll bervariasi
```

**E. Session Timing**

```
- Setelah aksi selesai: jangan langsung tutup
- "Baca" halaman sebentar (2-10 detik random)
- Pindah tab sesekali (jika multi-tab)
- Jangan langsung logout setelah posting
```

| Tugas | Detail |
|-------|--------|
| `humanDelay(min, max)` | Fungsi utility Gaussian delay |
| `moveMouse(from, to)` | Fungsi gerak mouse Bezier |
| `humanType(text)` | Fungsi ketik dengan typo simulation |
| `humanScroll(direction)` | Fungsi scroll natural |
| `thinkingPause()` | Jeda acak seolah user sedang berpikir |

### 2.5 GeoIP Smart Proxy Selection

> Saat akun perlu ganti proxy, pilih yang paling dekat lokasinya.

```
Proxy saat ini: Jakarta, Indonesia (-6.2, 106.8)
      │
      ▼
Hitung jarak ke semua proxy yang tersedia (Haversine formula)
      │
      ▼
Urutkan dari yang paling dekat
      │
      ▼
Pilih dari 3 teratas secara random (tidak selalu yang paling dekat)
      │
      ▼
Validasi proxy masih hidup → gunakan
```

| Tugas | Detail |
|-------|--------|
| GeoIP database | Pakai ip-api.com (gratis) atau MaxMind GeoLite2 (offline) |
| Haversine formula | Hitung jarak dua koordinat di bumi |
| Proxy health check | Ping proxy sebelum assign |
| Cooldown | Proxy yang baru dipakai tidak langsung dipakai akun lain |

### ✅ Checklist Fase 2 Selesai

- [ ] Deteksi semua jenis CAPTCHA umum
- [ ] AI CAPTCHA solver berjalan (minimal reCAPTCHA v2 gambar)
- [ ] Manual fallback popup muncul saat AI gagal
- [ ] `humanDelay()` dipakai di semua aksi browser
- [ ] Mouse movement pakai kurva Bezier
- [ ] Typing simulation dengan typo natural
- [ ] Scroll behavior natural
- [ ] Smart proxy selection berdasarkan GeoIP jalan

---

## FASE 3 — Publishing Engine

> **Tujuan:** App bisa posting video ke Facebook dari link atau file upload.
> **Prasyarat:** Fase 1 & 2 selesai.

### 3.1 Input Video dari Link

```
User input link (YouTube/TikTok/Instagram/dll)
      │
      ▼
Validasi URL (apakah bisa didownload?)
      │
      ▼
Ambil metadata dulu (judul, durasi, thumbnail) — tanpa download penuh
      │
      ▼
Tampilkan preview ke user:
  ┌──────────────────────────────────────┐
  │  📹 Judul: "Video Lucu Kucing"       │
  │  ⏱  Durasi: 1:23                    │
  │  📐 Resolusi: 1080p                  │
  │  💾 Estimasi ukuran: ~45 MB          │
  │                                      │
  │  [✅ Ya, Download]  [❌ Batal]        │
  └──────────────────────────────────────┘
      │
      ▼ (jika konfirmasi)
Download video via yt-dlp
      │
      ▼
Simpan ke folder temp lokal
      │
      ▼
Lanjut ke proses posting
```

| Tugas | Detail |
|-------|--------|
| yt-dlp integration | Panggil yt-dlp binary dari Python subprocess |
| Metadata fetch | `yt-dlp --dump-json URL` tanpa download |
| Download progress | Tampilkan progress bar di UI |
| Format pilihan | Download kualitas terbaik, max 1080p |
| Platform support | YouTube, TikTok, Instagram, Facebook, Twitter/X, dll |
| Temp folder | Simpan di `app/temp/downloads/` — hapus setelah upload selesai |

### 3.2 Input Video dari File Upload

| Tugas | Detail |
|-------|--------|
| File picker | Dialog buka file (Electron `dialog.showOpenDialog`) |
| Format support | MP4, MOV, AVI, MKV, WebM |
| Validasi ukuran | Facebook max ~4GB per video |
| Preview lokal | Tampilkan thumbnail + info file sebelum upload |

### 3.3 Upload Video ke Facebook

```
Video siap (dari download atau upload file)
      │
      ▼
Buka halaman buat postingan Facebook
      │
      ▼
Klik "Foto/Video" → pilih file video
      │
      ▼
Tunggu upload selesai (pantau progress bar di halaman FB)
      │
      ▼
Isi caption (manual / dari AI)
      │
      ▼
Set audience (Publik / Teman / dll) — sesuai setting akun
      │
      ▼
Klik "Posting"
      │
      ▼
Verifikasi posting berhasil (cek URL post baru muncul)
      │
      ▼
Simpan log: akun mana, posting apa, kapan, URL post
```

| Tugas | Detail |
|-------|--------|
| File input selector | Inject file ke `<input type="file">` Facebook |
| Upload monitor | Pantau persentase upload dari halaman FB |
| Timeout handling | Jika upload gagal dalam 30 menit → retry 1x → notifikasi error |
| Caption input | Simulasi human typing di textarea caption |
| Post verification | Setelah posting, ambil URL post untuk log |

### 3.4 Caption Generator

| Mode | Detail |
|------|--------|
| Manual | User ketik caption sendiri di UI |
| AI Generate | Kirim judul/deskripsi video ke AI → AI buat caption |
| Template | User buat template dengan variabel: `{judul}`, `{hashtag}`, `{tanggal}` |
| Hashtag | Tambah hashtag otomatis (manual atau AI suggest) |

### 3.5 Scheduler (Penjadwal Posting)

```
User set jadwal:
  - Tanggal & jam spesifik: "Post tanggal 25 Nov jam 19.00"
  - Interval: "Post setiap 6 jam"
  - Acak dalam range: "Post antara jam 08.00-12.00"
      │
      ▼
Simpan ke database (antrian posting)
      │
      ▼
Background scheduler cek setiap menit
      │
      ├── Belum waktunya → skip
      └── Sudah waktunya → jalankan posting
```

| Tugas | Detail |
|-------|--------|
| Antrian DB | Tabel `post_queue` di SQLite |
| Scheduler loop | `setInterval` check tiap 60 detik |
| Delay antar akun | Jika posting ke banyak akun sekaligus → delay acak 5-30 menit antar akun |
| Status tracking | pending → running → done / error |
| Retry | Jika gagal → retry 2x dengan delay |

### 3.6 Multi-Akun Parallel Posting

```
Post ke 5 akun:
  Akun A → mulai posting jam 10.00
  Akun B → mulai posting jam 10.07 (delay acak +7 menit)
  Akun C → mulai posting jam 10.19 (delay acak +12 menit)
  Akun D → mulai posting jam 10.28 (delay acak +9 menit)
  Akun E → mulai posting jam 10.41 (delay acak +13 menit)
```

> Jangan posting semua akun secara bersamaan persis — ini mencurigakan!

### 3.7 Database Fase 3

```sql
-- Antrian posting
CREATE TABLE post_queue (
  id INTEGER PRIMARY KEY,
  account_id INTEGER,
  video_path TEXT,
  video_url TEXT,       -- source link jika dari download
  caption TEXT,
  scheduled_at DATETIME,
  status TEXT,          -- pending, running, done, error
  post_url TEXT,        -- URL hasil posting
  created_at DATETIME,
  error_msg TEXT
);

-- Log posting
CREATE TABLE post_logs (
  id INTEGER PRIMARY KEY,
  account_id INTEGER,
  post_queue_id INTEGER,
  action TEXT,
  detail TEXT,
  timestamp DATETIME
);
```

### ✅ Checklist Fase 3 Selesai

- [ ] Download video dari link (YouTube, TikTok minimal) berjalan
- [ ] Preview video sebelum posting tampil di UI
- [ ] Upload file video dari komputer berjalan
- [ ] Upload video ke Facebook berhasil (1 akun test)
- [ ] Caption manual dan AI generate berjalan
- [ ] Scheduler berjalan (post di waktu yang ditentukan)
- [ ] Multi-akun posting dengan delay acak antar akun
- [ ] Log posting tersimpan di database

---

## FASE 4 — AI Hub (Multi-Provider)

> **Tujuan:** App bisa pakai berbagai AI provider, bisa diganti-ganti oleh user.
> **Prasyarat:** Fase 1–3 selesai.

### 4.1 Arsitektur AI Hub

```
AIHub (abstraction layer)
      │
      ├── GeminiProvider    → Google Gemini API
      ├── OpenAIProvider    → OpenAI GPT-4o API
      ├── GrokProvider      → xAI Grok API
      ├── ClaudeProvider    → Anthropic Claude API
      └── CustomProvider    → Self-hosted (Ollama/LM Studio)
```

Semua provider punya interface yang sama:
```javascript
interface AIProvider {
  generateCaption(videoInfo) → string
  solveCaptcha(imageBase64) → answer
  generateReply(context) → string  // untuk fitur komen (nanti)
  chat(messages) → string
}
```

### 4.2 Konfigurasi per Provider

| Provider | Yang Perlu Diisi User |
|----------|----------------------|
| Google Gemini | API Key |
| OpenAI | API Key |
| Grok (xAI) | API Key |
| Anthropic Claude | API Key |
| Custom self-hosted | URL endpoint + API Key (opsional) |

### 4.3 AI Settings UI

```
┌─────────────────────────────────────────────────────┐
│  🤖 AI Settings                                      │
│                                                      │
│  Provider Aktif:  [▼ Google Gemini          ]        │
│                                                      │
│  ── Google Gemini ──────────────────────────         │
│  API Key: [●●●●●●●●●●●●●●●●●●●] [👁] [Test]         │
│                                                      │
│  ── OpenAI ─────────────────────────────────         │
│  API Key: [________________________________] [Test]  │
│                                                      │
│  ── Grok (xAI) ─────────────────────────────         │
│  API Key: [________________________________] [Test]  │
│                                                      │
│  ── Anthropic Claude ───────────────────────         │
│  API Key: [________________________________] [Test]  │
│                                                      │
│  ── Custom AI ──────────────────────────────         │
│  URL:     [http://localhost:11434/api      ]         │
│  API Key: [opsional________________________]         │
│                                                      │
│  [💾 Simpan]                                         │
└─────────────────────────────────────────────────────┘
```

### 4.4 Fallback Chain

```
Pakai Gemini → gagal/quota habis
      │
      ▼
Coba OpenAI → gagal
      │
      ▼
Coba Claude → berhasil ✅
```

User bisa set urutan fallback.

### 4.5 Fungsi AI yang Dipakai di App

| Fungsi | Detail |
|--------|--------|
| Caption generator | Generate caption dari judul/deskripsi video |
| CAPTCHA solver | Analisis gambar CAPTCHA dan berikan jawaban |
| Hashtag suggester | Suggest hashtag relevan dari konten video |
| Comment reply | (Fase lebih lanjut) Auto reply komentar |

### 4.6 Penyimpanan API Key

> API key harus dienkripsi, tidak disimpan plain text!

```
API key user → enkripsi AES-256 dengan kunci dari Hardware ID
      │
      ▼
Simpan ke SQLite (encrypted)
      │
      ▼
Saat dipakai → decrypt on-the-fly → kirim ke API
```

### ✅ Checklist Fase 4 Selesai

- [ ] Semua 5 provider terintegrasi (Gemini, OpenAI, Grok, Claude, Custom)
- [ ] AI switcher di UI berjalan
- [ ] Caption generator dari semua provider berjalan
- [ ] CAPTCHA solver dari Fase 2 terhubung ke AI Hub ini
- [ ] API key tersimpan terenkripsi
- [ ] Test connection per provider berjalan
- [ ] Fallback chain berjalan

---

## FASE 5 — Electron Desktop App (EXE)

> **Tujuan:** Semua fitur dibungkus jadi aplikasi desktop Windows yang bisa diinstall.
> **Prasyarat:** Fase 1–4 selesai dan semua fitur berjalan stabil.

### 5.1 Struktur Electron

```
Main Process (Node.js)          Renderer Process (React)
─────────────────────           ────────────────────────
• Kelola browser instances      • Tampilkan UI
• Jalankan Python scripts       • Form input data akun
• Akses file system             • Dashboard status akun
• IPC handler                   • Log viewer
• Tray icon                     • Settings panel
```

### 5.2 Halaman UI yang Dibutuhkan

| Halaman | Konten |
|---------|--------|
| Dashboard | Status semua akun (aktif/idle/error), ringkasan aktivitas |
| Accounts | Daftar akun, tambah/edit/hapus akun, status per akun |
| Proxies | Daftar proxy, tambah/import, test koneksi, assign ke akun |
| Publisher | Input video (link/file), pilih akun, caption, jadwal |
| Queue | Antrian posting, status per post, cancel/retry |
| Logs | Log aktivitas real-time, filter per akun |
| Settings | AI provider, general settings, about |

### 5.3 Tray Icon

```
App minimize ke system tray
      │
      ├── Klik kiri → buka/tutup window
      └── Klik kanan → menu:
              ├── Open App
              ├── Status: X akun aktif
              ├── Pause semua
              └── Quit
```

### 5.4 IPC Communication

```
Renderer (React) ←──────────────────→ Main (Node.js)
                   ipcRenderer/ipcMain
                   
Contoh:
React klik "Login Akun"
  → ipcRenderer.invoke('account:login', {id: 1})
  → Main process jalankan Playwright login
  → Kirim balik status: {success: true}
  → React update UI
```

### 5.5 Packaging & Distribusi

| Tugas | Detail |
|-------|--------|
| `electron-builder` config | Setup `package.json` untuk build |
| Icon app | Buat icon `.ico` untuk Windows |
| NSIS installer | Build setup `.exe` yang bisa diinstall |
| Bundling Python | Pakai PyInstaller bundle Python scripts ke `.exe` |
| Auto-updater | Pakai `electron-updater` untuk update otomatis |
| Signing | (Opsional) Code signing agar tidak di-flag antivirus |

### 5.6 Keamanan Dasar

| Aspek | Implementasi |
|-------|-------------|
| Data sensitif | Enkripsi AES-256 sebelum simpan |
| IPC validation | Validasi semua input dari renderer sebelum eksekusi |
| Context isolation | Aktifkan `contextIsolation: true` di Electron |
| No remote module | Nonaktifkan `enableRemoteModule` |

### ✅ Checklist Fase 5 Selesai

- [ ] Semua halaman UI terbentuk dan fungsional
- [ ] IPC communication antara React dan Node.js berjalan
- [ ] Tray icon berjalan
- [ ] Build `.exe` berhasil dan bisa diinstall di Windows bersih
- [ ] Python scripts ter-bundle dalam installer
- [ ] Auto-updater berjalan
- [ ] Semua fitur Fase 1–4 berjalan dalam packaging Electron

---

## FASE 6 — Web Dashboard (Opsional)

> **Tujuan:** Versi web dari dashboard untuk akses remote / pengguna VPS.
> **Prasyarat:** Fase 1–5 selesai. Ini opsional — bisa diskip dulu.

### 6.1 Komponen Web Dashboard

| Komponen | Detail |
|----------|--------|
| Framework | Next.js (React SSR) |
| Auth | Login dengan username + password lokal |
| API Backend | FastAPI (Python) atau Fastify (Node.js) expose endpoints |
| Realtime | WebSocket untuk status akun real-time |
| Deployment | Jalan di VPS yang sama dengan app, port 3000 |

### 6.2 Fitur Web Dashboard

- Monitor status semua akun dari browser
- Tambah video ke antrian posting
- Lihat log aktivitas
- Kelola proxy
- Settings AI

> ⚠️ Web dashboard TIDAK menggantikan desktop app. Desktop app tetap harus jalan untuk jalankan browser instances.

### ✅ Checklist Fase 6 Selesai

- [ ] Next.js dashboard bisa diakses dari browser
- [ ] Semua fitur monitoring berjalan via web
- [ ] Autentikasi dashboard aman

---

## FASE 7 — Sistem Lisensi & Proteksi (RILIS)

> **Tujuan:** Pasang sistem lisensi sebelum dijual ke user lain.
> **Prasyarat:** Semua fase selesai, app siap rilis.
> ⚠️ **JANGAN dipasang sebelum waktunya — akan mengganggu development**

### 7.1 Hardware ID Generator

```javascript
// Kombinasi dari beberapa identifier hardware
function getHardwareId() {
  const mac = getMACAddress();       // MAC address network adapter
  const cpu = getCPUId();            // CPU serial (via WMI di Windows)
  const disk = getDiskSerial();      // Disk serial number
  
  // Hash semuanya → 1 string unik
  return sha256(mac + cpu + disk).substring(0, 32);
}
```

### 7.2 License Validation Flow

```
App startup
      │
      ▼
Baca license key dari config lokal
      │
      ▼
Generate Hardware ID
      │
      ▼
Kirim HTTPS POST ke server master:
{ key: "HRXX-XXXX-XXXX-XXXX", hwid: "abc123...", version: "1.0.0" }
      │
      ▼
Server cek database:
  ✅ Valid → kembalikan { status: "ok", expiry: "2025-12-31", tier: "pro" }
  ❌ Expired → { status: "expired" }
  ❌ HWID beda → { status: "hwid_mismatch" }
  ❌ Key tidak ada → { status: "invalid" }
      │
      ▼
App handle response:
  ✅ Simpan expiry ke cache lokal → lanjut
  ❌ Tampil pesan error spesifik → lock app
      │
      ▼
Heartbeat: kirim ping setiap 30 menit
Jika 3x berturut gagal → warning → lock setelah 5 menit
```

### 7.3 Server Master

| Komponen | Detail |
|----------|--------|
| VPS | Provider apa saja (Contabo, DigitalOcean, Hetzner, IDCloudHost) |
| Domain | Pakai subdomain: `api.namaapp.com` |
| Framework | Fastify (Node.js) atau FastAPI (Python) |
| Database | PostgreSQL |
| SSL | Let's Encrypt (gratis) |

**Endpoint:**
```
POST /api/v1/license/validate   → validasi key + hwid
POST /api/v1/license/heartbeat  → ping berkala
GET  /api/v1/license/info       → info detail lisensi
```

**Tabel database:**
```sql
CREATE TABLE licenses (
  id SERIAL PRIMARY KEY,
  key TEXT UNIQUE,
  hwid TEXT,
  tier TEXT,          -- starter, pro, business
  created_at TIMESTAMP,
  expires_at TIMESTAMP,
  status TEXT,        -- active, expired, suspended
  notes TEXT          -- catatan admin
);

CREATE TABLE license_logs (
  id SERIAL PRIMARY KEY,
  license_id INTEGER,
  event TEXT,         -- validate, heartbeat, expired, etc
  ip TEXT,
  timestamp TIMESTAMP
);
```

### 7.4 Admin Dashboard (Server)

```
Login admin (kamu) → web dashboard:
  ┌─────────────────────────────────────┐
  │  Total lisensi aktif: 24            │
  │  Expired bulan ini: 3               │
  │                                     │
  │  [+ Buat Lisensi Baru]              │
  │                                     │
  │  KEY            | Tier  | Expire   │
  │  HR01-XXXX-.... | Pro   | 31 Des   │
  │  HR02-XXXX-.... | Start | 15 Des   │
  │  ...                                │
  └─────────────────────────────────────┘
```

### 7.5 Code Obfuscation

| Target | Tool |
|--------|------|
| JavaScript (Electron) | `bytenode` — compile ke V8 bytecode |
| Python scripts | `PyInstaller` + `pyarmor` |
| Config & key | Enkripsi sebelum distribusi |

### ✅ Checklist Fase 7 Selesai

- [ ] Hardware ID generator akurat dan konsisten
- [ ] Server master jalan di VPS dengan SSL
- [ ] API validasi lisensi berjalan
- [ ] Admin dashboard bisa buat/cabut/perpanjang lisensi
- [ ] App terkunci jika key invalid/expired/server unreachable
- [ ] Heartbeat berjalan setiap 30 menit
- [ ] Code obfuscation diterapkan
- [ ] Build final `.exe` sudah dengan sistem lisensi aktif

---

## ❓ Yang Masih Perlu Diputuskan

| Pertanyaan | Status |
|------------|--------|
| VPS sudah ada? Provider apa? | ⏳ Menunggu user |
| Akun Facebook test | ⏳ Menunggu user |
| Nama aplikasi final | ⏳ TBD |
| Harga lisensi per tier | ⏳ TBD |
| Payment gateway | ⏳ TBD |

---

## 📞 Untuk AI yang Melanjutkan Pekerjaan Ini

1. Baca seluruh file ini dari atas sebelum mulai apapun
2. Ikuti urutan fase — **jangan loncat fase**
3. Checklist per fase harus **semua centang** sebelum lanjut fase berikutnya
4. Stack teknologi sudah diputuskan — jangan ganti tanpa konfirmasi owner
5. Owner project: **phiackr** (GitHub: https://github.com/phiackr/hand-r-alpha-01)
6. **Jangan aktifkan Fase 7 (lisensi) selama masih testing**

---

*Dibuat: 2026-11-24 | Versi: 2.0 — Full Detail Per Fase*
