# Penyusun Perangkat Ajar KBC

Aplikasi web satu halaman untuk membantu guru MTs/madrasah menyusun draf perangkat pembelajaran **Kurikulum Merdeka dengan pendekatan Kurikulum Berbasis Cinta (KBC)**. Guru mengisi data, lalu aplikasi menyusun beberapa dokumen sekaligus.

## Fitur

- Analisis KOM madrasah (unggah `.docx`/`.txt` atau tempel teks) dan pemakaian hasilnya saat menyusun perangkat
- Perangkat yang dihasilkan:
  - Per bab: Modul Ajar KBC, LKPD, Asesmen & Rubrik, ATP & Pemetaan
  - Per semester: Prota & Promes, Modul Kokurikuler, Program Budaya & Ekstrakurikuler
- Satu paket seluruh bab, atau pilih bab tertentu
- Template modul ajar madrasah (urutan judul bagian dapat ditempel)
- Pemeriksa kelengkapan dokumen dan tombol "Lanjutkan yang belum jadi"
- Hasil dan identitas tersimpan otomatis di perangkat (localStorage)
- Unduh Word (.docx) dengan kop, logo, tanda tangan, dan nomor halaman; unduh semua dalam satu file; cadangan .html
- Menu panduan di dalam aplikasi

## Cara pakai

Lihat menu **Panduan** di bagian atas aplikasi. Ringkasnya: (opsional) analisis KOM, isi identitas, isi bab atau daftar bab, pilih Panca Cinta dan Dimensi Profil Lulusan, pilih perangkat, tekan **Susun perangkat**, periksa hasil, lalu unduh.

## Batasan penting

- **Penyusunan otomatis dan unduhan hanya berfungsi bila halaman dibuka lewat tautan artefak di Claude.** Fitur itu memakai kemampuan runtime milik Claude. Bila `index.html` ini dihosting sendiri (misalnya GitHub Pages), formulir, panduan, dan penyimpanan data tetap tampil, tetapi tombol penyusunan tidak membuat dokumen.
- Agar berjalan di luar Claude, aplikasi perlu dihubungkan ke API AI melalui server kecil yang menyimpan kunci API secara rahasia. **Jangan menaruh kunci API di kode halaman ini.**
- Isi dokumen dibuat oleh AI sebagai **draf**. Periksa dan sesuaikan dengan Capaian Pembelajaran resmi, KOM, dan kebijakan madrasah sebelum dipakai.
- Struktur modul disusun dari contoh yang beredar, bukan format wajib nasional. Gunakan kolom template untuk mengikuti format madrasah.
- Pemeriksa kelengkapan mencocokkan kata kunci sehingga dapat keliru.
- KOM berformat PDF belum dibaca langsung; salin teksnya lalu tempel.
- Tidak ada pengiriman data ke server pihak ketiga oleh halaman ini; data tersimpan di browser pengguna.

## Dependensi

- [JSZip 3.10.1](https://github.com/Stuk/jszip) dimuat dari cdnjs untuk membuat file .docx dan membaca KOM .docx.

## Menjalankan lokal

Buka `index.html` di browser. Tidak ada proses build.

## Hosting di GitHub Pages (opsional)

Settings → Pages → Source: pilih branch `main` dan folder `/ (root)`.

## Lisensi

Tentukan lisensi sebelum dipublikasikan (misalnya MIT). Tambahkan berkas `LICENSE` sesuai pilihanmu.
