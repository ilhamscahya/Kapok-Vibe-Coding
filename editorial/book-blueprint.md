# Book Blueprint & Editorial Guide

Dokumen ini menjadi panduan utama penulisan, penyuntingan, dan penerbitan fisik buku *Spec-Driven Development & Agentic Workflow* oleh **Ilham Cahya Suherman**.

---

## 1. Profil & Positioning Buku

| Elemen | Keputusan |
| :--- | :--- |
| **Pembaca Utama** | *Tech practitioners & team leads* — Software Engineers, Tech Leads, dan Product Managers di Indonesia yang membangun produk nyata bersama *coding agent* AI. |
| **Masalah yang Dijawab** | *Vibe coding* cepat untuk prototipe, tetapi rapuh di proyek nyata (AI menebak-nebak, kode melenceng, regresi berulang, beban *review* membengkak, dan risiko keamanan data). |
| **Janji Buku (Value Proposition)** | Panduan praktis berbasis pengalaman nyata untuk beralih dari *vibe coding* ke **Spec-Driven Development** dan **Agentic Workflow** yang terkendali, aman secara regulasi (UU PDP), dan berkelanjutan bagi tim. |
| **Pendekatan Isi** | *Tool-agnostic principles* + template siap pakai. Nama *tool*, *framework* (mis. *Spec Kit*, *BMad Method*), dan jenis *coding agent* dipakai hanya sebagai ilustrasi yang mudah diganti agar buku tetap relevan 2–5 tahun di rak toko buku. |
| **Target Ketebalan** | Ringkas & padat: **160–220 halaman cetak** (~35.000–45.000 kata), terdiri dari **4 Bagian, 10 Bab, dan 1 Lampiran Kit Template**. |
| **Strategi Repo & Cetak** | Repo Hugo ini berfungsi sebagai *living draft* dan *companion site*. Naskah penuh disusun di sini terlebih dahulu; saat pengajuan ke penerbit lokal, repo dapat diatur menjadi privat atau hanya menampilkan bab sampel + template publik sesuai kesepakatan kontrak penerbit. |

---

## 2. Judul Kerja & Posisi Editorial

- **Judul Kerja Utama (Buku Fisik):**
  **`Spec First: Membangun Perangkat Lunak Bersama AI Agent, Melampaui Vibe Coding`**
- **Posisi Editorial yang Dijaga:** Buku ini **tidak anti-*vibe coding***. *Vibe coding* tetap diakui relevan dan efektif untuk eksplorasi ide maupun *rapid prototyping*. Fokus buku ini adalah tahap berikutnya: bagaimana tim perangkat lunak "naik kelas" dari prototipe cepat menuju sistem produksi nyata yang rapi, aman, dan berkelanjutan melalui *Spec-Driven Development* dan orkestrasi *AI agent*.
- **Opsi Cadangan (jika redaksi penerbit meminta alternatif):**
  1. *After Vibe Coding: Membangun Perangkat Lunak Nyata dengan Spec dan Agentic AI*
  2. *Setelah Vibe Coding: Cara Tim Kecil Membangun Produk Nyata dengan Spec dan Agent AI*
  3. *Tulis Spec, Bukan Tebakan: Rekayasa Perangkat Lunak Bersama Agentic AI*

> **Catatan Pasar:** Hindari judul *"Beyond Vibe Coding"* karena sudah digunakan oleh buku terbitan O'Reilly karya Addy Osmani.

---

## 3. Panduan Gaya Bahasa & Sudut Pandang

Terdapat pemisahan gaya yang tegas antara **naskah buku** dan **konten web/blog**:

### A. Naskah Buku (`content/docs/`) — **Semi-Formal Profesional**
- **Rujukan nada**: Buku teknis populer terbitan O'Reilly / Elex Media Komputindo versi Indonesia yang rapi namun tetap mengalir dan enak dibaca.
- **Sudut pandang**: Menggunakan **"kita"** (mengajak pembaca) dan **"kami" / "penulis"** saat membagikan pengalaman lapangan.
- **Diksi**: Menggunakan Bahasa Indonesia baku yang luwes (*tidak*, *membuat*, *menulis kode*, *terkendali*), menghindari bahasa percakapan terlalu kasual (*gak*, *bikin*, *ngarang*, *muter-muter*) di badan teks utama.
- **Istilah teknis Inggris**: Boleh dipertahankan dan dicetak miring pada kemunculan penting (*Spec-Driven Development*, *vibe coding*, *agentic workflow*, *cognitive overload*, *acceptance criteria*) selama sudah dijelaskan maknanya secara ringkas saat pertama kali muncul.
- **Anti-AI Slop**: Hindari kalimat klise, transisi mekanis, daftar berulang tanpa contoh konkret, dan klaim berlebihan. Setiap konsep wajib diikuti contoh nyata, analogi, atau langkah yang dapat langsung dipraktikkan.

