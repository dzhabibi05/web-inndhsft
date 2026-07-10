# 🔥 Heat Quest: Suhu, Kalor & Pemuaian

> **Media Pembelajaran Interaktif Berbasis Gamifikasi untuk IPA Fase D (Kurikulum Merdeka)**

---

## 📖 Deskripsi Proyek

**Heat Quest** adalah media pembelajaran interaktif berbasis web yang dirancang untuk mendukung pembelajaran IPA materi **Suhu, Kalor, dan Pemuaian** bagi peserta didik **Fase D (Kelas VII SMP)** sesuai Kurikulum Merdeka.

Media ini mengintegrasikan prinsip **gamifikasi** (sistem poin, nyawa, timer, dan papan peringkat) dengan konten materi saintifik yang terstruktur, sehingga menciptakan pengalaman belajar yang **aktif, menyenangkan, dan berpusat pada peserta didik** (*student-centered learning*).

---

## 🎯 Capaian & Tujuan Pembelajaran

**Capaian Pembelajaran (CP) — Fase D:**
Peserta didik mampu melakukan pengukuran terhadap aspek fisis yang mereka temui dan memanfaatkan ragam gerak dan gaya (force), memahami hubungan konsep usaha dan energi, mengukur besaran suhu yang diakibatkan oleh energi kalor yang diberikan, sekaligus dapat membedakan isolator dan konduktor kalor.

**Tujuan Pembelajaran (TP):**
1. Peserta didik dapat membedakan konsep suhu dan kalor secara tepat.
2. Peserta didik mampu mengonversi nilai suhu antar skala termometer (Celcius, Reamur, Fahrenheit, Kelvin) melalui perhitungan matematis.
3. Peserta didik dapat mengidentifikasi contoh peristiwa konduksi, konveksi, dan radiasi dalam lingkungan sekitar.
4. Peserta didik mampu menganalisis dampak pemuaian zat dalam instalasi teknologi sehari-hari.

---

## ✨ Fitur Utama

### 🎮 Sistem Gamifikasi Kuis
- **10 soal acak** per sesi dari bank soal yang telah dikurasi
- **3 tingkat kesulitan:** Mudah (10 poin), Sedang (20 poin), Sulit (30 poin)
- **Timer 20 detik** per soal untuk mendorong kemandirian berpikir
- **Sistem nyawa (❤️)** — 3 kesempatan per sesi kuis
- **Papan Peringkat** tersimpan permanen di browser (*Local Storage*)

### 📚 Pustaka Sains Interaktif

| Tab | Konten |
|-----|--------|
| 🌡️ Konsep Suhu | Penjelasan suhu, termometer animasi visual |
| 📐 Skala & Konversi | Rumus konversi + Kalkulator Simulasi Dua Arah |
| 🔥 Energi Kalor | Rumus Q = m·c·ΔT + Simulator Hitung Kalor |
| 💨 Perpindahan Kalor | Konduksi, Konveksi, Radiasi + contoh nyata |
| 📏 Pemuaian Zat | Konsep pemuaian + contoh teknologi sehari-hari |

### 📊 Evaluasi & Refleksi
- **Review jawaban salah** dengan penjelasan materi setelah kuis selesai
- Umpan balik langsung (benar/salah) per soal
- Rekap skor akhir dengan predikat pencapaian

---

## 🤖 Pemanfaatan AI dalam Pengembangan

Sesuai ketentuan **Kategori B — Lomba Inovasi Media Pembelajaran PPG 2026**, media ini dikembangkan dengan memanfaatkan berbagai teknologi AI secara inovatif, efektif, dan bertanggung jawab:

### 1. 🎨 Canva AI
- **Peran:** Perancangan identitas visual dan aset desain media
- **Penggunaan:** Menghasilkan referensi palet warna, layout antarmuka, dan elemen visual yang mendukung estetika media pembelajaran
- **Kontribusi:** Mempercepat proses desain UI sehingga pengembang dapat lebih fokus pada kualitas konten pedagogis

### 2. 💬 ChatGPT (OpenAI)
- **Peran:** Asistensi penulisan konten dan pengembangan bank soal
- **Penggunaan:**
  - Menghasilkan draf awal bank soal kuis IPA sesuai CP dan TP Fase D
  - Membantu merumuskan penjelasan materi (*info materi*) yang akurat dan mudah dipahami siswa SMP
  - Menyusun narasi petunjuk penggunaan yang komunikatif dan ramah pengguna
- **Kontribusi:** Menjamin keselarasan konten soal dengan standar Kurikulum Merdeka

