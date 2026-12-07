# Berkontribusi dan menggunakan hasil uji

Usulkan perubahan melalui [isu GitHub](https://github.com/rezaprama/simple-technical-indonesian/issues) atau ajukan *pull request*. Petunjuk yang tidak dapat diikuti, satu istilah dengan dua tafsir, dan contoh instruksi yang sudah berhasil diperbaiki sama-sama dapat ditelaah.

## Isi usulan

1. Cantumkan versi dokumen atau SHA commit, nama berkas, dan nomor kaidah atau langkah.
2. Tulis cuplikan pendek dari materi proyek. Untuk dokumen pihak lain, tautkan sumber lalu terangkan masalah dengan kata-kata sendiri.
3. Jelaskan tindakan yang dimaksud, tindakan lain yang mungkin diambil pembaca, dan akibatnya. Jika ada pengamatan, pisahkan dari dugaan.
4. Usulkan redaksi atau entri kamus. Sertakan model atau versi jika saran hanya berlaku pada produk tertentu. Untuk usulan istilah, ikuti [format kamus](kamus.md).

**Contoh laporan.** “K03, petunjuk ekspor, langkah pemeriksaan. Setelah memilih folder dan berkas, saya mengira ‘buka kembali’ merujuk ke folder. Usulan saya ‘Buka PDF hasil ekspor’. Dengan redaksi itu, pengamat dapat memeriksa jumlah dan isi halamannya.” Contoh ini ilustrasi format pelaporan.

## Cara menelaah perubahan

- Periksa keputusan teknis terhadap sumber yang berlaku. Perubahan batas, urutan, izin, atau peringatan perlu diperiksa orang yang menguasai prosedur.
- Cocokkan istilah, pedoman, dan contoh pada kedua bidang. Jika kaidah perlu pengecualian, jelaskan lingkup dan alasannya. Tautkan contoh yang terkena perubahan.
- Uji redaksi yang berubah pada langkah terkait. Catat apa yang benar-benar diperiksa dan apa yang masih perlu ditanyakan kepada pembaca. Untuk materi yang diserahkan, gunakan karya sendiri atau materi dengan hak penggunaan yang sesuai dengan [lisensi proyek](LICENSE).

## Dari draf ke rilis stabil

Selama berstatus **draf uji**, repo boleh memuat pedoman, kamus, dan bahan uji yang sudah ditelaah meskipun sesi pembaca belum berlangsung. Pengelola mencatat versi draf atau SHA commit untuk setiap sesi.

Untuk rilis stabil, pengelola menautkan ringkasan hasil uji pembaca **perawatan peralatan dan perangkat lunak**. Ringkasan memuat jumlah dan pengalaman peserta, versi yang dibaca, hasil tugas, bantuan, dan keterbatasan. Jika ada redaksi yang menyebabkan kesalahan objek, urutan, atau hasil, perbaiki lalu uji ulang bagian itu. Catat keputusan untuk temuan yang masih terbuka. Gunakan [lembar pengamatan](uji/lembar-pengamatan.md).

Saat merilis, sebutkan perubahan kaidah dan istilah, cakupan yang telah diuji, serta tautan ke commit. Pembaca dapat memakai SHA untuk menemukan kembali naskah yang menjadi dasar hasil uji.
