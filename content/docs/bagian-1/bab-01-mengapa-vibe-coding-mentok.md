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
PANDUAN PEMBUKA BAB (~200 kata)
Tujuan: Langsung menangkap perhatian pembaca (Engineer, Tech Lead, PM) agar sesuai judul bab sekaligus mengunci posisi buku: tidak anti-AI dan tidak anti-vibe coding.
Poin yang bisa diangkat:
- Paradoks vibe coding: terasa ajaib saat membuat prototipe di jam pertama, tapi mulai melelahkan ketika berubah menjadi produk nyata dengan pengguna dan aturan bisnis yang terus bertambah.
- Janji bab ini: memahami mengapa tim kecil kini sulit mengabaikan AI, di titik mana vibe coding mentok, serta peta cara kerja dan pembagian peran yang lebih sehat.
-->

## 1. Ketika AI Mengubah Kalkulasi Tim Kecil

<!--
TARGET: ~600 kata
Fokus: Panggung latar mengapa AI menjadi kebutuhan realistis bagi tim perangkat lunak—tanpa meremehkan rekayasa perangkat lunak tradisional.
Kerangka alur argumen:
1. Batas kapasitas kerja manual di tim kecil (mis. 2–5 orang): bukan soal tim tidak mampu, melainkan keterbatasan waktu dan tenaga (bottleneck kapasitas). Banyak pekerjaan penting akhirnya terus tertunda—merapikan sistem warisan (legacy), mengganti proses manual/spreadsheet menjadi aplikasi, atau membangun modul internal—karena biaya implementasinya terlalu tinggi dibanding jumlah orang.
2. Pergeseran kalkulasi berkat AI: coding agent memangkas biaya penulisan kode rutin, boilerplate, dan eksperimen awal secara drastis. Pekerjaan yang dulu memakan berminggu-minggu kini masuk akal untuk dikerjakan oleh tim kecil.
3. Jembatan ke Subbab 2: Karena janji kecepatan itulah, pintu masuk paling populer bagi hampir semua developer dan tim adalah cara termudah—mengetik instruksi singkat dan membiarkan AI langsung menghasilkan kode (vibe coding).
-->

## 2. Ilusi Kecepatan di Jam Pertama

<!--
TARGET: ~900 kata
Fokus: Membedah mekanisme mengapa vibe coding sangat memukau untuk prototipe, tetapi melambat drastis saat proyek nyata membesar.
Kerangka alur argumen:
1. Mengapa vibe coding tetap unggul untuk prototipe & eksplorasi ide (validasi visual cepat, biaya eksperimen rendah, belum ada beban kompatibilitas data).
2. Titik balik saat proyek mulai nyata: aturan bisnis bercabang, banyak berkas saling bergantung, dan ada state serta data pengguna yang tidak boleh rusak.
3. Tiga gejala klasik saat vibe coding mentok (ilustrasikan dengan contoh mikro bervariasi, mis. aturan diskon/validasi form, hak akses peran, atau alur notifikasi):
   - Asumsi liar AI: karena konteks dan aturan bisnis tidak tertulis, AI menebak pola paling "umum" yang keliru untuk kasus kita.
   - Regresi berantai: memperbaiki satu bug lewat prompt ad-hoc malah merusak fitur lain yang sebelumnya sudah berjalan baik.
   - Lingkaran revisi & kelelahan review: waktu yang dihemat saat mengetik kode habis untuk mengecek ulang, menambal hasil, dan menebak perubahan mana yang aman.
4. Jembatan ke Subbab 3: Masalahnya bukan pada kemampuan model AI menulis kode, melainkan ketidaksesuaian cara kerja—kita mulai menyerahkan tugas besar, tetapi masih memakai kebiasaan instruksi singkat.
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
TARGET: ~750 kata
Fokus: Menetapkan batas tanggung jawab yang sehat agar AI tetap jadi pengungkit, bukan sumber masalah baru.
Kerangka 4 prinsip (bahas masing-masing + luruskan miskonsepsi yang sering muncul di tim):
1. Manusia menentukan *apa* yang dibangun (arah produk, prioritas, batasan bisnis, dan definisi "selesai").
2. AI mengeksekusi implementasi (menulis kode, menyusun boilerplate, menjalankan iterasi teknis sesuai koridor).
3. Manusia memeriksa dan memvalidasi hasil (bukan hanya melihat "jalan atau tidak", tapi memastikan keamanan, kasus tepi, dan keterawatan).
4. Manusia tetap bertanggung jawab penuh atas hasil akhirnya (akuntabilitas di produksi tidak pernah bisa didelegasikan ke model AI).
-->

## 5. Ringkasan dan Poin Kunci

<!--
TARGET: ~250 kata
Fokus: Penutup padat + jembatan mulus ke Bab 2 (Spec-Driven Development).
- 3–5 poin kunci yang merangkum Bab 1 (bisa berupa daftar singkat atau paragraf penutup).
- Pertanyaan transisi ke Bab 2: Jika instruksi singkat tidak cukup untuk mengendalikan AI di Fase 2 dan 3, lalu seperti apa bentuk aturan main tertulis yang efektif sebelum satu baris kode pun dibuat?
-->
