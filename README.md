# Portofolio Pribadi — Silvia Nur Jannah (X RPL)

Website portofolio pribadi multi-halaman untuk **Project Sumatif Akhir Semester Ganjil** mata pelajaran **Pemrograman Perangkat Lunak dan Gim (PPLG)**, kelas **X RPL — SMK Krian 1 Sidoarjo**.

## Tautan Penting

- **Repositori GitHub**: https://github.com/silvianrjnnh123-lab/silvia-Nur-Jannah-
- **Website Publik (GitHub Pages)**: *(Aktifkan GitHub Pages di Settings → Pages, lalu isi `https://silvianrjnnh123-lab.github.io/silvia-Nur-Jannah-/`)*
- **Profil LinkedIn**: *(Isi setelah akun LinkedIn publik selesai dibuat & ditautkan di `script.js`)*

## Daftar Halaman (6 Halaman)

1. `index.html` — **Beranda**: Sapaan, peran & sekolah (`X RPL · SMK Krian 1 Sidoarjo`), jam WIB langsung, foto profil, ringkasan statistik, tautan CV (PDF), navigasi ringkas halaman, dan cuplikan proyek pilihan.
2. `tentang.html` — **Tentang Saya**: Profil singkat, biodata & lokasi (`Cangkring Turi RT1/RW2, Kec. Prambon, Kab. Sidoarjo`), tautan lihat & unduh CV (`CV-Silvia-Nur-Jannah.pdf`), nilai kerja, dan **5 keahlian inti** (`HTML & CSS`, `JavaScript`, `Python`, `UI/UX Interface`, `Desain Grafis / Adobe Illustrator`).
3. `pendidikan.html` — **Pendidikan**: **Riwayat Pendidikan** lengkap mulai dari `SDN Cangkring Turi`, `SMPN 1 Wonoayu`, hingga `SMK Krian 1 Sidoarjo` (kelas `XRPL 1`, jurusan Rekayasa Perangkat Lunak).
4. `proyek.html` — **Proyek**: Galeri 4 proyek karya (2 proyek Desain KKD di Adobe Illustrator + 2 proyek Python di Google Colab) dengan filter kategori, pencarian, mode grid/daftar, dan modal pratinjau penuh.
5. `sertifikat.html` — **Sertifikat & Pencapaian**: 3 sertifikat online SoloLearn terverifikasi (`Introduction to CSS`, `Introduction to HTML`, `Introduction to JavaScript`) + 2 piagam penghargaan resmi dengan modal pratinjau penuh.
6. `kontak.html` — **Kontak**: Alamat email (`silvianrjnnh123@gmail.com`) dengan salin cepat, tautan CV (PDF) & media sosial (Instagram, TikTok, Email, GitHub, slot LinkedIn), serta formulir kontak dengan validasi per kolom dan simpan draf `localStorage`.

## Fitur Teknis

- **HTML Semantik & Aksesibilitas**: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `skip-link`, urutan heading konsisten, seluruh gambar memakai `alt`, navigasi papan ketik penuh, dan kontras teks `>= 4,5:1`.
- **Pengalih Mode Terang / Gelap**: Tersimpan otomatis di `localStorage` (`silvia_theme_mode`) dan tetap sinkron di seluruh 6 halaman.
- **Tata Letak Responsif (360 px – 1440 px)**: CSS Custom Properties, Flexbox, CSS Grid, serta animasi scroll reveal yang menghormati `prefers-reduced-motion`.
- **SEO & Metadata**: Favicon SVG (`favicon.svg`), meta deskripsi unik per halaman, dan tag Open Graph (`og:*`).

## Dokumen Pendukung SAS

- [Dokumen Perancangan (Moodboard, Sitemap, Wireframe, Style Guide)](docs/dokumen-perancangan.md)
- [Laporan Pengujian (12 Kasus Uji, Responsif, Lighthouse, Uji Coba 3 Orang)](docs/laporan-pengujian.md)
- [Catatan Keputusan Desain & Panduan Demo 7 Menit](docs/catatan-keputusan-desain.md)

## Sumber & Lisensi Aset

| Aset | Sumber | Lisensi / Kepemilikan |
| --- | --- | --- |
| Font `Playfair Display`, `Plus Jakarta Sans`, `Poppins` | Google Fonts | SIL Open Font License (OFL) |
| Favicon (`favicon.svg`) & seluruh ikon antarmuka | Dibuat khusus (SVG inline) | Karya orisinal untuk proyek ini |
| Foto profil, 4 gambar proyek, & 2 foto piagam | Dokumentasi pribadi siswa | Milik Silvia Nur Jannah |
