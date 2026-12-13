---
title: "Bab 1: Mengapa Vibe Coding Mentok di Proyek Nyata"
weight: 11
draft: true
---

# Bab 1: Mengapa *Vibe Coding* Mentok di Proyek Nyata

> [!NOTE]
> **Status:** Kerangka penulisan siap diisi oleh penulis.  
> **Target panjang:** ~3.500 kata | **Gaya bahasa:** Semi-formal profesional | **Pendekatan:** Kasus umum & contoh mikro bervariasi.

<!--
PANDUAN PEMBUKA BAB (~200–300 kata)
Tujuan: Langsung menangkap perhatian pembaca (Engineer, Tech Lead, PM) dan mengunci posisi buku: tidak anti-vibe coding, tapi membahas titik batasnya.
Poin yang bisa diangkat:
- Gambaran momen "ajaib" saat pertama kali mencoba vibe coding (prototipe jalan dalam hitungan jam).
- Kontras: apa yang terjadi ketika aplikasi itu bukan lagi demo akhir pekan, melainkan produk nyata dengan pengguna dan aturan bisnis yang terus bertambah.
- Kalimat tesis bab ini: masalahnya bukan pada kemampuan AI menulis kode, melainkan cara kita bekerja dengannya.
-->

## 1. Ilusi Kecepatan di Jam Pertama

<!--
TARGET: ~900 kata
Fokus: Membedah mekanisme mengapa vibe coding cepat di awal tapi melambat drastis saat kompleksitas naik.
Kerangka alur argumen:
1. Mengapa vibe coding sangat efektif untuk prototipe & eksplorasi ide (validasi visual cepat, biaya eksperimen rendah, tidak ada beban kompatibilitas).
2. Titik balik saat proyek mulai nyata: aturan bisnis bercabang, banyak berkas saling bergantung, ada data pengguna dan state yang harus dijaga.
3. Tiga gejala klasik saat vibe coding mulai mentok (ilustrasikan dengan contoh mikro bervariasi, mis. validasi form/diskon, hak akses peran, atau alur notifikasi):
   - Asumsi liar AI: karena konteks tidak tertulis, AI menebak aturan bisnis yang paling "umum" tapi keliru untuk kasus kita.
   - Regresi berantai: memperbaiki satu bug lewat prompt malah merusak fitur lain yang sebelumnya sudah benar.
   - Lingkaran revisi & kelelahan review: waktu yang dihemat saat mengetik kode habis untuk mengecek ulang, memperbaiki hasil, dan menebak perubahan mana yang aman.
-->

```mermaid
flowchart LR
    A["Prompt singkat"] --> B["AI menebak asumsi bisnis"]
    B --> C["Kode jalan untuk kasus normal"]
    C --> D["Muncul kasus tepi / fitur baru"]
    D --> E["Prompt perbaikan ad-hoc"]
    E --> F["Regresi di bagian lain"]
    F --> D
```

<!-- Catatan: Diagram di atas boleh Anda sesuaikan label atau alurnya agar pas dengan narasi yang Anda tulis. -->

## 2. Ketika AI Mengubah Kalkulasi Tim Kecil

<!--
TARGET: ~700 kata
Fokus: Dampak ekonomi & skala kerja AI terhadap tim kecil secara umum (bukan studi kasus spesifik kantor).
Kerangka alur argumen:
1. Realitas lama tim kecil (mis. 2–5 orang): banyak pekerjaan penting yang terus ditunda—merapikan sistem warisan (legacy), mengganti proses manual/spreadsheet jadi aplikasi, atau membangun modul pendukung—karena biaya dan risiko pengerjaannya terlalu tinggi dibanding kapasitas tim.
2. Pergeseran kalkulasi: coding agent memangkas biaya dan waktu implementasi kode secara drastis. Pekerjaan yang dulu butuh berminggu-minggu kini bisa dicapai jauh lebih cepat.
3. Jebakan dari kalkulasi baru ini: kecepatan produksi kode tidak otomatis menurunkan kompleksitas sistem. Tanpa disiplin rekayasa yang sepadan, tim kecil hanya memproduksi utang teknis lebih cepat.
4. Kesimpulan subbab: peluang besar tim kecil di era AI hanya bisa dipetik jika cara kerjanya naik kelas dari sekadar prompt cepat ke alur kerja yang terkendali.
-->

