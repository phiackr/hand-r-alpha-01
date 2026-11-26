# 📋 MEMORI PROJECT — Hand_R_Alpha_01

> File ini menyimpan informasi penting, keputusan arsitektur, dan catatan kritis selama development.

---

## 🎯 Tujuan Utama Proyek

Membangun **aplikasi Facebook Publisher otomatis** berbasis anti-detect browser + bot automation, mirip IX Browser / GoLogin, namun dikhususkan untuk workflow Facebook publishing — dan **dijual dengan sistem lisensi bulanan berbasis server**.

---

## 👤 Alur Kerja User (Sudah Disepakati)

### Setup Akun
1. User input: **Username + Password + 2FA** (opsional)
2. App login otomatis ke Facebook
3. CAPTCHA → AI solver otomatis dulu → jika gagal/sulit → **popup ke user untuk solve manual**

### Posting Konten
1. User input **link video** (YouTube, TikTok, dll) **ATAU upload file video langsung**
2. Jika link → app download video → **tampilkan preview ke user untuk konfirmasi**
3. Setelah konfirmasi → app posting ke Facebook otomatis

### AI Provider
- User bisa **ganti-ganti AI** yang dipakai sesuai kebutuhan
- Tersedia: Google Gemini, OpenAI (ChatGPT), Grok (xAI), Anthropic (Claude), Custom AI self-hosted
- Konfigurasi per-akun atau global

---

## 🔐 Sistem Lisensi (FITUR TERPENTING)

### Model Bisnis
- **Langganan bulanan** (seperti GoLogin, IX Browser)
- Kunci aktivasi diberikan **manual** oleh admin (kamu) untuk periode tertentu

### Mekanisme Teknis
```
[APP USER] ──► kirim (License Key + Hardware ID) ──► [SERVER MASTER (VPS kamu)]
                                                              │
                                               cek database lisensi
                                                              │
                                          ◄── valid/expired + tanggal kedaluwarsa
```

- **Hardware ID**: sidik jari unik komputer user (MAC address + CPU ID + disk serial)  
  → 1 lisensi = 1 komputer (atau bisa diatur N komputer per lisensi)
- **Online validation**: app WAJIB terhubung ke server master saat startup & berkala (tiap X menit)
- **Jika server tidak bisa dihubungi** → app tidak bisa dijalankan (sama seperti UnlockTool)
- **Jika lisensi expired** → app terkunci, tampil pesan perpanjangan

### Komponen Server Master
- Dashboard admin (kamu bisa beri/cabut/perpanjang lisensi)
- Database lisensi + user (key, hardware ID, tanggal mulai, tanggal expire, status)
- API endpoint validasi (HTTPS, diakses app saat startup & heartbeat)
- Log aktivitas per lisensi

### Keamanan Lisensi
- Komunikasi app ↔ server: **HTTPS + enkripsi payload** (bukan plain text)
- Key tidak bisa di-share antar komputer (terikat Hardware ID)
- Obfuscate/encrypt kode app (anti-reverse engineering)
- Jika terdeteksi debugging/tampering → auto-lock

---

## 🧩 Fitur Inti Lengkap

### Browser Engine
- [ ] Anti-detect browser (fingerprint: Canvas, WebGL, UA, Font, Timezone, Screen, dll)
- [ ] Multi-instance — tiap akun = profil browser terpisah
- [ ] Profil persistent (cookies, localStorage, session)

### Proxy Management
- [ ] Dukungan: HTTP, HTTPS, SOCKS4, SOCKS5
- [ ] Smart proxy selection (GeoIP proximity — hindari checkpoint)
- [ ] Kill-switch: putus browser jika koneksi hilang (cegah IP leak)
- [ ] Rotasi proxy terjadwal

### Akun & Login
- [ ] Login otomatis (username + password)
- [ ] 2FA otomatis (TOTP/email/SMS)
- [ ] Session management & cookie

### CAPTCHA Handling
- [ ] AI solver otomatis (prioritas utama)
- [ ] Fallback: **popup manual ke user** untuk CAPTCHA sulit
- [ ] Integrasi 2Captcha / CapMonster (opsional tambahan)

