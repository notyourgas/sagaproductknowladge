# COYABAG Dossier

## 2026-12-23 — COYABAG, cakupan provinsi untuk voucher

**CONFIRMED / LOCAL_VALIDATED.** Form promo dapat membatasi voucher ke beberapa provinsi tujuan. Checkout memeriksa provinsi dari alamat terverifikasi saat menerapkan kode dan membuat pesanan. Promo tanpa pembatasan tetap berlaku seperti sebelumnya. Kandidat belum dirilis ke produksi. Target disimpan pada tabel `promotion_targets` yang sudah ada. Uji admin dan checkout mencakup pengaturan wilayah, penolakan pilihan kosong atau tidak valid, persetujuan alamat dalam cakupan, serta penolakan alamat di luar cakupan. Sebanyak 24 tes backend lulus dan alur checkout lulus uji browser. [Source kandidat](https://github.com/notyourgas/coyabag/commit/624b2e02860bc05eac28a9375e63f36cec83e545).

## 2026-12-22 — COYABAG, gratis ongkir melalui voucher

**CONFIRMED / PRODUCTION_ACTIVATED.** Atas arahan Andreas, gratis ongkir otomatis J&T EZ dinonaktifkan melalui konfigurasi produksi pada rilis aktif `20261222-2ee6bdd`. Checkout memakai tarif kurir normal sampai pembeli memasukkan voucher gratis ongkir yang valid. Pembuatan voucher menjadi tanggung jawab owner. Quote live tanpa voucher menunjukkan Rp7.000 untuk sampel Madiun, Rp15.000 untuk Semarang, Rp18.000 untuk Bandung, dan Rp13.000 untuk Jakarta Barat. Tidak ada quote gratis ongkir otomatis lama yang masih berlaku saat diperiksa. [Source rilis](https://github.com/notyourgas/coyabag/commit/2ee6bddcce71dec5bbfde6414817fb5d0018c36e).

## 2026-12-22 — COYABAG, gratis ongkir regional aktif di produksi

**CONFIRMED / PRODUCTION_ACTIVATED.** Atas arahan Andreas, checkout publik COYABAG otomatis memberi ongkir Rp0 untuk J&T EZ ke Jawa Timur, Jawa Tengah, dan Jawa Barat tanpa minimum belanja. Tarif asli kurir tetap tercatat untuk rekonsiliasi.

Checkout web produksi dan API tarif sama-sama menunjukkan Rp0 untuk sampel Kota Madiun, Kota Semarang, dan Kota Bandung. Sampel Jakarta Barat tetap Rp13.000. Pengujian berhenti di ringkasan checkout. Rilis `20261222-2ee6bdd` terverifikasi di runtime. CI exact commit lulus. Suite native lulus 750 tes dengan satu skip. Restore MySQL terisolasi dan 45 pemeriksaan readiness lulus. Rollback aplikasi tersedia pada `20261221-60bfd23`. [Source rilis](https://github.com/notyourgas/coyabag/commit/2ee6bddcce71dec5bbfde6414817fb5d0018c36e) · [CI](https://github.com/notyourgas/coyabag/actions/runs/50965459941).

## 2026-12-22 — COYABAG, gratis ongkir regional J&T EZ

**CONFIRMED / LOCAL_VALIDATED.** Checkout COYABAG menerapkan ongkir Rp0 otomatis untuk J&T EZ ke Jawa Timur, Jawa Tengah, dan Jawa Barat tanpa minimum nominal belanja. Tarif J&T tetap tercatat untuk operasional. Aktivasi produksi masih tertunda.

Server menetapkan potongan berdasarkan provinsi dari tujuan pengiriman terverifikasi. Total pesanan dan pembayaran memakai ongkir Rp0. Rekonsiliasi memakai nominal yang dibayar pelanggan untuk pencatatan penerimaan dan mencatat biaya kurir secara terpisah. Pengaturan fitur nonaktif secara default. Pengujian lokal mencakup ketiga provinsi dengan subtotal Rp1.000, tarif normal di luar cakupan, pengaturan nonaktif, serta tampilan ringkasan sebelum dan setelah pembuatan pesanan. Backend lulus 35 tes terarah dan storefront lulus 342 tes unit serta uji checkout browser. [Source](https://github.com/notyourgas/coyabag/commit/a7e7362de5b569d951c4f2456cb4907224614c44).

## 2026-12-22 — COYABAG, cetak label resmi J&T dari admin

**CONFIRMED / PRODUCTION_ACTIVATED.** Atas permintaan Andreas, detail pengiriman admin kini menyediakan **Cetak Label J&T** setelah AWB memenuhi syarat. Tombol membuka PDF resmi J&T melalui admin. Pengambilan PDF untuk satu AWB yang sudah terbit berhasil diverifikasi dengan sesi Owner di produksi saat status masih siap kirim. Sampel PDF berukuran sekitar 100 × 100 mm. Kunci cetak tersimpan terenkripsi. Endpoint admin memeriksa izin pengiriman dan mengarahkan pengunjung yang belum login ke halaman masuk. Pemeriksaan runtime lulus 45/45. [Source rilis](https://github.com/notyourgas/coyabag/commit/60bfd23aac8c6dc1855db7ee8939b49c37186904) · [CI](https://github.com/notyourgas/coyabag/actions/runs/50839352093).

## 2026-12-21 — COYABAG, AWB J&T EZ terbit dari admin produksi

**CONFIRMED / PRODUCTION_ACTIVATED.** Pada uji operasional yang diminta Andreas, admin berhasil menerbitkan satu AWB J&T EZ untuk pesanan yang sudah lunas dan packing terverifikasi. AWB tampil dan tersimpan pada pengiriman. Paket masih siap kirim, dengan serah terima fisik dan tracking perjalanan menunggu pelaksanaan. Mode pengiriman adalah drop-off. Pemeriksaan produksi mengonfirmasi satu operasi buat order yang selesai dan status pengiriman tetap siap kirim. [Source rilis aktif](https://github.com/notyourgas/coyabag/commit/3c3db7346ece451ae35cb860a068f17aff020a1e).

## 2026-12-21 — COYABAG, QRIS dari CDN produksi dan pembaruan status checkout

**CONFIRMED / PRODUCTION_ACTIVATED.** Checkout mengenali pola URL gambar QRIS dari CDN produksi TokoPay. Kartu pembayaran juga memeriksa status secara berkala saat sesi aktif, sehingga dapat memperbarui konfirmasi tanpa klik manual. Rilis menindaklanjuti temuan Andreas saat uji checkout nyata. CI 4/4, uji browser, pemulihan cadangan, dan kesiapan produksi 45/45 lulus. Konfirmasi setelah pembayaran nyata masih menunggu pembayaran. [Source](https://github.com/notyourgas/coyabag/commit/3c3db7346ece451ae35cb860a068f17aff020a1e) · [CI](https://github.com/notyourgas/coyabag/actions/runs/50737588225).

## 2026-12-21 — COYABAG, rilis gateway untuk QRIS di layar pembayaran

**CONFIRMED / PRODUCTION_DEPLOYED.** Saga Platform mengirim gambar QRIS dan tautan cadangan TokoPay sebagai dua field terpisah. Pemeriksaan kesehatan gateway dari checkout Coya Bag lulus. Rilis terverifikasi tanpa transaksi uang nyata.

**CONFIRMED / PRODUCTION_ACTIVATED.** Checkout Coya Bag `d3965e2` menampilkan QRIS SagaDev langsung di kartu pembayaran jika gateway menyediakan gambar. Tautan bayar tetap tersedia sebagai cadangan. Paket lolos CI 4/4 dan uji browser. Setelah aktivasi Owner, kesiapan checkout produksi lulus 45/45 dan gateway terverifikasi. Pembayaran uang nyata belum diuji pada rilis ini. Kandidat lolos verifikasi integritas paket dan uji pemulihan cadangan produksi pada database terisolasi. [Source Saga Platform](https://github.com/notyourgas/sagabook/commit/e3a4a325e03d5f5f2c310f05b613fc2f723e3d7c) · [Source Coya Bag](https://github.com/notyourgas/coyabag/commit/d3965e24b5bd83aeda169fce5d7d87eaa29d1323) · [CI Coya Bag](https://github.com/notyourgas/coyabag/actions/runs/50718178448).

## 2026-12-21 — COYABAG, desain Stitch dan Mini Store di bio

**CONFIRMED / PRODUCTION_ACTIVATED.** Mini Store menampilkan pilihan model dan varian yang tersedia dari API katalog publik. Harga berasal dari katalog. Pembelian dimulai dari detail produk atau kanal resmi. [Halaman bio](https://www.coyabag.com/bio) · [Source cb8636f](https://github.com/notyourgas/coyabag/commit/cb8636f23fb3d8788952beb48b0b40faa9d48108).

## 2026-12-20 — COYABAG, halaman bio aktif

**CONFIRMED / PRODUCTION_ACTIVATED.** Rute bio dan pengalihan dari URL dengan garis miring akhir telah diverifikasi. Katalog dan checkout tetap tersedia setelah penerbitan. [Halaman bio](https://www.coyabag.com/bio) · [Source 73914c4](https://github.com/notyourgas/coyabag/commit/73914c49aa5674dcd68f1edf6df991b6520bebcb).

## 2026-12-20 — COYABAG, QRIS di layar pembayaran

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** SagaDev mengembalikan URL gambar QR terpisah dari URL halaman bayar. Checkout memvalidasi gambar dan menyimpannya bersama sesi pembayaran. [Coya Bag](https://github.com/notyourgas/coyabag/commit/0a5c02207da38d23963b1569656a43245dd30b74) · [Saga Platform](https://github.com/notyourgas/sagabook/commit/aae5ba49eac0dc027458d6a56b5e1da6e20d369d).

## 2026-12-20 — COYABAG, rilis aktif dan checkout dipulihkan

**CONFIRMED / PRODUCTION_ACTIVATED.** Readiness produksi kembali lulus 45 dari 45 setelah pencatatan hasil uji pemulihan. Verifikasi storefront dan admin lulus. Pilot fisik belum dijalankan. [Source a9e0564](https://github.com/notyourgas/coyabag/commit/a9e05647d06c612c0c4b6556c84399ea0a6cb5e1) · [CI](https://github.com/notyourgas/coyabag/actions/runs/49269961877).

## 2026-12-14 — COYABAG, persiapan rilis

**CONFIRMED / PREPARED / NOT_ACTIVATED.** Pemeriksaan artefak, cadangan terenkripsi dan pemulihan terisolasi lulus. Tidak ada migrasi atau pengalihan trafik. [Kandidat a9e0564](https://github.com/notyourgas/coyabag/commit/a9e05647d06c612c0c4b6556c84399ea0a6cb5e1) menunggu UAT dan persetujuan rilis agar checkout tetap tersedia. [CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49269961877). Versi aktif tetap bf515ee.

## 2026-12-14 — COYABAG, keranjang dan checkout tahap 5

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** Ringkasan mengikuti nilai pesanan dari server. Uji sintetis mencakup pemulihan formulir, QR gagal atau kedaluwarsa, callback berulang, pelepasan stok, pembuatan resi J&T berulang dan pemantauan kiriman. Pilot fisik belum dijalankan. [Kandidat a9e0564](https://github.com/notyourgas/coyabag/commit/a9e05647d06c612c0c4b6556c84399ea0a6cb5e1). [CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49269961877). Produksi belum berubah. Langkah berikutnya adalah verifikasi di perangkat fisik dan pilot setelah rilis.

## 2026-12-14 — COYABAG, Lookbook, bantuan dan Mini Store tahap 4

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** Validasi mencakup 342 tes, lima rangkaian browser tahap 4, dan tampilan lokal dengan data katalog publik pada empat lebar layar. Klik kanal hanya dicatat saat ada persetujuan analitik dengan nama kanal dan lokasi klik. Simulasi browser dalam aplikasi belum membuktikan hasil di perangkat fisik. [Kandidat ea1ab66](https://github.com/notyourgas/coyabag/commit/ea1ab667b4a5426eadd30fc617495cf7109be0eb). [CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49262598174). Produksi belum berubah. Langkah berikutnya adalah uji penerimaan di ponsel.

## 2026-12-14 — COYABAG, etalase dan pilihan warna tahap 3

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** Sebanyak 338 tes storefront dan sembilan rangkaian Chrome lulus lokal. Skenario editorial pada lebar 320, 390, 768 dan 1440 piksel memakai stok serta harga simulasi. Pengujian mencakup filter, kembali ke katalog, diskon, batas stok, jumlah dan ID varian dalam keranjang. [Kandidat d626858](https://github.com/notyourgas/coyabag/commit/d626858e167ff39fa916bc2684462d7c89e2e811). [CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49240446860). Produksi belum berubah. Langkah berikutnya adalah uji penerimaan di ponsel.

## 2026-12-14 — COYABAG, editor produk ponsel tahap 2

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** Pengujian lokal mencakup 101 tes backend, 27 tes JavaScript dan tiga alur Chrome. Pemeriksaan galeri memakai 11 produk uji dengan 504 penempatan dan 372 berkas WebP berbeda. Saat browser mendeteksi putus koneksi, input dipertahankan selama tab tetap terbuka. Pengiriman ulang dilakukan manual. [Kandidat 08fb465](https://github.com/notyourgas/coyabag/commit/08fb46581b592cf0b9939cf5f79c2fa344ffcf66). [CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49220488074). Produksi belum berubah. Langkah berikutnya adalah uji penerimaan di ponsel.

## 2026-12-14 — COYABAG, perbaikan media editor tahap 1

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** Foto katalog lama menggunakan alamat etalase yang dikonfigurasi. Unggahan privat tetap dilayani lewat rute admin. Pemeriksaan membedakan berkas yang hilang dari galeri kosong. Urutan dibandingkan per kelompok warna dan galeri umum. Pengujian browser lokal memakai data uji dan 372 WebP dari repositori untuk 504 penempatan pada 11 produk. [Kandidat 5a69537](https://github.com/notyourgas/coyabag/commit/5a695371cba2a17418d41ad03a6d79eb3f58ba55). [Empat pemeriksaan CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49142109805). Produksi belum berubah. Aktivasi dan verifikasi langsung masih diperlukan.

## 2026-12-14 — COYABAG, dashboard produk aktif

**CONFIRMED / PRODUCTION_ACTIVATED.** Empat pekerjaan CI lulus. Pengujian server menghasilkan 739 tes lulus, satu dilewati dan 6.929 asersi. Pemulihan terisolasi dan salinan terenkripsi terverifikasi. Rilis tanpa migrasi mempertahankan versi 4f13f6a untuk rollback. Persetujuan mencakup regresi sintetis dan bukti versi lama untuk alur yang tidak berubah. Dua worker aktif dan halaman produk terverifikasi pada lebar 390 dan 1920 piksel. Produksi menjalankan [20261213-bf515ee](https://github.com/notyourgas/coyabag/commit/bf515eedd83820b7f9cfb1ee6560861f02d215fc). Checkout aktif dengan 45/45 pemeriksaan lulus. Uji pembayaran QR baru dan pilot pengiriman fisik J&T masih terbuka.

## 2026-12-13 — COYABAG, checkout kembali aktif

**CONFIRMED.** Rekonsiliasi pembayaran selesai dan reservasi stok dilepas. API publik mengonfirmasi `COMMERCE_ACTIVE` pada rilis `20261210-4f13f6a` dengan kesiapan 45/45. Konfigurasi host QRIS diperbarui. Uji pembayaran baru masih terbuka. Kandidat admin `bf515ee` sudah terpasang di direktori rilis terpisah, dengan 739 tes lulus, satu dilewati dan pemulihan database terverifikasi. Pemeriksaan kandidat mencapai 43/45. Aktivasi menunggu bukti UAT dan persetujuan rilis yang terikat ke kandidat.

## 2026-12-13 — COYABAG, aktivasi tertunda

**CONFIRMED.** Pemeriksaan production sebelum deploy menunjukkan checkout terblokir pada rilis aktif `20261210-4f13f6a`. Rekonsiliasi pembayaran masih terbuka. Paket `bf515ee` sudah terverifikasi di direktori staging server. Pergantian rilis belum dilakukan. Verifikasi ulang kesiapan production setelah rekonsiliasi, lalu lengkapi UAT dan persetujuan untuk rilis baru.

## 2026-12-13 — COYABAG, penutupan regresi browser produk dan varian

**CONFIRMED / LOCAL_VALIDATED / CI_VERIFIED.** Kedua tes browser produk dan varian lulus dengan data sintetis di desktop dan seluler. Empat job CI lulus pada commit yang sama. Cakupan meliputi antrean dan filter, publikasi dan pengarsipan massal, konflik revisi produk, validasi SKU, aktivasi varian, pemulihan edit, serta akun baca saja dan editor tanpa akses inventori.

Kandidat lokal `v1.0.0-rc.2026121307` lulus pemeriksaan manifest dan checksum. Perubahan mencakup dua skrip pengujian dan satu laporan. Sidik digital build dan lockfile sama dengan kandidat tahap 6 sebelumnya. UAT operator bisnis, pemeriksaan rilis aktif dan pemulihan sebelum rollout, serta pilot fisik J&T masih terbuka. Kandidat belum dideploy. [Source bf515ee](https://github.com/notyourgas/coyabag/commit/bf515eedd83820b7f9cfb1ee6560861f02d215fc). [CI kandidat](https://github.com/notyourgas/coyabag/actions/runs/49012244454).

## 2026-12-13 — COYABAG tahap 6, checkpoint awal regresi dan UAT sintetis

**CONFIRMED / CI_VERIFIED / NOT_DEPLOYED.** Empat job kandidat lulus, termasuk audit Composer di Backend QA serta 666 tes MySQL dengan 6.362 assertions. [CI commit 60938d5](https://github.com/notyourgas/coyabag/actions/runs/49010035364).

Kandidat lokal `v1.0.0-rc.2026121306` memiliki manifest dan checksum yang terverifikasi. Pemeriksaan browser tambahan untuk pesanan, pembayaran dan pengaturan integrasi lulus pada fixture. Rujukan rollback pada manifest berasal dari release production terakhir yang tercatat dan perlu verifikasi sebelum promotion.

**CONFIRMED / LOCAL_VALIDATED.** Atas instruksi Andreas, regresi tahap 6 memverifikasi alur katalog hingga foto warna tampil di API storefront lokal, konflik dan ledger stok, persetujuan, opname serta pelepasan karantina. Checkout dan fulfillment diuji dengan fixture sintetis. Aksi edit tetap tersedia saat stok habis, sedangkan tautan inventori mengikuti izin dan SKU yang habis. Pembaruan Composer terfokus membersihkan audit lokal.

Dua skrip browser lama untuk produk dan varian masih menunggu kontrol sebelum redesign. Suite fitur dan alur lintas layar memberikan cakupan tambahan. UAT operator bisnis, verifikasi release aktif dan recovery sebelum rollout, serta pilot fisik J&T masih terbuka. Status kandidat belum dideploy.

[Source 60938d5](https://github.com/notyourgas/coyabag/commit/60938d5dd794b51c54e8a3fc61f98fca8881c80f) pada branch `codex/coyabag-admin-regression-20261213`. [Laporan tahap 6](https://github.com/notyourgas/coyabag/blob/60938d5dd794b51c54e8a3fc61f98fca8881c80f/docs/admin-regression-stage6-20261213/README.md).


## 2026-12-13 - COYABAG tahap 5: publikasi, stok dan persetujuan

**CONFIRMED — CI_RELEASE_BLOCKED.** [CI exact 4a76cd8](https://github.com/notyourgas/coyabag/actions/runs/49008461189) selesai: Frontend QA, Cart Browser QA dan MySQL lulus; MySQL 665 tests / 6.350 assertions. Backend QA berhenti pada audit dependency di lockfile existing sebelum build/Node/suite SQLite. Lockfile tidak diubah dan gate tidak diabaikan; seluruh CI belum hijau dan kandidat belum siap rilis.

**CONFIRMED — IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED.** Andreas meminta tahap5 dan melanjutkan pengerjaan. Review publish memuat ulang checklist/warning, revision/context dan perbandingan data kerja tersimpan dengan snapshot publik terakhir; produk arsip dibedakan dari snapshot yang sedang tayang. Cover retired diabaikan pada data kerja, staging memakai URL privat dengan identitas record terjaga; harga/berat efektif varian diperlihatkan tanpa menganggap stok snapshot sebagai saldo live. Publisher individual dan bulk existing tetap dipakai: active individual, bulk draft/arsip eligible, max25 satu transaksi/all-or-none.

Dialog stok bersama tersedia dari matriks varian, kelompok media warna dan Inventory/alert, membaca saldo no-store serta policy server terbaru. Quantity adalah delta, bukan set saldo akhir; reason sesuai arah, unit bulat, catatan5–240 dan ambang approval tetap mengikuti server. Endpoint existing menambah receipt applied200/pending202 dengan redirect lama; hasil ditentukan server, bukan threshold client. Handler JSON scoped mempertahankan validation422 untuk adjustment/snapshot. Key/revisi dibekukan; submit/close ditahan saat request. Stale mempertahankan input, memperlihatkan saldo terbaru dan membutuhkan adopsi eksplisit sebelum operasi baru; hasil transport tidak pasti tidak di-retry atau direkey otomatis.

Antrean approval memperlihatkan impact stok scoped dan konflik revisi, tanpa raw payload/key operasi. Note/ack, busy/error dan maker-checker/recent-auth/expiry/ledger guard tetap. Pending belum mengubah saldo. Shell Inventory/approval konsisten; ledger, reversal, retur, opname, import/export dan karantina tetap workflow masing-masing.

Build, 27 tes Node dan 87 tes fitur/951 assertions lulus. Browser sintetis desktop1440/mobile360 mencakup validasi/fokus, adjustment kecil, konflik dua tab/input tetap/adopsi eksplisit, pending tanpa saldo berubah, pemohon tanpa keputusan, checker berbeda approve lalu ledger/saldo, konteks varian/media/Inventory dan publish arsip ke tayang. Reservasi/karantina tetap; request konflik tidak menambah movement. URL cover staging dan pemanggilan form approval diperbaiki setelah ditemukan browser, kemudian alur terkait diulang. Console aplikasi akhir tidak mendapat error baru, viewport direset dan tab/server uji ditutup. Header antrean360px tahap4 diverifikasi ulang tidak terpecah per karakter.

Tidak ada deploy, perubahan data production, pricing bisnis, route/schema/permission atau aktivasi J&T/payment. Lockfile tetap; BUSINESS_READY tidak dinaikkan dan production tidak diperiksa ulang. Tahap6 regression/UAT, dependency remediation, checkout/operator production dan pilot fisik J&T tetap terbuka. Browser belum menguji seluruh role/back/history/keyboard perangkat, double click fisik, timeout jaringan, mutasi retur/opname/karantina atau full a11y. Ini implementasi lokal dengan batas uji, bukan full regression/siap rilis.

Source [`4a76cd83b6cfcaeaa500f04e27abbcf0f917d423`](https://github.com/notyourgas/coyabag/commit/4a76cd83b6cfcaeaa500f04e27abbcf0f917d423), branch `codex/coyabag-admin-publication-inventory-20261212`, pushed. Baseline tahap4 `b2a1f0e496e8923019a0b8e169139a9264f657a8`; laporan `docs/admin-publication-inventory-stage5-20261213/README.md`.


## 2026-12-12 - COYABAG tahap 4: varian dan media

**CONFIRMED — CI_RELEASE_BLOCKED.** [CI exact b2a1f0e](https://github.com/notyourgas/coyabag/actions/runs/48978231120) selesai: Frontend QA, Cart Browser QA dan MySQL lulus; MySQL 659 tests / 6.251 assertions. Backend QA berhenti pada audit dependency Composer existing sebelum build/Node/suite SQLite. Lockfile tidak berubah, gate tidak diabaikan; seluruh CI belum hijau dan kandidat belum siap rilis.

**CONFIRMED — IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED.** Andreas meminta kelanjutan tahap4. Matriks/drawer varian menampilkan harga/berat efektif, nullable override serta saldo fisik/reservasi/karantina/tersedia. Varian baru tetap nonaktif/stok0; status mengikuti eligibility server. Media dikelompokkan per ID warna/galeri dengan ALT, penempatan, cover dan urutan. Antrean multiple-file tetap satu file/request berurutan; JSON201 mengakui penyimpanan serta status pemrosesan secara terpisah. Policy MIME/byte dari server. Hasil jaringan tidak pasti menjeda antrean tanpa auto-retry; ObjectURL dibersihkan. Replacement menjaga warna/urutan dan file snapshot aktif; reorder mengirim full set ID/revisi atomic dalam kelompok. Badge cover memakai sequence penuh meskipun filter parsial.

Drawer mempertahankan revisi asal dan input validasi/konflik, memfokuskan field error dan meminta keputusan sebelum membuang input. Tidak ada bulk write varian, Save All, edit ledger atau perluasan permission. Route/schema tetap; endpoint upload existing menambah receipt JSON dengan redirect fallback. Filter/konteks katalog dipertahankan setelah write.

Build, 23 tes Node dan 69 tes fitur/833 assertions lulus. Browser sintetis memverifikasi clearing override/saldo tetap, SKU duplikat/fokus, varian baru nonaktif0, ALT kosong, dua upload dengan penempatan berbeda, replacement snapshot, metadata/reorder dan stale rejection dengan input tetap. Desktop1440, varian390 dan media360 diperiksa tanpa overflow horizontal pada state yang dibaca. Kontrol browser berhenti karena URL jendela tidak dapat dipastikan; pembatalan dialog native, console akhir dan visual ulang koreksi header antrean belum terverifikasi. Drag fisik, browser read-only persona, native history/keyboard perangkat dan audit a11y penuh belum diuji.

Production tidak dideploy/diperiksa ulang; tidak ada perubahan data bisnis, pricing produk, aktivasi J&T/payment atau BUSINESS_READY. Lockfile tidak diubah. Tahap5 publikasi/inventori, dependency remediation, regression checkout/operator dan pilot fisik J&T tetap terbuka; local PASS bukan full UAT/siap rilis.

Source [`b2a1f0e496e8923019a0b8e169139a9264f657a8`](https://github.com/notyourgas/coyabag/commit/b2a1f0e496e8923019a0b8e169139a9264f657a8), branch `codex/coyabag-admin-variants-media-20261212`, pushed. Baseline tahap3 `fa369d31ab457287c86c4e36658829a1c6dccfda`; laporan `docs/admin-variants-media-stage4-20261212/README.md`.


## 2026-12-12 - COYABAG tahap 3: editor, penyimpanan dan konflik revisi

**CONFIRMED — CI_RELEASE_BLOCKED.** [CI exact fa369d3](https://github.com/notyourgas/coyabag/actions/runs/48973169149) selesai: Frontend QA, Cart Browser QA dan MySQL lulus; MySQL 655 tests / 6.204 assertions. Backend QA berhenti pada audit dependency Composer existing sebelum build/suite SQLite. Lockfile tidak diubah; gate tidak diabaikan. Keseluruhan CI belum hijau dan kandidat belum siap rilis.

**CONFIRMED — IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED.** Andreas meminta melanjutkan tahap3 editor/penyimpanan. Form kini memakai fondasi komponen untuk informasi dasar, harga, detail/spesifikasi, pengiriman, SEO dan varian awal. Badge tersedia; kategori/koleksi memakai saran string distinct bounded100 tanpa taxonomy baru. Fits/scenes mempertahankan teks berkoma selama mengetik dan diproses saat submit tanpa silent truncation. Slug produk tersimpan tetap ketika nama diedit.

Dirty/saving/saved/conflict ditampilkan dengan bilah simpan responsive. Editor mempertahankan baseline revision/context sendiri; partial props baru tidak menimpa input dirty atau menaikkan expected revision diam-diam. Validasi menghubungkan error/fokus ke field; konflik menampilkan perbandingan snapshot no-store dan memerlukan keputusan eksplisit sebelum membuang input. Navigasi aplikasi memberi pilihan tetap mengedit/keluar; native reload/close memakai beforeunload. Simpan hanya mengonfirmasi informasi produk, bukan universal Save All varian/media.

Review publikasi/pengarsipan memuat ulang product/checklist dan membekukan revisi/context untuk konfirmasi. Incomplete publish disabled, error tidak auto-retry. Preview tersimpan memakai layout/navigasi sama; create redirect dan tautan editor mempertahankan konteks katalog. Save active tidak mengubah snapshot publik, varian atau stok; write/revision/permission existing dipertahankan. Anchor readiness mengikuti bagian baru.

Build, 15 tes Node dan 42 tes fitur/462 assertions lulus. Browser sintetis mencakup edit/save, invalid input/focus, comma list, slug, dirty leave/stay, stale comparison/reload, publish current, incomplete block, create/return context serta desktop1440/mobile360/390. Uji konflik awal yang terkena rebuild manifest tidak dihitung PASS dan diulang pada build tetap; perlindungan input melintasi pergantian release belum divalidasi. Virtual keyboard fisik/native history menyeluruh dan full a11y audit belum diuji.

Production tidak dideploy atau diperiksa ulang. Tidak ada schema/route/permission, provider J&T atau payment flag baru; semua mutasi browser hanya DB disposable tanpa pesanan/pembayaran/vendor. Lockfile dan dependency blocker sebelumnya tetap. Tahap3 selesai pada scope di atas; tahap4 varian/media, tahap5 publikasi/inventori menyeluruh serta UAT checkout/operator/pilot fisik J&T masih terbuka; BUSINESS_READY tidak dinaikkan.

Saran kategori/koleksi berasal existing strings, maksimal100 per field; tidak membatasi pilihan ke master baru. Existing product save tidak mengirim variants. Create tetap membuat varian awal stok0 dan status draf. Snapshot revision endpoint tetap permission products.manage, no-store dan tanpa mutation context; publikasi mengambil context dari refresh editor terotorisasi.

Source [`fa369d31ab457287c86c4e36658829a1c6dccfda`](https://github.com/notyourgas/coyabag/commit/fa369d31ab457287c86c4e36658829a1c6dccfda), branch `codex/coyabag-admin-editor-20261212`, pushed. Baseline tahap2 `d6b3317b11c7231f16bd9fd864982f857e0cf4db`. Laporan `docs/admin-editor-stage3-20261212/README.md`.

## 2026-12-11 - COYABAG tahap 2: katalog, preview varian dan selection massal

**CONFIRMED — CI_RELEASE_BLOCKED.** [CI exact d6b3317](https://github.com/notyourgas/coyabag/actions/runs/48830582962) selesai: Frontend QA, Cart Browser QA dan MySQL lulus; MySQL 651 tests / 6.172 assertions. Backend QA berhenti pada audit dependency Composer existing sebelum build/suite SQLite. Gate tidak diabaikan; seluruh CI belum hijau dan kandidat belum siap rilis. Detail dependency tidak dimuat di knowledge publik.

**CONFIRMED — IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED.** Andreas meminta tahap 2 daftar produk, ekspansi varian, filter dan selection massal. Katalog kini memakai tabel parent/preview desktop dan kartu mobile dengan satu sumber props server. Preview maksimal enam varian per parent memperlihatkan SKU, status, harga/berat efektif dan saldo fisik/reservasi/karantina/tersedia; sisa varian melalui tautan existing. Search nama/slug/SKU, antrean status/perlu-tindakan, empat sort existing dan paginasi15 tetap terikat URL. Konteks filter/page/ekspansi kembali dari header editor/varian; navigasi lama di isi form belum seluruhnya dimigrasi.

Selection mengikuti aksi terpilih dan eligibility server, terbatas item eligible terlihat pada halaman aktif, native indeterminate dan maksimum25 menurut kontrak. Filter/page/aksi berubah membersihkan pilihan dengan feedback. Dialog membekukan revision/context yang ditinjau; satu POST memakai transaksi bulk existing. Stale/error mempertahankan pilihan, fokus error di dialog dan wajib review ulang, tanpa retry otomatis atau partial success client. View-only tidak memperoleh selection/CTA write/context mutasi; error katalog menampilkan hitungan tidak tersedia.

Build, 10 tes Node serta 18 tes fitur/286 assertions lulus. Smoke browser desktop,360/390/1024px mencakup search/select-all/indeterminate, pagination reset, expand6/8, return context, no-results, stale rejection lalu review ulang dan publish/archive pada database sintetis. Dataset77 produk/616 varian memverifikasi service query<=8 dan payload read-model page15/90preview<100KB. Service katalog masih membaca seluruh katalog untuk summary/readiness sebelum paginasi; DTO baru page-bound dan tanpa N+1, bukan klaim arsitektur SQL page-only.

Tidak ada deploy, migration, perubahan endpoint/permission server, kode write bulk, provider J&T atau payment flag. Production tidak diverifikasi ulang dan BUSINESS_READY tidak dinaikkan. Tahap2 selesai terbatas scope di atas; tahap3–5, full UAT checkout/operator dan pilot fisik tetap terbuka. Dependency release blocker tahap1 belum diremediasi; lockfile tetap.

Perubahan read server hanya variantPreview sesudah pagination, memakai relasi eager existing. Tidak ada endpoint preview JSON baru. Return context menerima hanya path katalog dan parameter allowlist. Mutasi publish/archive tetap bergantung role, revision, publication context dan readiness server. S01/dashboard baru tidak diimplementasikan; S16 memakai jalur attention existing.

Source [`d6b3317b11c7231f16bd9fd864982f857e0cf4db`](https://github.com/notyourgas/coyabag/commit/d6b3317b11c7231f16bd9fd864982f857e0cf4db), branch `codex/coyabag-admin-catalog-20261211`, pushed. Laporan pada `docs/admin-catalog-stage2-20261211/README.md`; baseline tahap0–1 `e679a73cfc643b00193ed8df65a7e2bc7921c332`.

## 2026-12-11 - COYABAG tahap 0–1: acuan terkoreksi dan fondasi admin

**CONFIRMED — CI_RELEASE_BLOCKED.** CI exact code `5e21b14c11f6190024789e4e18870f5ca604d796`: Frontend QA, Cart Browser QA dan MySQL lulus (646 tests / 6.075 assertions); Backend QA berhenti pada audit dependency Composer existing sebelum build/suite SQLite. Lockfile tidak berubah pada fondasi ini. Seluruh CI belum hijau; perlu dependency remediation dan pengujian ulang sebelum release. Laporan final source [`e679a73cfc643b00193ed8df65a7e2bc7921c332`](https://github.com/notyourgas/coyabag/commit/e679a73cfc643b00193ed8df65a7e2bc7921c332) hanya menambah hasil CI, tanpa perubahan runtime. Production tetap tidak berubah.

**CONFIRMED — IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED.** Andreas mengotorisasi tahap 0 koreksi acuan dan tahap 1 fondasi komponen/navigasi. Status terbaru ini menggantikan IMPLEMENTATION_NOT_STARTED pada catatan review sebelumnya; riwayatnya tetap disimpan. Stitch melaporkan koreksi 14 layar unik; pemeriksaan mandiri mengonfirmasi S19 all-or-none/eligibility/blocked CTA dan thumbnail Silver S06 tampil. Kontrak dan fixture demo dibekukan. Komponen button, badge, panel, field, feedback, data state, tabel dan dialog tersedia pada UI Kit internal existing. Skin katalog dengan header gelap/sidebar putih dan navigasi editor desktop/mobile termasuk Pengiriman diterapkan pada Form/Variants/Media; menu global berizin tetap tersedia. Font lokal dibundel dengan preload yang valid.

Build admin, 5 tes navigasi, 13 tes fitur (189 assertions), pemeriksaan browser desktop/360/390/1024 px, Escape/focus return dan persistensi sidebar lulus pada lingkungan disposable sintetis. Ini bukan full regression atau audit seluruh interaksi desain. Endpoint/schema/permission server tidak berubah. Production tidak dideploy atau diverifikasi ulang; tidak ada mutasi data bisnis, provider J&T atau payment flag. BUSINESS_READY tidak dinaikkan; UAT checkout/operator dan pilot fisik tetap terbuka. Tahap 2 katalog/selection, tahap 3 editor, tahap 4 varian/media dan tahap 5 publikasi/inventori belum selesai. Advisory build tooling existing memerlukan follow-up dependency sebelum rilis; detail kerentanan tidak dimuat publik.

Source [`5e21b14c11f6190024789e4e18870f5ca604d796`](https://github.com/notyourgas/coyabag/commit/5e21b14c11f6190024789e4e18870f5ca604d796), branch `codex/coyabag-admin-foundation-20261211` (pushed); baseline aplikasi `4f13f6af60a547eb60e8db273e15c10dd9fb7657`. Laporan dan kontrak berada di `docs/admin-foundation-stage01-20261211/`. UIKit tetap memerlukan settings.manage; contoh tidak melakukan mutasi server. Tabel/form operasional baru dibungkus fondasi, belum seluruh desain baru diterapkan.

## 2026-12-11 - Hasil Stitch COYABAG direview dan strategi implementasi disiapkan

**CONFIRMED.** Andreas menyatakan hasil desain sudah dibuat di Stitch dan meminta review serta strategi implementasi. Project COYABAG beserta rangkaian 27 layar hasil generate ditemukan; sampel katalog, editor, varian, media, publikasi, inventori, batch dan mobile diperiksa, serta ekspor source S02 dianalisis. Temuan mencakup narasi batch berurutan yang bertentangan dengan transaksi atomik existing, produk tayang yang tidak eligible untuk batch publish, select-all di luar hasil filter, serta karantina dan approval inventori yang perlu dipertahankan. Ini temuan desain/prototype, bukan bug production baru yang telah dieksekusi. **PROPOSAL.** Strategi mem-port desain ke Laravel/Inertia/React existing melalui tujuh tahap, 24 pekerjaan dan pemetaan28 ID ke komponen/state; S03 menjadi state ekspansi S02. Prioritas koreksi perilaku diikuti fondasi komponen/katalog, editor, varian/media, publikasi/inventori, QA/UAT dan rencana rilis. Provenance strategi [`9fd89ac92e94848f8f06a402c3d1d73755769620`](https://github.com/notyourgas/coyabag/tree/9fd89ac92e94848f8f06a402c3d1d73755769620/docs/admin-stitch-implementation-strategy-20261211), branch `codex/coyabag-stitch-implementation-strategy-20261211`; kontrak aplikasi dibaca pada `4f13f6af60a547eb60e8db273e15c10dd9fb7657`. Status DESIGN_REVIEWED_WITH_FINDINGS / IMPLEMENTATION_NOT_STARTED. Tidak ada edit/generation Stitch baru, implementasi aplikasi, deploy, perubahan data bisnis atau aktivasi provider pada review ini. Tidak mengklaim seluruh layar lolos QA, source27 layar tersedia, atau runtime diverifikasi ulang. UAT checkout/operator serta pilot fisik J&T tetap terbuka; BUSINESS_READY tidak dinaikkan. Aturan source yang diperjelas: batch publish hanya draf/arsip siap dengan revision/context; perubahan produk active memakai publikasi individual; inventori available mengurangi reserved dan quarantined; adjustment besar dapat menghasilkan pending approval tanpa saldo langsung berubah. Retur/opname tidak menjadi set stok bebas. OPEN: koreksi kontrak pada slice terkait, review visual client bila diperlukan, lalu implementation branch dan pengujian terikat kandidat saat pekerjaan implementasi diminta.

## 2026-12-11 - Brief redesign admin produk COYABAG untuk Stitch

**CONFIRMED.** Andreas meminta paket redesign area admin untuk pengelolaan produk berdasarkan video Seller Center yang diberikan client. Fokus pekerjaan beralih ke persiapan desain; uji checkout sampai fulfillment belum dilanjutkan. **PROPOSAL.** Paket menyusun 28 spesifikasi layar dan prompt desktop/mobile, design system, kontrak 40 field, pemetaan 25 kemampuan, 76 kriteria review, alur prototype dan board lokal. Pola tabel produk, ekspansi varian serta editor dengan navigasi bagian diadaptasi dari referensi. Stok tetap melalui transaksi inventori; penyimpanan data kerja dan publikasi katalog dibedakan.

Paket source [`f2e13747eb9a2010f06fdfa4728aa8e783f13888`](https://github.com/notyourgas/coyabag/tree/f2e13747eb9a2010f06fdfa4728aa8e783f13888/docs/admin-products-stitch-20261211), branch `codex/coyabag-admin-stitch-redesign-20261211`, berbasis kontrak aplikasi `4f13f6af60a547eb60e8db273e15c10dd9fb7657`. Status dokumen DESIGN_HANDOFF_READY; IMPLEMENTATION_NOT_STARTED. Belum ada project atau layar yang digenerate di Stitch. Tidak ada deploy, perubahan runtime, inventori, pesanan, pembayaran atau konfigurasi J&T pada pekerjaan ini. Status production terakhir tercatat tetap terpisah dari proposal desain; BUSINESS_READY tidak dinaikkan.

OPEN: review client atas S02 katalog, S06 editor dan S08 matriks varian; kemudian generation bertahap di Stitch dan implementasi sesuai gap backend. UAT checkout/operator serta pilot fisik J&T tetap terbuka. Paket hanya menempatkan pesanan/pengiriman dan modul admin lainnya pada peta navigasi; redesign mendalam saat ini berfokus pada pengelolaan produk. Fitur duplikasi, impor massal, variasi multi-atribut, rich text dan perubahan harga varian batch atomik belum menjadi fitur aktif. Video mentah, frame merchant, statistik akun dan identifier privat tidak disalin ke knowledge publik.

## 2026-12-10 - Tracking resi uji J&T production mengonfirmasi pembatalan

**CONFIRMED / PRODUCTION_TRACKING_CREATED_CANCELLED_VERIFIED / PRODUCTION_ACTIVATED; BUSINESS_READY=false.** Pemeriksaan ulang pukul 18.08 WIB terhadap AWB sintetis yang sama kini menerima riwayat tracking production. Dua event terbaca: resi dibuat pukul 17.41.06 WIB dan pengiriman dibatalkan di J&T pukul 17.41.07 WIB. Dengan demikian pembatalan terkonfirmasi melalui respons cancel API sebelumnya serta riwayat tracking vendor. Satu request tracking dikirim; tidak ada create/cancel ulang, pickup atau mutasi data bisnis. Runtime tetap `20261210-4f13f6a`, source `4f13f6af60a547eb60e8db273e15c10dd9fb7657`. Bukti ini terbatas pada event created/cancelled untuk kiriman API uji prepaid/dropoff; pilot paket fisik, alur operator end-to-end, tracking perjalanan/delivery dan kasus 8/12 tetap terbuka. Waktu pemeriksaan tidak dipakai sebagai ukuran pasti keterlambatan propagasi tracking.

Pemeriksaan memakai JntTrackingClient runtime live dengan AWB dari journal terenkripsi pengujian sebelumnya. HTTP 200, AWB cocok dan response mapper menerima kedua event; event pembatalan dikenali dari pesan normalisasi Pengiriman dibatalkan di J&T. Status internal exception merupakan kategori normalisasi event pembatalan pada adapter, bukan bukti request tracking gagal. Nomor resi, referensi, kontak, credential dan raw response tetap restricted.

## 2026-12-10 - Uji create dan cancel J&T production berhasil

**CONFIRMED / PRODUCTION_CREATE_CANCEL_VERIFIED / PRODUCTION_ACTIVATED; BUSINESS_READY=false.** Atas instruksi Andreas, adapter live COYABAG membuat satu kiriman API sintetis di J&T production dan langsung membatalkannya sebelum dropoff. Create mengembalikan HTTP 200, status Sukses serta AWB; cancel mengembalikan HTTP 200 dan Sukses untuk referensi order yang sama. Hanya satu request create dan satu cancel dikirim. Origin dan tujuan menggunakan gudang COYABAG sendiri di Kartoharjo–Kota Madiun, prepaid EZ/dropoff tanpa COD/asuransi. Payload memakai model transient di memori dan factory/client aplikasi yang sedang aktif; tidak membuat pesanan belanja customer atau row shipment operasional pada database COYABAG, tidak mengubah inventory/pembayaran dan tidak meminta pickup. Tracking AWB uji belum tersedia saat diperiksa sebelum maupun sesudah cancel; kelulusan pembatalan berasal dari respons cancel vendor yang cocok, bukan riwayat tracking. Runtime tetap release `20261210-4f13f6a`, source `4f13f6af60a547eb60e8db273e15c10dd9fb7657`; health, dua worker dan readiness 45/45 tetap lulus. Pilot paket fisik, tracking AWB nyata yang tersedia, alur operator end-to-end serta kasus 8/12 masih terbuka.

Pengujian memakai `JntDeliveryPayloadFactory`, `JntDeliveryClient` dan credential AdminSettings live terenkripsi. Pengirim memakai data gudang existing; penerima diberi label API TEST dengan alamat/kontak gudang yang sama. Journal terenkripsi ditulis sebelum request create; replay create ditolak setelah attempt pertama dan cancel menargetkan referensi yang sama. Middleware membatasi endpoint resmi, satu create, satu cancel dan tracking hanya untuk AWB uji ini; query SQL mutation diblokir pada proses probe. Verifikasi terpisah memeriksa business-level Sukses, AWB dan kecocokan referensi create/cancel. Identifier, kontak, credential dan raw response tetap restricted. Ini menguji kontrak API production, bukan transaksi customer atau bukti admin fulfillment/packing/pengantaran fisik.

## 2026-12-10 - COYABAG mengaktifkan J&T production dari Kartoharjo Madiun

**CONFIRMED / CI_VERIFIED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / COMMERCE_ACTIVE; BUSINESS_READY=false.** Storefront, API dan admin kini memakai immutable release `20261210-4f13f6a`, source `4f13f6af60a547eb60e8db273e15c10dd9fb7657` pada branch `codex/coyabag-jnt-account-contract`. J&T EZ menjadi sumber ongkir checkout serta provider order/tracking; delapan field credential tersimpan terenkripsi pada AdminSettings live. Sebanyak 7.285 area resmi versi `mapped-20261123` aktif, mencakup 38 provinsi dan 514 kota/kabupaten. Andreas memilih gudang live Kartoharjo–Kota Madiun untuk production, menggantikan origin Taman khusus pengujian; kode origin `MDN / MDN001`, origin tarif `MADIUN`. Scope tetap prepaid tanpa COD/asuransi, dengan dropoff. Pencarian tujuan bertanda tangan dan dua cek ongkir melalui API publik berhasil memakai J&T; tracking negatif menolak referensi sintetis tidak valid. Tidak ada order, AWB, create/cancel shipment production atau pembayaran nyata dibuat saat verifikasi. Readiness software 45/45 dan checkout aktif; uji paket fisik, create/cancel production dan tracking paket nyata masih pending. Rollback dipertahankan pada release `20260917-a386c42`, source `a386c427090fe882d884a1da495249613061196b`.

CI exact source lulus empat job: Backend QA, Frontend QA, Cart Browser QA dan MySQL 8 Integration ([run](https://github.com/notyourgas/coyabag/actions/runs/48275776789)). Verifikasi native Linux/PHP 8.5 lulus 719 tes, satu expected skip, 6.641 assertion; driver SQLite hanya dimuat untuk proses CLI pengujian dan tidak diaktifkan pada PHP-FPM. Paket source/storefront/admin dan 2.496 file source/aset diverifikasi. Backup database/runtime terenkripsi memiliki salinan offsite dengan checksum sama; database dipulihkan ke MySQL 8.4 terisolasi, row count kritis cocok, satu migration additive dan impor area berhasil. Migration membuat tabel mapping baru; snapshot shipment/order lama tetap memakai provider asalnya.

Percobaan cutover awal memicu kegagalan worker/HTTP akibat izin cache yang dibentuk proses root. Pointer dan setting provider dikembalikan ke rilis lama, izin cache diperbaiki dan health pulih sebelum mencoba kandidat yang sama. Runner kini mengoptimalkan cache sebagai user aplikasi; cutover akhir, dua worker, scheduler, payment readiness, source/manifest dan public smoke terverifikasi. Ini adalah pemeriksaan baseline sesuai delta, bukan audit keamanan mendalam.

Acceptance software memakai regression exact candidate, bukti sandbox vendor, probe production read-only serta evidence domain yang tidak berubah dari release sebelumnya. Kelulusan software tidak mengklaim serah-terima/delivery fisik. Kasus perubahan berat dan cancel setelah pickup tetap ditunda sesuai arahan Andreas. Langkah operasional berikutnya: pilot satu paket prepaid yang memang akan dikirim, verifikasi AWB, dropoff dan tracking. Kode pos lima digit tetap diisi pelanggan karena mapping resmi tidak memuat kode pos. Harga merchant, credential, raw response dan identifier privat tidak dipublikasikan.

## 2026-12-09 - COYABAG memverifikasi akses production J&T

**CONFIRMED / PRODUCTION_ACCESS_VERIFIED_READ_ONLY / LOCAL_VALIDATED / CI_VERIFIED / IMPLEMENTED_NOT_DEPLOYED.** J&T menyatakan pengisian test case sesuai dan membuka akses production pada 9 Desember. Menu Production Credentials serta endpoint resmi diverifikasi pada portal terautentikasi. Delapan nilai credential disimpan sebagai hidden fields di item Bitwarden tersendiri dan lolos readback. Adapter COYABAG menerima dua tarif production dari Madiun dan penolakan satu referensi tracking sintetis tidak valid. Tidak ada create/cancel production atau pembacaan AWB customer nyata. Source `4f13f6af60a547eb60e8db273e15c10dd9fb7657`, branch `codex/coyabag-jnt-account-contract`, memisahkan base URL cancel dari order dan memperbarui empat paket backend. Audit dependensi turun dari 28 advisori menjadi nol; 719 tes backend lulus, satu dilewati, dengan 6.641 assertion. Storefront/backend live tetap release `20260917-a386c42`; provider J&T aplikasi belum diaktifkan.

Endpoint cancel production memakai host berbeda dari create order, sementara account/API key/signing key sama pada pemeriksaan portal. Kandidat menambahkan cancel base URL opsional, fallback ke order base URL untuk konfigurasi lama, serta pemeriksaan allowlist/readiness pada host cancel. Tes regresi memverifikasi penggunaan host cancel terpisah dan penolakan host yang tidak diizinkan. Empat pembaruan dependency tetap mengikuti constraint langsung yang sudah ada; composer.json tidak berubah.

Tiga request read-only dikirim melalui adapter kandidat dengan secret dari AdminSettings terenkripsi pada SQLite in-memory: dua tarif EZ production dan satu tracking dengan referensi sintetis yang ditolak sebagai invalid AWB. Order/cancel hanya diperiksa kelengkapan konfigurasi dan endpointnya. Profil non-secret, kode origin Madiun dan pemetaan field secret sudah disiapkan; tidak ada secret pada Git, laporan, file sementara atau env persisten. Harga merchant spesifik dan identifier vault tetap privat.

Formulir hasil sandbox sudah dikirim ke J&T dan dinyatakan sesuai. Kasus 8/12 tetap belum diuji; J&T menawarkan simulasi tambahan dengan dua AWB jika diperlukan. IP whitelist tidak diperlukan. Deployment, import mapping ke runtime live, injeksi secret ke AdminSettings live, rollout/rollback serta aktivasi provider dan acceptance operasional tetap merupakan tahap selanjutnya.

[CI kandidat](https://github.com/notyourgas/coyabag/actions/runs/48275776789) lulus Backend QA, Frontend QA, Cart Browser QA dan MySQL 8 Integration pada source yang sama.

## 2026-12-09 - COYABAG melengkapi pengujian sandbox J&T dari Madiun

**CONFIRMED / SANDBOX_VERIFIED / AWAITING_JNT_REVIEW / IMPLEMENTED_NOT_DEPLOYED.** Dua belas skenario test case J&T lulus dengan respons sandbox aktual dari origin Taman–Kota Madiun, meliputi empat tujuan order, prepaid tanpa asuransi/COD, penolakan orderid duplikat, tracking valid/tidak valid, dua cek tarif dan pembatalan. Kasus 2/4 tidak berlaku sesuai scope yang dikonfirmasi Andreas; kasus 8/12 ditunda atas instruksi Andreas dan belum dianggap lulus atau mendapat waiver J&T. Enam order sintetis dibuat dan seluruhnya dibatalkan setelah tes. Source adapter aplikasi `aa7b3f2ad1080907137346533dc0187e8409fc1f`; laporan source `0260e8575b60d005d799898533e8a737796bb9d3` pada branch `codex/coyabag-jnt-account-contract`. Dokumen hasil sudah diisi dan belum dikirim ke J&T. Akses production tetap menunggu verifikasi vendor.

Pengujian menggunakan payload factory dan adapter Laravel COYABAG terhadap Testing Credentials resmi, dengan data sintetis pada database in-memory. Origin order MDN dan origin tarif MADIUN; Gondang–Bojonegoro dan Gondang–Mojokerto memakai area berbeda dari mapping resmi. Kasus negatif lulus karena penolakan yang diharapkan; pemanggilan duplicate disengaja untuk sertifikasi dan tidak mengubah guard idempotensi operasi normal. Nilai tarif sandbox bukan konfirmasi tarif production. Client Flow System serta request/response aktual telah dicatat dengan secret/signature/authentication header disamarkan. Formulir lengkap dan raw log tidak dimasukkan ke repository publik.

J&T mengonfirmasi pada 1 Desember 2026 bahwa IP whitelist tidak diperlukan dan credential/endpoint production akan diaktifkan setelah test-case verification. Readback storefront/backend 9 Desember tetap release `20260917-a386c42`; tidak ada deploy atau aktivasi provider production pada scope ini.

Pemeriksaan CI pada laporan source gagal pada audit dependensi backend: 28 advisori pada empat paket. Frontend QA, Cart Browser QA dan MySQL 8 Integration lulus. Ini menjadi blocker kesiapan rilis tersendiri; tidak membatalkan respons sandbox aktual, dan tidak diberi label seluruh CI lulus. Source aplikasi pada commit laporan hanya berubah pada dokumentasi.

## 2026-12-01 - Mapping J&T diuji dari checkout hingga fulfillment

**CONFIRMED / LOCAL_VALIDATED / CI_VERIFIED / IMPLEMENTED_NOT_DEPLOYED.** Source `aa7b3f2ad1080907137346533dc0187e8409fc1f` pada branch `codex/coyabag-jnt-account-contract` menutup acceptance aplikasi tahap kedua. Import CLI ke database disposable berhasil dengan 7.285 area aktif, 38 provinsi, 514 kota/kabupaten dan nol baris invalid. Tes terfokus lulus 37 skenario/211 assertion; harness dengan seluruh dataset resmi lulus enam skenario/78 assertion, termasuk import CLI dan readback wilayah.

Origin uji Taman–Kota Madiun memakai kota order MDN, area MDN003 dan origin tarif MADIUN; Kabupaten Madiun tetap CAB. File resmi tidak memuat kode pos: pelanggan mengisi lima digit yang diteruskan ke payload pengiriman. Snapshot ongkir/order menyimpan versi dan kode tujuan. Fulfillment memakai snapshot itu ketika mapping aktif berganti; snapshot tidak lengkap ditolak. Order lama tanpa snapshot mapping memakai resolver existing.

Acceptance mencakup pencarian alamat, ongkir, checkout, packing, AWB dan create idempotent, dispatch, tracking delivered tanpa duplikasi/regresi, dan cancel sebelum handoff yang idempotent. Respons provider disimulasikan; pembayaran paid/confirmed berasal dari fixture test. Hasil ini tidak menggantikan bukti sandbox vendor sebelumnya atau acceptance production. Readback storefront/backend pada tanggal ini tetap release `20260917-a386c42`. Akses production J&T, impor mapping pada runtime aktif, release, UAT operator dan acceptance vendor tetap lanjutan.

[CI kandidat](https://github.com/notyourgas/coyabag/actions/runs/46470432519) lulus seluruh empat job: Backend QA, Frontend QA, Cart Browser QA dan MySQL 8 Integration. Bukti CI memakai source kandidat yang sama; dataset resmi lengkap diuji lokal.

## 2026-11-30 - COYABAG menyelesaikan pembaruan dependensi kandidat J&T

**CONFIRMED / LOCAL_VALIDATED / CI_VERIFIED / IMPLEMENTED_NOT_DEPLOYED.** Tahap pertama integrasi J&T selesai pada kandidat COYABAG. Audit Composer turun dari 47 advisori pada delapan paket menjadi nol. Sembilan paket diperbarui dan satu polyfill bawaan ditambahkan sesuai penyelesaian dependensi. Backend QA, Frontend QA, Cart Browser QA, dan MySQL 8 Integration lulus pada source yang sama. Tes lokal terfokus lulus 34 skenario dengan 175 assertion. Preview mapping tetap menghasilkan 7.285 baris valid dan nol error. Source `506fdd10a675dbfce3eeefb62e396a2c0bdf4df3` pada branch `codex/coyabag-jnt-account-contract`.

Perubahan aplikasi hanya mencakup lockfile Composer. Versi terpilih kompatibel dengan PHP 8.3 pada CI. Tahap berikutnya adalah validasi mapping melalui checkout dan fulfillment, konfirmasi akses produksi J&T, serta persiapan rilis aplikasi.

## 2026-11-25 - Mapping kecamatan J&T COYABAG lolos preview

**CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED.** Mapping cakupan resmi J&T berisi 7.299 baris untuk 38 provinsi dan 514 kabupaten/kota. Setelah 14 duplikat persis disisihkan, 7.285 baris unik lolos preview dengan nol error. Pembaca mendukung beberapa kecamatan lokal yang memakai satu kode area J&T dan mapping tingkat kecamatan dengan kode pos dari alamat pelanggan. Tes terfokus lulus 18 skenario dan 67 assertion. Source `f4086b338462990bbea368472dad65273f7f7242` pada branch `codex/coyabag-jnt-account-contract`. CI kandidat menemukan temuan pada audit dependensi backend. Penyelesaian temuan audit masih menjadi blocker rilis.

Mapping resmi mencakup kode kota dan kecamatan untuk tarif serta pembuatan resi. Lookup mendahulukan mapping per kode pos jika tersedia, lalu mapping kecamatan. File sumber tidak memiliki kolom kode pos. Aktivasi runtime dan acceptance produksi masih perlu diperiksa tersendiri.

## 2026-11-17 - COYABAG memverifikasi empat API J&T di sandbox

**CONFIRMED / SANDBOX_VERIFIED / IMPLEMENTED_NOT_DEPLOYED.** J&T mengonfirmasi cek ongkir EZ, pembuatan resi, tracking, dan pembatalan kiriman sintetis dari server COYABAG. Aktivasi produksi menunggu akses produksi dari J&T, mapping gudang Madiun dan kecamatan, serta uji alur checkout dan fulfillment.

Source `160e98dfb396bc8ff5e58ea69ce531dfd753835d` pada branch `codex/coyabag-jnt-account-contract`. Laravel lulus 714 tes dengan satu tes dilewati. Tarif dihitung dari mapping aktif. Pembuatan resi memerlukan paket siap kirim. Pembatalan memerlukan hasil sukses pada order yang sama, dan tracking membedakan paket yang diterima J&T dari paket yang diterima pelanggan. Uji vendor memakai data sintetis dan tujuan referensi sandbox.

## 2026-10-18 - Kontrak COYABAG aktif; penutupan recovery lokal OPEN

`CONFIRMED / PRODUCTION_DEPLOYED / RUNTIME_VERIFIED / RECOVERY_CLEANUP_OPEN`.
Platform kini memakai source `3a7ecda0606150ba9173965c0eb129d7dc9d4022`, release `20261018111126-3a7ecda`,
menggantikan `a8b1818`. Identitas produk pada respons payment dipulihkan dan
gate dependency/runner diperbaiki. Kandidat awal `084d7f9` tetap ancestor;
source final di branch `codex/coyabag-release-gates-20261018`.

Runner existing selesai exit0; 2.906 file source cocok, manifest valid,
service/HTTPS dan signed product-read boundary PASS. Schema dan111 migration,
221 aset frontend, environment/limit/callback/provider mode tetap.
SagaBook `8f9731a` dan SagaView `ba2d980` + `af6c139` tetap aktif.
CI MySQL Platform dan test-and-visual final PASS; aggregate FAIL hanya
isolated Saga AI dependency audit yang tidak dirilis pada scope ini.
Backup encrypted/offsite/checksum dan restore terikat candidate PASS,
namun dua redo log disposable lokal belum dapat dibersihkan karena
command approval review menolak penghapusan. Flag no-plaintext native receipt
belum diterima sebagai bukti final; penutupan seluruh gate tetap OPEN.
Next action: pembersihan dua file owned tersebut secara lokal dan read-back.
Tidak perlu redeploy aplikasi untuk menutup cleanup. Human UAT/provider nyata/
printer tidak diuji; tidak ada transaksi/pesan nyata, provider activation,
credential/DNS change atau koreksi data bisnis. BUSINESS_READY tidak diklaim.

[Laporan dan batas bukti](../../docs/releases/saga-platform-coyabag-contract-runtime-20261018.md).

## 2026-10-14 - Sinkronisasi source dan pemetaan repo

`CONFIRMED / SOURCE_SYNC_VERIFIED`; scope hanya backup source, ref dan dokumentasi.

| Surface | Repository/ref kanonik | Exact source | Status |
|---|---|---|---|
| storefront-and-backend-candidate | [Source](https://github.com/notyourgas/coyabag/tree/source/current) | `24e65ee4b0977c59966eab9bc5ffc64c3e3cce8a` | `SOURCE_PUSHED` |
| credentialed-public-trust-candidate | [Source](https://github.com/notyourgas/coyabag/tree/source/credentialed-public-trust) | `983bdbeedc821189ae420b1695aa14e67f6a40bd` | `SOURCE_PUSHED` |

Source kandidat J&T `24e65ee` serta kandidat public trust `983bdbe` dipertahankan pada ref berbeda; kandidat tersebut tidak berada pada satu garis ancestry. Adapter J&T tetap default-off/implemented-not-deployed sesuai milestone 20 September. Sinkronisasi source tidak mengubah order/provider atau live deployment.

Source/ref diverifikasi melalui Git remote pada 14 Oktober. Tidak ada deployment, migration, perubahan data/provider atau UAT runtime baru. Lihat [registry source](../../docs/SOURCE_REGISTRY.md) dan [ringkasan sinkronisasi](../../docs/SOURCE_SYNC_20261014.md). Pricing, positioning dan batas BUSINESS_READY tidak diubah.

## 2026-09-20 - J&T Express Wave 0-5 candidate

`CONFIRMED / IMPLEMENTED_NOT_DEPLOYED`: source
`24e65ee4b0977c59966eab9bc5ffc64c3e3cce8a` menyiapkan boundary J&T Express
tanpa mengaktifkan provider. Tarif checkout, pembuatan/pembatalan kiriman, dan
tracking kini memiliki pemilihan provider terpisah dengan fallback legacy yang
tetap kompatibel. Kapabilitas provider membuat UI operator hanya menawarkan
aksi yang memang didukung.

Kandidat mencakup adapter order/cancel/tracking, signature dan normalisasi
payload deterministik, mapper respons/status, versioned area mapping dengan
preview sebelum apply, credential masking, readiness CLI, endpoint HTTPS exact
host allowlist, larangan redirect, sanitasi error, serta migration aditif yang
dapat di-rollback. Request mutasi tidak memakai retry otomatis; operation
journal yang ada tetap menjadi guard idempotensi dan unknown outcome.

Backend lulus 711 test dengan 710 pass, satu expected skip, dan 6.557 assertion.
Build, Composer/npm audit, readiness default-off, browser Integration Settings,
dan browser fulfillment desktop/mobile lulus. Production tetap release
`20260917-a386c42`; tidak ada credential, request J&T, migration production,
provider switch, order/shipment, atau inventory mutation. Next gate adalah
kontrak endpoint dan credential resmi, data area resmi, sandbox UAT,
controlled-live UAT, lalu guarded immutable deployment.

## 2026-09-16 - Inline QRIS payment and countdown release

`CONFIRMED`: exact source `66545d3de0be93783ccab0d8f0e9cd545d0446d9`
aktif pada immutable release `20260916-66545d3`; rollback langsung
`20260916-1e22eb4` memakai source
`1e22eb437f4df144b403b0f9cc54bdd7a16c2ab0`.

Checkout dan status pesanan sekarang menampilkan QRIS SagaDev yang tervalidasi
langsung pada halaman bersama countdown `HH:MM:SS`. Hanya URL HTTPS dengan host
provider yang sudah diizinkan dan pola aset gambar terkendali yang boleh
dirender inline. Tautan QR ukuran penuh tetap tersedia bila gambar gagal dimuat;
membuka atau memindai QR tidak mengubah status pesanan menjadi lunas. Status
tetap provider-authoritative dan QR dihapus setelah konfirmasi pembayaran.

Verifikasi mencakup pola aset nyata provider tanpa mengekspos reference,
desktop/mobile/landscape, refresh otomatis dan manual, error recovery, serta
paid-state cleanup. Storefront 336/336; Laravel 697 pass + satu expected skip
dengan 6.512 assertion; focused payment 63/63 dengan 203 assertion; build,
dependency audit, checksum, dua backup kandidat, dua disposable restore drill,
worker/scheduler, payment provider, readiness `45/45`, dan public smoke lulus.
Tidak ada migrasi, perubahan credential/provider adapter, order/payment baru,
atau mutasi inventory. Status tetap `PRODUCTION_DEPLOYED /
PRODUCTION_ACTIVATED / COMMERCE_ACTIVE / READY_FOR_PUBLIC_ORDERS /
BUSINESS_READY=false`; legal seller dan batas shipping final tetap residual.

## 2026-09-16 - Product media and fulfillment operations release

`CONFIRMED`: exact source `258b4f32d299453a0dd15dd4b0eb286ec4a88cf0`
aktif pada immutable release `20260916-258b4f3`; rollback langsung
`20260916-db60b17` memakai source
`db60b17f7409d77e388edc8a82d7948499b22a80`.

Admin Produk dapat mengganti foto pada media existing tanpa memindahkan variant,
urutan, atau primary state. Upload diproses sebelum transaksi dan file lama baru
dibersihkan setelah commit; snapshot storefront tidak berubah sampai publish
berikutnya. Pengiriman massal kini memvalidasi seluruh batch sebelum mutasi dan
retry melewati shipment yang sudah `in_transit` sehingga aman dilanjutkan setelah
respons parsial.

Satu kasus historis payment gagal dengan barang sudah diserahkan direkam sebagai
`order_write_off` negatif yang resolved dan idempoten. Write-off tidak mengubah
stok, status payment, atau status order. Readiness tetap `45/45`, provider payment
verified, inventory integrity bersih, dua worker dan scheduler aktif. Storefront
334/334, Laravel 687 pass + satu expected skip dengan 6.494 assertion, dependency
audit nol, browser desktop/mobile, backup/disposable restore, checksum, dan public
smoke lulus. Tidak ada migrasi atau perubahan provider/credential. Status:
`PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / COMMERCE_ACTIVE /
READY_FOR_PUBLIC_ORDERS / BUSINESS_READY=false`; legal seller dan batas shipping
final tetap residual bisnis.

## 2026-09-16 - Verified Instagram customer care and public checkout

`CONFIRMED`: exact source `db60b17f7409d77e388edc8a82d7948499b22a80`
aktif pada immutable release `20260916-db60b17`; rollback langsung
`20260910-0a53810` memakai source
`0a538105203dd01f73446070cff732e043e0cb00`. Customer care resmi adalah DM
Instagram `@coyabag`, beroperasi pada hari kerja 09.00-17.00 WIB, dengan
ekspektasi bahwa DM dibalas pada jam kerja.

Public config menerbitkan kanal, jam, dan ekspektasi respons hanya setelah
status support verified. Frontend memvalidasi host Instagram resmi dan memakai
kanal itu pada footer, checkout, serta status pesanan. Readiness exact release
`45/45`, Launch UAT `15/15`, sign-off `3/3`, payment provider verified, policy
endpoint 200, worker/scheduler aktif, dan browser desktop/mobile membuktikan
`Beli Sekarang` serta `Tambah ke Keranjang` aktif tanpa membuat order saat
smoke.

Tidak ada migrasi, perubahan credential/provider selection, atau mutasi
payment/inventory saat deploy. Backup fresh dan rollback settings tersedia;
agregat sebelum/sesudah tetap 11 produk, 34 varian, stok total 329, dan 14
order. Status: `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / COMMERCE_ACTIVE /
READY_FOR_PUBLIC_ORDERS / BUSINESS_READY=false`; seller identity/legal-tax dan
batas shipping final tetap residual bisnis.

## 2026-09-09 - UI integration production release

`CONFIRMED`: exact source `951e294a6cfc50b45c5311fc2d91f613843acc32`
aktif pada immutable release `20260909-951e294`; rollback langsung
`20260909-01fddb3` memakai source
`01fddb3f00a450ce10639cab35127d4516c0e1ec`. Storefront, API, dan admin live.
Deployment tidak menjalankan migrasi, mengubah credential, mengaktifkan
provider, atau membuat/mengubah order, payment, reservation, dan inventory.

Full release gate lulus termasuk 276/276 storefront, Laravel 677 pass dan satu
expected skip dari 678 dengan 6.423 assertions, dependency audit nol, backup
serta disposable restore, worker/scheduler, provider/storage probe, monitor,
151 kombinasi responsif, 34 route-viewports aksesibilitas, dan 17 route tanpa
HTTP/page error. Unsupported global request `campaign_landing` dihapus dari
bootstrap storefront; route yang sah tetap memiliki fallback terlokalisasi.
Plus Jakarta Sans dipakai untuk UI/body storefront dan seluruh admin.

Readiness exact release adalah `43/45`; blocker hanya `launch_uat` dan
`release_signoff`. Checkout tetap fail-closed dengan
`PRODUCTION_READINESS_BLOCKED` sampai sole owner menyelesaikan checklist UAT 15
langkah dan sign-off operations/security/UAT. Status:
`PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATION_PENDING_RELEASE_UAT /
BUSINESS_READY=false`.

## 2026-09-08 - Sole-owner public commerce activation

`CONFIRMED`: checkout publik aktif tanpa akun owner kedua. Sistem memverifikasi
tepat satu owner aktif dengan 2FA, exact runtime source
`187038317a5846bf121a197496aa404fde43892a`, readiness `45/45`, payment provider
health, nol exception bisnis high/critical terbuka, backup, scheduler, dan dua
worker sebelum mengubah hanya `checkout_enabled`. Soft launch tetap nonaktif,
credential payment tidak berubah, dan payment gateway tetap fail-closed ketika
health/readiness turun.

Immutable release aktif `20260908-1870383`. Laravel 679 total dengan 678 pass
dan satu expected skip, storefront 224/224, audit dependency nol, serta browser
desktop/mobile lulus tanpa overflow dan tanpa membuat order saat smoke.
Rollback konfigurasi dapat menutup checkout segera; rollback aplikasi memakai
release tersedia `20260908-d6f171e` dengan source terverifikasi. Status:
`PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / COMMERCE_ACTIVE /
READY_FOR_PUBLIC_ORDERS` pada scope payment gateway dan shipping manual.

## 2026-09-01 - Guarded return quarantine handoff

`CONFIRMED`: release `20260901-d09960c` menghapus keputusan restock/disposal
langsung dari detail retur dan mengarahkan operator ke antrean Karantina
Inventory. Antrean tersebut mempertahankan permission inventory, recent-auth,
alasan minimal, review dampak saldo, movement ledger, dan audit log. Browser
desktop/mobile serta full regression lulus tanpa migrasi atau mutasi stok saat
deploy. Rollback langsung adalah `20260901-16922ab`.

## Tujuan dokumen

Merangkum brand, commerce workflow, readiness, bisnis, teknis, sales, dan
content COYABAG tanpa menyamakan surface live dengan commerce aktif.

## Konteks dan status bukti

- Updated: 16 September 2026
- Delivery: `PRODUCTION_DEPLOYED`
- Activation: `PRODUCTION_ACTIVATED / COMMERCE_ACTIVE / READY_FOR_PUBLIC_ORDERS`
- Business readiness: `BUSINESS_READY=false`; residual legal dan shipping masih terbuka

## Overview produk

Production admin memakai approval lifecycle maker-checker, Support Access
review, dan governance operations responsif. Privacy menahan tindakan sensitif
di review terstruktur; Security Events dan Activity dapat dipindai, difilter,
di-reset, serta membuka data panjang tanpa overflow. Exact release
`20260901-16922ab`, rollback `20260901-76a5e61`.

Ecommerce tas streetwear dengan storefront, API, dan admin operations.

## Masalah yang diselesaikan

Discovery produk, variant/media, cart/checkout, inventory/order operations, dan
content brand perlu satu sistem.

## Target pengguna

Customer fashion/streetwear, owner/admin, operator order/inventory/payment/
shipping/return/content/support.

## Persona pengguna

- Customer mobile: mencari visual, detail, variant, dan checkout yang jelas.
- Operator: memerlukan order/inventory/reconciliation/recovery.
- Owner: mengelola brand, catalog, margin, dan readiness.

## Value proposition

Storefront editorial streetwear yang terhubung ke backend operasional
fail-closed.

## Use case

Browse, search, product detail, wishlist/cart, checkout UI, order, inventory,
payment, shipping, return/refund, CMS, report, dan privacy request.

## Fitur utama

Homepage/shop/PDP, gallery/lookbook/FAQ, metadata/SEO, admin auth/RBAC/audit,
order/inventory ledger, payment/reconciliation, shipping/promo/CMS/report.

## Fitur MVP

`CONFIRMED`: surface web tersedia. Commerce MVP baru aktif setelah data, provider,
legal, 2FA, backup, dan transaction UAT lulus.

## Roadmap

1. Founder mengunci catalog, harga, stok, copy, media, seller/legal/policy.
2. Activate payment, shipping, email, storage, 2FA, backup/restore.
3. Sandbox/live transaction UAT.
4. Controlled launch dan support observation.

## SagaDev controlled trial

`CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`: Saga Platform release
`20260828203505-bec577e` memisahkan mode pembayaran order COYABAG dari gateway
subscription SagaBook. Adapter COYABAG memakai service account product-bound
dengan scope create/read, callback HMAC terpisah, batas Rp500.000 per transaksi,
dan maksimal lima intent baru per hari. Idempotent replay tidak menghabiskan
kuota dua kali. Signed readiness lulus, tetapi tidak ada transaksi provider yang
dibuat saat acceptance.

Readiness pada snapshot historis ini 42/42. Owner 2FA, privacy/retention, UAT 15 langkah, dan
release sign-off sudah lulus; readiness gate enforced mengembalikan
`COMMERCE_ACTIVE`. Payment Detail menyediakan recovery sesi yang permissioned,
recent-authenticated, rate-limited, dan fail-closed pada unknown attempt.
Exception pembayaran lama telah ditutup melalui keputusan operator dan tidak
lagi menyisakan exception high/critical terbuka pada snapshot 8 September.
Pengiriman memakai tarif manual pada sembilan kota dan belum merupakan
coverage nasional atau Delivery API aktif.
Backup database dan restore drill lulus readiness. Offsite backup tetap menjadi
hardening ketahanan yang direkomendasikan dan tidak mengubah status checkout.

`CONFIRMED / PRODUCTION_DEPLOYED`: release `20260831-693152f`, exact source
`693152f68d582bbdcb3fea564897056b094a1e7f`, dan rollback
`20260831-36202a4` menambahkan Settings Operator Navigator. Indeks Pengaturan
memiliki ringkasan faktual, pencarian lokal, empat kategori tugas, progress
nilai tersimpan yang dibedakan dari readiness provider, badge approval, serta
empty/reset state. Laravel 545 total, storefront 220/220, browser dua viewport,
build/audit, backup, readiness 42/42, dua worker, HTTP, runtime read-only, dan
buy-to-cart lulus tanpa migrasi, aktivasi provider, atau mutasi konfigurasi.

`CONFIRMED / PRODUCTION_DEPLOYED`: release `20260831-36202a4`, exact source
`36202a4d9e153b50dca5f995a83ed798e4efbc8c`, dan rollback
`20260831-2b5bc5a` menambahkan Integration Settings Workflow. Form panjang kini
menjadi lima disclosure aksesibel untuk email, tarif pengiriman, otomasi
pengiriman, routing notifikasi, dan media. Dependensi yang belum terpenuhi
tetap terlihat tetapi dikunci dengan alasan public-safe tanpa menghapus nilai
tersimpan. Aktivasi email owner meninjau provider, approval ID, expiry, dan
acknowledgement exact; backend mengunci status, owner, sender domain,
readiness, serta expiry. Focused 7/7, Laravel 544 total/543 pass/satu controlled
skip, storefront 220/220, browser desktop/mobile, build/audit, backup,
migration pending nol, readiness 42/42, dua worker, HTTP, runtime read-only,
dan buy-to-cart lulus. Switch pertama auto-rollback karena verifier literal;
exact artifact yang sama sukses setelah guard dikoreksi. Tidak ada migrasi,
aktivasi provider, perubahan settings/credential, mutasi antrean, commerce
gate, atau inventory.

`CONFIRMED / PRODUCTION_DEPLOYED`: release `20260831-2b5bc5a`, exact source
`2b5bc5a9c056e367f5de0c09d3ee78cd7948aea3`, dan rollback
`20260831-b32d5bb` menambahkan Integration Provider Control pada Operations.
Provider console merangkum email, pengiriman, WhatsApp, dan media dengan
status, mode, reason code, serta guidance public-safe. Tes email hanya tersedia
bagi owner aktif dan memerlukan recent authentication, review tujuan
termasking, acknowledgement, throttle, fingerprint konfigurasi, serta token
session sekali pakai. Stale config, replay, atau review kedaluwarsa ditolak
sebelum pengiriman. Focused 22/22, Laravel 544 total/543 pass/satu controlled
skip, storefront 220/220, browser desktop/mobile, build/audit, backup,
migration pending nol, readiness 42/42, dua worker, HTTP, dan buy-to-cart
lulus. Production read-only menunjukkan Resend/email delivery siap, manual
shipping siap untuk sembilan tujuan, VPS storage siap, dan WhatsApp belum
dipilih. Tidak ada migrasi, aktivasi provider, email tes produksi, mutasi
notifikasi, commerce gate, atau inventory.

`CONFIRMED / PRODUCTION_DEPLOYED`: release `20260831-b32d5bb`, exact source
`b32d5bb298db2c049b7133d4b785a2a0dd97dfa6`, dan rollback
`20260831-158a6dd` menambahkan Notification Recovery Control pada Operations.
Retry/cancel memakai review dengan recipient termasking, alasan,
acknowledgement, expected status/attempts, row lock, provider readiness, recent
authentication, throttle, dan audit. Batch retry memakai fingerprint antrean
serta provider sehingga perubahan snapshot ditolak atomik dan item blocked
tidak tersentuh. Focused 14/14, Laravel 543 total/542 pass/satu controlled
skip, storefront 220/220, browser desktop/mobile, build/audit, backup,
migration pending nol, readiness 42/42, dua worker, HTTP, dan buy-to-cart
lulus. State produksi public-safe tetap tujuh email sent, lima WhatsApp pending
karena channel belum dipilih, serta stale processing nol. Tidak ada migrasi,
aktivasi provider, mutasi antrean, commerce gate, atau mutasi inventory.

`CONFIRMED / PRODUCTION_DEPLOYED`: release rollback `20260831-158a6dd`, exact source
`158a6dd3907507628c7561c603fe4980f664214f`, dan rollback
`20260831-2b9614f` menutup silent unschedule dan scheduler race pada Content
Publication Control. Save draft ditolak saat publication queue aktif;
reschedule atau cancel menjadi tindakan eksplisit dengan permission, recent
authentication, acknowledgement, alasan, throttle, row lock, exact revision,
dan audit. Scheduler meneruskan revision yang dilihatnya sehingga perubahan
yang beradu fail-closed. Daftar/editor menunjukkan waktu WIB dan revision,
sedangkan cancel mempertahankan draft serta versi publik. Focused 7/7,
Laravel 540 total/539 pass/satu controlled skip, storefront 220/220, browser
desktop/mobile, build/audit, backup, migration pending nol, readiness 42/42,
worker, HTTP, read-only content state, dan buy-to-cart lulus. Tidak ada migrasi,
perubahan provider, commerce gate, atau mutasi inventory.

`CONFIRMED / PRODUCTION_DEPLOYED`: release `20260831-2b9614f`, exact source
`2b9614f7d6f7d7d9f60534460805a8d795e295fd`, dan rollback
`20260831-7a4bfa1` menambahkan Storefront Preview Parity pada Website
Management. Signed draft dan versi publik dirender oleh komponen storefront
aktual, dapat dibandingkan dalam mode desktop/mobile, dan membawa state
revision, expiry, refresh, serta recovery. Header, konten, footer, cart, search,
quick view, dan consent dibuat inert agar preview tidak memicu commerce.
Capability sepuluh menit terikat revision, no-store, berada pada URL fragment,
dan fail-closed untuk unsigned/stale/expired; staged media memakai stream signed
dan payload internal direduksi. Laravel 537 total/536 pass/satu controlled skip,
focused preview+content 13/13, storefront 220/220, parser 4/4, browser dua
viewport, production signature/CSP smoke, build/audit, backup, migration pending
nol, readiness 42/42, worker, HTTP, dan public buy-to-cart lulus. Tidak ada
migrasi, perubahan provider, atau mutasi inventory.

`CONFIRMED / PRODUCTION_DEPLOYED`: release `20260831-d826c29`, exact source
`d826c297ff6cd7b80c0cb0d86b3acf33dc3feb83`, dan rollback
`20260831-15c2daa` menambahkan Media Library Operations pada Website Management.
Operator mendapat search, filter tipe/status, summary server-side, pagination,
metadata, processing/storage state, usage count, dan no-result state. Lineage
penggunaan mencakup konten aktif serta seluruh versi draft/published. Delete
permanen memakai recent auth, throttle, alasan, acknowledgement, audit, dan
server re-check fail-closed; aset yang masih direferensikan tidak dapat dihapus.
Laravel 534 total/533 pass/satu controlled skip, focused media+content 39/39,
storefront 216/216, browser desktop/mobile, build/audit, backup, migration
pending nol, readiness production+rollback 42/42, dua worker, HTTP, dan public
buy-to-cart lulus. Tidak ada migrasi, perubahan provider, atau mutasi inventory.

`CONFIRMED / PRODUCTION_DEPLOYED`: release `20260831-15c2daa`, exact source
`15c2daaaaffaa21fc106999fa81104d449024830`, dan rollback
`20260831-26c33f0` menambahkan Content Publication Control pada Website
Management. Publish, schedule, retract, dan rollback memakai review dialog
aksesibel, permission, recent authentication, throttle, acknowledgement,
alasan untuk tindakan destruktif, dan revision guard. Jadwal ditinjau sebagai
WIB lalu disimpan dalam UTC; rollback historis memvalidasi payload dan menulis
revisi baru secara atomik. Sinkronisasi state Inertia setelah save mencegah UI
terlihat macet. Laravel 530 total/529 pass/satu controlled skip, focused content
49/49, storefront 216/216, browser desktop/mobile, build/audit, backup,
migration pending nol, readiness production+rollback 42/42, dua worker, HTTP,
dan buy-to-cart smoke lulus. Percobaan switch pertama dibatalkan otomatis oleh
guard kontrak yang terlalu literal, rollback lulus, lalu exact artifact yang
sama berhasil dipromosikan setelah guard diperbaiki. Tidak ada perubahan
provider, commerce gate, atau inventory.

`CONFIRMED / PRODUCTION_DEPLOYED`: release `20260831-26c33f0`, exact source
`26c33f083861a0be955377d2184122a5b2ade3c5`, dan rollback
`20260830-22bb066` menyatukan reporting period Analytics, Finance, shipping
summary, ledger, dan export pada timezone Asia/Jakarta. Operator dapat memakai
preset 7/30/90 hari atau custom range maksimal 366 hari. Analytics CSV memuat
summary, tren, produk, dan promo; Finance/shipping CSV memakai UTF-8 BOM serta
formula-injection escaping. Pagination ledger, empty/error/loading state,
metric definition, dan chart panjang responsif tersedia pada desktop/mobile.
Reporting 12/12 (153 assertion), shipping 7/7 (65), Laravel 526 total/525 pass/
satu controlled skip, storefront 216/216, browser dua viewport, build/audit,
backup, migration pending nol, readiness production+rollback 42/42, worker,
HTTP smoke, dan public buy-to-cart lulus. Tidak ada migrasi, perubahan provider,
atau mutasi inventory.

`CONFIRMED / PRODUCTION_DEPLOYED`: release `20260830-22bb066`, exact source
`22bb06607d682284aad58bebdfca4166122de5ce`, dan rollback
`20260830-f4a5ccd` menutup lifecycle promo. Promo baru selalu nonaktif;
persentase dibatasi 1-100 dan diskon dihentikan pada subtotal. Aktivasi dan
deaktivasi memerlukan permission, recent authentication, acknowledgement,
exact expected state, transaction lock, dan audit. Editor menampilkan preview
checkout, periode, kuota, serta state scheduled/active/inactive/expired/
exhausted pada desktop dan mobile. Laravel 523 total/522 pass/satu controlled
skip, storefront 216/216, browser dua viewport, build/audit, backup, rollback,
worker, readiness 42/42, dan public smoke lulus. Percobaan deploy pertama
gagal pada verifier source lalu otomatis rollback; guard diperbaiki dan exact
artifact yang sama berhasil dipromosikan pada percobaan kedua.

`CONFIRMED / PRODUCTION_DEPLOYED`: release `20260830-f4a5ccd`, exact source
`f4a5ccd926c082c781cbfd5b58a2d408670eb912`, dan rollback
`20260830-1ad8cbc` menambahkan penggabungan identitas pelanggan yang fail-closed.
Rollback tersebut sudah direstorasi dari artefak checksum-verified setelah
drift retensi pascadeploy, kembali lulus readiness 42/42, dan dilindungi sebagai
release `previous` tanpa mengubah release produksi aktif.
Setiap kandidat konflik memakai dialog terisolasi dengan perbandingan identitas
tersamarkan, dampak relasi, alasan 12-500 karakter, dan acknowledgement
eksplisit. Backend memeriksa exact target, permission, recent authentication,
dan konfirmasi sebelum memindahkan relasi; request tidak lengkap atau target
yang salah tidak memutasi data maupun audit. Lineage ini juga mempertahankan
perubahan Shipment Detail yang mengganti prompt browser dengan dialog status
aksesibel. Exception dan delivery menampilkan konteks shipment,
order, waybill, status sebelum/sesudah, serta dampak customer dan stok. Delivery
memerlukan catatan 8-500 karakter dan acknowledgement eksplisit; backend menolak
request tanpa konfirmasi tanpa mengubah shipment, order, event, notifikasi, atau
stok. Release ini juga mempertahankan review exception pembayaran yang wajib
dibuka sebelum penyelesaian. Panel memakai kontrak server public-safe untuk nominal, provider,
rekonsiliasi, referensi, usia, dan guidance; raw context terenkripsi tidak
dirender. Catatan minimal delapan karakter, recent auth, dan konfirmasi eksplisit
wajib, sedangkan resolve tidak mengubah order menjadi paid. Detail pembayaran
gateway kini menampilkan sepuluh item rekonsiliasi terbaru dengan run, scope,
provider, expected/observed amount, selisih, dan waktu. Snapshot terenkripsi
serta summary run tetap privat, nominal provider yang hilang dinyatakan tidak
tersedia, dan action cek provider mencegah submit ganda saat request berjalan.
Eligibility action kini berasal dari backend dan diperiksa ulang oleh endpoint:
pending/recovery pada provider aktif dapat diperiksa, sedangkan matched,
simulasi, manual, provider nonaktif, dan amount mismatch tetap fail-closed.
Action recovery tampil kontekstual di panel rekonsiliasi pada desktop/mobile;
amount mismatch diarahkan ke exception review dan tidak memanggil provider.

Semua movement Inventory tetap dapat diperiksa secara read-only
dengan saldo historis sebelum/sesudah, delta, alasan, actor, waktu, order, serta
lineage source/reversal. Reversal hanya tersedia untuk movement eligible dan
tetap membuat movement lawan; record ledger tidak diedit atau dihapus.

Triase stok rendah menampilkan severity, available, threshold, kekurangan ke
saldo aman, waktu pemicu, dampak storefront, alert sebelumnya/berikutnya,
filter daftar, dan ledger sebelum memakai adjustment. Snapshot berasal dari
server dan flow tidak menambah mutation baru; permission, recent auth,
revision, idempotensi, serta approval adjustment tetap authoritative. Operator wajib
meninjau dampak stok dan memberi alasan 8-240 karakter; alasan masuk ledger
serta audit. Permission, recent auth, transaction lock, idempotensi, stale
state, processing/error/success recovery, focus, dan layout mobile/desktop
tetap dijaga. Post-deploy menunjukkan readiness 42/42, invalid balance nol,
failed job nol, cron aktif, dua worker berjalan, dan public smoke empat surface
lulus. Aktivasi commerce tidak berubah dan `BUSINESS_READY=false`.

`CONFIRMED / PRODUCTION_CONFIGURED / APPROVED`: baseline retensi versi
`2026.08-v1` sudah tersimpan dengan evaluasi data pelanggan tidak aktif 730
hari, bukti pembayaran 365 hari, catatan permintaan privasi 730 hari, dan audit
log 730 hari. Audit produksi tetap `report_only` dan menemukan nol kandidat pada
verifikasi awal; tidak ada penghapusan otomatis. Kebijakan delapan bagian sudah
terverifikasi, dipublikasikan, dan disetujui owner dengan fingerprint yang cocok.

## User journey

Discover → browse/search → product detail → variant → cart → checkout →
payment → fulfillment → delivery → return/support.

## User flow

Cart harus dipertahankan ketika API tidak dapat diverifikasi; inventory
reservation dan terminal status fail-closed.

Source `264c6ac2ebec33c6471a4c49572ddcdc82b51cf2` juga
merekonsiliasi item tersimpan setelah katalog live siap: item/variant yang tidak
tersedia dikeluarkan, sedangkan stock, quantity, price, media, URL, nama, dan
warna mengikuti katalog server. Source sudah berada di `main`, dikunci sebagai
`v1.0.0-rc.3`, lulus empat exact-SHA CI job, dan aktif pada immutable release
`20260809-264c6ac`. Browser production desktop/mobile membuktikan recovery,
focus/Escape, no-overflow, API-failure preservation, dan checkout fail-closed.
Commerce activation tetap ditahan.

Release production terbaru `20260827-be8fc09` memakai exact source
`be8fc09710e26e49512f181904dff576f93a23dd` dan rollback
`20260827-beecd6f`. Admin Beranda kini menyegarkan ringkasan melalui endpoint
snapshot terautentikasi yang memiliki permission gate, rate limit, dan cache
private/no-store. Payload baru hanya mengganti layar setelah lengkap dan siap;
kegagalan mempertahankan metrik, readiness, dan pesanan terakhir dengan status
pemulihan aksesibel. Hero homepage tetap memakai campaign full-bleed monokrom
versi sebelumnya dengan headline `BAGS FOR THE SCENE`, crop `cover`, gradient
teks, dan proporsi desktop 461–521 piksel. Carousel, CTA, featured card, serta
Gallery share navigation dari release sebelumnya tetap dipertahankan.
Storefront 215/215 dan Laravel 451 total dengan 450 pass, satu skip, 4.268
assertion lulus. Navigation 16 skenario, 110 kombinasi responsive, 32 route
accessibility desktop/mobile, Admin Beranda owner/finance desktop/mobile, dan
simulasi refresh gagal yang mempertahankan snapshot juga lulus.
GitHub Actions exact SHA tidak memulai job akibat billing/spending limit, jadi
CI tidak diklaim hijau. Filter serta preview Gallery kini disinkronkan ke URL yang
dapat dibagikan. Browser Back menutup dialog dan memulihkan fokus, deep link
valid memperluas daftar awal agar foto tujuan tersedia, sedangkan tautan item
usang atau tidak cocok gagal tertutup dengan pemberitahuan tanpa menebak foto
lain. Acceptance publik desktop/mobile lulus tanpa mutasi CMS atau commerce.

Kontrak metadata versi satu untuk Home, Shop, Our Product, Bag Finder, dan
Gallery sudah `PRODUCTION_DEPLOYED` pada exact source
`beecd6f76584557defd6822d36d2efd39473e18f`. Laravel memuat kontrak ke config
cache dan React memakai sumber yang sama; kontrak tidak lengkap gagal tertutup
ke `noindex`. Storefront 215/215, Laravel 448 total dengan 447 pass, satu skip,
4.251 assertion, metadata desktop/mobile, responsive, accessibility, audit
dependency, initial JS 110,5 KiB, dan entry CSS 160 KiB lulus. Public smoke
lima route inti, API, Admin, robots, sitemap, asset, dan redirect apex lulus.
Readiness commerce tetap fail-closed pada 30/42 checks dengan 12 blocker.

Order Status sekarang dapat menghapus akses lokal dari tab
aktif setelah detail berhasil dibuka maupun ketika kode tersimpan tidak valid.
Penghapusan dibatasi pada kode sesi yang cocok, membersihkan query URL, dan
tidak memanggil mutasi atau pembatalan order server. Jika Cart direload setelah
checkout berhasil, pelanggan
dapat kembali ke pembayaran atau status demo terakhir dari sesi tab. Hanya
kode order yang disimpan; detail pembayaran tetap diverifikasi server dan
checkout nyata tetap ditutup saat readiness blocked.

Checkout juga memulihkan detail pelanggan dari penyimpanan
per tab yang berumur maksimal 30 menit, tanpa menyimpan token pilihan tujuan
atau ID quote pengiriman. Restore selalu mewajibkan verifikasi ulang tujuan dan
ongkir. UI menyediakan status loading, dipulihkan, tersimpan, dihapus, dan
gagal; draft dihapus setelah order berhasil, sedangkan kegagalan browser
storage tidak memblokir form.

Modul draft dan API checkout dimuat secara dinamis. Entry JavaScript awal
404,9 KiB dengan gzip 111,5 KiB, tetap di bawah budget 112 KiB. Product Detail
sekarang mengambil ukuran, material,
kapasitas, dan perawatan dari source of truth Admin/API, mengabaikan internal
key, serta menandai field kosong sebagai sedang diverifikasi tanpa mengarang
fakta. Katalog live baru menerbitkan perawatan; ukuran, material, dan kapasitas
masih menunggu kelengkapan operator.

Cart page dan drawer sekarang memakai variant live untuk mengganti warna,
harga, media, stok, route, serta identity; merge destination bersifat satu kali
dan quantity dibatasi ke stok. Sold-out/unknown/invalid-price gagal tertutup.
Tujuh region horizontal `/our-product` juga sudah keyboard-focusable, bernama
aksesibel, memiliki focus indicator yang terlihat, dan mendukung ArrowRight
pada mobile. Ini menutup blocker accessibility candidate Cart sebelumnya.

Storefront 213/213, Laravel 447 total dengan 446 pass, satu intentional skip,
dan 4.236 assertions, dependency/security audit nol, full release gate, 32
route accessibility production desktop/mobile, serta 110 kombinasi responsive
production lulus.
Public smoke storefront/API/admin, Nginx, PHP 8.5 FPM, Supervisor, dua worker,
checksum, backup, dan postdeploy log gate juga lulus. Deploy tidak membawa
migration atau mutasi order/payment/stock/provider. Readiness tetap 30/42
dengan 12 blocker; TokoPay dan commerce production tetap fail-closed.

Release sebelumnya `20260827-832a5f3` memakai exact source
`832a5f3fe9dae05693972f730ec7bda8993e4d5e` dan rollback
`20260827-1d5912c`. Checkout, simulator, konfirmasi, dan timeline memakai
presentasi demo khusus yang tidak dapat disalahartikan sebagai order
operasional. Simulator tetap privat, bertanda tangan, berbatas waktu, dan
terisolasi dari uang, omzet, stok, customer, pengiriman, fulfillment, invoice,
notifikasi, settlement, serta laporan produksi.

Browse-only discovery kembali menyediakan cart recovery, availability varian,
quick view, review/support, Bag Finder, Our Product, dan About berbasis CMS.
Featured card fix tetap dipertahankan, sedangkan CSS ProductGrid dipindah ke
lazy route agar entry CSS kembali pada budget 160 KiB. Storefront 199/199,
Laravel 450 total dengan 449 pass dan satu intentional skip, 110 kombinasi
responsive, 32 route accessibility desktop/mobile, 16 state runtime
performance, serta crawler SEO 14 URL indexable dan empat route noindex lulus.
Readiness tetap 30/42 dengan 12 blocker; TokoPay dan commerce production tetap
fail-closed.

Release sebelumnya `20260827-1d5912c` memakai exact source
`1d5912cd93d819d940612597edfe7e2095eba2e1` dan rollback
`20260827-1e9dcdd`.

Release sebelumnya `20260826-77ed929` memakai exact source
`77ed9295b654848fb855c599721855b992487b35` dan rollback
`20260826-0fd20c3`. Catalog sekarang membedakan preview, restock, dan ready dari
kontrak checkout serta stok varian live. Jumlah warna, stock filter, full
filter drawer, dan empty-state recovery memakai state yang sama. URL stale
dengan `stock=available` dapat dipulihkan tanpa membuang filter warna,
pencarian, atau scene yang masih valid. Browsing tetap tersedia, sedangkan
intent transaksi yang tidak valid tetap ditahan. Desktop/mobile public
acceptance, 192 storefront test, 441 Laravel test, full release gate, backup,
immutable deploy, workers, scheduler, dan log smoke lulus. Readiness tetap
30/42 dengan 12 blocker; checkout/provider fail-closed.

Release sebelumnya `20260826-0fd20c3` memakai exact source
`0fd20c3f0e5b50780735963f680d87f2fca9b53e`. Homepage membedakan `Katalog Preview`, `Menunggu
Restock`, dan state penjualan siap dari kontrak checkout serta stok varian live.
Fallback hero tidak lagi memakai klaim `Shop New Drop` saat commerce terblokir;
customer dapat membuka katalog atau wishlist tanpa mengekspos blocker internal.
Managed campaign CMS tetap dipertahankan. Entry JS turun dari 201.4 KiB ke
194.8 KiB. Desktop/mobile public acceptance, 188 storefront test, 441 Laravel
test, full release gate, backup, immutable deploy, workers, dan log smoke lulus.
Readiness tetap 30/42 dengan 12 blocker; checkout/provider fail-closed.

Release sebelumnya `20260826-a575c3b` memakai exact source
`a575c3bfbfd58124cbe361a279ebc4e02bc36d61`. Admin Payments memasking identitas customer dan memblokir
pencarian nama bagi Finance, sementara Owner mempertahankan akses sesuai
permission. Rekonsiliasi manual memakai kontrak readiness server dan hanya
menyentuh provider aktif. Daily close memakai row lock dan ditolak bila review,
exception, atau dana gateway settled yang belum matched masih terbuka; retry
tetap idempotent. Control Desk menyediakan blocker actionable, konfirmasi, dan
state operasional lengkap pada desktop/mobile. 183 storefront test, 441
Laravel test, dependency/security/build gate, immutable deploy, public smoke,
serta scheduler observation lulus. Readiness tetap 30/42 dengan 12 blocker;
checkout dan provider fail-closed.

Release sebelumnya `20260826-b6f1c55` memakai exact source
`b6f1c5540a395323d13966b83b377fea16802f9f`. Admin Stock Opname menyimpan dirty
count sebelum dialog ditutup, mempertahankan null sebagai belum dihitung, dan
memindahkan hitungan lengkap langsung ke variance review. Approval kedaluwarsa atomically
memulihkan sesi submitted ke review tanpa ledger mutation atau count loss.
Resubmission memakai revision-bound approval baru; Admin pengaju dan Owner
approver terpisah, dan idempotency guard memastikan variance hanya diposting
sekali. Desktop/mobile, 183 storefront test, 436 Laravel test,
security/dependency gate, no-migration immutable deploy, public smoke, dan
scheduler observation lulus.

Release sebelumnya `20260826-d1950e6` memakai exact source
`d1950e693ff3055f1cfe02cf10ff6a2fe432c31e`. Admin Inventory menghitung customer visibility dari status
produk, publication, activation varian, dan snapshot produk immutable terakhir.
Tujuh queue memisahkan perhatian operasional dari perhatian storefront; alert
stok tayang hanya menghitung varian live. Adjustment dipandu oleh arah Stock
Masuk/Stok Keluar, alasan yang kompatibel, saldo sebelum/sesudah, dan dampak
storefront, dengan validasi semantik yang sama pada server. Desktop/mobile,
183 storefront test, 434 Laravel test, security/dependency gate, no-migration
immutable deploy, dan public smoke lulus.

Release sebelumnya `20260826-5184bfe` memakai exact source
`5184bfe5a41a1fc0f650720c2d0f6b0eaa9d9069`. Admin Media membandingkan media mutable dengan snapshot
produk immutable terakhir dan memisahkan state live, draft, arsip, baru,
diubah, serta akan dihapus. Queue menunggu publish, ringkasan perubahan, dan
action ke checklist publikasi membuat status customer-visible eksplisit;
perubahan media tetap tidak masuk katalog sampai publish produk. Acceptance
desktop/mobile, 183 storefront test, 432 Laravel test, security/dependency
gate, no-migration immutable deploy, dan public smoke lulus.

Release sebelumnya `20260826-313aa8f` mengaktifkan Katalog studio V2 dengan
11 tipe, 31 warna, dan 372
file WebP fisik. Tujuh produk terverifikasi—YONA, KIARA, GHEA, OLLA, XENA,
KIMORA, dan ORLENA—dipublikasikan dengan 21 varian dan 12 foto per varian.
Tipe C, D, E, dan I tetap draft karena nama publik, harga, serta dimensi belum
terverifikasi. Seluruh 31 foto interior memakai label landscape dan stok semua
varian tetap nol. Sinkronisasi katalog dijalankan melalui dry-run default,
manifest SHA-256, transaksi, conflict/reservation guard, publication snapshot,
serta preservasi order. Storefront 183/183, Laravel 430 test dengan 429 pass dan
satu intentional skip, build/audit, immutable deploy, serta browser public
desktop/mobile lulus. Browser membuktikan 7 produk, 21 varian, 372 asset, 12
foto detail, dan tidak menemukan gambar rusak maupun request `/api/api/`.
Readiness tetap 30/42 dengan 12 blocker; checkout dan provider fail-closed.

Release sebelumnya `20260826-4abf96f` memakai source
`4abf96fca4215033d44a85a2ffa4db46066f6ecf` dan rollback
`20260826-3c2b8a7`. Varian baru selalu nonaktif. Aktivasi memvalidasi identitas,
effective price/weight, foto siap, dan alt text di bawah row lock. Pada produk
live, varian siap masuk status menunggu publish dan tetap dikeluarkan dari
katalog hingga publish atomik membuat snapshot baru. Varian pending tidak dapat
menggantikan varian live terakhir. State operator, remediation, stale-edit
recovery, focus trap/return, desktop/mobile acceptance, 427 Laravel test, full
RC, dependency audit, additive migration, backup, workers, dan public smoke
hijau. Readiness tetap 30/42 dengan 12 blocker dan checkout disabled.

Release sebelumnya `20260826-3c2b8a7` memakai source
`3c2b8a73898798e825dcf71786bfc04200c75ad8` dan rollback
`20260826-312caf4`. Save, publish, dan archive Produk memakai revision
server serta row lock. Publish juga memverifikasi satu context hash untuk
produk, varian, dan media yang dilihat operator. Tab stale ditolak tanpa mutasi,
draft lokal dipertahankan, dan operator mendapat tindakan aman untuk membuka
atau memuat versi terbaru. Media staging tetap tersedia ketika transaksi
publish rollback. Acceptance desktop/mobile, 424 Laravel test, full RC, audit
dependency, migrasi aditif, backup, rollback, workers, dan public smoke hijau.
Readiness tetap 30/42 dengan 12 blocker dan checkout disabled pada release
tersebut.

Release sebelumnya `20260826-312caf4` memakai source
`312caf4a6051d341f8ee29c3ea90af7d4f07f89c`. Detail Pesanan dan antrean
pembayaran memakai satu aturan
eligibility server. Operator melihat state siap atau tertahan dengan alasan
aman; keputusan mengikat sesi pembayaran, bukti, dan status order yang diamati,
kemudian menolak konteks tab lama di bawah lock tanpa mutasi. Dialog mendukung
focus trap, Escape, pengembalian fokus, dan announcement yang sesuai state;
Finance tetap menerima PII termasking. Acceptance owner/finance desktop-mobile,
418 Laravel test, full RC, audit dependency, backup, rollback, workers, dan
public smoke hijau pada release tersebut.

Release sebelumnya `20260826-c43e337` memakai source
`c43e337e18178588748c9f154e9f3c5791554ff6`. Admin Pesanan hanya memasukkan sesi dengan bukti yang
memenuhi prasyarat ke antrean pemeriksaan dan menempatkan sesi belum lengkap
pada antrean pembayaran tertahan dengan alasan aman. Finance menerima nama
termasking dan pencarian nama dinonaktifkan; owner/admin mempertahankan akses
sesuai permission.

Release sebelumnya `20260826-b45eb8d` memakai source
`b45eb8dc41eb04263442afd544e329f0391de060`. Beranda Admin memberi owner
ringkasan launch readiness dari gate 42 pemeriksaan dan memisahkan heartbeat
operasional dari riwayat aktivitas integrasi.

Release sebelumnya `20260826-ed5814f` memakai source
`ed5814f23078f625a2e83f3c66ad476f2f327b91` dan rollback
`20260826-5acbda3`. Lima route CMS dengan payload publik `verified=false`
sekarang 404/noindex, memiliki title aman yang tidak kosong, dan dikeluarkan
dari sitemap. Konten terverifikasi memakai kandidat metadata non-kosong pertama
secara konsisten pada renderer Laravel dan runtime React. Sitemap production
berisi 9 URL indexable; raw-HTML acceptance lulus untuk 9 URL indexable dan 9
state noindex/missing. Full regression, dependency audit, backup, rollback,
workers, dan public smoke hijau. Readiness tetap 30/42 dengan 12 blocker dan
checkout disabled.

Release sebelumnya `20260826-5acbda3` memakai source
`5acbda312a08d195b6cf8d235440786570c92fd4` dan rollback
`20260826-ed81263`. Framer Motion dikeluarkan dari initial static dependency
graph dan video tile memakai stable loading poster sebelum feature runtime
dimuat saat section mendekati viewport. Initial JavaScript turun 23.4% raw dan
26.6% gzip; total capability tetap dipertahankan sebagai deferred feature.
Public live acceptance lulus 16 performance state, 24 motion state, dan 110
responsive combinations. HTML dan API config tetap no-cache/private; hashed
asset memakai cache satu tahun immutable. Full regression, security audit,
backup, rollback, workers, dan smoke hijau. Readiness tetap 30/42 dengan 12
blocker dan checkout disabled.

Release sebelumnya `20260826-ed81263` memakai source
`ed81263eeb8202946a3791cdfebe7cb86867d6b1` dan rollback
`20260826-7547c4e`. Product rail hanya menampilkan panah untuk overflow nyata,
menonaktifkan batas, bergerak satu kartu, dan mengumumkan produk aktif melalui
live region. Callback DOM reference menjaga listener setelah skeleton diganti
lazy ProductGrid. Reduced-motion memakai perpindahan instan; tindakan review di
Product Detail memindahkan fokus keyboard ke heading review. Motion acceptance
lulus 24 state desktop/mobile dan public responsive live-API lulus 110
kombinasi. Storefront 177/177 serta Laravel 410 test dengan 409 pass dan satu
intentional skip lulus; dependency audit bersih. Readiness tetap 30/42 dengan
12 blocker dan checkout disabled.

Release sebelumnya `20260826-7547c4e` memakai source
`7547c4e9a441258508ff53ecbe5788b2e2012095` dan rollback
`20260826-0c920d7`. Kontras harga promo, judul Gallery, dan metadata
Lookbook/Testimonials memakai neutral token WCAG AA. Acceptance `axe-core`
lulus pada 16 route untuk desktop/mobile dan matriks responsive public live-API
lulus 110 kombinasi. Admin release smoke memvalidasi payload Inertia terstruktur.

Release sebelumnya `20260826-f98e51f` memakai source
`f98e51f0f214165f8e3318cb7552fc393334bc43` dan rollback
`20260826-7d6e0e7`. Area route memakai recovery state eager ketika lazy asset
atau render gagal. Header, navigasi, Cart, dan Footer tetap tersedia; reload
mempertahankan URL dan Cart tersimpan, sedangkan kembali ke Beranda mereset
boundary route. Error publik disanitasi, heading menerima fokus, dan perubahan
query tidak me-remount Bag Finder. TDD 173 storefront test, 410 Laravel test,
full RC, dependency/security audit, exact asset smoke, serta public live-API
acceptance 110 kombinasi pada tujuh viewport lulus. Readiness tetap 30/42
dengan 12 blocker.

Release sebelumnya `20260826-7d6e0e7` memakai source
`7d6e0e7ae6724bc1709b08465a3a7e26a636efdc` dan rollback
`20260826-44edf06`. Compact navigation sekarang lazy-loaded, menguasai viewport
compact, mengunci background scroll, membuat konten belakang inert, menjebak
fokus, dan mendukung Escape, backdrop, explicit close, active destination,
serta route focus handoff. Deterministic dan public live-API acceptance lulus
110 kombinasi pada tujuh viewport; full RC, performance, accessibility,
security, immutable deploy, metadata/asset smoke, dan zero error delta lulus.
Readiness tetap 30/42 dengan 12 blocker.

Release sebelumnya `20260826-44edf06` memakai source
`44edf06ddf2cb05013cdb7806892271c8113e40f` dan rollback
`20260826-4be4f28`. FAQ dan tiga policy membutuhkan konfirmasi halaman, catatan
pemeriksaan internal, serta konfirmasi setiap jawaban atau bagian sebelum
publish/schedule. Perubahan fakta, kategori, tautan, versi, atau tanggal
berlaku membatalkan konfirmasi terkait. API publik meredaksi metadata internal
dan menyembunyikan payload legacy yang belum diperiksa; production menampilkan
FAQ sedang disiapkan dan dokumen belum diterbitkan. Desktop/mobile, 170
storefront test, 410 full Laravel test dengan 409 pass dan satu intentional
skip, full RC, dependency audit, backup/rollback, serta public smoke lulus.
Readiness tetap 30/42 dengan 12 blocker.

Release sebelumnya `20260826-4be4f28` memakai source
`4be4f282f18c56603ef0f8fdb75246de6e641727` dan rollback
`20260826-347beec`. About Us membutuhkan verifikasi halaman, catatan internal,
dan konfirmasi setiap section story, warehouse, serta process sebelum publish
atau schedule. Perubahan fakta otomatis membatalkan konfirmasi terkait. API
publik menghapus metadata internal dan hanya mengirim section terverifikasi;
payload belum terverifikasi menjadi empty state jujur. Desktop/mobile,
168 storefront test, 408 full Laravel test dengan 407 pass dan satu intentional
skip, full RC, dependency audit, backup/rollback, serta public smoke lulus.
Readiness tetap 30/42 dengan 12 blocker.

Release sebelumnya `20260826-347beec` memakai source
`347beecbb18383796c8a1e55b16feee2b6c6578a` dan rollback
`20260826-1e88e9e`. Testimonials mewajibkan sumber HTTPS aman tanpa credential
untuk review creator/marketplace, sedangkan review pelanggan langsung boleh
tanpa URL publik. Tujuan produk opsional; jika dipilih, produk dan warna harus
aktif serta exact. Target stale mempertahankan konteks review tanpa CTA. Admin
memakai live product/variant picker; draft belum lengkap tetap dapat disimpan,
sedangkan publish/schedule fail-closed. Production tetap memakai empty state
jujur karena belum ada review berizin yang dipublikasikan. Desktop/mobile,
166 storefront test, 406 Laravel test dengan 405 pass dan satu intentional skip,
full RC, dependency audit, backup/rollback, serta public smoke lulus. Readiness
tetap 30/42 dengan 12 blocker.

Release sebelumnya `20260826-1e88e9e` memakai source
`1e88e9efcac19dcac00ff3302c5c3a3e5dde7323` dan rollback
`20260826-0bffe6e`. Lookbook fallback mencakup setiap varian aktif dengan media,
stock, price, Cart, URL scene, dan tujuan produk/warna exact. Pointer/touch
swipe, arrow, keyboard, reload, serta share URL memakai state yang sama.
Destination stale, credentialed/non-HTTPS, media tidak aman, dan varian nonaktif
kehilangan CTA; admin memakai live destination picker dan publish/schedule
guard. Desktop/mobile acceptance, 164 storefront test, 404 Laravel test dengan
403 pass dan satu intentional skip, full RC, backup/rollback, serta public
smoke lulus. Readiness tetap 30/42 dengan 12 blocker.

Release sebelumnya `20260826-0bffe6e` memakai source
`0bffe6e6362b44fcce64c5e7c8c5829334b54b5a` dan rollback
`20260826-8937547`. Gallery fallback mencakup media semua varian aktif dengan
tujuan produk/warna exact, urutan editorial-first, dan deduplikasi. CMS stale
atau destination non-HTTPS mempertahankan konteks visual tetapi kehilangan CTA;
admin menyediakan pemilih destination live dan publish guard. Preview swipe,
keyboard/focus, desktop/mobile acceptance, 162 storefront test, 402 Laravel
test dengan 401 pass dan satu intentional skip, full RC, backup/rollback, serta
public smoke lulus.

Release sebelumnya `20260826-8937547` memakai source
`89375473d56ba10c42adf4d6d1a4f30d661a0431` dan rollback
`20260826-56aabbc`. Our Product menempatkan media varian terpilih sebelum media
editorial seri dan CTA memakai quantity Cart exact. Desktop/mobile acceptance,
full RC, backup/rollback, serta public smoke lulus. Readiness tetap 30/42 dengan
12 blocker.

Release sebelumnya `20260826-56aabbc` memakai source
`56aabbcb49257d545ed81243e2079074dc5f7af4` dan rollback
`20260826-0dd7b21`. Bag Finder menyatukan rekomendasi dengan varian live dan
jumlah Cart exact; CTA menutup stale/batas stok sebelum klik invalid dan pulih
ketika quantity turun. Radiogroup Arrow/Home/End, fokus antar-langkah, progress
semantik, persistence retry terverifikasi, desktop/mobile acceptance, full RC,
backup/rollback, serta public smoke lulus. Entry CSS turun menjadi 147,6 KiB.
Readiness tetap 30/42 dengan 12 blocker.

Release sebelumnya `20260826-0dd7b21` memakai source
`0dd7b21b5cd088e4b9f81e5cf0ef21bd08430818` dan rollback
`20260826-aa6be85`. Customer Returns memisahkan pengisian dan review, memakai
item/quantity server-authoritative, mempertahankan idempotency pada retry, dan
menutup cancellation untuk unknown, terminal, atau refund state. Desktop/
mobile, accessibility, full regression, backup/rollback, serta public smoke
lulus. Readiness tetap 30/42 dengan 12 blocker.

Release sebelumnya `20260826-aa6be85` memakai source
`aa6be850e4466cf0ade63250eb1d2ea7ab7e29fb` dan rollback
`20260826-0a57b75`. Order Status menyatukan refresh payment, delivery, dan order
state pada satu kontrol yang memakai order aktif terverifikasi. Request focus/
click paralel dideduplicasi dan network error mempertahankan detail terakhir.
Timeline public hanya mengirim copy Indonesia allowlisted; alasan internal,
actor/correlation identifier, dan manual shipment note tidak melewati customer
API. Clipboard denial bersifat fail-visible. Full regression, lima tracking dan
sembilan payment scenario, responsive/accessibility, security, performance,
backup/rollback, serta public smoke lulus tanpa order atau provider production.
Readiness tetap 30/42 dengan 12 blocker.

Release sebelumnya `20260826-0a57b75` memakai source
`0a57b75839808af865f9272027ed5a02fde8de9d` dan rollback
`20260825-e684ae3`. Checkout selesai dan Order Status memakai action pembayaran
server-authoritative, handoff tab baru, status refresh, outcome ambigu
fail-closed, dan HTTPS-only redirect.

Release sebelumnya `20260825-e684ae3` memakai source
`e684ae38f19a4e7f17ead395903c3457946ed011` dan rollback
`20260825-5cc10ec`. Checkout Detail memvalidasi nama, penerima, WhatsApp 8-15
digit, email, destination exact, alamat, kode pos, batas catatan, dan quote
aktif sebelum payment selection. Ringkasan/error inline mengarahkan fokus;
server 422 kembali ke Detail dan mempertahankan Cart.

Release sebelumnya `20260825-0c4104b` memakai source
`0c4104b080e5575010b0fa545fe5e05aaf6f7daa` dan rollback
`20260825-68119d2`. Cart page dan drawer menyediakan bulk clear dengan
safe-first confirmation, exact product-variant snapshot, original-order Undo,
dan duplicate protection. Sesi tetap tersedia saat katalog atau persistence
gagal; checkout tetap fail-closed. Full TDD/regression, desktop/mobile,
small-mobile/landscape fixture acceptance, public Cart acceptance, responsive,
accessibility, backup/rollback, serta public smoke lulus tanpa mutasi order,
stock, payment, atau customer. Readiness tetap 30/42.

Release sebelumnya `20260825-68119d2` memakai source
`68119d2b9cbcc4b50bfceb284b0365d047c2c2ab`. Wishlist persistence sekarang
fail-visible: kegagalan penyimpanan tidak menghapus pilihan sesi, retry
memverifikasi write, update valid antartab diterapkan sekali, dan payload rusak
tidak mengosongkan Wishlist aktif. Rekonsiliasi varian tetap menunggu katalog
authoritative siap.

Release sebelumnya `20260825-838006c` hanya menampilkan review berizin yang
ditautkan ke produk exact. Atribusi, sumber HTTPS aman, rating opsional, dan
warna yang direview mengikuti CMS; review lintas produk dan testimonial brand
umum tidak bocor ke Product Detail. Published-empty dan outage state tidak
membuat kutipan atau rating pengganti. Full regression, desktop/mobile fixture
dan public acceptance, backup/rollback, serta public smoke lulus tanpa membuat
order atau mengubah data commerce. Readiness tetap 30/42 dan commerce tetap
fail-closed.

Release sebelumnya `20260825-7875667` memakai source
`7875667fc29fb54e522c102e891548e82e351c25` dan rollback
`20260825-0f09404`. Product Card serta Quick View menghitung jumlah Cart dari
identitas varian exact. State parsial menampilkan jumlah di Cart, sisa stok,
dan `Tambah Lagi`; batas live menonaktifkan purchase sebagai `Sudah Maks.`
sebelum klik invalid. Pengurangan satu unit memulihkan aksi langsung, sedangkan
warna habis tetap inspectable tetapi tidak buyable. Full regression,
desktop/mobile fixture dan production acceptance, backup/rollback, serta public
smoke lulus tanpa membuat order atau mengubah data commerce. Readiness tetap
30/42 dan commerce tetap fail-closed.

Release sebelumnya `20260825-0f09404` memakai source
`0f09404c7af59d00d9f7134ba4f04387028216a2` dan rollback
`20260825-92655c2`. Filter warna katalog memilih varian yang sama untuk media,
harga, stok, detail, Quick View, dan cart. Filter ketersediaan serta urutan
harga memakai varian terpilih; warna habis dapat diperiksa tetapi tidak dibeli.

Release sebelumnya `20260825-43a7d6b` memakai source
`43a7d6be6bc2bdde92d7b2c4c554c9d00c3196cd` dan rollback
`20260825-2880881`. Dashboard Stock Opname menyediakan scope all/attention,
blind count, autosave/resume, operator assignment, monotonic session revision,
review setelah seluruh hitungan lengkap, dan recount tanpa kehilangan progres.
Approval Owner/Admin memvalidasi ulang semua inventory revision sebelum ledger
exact-once dibuat; cancel/reject menutup sesi tanpa movement dan Finance tetap
ditolak. Loading/error/empty/autosave/review/blocked/success, desktop/mobile,
full tests, migration, backup/rollback, dan public smoke lulus; readiness tetap
30/42 dan commerce tetap fail-closed.

Release sebelumnya `20260825-2880881` memakai source
`2880881e654f06414e8155300f16cd0f2517b17f` dan rollback
`20260825-2000e78`. Dashboard Inventory menyediakan saldo on-hand, reserved,
quarantined, dan available; enam antrean stok; alert aktif; pencarian literal;
pagination; serta ledger immutable. Adjustment memerlukan observed revision,
row lock, dan exact idempotency binding. Approval perubahan besar membawa
revision yang sama dan gagal aman bila saldo berubah. Reversal mempertahankan
movement asli serta membuat movement lawan yang divalidasi terhadap saldo
terbaru. Loading/error/empty/success, tabel desktop, kartu mobile, full tests,
backup/rollback, dan public smoke lulus; readiness tetap 30/42 dan commerce
tetap fail-closed.

Release sebelumnya `20260825-2000e78` memakai source
`2000e784275d044b38d34d41fbb06ec4263fab8f`. Dashboard Media Produk menyediakan enam antrean role-aware,
storage readiness, cover galeri, dan coverage foto varian aktif. Owner/Admin
dapat mengunggah, memperbarui metadata/placement, mengurutkan, mengarsipkan,
serta menghapus media aman; role view-only tidak memperoleh mutation entry
point. Alt text gambar wajib pada boundary server. Revision guard, exact-set
reorder, dan product-level row lock melindungi retry/concurrency. Media
published pada produk aktif diarsipkan lebih dulu dan file tidak dapat dihapus
selama snapshot storefront aktif masih mereferensikannya. Seluruh visual state,
desktop/mobile acceptance, migration, backup/rollback, dan public smoke lulus;
readiness tetap 30/42 dan commerce tetap fail-closed.

Release sebelumnya `20260825-eeffc48` memakai source
`eeffc48da8aa4633715480d8ff8007aed3f19a4c`. Dashboard Varian menyediakan
antrean role-aware, harga dan berat efektif, media count, stok live, serta exact
inventory ledger. Owner/Admin
dapat membuat, memperbarui, dan mengubah status; role view-only tidak menerima
mutation entry point. Normalisasi SKU/slug dan uniqueness case-insensitive,
revision guard, serta product-level row lock menjaga retry dan tab stale.
Deaktivasi ditolak ketika ada reservasi aktif atau varian tersebut merupakan
varian aktif terakhir pada produk tayang. Semua visual state dan acceptance
desktop/mobile lulus; readiness tetap 30/42 dan commerce tetap fail-closed.

Release sebelumnya `20260825-0043c7b` memakai source
`0043c7bfb85698b9894ce01214642ffe59825750`. Dashboard Produk menggunakan composition service
role-aware dengan antrean Semua/Perlu tindakan/Draft/Tayang/Arsip, stok live
dari inventory varian aktif, publication readiness, literal search,
deterministic sorting, pagination, dan exact next action. Mutation entry point
hanya dikirim kepada role dengan products.manage. Loading, composition error,
empty/filter reset, desktop table, dan mobile card lulus acceptance. Gate
release juga merekonsiliasi persistent release-local storage tanpa overwrite;
active dan rollback release saat itu sama-sama menunjuk shared storage dengan
recovery archive privat dipertahankan.

Release sebelumnya `20260825-412d351` memakai source
`412d3518275d4139d13530587c398d7efd86d61a`. Detail Pesanan menggunakan composition service role-aware:
Owner/Admin menerima data operasional, sedangkan Finance menerima kontak
termasking, timeline pembayaran terbatas, serta bukti yang lolos permission dan
security gate. Timeline publik-admin tidak membawa actor ID atau correlation
ID. Eligibility tindakan berasal dari server; cancellation, reservation,
address correction, serta customer-access rotation membandingkan versi status
atau generation dari layar di dalam row lock sehingga tab stale gagal tanpa
mutasi. Command workspace, status rail, loading/error/blocked/processing,
dialog Escape dan focus return, serta layout desktop/mobile lulus acceptance.

Release `20260825-e25987e` memakai source
`e25987eef9676fbe3cc2927ca10c71a55d2c3324` untuk Dashboard Pesanan sebagai
workspace triage role-aware dengan antrean, filter/search tervalidasi, kontak
termasking, dan exact detail action.

Release sebelumnya `20260825-fcedf86` memakai source
`fcedf86c07e6a8b5e27afc5435fa7da7e76961a8` untuk Dashboard Beranda role-aware:
KPI, tren tujuh hari, prioritas, recent order, integration health, dan stok
varian rendah menuju workflow berizin dengan state desktop/mobile yang jujur.

Release sebelumnya `20260825-949a57b` memakai source
`949a57be913245d58013554ab36d9a678c448d0f` untuk metadata server-side,
Product schema dari varian aktif, utility/404 `noindex`, dan sitemap production
dinamis dari katalog serta konten published.

Release sebelumnya `20260825-b7bf006` memprioritaskan hero, menunda media lifestyle kartu
sampai pointer/keyboard intent, dan lazy-load media scene/capacity. Dalam
clean-context lab publik, image transfer turun 34,9% pada mobile dan 20,3% pada
desktop; 12 state runtime-performance, 79 kombinasi responsif, 20 accessibility
check, dan 14 motion state lulus di production.

Hero memiliki kontrol pause/play 44 piksel, berhenti selama
pointer/focus interaction, tab tersembunyi, atau reduced-motion, tetapi tetap
mendukung navigasi manual dan live announcement. Video teaser hanya berjalan
saat terlihat dan berhenti offscreen atau pada reduced-motion. Scroll progress,
Gallery, Video Popover, dan reveal memakai transform/opacity tanpa layout-height,
clip-path, atau blur animation. Fixture dan public live-API lulus 14 state
motion desktop/mobile; matrix responsif production tetap lulus 79 kombinasi dan
accessibility lulus 20 pemeriksaan.

Release sebelumnya `20260825-d6fe071` memakai source
`d6fe071d8ab27949b5fe5fd330dacb0f9a437821` dan rollback
`20260825-521d8a3`. Storefront memiliki skip navigation, satu main
landmark, focus dan announcement untuk perpindahan route SPA, serta Search
modal yang mengunci fokus, membuat background inert, menutup lewat Escape, dan
mengembalikan fokus secara deterministik. Feedback ID kartu produk tetap unik
meskipun produk yang sama muncul di beberapa bagian. Fixture dan public
live-API accessibility sama-sama lulus 20 pemeriksaan pada 10 route
desktop/mobile, sedangkan matrix responsif production lulus 79 kombinasi.

Production tidak lagi menampilkan source fallback product
sebelum katalog Laravel siap. Home dan Search memakai satu kontrak untuk
loading, ready, refreshing, stale, empty, error, disabled, retry, dan recovery;
failed background refresh mempertahankan katalog terakhir yang terverifikasi.
State acceptance lulus 12 flow pada 320, 390, dan 1440 piksel, sedangkan matrix
live-API postdeploy tetap lulus 79 kombinasi route/viewport. Matrix responsif
storefront mencakup 15 route dan lima profil viewport dari mobile 320 piksel
sampai desktop, termasuk mobile menu.
Product card tidak lagi menyebabkan overflow intrinsik, navigasi/CTA penting
memiliki target sentuh minimal 44 piksel, dan scroll-progress mobile tetap di
dalam viewport. FAQ hanya merender jawaban CMS published dari enam kategori;
fallback provider/marketplace dari source tidak lagi menjadi panduan publik.
Privacy, terms, dan return policy memerlukan owner publication, version,
effective date, dan section lengkap. Lifecycle policy owner-only tersedia untuk
draft, preview, schedule, publish, retract, serta immutable rollback. Production
belum memiliki FAQ approved atau policy lengkap, sehingga empty/incomplete
state jujur tampil tanpa legal promise. Loading, partial, unavailable/retry,
withdrawn, deep link, SEO runtime, lazy route, font, dan browser production
desktop/mobile lulus.

Release sebelumnya `20260825-2697be4` memakai source
`2697be48f3bfbc9d4e999c56279533be6a87b17c`. About Us hanya memakai cerita,
warehouse, process, value, media, dan destination dari CMS published. Operator
mengelola urutan, draft,
preview, schedule, publish, retract, serta immutable rollback. Publish menolak
cerita utama yang belum lengkap, ketiadaan story/warehouse, template marker,
dan tujuan eksternal non-HTTPS. Loading, partial, unavailable/retry,
broken/no-media, lazy route, Plus Jakarta Sans/Instrument Serif, dan browser production
desktop/mobile lulus. Production belum memiliki cerita About lengkap, sehingga
preparation state jujur tampil tanpa source-owned claim atau media.

Release sebelumnya `20260825-dead32e` memakai source
`dead32ed0cc30110d8b9b3b2b7d68b10b09cac8e`. Testimonials hanya mempublikasikan entri CMS dengan reviewer,
quote, supported type, source label, dan izin eksplisit. Statistik hanya berasal
dari entri approved; missing exact product/color menghapus CTA dan tidak
memetakan review ke produk lain. Operator mengelola urutan, attribution, sumber
HTTPS, rating opsional, media, destination, consent, serta lifecycle publish
melalui Admin. Loading, partial, empty/error/retry, broken-media, native video,
withdrawn content, lazy route assets, dan browser production desktop/mobile
lulus. Production belum memiliki review approved published, sehingga empty
state tetap jujur dan homepage preview disembunyikan. Commerce tetap
fail-closed.

Release sebelumnya `20260825-8382f7a` memakai source
`8382f7ad3eab33045eadeb79e63c4f4119b30411`. Lookbook memakai CMS published
sebagai authority dan turun ke satu scene dari media milik setiap produk live
ketika belum ada scene published. Operator mengatur judul, story, media, urutan,
serta tujuan exact product/color melalui Admin; visual failure states,
keyboard/reduced motion, cart/detail, dan lazy route assets tetap aktif.

Release sebelumnya `20260825-9abeb53` memakai source
`9abeb533069e476c33a6c099d8975af8df99616e`. Gallery memakai CMS published
sebagai authority dan hanya turun ke media katalog published milik produk
ketika CMS kosong atau unavailable. Category, order, media, destination,
filter, swipe/keyboard, preview, visual failure states, exact product handoff,
dan photos-only homepage tetap aktif.

Release sebelumnya `20260824-9819148` memakai source
`9819148e8ecce8469d7802841007f8cd111c3246`. Our Product memuat seluruh seri
published dari snapshot Laravel, mempertahankan ownership story/media/alt text,
dan menghubungkan warna,
harga, stok, exact-variant cart, serta detail produk. Video tidak dibuat sebagai
placeholder publik; static fallback, loading, error/retry, empty, missing media,
dan sold-out state lulus browser desktop/mobile. Schema
`2026-08-24-our-product-v1` aktif dan route assets dimuat lazy.

Release sebelumnya `20260824-55674a3` memakai katalog Laravel live untuk lima
langkah preferensi dan hanya memberi hasil dari produk/varian yang benar-benar
published, discoverable, berharga positif, dan tersedia. Ranking bersifat
deterministik, memberi alasan yang dapat dipahami, membawa exact variant ke
detail/cart, dapat dibagikan melalui URL, dan hanya menyimpan preferensi tanpa
PII. Loading, error/retry, empty, no-match, relaxation, dan hasil lulus browser
desktop/mobile. Build production memaksa API canonical dan menolak fallback
katalog lokal. Commerce tetap tidak aktif karena readiness masih 30/42 dengan
12 blocker.

Release sebelumnya `20260824-a947ce3` memberi customer flow quote snapshot yang divalidasi
server, payment-to-fulfillment, serta timeline order/pengiriman terpadu.
Operator memiliki shipping command center, packing/weight review, provider
operation journal, pickup/label/tracking foundation, finance ledger,
cancellation guard, incident, stock disposition, dan refund review. Seluruh
provider baru dan COD tetap fail-closed.

Payment action kini berasal dari server untuk state needs-session,
session-expired, ready, pending, completed, failed, expired, support-required,
dan unavailable. Terminal/ambiguous state tidak dapat membuat pembayaran baru;
redirect hanya tersedia ketika session masih boleh dibuka. Fokus/return ke tab
memicu reconciliation segera. Checkout selesai dan Order Status berbagi satu
action card dengan manual refresh, timestamp, loading/error/success live region,
in-flight request lock, safe support payload, dan HTTPS-only redirect. Full
acceptance dan public desktop/mobile smoke lulus tanpa mengaktifkan provider
atau transaksi nyata.

Delivery action kini berasal dari server untuk state not-ready, preparing,
ready-to-ship, in-transit, stale, exception, delivered, cancelled, dan
returned. Event terakhir yang tersimpan menjadi sumber kebenaran; resi,
provider promise, dan exception privat tidak dibuat atau dibocorkan. Storefront
dan panel customer-facing di Admin Shipment Detail menggunakan state yang sama,
sedangkan refresh interval digabung dengan payment dan berhenti pada state
terminal/operator-required. Browser desktop/mobile serta full release gate
lulus tanpa mengaktifkan Shipping Delivery atau mengubah order production.

Customer return creation memakai UUID client yang terikat order dan hash
payload server. Replay yang sama mengembalikan request lama, sedangkan payload
berbeda dengan key yang sama ditolak; order lock, unique constraint, dan outbox
transactional mencegah duplikasi akibat retry atau concurrency. Customer hanya
dapat membatalkan state `requested`, repeat cancel idempotent, dan quantity yang
dibatalkan kembali eligible. Storefront/Admin memakai public return action dan
safe refund state yang sama, tetapi instruksi customer tetap dipisahkan dari
catatan internal dan provider reference. Full release gate, browser dua
viewport, backup, worker, scheduler, dan smoke lulus tanpa memutasi return
production atau mengaktifkan payment/refund provider.

Quote manual/external kini memiliki identitas unik dan immutable untuk setiap
penerbitan. Waktu terbit/kedaluwarsa ikut tersimpan pada snapshot order;
Checkout menyaring quote usang, memblokir submit ketika kedaluwarsa, dan
me-refresh sebelum expiry. Admin melihat courier, service, berat aktual/tagih,
sumber tarif, waktu cek, serta masa berlaku tanpa destination hash atau payload
provider privat. Release lulus 75 storefront test, 317 Laravel test dengan satu
MySQL-only skip dan 2.374 assertion, browser desktop/mobile, build, security,
dependency, backup, worker, scheduler, public smoke, dan operational monitor.

Cart aktif menggunakan exact variant ID, merekonsiliasi harga, stok, media, dan
jumlah setelah katalog Laravel siap, menggabungkan duplikat legacy, serta
mempertahankan sesi ketika API atau storage perangkat gagal. Drawer dan halaman
Cart memiliki parity keyboard/touch, recovery, remove/undo, dan no-overflow.
Checkout/quote server menolak variant ID yang tidak aktif dan memakai published
commercial snapshot; tidak ada order atau inventory production yang diubah pada
acceptance release ini.

Cart menyegarkan katalog setelah reconnect, mendeduplikasi refresh paralel, dan
memverifikasi perubahan lintas tab. Payload lintas tab yang malformed ditolak
tanpa menghapus sesi aktif. Handoff ke customer detail melakukan refresh
authoritative; perubahan harga, stok, atau availability tetap berada pada
Review Cart dengan feedback live sampai pemeriksaan berikutnya bersih. Checkout
production tetap disabled.

Checkout dan idempotent replay kini menetapkan cookie order path-scoped
HttpOnly, Secure, SameSite Lax. Response checkout tidak lagi mengekspos raw
access token/private URL, dan frontend hanya menyimpan order code di
sessionStorage. Token legacy dimigrasikan sekali lalu dihapus. Mutasi berbasis
cookie memerlukan Origin storefront yang diizinkan; signed recovery link
terikat access generation dan tidak berlaku setelah operator melakukan reissue.

## Business model

Direct-to-consumer ecommerce. Margin, shipping subsidy, discount, tax, dan
return economics: `NEEDS CONFIRMATION`.

## Pricing

Product price dan promo final: `NEEDS CONFIRMATION`; dummy catalog tidak boleh
dipublikasikan sebagai fakta.

## Kompetitor

`NEEDS CONFIRMATION`: brand/market competitor set dan evidence. Jangan
mengarang benchmark harga.

## Diferensiasi produk

`PROPOSAL`: product storytelling editorial, streetwear identity, dan
operational integrity dari inventory sampai recovery.

## Brand positioning

Tas streetwear dengan visual hitam-putih/editorial product focus.

## Messaging

- Fokus pada design, material, detail, dan use context yang benar-benar
  disetujui.
- `NEEDS CONFIRMATION`: brand promise dan tagline final.

## FAQ

Enam kategori publik adalah cara order, pengiriman, pembayaran, retur/refund,
produk, dan perawatan. Jawaban hanya tampil setelah diterbitkan melalui CMS;
shipping, payment, return, warranty, material, size, dan care yang belum
disetujui owner tetap tidak boleh dipublikasikan sebagai fakta.

Privacy, terms, dan return policy memiliki lifecycle terpisah dan owner-only.
Dokumen tanpa version, effective date, atau section lengkap tampil sebagai
incomplete, bukan salinan resmi.

## Technical overview

React/Vite storefront dan Laravel/Inertia backend/admin dengan MySQL, Redis,
queue, cron, dan immutable release tooling.

Nginx storefront source `599f19272e3f02c35b0ed654259ca5bad2273ee6`
mempertahankan security header pada HTML dan asset walaupun kedua location
memiliki cache policy sendiri. Kontrak source, exact-main CI, syntax/reload,
public header/cache probe, dan browser desktop/mobile sudah lulus production.

Workflow CI source `b739106018b6a8ddbdccabe3046623ed413ebf5d` memakai
Node 24 untuk tiga jalur build/test, mem-pin 11 action ke commit SHA immutable,
dan menetapkan repository permission read-only. Verifier deployment menolak
floating tag, runtime Node 20, jumlah action/job yang berubah, trigger yang
hilang, atau permission yang melebar. Branch CI `31301386158` dan exact-main CI
`31301462116` lulus empat job tanpa anotasi. Ini adalah hardening CI, bukan
deployment aplikasi atau perubahan runtime production.

## Integrasi

Payment, shipping, SMTP, object storage, analytics, dan support. Production
provider belum terverifikasi lengkap.

Adapter RajaOngkir/Komerce Cost/Delivery dan Komerce Payment sudah berada di
runtime production sebagai kemampuan default-off. Activation tetap menunggu
credential/entitlement, authenticity webhook, sandbox dan controlled-live UAT,
kurir/gudang, finance reconciliation, serta sign-off owner/admin/finance.

## Data yang digunakan

Catalog/product/variant/media, customer, cart, order, inventory ledger,
reservation, payment, shipment, return/refund, promo, CMS, audit, dan privacy
request.

## Risiko dan asumsi

Surface live dapat disalahartikan sebagai checkout aktif; dummy data, provider,
2FA recovery, restore drill, monitoring, dan legal policy adalah blocker.
Residual inheritance security header storefront sudah ditutup; CSP tidak
diubah dalam hardening ini.

Risiko private order access pada long-lived browser storage sudah ditutup oleh
release `20260824-94a54b4`. Ini tidak mengaktifkan checkout atau provider.

Per 10 Desember 2026 readiness software `45/45`, `ready=true`, dan checkout
`COMMERCE_ACTIVE` pada release `20261210-4f13f6a`. J&T EZ production memakai
origin Kartoharjo–Kota Madiun dan mapping 7.285 area. Satu create/cancel API
production sintetis telah lulus. Tracking AWB uji mengonfirmasi created dan
cancelled; pilot fisik dan alur operator end-to-end masih pending. Bukti API
tidak menggantikan
physical UAT. Seller identity/legal-tax serta
batas layanan final tetap residual; `BUSINESS_READY=false`.

## KPI dan success metrics

`PROPOSAL`: PDP-to-cart, checkout completion, payment success, stock
accuracy, fulfillment time, return rate, support rate, repeat purchase, dan
margin. Baseline/target `NEEDS CONFIRMATION`.

## Ide konten pemasaran

Editorial product detail; material/use case; behind-the-operations inventory;
build-in-public readiness.

## Contoh caption

`TODO`: menunggu copy, material, ukuran, dan value proposition final. Jangan
membuat caption produk faktual sebelum data owner tersedia.

## Ide campaign

`ASSUMPTION`: limited drop/editorial launch dapat relevan; mekanisme, stok, dan
urgency harus keputusan owner.

## Sales talking points

Gunakan fakta produk final, fit/material/use case, policy, dan fulfillment;
hindari scarcity atau testimonial palsu.

## Objection handling

Material, ukuran, ongkir, return, dan durability memerlukan data/policy final;
jangan menjawab dengan asumsi.

## Keputusan dan gap

Lihat [GAPS](../../GAPS.md#coyabag).
