# Aturan Pengembangan CodeMarket

Dokumen ini berisi aturan dan standar pengembangan CodeMarket. Dokumen ini bukan panduan ERD dan bukan daftar struktur tabel. Isinya menjadi acuan ketika membuat folder, halaman, komponen, proses bisnis, otorisasi, integrasi, dan fitur baru.

**Teknologi utama:** Laravel 13, Livewire 4 Single-File Component (SFC), Alpine.js, Tailwind CSS 4, Spatie Permission, dan MySQL.

---

## 1. Prinsip utama arsitektur

1. Kode harus dikelompokkan berdasarkan tanggung jawabnya, bukan sekadar berdasarkan siapa yang memanggilnya.
2. Halaman dikelompokkan berdasarkan area aplikasi: `public`, `buyer`, `seller`, dan `admin`.
3. Proses bisnis dikelompokkan berdasarkan domain di `app/Actions`.
4. Logika yang digunakan oleh lebih dari satu area harus ditempatkan di lokasi bersama. Jangan menyalin proses yang sama ke halaman Public, Buyer, Seller, dan Admin.
5. Setiap berkas harus memiliki tanggung jawab yang jelas. Hindari satu class atau komponen yang menangani banyak proses bisnis yang tidak berkaitan.
6. Utamakan konvensi Laravel dan Livewire. Jangan membuat lapisan, folder, atau abstraksi tambahan jika belum ada kebutuhan nyata.
7. Perubahan implementasi harus tetap mengikuti keputusan bisnis yang telah disepakati dan tidak boleh mengubah aturan bisnis secara diam-diam.

## 2. Aturan pembagian area aplikasi

### 2.1 Public

- Public adalah area yang dapat diakses tanpa harus login, kecuali suatu tindakan memang membutuhkan autentikasi.
- Public merupakan area tampilan, bukan role pengguna.
- Halaman katalog hanya boleh menampilkan produk yang sudah diterbitkan dan disetujui.
- Profil publik seller menggunakan URL `/sellers/{username}`.
- Informasi pribadi, data transaksi, saldo, dan informasi internal seller tidak boleh ditampilkan di area Public.
- Tamu yang melakukan tindakan pembelian harus diarahkan melalui proses autentikasi sebelum melanjutkan ke area Buyer.

### 2.2 Buyer

- Buyer adalah area aktivitas pengguna yang sudah login.
- Area Buyer tidak boleh mensyaratkan role khusus `buyer`, karena satu akun dapat membeli sekaligus menjadi seller.
- Seller dan admin tetap dapat menggunakan fitur pembelian melalui area Buyer.
- Data pesanan, unduhan, ulasan, tiket, dan wishlist harus dibatasi pada pengguna yang sedang login.
- Pengguna tidak boleh membaca atau mengubah data milik pengguna lain hanya dengan mengganti ID pada URL atau permintaan browser.

### 2.3 Seller

- Area Seller hanya dapat diakses oleh pengguna yang sudah memperoleh role `seller` dan memenuhi syarat akun/toko.
- Seller hanya boleh mengelola produk, penjualan, kupon, ulasan, dan pengaturan milik tokonya sendiri.
- Setiap proses yang menerima ID produk, penjualan, file, atau data toko wajib memeriksa kepemilikan di sisi server.
- Seller tidak boleh menerbitkan produk atau versi produk secara langsung tanpa proses persetujuan admin.
- Seller tidak boleh mengubah catatan transaksi, komisi, atau saldo melalui input halaman.

### 2.4 Admin

- Area Admin hanya dapat diakses oleh pengguna dengan role `admin`.
- Tindakan admin tetap harus dibatasi menggunakan permission yang sesuai. Role admin saja tidak menjadi alasan untuk melewati seluruh pemeriksaan otorisasi.
- Admin bertanggung jawab atas moderasi, persetujuan pengajuan seller, pengelolaan kategori dan jenis lisensi, pengaturan marketplace, refund, serta pengawasan transaksi sesuai kewenangannya.
- Setiap tindakan penting admin harus dapat ditelusuri melalui pencatatan pelaku dan waktu tindakan jika proses tersebut membutuhkan audit.

### 2.5 Hubungan antararea

- Area tidak boleh saling memanggil komponen halaman secara langsung.
- Area boleh menggunakan Action, Model, Policy, Service, dan komponen bersama sesuai tanggung jawabnya.
- Alur perpindahan pengguna antararea dilakukan melalui route dan proses bisnis yang jelas.
- Jangan membuat salinan proses bisnis hanya karena proses tersebut dipakai oleh halaman di area berbeda.

## 3. Aturan struktur folder

### 3.1 `resources/views/pages/`

- Semua halaman Livewire SFC diletakkan di `resources/views/pages/`.
- Halaman harus dikelompokkan ke dalam folder area: `public`, `buyer`, `seller`, atau `admin`.
- Subfolder di dalam area digunakan untuk mengelompokkan satu fitur, misalnya `products`, `orders`, `reviews`, atau `finance`.
- Buat subfolder jika fitur memiliki beberapa halaman atau memang diperkirakan berkembang. Jangan membuat folder bertingkat hanya untuk satu berkas tanpa alasan.
- Jangan membuat halaman yang sama dalam dua pola implementasi sekaligus, misalnya SFC dan class-based Livewire untuk halaman yang sama.

### 3.2 `resources/views/components/`

