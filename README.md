# Penyusun Perangkat Ajar KBC

Aplikasi web statis untuk guru MTs/madrasah. Menyusun kerangka **Modul Ajar Kurikulum Merdeka berpendekatan Kurikulum Berbasis Cinta (Panca Cinta)**, LKPD, Asesmen & Rubrik, ATP, Prota/Promes, Modul Kokurikuler, dan Program Budaya & Ekstrakurikuler, lalu mengunduhnya sebagai Word (.docx) atau .html.

- Satu file (`index.html`), tanpa server, tanpa AI, tanpa API key, tanpa internet.
- Semua data dan hasil tersimpan di peramban pengguna (localStorage). Tidak ada yang dikirim ke mana pun.
- File Word dibuat langsung di browser, lengkap dengan kop madrasah, logo, dan kolom tanda tangan.

## Cara memasang di GitHub Pages

1. Buat repositori baru di GitHub (publik), mis. `penyusun-kbc`.
2. Unggah semua file di folder ini (`index.html`, `README.md`, `.nojekyll`).
3. Buka **Settings → Pages**. Pada *Build and deployment*, pilih **Source: Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
4. Tunggu satu sampai dua menit. Alamatnya: `https://NAMA-PENGGUNA.github.io/penyusun-kbc/`

Bisa juga dipakai tanpa GitHub: cukup buka `index.html` di browser, atau taruh di hosting statis mana pun.

## Catatan penting

- Isi dirakit dari **template** dan data yang diisi guru, bukan ditulis AI. Hasilnya berupa kerangka. Bagian bertanda `[ ]` (isi soal, kunci jawaban, CP resmi) dilengkapi guru.
- Tempel CP resmi di formulir agar bagian Capaian Pembelajaran tidak berupa draf.
- Analisis KOM memakai pencarian kata kunci, bukan pemahaman isi dokumen.
- Promes memakai asumsi satu pertemuan per minggu dan empat minggu per bulan. Sesuaikan dengan kalender pendidikan.
- Periksa semua isi dengan CP resmi, KOM, dan kebijakan madrasah sebelum dipakai.
- Membaca KOM berformat .docx memakai fitur `DecompressionStream` browser (Chrome/Edge/Firefox/Safari versi terbaru). File .txt dan teks tempel selalu bisa.

## Pengembangan

Tidak ada proses build. Edit `index.html` langsung. Template ada di blok `KBCGen` pada awal skrip: ubah teks di fungsi `modul`, `lkpd`, `asesmen`, `atp`, `prota`, `kokur`, dan `budaya` untuk menyesuaikan isi dengan kebutuhan madrasah.
