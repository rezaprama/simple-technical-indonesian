# Mengekspor halaman kedua dari LibreOffice Writer

**Tugas peserta.** Buat PDF yang hanya memuat halaman kedua dari [dokumen tiga halaman](bahan-tiga-halaman.odt). Simpan PDF dengan nama `halaman-dua.pdf` di folder uji. Buka PDF untuk memeriksa hasilnya.

## Persiapan pengamat

Sediakan LibreOffice Writer desktop, penampil PDF, dan folder uji kosong. Buka dokumen contoh di Writer. Pastikan Writer menampilkan tiga halaman. Tampilkan bilah menu. Catat versi Writer, sistem operasi, dan bahasa antarmuka pada [lembar pengamatan](lembar-pengamatan.md).

Berikan tugas di atas dan petunjuk berikut kepada peserta. Simpan kunci hasil untuk pengamat. Jika tujuan sesi ialah membandingkan dua redaksi, berikan satu redaksi per peserta agar percobaan pertama tidak mengajari peserta menjawab percobaan berikutnya.

## Petunjuk untuk peserta

1. Di Writer, pilih **Berkas → Ekspor Sebagai → Ekspor sebagai PDF**. Pilihan ekspor PDF muncul.
2. Buka tab **Umum**.
3. Di bagian **Rentang**, pilih **Halaman**.
4. Ketik `2` pada kotak di samping **Halaman**.
5. Pilih **Ekspor**.
6. Pilih folder uji sebagai lokasi penyimpanan.
7. Simpan berkas dengan nama `halaman-dua.pdf`.
8. Buka `halaman-dua.pdf`. Periksa jumlah halaman dan cocokkan isinya dengan halaman kedua dokumen sumber.

Pada antarmuka berbahasa Inggris, jalur langkah 1 ialah **File → Export As → Export as PDF**. Pada tab **General**, cari bagian **Range** dan pilihan **Pages**. Jika aplikasi langsung meminta nama berkas tanpa menampilkan pilihan halaman, batalkan ekspor itu dan ulangi langkah 1 melalui bilah menu.

## Contoh penyuntingan

**Sebelum.** “Buat PDF halaman tengah. Pilih bagiannya lalu simpan di sana.”

**Sesudah.** “Di bagian **Rentang**, pilih **Halaman**. Ketik `2` pada kotak di samping **Halaman**. Simpan berkas dengan nama `halaman-dua.pdf` di folder uji.”

Kata *bagian* bisa ditafsirkan sebagai teks yang harus disorot. Pilihan **Halaman** menetapkan bahwa angka `2` mengacu pada nomor halaman sumber. Nama berkas dan folder menunjukkan PDF mana yang harus diperiksa.

## Kunci hasil untuk pengamat

| Yang diperiksa | Hasil yang diharapkan |
| --- | --- |
| Berkas | `halaman-dua.pdf` dapat dibuka dari folder uji. |
| Jumlah halaman PDF | Tepat satu halaman. |
| Isi halaman | Judul **Catatan pemeriksaan** dan teks **Penanda K42**. |
| Penanda halaman lain | **A17** dari halaman pertama dan **M83** dari halaman ketiga tidak muncul. |

Hitung halaman pada penampil PDF. Halaman sumber bernomor 2 menjadi halaman pertama dalam PDF hasil. Jika peserta memilih halaman yang keliru, catat langkah dan ucapan peserta sebelum memberi petunjuk. Jika penampil PDF gagal membuka berkas karena gangguan aplikasi, catat gangguan itu secara terpisah.

## Dasar petunjuk dan batas pemeriksaan

Label di atas mengikuti bantuan resmi LibreOffice. Saat ditelaah pada 6 Desember 2026, halaman **Umum** menampilkan versi 26.8, dengan beberapa petunjuk navigasi berbahasa Inggris. Pada sesi pembaca, catat label yang benar-benar tampil jika berbeda. [Bantuan pilihan halaman](https://help.libreoffice.org/latest/id/text/shared/01/ref_pdf_export_general.html) · [Menu Berkas](https://help.libreoffice.org/latest/id/text/shared/menu/PickList.html) · [Label Inggris](https://help.libreoffice.org/latest/en-US/text/shared/01/ref_pdf_export_general.html)

Bahan ODT memiliki dua pemisah halaman. Pemeriksaan teknis menggunakan Microsoft Word 16.0, build 16.0.20625, untuk mengekspor seluruh dokumen dan kemudian hanya halaman kedua. PDF pertama berisi tiga halaman dengan penanda A17, K42, dan M83 secara berurutan. PDF kedua berisi satu halaman dengan judul **Catatan pemeriksaan** dan penanda K42. Operasi lewat menu Writer dan keterpahaman petunjuk masih perlu diuji dengan peserta.

Pada 7 Desember 2026, LibreOffice Writer 24.2.7.2 di Ubuntu juga menghasilkan tiga halaman untuk ekspor penuh dan satu halaman untuk pilihan `2`. Pengujian membaca kembali isi PDF hasil dan menemukan **Catatan pemeriksaan** serta **Penanda K42**. Penanda A17 dan M83 tidak muncul di PDF satu halaman. Uji ini menjalankan Writer tanpa antarmuka. [Hasil pengujian pada commit df8167f](https://github.com/rezaprama/simple-technical-indonesian/actions/runs/47720459602)