- Komponen yang dipakai lintas area diletakkan di folder komponen bersama.
- Komponen generik seperti tombol, modal, input, badge, dan elemen antarmuka umum diletakkan di `components/ui/`.
- Komponen yang hanya digunakan satu area diletakkan pada subfolder area terkait, misalnya `components/public/`, `components/seller/`, atau `components/admin/`.
- Komponen tampilan tidak boleh menjadi tempat utama untuk query database atau proses bisnis.
- Komponen Livewire boleh mengelola interaksi antarmuka dan state yang memang menjadi tanggung jawab komponen tersebut, tetapi proses bisnis penting tetap dipindahkan ke Action.

### 3.3 `resources/views/layouts/`

- Layout hanya mengatur kerangka halaman, seperti navigasi, sidebar, topbar, footer, dan slot konten.
- Layout tidak boleh menjalankan proses bisnis.
- Hindari query database langsung di layout.
- Data global yang benar-benar diperlukan oleh layout harus disiapkan melalui mekanisme yang sesuai, bukan dengan menambahkan query berulang di setiap layout.

### 3.4 `resources/views/partials/`

- Partials digunakan untuk potongan markup sederhana yang disisipkan ke tampilan.
- Jika potongan tampilan membutuhkan props, slot, atau penggunaan berulang yang lebih terstruktur, pertimbangkan menjadikannya Blade Component.
- Partials tidak boleh menjadi tempat proses bisnis atau otorisasi.

### 3.5 `app/Actions/`

- Semua proses bisnis utama ditempatkan di `app/Actions/`.
- Action dikelompokkan berdasarkan domain, bukan berdasarkan area halaman.
- Satu Action sebaiknya mewakili satu tindakan bisnis yang jelas, misalnya membuat pesanan, menyetujui seller, mengajukan refund, atau menerbitkan produk.
- Nama Action diawali kata kerja atau menggambarkan tindakan yang dilakukan.
- Action menjadi tempat untuk mengatur urutan proses, menjalankan validasi aturan bisnis, mengelola transaksi database, dan memanggil layanan pendukung.
- Action tidak boleh bergantung pada komponen halaman tertentu. Action harus dapat dipanggil dari Livewire, Controller, Job, atau proses lain yang memang membutuhkannya.
- Jika sebuah proses dipakai beberapa area, semua area harus memanggil Action yang sama.

### 3.6 `app/Models/`

- Model mengikuti konvensi Laravel dan diletakkan langsung di `app/Models/`.
- Model bertanggung jawab atas representasi data, relasi, cast, scope, dan perilaku yang memang melekat pada model.
- Jangan menjadikan Model sebagai tempat seluruh alur bisnis aplikasi.
- Hindari memasukkan proses transaksi panjang, integrasi gateway, pengiriman notifikasi, atau alur moderasi yang kompleks ke dalam Model.
- Jangan membuat subfolder Model berdasarkan area halaman.

### 3.7 `app/Policies/`

- Policy digunakan untuk menentukan apakah pengguna boleh melakukan tindakan terhadap suatu resource.
- Pemeriksaan kepemilikan data harus dilakukan di sisi server.
- Policy harus digunakan untuk tindakan yang berkaitan dengan akses ke produk, file, pesanan, ulasan, refund, toko, dan resource lain yang membutuhkan pembatasan.
- Menyembunyikan tombol atau menu bukan pengganti Policy.
- Pemeriksaan otorisasi harus dilakukan kembali pada setiap tindakan yang mengubah data.

### 3.8 `app/Services/`

- Service digunakan untuk berkomunikasi dengan sistem atau layanan di luar aplikasi.
- Contohnya adalah payment gateway, layanan penyimpanan eksternal, atau API pihak ketiga.
- Service bertanggung jawab pada detail komunikasi teknis seperti format request, autentikasi, timeout, parsing response, dan verifikasi tanda tangan.
- Keputusan bisnis tetap berada di Action. Service tidak boleh menjadi satu-satunya tempat yang menentukan apakah pesanan sah, refund boleh disetujui, atau saldo boleh dicairkan.
- Jangan membuat Service hanya sebagai pembungkus satu baris kode internal yang tidak memiliki tanggung jawab integrasi.

### 3.9 `app/Http/Controllers/`

- Controller digunakan untuk endpoint HTTP yang bukan halaman Livewire, misalnya webhook payment gateway dan pengunduhan file.
- Controller bertugas menerima request, memanggil validasi atau otorisasi yang diperlukan, lalu meneruskan proses ke Action atau Service.
- Controller harus tetap tipis.
- Jangan menaruh seluruh proses bisnis transaksi di Controller.

### 3.10 `app/Http/Requests/`

- Form Request digunakan untuk validasi dan otorisasi input yang ditangani Controller.
- Form Request tidak perlu dibuat untuk setiap halaman Livewire.
- Validasi input pada Livewire dilakukan menggunakan mekanisme validasi Livewire.
- Jika endpoint Controller memiliki input yang cukup kompleks, gunakan Form Request agar validasi dan otorisasi request terpisah dari Controller.

### 3.11 `app/Jobs/`

- Job digunakan untuk pekerjaan yang perlu dijalankan melalui antrean atau proses latar belakang.
- Contohnya pemindaian file, pemrosesan pekerjaan berat, atau pengiriman pekerjaan yang tidak harus selesai dalam request pengguna.
- Job harus aman ketika dijalankan ulang. Jangan sampai pengulangan Job menggandakan saldo, pembayaran, atau efek penting lainnya.
- Job boleh memanggil Action untuk menjalankan proses bisnis.

