# Panduan Membaca Sistem dan Database CodeMarket

Dari dasar sampai alur lengkap, modul 01 sampai 06

## Cara memakai panduan ini

Baca **Dasar membaca diagram** lebih dulu, lalu modul 01 sampai 06 secara berurutan, karena modul berikutnya bergantung pada modul sebelumnya. Akhiri dengan **Perjalanan lengkap**. Arti tiap kolom ada di file panduan per modul (`01_PANDUAN_MEMBACA.md` sampai `06_PANDUAN_MEMBACA.md`).

| Modul | Pertanyaan yang dijawab | Tabel |
| --- | --- | --- |
| 01 Akun dan Seller | Siapa penggunanya? | 9 |
| 02 Katalog dan Lisensi | Apa yang dijual? | 9 |
| 03 Keranjang dan Transaksi | Bagaimana dibeli? | 9 |
| 04 Keuangan Seller | Ke mana uangnya? | 6 |
| 05 Pascapembelian | Apa hak pembeli? | 7 |
| 06 Layanan Pelanggan | Bagaimana jika ada masalah? | 5 |

## Membaca sistem

Sistem dibaca dari **siapa** yang bertindak, **apa** yang dilakukan, dan **tabel mana** yang berubah.

| Pelaku | Yang bisa dilakukan |
| --- | --- |
| Pengunjung | Melihat produk dan tiket publik |
| Pembeli | Membeli, mengunduh, mengulas, mengajukan refund dan tiket |
| Seller | Mengelola produk, membuat kupon, membalas ulasan, mencairkan saldo |
| Admin | Menyetujui seller dan produk, mengatur komisi, memproses refund dan pencairan |
| Gateway pembayaran | Mengirim notifikasi hasil pembayaran |

### Alur utama

| Alur | Urutan | Tabel yang berubah |
| --- | --- | --- |
| Menjadi seller | Ajukan, diperiksa, disetujui | `seller_applications`, `seller_profiles`, `stores` |
| Menerbitkan produk | Buat, ajukan, disetujui, tayang | `products`, `product_versions`, `product_licenses` |
| Membeli | Keranjang, checkout, bayar, dikonfirmasi<br>atau checkout, bayar, dikonfimasi | `carts`, `orders`, `order_items`, `payments` |
| Setelah lunas | Hak akses dibuat, saldo seller bertambah | `product_entitlements`, `seller_wallets` |
| Refund | Ajukan, disetujui, dana kembali, hak dicabut | `refunds`, `product_entitlements`, `seller_wallet_transactions` |
| Pencairan | Ajukan, disetujui, diproses, selesai | `seller_payouts`, `seller_wallet_transactions` |
| Bantuan | Buat tiket, dibalas, selesai | `support_tickets`, `support_messages` |

## Aturan bisnis yang disepakati

Ini ringkasan keputusan yang berlaku untuk semua modul.

| Topik | Aturan |
| --- | --- |
| Komisi | Persentase diatur admin dan dipotong dari harga yang diisi seller |
| Pratinjau pendapatan | Seller melihat potongan dan pendapatannya saat mengisi harga |
| Kupon | Admin dan seller bisa membuat. Kupon admin ditanggung platform, kupon seller ditanggung seller |
| Refund | Per produk, maksimal 3 hari setelah bayar, khusus untuk kegagalan unduh source code |
| Saldo seller | Langsung tersedia setelah pembayaran berhasil. jika seller ingin mencairkan dana nya maka itu perlu konfirmasi dari admin. |
| Pencairan | Diatur admin. Gateway kemungkinan Midtrans |
| Pajak | Belum diterapkan. Jika berlaku, jenisnya PPh |
| Lisensi | Commercial boleh dipakai untuk SaaS |
| Persetujuan | Produk dan versi baru disetujui admin |
| Versi baru | Hanya untuk yang sudah membeli, tetap di tampilkan di halaman penjualan produk. |
| Ulasan | Langsung tampil, bisa disembunyikan admin |

### Contoh hitungan

Harga Rp500.000 dengan komisi 10%.

| Kejadian | Pembeli bayar | Seller terima | Platform |
| --- | --- | --- | --- |
| Tanpa kupon | Rp500.000 | Rp450.000 | Rp50.000 |
| Kupon admin Rp30.000 | Rp470.000 | Rp450.000 | Rp20.000 |
| Kupon seller Rp30.000 | Rp470.000 | Rp420.000 | Rp50.000 |