### B. Blog & Halaman Web (`content/_index.md`, artikel pendamping) — **Semi-Santai Populer**
- Bahasa lebih luwes seperti mengobrol dengan rekan kerja di industri teknologi, tetap informatif dan tidak kehilangan kredibilitas.

---

## 4. Aturan Anonimisasi & Keamanan Konten

Bahan pengalaman nyata diekstrak menjadi **pola, prinsip, angka ilustratif, dan contoh singkat yang berdiri sendiri** di setiap bab—**bukan** narasi studi kasus internal yang bersambung.

| Yang DILARANG Masuk ke Naskah | Pengganti yang Aman & Generik |
| :--- | :--- |
| Nama proyek internal (mis. *Nara*, *Aplikasi A–D*) | "sebuah platform manajemen talenta internal", "konsolidasi beberapa aplikasi lama" |
| Nama platform internal (*Orbit*, *Dermaga*, *Prisma*) | "papan kendali tugas (*control plane*)", "lingkungan eksekusi terisolasi", "layanan gerbang model AI (*AI model gateway*)" |
| Nama integrasi/sistem internal spesifik (*Entra ID*) | "layanan direktori identitas perusahaan (*identity provider*)" |
| Versi model AI yang terlalu spesifik sebagai patokan permanen (*DeepSeek V4.1 Flash*, *Claude Opus 5.5*, *MiMo V2.6 Pro*) | "model cepat dan hemat biaya", "model penalaran tingkat tinggi", "model cadangan" (jika menyebut nama keluarga model, jadikan contoh sementara saja) |
| Tanggal internal proyek dan nama organisasi | "dalam rentang kurang dari tiga bulan", "pada satu fase pengembangan awal" |

---

## 5. Struktur Buku & Peta Bahan (10 Bab + Lampiran)

### Bagian I — Pergeseran Cara Kerja: Dari Asisten ke Pemegang Tugas
*Fokus: Mengapa cara lama memakai AI gagal di proyek besar, dan perubahan pola pikir menuju kerja agentic.*

1. **Bab 1: Mengapa *Vibe Coding* Mentok di Proyek Nyata** (~3.500 kata)
   - *Inti*: Mengapa *vibe coding* unggul untuk prototipe namun rapuh saat cakupan membesar; bagaimana AI mengubah kalkulasi proyek besar bagi tim kecil; peta level adopsi AI (Asisten → *Agentic* L4 → *Orchestration* L5); empat langkah pembagian tanggung jawab manusia–AI.
2. **Bab 2: *Spec-Driven Development* — Menulis Aturan Main Sebelum Kode** (~4.000 kata)
   - *Inti*: Mengapa spesifikasi tertulis mengalahkan *prompt* panjang; alur lengkap SDD (*Constitution → User Spec → Clarification → Technical Plan → Task Breakdown → Consistency Check → Implementation → Spec Sync*); jalur pendek untuk perbaikan *bug*; gambaran pilihan kerangka kerja (mis. *Spec Kit*, *BMad Method*).

### Bagian II — Membangun Fondasi & Spesifikasi yang Tegas
*Fokus: Praktik konkret menulis aturan main, konteks, dan keputusan agar agent tidak menebak-nebak.*

3. **Bab 3: Konstitusi Proyek dan Seni Menulis Konteks** (~3.500 kata)
   - *Inti*: Menyusun Konstitusi Proyek sejak hari pertama (*tech stack*, standar uji, aturan keamanan); melatih keterampilan menulis konteks (tujuan, batasan, kriteria selesai, contoh) karena yang dimaksud belum tentu sama dengan yang tertulis; membatasi cakupan fase secara tegas; kaidah perbaikan pertama: periksa konteks sebelum menyalahkan model.
4. **Bab 4: Klarifikasi, *Decision Log*, dan Pencegahan Konflik Paralel** (~3.500 kata)
   - *Inti*: Menjawab pertanyaan kritis dan kasus tepi sebelum *coding* (ilustrasi fitur siklus hidup akun & aturan masa berlaku kontrak); mencatat keputusan bernomor dan bertanggal agar terbaca oleh setiap *agent*; menetapkan pemilik tunggal (*single owner*) untuk perubahan struktur data bersama agar *agent* paralel tidak saling menimpa; menyelaraskan ulang spesifikasi setelah kode selesai.

### Bagian III — Orkestrasi *Agent*, Pemeriksaan Hasil, dan Dinamika Tim
*Fokus: Cara menyusun tim agent, menjaga kualitas lewat manusia, dan melindungi ritme kerja tim.*

