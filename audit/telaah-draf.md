# Telaah draf uji 0.1

Telaah ini memeriksa apakah pedoman, kamus, dan dua kartu uji mempertahankan makna teknis, memakai istilah yang konsisten, dan memberi pembaca hasil yang dapat diperiksa. Matriks sumber mencakup sembilan bagian penulisan ASD-STE100 Issue 9 dan pengantar kamusnya. [Matriks audit](landasan.md)

| Bagian yang ditelaah | Temuan | Perbaikan atau bukti dalam draf |
| --- | --- | --- |
| Model peralatan | Nama berkas manual Sharp tidak memuat huruf **I** terakhir pada nomor model yang tercetak di halaman judul. | Kartu memakai **2T-C43HD1500I** dan kode dokumen **TINS-H807WJ61**. Pengamat mencocokkan keduanya sebelum sesi. [Sumber Sharp](https://id.sharp/sites/default/files/uploads/files/Operation%20Manual_TV_2T-C43HD1500..pdf#page=1) |
| Arti “ganti” | Memasang baterai pada ruang kosong hanya menguji sebagian tugas. TV yang dapat menyala juga belum membuktikan bahwa pasangan lama sudah dilepas. | Skenario dimulai dengan dua baterai terpasang. Pengamat memeriksa pemisahan kedua pasangan serta respons TV. [Kartu perawatan](../uji/perawatan.md) |
| Arti “halaman kedua” | Setelah diekspor, halaman kedua sumber menjadi satu-satunya halaman PDF. Menghitung halaman saja dapat meloloskan halaman yang salah. | Kunci memeriksa jumlah halaman, judul, dan penanda **K42**. Penanda halaman lain, **A17** dan **M83**, harus absen. [Kartu perangkat lunak](../uji/perangkat-lunak.md) |
| Rujukan dan modalitas | “Buka kembali” dapat mengacu ke folder atau PDF. Mengganti “harus” dengan “dapat” menghapus kewajiban. | K03 meminta objek disebut jika rujukan bercabang. K08 meminta penyunting memeriksa ulang syarat, larangan, izin, dan kemampuan. [Pedoman](../pedoman.md) |
| Bentuk kata | *Tampil* dan *tampilkan* berbagi akar, tetapi yang satu dapat melaporkan keadaan dan yang lain dapat memberi perintah. | Entri **tampilkan** memuat contoh perintah dan contoh hasil. Kaidah K10–K11 membahas imbuhan serta fokus pelaku. [Kamus](../kamus.md) |
| Nama dan label layar | Bantuan Indonesia juga memuat jalur menu berbahasa Inggris. Terjemahan yang masuk akal belum tentu cocok dengan label terpasang. | Kartu memuat jalur kedua bahasa dan meminta pengamat mencatat versi serta bahasa antarmuka yang dipakai. [Bantuan ekspor Writer](https://help.libreoffice.org/latest/id/text/shared/01/ref_pdf_export_general.html) |
| Kekuatan bukti | Pemeriksaan manual produk atau isi PDF dapat menemukan kesalahan contoh. Keduanya tidak mengukur pemahaman pembaca. | Bukti teknis disebut di setiap kartu. Lembar kosong membedakan hasil mandiri, bantuan, kegagalan tugas, dan kendala yang membuat percobaan tidak dapat dinilai. [Lembar pengamatan](../uji/lembar-pengamatan.md) |

## Memeriksa ulang berkas contoh

Unduh [dokumen tiga halaman](../uji/bahan-tiga-halaman.odt). Ekspor seluruh dokumen, lalu ekspor halaman kedua ke berkas terpisah. Gunakan kunci pada kartu untuk memeriksa kedua keluaran. Pengujian otomatis menjalankan ekspor dua kali dengan LibreOffice Writer tanpa antarmuka, lalu membaca jumlah dan isi halaman PDF. Versi Writer tercatat di log setiap eksekusi. [Definisi pengujian](../.github/workflows/uji-writer.yml) · [Riwayat hasil GitHub Actions](https://github.com/rezaprama/simple-technical-indonesian/actions/workflows/uji-writer.yml)

## Bukti yang masih perlu dikumpulkan

Belum ada sesi pembaca yang dilaporkan untuk draf ini. Posisi kontrol pada pengendali fisik dan label pada aplikasi yang terpasang perlu dicocokkan saat sesi. Pengamat juga perlu mencatat bagian yang membuat pembaca ragu meskipun hasil akhirnya benar. Kesimpulan tentang kelayakan rilis stabil mengikuti bukti dari kedua bidang. [Ketentuan rilis](../CONTRIBUTING.md)