Angka platform belum dikurangi biaya gateway. Komisi dan pendapatan disalin ke `order_items`, sehingga perubahan komisi tidak mengubah pesanan lama. payment gateaway digunakan pada pembayaran oleh pembeli ke seller tetapi khusus untuk pencairan dana seller, admin perlu konfirmasi dan akan di kirim manual oleh admin ke seller (jika disetujui).

## Dasar membaca diagram

**Tabel** menyimpan satu jenis data. **Baris** adalah satu data, dan **kolom** adalah satu keterangan dari data itu.

| Tanda | Arti |
| --- | --- |
| PK (*primary key*) | Identitas unik tiap baris |
| FK (*foreign key*) | Merujuk ke baris di tabel lain |
| UK (*unique key*) | Nilai tidak boleh kembar |
| `\|\|` | Tepat satu |
| `o\|` atau `\|o` | Nol atau satu |
| `o{` | Nol atau banyak |
| `\|{` | Satu atau banyak |

Contoh: `ORDERS ||--|{ ORDER_ITEMS` dibaca *satu pesanan berisi satu atau banyak item, dan tiap item milik tepat satu pesanan*.

Tiga langkah membaca: cari tabel utamanya, ikuti FK untuk melihat ia bergantung ke mana, lalu baca simbol di kedua ujung garis. Tabel yang hanya berisi `id` adalah rujukan dari modul lain, bukan tabel baru.

Akhiran `_id` biasanya berarti rujukan, `_at` berarti waktu, dan awalan `is_` berarti ya atau tidak.

## 01 Akun dan Seller

Semua orang adalah **pengguna**. Seller adalah pengguna yang pengajuannya disetujui.

| Tabel | Isinya |
| --- | --- |
| `users` | Akun |
| `roles`, `permissions` dan 3 tabel penghubung | Peran dan izin (Spatie) |
| `seller_applications` | Riwayat pengajuan seller |
| `seller_profiles` | Identitas seller |
| `stores` | Tampilan toko |

**Alur:** daftar, ajukan, admin memeriksa, lalu profil dan toko dibuat.

**Aturan inti:** satu pengguna hanya punya satu pengajuan `pending`, satu profil, dan satu toko. Slug toko tidak boleh kembar.

## 02 Katalog dan Lisensi

| Tabel | Isinya |
| --- | --- |
| `products` | Informasi produk |
| `product_versions` | Versi source code |
| `product_media` | Gambar dan video |
| `categories`, `category_product` | Pengelompokan produk |
| `technologies`, `product_technology` | Teknologi yang dipakai |
| `license_types` | Jenis lisensi: Personal, Commercial |
| `product_licenses` | Harga lisensi tiap produk |

**Cara membaca harga:** `products` tidak menyimpan harga. Satu produk bertemu satu jenis lisensi di `product_licenses`, dan di situlah harganya. Misalnya Personal Rp150.000 dan Commercial Rp500.000.

**Aturan inti:** satu produk tidak boleh punya dua penawaran untuk jenis lisensi yang sama.

## 03 Keranjang dan Transaksi

| Tabel | Isinya |
| --- | --- |
| `carts`, `cart_items` | Pilihan sebelum checkout |
| `orders`, `order_items` | Pesanan dan salinan barang yang dibeli |
| `payments`, `payment_events` | Percobaan bayar dan notifikasi gateway |
| `coupons`, `coupon_usages` | Diskon dan pemakaiannya |
| `refunds` | Pengembalian dana |

**Keranjang dan pesanan berbeda.** Keranjang boleh berubah, sedangkan `order_items` menyimpan salinan nama, harga, dan ketentuan saat dibeli.

**Aturan inti:** pesanan menjadi `paid` hanya setelah notifikasi gateway diverifikasi, bukan karena pembeli membuka halaman sukses.

## 04 Keuangan Seller

| Tabel | Isinya |
| --- | --- |
| `platform_financial_settings` | Komisi dan minimum pencairan |
| `seller_wallets` | Ringkasan saldo |
| `seller_wallet_transactions` | Riwayat tiap perubahan saldo |
| `seller_payout_methods` | Rekening tujuan |
| `seller_payouts`, `seller_payout_items` | Pencairan dan rinciannya |

**Cara membaca saldo:** dompet menunjukkan jumlah sekarang, riwayat menjelaskan asalnya.

**Contoh:** penjualan Rp500.000 dengan komisi 10% memberi seller Rp450.000. Jika ia mencairkan Rp400.000, saldo tersedia Rp50.000 dan Rp400.000 berstatus dalam proses.

**Aturan inti:** pendapatan seller langsung tersedia setelah pembayaran berhasil.

## 05 Pascapembelian