### 3. ✨ Google Gemini
- **Peran:** Asistensi pengembangan kode dan optimasi teknis
- **Penggunaan:**
  - Membantu penulisan dan debugging kode JavaScript (logika kuis, sistem timer, kalkulator simulasi)
  - Mengoptimalkan struktur HTML semantik dan aksesibilitas (*accessibility*)
  - Memberikan saran perbaikan desain CSS agar responsif di berbagai ukuran layar
- **Kontribusi:** Mempercepat siklus pengembangan dan memastikan kualitas kode yang bersih dan terstruktur

---

## 🛠️ Teknologi yang Digunakan

| Teknologi | Keterangan |
|-----------|------------|
| **HTML5** | Struktur semantik halaman web |
| **CSS3** | Animasi, transisi, desain responsif |
| **JavaScript (Vanilla)** | Logika interaktif, gamifikasi, kalkulator |
| **Web Storage API** | Penyimpanan skor peringkat lokal di browser |
| **Canva AI** | Desain visual & aset antarmuka |
| **ChatGPT** | Konten soal & penjelasan materi |
| **Google Gemini** | Pengembangan kode & optimasi teknis |

---

## 🚀 Cara Menggunakan

### Untuk Peserta Didik
1. Buka file `Heat_Quest.html` di browser (Chrome, Firefox, Edge)
2. Masukkan nama lengkap pada kolom yang tersedia
3. Pilih menu yang diinginkan:
   - **📚 Pustaka Sains** — pelajari materi dulu sebelum kuis
   - **🎮 Main Sekarang** — langsung mulai tantangan kuis
4. Pilih tingkat kesulitan dan jawab setiap soal dalam 20 detik
5. Lihat hasil evaluasi dan review jawaban di akhir kuis

### Untuk Guru
1. Bagikan file `Heat_Quest.html` kepada peserta didik (via USB, WhatsApp, Google Drive, dll.)
2. Tidak memerlukan koneksi internet (dapat digunakan secara *offline*)
3. Minta siswa mencatat skor akhir mereka sebagai bahan evaluasi
4. Gunakan tab **Pustaka Sains Interaktif** sebagai bahan apersepsi atau penutup pembelajaran

---

## 📁 Struktur Proyek

```
web-indah/
│
├── Heat_Quest.html     # File utama aplikasi (self-contained)
├── README.md           # Dokumentasi proyek ini
└── Ringkasan_Lomba_Inovasi_Media_Pembelajaran_PPG_2026.md
```

> **Catatan:** `Heat_Quest.html` adalah file *self-contained* — seluruh CSS, JavaScript, dan konten tergabung dalam satu file sehingga mudah didistribusikan dan dijalankan tanpa dependensi eksternal.

---

## 👩‍💻 Identitas Pengembang

| | |
|--|--|
| **Nama** | Indah Safitriani |
| **Program** | Mahasiswa PPG Calon Guru |
| **Institusi** | Universitas Tidar |
| **Mata Pelajaran** | Ilmu Pengetahuan Alam (IPA) |
| **Jenjang Sasaran** | SMP / MTs — Fase D Kurikulum Merdeka |
| **Materi** | Bab Suhu, Kalor, dan Pemuaian |

---

## 🏆 Konteks Lomba

Media ini dikembangkan dalam rangka:

> **Lomba Inovasi Media Pembelajaran PPG Tingkat Nasional Tahun 2026**
> *Kategori B — Inovasi Media Pembelajaran Berbasis Digital dan Artificial Intelligence*
>
> Diselenggarakan oleh Program Studi Pendidikan Profesi Guru (PPG),
> Fakultas Keguruan dan Ilmu Pendidikan (FKIP), Universitas Tidar.

**Tema:** *"Inovasi Media Pembelajaran untuk Mewujudkan Pembelajaran yang Kreatif, Interaktif, dan Bermakna."*

---

## 📄 Lisensi & Etika Penggunaan AI

Seluruh konten, soal, dan materi pembelajaran dalam media ini telah **diverifikasi secara manual** oleh pengembang untuk memastikan:
- ✅ Keakuratan konten saintifik sesuai kurikulum
- ✅ Kesesuaian dengan Capaian dan Tujuan Pembelajaran resmi
- ✅ Penggunaan AI yang etis, bertanggung jawab, dan berintegritas akademik
- ✅ Tidak ada pelanggaran hak kekayaan intelektual pihak ketiga

*Pemanfaatan AI dalam pengembangan media ini mengikuti prinsip integritas akademik dan pedoman etika penggunaan teknologi AI dalam pendidikan.*