### Konten & Publishing
- [ ] Input link video (download otomatis + preview konfirmasi)
- [ ] Upload file langsung
- [ ] Jadwal posting (scheduler)
- [ ] Multi-akun posting paralel

### AI Integration
- [ ] Google Gemini API
- [ ] OpenAI (ChatGPT)
- [ ] Grok (xAI)
- [ ] Anthropic (Claude)
- [ ] Custom AI self-hosted (Ollama / LM Studio via API)
- [ ] Switchable per-sesi / global

### Behavior Simulation
- [ ] Random delay (Gaussian, bukan fixed)
- [ ] Mouse movement kurva Bezier
- [ ] Scroll natural
- [ ] "Baca dulu" sebelum aksi

### Sistem Lisensi
- [ ] Hardware ID generator
- [ ] Online license validator (startup + heartbeat)
- [ ] Server master (dashboard admin + API + database)
- [ ] Anti-tamper / obfuscation

---

## 🏗️ Keputusan Arsitektur

| Komponen | Pilihan | Status |
|---|---|---|
| Desktop app | Electron (Node.js) | ✅ Disepakati |
| Browser automation | Playwright (Node.js) | ✅ Disepakati |
| Fingerprint spoofing | playwright-extra stealth + CDP patches | ✅ Level menengah-tinggi |
| Backend logic | Python (subprocess/API) | ✅ Disepakati |
| Web dashboard | React / Next.js | ✅ Disepakati |
| Database lokal | SQLite | ✅ Disepakati |
| Database server | PostgreSQL | ✅ Disepakati |
| Server lisensi | VPS (Node.js / Python FastAPI) | 🔄 TBD |
| Distribusi | .exe (Windows) | ✅ Disepakati |

---

## 📐 Fase Development

```
FASE 1 — Lisensi & Server Master
  ├── Setup VPS + domain
  ├── API validasi lisensi (HTTPS)
  ├── Dashboard admin lisensi
  └── Hardware ID + validasi di app

FASE 2 — Browser Engine Dasar
  ├── Playwright multi-instance
  ├── Fingerprint spoofing
  ├── Proxy per-instance + kill-switch
  └── Login Facebook + 2FA otomatis

FASE 3 — CAPTCHA & Behavior
  ├── AI CAPTCHA solver
  ├── Manual CAPTCHA popup fallback
  └── Human behavior simulation

FASE 4 — Publishing Engine
  ├── Download video dari link (yt-dlp)
  ├── Preview + konfirmasi user
  ├── Upload & posting ke Facebook
  └── Scheduler / antrian posting

FASE 5 — AI Integration
  └── Multi-provider switcher (Gemini, OpenAI, Grok, Claude, Custom)

FASE 6 — Electron Desktop App (EXE)
  ├── Packaging semua komponen
  ├── UI/UX polish
  └── Anti-tamper / obfuscation

FASE 7 — Web Dashboard (Opsional)
  └── Versi web untuk remote / VPS
```

---

## ⚠️ Catatan Penting

- **Lisensi = Fase 1**, bukan belakangan — ini proteksi bisnis utama
- Kill-switch proxy = kritis, implementasi sebelum live test
- Fingerprint harus unik per-profil (tidak shared)
- Akun Facebook test ditunggu dari user sebelum mulai Fase 2
- CAPTCHA manual fallback = UX penting agar user tidak frustasi

---

## 📅 Log Diskusi

### 2026-11-24
- Sesi pertama: brainstorming fitur utama
- Sesi kedua: alur kerja user disederhanakan, sistem lisensi diputuskan
- **Disepakati**: mulai dari perencanaan lengkap dulu sebelum coding
- Stack: Electron + Playwright + Python + React + SQLite/PostgreSQL
- Model bisnis: **langganan bulanan + server master wajib terhubung**

### 2026-11-26 (Sesi 1)
- User update README.md langsung di GitHub — banyak perubahan penting
- **Nama app resmi:** `Hand-R A(Alpha)0.1`
- **License key prefix berubah:** `HKXX-XXXX-XXXX-XXXX` (bukan HRXX)
- **Dua target versi:** `fblanko` dan `H.K`
- **Status:** Menunggu persetujuan Bang Hendra sebelum mulai development
- **Tambahan input akun:** email terdaftar + link email temporary + ID admin (trigger saat view tercapai) + link komentar wajib (spin syntax random)
- **Proxy:** 1 wilayah max 3–5 bot, perpindahan wilayah kecil — diatur otomatis bot. Web server tambahan untuk cegah IP duplikat lintas komputer
- **Alur bot "mondar-mandir"** sebelum & sesudah posting
- Bot tidak pakai jumper link (hindari deteksi)

