# 🎵 CREATOR AI PRO — Powered by WSA Studios

![Version](https://img.shields.io/badge/version-v2.0%20Engine-00c853?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Single--File%20Web%20App-84ff00?style=flat-square)
![AI Engine](https://img.shields.io/badge/AI-Gemini%203%20Flash%20Preview-009624?style=flat-square)

Aplikasi web interaktif berbasis **single-file (`index.html`)** untuk produksi konten musik dan visual menggunakan AI nyata (**Gemini API**). Dirancang dengan antarmuka modern hijau-hitam khas **WSA Studio Pro**, tanpa backend server, tanpa database, dan tanpa API key pribadi yang tertanam di dalam kode.

---

## 🌐 Live Demo (GitHub Pages)
Jika GitHub Pages sudah aktif pada repository ini, aplikasi dapat diakses langsung melalui:
**`https://rystiant.github.io/creator-ai-pro-wsa/`**

---

## ✨ Fitur Utama

Aplikasi ini terdiri dari **dua menu produksi konten** yang saling terhubung:

### 1. 🎤 Lyric Studio (Full Regeneration Engine)
- **Generasi AI Nyata (Tanpa Template Bawaan):** Seluruh lagu ditulis baru dari nol menggunakan `gemini-3-flash-preview` dengan skema JSON terstruktur. Tidak ada lirik contoh/fallback otomatis jika AI gagal.
- **Bahasa Output Murni & Terpisah:** Pilihan bahasa lirik (Nusantara, Asia Tenggara, Asia Timur/Selatan, Timur Tengah, Eropa, Afrika, hingga **Custom Language/Dialek**) terpisah sepenuhnya dari bahasa input ide. Dilengkapi *Language Verification Gate* yang otomatis melakukan koreksi 1x jika bahasa hasil tidak sesuai.
- **Mode Judul Fleksibel:**
  - `AUTO-TITLE`: Judul singkat 1–4 kata otomatis sesuai bahasa target dan tema.
  - `CUSTOM TITLE`: Mempertahankan judul persis seperti yang ditulis pengguna.
- **Preset Genre Lengkap:** Termasuk *Pop Ballad*, *Regional Mexican / Norteño Banda*, *Soft Rock 70s–90s*, *Dangdut Koplo*, *Reggae Ska*, *Deep House Chill*, *Keroncong*, *Campursari*, hingga *Custom Genre*.
- **Target Durasi Custom:** Mendukung pilihan cepat **3 Menit**, **4 Menit**, serta **Custom (Menit & Detik)** untuk durasi panjang (5, 6, 8, 10+ menit) dengan rancangan aransemen yang proporsional.
- **Revisi Lokal (AI Partial Revision):** Mengubah satu bagian spesifik saja (`[Verse 1]`, `[Pre-Chorus]`, `[Chorus]`, `[Verse 2]`, `[Bridge]`, atau `[Outro]`) berbasis parsing kurung siku tanpa merusak atau menimpa bagian lagu lainnya.
- **Invalidasi Otomatis & Request Cancellation:** Setiap perubahan brief langsung membatalkan hasil lama dan menghentikan request AI yang masih berjalan (`AbortController`) agar respons usang tidak pernah menimpa proyek baru.

### 2. 🎬 Style & Video Prompt Studio
- **Multi-Sumber Referensi:**
  - **Proyek Menu 1:** Meneruskan judul, lirik aktif, bahasa, genre, dan target durasi langsung dari *Lyric Studio*.
  - **Upload Media Nyata (`MP3`, `WAV`, `MP4`):** Analisis multimodal langsung menggunakan `inlineData` (batas ukuran aman browser **18 MB**) dengan pemutar pratinjau audio/video lokal.
  - **Link YouTube:** Dilengkapi pengingat jujur atas keterbatasan akses CORS browser terhadap stream YouTube, serta opsi input catatan/transkrip manual yang dilabeli secara transparan sebagai arahan kreatif berbasis teks.
- **Pemisahan Transparan:** Setiap output memisahkan dengan jelas antara:
  1. **Observasi Sumber** (fakta dari media atau lirik aktif)
  2. **Estimasi & Batasan** (misalnya file audio-only tidak memiliki visual)
  3. **Keputusan Kreatif** (arahan produksi baru)
- **Output Terpisah (Bahasa Inggris Produksi):**
  - `AUDIO STYLE PROMPT` (versi lengkap 9-bagian & versi ringkas)
  - `VIDEO PRODUCTION PROMPT` (prompt utama + rencana shot berurutan sesuai rasio `16:9`, `9:16`, `1:1`, atau `2.39:1`)
  - Opsi mode output: **Audio**, **Video**, atau **Keduanya**.
- **Mode Vokal Fleksibel:** *Vokal + Lirik Proyek*, *Vokal Pria*, *Vokal Wanita*, atau *Instrumental Only*.

---

## 🛠️ Teknologi yang Digunakan
- **HTML5 & Vanilla JavaScript (ES6+)** — Berjalan penuh di sisi klien (*client-side*) dalam satu file `index.html`.
- **Tailwind CSS (via CDN)** — Desain responsif dark-mode hijau-hitam khas WSA Studios.
- **Google Gemini API (`gemini-3-flash-preview`)** — Pemrosesan lirik terstruktur & analisis media multimodal.

---

## 🚀 Cara Penggunaan di GitHub Pages / Browser Lokal

1. Buka aplikasi melalui tautan GitHub Pages atau klik dua kali file `index.html` di komputer Anda.
2. Di **Menu 1 (Lyric Studio)**, klik panel **Status Koneksi AI & Konfigurasi Sesi**.
3. Tempel **Gemini API Key** Anda sendiri pada kolom input sesi.
   > **Keamanan:** API Key hanya disimpan sementara di memori RAM tab browser yang sedang aktif. Kunci tidak pernah disimpan ke `localStorage`, tidak diunggah ke GitHub, dan akan hilang saat halaman di-refresh.
4. Isi **Ide Utama / Cerita / Kata Kunci**, pilih **Genre**, **Bahasa Lirik**, **Target Durasi**, lalu klik **GENERATE LIRIK BARU**.
5. Setelah lirik selesai, klik **COPY LIRIK** untuk menyalin lirik bersih, atau klik **KIRIM KE MENU 2 →** untuk merancang *Audio Style Prompt* dan *Video Production Prompt*.

---

## 📁 Struktur Repository

```text
creator-ai-pro-wsa/
├── index.html      # File aplikasi utama (UI, CSS, dan seluruh logika JS)
└── README.md       # Dokumentasi proyek
```

---

## ⚠️ Catatan & Batasan Teknis
- **Autentikasi AI:** Saat dibuka di luar lingkungan Canvas yang terautentikasi, pengguna wajib memasukkan Gemini API Key sementara pada panel konfigurasi sesi.
- **Akses YouTube:** Browser sisi klien tidak dapat mengunduh stream audio/video YouTube secara langsung karena kebijakan CORS dan hak cipta. Untuk analisis audio/visual nyata, unggah potongan file **MP3 / WAV / MP4** (maksimal 18 MB) melalui tab **Upload Media**.
- **Status Koneksi Awal:** Indikator menampilkan `Koneksi belum diuji` dan hanya berubah menjadi `Terhubung` setelah ada respons sukses dari AI.

---

**Powered by WSA Studio Pro** — Sistem Produksi Lirik Multibahasa & Prompt Audio/Video.