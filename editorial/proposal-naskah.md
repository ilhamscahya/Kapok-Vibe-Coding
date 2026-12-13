# Proposal Naskah Buku

> Dokumen ini disiapkan sebagai draf awal **Proposal Naskah** untuk diajukan ke penerbit lokal Indonesia (seperti Elex Media Komputindo, Penerbit Andi, Gramedia, atau penerbit independen). Bagian bertanda `[Lengkapi: ...]` perlu diisi sesuai data pribadi penulis sebelum dikirim.

---

## 1. Identitas Naskah

- **Judul Kerja (Working Title):** *Spec First: Membangun Perangkat Lunak Bersama AI Agent, Melampaui Vibe Coding*
- **Alternatif Judul:**
  1. *After Vibe Coding: Membangun Perangkat Lunak Nyata dengan Spec dan Agentic AI*
  2. *Setelah Vibe Coding: Cara Tim Kecil Membangun Produk Nyata dengan Spec dan Agent AI*
- **Penulis:** Ilham Cahya Suherman
- **Kategori / Rak Toko Buku:** Komputer & Teknologi / Rekayasa Perangkat Lunak / Manajemen Produk & Tim Teknologi
- **Bahasa:** Bahasa Indonesia (gaya semi-formal populer, mengalir, dan praktis)
- **Estimasi Panjang Naskah:** ~38.000–45.000 kata (± 160–220 halaman cetak, ukuran standar 14 × 21 cm atau 15 × 23 cm)
- **Status Naskah:** Kerangka final & pengantar selesai; naskah penuh dalam proses penulisan terstruktur (target rampung: `[Lengkapi: Bulan/Tahun]`)
- **Kontak Penulis:** `[Lengkapi: Email / Nomor WhatsApp / LinkedIn / GitHub]`

---

## 2. Sinopsis Singkat (Untuk Sampul Belakang & Pitch Editor)

*Vibe coding* sangat efektif untuk eksplorasi ide dan *rapid prototyping*: cukup ketik beberapa kalimat *prompt*, purwarupa aplikasi langsung berjalan dalam hitungan jam. Namun, begitu proyek bergerak melampaui prototipe menuju sistem produksi nyata dengan banyak fitur saling terkait dan data pengguna sungguhan, pendekatan serba cepat itu mulai menemui batasnya. AI mulai menebak-nebak kebutuhan, mengubah kode yang tidak diminta, dan membuat tim terjebak dalam lingkaran revisi serta *review* kode yang melelahkan.

Buku ini lahir dari pengalaman nyata membangun platform perangkat lunak berskala organisasi menggunakan *agentic AI* dalam kapasitas tim yang terbatas. Pelajaran utamanya sederhana namun mendasar: **obat dari AI yang melenceng bukanlah *prompt* yang semakin panjang, melainkan spesifikasi tertulis yang tegas sebelum satu baris kode pun dibuat.**

Melalui pendekatan **Spec-Driven Development** dan orkestrasi *agent* yang terukur, buku ini memandu *Software Engineer*, *Tech Lead*, dan *Product Manager* dari awal hingga siap produksi—mulai dari menyusun Konstitusi Proyek, menulis konteks yang tidak ambigu, membagi peran tim *agent*, mengelola beban kognitif kerja paralel, menjaga kepatuhan terhadap **UU Pelindungan Data Pribadi (UU PDP)**, hingga mengendalikan biaya token secara realistis. Dilengkapi template siap pakai dan diagram alur yang *tool-agnostic*, buku ini menjadi pegangan praktis agar tim teknologi Indonesia dapat memanfaatkan AI secara cepat, rapi, dan bertanggung jawab.

---

## 3. Latar Belakang & Urgensi Pasar

1. **Gelombang Adopsi AI Coding di Indonesia Sedang Memasuki Fase Realistis:** Ribuan *developer*, *startup*, BUMN, dan perusahaan korporasi di Indonesia sudah menggunakan asisten maupun *coding agent* AI. Namun, mayoritas masih berhenti di tahap coba-coba (*vibe coding*) dan mulai mengalami kelelahan akibat kode yang sulit dirawat.
2. **Kekosongan Buku Berbahasa Indonesia yang Praktis & Kontekstual:** Sebagian besar buku AI di toko buku lokal masih berupa pengenalan umum tentang *prompting* atau teori *machine learning*. Belum banyak buku lokal yang membahas **alur kerja pengembangan perangkat lunak nyata dengan *agentic AI*** sekaligus menyentuh konteks regulasi Indonesia (UU PDP, UU ITE, PP 71/2019, dan SE Menkominfo tentang Etika AI).
3. **Umur Panjang (Evergreen) di Rak Toko Buku:** Alih-alih menjadi buku tutorial satu aplikasi tertentu yang cepat usang dalam 6 bulan, buku ini berfokus pada **prinsip, arsitektur alur kerja, dan template *tool-agnostic*** yang tetap relevan lintas model dan lintas *tool*.

---

## 4. Keunggulan Buku (Unique Selling Points)

- **Berangkat dari Pengalaman Produksi Nyata:** Disusun dari pelajaran membangun sistem nyata berkapasitas tim kecil—termasuk sisi pahit seperti kode AI yang terlalu panjang, *cognitive overload* akibat kerja paralel, dan skala konsumsi token harian.
- **Menjembatani Teknis dan Tim Produk:** Tidak hanya untuk *programmer*, tetapi juga relevan bagi *Tech Lead* dan *Product Manager* yang menentukan prioritas, spesifikasi, dan ekspektasi rilis.
- **Konteks Regulasi & Keamanan Indonesia:** Membahas langsung praktik kepatuhan UU PDP, penggunaan *dummy data*, larangan *secret key* pada *agent*, dan tata kelola keamanan sejak hari pertama.
- **Langsung Bisa Dipraktikkan:** Dilengkapi **Lampiran Kit Template Siap Pakai** (*Project Constitution*, *Feature Spec*, *Decision Log*, *Security Checklist*, dan *Review Matrix*) plus situs pendamping daring.