5. **Bab 5: Menyusun Tim *Agent* dan Arsitektur Alur Kerja** (~4.000 kata)
   - *Inti*: Pembagian peran *agent* seperti tim pengembang (PM, *Tech Lead*, *Backend*, *Frontend*, *UI/UX*, *QA*, *Senior Debugger*, plus peran pendukung *Analyst*, *AI Engineer*, *Coordinator*); empat pilar infrastruktur *agentic* yang saling terhubung (*Control Plane*, *Isolated Execution*, *Git/CI-CD*, *Model Gateway*); evaluasi ragam *tool* (CLI agent, IDE agent, papan orkestrasi).
6. **Bab 6: Bagian Manusia — Visi, Keputusan, Selera, dan Strategi *Review*** (~4.000 kata)
   - *Inti*: Prinsip *"AI mencerminkan penggunanya"*; tiga wilayah yang tetap milik manusia (visi, keputusan, selera); menghadapi volume kode besar melalui pemeriksaan berbasis pengujian (*test-driven verification*) dan kriteria "benar" yang tegas sejak awal; *tiered review* (mandiri, bersama, hingga inspeksi baris kode); mengelola kode AI yang terlalu panjang dan menyisihkan waktu *refactoring*.
7. **Bab 7: Mengelola Tim Paralel, Peran Cair, dan Beban Kognitif** (~3.500 kata)
   - *Inti*: Transisi dari kerja berurutan ke pola paralel; mencairnya batas peran (ketika PM atau peran lain dapat ikut membangun bagian di luar spesialisasi utamanya berkat spesifikasi yang jelas); bahaya *cognitive overload* dan pentingnya berani berhenti sejenak untuk mengevaluasi beban tim; menyamakan ekspektasi bahwa AI mempercepat penulisan kode (mis. dua minggu menjadi beberapa hari), tetapi validasi, uji terima, dan persiapan *go-live* tetap membutuhkan waktunya sendiri.

### Bagian IV — Keamanan, Ekonomi AI, dan Skala Organisasi
*Fokus: Aspek produksi yang sering dilupakan buku tutorial AI: hukum, privasi, biaya token, dan adopsi nyata.*

8. **Bab 8: Keamanan Data, Privasi, dan Kepatuhan Regulasi di Indonesia** (~3.500 kata)
   - *Inti*: Menjadikan keamanan sebagai syarat sejak hari pertama; acuan regulasi Indonesia (UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi / UU PDP, UU ITE, PP No. 71 Tahun 2019, dan SE Menkominfo No. 9 Tahun 2023 tentang Etika AI); tiga pagar pengaman wajib (*dummy data*, larangan *secret key* bagi *agent*, aturan keamanan tertulis di Konstitusi Proyek); prinsip akses secukupnya (*least privilege*) dan penilaian keamanan sebelum memilih *tool*.
9. **Bab 9: Ekonomi Token, Pemilihan Model, dan Mengukur Nilai Nyata** (~3.500 kata)
   - *Inti*: Realitas skala konsumsi token saat *agent* bekerja harian (ilustrasi miliaran token per bulan) dan kewajiban memantau pemakaian; strategi pemilihan banyak model (*routing* model cepat vs. penalaran kuat + cadangan agar bebas *vendor lock-in*); kerangka mengukur efisiensi biaya per fitur dan membandingkan nilai bisnis secara objektif.
10. **Bab 10: Memulai Adopsi di Tim Anda (Peta Jalan 30 Hari Pertama)** (~3.000 kata)
    - *Inti*: Memilih proyek percontohan berisiko rendah; 12 pelajaran praktis (sebelum mulai & selama bekerja); jebakan umum (*anti-patterns*); agenda eksperimen lanjutan (evaluasi biaya vs. nilai dan perbandingan *framework* SDD sesuai skala organisasi).

### Lampiran — Kit Template Siap Pakai (~3.000 kata)
- Template Konstitusi Proyek (*Project Constitution*)
- Template Spesifikasi Fitur & Kriteria Penerimaan
- Template *Decision Log* Bernomor dan Bertanggal
- Daftar Periksa Keamanan Data & Kepatuhan (UU PDP)
- Daftar Periksa *Review* & Beban Kerja Tim Paralel

---

## 6. Alur Produksi & Kualitas Per Bab

Setiap bab ditulis mengikuti tiga tahapan terstandar:
1. **Penyusunan Draf (`doc-coauthoring`)**: Mengumpulkan contoh nyata & sudut pandang penulis → menyusun subbab secara iteratif → uji keterbacaan.
2. **Audit Editorial (`egm-comprehension` + `egm-style`)**: Memastikan tidak ada jargon tak terjelaskan bagi pembaca non-spesialis (PM/Tech Lead) dan struktur argumen rapat tanpa pengulangan.
3. **Penghalusan Bahasa (`humanizer` + penyuntingan Bahasa Indonesia)**: Memastikan tulisan terasa alami, jernih, dan bebas pola kalimat khas AI.
