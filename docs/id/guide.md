# LumenLeaf: Plant Light Meter - panduan

Dikelola oleh pengembang (lapnito.cz s.r.o.). Dicocokkan dengan toko aplikasi pada 2026-11-27.

## Apa yang saya butuhkan untuk memakai LumenLeaf?

Anda butuh iPhone atau ponsel Android yang sudah terpasang LumenLeaf. Jika perangkat Anda berjalan dalam mode kamera, Anda juga butuh selembar kertas printer biasa untuk diffuser. Anda tidak butuh akun, langganan, atau koneksi internet.

## Bagaimana cara menyiapkan LumenLeaf untuk pengukuran pertama?

1. Pasang LumenLeaf dari toko aplikasi untuk ponsel Anda. Lihat [Ketersediaan](availability.md).
2. Buka aplikasi dan cek mode yang ditampilkan: mode kamera atau perkiraan dari sensor cahaya sekitar (ALS).
3. Dalam mode kamera, ikuti panduan bawaan dan buat diffuser dari kertas. Ini butuh sekitar dua menit.
4. Pilih sumber cahaya, misalnya sinar matahari, LED putih, atau HPS.
5. Di Android, pilih mode penggunaan seperti cahaya jendela, grow tent (vegetatif), atau microgreens.

## Bagaimana cara mengecek apakah tanaman saya cukup cahaya?

1. Pilih preset tanaman, misalnya monstera, sirih gading (pothos), atau kemangi (basil). Anda juga bisa menambahkan tanaman sendiri dengan rentang PPFD khusus.
2. Pegang ponsel di permukaan daun, seperti dijelaskan di README pengembang.
3. Baca nilai PPFD dalam µmol/m²/s.
4. Bandingkan dengan rentang target preset. Aplikasi menunjukkan apakah cahayanya sesuai target, terlalu rendah, atau terlalu tinggi.

## Bagaimana cara membaca Daily Light Integral (DLI)?

1. Ganti tampilan ke DLI.
2. LumenLeaf mengubah PPFD langsung menjadi mol/m²/d. Di Android, aplikasi memakai fotoperiode dari mode penggunaan Anda: 12, 14, 16, atau 18 jam per hari.
3. Bandingkan nilainya dengan rentang DLI target dari preset tanaman.

## Berapa tinggi ideal untuk menggantung lampu tanaman?

1. Ukur di beberapa titik di dalam tent untuk menemukan titik terlalu terang dan sudut redup.
2. Ulangi pada jarak berbeda dari lampu. README pengembang menyarankan 30, 60, dan 90 cm.
3. Gantung lampu pada ketinggian di mana PPFD sesuai dengan target tanaman Anda.

## Bagaimana cara menyimpan dan mengekspor hasil pengukuran?

Buka riwayat pengukuran dan ekspor hasilnya sebagai CSV. Fitur ini disebutkan di halaman Google Play.

## Bagaimana cara memperkirakan PPFD tanpa aplikasi?

Ukur iluminansi dengan lux meter lalu kalikan dengan faktor untuk sumber cahayanya. README pengembang memberi faktor perkiraan berikut dalam µmol/m²/s per 1000 lux: sinar matahari 18, LED putih (3500-5000K) 13 sampai 15, HPS 12, CMH 14, fluorescent T5 12. Untuk pengukuran langsung, gunakan sensor kuantum.
