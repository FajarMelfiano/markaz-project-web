# PRD Markaz Project
Pembeli cetak Sidoarjo di HP + dzul hilmi pemilik menilai. Tugas: tahu harga bersatuan sebelum chat, order via WA berkonteks, lokasi/jam.
Data nyata: Jl Ketapang-Suko No3 samping Liga Optik & Cafe Max, buka 08-22, WA 088102770867, Shopee 149 produk rating 4,9 (cek 29 Des 2026), harga katalog Shopee.
Halaman: Katalog&Harga, Cara Order, Lokasi. Mockup, deploy GitHub Pages atas perintah Fajar 30 Des, tidak dikirim ke customer sebelum ACC.

## Pengguna dan tugas
1. Pembeli jualan: nota/stiker, butuh harga bersatuan dan order cepat.
2. Sekolah/kelas: yearbook/kalender, butuh minimum dan free desain.
3. Pemilik dzul hilmi: menilai contoh jadi sebelum follow-up.
## Fitur per modul
Katalog per momen 7 produk harga bersatuan foto per baris tombol Order WA berkonteks; Cara Order 4 langkah; Lokasi alamat jam WA rute.
## Alur
Buka HP, lima detik tahu percetakan+harga+klik, pilih produk, Order membuka WA berisi nama produk, admin balas harga pasti sesudah ukuran/bahan/jumlah.
## Data dan kontrak
Data statis dari katalog Shopee cek 29 Des 2026; tidak ada backend, tidak ada form, tidak ada pembayaran di web. WA 62881027707867.
## Edge case
Harga berubah wajib cek katalog sebelum kirim customer; rentang lebar dijelaskan harga pasti sesudah spesifikasi; foto generik diganti foto pekerjaan asli bila pemilik memberi.
## Kriteria terima dan QA
Overflow 0 di 412x915, 390x700, 1440x900; judul utuh per kata; nav HP baris teks disengaja; Delivery Gate antislop; verifikasi 2 subagent + Muse teman; screenshot HP fisik Fajar penentu final; ACC Fajar baru deploy repo private dan follow-up.
## Rencana build
Brainstorming, find-skills, antislop+sub, roster, design.md, token, dokumen, mockup, QA, verifikasi, screenshot, ACC, deploy private.