## 3. Dari Asisten ke Pemegang Tugas

<!--
TARGET: ~800 kata
Fokus: Evolusi 3 fase generik cara kerja manusia dan AI (tanpa penomoran level proprietary).
Kerangka alur argumen:
1. Fase 1 — Asisten Kode: AI membantu di tingkat baris/fungsi atau tanya-jawab terpisah. Manusia tetap memegang penuh rancangan, struktur, dan eksekusi berkas demi berkas.
2. Fase 2 — Pemegang Tugas (Single Agent): AI diberi satu tugas utuh (mis. satu fitur atau perbaikan bug lengkap), mampu membaca banyak berkas, mengubah kode, dan menjalankan pengujian secara mandiri. Di sini cara memberi instruksi mulai sangat menentukan.
3. Fase 3 — Orkestrasi Tim Agent: Beberapa agent dengan fokus berbeda (mis. perencana, pelaksana, penguji) bekerja paralel dalam satu alur terkoordinasi. Tanpa aturan main tertulis, fase ini justru paling cepat menimbulkan konflik kode.
4. Mengapa transisi dari Fase 1 ke Fase 2–3 sering gagal: banyak tim sudah memakai tool Fase 2–3, tetapi masih menggunakan kebiasaan kerja Fase 1 (instruksi lisan/prompt singkat yang ambigu).
-->

| Aspek | Fase 1: Asisten Kode | Fase 2: Pemegang Tugas (*Single Agent*) | Fase 3: Orkestrasi Tim *Agent* |
| :--- | :--- | :--- | :--- |
| **Unit kerja AI** | Baris kode, fungsi tunggal, potongan jawaban | Satu tugas/fitur utuh lintas berkas | Beberapa tugas paralel lintas peran |
| **Peran utama manusia** | Menulis & menyusun seluruh kode | Merumuskan tugas & memverifikasi hasil | Merancang spesifikasi, aturan main, & orkestrasi |
| **Sumber kegagalan utama** | Saran kode kurang kontekstual | Instruksi ambigu sehingga AI menebak-nebak | Konflik antar-*agent* & beban kognitif *review* |
| **Kebutuhan spesifikasi** | Rendah (cukup konteks lokal) | Tinggi (kriteria selesai harus jelas) | Sangat tinggi (aturan bersama & batas cakupan tegas) |

<!-- Catatan: Silakan ubah baris/isi tabel agar sesuai dengan penekanan Anda. -->

## 4. Empat Prinsip Pembagian Peran Manusia dan AI

<!--
TARGET: ~700 kata
Fokus: Menetapkan batas tanggung jawab yang sehat agar AI tetap jadi pengungkit, bukan sumber masalah baru.
Kerangka 4 prinsip (bahas masing-masing + luruskan miskonsepsi yang sering muncul di tim):
1. Manusia menentukan *apa* yang dibangun (arah produk, prioritas, batasan bisnis, dan definisi "selesai").
2. AI mengeksekusi implementasi (menulis kode, menyusun boilerplate, menjalankan iterasi teknis sesuai koridor).
3. Manusia memeriksa dan memvalidasi hasil (bukan hanya melihat "jalan atau tidak", tapi memastikan keamanan, kasus tepi, dan keterawatan).
4. Manusia tetap bertanggung jawab penuh atas hasil akhirnya (akuntabilitas di produksi tidak pernah bisa didelegasikan ke model AI).
-->

## 5. Ringkasan dan Poin Kunci

<!--
TARGET: ~200 kata
Fokus: Penutup padat + jembatan mulus ke Bab 2 (Spec-Driven Development).
- 3–5 poin kunci yang merangkum Bab 1 (bisa berupa daftar singkat atau paragraf penutup).
- Pertanyaan transisi ke Bab 2: Jika instruksi singkat tidak cukup untuk mengendalikan AI di Fase 2 dan 3, lalu seperti apa bentuk aturan main tertulis yang efektif sebelum satu baris kode pun dibuat?
-->