### 3.12 `app/Events/` dan `app/Listeners/`

- Event menyatakan kejadian yang sudah terjadi, bukan tempat menjalankan seluruh proses bisnis.
- Listener menangani efek lanjutan dari Event, seperti mengirim email atau pemberitahuan.
- Perubahan saldo, hak akses, status transaksi, dan keputusan bisnis utama tetap dijalankan melalui Action.
- Event yang berkaitan dengan perubahan database sebaiknya dikirim setelah transaksi database berhasil di-commit.

### 3.13 `app/Notifications/`

- Notification berisi cara dan isi pemberitahuan kepada pengguna.
- Notification tidak boleh menjadi tempat memutuskan apakah suatu transaksi boleh berhasil.
- Data pemberitahuan harus mengambil sumber dari hasil proses bisnis yang sudah sah.

### 3.14 `app/Enums/`

- Enum digunakan untuk nilai tetap yang memang merupakan bagian dari kode, misalnya status pesanan atau status produk.
- Data yang dapat dikelola admin tidak boleh dibuat sebagai enum. Contohnya kategori dan jenis lisensi.
- Role dan permission dikelola melalui Spatie Permission, bukan enum buatan sendiri.
- Jangan memakai enum untuk data yang perlu ditambah, diubah, atau dinonaktifkan melalui panel Admin.

### 3.15 `routes/`

- Route dipisahkan berdasarkan area dan kebutuhan endpoint.
- Gunakan penamaan route yang konsisten berdasarkan area, fitur, dan tindakan.
- Route bertugas menentukan URL, middleware, dan tujuan request.
- Route bukan tempat menaruh proses bisnis.
- Route webhook dipisahkan dari route halaman biasa dan diberi perlindungan yang sesuai dengan mekanisme verifikasi penyedia layanan.

### 3.16 `database/` dan `tests/`

- Migration digunakan untuk perubahan struktur database.
- Factory digunakan untuk membuat data pengujian.
- Seeder digunakan untuk data awal yang memang dibutuhkan aplikasi.
- Pengujian dikelompokkan berdasarkan jenis dan domain fitur.
- Setiap fitur penting harus memiliki pengujian untuk alur berhasil, input tidak valid, pengguna tanpa hak akses, dan kondisi gagal yang relevan.

## 4. Aturan penempatan logic

### 4.1 Logic halaman Livewire

Halaman Livewire bertanggung jawab atas:
- Mengelola state antarmuka.
- Menerima input pengguna.
- Menjalankan validasi input.
- Menjalankan otorisasi sebelum tindakan.
- Memanggil Action untuk proses bisnis.
- Menyiapkan data yang diperlukan untuk ditampilkan.
- Mengarahkan pengguna setelah proses selesai.

Halaman Livewire tidak boleh:
- Menjadi tempat utama perhitungan komisi.
- Menjalankan seluruh alur pembayaran atau refund secara langsung.
- Mengelola perubahan saldo secara langsung.
- Mengandung logika bisnis yang disalin dari halaman lain.
- Memercayai harga, diskon, status, kepemilikan, atau total transaksi yang dikirim browser.

### 4.2 Logic Action

Action bertanggung jawab atas:
- Menjalankan satu proses bisnis yang jelas.
- Memastikan aturan bisnis terpenuhi.
- Mengambil ulang data penting dari database.
- Menggunakan transaksi database ketika beberapa perubahan harus berhasil bersama.
- Mengunci data ketika diperlukan untuk mencegah proses bersamaan merusak konsistensi.
- Memanggil Service untuk integrasi eksternal.
- Menghasilkan perubahan data yang konsisten.
- Memastikan proses penting aman jika dipanggil lebih dari satu kali.

### 4.3 Logic Model

Model bertanggung jawab atas:
- Relasi antardata.
- Cast dan konfigurasi atribut.
- Scope query yang dapat digunakan kembali.
- Perilaku kecil yang memang melekat pada satu entitas.

Model bukan tempat untuk mengatur keseluruhan alur pembelian, pembayaran, refund, pencairan, atau moderasi.

### 4.4 Logic Policy

Policy bertanggung jawab atas keputusan akses, seperti:
- Apakah pengguna adalah pemilik resource.
- Apakah seller boleh mengubah produk tertentu.
- Apakah buyer boleh melihat pesanan tertentu.
- Apakah pembeli berhak mengunduh file.
- Apakah admin memiliki permission untuk memoderasi atau menyetujui tindakan tertentu.

Policy tidak menggantikan validasi aturan bisnis. Keduanya memiliki tujuan berbeda dan dapat digunakan bersama.

### 4.5 Logic Service

Service bertanggung jawab atas komunikasi teknis dengan layanan luar. Contohnya membuat transaksi pada payment gateway atau memverifikasi signature webhook.

Service tidak boleh mengambil alih keputusan bisnis yang seharusnya ditetapkan oleh Action.

### 4.6 Logic JavaScript dan Alpine

- Alpine.js digunakan untuk interaksi antarmuka ringan, seperti dropdown, tab, modal, dan buka-tutup elemen.
- JavaScript tidak boleh menjadi tempat otorisasi.
- Nilai yang dihitung atau dimanipulasi di browser tidak boleh langsung dipercaya untuk transaksi.
- Proses penting harus diverifikasi kembali di server.

## 5. Aturan validasi, otorisasi, dan keamanan

