---
title: Ngoding Tanpa Halu
description: Catatan praktik Spec-Driven Development biar coding agent gak halu dan gak muter-muter di revisi.
layout: landing
images:
  - cover.jpg
---

<header class="hero-plate">
  <figure class="hero-figure">
    <div class="hero-cover-frame">
      <img class="hero-cover" src="cover.jpg" alt="Sampul Buku Ngoding Tanpa Halu — St. Jerome in His Study oleh Albrecht Dürer">
    </div>
    <figcaption class="hero-caption">Gbr. I — St. Jerome in His Study, A. Dürer (1514)</figcaption>
  </figure>

  <div class="hero-content">
    <p class="hero-kicker">E-Book · Spec-Driven Development</p>
    <h1>Ngoding Tanpa Halu</h1>
    <p class="hero-subtitle">Implementasi spec biar AI gak halu.</p>
    <p class="hero-lead">AI jago bikin kode yang kelihatan rapi, tapi sering melenceng dari yang diminta. Buku ini merangkum cara kami menjaga <em>coding agent</em> tetap di jalur pakai spesifikasi tertulis.</p>
    <div class="hero-actions">
      <a class="book-btn hero-btn-primary" href="docs/">Mulai Membaca <span aria-hidden="true">&rarr;</span></a>
      <a class="book-btn hero-btn-secondary" href="#daftar-isi">Daftar Isi</a>
    </div>
    <dl class="hero-colophon">
      <div>
        <dt>Lisensi</dt>
        <dd>CC BY-SA 4.0</dd>
      </div>
      <div>
        <dt>Status</dt>
        <dd>Masih Ditulis</dd>
      </div>
      <div>
        <dt>Bahasa</dt>
        <dd>Indonesia</dd>
      </div>
    </dl>
  </div>
</header>

<section class="editorial-section">
  <div class="section-header">
    <span class="section-index">01</span>
    <h2>Kenapa Buku Ini Ditulis</h2>
  </div>
  <div class="editorial-columns">
    <div class="editorial-col">
      <h3>Masalahnya</h3>
      <p>Awalnya kami skeptis sama <em>agentic coding</em>. Pas dicoba lewat <em>vibe coding</em>, prototipe memang cepat jadi. Tapi begitu proyeknya membesar, AI mulai ngarang asumsi sendiri, ngerusak fitur yang sudah jalan, dan bikin revisi muter-muter.</p>
    </div>
    <div class="editorial-col editorial-col-ruled">
      <h3>Pendekatannya</h3>
      <p>Obatnya ternyata bukan <em>prompt</em> yang makin panjang, tapi <em>spec</em> yang jelas. Lewat <strong>Spec-Driven Development</strong>, aturan main ditulis dulu sebelum AI mulai ngoding. Buku ini berisi catatan praktik, template, dan kegagalan kami di proyek nyata.</p>
    </div>
  </div>
</section>

<section class="editorial-section">
  <div class="section-header">
    <span class="section-index">02</span>
    <h2>Cocok Buat Siapa</h2>
  </div>
  <div class="editorial-columns">
    <div class="editorial-col">
      <h3>Yang Sudah Kapok</h3>
      <p>Buat kamu yang sehari-hari pakai <em>AI coding assistant</em> atau <em>coding agent</em>, tapi capek jadi tukang review kode yang gak sesuai kebutuhan dan sering kena <em>regression</em>.</p>
    </div>
    <div class="editorial-col editorial-col-ruled">
      <h3>Isi &amp; Format</h3>
      <p>Langsung ke praktik: cara nulis spec yang gak bikin AI bingung, memecah task supaya konteks gak bocor, plus contoh template yang bisa langsung dipakai di repo kerjamu.</p>
    </div>
  </div>
</section>

<section class="editorial-section">
  <div class="section-header">
    <span class="section-index">03</span>
    <h2>Daftar Isi</h2>
  </div>
  {{< book-toc >}}
</section>