### 2026-11-26 (Sesi 2 — Keputusan Teknis Penting)

#### 🤖 Sistem Eksekusi Bot: Tiered Automation (Hemat Token)
- **Level 1 — Pure Script (0 token):** scroll, navigasi, like, join grup, balas chat
- **Level 2 — Script + Logic (0 token):** deteksi iklan via DOM check, random probability like
- **Level 3 — AI aktif (pakai token):** generate caption, solve CAPTCHA, keputusan kompleks
- **Prinsip:** AI hanya dipanggil jika benar-benar perlu

#### 🌱 Sistem Seed Task
- Bot terima "seed" → jalankan script sesuai seed tanpa AI
- Contoh seed: `scroll_reels`, `scroll_feed`, `reply_chat`, `join_group`, `post_video`, `comment_post`
- Hanya `post_video` dan `captcha` yang pakai AI token

#### 🎯 Priority Task System
- Task wajib (misal: add admin) = **TIDAK langsung dikerjakan** saat bot aktif
- Bot harus warm-up **10–30 menit mondar-mandir dulu** baru selipkan priority task
- Priority task dibungkus aktivitas normal (scroll → [PRIORITY] → scroll lagi)
- Level prioritas: Wajib hari ini / Jika ada waktu / Opsional berulang

#### 💰 Estimasi Token Per Sesi
- Sesi murni mondar-mandir: **0 token**
- Sesi posting (caption AI): **~400–800 token**
- Sesi dengan CAPTCHA: **+850–1600 token tambahan**
- 5 akun 1 hari: **~4.800 token (~$0.0004 pakai Gemini Flash)**

#### 👆 Interaksi Browser: Hybrid DOM + Vision
- **DOM-based** untuk semua aksi rutin (0 token) — scroll, klik, navigasi, login
- **Screenshot + AI** hanya untuk: CAPTCHA, checkpoint FB, halaman tidak dikenal
- **Self-learning:** selector baru ditemukan AI → disimpan ke DB → next time pakai DOM

#### 🎯 Simulasi Sentuhan Natural (Anti-Deteksi)
- Posisi tap = **tidak tepat di tengah elemen** — Gaussian random offset ±30% ukuran elemen
- Touch duration: **50–180ms** (jari tidak langsung diangkat)
- Slight drift: jari geser **1–3px** saat menekan
- Double tap like: jeda **80–180ms** antar tap, posisi tap ke-2 beda ±8px dari tap ke-1
- Semua distribusi **Gaussian** (bukan uniform random)

#### 🖥️ Mode Browser: Headful (Tampil di Layar)
- **Disepakati:** browser tampil di layar (headful), bukan hidden
- Lebih susah dideteksi FB (headless punya "tanda" di CDP)
- User bisa pantau langsung apa yang dilakukan bot
- CAPTCHA bisa diselesaikan manual langsung di jendela yang sudah terbuka
- Tiap instance = window terpisah ukuran HP portrait (390×844)

#### 📐 Auto-Slot System (Adaptif)
- App baca **resolusi layar** saat startup → hitung berapa window muat
- App baca **RAM & CPU** tersedia → hitung kapasitas hardware
- `MAX_CONCURRENT = min(slotByScreen, slotByHardware)`
- Jika akun lebih banyak dari slot → **round-robin** bergiliran
- Durasi sesi: **Gaussian random 15–45 menit** (tidak seragam = natural)
- Notifikasi ke user saat app buka: "Kapasitas optimal X sesi, estimasi giliran Y menit"

---

## ⚠️ Hal yang Masih Perlu Ditambah/Diubah di README (Catatan User)
- Beberapa bagian masih draft (nomor urut alur posting ada yang salah/dobel)
- Caption & detail posting masih perlu dilengkapi
- User akan update lagi setelah ada perubahan baru

---

*Terakhir diperbarui: 2026-11-26*