1. Semua input dari browser dianggap belum terpercaya.
2. Harga produk, harga lisensi, diskon, komisi, total pembayaran, dan nilai saldo harus dihitung atau diverifikasi di server.
3. ID yang dikirim browser harus diambil ulang dari database dan diperiksa kepemilikannya.
4. Setiap tindakan yang mengubah data harus memiliki pemeriksaan otorisasi.
5. Gunakan Policy atau mekanisme otorisasi Laravel yang sesuai.
6. Properti Livewire yang tidak boleh diubah pengguna dapat dilindungi dengan atribut seperti `#[Locked]`, tetapi atribut tersebut bukan pengganti otorisasi.
7. Jangan mengandalkan tombol yang disembunyikan, menu yang tidak ditampilkan, atau validasi JavaScript sebagai pengamanan.
8. Jangan menampilkan informasi privat seperti email, data keuangan, file privat, atau detail transaksi kepada pengguna yang tidak berhak.
9. Endpoint webhook wajib memverifikasi keaslian pemberitahuan dari penyedia layanan dan mencocokkan data transaksi yang relevan.
10. Proses pembayaran, refund, dan pencatatan saldo harus dirancang agar tidak menghasilkan mutasi ganda ketika request dikirim ulang.
11. Gunakan transaksi database untuk perubahan yang harus konsisten sebagai satu kesatuan.
12. File source code seller tidak boleh disimpan di direktori publik dan tidak boleh dapat diunduh hanya dengan mengetahui URL file.

## 6. Aturan penamaan

- Nama folder dan file tampilan menggunakan `kebab-case`.
- Nama class PHP menggunakan `PascalCase`.
- Nama method dan variabel menggunakan `camelCase`.
- Nama tabel dan kolom database menggunakan `snake_case`.
- Nama tabel menggunakan bentuk jamak sesuai konvensi Laravel.
- Nama Action harus menjelaskan tindakan yang dilakukan, misalnya `CreateOrder` atau `ApproveRefund`.
- Nama route mengikuti pola area, fitur, dan tindakan, misalnya `seller.products.index`.
- Namespace harus mengikuti lokasi folder.
- Gunakan istilah yang konsisten untuk satu konsep. Jangan mencampur beberapa istilah untuk entitas atau proses yang sama tanpa alasan.

## 7. Aturan halaman dan komponen

1. Satu halaman hanya memiliki satu tanggung jawab utama.
2. Halaman daftar, detail, tambah, ubah, dan moderasi dipisahkan jika memiliki alur atau tanggung jawab yang berbeda.
3. Komponen bersama harus benar-benar digunakan lebih dari satu tempat atau memiliki alasan kuat untuk dijadikan komponen.
4. Jangan memecah setiap elemen kecil menjadi komponen tersendiri tanpa manfaat yang jelas.
5. Komponen tampilan menerima data yang dibutuhkan dan fokus pada penyajian.
6. Komponen yang memiliki interaksi server dapat menggunakan Livewire, tetapi proses bisnis tetap menggunakan Action.
7. Gunakan layout yang sesuai dengan area halaman.
8. Halaman statis yang tidak membutuhkan interaksi tidak harus dibuat sebagai Livewire.

## 8. Aturan database dan konsistensi data

1. Struktur database harus mengikuti ERD yang telah disetujui.
2. Jangan menambah tabel, kolom, relasi, atau status baru hanya karena terasa praktis tanpa meninjau dampaknya terhadap ERD dan aturan bisnis.
3. Perubahan struktur database harus dibuat melalui migration.
4. Data historis transaksi harus tetap dapat dipahami meskipun data produk atau konfigurasi saat ini berubah.
5. Data transaksi penting perlu menyimpan nilai atau ketentuan yang berlaku saat transaksi dibuat apabila nilai tersebut dapat berubah di kemudian hari.
6. Gunakan constraint database untuk menjaga keunikan dan integritas relasi jika aturan tersebut memang harus dijamin database.
7. Jangan menghapus data yang masih dibutuhkan untuk riwayat transaksi, audit, atau pembuktian kepemilikan.
8. Gunakan penghapusan lunak jika data perlu disembunyikan tetapi riwayatnya harus dipertahankan.
9. Hindari query berulang yang tidak perlu dan perhatikan masalah N+1.
10. Jangan menjadikan data dari browser sebagai sumber kebenaran untuk perubahan database.

## 9. Aturan bisnis CodeMarket

Aturan berikut harus menjadi acuan implementasi. Jika ada perubahan, dokumentasi keputusan, ERD, dan kode harus diperbarui bersama.

### 9.1 Akun dan seller

- Satu akun dapat berperan sebagai buyer sekaligus seller.
- Role dikelola menggunakan Spatie Permission.
- Pengguna yang pengajuan sellernya ditolak boleh mengajukan kembali.
- Satu seller hanya memiliki satu toko.
- Toko dibuat otomatis ketika pengajuan seller disetujui admin.
- Identitas publik pengguna menggunakan `users.username` yang unik.
- URL profil seller menggunakan `/sellers/{username}`.
- Tidak menggunakan `store_slug` sebagai identitas URL publik seller.

### 9.2 Kategori dan lisensi