---

## 5. Target Pembaca

- **Pembaca Primer:**
  - *Software Engineer* (menengah hingga senior) yang sudah memakai asisten/*agent* AI dan ingin alur kerja lebih rapi.
  - *Tech Lead*, *Engineering Manager*, dan *Software Architect* yang ingin menerapkan *agentic workflow* di timnya secara aman.
  - *Product Manager* dan *System Analyst* yang perlu menuliskan spesifikasi agar dapat dieksekusi dengan akurat oleh tim manusia maupun AI.
- **Pembaca Sekunder:**
  - *CTO*, *Founder startup*, dan pengambil keputusan TI di perusahaan/instansi.
  - Mahasiswa tingkat akhir atau *indie builder* yang ingin memahami standar kerja industri modern di era AI.

---

## 6. Pemetaan Buku Pembanding

- ***Beyond Vibe Coding: From Coder to AI-Era Developer*** (Addy Osmani, O'Reilly) — membuktikan tingginya permintaan global untuk buku yang membahas transisi dari *vibe coding* ke rekayasa perangkat lunak era AI, namun berfokus pada perspektif pengembang individu dan konteks global berbahasa Inggris.
- ***Process Over Magic*** (Uberto Barbini, The Pragmatic Bookshelf) — menekankan pentingnya disiplin proses dibandingkan "keajaiban" *prompting* ad-hoc, namun belum membahas orkestrasi banyak *agent* dalam tim lintas peran maupun konteks kepatuhan regulasi Indonesia.
- **Buku-buku *Prompt Engineering* lokal/terjemahan** — umumnya berfokus pada penggunaan individual *chatbot* (level asisten), belum membahas *Spec-Driven Development*, dinamika beban kognitif tim paralel, ekonomi token, dan kepatuhan UU PDP.
- **Posisi buku ini:** Mengisi celah sebagai **buku pegangan praktik tim perangkat lunak modern di era *agentic AI* dalam Bahasa Indonesia** yang membumi, *tool-agnostic*, dan relevan dengan regulasi nasional.

---

## 7. Kerangka Daftar Isi

**Kata Pengantar**

**Bagian I — Pergeseran Cara Kerja: Dari Asisten ke Pemegang Tugas**
- **Bab 1:** Mengapa *Vibe Coding* Mentok di Proyek Nyata
- **Bab 2:** *Spec-Driven Development* — Menulis Aturan Main Sebelum Kode

**Bagian II — Membangun Fondasi & Spesifikasi yang Tegas**
- **Bab 3:** Konstitusi Proyek dan Seni Menulis Konteks
- **Bab 4:** Klarifikasi, *Decision Log*, dan Pencegahan Konflik Paralel

**Bagian III — Orkestrasi *Agent*, Pemeriksaan Hasil, dan Dinamika Tim**
- **Bab 5:** Menyusun Tim *Agent* dan Arsitektur Alur Kerja
- **Bab 6:** Bagian Manusia — Visi, Keputusan, Selera, dan Strategi *Review*
- **Bab 7:** Mengelola Tim Paralel, Peran Cair, dan Beban Kognitif

**Bagian IV — Keamanan, Ekonomi AI, dan Skala Organisasi**
- **Bab 8:** Keamanan Data, Privasi, dan Kepatuhan Regulasi di Indonesia
- **Bab 9:** Ekonomi Token, Pemilihan Model, dan Mengukur Nilai Nyata
- **Bab 10:** Memulai Adopsi di Tim Anda (Peta Jalan 30 Hari Pertama)

**Lampiran — Kit Template Siap Pakai**
1. Template Konstitusi Proyek (*Project Constitution*)
2. Template Spesifikasi Fitur & Kriteria Penerimaan
3. Template *Decision Log* Bernomor dan Bertanggal
4. Daftar Periksa Keamanan Data & Kepatuhan (UU PDP)
5. Matriks *Review* & Evaluasi Beban Kerja Tim Paralel

---

## 8. Profil Penulis & Rencana Promosi

- **Profil Singkat Penulis:**
  `[Lengkapi: 1–2 paragraf singkat tentang latar belakang Ilham Cahya Suherman — peran di industri teknologi, pengalaman memimpin/membangun produk digital, dan keterlibatan langsung dalam penerapan agentic workflow.]`
- **Aset & Rencana Promosi Pendukung:**
  - Situs pendamping buku (*companion site*) yang memuat sampel bab dan template siap unduh.
  - `[Lengkapi: Kanal sosial media / LinkedIn / GitHub / komunitas developer / rencana sesi sharing, webinar, atau bedah buku di komunitas teknologi Indonesia.]`

---

## 9. Lampiran yang Disertakan Saat Pengajuan ke Penerbit

Saat mengirim proposal ini ke redaksi penerbit, sertakan:
1. Dokumen Proposal Naskah ini (PDF/DOCX).
2. Minimal **1–2 Bab Sampel utuh** (disarankan: **Bab 1** dan **Bab 2** atau **Bab 3**) untuk menunjukkan kualitas penulisan dan gaya bahasa.
