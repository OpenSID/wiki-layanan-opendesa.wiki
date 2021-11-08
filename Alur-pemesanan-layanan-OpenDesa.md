# Kelonggaran Pendaftaran Kerjasama

Desa melakukan pendaftaran kerjasama dengan OpenDesa melalui menu `Info Desa > Pendaftaran Kerjasama`. Secara garis besar, langkahnya sebagai berikut:

1. Desa mengisi form pendaftaran
2. Desa melakukan verifikasi email
3. Desa mengunduh naskah Kesepakatan Kerjasama
4. Desa mengunggah Kesepakatan Kerjasama yang telah ditandatangani
5. OpenDesa melakukan verifikasi pendaftaran

Pada proses biasa, layanan OpenDesa hanya bisa dipesan dan diaktifkan setelah langkah 5 rampung. Tetapi, adakalanya desa perlu buru-buru mengaktifkan layanan, tetapi Kades berhalangan untuk menandatangani perjanjian kerjasama. Untuk menangani kasus tersebut, diterapkan kelonggaran proses sebagai berikut:
 
1. Desa tetap harus memulai proses pendaftaran, minimal sampai verifikasi email, sebelum layanan bisa diaktifkan.
2. Setelah status pendaftaran desa sudah pada tahap email telah diverifikasi, OpenDesa dapat membuat dan mengaktifkan layanan yg dipesan, meskipun belum pada tahap perjanjian telah terdaftar.
3. Layanan tersebut akan tetap aktif dalam masa kelonggaran, yaitu 7 hari. Yaitu, setelah 7 hari dan status desa belum juga terdaftar, maka layanan akan terkunci secara otomatis. 
4. Layanan yg terkunci akan diaktifkan lagi secara otomatis, setelah status desa menjadi terdaftar.
5. Sebagai kelonggaran tambahan, juga disediakan fitur untuk menambah masa kelonggaran 7 hari lagi. Penambahan masa kelonggaran tambahan tersebut dilakukan OpenDesa di aplikasi Layanan, dan dapat digunakan jika dirasa memang diperlukan.

# Skenario Pemesanan dan Pendaftaran

## Skenario 1. Pelanggan baru belum memiliki hosting ataupun memasang OpenSID yang akan memesan hosting. 

Langkahnya:

1. Pastikan desa bersedia kerjasama. Pastikan desa telah membayar
2. Pesankan hosting/domain
3. Pasang OpenSID Premium (atau rilis Umum jika tidak memesan Premium)
4. Minta desa mendaftar kesepakatan kerjasama sampai tuntas di OpenSID yg telah dipasang
5. Buat pemesanan baru bagi pelanggan tsb di Layanan

Di langkah 4, akan dibuat pelanggan baru di Layanan, dan token akan otomatis dipasang di OpenSID.

Setelah langkah 5 token akan otomatis terupdate di OpenSID, dan pelanggan bisa mengakses fitur Premium, jika memesan Premium.

## Skenario 2. Pelanggan premium baru yg sdh memiliki OpenSID umum yg mereka kelola sendiri.  

Langkahnya:

1. Minta desa mendaftar kesepakatan kerjasama sampai tuntas di OpenSID Umum mereka
2. Pastikan sudah membayar
3. Buat pemesanan baru bagi pelanggan tsb di Layanan untuk langganan Premium
4. Beri akses ke script Premium
5. Update

Di langkah 1 akan dibuat pelanggan baru di Layanan, dan token akan otomatis dipasang di OpenSID.

Setelah langkah 3, token akan otomatis terupdate di OpenSID. 

Setelah langkah 5, akan otomatis migrasi dan akses ke fitur Premium.

## Skenario 3. Pelanggan lama yang menggunakan hosting OpenDesa untuk OpenSID Umum, dan mau mulai berlangganan Premium. 

Langkahnya:

1. Minta desa mendaftar kesepakatan kerjasama sampai tuntas di OpenSID Umum
2. Pastikan desa sudah membayar
3. Buat pemesanan baru bagi pelanggan tsb di Layanan untuk langganan Premium
4. Pasangkan OpenSID premium (kalau mereka ambil layanan maintenance); atau beri mereka script Premium secara manual jika mereka sendiri yg kelola
5. Update

Setelah langkah 1 token akan otomatis terupdate di OpenSID.

Setelah langkah 3 token akan otomatis terupdate di OpenSID.

Setelah langkah 5, otomatis migrasi dan bisa akses ke fitur Premium.