| Tabel | Isinya |
| --- | --- |
| `product_entitlements` | Hak akses pembeli |
| `product_downloads`, `product_access_logs` | Riwayat unduhan dan akses |
| `product_update_notifications` | Pemberitahuan versi baru |
| `product_reviews`, `product_review_replies`, `product_review_reports` | Ulasan, balasan, laporan |

Bedakan tiga hak: **hak akses** (boleh mengunduh, selamanya selama tidak dicabut), **hak penggunaan** (sesuai lisensi), dan **hak pembaruan** (sesuai kebijakan).

**Aturan inti:** tanpa hak akses yang sah, tidak ada unduhan atau ulasan.

### Hak akses dan hak penggunaan

**Hak akses** menentukan boleh tidaknya mengunduh. **Hak penggunaan** menentukan source code boleh dipakai untuk apa.

|  | Hak akses | Hak penggunaan |
| --- | --- | --- |
| Disimpan di | `product_entitlements.status` | `order_items.license_code` dan `license_terms` |
| Ditegakkan oleh | Sistem, saat mengunduh | Perjanjian lisensi |
| Setelah refund | Dicabut (`revoked`) | Berakhir, salinan wajib dihapus |

File yang sudah diunduh tidak bisa dihapus oleh sistem.

Ketentuan lisensi baku diisi admin di `license_types.default_terms` (modul 02). Seller bisa menambah di `product_licenses.terms`. Saat pembelian, ketentuannya disalin ke `order_items.license_terms`. Teks ketentuan perlu ditinjau ahli hukum.

## 06 Layanan Pelanggan

| Tabel | Isinya |
| --- | --- |
| `support_categories` | Kategori bantuan |
| `support_tickets` | Satu masalah |
| `support_messages` | Laporan awal dan balasan |
| `support_attachments` | Lampiran |
| `support_ticket_histories` | Riwayat tindakan |

**Cara membaca status:** `visibility` menentukan publik atau privat, `moderation_status` menentukan izin tayang, dan `status` menunjukkan kemajuan penanganan.

**Aturan inti:** tiket publik harus disetujui admin, dan pesan internal hanya untuk petugas.

## Perjalanan lengkap

Contoh: Budi membeli produk milik Andi.

1. **Modul 01:** Andi mendaftar, mengajukan diri sebagai seller, lalu disetujui.
2. **Modul 02:** Andi membuat produk, mengunggah versi, dan menentukan harga lisensi.
3. **Modul 03:** Budi memilih lisensi Commercial, checkout, dan membayar. Gateway mengonfirmasi.
4. **Modul 04:** bagian bersih Andi masuk ke dompet dan tercatat di riwayat.
5. **Modul 05:** Budi mendapat hak akses, mengunduh, lalu memberi ulasan.
6. **Modul 06:** jika unduhan bermasalah, Budi membuat tiket. Refund tetap diproses lewat modul 03.

Setelah pembayaran terkonfirmasi, status pesanan, saldo seller, dan hak akses harus dibuat secara konsisten. Saran implementasi: satu *database transaction* (semua berhasil atau semua batal), dan aman jika notifikasi yang sama datang dua kali.

## Hal yang belum diputuskan

Tabel modul sudah menyediakan sebagian tempat datanya, tetapi aturan atau kolom berikut masih perlu diputuskan sebelum membuat migration.

| Hal | Saran |
| --- | --- |
| Refund untuk kode error atau tidak sesuai deskripsi | belum tentu Ikut diterima, kirim dengan bukti |
| Saldo langsung tersedia, padahal refund bisa 3 hari | Tahan saldo 3 hari |
| Jumlah proyek lisensi Commercial | Satu proyek |
| Upgrade Personal ke Commercial | Belum di versi awal |
| Kupon admin dan seller dipakai bersamaan | Boleh, kupon seller dihitung dulu |
| Kupon admin lebih besar dari komisi | Batasi maksimal sebesar komisi |
| Tabel `product_submissions` | Ditambahkan di modul 02 |
| Balasan di tiket publik | Hanya seller terkait dan admin |
| Daftar keinginan (`wishlists`) | Tunda |

## Urutan pengerjaan

Kerjakan bertahap dan uji tiap tahap sebelum lanjut.

1. Autentikasi, peran, dan pengajuan seller (modul 01).
2. Produk, lisensi, versi, dan persetujuan admin (modul 02).
3. Keranjang, pesanan, dan pembayaran di mode sandbox (modul 03).
4. Hak akses dan unduhan (modul 05).
5. Dompet, pencairan, dan refund (modul 04 dan 03).
6. Kupon, ulasan, dan tiket bantuan.
