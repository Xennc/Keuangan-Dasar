# Keuangan Dasar

Aplikasi keuangan proyek untuk Windows 10/11 64 bit. Kelola penawaran, rencana material, pembelian, upah harian, borongan, dan laporan dalam satu tempat.

## Unduh dan mulai

[Unduh installer versi terbaru](https://github.com/Xennc/Keuangan-Dasar/releases/latest) lalu pilih berkas `KeuanganDasar-Setup-…-x64.exe`.

1. Jalankan installer, baca pemberitahuan privasi, lalu pasang aplikasi.
2. Buka ikon **Keuangan Dasar** di desktop. Komponen yang diperlukan sudah disertakan.
3. Buat nama, ID, dan kata sandi pada pembukaan pertama. Tidak ada akun atau data perusahaan bawaan.
4. Isi identitas usaha bila diperlukan untuk kop laporan, lalu mulai membuat proyek.

Installer belum memiliki sertifikat penerbit Windows. Periksa asal unduhan dan cocokkan hash SHA-256 yang dilampirkan pada rilis. Paket diuji pada lingkungan lokal terpisah; pemeriksaan di mesin Windows bersih masih diperlukan.

## Pemakaian sehari-hari

- Kalkulator memakai luas setiap lantai, tarif yang bisa diubah, jenis ruang/area sendiri, tenaga, dan biaya lokasi. Hasilnya perkiraan untuk perencanaan; nilai kontrak disepakati terpisah.
- Vendor dan jasa mendukung upah harian serta borongan per m², volume, atau paket. Pembayaran yang dicatat masuk ke biaya proyek agar tidak dihitung dua kali.
- Simpan foto atau denah bila perlu, lalu pilih yang masuk laporan.
- Laporan internal dan dokumen klien dipisahkan. Ekspor Word/PDF tersedia dari aplikasi.
- Penghapusan permanen memerlukan verifikasi dan cadangan. Cadangan lama tetap menyimpan salinan data sebelum penghapusan.

## Pembaruan dan data

Gunakan **Program > Periksa pembaruan** ketika terhubung ke internet. Aplikasi memeriksa tanda tangan pembaruan dan keutuhan file sebelum menjalankan installer. Kamu memilih kapan memasang pembaruan.

Data, akun, dan lampiran tersimpan lokal, terpisah dari folder versi program. Cadangan dibuat sebelum perubahan versi/struktur. Tetap simpan cadangan lengkap di perangkat lain. Jangan menghapus folder data saat memperbarui. Menghapus pemasangan program mempertahankan data untuk pemasangan ulang.

Pembaruan tidak memberi pengembang akses ke komputer atau isi proyek. Menu **Simpan ringkasan pemeriksaan** hanya membuat berkas bantuan lokal; periksa sebelum membagikannya. Jangan unggah `.env`, database, kata sandi, atau data klien ke Issues.

## Hak cipta dan distribusi

© 2026 Kadek Dwi Andhika Priyatama. Identitas usaha di laporan dapat diubah oleh pengguna; nama pembuat aplikasi tidak disediakan sebagai pengaturan. Komponen pihak ketiga mengikuti lisensi masing-masing dan pemberitahuannya disertakan dalam installer.

Repositori ini khusus unduhan dan petunjuk. Tidak memuat data perusahaan, akun pengguna, kunci penerbit, atau riwayat sumber aplikasi. Kode PHP yang diperlukan tetap menjadi bagian dari program terpasang.