- Kategori dibuat dan dikelola oleh Admin.
- Seller memilih kategori yang tersedia ketika membuat produk.
- Kategori dapat memiliki subkategori dan produk dapat dikaitkan dengan lebih dari satu kategori sesuai rancangan fitur.
- Kategori yang sudah digunakan sebaiknya dinonaktifkan, bukan dihapus sembarangan.
- Jenis lisensi standar, seperti Personal dan Commercial, dikelola Admin sebagai data.
- Harga berada pada data lisensi produk, bukan pada data utama produk.
- Satu produk dapat memiliki beberapa pilihan lisensi.
- Kombinasi produk dan jenis lisensi harus unik.
- Versi source code berlaku untuk produk dan seluruh pilihan lisensinya, kecuali aturan bisnis kelak secara eksplisit diubah.

### 9.3 Produk dan moderasi

- Produk baru harus melalui proses pengajuan dan persetujuan Admin sebelum diterbitkan.
- Versi produk baru juga harus melalui persetujuan Admin sebelum tersedia untuk pembeli.
- Produk yang ditolak dapat diperbaiki dan diajukan kembali sesuai alur yang ditetapkan.
- Seller hanya dapat mengelola produk milik tokonya.
- Produk yang belum diterbitkan tidak boleh tampil sebagai produk yang dapat dibeli di katalog publik.
- Perubahan status moderasi dilakukan melalui proses bisnis yang terkontrol, bukan dengan mengubah status langsung dari form umum.

### 9.4 Keranjang, pesanan, dan pembayaran

- Harga dan lisensi yang dibeli harus diverifikasi ulang dari database ketika pesanan dibuat.
- Browser tidak menjadi sumber kebenaran untuk harga atau total transaksi.
- Item pesanan harus menyimpan snapshot harga dan ketentuan yang berlaku saat pembelian.
- Pembayaran diproses melalui payment gateway.
- Hasil pembayaran harus diverifikasi melalui mekanisme server, termasuk webhook yang sah.
- Proses penandaan pembayaran berhasil harus aman dari pemanggilan berulang.
- Perubahan status pesanan, pembayaran, komisi, dan pencatatan pendapatan harus konsisten.

### 9.5 Kupon dan komisi

- Kupon dapat berasal dari Admin maupun Seller sesuai pengaturan fitur.
- Diskon kupon yang dibuat Admin ditanggung oleh marketplace.
- Diskon kupon Admin tidak mengurangi pendapatan dasar Seller.
- Sumber subsidi kupon Admin harus dicatat secara terpisah agar dapat diaudit.
- Perhitungan komisi mengikuti aturan komisi marketplace setelah penerapan kupon.
- Komisi dihitung di server melalui proses bisnis, bukan di halaman atau browser.
- Seller tidak boleh mengubah nilai komisi atau catatan keuangan transaksi.

### 9.6 Refund dan saldo seller

- Refund berlaku per item produk dalam pesanan, bukan otomatis untuk seluruh pesanan.
- Masa pengajuan refund maksimal tiga hari setelah pembayaran, sesuai batas waktu yang disimpan pada pesanan.
- Persetujuan refund dilakukan oleh Admin.
- Pendapatan Seller ditahan selama masa pengajuan refund masih berlangsung.
- Jika batas refund telah berakhir dan tidak ada refund yang masih diproses, dana dapat dipindahkan menjadi saldo tersedia.
- Sistem harus membedakan saldo tertahan dan saldo tersedia.
- Refund yang berhasil harus menghasilkan pembalikan pencatatan keuangan yang sesuai dan mencabut hak akses produk terkait.
- Proses perubahan saldo harus tercatat dan tidak boleh menghasilkan mutasi ganda.

### 9.7 Akses produk dan unduhan

- Setelah pembelian berhasil, pembeli memperoleh hak akses terhadap produk yang dibeli.
- Hak akses berlaku selamanya selama transaksi tidak dibatalkan melalui refund yang berhasil.
- Hak akses dicabut ketika refund terkait berhasil.
- Unduhan tidak dibatasi jumlahnya, tetapi setiap aktivitas unduhan tetap dicatat.
- File source code disimpan di private storage atau object storage privat, bukan di direktori publik.
- GitHub digunakan untuk source code aplikasi CodeMarket, bukan sebagai tempat penyimpanan file produk seller.
- Database menyimpan metadata dan lokasi penyimpanan file, bukan isi arsip source code.
- Pengunduhan harus melalui endpoint yang memeriksa hak akses pengguna sebelum file dikirim.

### 9.8 Ulasan

- Ulasan hanya dapat dibuat oleh pembeli yang memiliki transaksi pembelian terverifikasi untuk produk terkait.
- Seller dapat membalas ulasan yang berkaitan dengan produknya.
- Admin dapat melakukan moderasi ulasan sesuai kewenangannya.
- Pemeriksaan hak membuat ulasan dan membalas ulasan harus dilakukan di server.

### 9.9 Wishlist

- Wishlist tetap menjadi bagian CodeMarket.
- Wishlist hanya menyimpan hubungan antara pengguna dan produk.
- Satu pengguna dapat menyimpan banyak produk dan satu produk dapat disimpan oleh banyak pengguna.
- Pengguna tidak boleh menyimpan produk yang sama lebih dari satu kali.
- Pengguna hanya dapat melihat, menambahkan, dan menghapus wishlist miliknya sendiri.
- Wishlist tidak menyimpan harga atau pilihan lisensi.
- Menambahkan produk ke wishlist tidak menambahkan produk ke keranjang dan tidak membuat pesanan.
- Menghapus item wishlist tidak menghapus produk.

### 9.10 Tiket bantuan

