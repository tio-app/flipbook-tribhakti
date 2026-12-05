TRI BHAKTI BUSINESS SCHOOL - DIGITAL PUBLICATION CENTER
Demo Buku Wisuda ke-27, 25 November 2026

CARA MENGGUNAKAN
1. Ekstrak ZIP. Jangan upload ZIP-nya.
2. Untuk mencoba di laptop, buka index.html dengan Chrome.
3. Untuk GitHub Pages, upload index.html, reader.html, dan folder books
   ke root repository tio-app/flipbook-tribhakti (branch main).
4. Commit changes. Tunggu deployment pada Settings > Pages atau Actions.
5. Buka https://tio-app.github.io/flipbook-tribhakti/

STRUKTUR
index.html - katalog publikasi
reader.html - pembaca flipbook
books/wisuda-2026/ - 76 gambar halaman, cover dan sprite thumbnail
README.txt - panduan ini

Jangan memindah atau mengubah nama folder books. Tidak perlu mengunggah PDF asli.
Jika versi lama masih tampil, lakukan Ctrl+F5 setelah deployment berhasil.
File lama brosur.pdf dapat dihapus jika tidak dipakai.

Kontrol: klik panah atau tepi buku, swipe, keyboard panah, nomor halaman,
thumbnail, zoom 75-300%, fit-to-screen, fullscreen (jika didukung browser).
Gambar halaman dimuat bertahap. PDF asli tidak berubah. Tidak ada backend,
login, upload, atau ketergantungan CDN.

PERHATIAN: Buku memuat data mahasiswa termasuk NIM, IPK, foto, dan data
kontak dosen. Pastikan kampus mengizinkan publikasi online sebelum upload
ke repository publik. Untuk demonstrasi tanpa publikasi, gunakan file lokal.
Gambar web tidak mempertahankan teks yang bisa diseleksi atau dicari dari PDF.

Pengujian: seluruh WebP diverifikasi dan JavaScript diperiksa sintaksnya.
Pengujian browser interaktif di lingkungan pembuatan tidak dapat diselesaikan
karena pembatasan browser; uji pada perangkat Anda sebelum presentasi.
