# Kapok Vibe Coding

**Ngoding Tanpa Halu — Implementasi Spec Biar AI Gak Halu**

*E-book* berbahasa Indonesia tentang **Spec-Driven Development** bersama AI, dibangun menggunakan [Hugo](https://gohugo.io/) dan tema [hugo-book](https://github.com/alex-shpak/hugo-book).

- **Situs**: https://ilhamscahya.github.io/Kapok-Vibe-Coding/

## Menjalankan Secara Lokal

Membutuhkan **Hugo Extended**.

```bash
# Clone beserta submodule tema
git clone --recurse-submodules https://github.com/ilhamscahya/Kapok-Vibe-Coding.git
cd Kapok-Vibe-Coding

# Jalankan server lokal (termasuk draft)
hugo server -D
```

Jika tema `themes/hugo-book` belum terunduh:

```bash
git submodule update --init --recursive
```

## Build Produksi

```bash
hugo --gc --minify
```

## Lisensi

© 2026 Ilham Cahya Suherman. Konten dilisensikan di bawah [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