- Tiket digunakan untuk masalah atau bantuan yang membutuhkan penanganan.
- Data tiket privat hanya boleh dilihat oleh pihak yang berhak, seperti pembuat tiket dan petugas Admin.
- Jika suatu masalah merupakan informasi umum yang bermanfaat bagi pengguna lain, informasi penyelesaiannya dapat dipublikasikan melalui mekanisme yang memang disediakan untuk konten publik.
- Jangan menampilkan isi tiket privat secara otomatis kepada publik.
- Informasi publik harus dipisahkan dari percakapan atau data pribadi dalam tiket.

### 9.11 Blog dan pajak

- Fitur blog ditunda dan tidak termasuk ruang lingkup implementasi tahap ini.
- Tabel dan alur khusus blog belum perlu dibuat sampai fitur diaktifkan kembali.
- Perhitungan dan pemungutan pajak ditunda.
- Belum diperlukan tabel atau alur pajak khusus pada tahap implementasi saat ini.

## 10. Aturan penyimpanan file

1. Source code produk seller disimpan pada private storage atau object storage privat.
2. File produk tidak boleh diletakkan di `public/` atau lokasi yang dapat diakses langsung tanpa pemeriksaan.
3. Gunakan GitHub untuk pengembangan dan version control source code aplikasi CodeMarket.
4. Jangan menggunakan repository GitHub sebagai penyimpanan utama arsip produk seller.
5. Database menyimpan metadata file, versi, nama asli, ukuran, dan lokasi penyimpanan sesuai kebutuhan.
6. Akses file harus melalui proses otorisasi.
7. Jika menggunakan URL sementara dari object storage, URL hanya dibuat setelah hak akses pengguna diverifikasi.
8. Aktivitas unduhan dicatat untuk kebutuhan riwayat dan audit.

## 11. Aturan autentikasi dan hak akses

- Gunakan Laravel Livewire Starter Kit resmi sebagai dasar autentikasi.
- Jangan membangun ulang fitur autentikasi yang sudah disediakan starter kit kecuali ada kebutuhan khusus.
- Role dan permission dikelola melalui Spatie Permission.
- Area dan role merupakan konsep berbeda.
- Middleware digunakan untuk membatasi akses awal ke area.
- Policy digunakan untuk memeriksa hak akses terhadap resource tertentu.
- Action tetap harus memastikan aturan bisnis sebelum mengubah data.
- Setiap aksi Livewire yang mengubah data wajib melakukan otorisasi, meskipun route sudah dilindungi middleware.
- Middleware yang perlu tetap berlaku pada request Livewire harus dikonfigurasi sesuai mekanisme Livewire.

## 12. Aturan pengujian

Setiap fitur penting harus diuji setidaknya untuk kondisi berikut:

1. Pengguna yang berhak dapat menjalankan proses.
2. Pengguna yang tidak berhak ditolak.
3. Pengguna tidak dapat mengakses data milik pengguna lain.
4. Input tidak valid ditolak.
5. Nilai penting dihitung dari data server.
6. Proses yang dipanggil berulang tidak menggandakan efek.
7. Kegagalan di tengah proses tidak meninggalkan data yang tidak konsisten.
8. Perubahan status mengikuti urutan proses bisnis yang benar.
9. File privat tidak dapat diunduh tanpa hak akses.
10. Riwayat transaksi tetap dapat dibaca setelah produk atau konfigurasi berubah.

## 13. Aturan ketika menambahkan fitur baru

Sebelum membuat fitur baru:

1. Tentukan domain bisnis fitur tersebut.
2. Tentukan area yang dapat mengakses fitur.
3. Tentukan halaman dan komponen yang diperlukan.
4. Tentukan Action yang menjalankan proses bisnis.
5. Tentukan Model dan relasi yang diperlukan.
6. Tentukan Policy atau permission untuk membatasi akses.
7. Tentukan apakah perlu Controller, Service, Job, Event, atau Notification.
8. Periksa apakah perubahan membutuhkan penyesuaian ERD dan migration.
9. Tentukan kondisi berhasil, gagal, dan kemungkinan proses dipanggil berulang.
10. Tambahkan pengujian untuk aturan akses dan aturan bisnis.
11. Perbarui dokumentasi apabila keputusan atau alur bisnis berubah.

Jangan langsung membuat folder atau class baru sebelum tanggung jawabnya jelas.

## 14. Larangan umum

- Jangan menaruh proses bisnis utama di Blade, layout, partial, atau komponen tampilan.
- Jangan menaruh perhitungan komisi, saldo, diskon, dan total pembayaran di browser.
- Jangan menyalin proses bisnis ke beberapa area.
- Jangan menjadikan Controller sebagai tempat seluruh logika aplikasi.
- Jangan menjadikan Model sebagai penampung semua proses bisnis.
- Jangan membuat Service untuk menggantikan Action.
- Jangan menganggap tombol tersembunyi sebagai pengamanan.
- Jangan mempercayai ID, harga, status, atau kepemilikan yang dikirim browser.
- Jangan menyimpan file source code seller di lokasi publik.
- Jangan mengubah aturan bisnis tanpa memperbarui dokumentasi dan rancangan database.
- Jangan menambahkan abstraksi atau struktur folder yang tidak memiliki kebutuhan nyata.

## 15. Prinsip akhir

Jika ragu menentukan lokasi suatu kode, gunakan pertanyaan berikut:

