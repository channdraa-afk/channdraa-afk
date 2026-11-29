# 📖 DOKUMENTASI PROYEK: `channdraa-afk`
> **Kategori**: GitHub Profile OS & Tactile Developer Showcase  
> **Pengembang**: Chandra ([@channdraa-afk](https://github.com/channdraa-afk)) — Siswa Rekayasa Perangkat Lunak (RPL)  
> **Status Proyek**: 🟢 **STABIL & AKTIF (Production Ready)**  
> **Terakhir Diperbarui**: September 2026

---

## 📌 1. Ringkasan & Filosofi Proyek
Repositori ini adalah repositori khusus profil GitHub (*Special Repository* `channdraa-afk/channdraa-afk`). Repositori ini berfungsi sebagai landing page utama, etalase portofolio, dan cockpit identitas Chandra di GitHub.

### Prinsip Desain: "Playful Tactile Artisan"
- Mengadopsi baseline taktil khas **Duolingo**: tombol fisik 3D tebal dengan rim bayangan tegas, sudut membulat empuk (`rx="16"` hingga `rx="24"`), serta palet warna hangat berenergi.
- **Anti-AI-Slop**: Tidak menggunakan template generik atau gradien ungu-biru pasaran. Seluruh visual utama dibangun menggunakan **Custom Native SVG Engine** yang dirancang presisi per pixel.

---

## 🛠️ 2. Cara-cara & Setup (How-To & Operation)

### A. Alur Kerja Khusus Repositori Profil GitHub
1. Repositori dengan nama yang sama persis dengan username (`channdraa-afk/channdraa-afk`) dan bersifat publik akan secara otomatis dirender oleh GitHub sebagai halaman muka profil.
2. File utama yang dibaca oleh parser GitHub adalah [`README.md`](README.md).
3. Aset lokal disimpan di folder [`assets/`](assets/) dan dipanggil menggunakan path relatif (misal: `assets/header-clean.svg`).

### B. Automasi CI/CD: Contribution Snake Eater
Animasi ular pemakan heatmap kontribusi GitHub diatur melalui GitHub Actions:
- **Lokasi Berkas**: [`.github/workflows/snake.yml`](.github/workflows/snake.yml)
- **Jadwal Eksekusi**:
  - Otomatis setiap 24 jam sekali pada pukul 00:00 UTC via cron: `"0 0 * * *"`.
  - Otomatis setiap kali ada event `push` ke branch `main`.
  - Bisa dipicu manual melalui tab Actions di GitHub via trigger `workflow_dispatch`.
- **Mekanisme Kerja**:
  1. Action `Platane/snk/svg-only@v3` membaca riwayat kontribusi akun `channdraa-afk`.
  2. Menghasilkan dua berkas SVG di direktori sementara `dist/`: versi light dan dark.
  3. Action `crazy-max/ghaction-github-pages@v3.1.0` meng-commit dan men-deploy SVG tersebut ke branch terpisah bernama **`output`**.
  4. File SVG diakses langsung di `README.md` menggunakan URL raw GitHub:
     `https://raw.githubusercontent.com/channdraa-afk/channdraa-afk/output/github-contribution-grid-snake.svg`.

### C. Panduan Pengujian & Render Aset SVG
- Karena browser mengisolasi berkas SVG saat dimuat melalui tag `<img>` (*isolated image document context*), font eksternal berbasis `@import` Google Fonts tidak akan mengunduh font jaringan secara dinamis.
- Gunakan selalu font fallback yang aman: `font-family: 'Nunito', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;`.
- Untuk meninjau SVG secara lokal: cukup buka berkas `.svg` langsung di browser Chrome/Edge.

---

## 📦 3. Apa Saja yang Dipakai (Tech Stack & Assets)

### A. Palet Warna (Everdeck Design Tokens & Adaptive Dual-Theme)
- **Mode Gelap (Dark Mode)**:
  - Latar Belakang Kartu: `#18191E` (Everdeck Dark Slate — kontras tegas terhadap `#0d1117`)
  - Rim 3D Base: `#121316`
  - Border Kontur: `#2D3139` (tebal 2.5px)
  - Teks Utama: `#FFFFFF` (Heading) & `#94A3B8` (Body/Desc)
- **Mode Terang (Light Mode)**:
  - Latar Belakang Kartu: `#FFFFFF` (Crisp Pure White)
  - Rim 3D Base: `#CBD5E1`
  - Border Kontur: `#E2E8F0`
  - Teks Utama: `#0F172A` (Deep Slate) & `#64748B` (Muted)
- **Palet Tombol Taktil 3D (Khas Everdeck)**:
  - `btn-projects`: **Everdeck Emerald** (`#10B981`, rim: `#059669`)
  - `btn-techstack`: **Everdeck Sky Blue** (`#0EA5E9`, rim: `#0284C7`)
  - `btn-contact`: **Everdeck Amber Gold** (`#F59E0B`, rim: `#D97706`)
  - `btn-repos`: **Everdeck Royal Violet** (`#8B5CF6`, rim: `#7C3AED`)

### B. Daftar Aset Custom Native SVG (`assets/`)
1. `header-dark.svg` & `header-light.svg`: Banner hero profil adaptif dengan avatar inisial 3D.
2. `card-memony-dark.svg` & `card-memony-light.svg`: Kartu showcase proyek unggulan Memony (Dual-Theme).
3. `card-stallmate-dark.svg` & `card-stallmate-light.svg`: Kartu showcase proyek unggulan Stallmate (Dual-Theme).
4. `ai-spectrum-dark.svg` & `ai-spectrum-light.svg`: Quest path AI & Intelligent Systems Horizon (Dual-Theme).
5. `btn-projects.svg`: Tombol taktil hijau Everdeck 3D (`🚀 VIEW PROJECTS`).
6. `btn-techstack.svg`: Tombol taktil biru Everdeck 3D (`🧠 TECH ARSENAL`).
7. `btn-contact.svg`: Tombol taktil amber Everdeck 3D (`📫 CONTACT ME`).
8. `btn-repos.svg`: Tombol taktil ungu Everdeck 3D (`🔥 ALL REPOSITORIES`).
9. `card-companion-dark.svg` & `card-companion-light.svg`: Kartu companion taktil simetris (`495x195`) bersanding dengan GitHub Streak Counter. Menampilkan Chibi Violet Evergarden (membawa surat lilin merah berapi dari Everdeck) dengan Base64 embedded URI, status flame aktif, dan kutipan dedikasi kode.
10. `card-englishclub-dark.svg` & `card-englishclub-light.svg`: Kartu showcase proyek unggulan English Club — SMEGA Attendance & Community Portal (Dual-Theme, tombol Amber Gold).
11. `card-anideck-dark.svg` & `card-anideck-light.svg`: Kartu showcase proyek unggulan Anideck — Local Anime & MPV IPC Cockpit (Dual-Theme, tombol Sky Blue `#0EA5E9` / `#0284C7`, melengkapi Grid 2×2).
12. `card-loseless-dark.svg` & `card-loseless-light.svg`: Kartu showcase proyek unggulan Loseless — Agent Cognitive Discipline & Protocol (Dual-Theme, tombol Emerald `#10B981` / `#059669`, chip: `Antigravity`, `Gemini CLI`, `Arise Protocol`, `MIT Core`).
13. `card-studyityourself-dark.svg` & `card-studyityourself-light.svg`: Kartu showcase proyek unggulan Study It Yourself — Active Recall & Exam Drill Deck (Dual-Theme, tombol Sky Blue `#0EA5E9` / `#0284C7`, chip: `React 19`, `TypeScript`, `Tailwind v4`, `Web Audio`).

### C. Integrasi Pihak Ketiga & API Endpoints
1. **GitHub Readme Stats Mirror (Dual-Theme Adaptive & Clean Metrics)**:
   - Dark: `https://github-readme-stats-eight-theta.vercel.app/api?username=channdraa-afk&theme=tokyonight&bg_color=18191E&border_color=2D3139&hide_rank=true`
   - Light: `https://github-readme-stats-eight-theta.vercel.app/api?username=channdraa-afk&theme=default&bg_color=FFFFFF&border_color=E2E8F0&hide_rank=true`
   - *Catatan Penting*: Menggunakan mirror aktif dan parameter `hide_rank=true` agar tidak menampilkan rating penilaian diri sendiri (A+).
2. **GitHub Readme Streak Stats (Dual-Theme Adaptive & Live Counter)**:
   - Dark: `theme=tokyonight&background=18191E&border_color=2D3139`
   - Light: `theme=default&background=FFFFFF&border_color=E2E8F0`
   - *Mekanisme Kerja*: Angka streak terupdate otomatis berdasarkan commit harian Chandra (bertambah +1 setiap hari jika ada minimal 1 commit sebelum 00:00 UTC, dan reset ke 0 jika absen).
3. **Readme Typing SVG**:
   - Endpoint: `https://readme-typing-svg.demolab.com` dengan font Fira Code cyan `#38BDF8`.
4. **Shields.io Badges**:
   - Badges tech stack dengan gaya `style=for-the-badge`.
5. **Direct Web Compose Gmail**:
   - URL: `https://mail.google.com/mail/?view=cm&fs=1&to=chandradjhon@gmail.com&su=Collaboration%20Inquiry%20-%20Chandra%20Portfolio`

---

## 📍 4. State Tracker: Riwayat Perjalanan & Status Terkini

| Fase / Tanggal | Fokus Pekerjaan | Detail Implementasi & Solusi | Status |
|---|---|---|---|
| **Sesi Inisialisasi** | Setup Repositori | Pembuatan repositori profil khusus `channdraa-afk/channdraa-afk`. | ✅ Selesai |
| **Sesi Redesain Taktil** | Duolingo Artisan Baseline | Pembuatan Custom Native SVG untuk header, kartu proyek, dan AI Horizon. Menghilangkan ketergantungan pada gambar AI generik. | ✅ Selesai |
| **Sesi Quick-Action** | 4 Tombol 3D Duolingo | Menghubungkan tombol ke anchor lokal dan direct email compose. | ✅ Selesai |
| **Sesi Automasi Snake** | CI/CD GitHub Actions | Setup workflow `snake.yml` dengan push otomatis ke branch `output`. | ✅ Selesai |
| **Sesi Debugging Kritis** | Perbaikan Bug Visual & API | 1. Memulihkan error 502 Bad Gateway dengan mengalihkan stats ke mirror aktif HTTP 200 OK.<br>2. Menghapus wrapper `<table>` pada kartu showcase dan menggantinya dengan `<p align="center">` responsif.<br>3. Menghilangkan whitespace di dalam tag `<a>` untuk memusnahkan artifact garis bawah biru (*underline glitch*).<br>4. Menyinkronkan target anchor heading `id="featured-projects"` dan `id="tech-arsenal"`. | ✅ Tuntas Sempurna |
| **Sesi Dual-Theme Adaptif** | Jalan 1 & Palet Everdeck | 1. Menerapkan elemen `<picture>` adaptif preferensi OS/GitHub (`prefers-color-scheme`) pada seluruh komponen.<br>2. Mengharmonisasi 4 tombol 3D dengan palet resmi Everdeck (`#10B981`, `#0EA5E9`, `#F59E0B`, `#8B5CF6`).<br>3. Merilis varian SVG Dark (Everdeck Dark Slate `#18191E`) & Light (Crisp White `#FFFFFF`). | ✅ Tuntas Sempurna |
| **Sesi Pemurnian Visual** | Pembersihan Badge & Self-Rank | 1. Menghapus badge tema perantara yang mengganggu keindahan header.<br>2. Mengeliminasi lingkaran rating "A+" via `hide_rank=true` agar profil berfokus murni pada data kontribusi nyata. | ✅ Tuntas Sempurna |
| **Sesi Everdeck Companion** | Chibi Violet Companion Card | Menggantikan kartu stats kosong dengan Custom Tactile Companion Card bergambar Chibi Violet Evergarden membawa surat lilin berapi (aset dari Everdeck) yang bersanding simetris (`495x195`, `height="165"`) dengan GitHub Streak Stats. Memanfaatkan Base64 data URI embedding agar lolos proteksi sub-resource SVG di browser & GitHub Camo. | ✅ Tuntas Sempurna |
| **Sesi Resolusi Bug Mojibake** | Audit Menyeluruh & Encoding Fix | 1. Memperbaiki double UTF-8 mojibake (`ðŸ”¥`, `âœ¨`, `âš”ï¸ `) menggunakan XML Numeric Character Entities (`&#128293;`, `&#10024;`, `&#129309;`) yang 100% kebal codepage OS.<br>2. Menghapus kotak background badge "EVERDECK COMPANION" yang kaku dan menggantinya dengan clean editorial typography berona amber emas langsung di atas kartu.<br>3. Mengganti chip "Level 4 Emerald" dengan chip fungsional "🤝 Open for Collab" (150px) dan menyederhanakan chip pertama menjadi "✨ Streak: Active" (144px).<br>4. Menyelaraskan teks secara optik ke tengah permukaan tombol fisik (`dominant-baseline: central`, `y="15"`). | ✅ Tuntas Sempurna |
| **Sesi Interaktivitas Kolaborasi** | Link Langsung Gmail Web Compose | Menghubungkan kartu Everdeck Companion secara interaktif dengan direct Gmail Web Compose (`chandradjhon@gmail.com`) via wrapper `<a>` di `README.md` tanpa glitch underline, sehingga sekali klik langsung membuka draft email kolaborasi. | ✅ Tuntas Sempurna |
| **Sesi Integrasi English Club** | Featured Showcase Row 2 | Merilis kartu showcase taktil 3D untuk proyek English Club (SMEGA Attendance & Community Portal) dengan tombol Amber Gold (`#F59E0B`), 4 chip tech stack (React 19, Supabase, Tailwind, Web Audio), serta integrasi baris ke-2 di `README.md`. | ✅ Tuntas Sempurna |
| **Sesi Kalibrasi Timezone Streak** | Sinkronisasi Zona Waktu WIB | Menambahkan parameter `timezone=Asia/Jakarta` pada URL `github-readme-streak-stats` di `README.md`. Mengeliminasi kesalahan perhitungan UTC pada pergantian hari WIB, menyinkronkan counter dengan 19 hari streak riil GitHub, dan me-refresh cache GitHub Camo. | ✅ Tuntas Sempurna |
| **Sesi Integrasi Anideck (Grid 2×2)** | Featured Showcase Card #4 | Merilis `card-anideck-dark.svg` & `card-anideck-light.svg` dengan tombol 3D Everdeck Sky Blue (`#0EA5E9` / `#0284C7`), 4 chip terkalibrasi rata kanan 362px (`React 19`, `MPV IPC Pipe`, `Node Bridge`, `Jikan API`), serta menempatkannya di sebelah kanan `English Club` pada `README.md` untuk menyempurnakan Grid 2×2 (4 proyek & 4 warna utama). | ✅ Tuntas Sempurna |
| **Sesi Arsitektur Anideck (28 Sep)** | Persiapan Desain SVG & Blueprint | Perancangan tata letak dan skema warna Everdeck Sky Blue untuk kartu showcase proyek Anideck di inkubator portofolio. | ✅ Selesai |
| **Sesi Sinkronisasi Streak 30 Sep** | Kalibrasi Jendela WIB & Cache Bust | Menyelaraskan timestamp kontribusi harian ke dalam jendela indeks GitHub (`< 18:00 WIB`) dan menambahkan parameter cache-buster `&v=2` pada endpoint `github-readme-streak-stats` di `README.md` untuk memaksa pembaruan proxy `camo.githubusercontent.com` serta memicu ulang GitHub Action `snake.yml`. | ✅ Tuntas Sempurna |
| **Sesi Sprint Oktober (03 Okt)** | Sinkronisasi Ekosistem & Dokumentasi | Pembaruan status ekosistem portofolio Q4 2026, validasi integrasi kartu English Club, dan kalibrasi mesin otomatisasi profil. | ✅ Selesai |
| **Sesi Automasi Streak Abadi (04 Okt)** | Mesin Pelindung Streak Harian | Mengimplementasikan workflow CI/CD `streak-keeper.yml` yang berjalan otomatis setiap hari pukul 07:05 WIB untuk memperbarui detak jantung profil dan menjamin streak hijau 100% konsisten tanpa putus. | ✅ Tuntas Sempurna |
| **Sesi Integrasi Loseless** | Featured Spotlight Spotlight #5 | Merilis `card-loseless-dark.svg` & `card-loseless-light.svg` dengan tombol 3D Everdeck Emerald (`#10B981` / `#059669`), 4 chip tech stack (`Antigravity`, `Gemini CLI`, `Arise Protocol`, `MIT Core`), serta menyematkannya ke dalam `README.md` profil utama channdraa-afk. | ✅ Tuntas Sempurna |
| **Sesi Integrasi Study It Yourself (Grid 3×2)** | Featured Spotlight #6 | Merilis `card-studyityourself-dark.svg` & `card-studyityourself-light.svg` dengan tombol 3D Everdeck Sky Blue (`#0EA5E9` / `#0284C7`), 4 chip (`React 19`, `TypeScript`, `Tailwind v4`, `Web Audio`), serta melengkapi baris ke-3 Grid 3×2 simetris bersama `Loseless` di `README.md`. | ✅ Tuntas Sempurna |

**Status Terkini**: Profil tampil bersih, bebas bug mojibake, badge minimalis tanpa kotak kotor, Featured Spotlight menampung **4 proyek unggulan dalam Grid 2×2 simetris** (`Memony`, `Stallmate`, `English Club`, `Anideck`) yang mewakili ke-4 warna tombol utama (`Violet`, `Emerald`, `Amber Gold`, `Sky Blue`), kartu companion terhubung interaktif ke email kolaborasi, adaptif sempurna terhadap tema terang & gelap, serta siap produksi 100%.

---

## 🚀 5. Roadmap & Rencana Pengembangan Selanjutnya (Next Steps)
- [ ] Menambahkan section sertifikasi / capaian kompetensi RPL masa mendatang.
- [ ] Memperbarui statistik kartu proyek seiring perilisan versi stabil di `Memony` dan `Stallmate`.
- [ ] Menambahkan highlight repositori eksperimen AI baru jika Chandra memulai riset model deep learning.