- Apakah ini tampilan atau interaksi halaman? Letakkan di halaman atau komponen.
- Apakah ini keputusan boleh atau tidaknya pengguna mengakses data? Letakkan di Policy atau mekanisme otorisasi.
- Apakah ini proses bisnis CodeMarket? Letakkan di Action.
- Apakah ini representasi data dan relasinya? Letakkan di Model.
- Apakah ini komunikasi dengan layanan luar? Letakkan di Service.
- Apakah ini endpoint HTTP non-halaman? Letakkan di Controller.
- Apakah ini pekerjaan latar belakang? Letakkan di Job.
- Apakah ini kejadian yang sudah berlangsung? Gunakan Event.
- Apakah ini efek lanjutan seperti email atau pemberitahuan? Gunakan Listener dan Notification.

Prinsip yang harus selalu dijaga adalah: **halaman mengelola interaksi, Action menjalankan proses bisnis, Policy mengatur hak akses, Model mengelola representasi data, dan Service menangani integrasi eksternal.**

---

## Lampiran A. Struktur folder akhir CodeMarket

Struktur berikut menjadi struktur acuan proyek. Folder dibuat ketika mulai diperlukan; tidak wajib membuat seluruh file kosong sejak awal. Nama file halaman Livewire di bawah merupakan contoh penamaan SFC.

```text
codemarket/
├── app/
│   ├── Actions/
│   │   ├── Account/
│   │   │   ├── ApplyAsSeller.php
│   │   │   ├── ApproveSellerApplication.php
│   │   │   └── RejectSellerApplication.php
│   │   ├── Catalog/
│   │   │   ├── CreateProduct.php
│   │   │   ├── UpdateProduct.php
│   │   │   ├── SubmitProductForReview.php
│   │   │   ├── ApproveProduct.php
│   │   │   ├── RejectProduct.php
│   │   │   ├── CreateProductVersion.php
│   │   │   └── ModerateProductVersion.php
│   │   ├── Sales/
│   │   │   ├── AddToCart.php
│   │   │   ├── RemoveCartItem.php
│   │   │   ├── CreateOrder.php
│   │   │   ├── MarkOrderPaid.php
│   │   │   ├── CancelOrder.php
│   │   │   ├── ApplyCoupon.php
│   │   │   └── CalculateOrderTotal.php
│   │   ├── Finance/
│   │   │   ├── CalculateCommission.php
│   │   │   ├── RecordSellerEarning.php
│   │   │   ├── ReleaseHeldBalance.php
│   │   │   ├── ApproveRefund.php
│   │   │   ├── RejectRefund.php
│   │   │   └── ProcessWithdrawal.php
│   │   ├── Library/
│   │   │   ├── GrantProductAccess.php
│   │   │   ├── RevokeProductAccess.php
│   │   │   ├── RecordDownload.php
│   │   │   ├── CreateReview.php
│   │   │   ├── ReplyToReview.php
│   │   │   └── ToggleWishlist.php
│   │   └── Support/
│   │       ├── CreateTicket.php
│   │       ├── ReplyToTicket.php
│   │       ├── AssignTicket.php
│   │       └── CloseTicket.php
│   │
│   ├── Enums/
│   │   ├── Account/
│   │   ├── Catalog/
│   │   ├── Sales/
│   │   ├── Finance/
│   │   └── Support/
│   │
│   ├── Events/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── PaymentWebhookController.php
│   │   │   └── DownloadController.php
│   │   ├── Middleware/
│   │   │   ├── EnsureAccountActive.php
│   │   │   └── EnsureStoreExists.php
│   │   └── Requests/
│   │
│   ├── Jobs/
│   ├── Listeners/
│   ├── Models/
│   ├── Notifications/
│   ├── Policies/
│   ├── Providers/
│   └── Services/
│       ├── Payment/
│       │   ├── PaymentGateway.php
│       │   └── PaymentSignature.php
│       └── Storage/
│
├── bootstrap/
│   └── app.php
│
├── config/
│
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
│
├── public/
│
├── resources/
│   ├── css/
│   ├── js/
│   │   ├── alpine/
│   │   └── modules/
│   └── views/
│       ├── pages/
│       │   ├── public/
│       │   │   ├── home.blade.php
│       │   │   ├── search.blade.php
│       │   │   ├── products/
│       │   │   │   ├── index.blade.php
│       │   │   │   └── show.blade.php
│       │   │   ├── categories/
│       │   │   │   └── show.blade.php
│       │   │   ├── sellers/
│       │   │   │   ├── profile.blade.php
│       │   │   │   └── products.blade.php
│       │   │   └── info/
│       │   │       ├── about.blade.php
│       │   │       ├── faq.blade.php
│       │   │       ├── contact.blade.php
│       │   │       ├── terms.blade.php
│       │   │       └── privacy.blade.php
│       │   │
│       │   ├── buyer/
│       │   │   ├── dashboard.blade.php
│       │   │   ├── become-seller.blade.php
│       │   │   ├── cart/
│       │   │   │   └── index.blade.php
│       │   │   ├── checkout/
│       │   │   │   └── index.blade.php
│       │   │   ├── orders/
│       │   │   │   ├── index.blade.php
│       │   │   │   └── show.blade.php
│       │   │   ├── library/
│       │   │   │   ├── index.blade.php
│       │   │   │   └── downloads.blade.php
│       │   │   ├── reviews/
│       │   │   │   ├── index.blade.php
│       │   │   │   └── create.blade.php
│       │   │   ├── wishlist/
│       │   │   │   └── index.blade.php
│       │   │   └── tickets/
│       │   │       ├── index.blade.php
│       │   │       ├── create.blade.php
│       │   │       └── show.blade.php
│       │   │
│       │   ├── seller/
│       │   │   ├── dashboard.blade.php
│       │   │   ├── products/
│       │   │   │   ├── index.blade.php
│       │   │   │   ├── create.blade.php
│       │   │   │   ├── edit.blade.php
│       │   │   │   └── versions/
│       │   │   ├── orders/
│       │   │   │   └── index.blade.php
│       │   │   ├── reviews/
│       │   │   │   └── index.blade.php
│       │   │   ├── coupons/
│       │   │   │   ├── index.blade.php
│       │   │   │   └── create.blade.php
│       │   │   ├── finance/
│       │   │   │   ├── overview.blade.php
│       │   │   │   ├── ledger.blade.php
│       │   │   │   └── withdrawals/
│       │   │   ├── store/
│       │   │   │   └── settings.blade.php
│       │   │   └── tickets/
│       │   │       └── index.blade.php
│       │   │
│       │   └── admin/
│       │       ├── dashboard.blade.php
│       │       ├── seller-applications/
│       │       │   ├── index.blade.php
│       │       │   └── show.blade.php
│       │       ├── products/
│       │       │   ├── index.blade.php
│       │       │   └── review.blade.php
│       │       ├── categories/
│       │       ├── license-types/
│       │       ├── orders/
│       │       ├── payments/
│       │       ├── refunds/
│       │       ├── coupons/
│       │       ├── finance/
│       │       │   ├── overview.blade.php
│       │       │   ├── ledger.blade.php
│       │       │   └── withdrawals/
│       │       ├── reviews/
│       │       ├── tickets/
│       │       ├── users/
│       │       └── settings/
│       │
│       ├── components/
│       │   ├── ui/
│       │   ├── public/
│       │   ├── buyer/
│       │   ├── seller/
│       │   └── admin/
│       │
│       ├── layouts/
│       │   ├── public.blade.php
│       │   ├── buyer.blade.php
│       │   ├── seller.blade.php
│       │   └── admin.blade.php
│       │
│       ├── partials/
│       └── static/
│
├── routes/
│   ├── web.php
│   ├── public.php
│   ├── buyer.php
│   ├── seller.php
│   ├── admin.php
│   └── webhooks.php
│
├── storage/
├── tests/
│   ├── Feature/
│   │   ├── Access/
│   │   ├── Account/
│   │   ├── Catalog/
│   │   ├── Sales/
│   │   ├── Finance/
│   │   ├── Library/
│   │   └── Support/
│   └── Unit/
│       ├── Actions/
│       └── Services/
│
├── .env
├── composer.json
├── package.json
└── artisan
```

### A.1 Catatan struktur

1. `app/Models/` tetap datar mengikuti konvensi Laravel. Jangan membuat `Models/Buyer`, `Models/Seller`, atau `Models/Admin`.
2. `app/Policies/` juga tetap datar. Policy mengamankan resource, bukan halaman area.
3. `app/Actions/` dan `app/Enums/` boleh dikelompokkan berdasarkan domain karena jumlah proses dan nilai tetap akan berkembang.
4. Halaman Livewire menggunakan SFC di `resources/views/pages/`, bukan membuat class halaman terpisah di `app/Livewire/`.
5. File `*.blade.php` di `pages/` adalah contoh nama halaman. Jika menggunakan perintah generator Livewire yang menghasilkan awalan `⚡`, ikuti konfigurasi proyek secara konsisten.
6. Folder fitur boleh dibuat bertahap. Contohnya, folder `admin/refunds/` dibuat ketika halaman refund mulai dikembangkan.
7. Blog tidak dimasukkan karena implementasinya ditunda.
8. Pajak tidak memiliki folder atau modul khusus pada tahap ini.
9. File produk seller disimpan di private storage atau object storage privat. Jangan menaruh source code produk di `public/`.
10. Folder `storage/` berisi file internal aplikasi dan bukan tempat untuk membuat file produk dapat diakses publik secara langsung.
11. Folder `Services/Storage/` hanya digunakan jika memang ada integrasi penyimpanan eksternal yang membutuhkan class khusus.
12. Nama dan daftar Action pada pohon ini adalah contoh penempatan. Satu Action tidak harus dibuat sebelum proses bisnisnya benar-benar diimplementasikan.

### A.2 Aturan pemetaan domain ke folder

| Domain | Lokasi utama |
|---|---|
| Akun dan pengajuan seller | `Actions/Account/`, halaman Buyer dan Admin |
| Katalog, produk, versi, kategori, lisensi | `Actions/Catalog/`, halaman Public, Seller, dan Admin |
| Keranjang, pesanan, pembayaran, kupon | `Actions/Sales/`, halaman Buyer, Seller, dan Admin |
| Komisi, saldo, refund, penarikan | `Actions/Finance/`, halaman Seller dan Admin |
| Akses produk, unduhan, ulasan, wishlist | `Actions/Library/`, halaman Buyer dan Seller |
| Tiket bantuan | `Actions/Support/`, halaman Buyer, Seller, dan Admin |

Pemetaan domain tidak berarti satu domain hanya boleh digunakan satu area. Satu Action dapat dipanggil dari beberapa area jika proses bisnisnya sama, sedangkan Policy tetap memeriksa siapa yang berhak menjalankannya.

