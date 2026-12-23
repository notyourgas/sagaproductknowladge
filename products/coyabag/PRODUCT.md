# COYABAG Product Knowledge

## 2026-12-23 — COYABAG, cakupan provinsi untuk voucher

**CONFIRMED / LOCAL_VALIDATED.** Form promo dapat membatasi voucher ke beberapa provinsi tujuan. Checkout memeriksa provinsi dari alamat terverifikasi saat menerapkan kode dan membuat pesanan. Promo tanpa pembatasan tetap berlaku seperti sebelumnya. Kandidat belum dirilis ke produksi. [Source kandidat](https://github.com/notyourgas/coyabag/commit/624b2e02860bc05eac28a9375e63f36cec83e545).

## 2026-12-22 — COYABAG, gratis ongkir melalui voucher

**CONFIRMED / PRODUCTION_ACTIVATED.** Atas arahan Andreas, gratis ongkir otomatis J&T EZ dinonaktifkan melalui konfigurasi produksi pada rilis aktif `20261222-2ee6bdd`. Checkout memakai tarif kurir normal sampai pembeli memasukkan voucher gratis ongkir yang valid. Pembuatan voucher menjadi tanggung jawab owner. [Source rilis](https://github.com/notyourgas/coyabag/commit/2ee6bddcce71dec5bbfde6414817fb5d0018c36e).

## 2026-12-22 — COYABAG, gratis ongkir regional aktif di produksi

**CONFIRMED / PRODUCTION_ACTIVATED.** Atas arahan Andreas, checkout publik COYABAG otomatis memberi ongkir Rp0 untuk J&T EZ ke Jawa Timur, Jawa Tengah, dan Jawa Barat tanpa minimum belanja. Tarif asli kurir tetap tercatat untuk rekonsiliasi. Checkout web produksi dan API tarif sama-sama menunjukkan Rp0 untuk sampel Kota Madiun, Kota Semarang, dan Kota Bandung. Sampel Jakarta Barat tetap Rp13.000. Pengujian berhenti di ringkasan checkout. [Source rilis](https://github.com/notyourgas/coyabag/commit/2ee6bddcce71dec5bbfde6414817fb5d0018c36e) · [CI](https://github.com/notyourgas/coyabag/actions/runs/50965459941).

## 2026-12-22 — COYABAG, gratis ongkir regional J&T EZ

**CONFIRMED / LOCAL_VALIDATED.** Checkout COYABAG menerapkan ongkir Rp0 otomatis untuk J&T EZ ke Jawa Timur, Jawa Tengah, dan Jawa Barat tanpa minimum nominal belanja. Tarif J&T tetap tercatat untuk operasional. Aktivasi produksi masih tertunda. [Source](https://github.com/notyourgas/coyabag/commit/a7e7362de5b569d951c4f2456cb4907224614c44).

## 2026-12-22 — COYABAG, cetak label resmi J&T dari admin

**CONFIRMED / PRODUCTION_ACTIVATED.** Atas permintaan Andreas, detail pengiriman admin kini menyediakan **Cetak Label J&T** setelah AWB memenuhi syarat. Tombol membuka PDF resmi J&T melalui admin. Pengambilan PDF untuk satu AWB yang sudah terbit berhasil diverifikasi dengan sesi Owner di produksi saat status masih siap kirim. [Source rilis](https://github.com/notyourgas/coyabag/commit/60bfd23aac8c6dc1855db7ee8939b49c37186904) · [CI](https://github.com/notyourgas/coyabag/actions/runs/50839352093).

## 2026-12-21 — COYABAG, AWB J&T EZ terbit dari admin produksi

**CONFIRMED / PRODUCTION_ACTIVATED.** Pada uji operasional yang diminta Andreas, admin berhasil menerbitkan satu AWB J&T EZ untuk pesanan yang sudah lunas dan packing terverifikasi. AWB tampil dan tersimpan pada pengiriman. Paket masih siap kirim, dengan serah terima fisik dan tracking perjalanan menunggu pelaksanaan. [Source rilis aktif](https://github.com/notyourgas/coyabag/commit/3c3db7346ece451ae35cb860a068f17aff020a1e).

## 2026-12-21 — COYABAG, QRIS dari CDN produksi dan pembaruan status checkout

**CONFIRMED / PRODUCTION_ACTIVATED.** Checkout mengenali pola URL gambar QRIS dari CDN produksi TokoPay. Kartu pembayaran juga memeriksa status secara berkala saat sesi aktif, sehingga dapat memperbarui konfirmasi tanpa klik manual. Rilis menindaklanjuti temuan Andreas saat uji checkout nyata. CI 4/4, uji browser, pemulihan cadangan, dan kesiapan produksi 45/45 lulus. Konfirmasi setelah pembayaran nyata masih menunggu pembayaran. [Source](https://github.com/notyourgas/coyabag/commit/3c3db7346ece451ae35cb860a068f17aff020a1e) · [CI](https://github.com/notyourgas/coyabag/actions/runs/50737588225).

## 2026-12-21 — COYABAG, rilis gateway untuk QRIS di layar pembayaran

**CONFIRMED / PRODUCTION_DEPLOYED.** Saga Platform mengirim gambar QRIS dan tautan cadangan TokoPay sebagai dua field terpisah. Pemeriksaan kesehatan gateway dari checkout Coya Bag lulus. Rilis terverifikasi tanpa transaksi uang nyata.

**CONFIRMED / PRODUCTION_ACTIVATED.** Checkout Coya Bag `d3965e2` menampilkan QRIS SagaDev langsung di kartu pembayaran jika gateway menyediakan gambar. Tautan bayar tetap tersedia sebagai cadangan. Paket lolos CI 4/4 dan uji browser. Setelah aktivasi Owner, kesiapan checkout produksi lulus 45/45 dan gateway terverifikasi. Pembayaran uang nyata belum diuji pada rilis ini. [Source Saga Platform](https://github.com/notyourgas/sagabook/commit/e3a4a325e03d5f5f2c310f05b613fc2f723e3d7c) · [Source Coya Bag](https://github.com/notyourgas/coyabag/commit/d3965e24b5bd83aeda169fce5d7d87eaa29d1323).

## 2026-12-21 — COYABAG, desain Stitch dan Mini Store di bio

**CONFIRMED / PRODUCTION_ACTIVATED.** Halaman bio memakai acuan Stitch dengan foto editorial, kanal resmi, Mini Store, filter model, pilihan kanal beli, dan tautan Lookbook. [Halaman bio](https://www.coyabag.com/bio) · [Source cb8636f](https://github.com/notyourgas/coyabag/commit/cb8636f23fb3d8788952beb48b0b40faa9d48108).

## 2026-12-20 — COYABAG, halaman bio aktif

**CONFIRMED / PRODUCTION_ACTIVATED.** Halaman tautan publik COYABAG tersedia untuk Shopee, TikTok Shop, WhatsApp CS, dan katalog situs. [Halaman bio](https://www.coyabag.com/bio) · [Source 73914c4](https://github.com/notyourgas/coyabag/commit/73914c49aa5674dcd68f1edf6df991b6520bebcb).

## 2026-12-20 — COYABAG, QRIS di layar pembayaran

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** Kandidat checkout menampilkan QRIS di kartu pembayaran dan menyediakan tautan halaman bayar sebagai cadangan. [Coya Bag](https://github.com/notyourgas/coyabag/commit/0a5c02207da38d23963b1569656a43245dd30b74) · [Saga Platform](https://github.com/notyourgas/sagabook/commit/aae5ba49eac0dc027458d6a56b5e1da6e20d369d).

## 2026-12-20 — COYABAG, rilis aktif dan checkout dipulihkan

**CONFIRMED / PRODUCTION_ACTIVATED.** Storefront dan admin produksi aktif pada versi a9e0564. Checkout QRIS SagaDev aktif dalam uji terbatas dengan batas Rp500.000 per transaksi dan 5 transaksi per hari. Pilot fisik belum dijalankan. [Source a9e0564](https://github.com/notyourgas/coyabag/commit/a9e05647d06c612c0c4b6556c84399ea0a6cb5e1) · [CI](https://github.com/notyourgas/coyabag/actions/runs/49269961877).

## 2026-12-14 — COYABAG, persiapan rilis

**CONFIRMED / PREPARED / NOT_ACTIVATED.** Checkout yang sedang melayani pelanggan menggunakan QRIS SagaDev dalam mode uji terbatas. Status ini belum membuktikan penyelesaian pembayaran baru atau kesiapan transaksi tanpa batas. [Kandidat a9e0564](https://github.com/notyourgas/coyabag/commit/a9e05647d06c612c0c4b6556c84399ea0a6cb5e1) menunggu UAT dan persetujuan rilis agar checkout tetap tersedia. [CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49269961877). Versi aktif tetap bf515ee.

## 2026-12-14 — COYABAG, keranjang dan checkout tahap 5

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** Checkout menampilkan ringkasan yang dapat dibuka di ponsel, rincian varian, alamat serta ongkir sebelum membayar. Total diberi tanda tanpa ongkir sampai tarif tersedia. Pembeli diminta memeriksa ulang tarif yang berubah. [Kandidat a9e0564](https://github.com/notyourgas/coyabag/commit/a9e05647d06c612c0c4b6556c84399ea0a6cb5e1). [CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49269961877). Produksi belum berubah. Langkah berikutnya adalah verifikasi di perangkat fisik dan pilot setelah rilis.

## 2026-12-14 — COYABAG, Lookbook, bantuan dan Mini Store tahap 4

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** Pembeli dapat memilih tas dari foto Lookbook yang terhubung ke varian aktif, membaca panduan koleksi, mencari FAQ terverifikasi dan membuka katalog ringkas di /links. Kanal eksternal ditampilkan dari pengaturan toko. [Kandidat ea1ab66](https://github.com/notyourgas/coyabag/commit/ea1ab667b4a5426eadd30fc617495cf7109be0eb). [CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49262598174). Produksi belum berubah. Langkah berikutnya adalah uji penerimaan di ponsel.

## 2026-12-14 — COYABAG, etalase dan pilihan warna tahap 3

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** Beranda menampilkan kampanye dari konten resmi dan pilihan model berdasarkan warna. Di koleksi dan detail produk, harga, persentase hemat dan ketersediaan mengikuti varian. Keranjang memakai ID varian dan menolak penambahan melebihi stok. [Kandidat d626858](https://github.com/notyourgas/coyabag/commit/d626858e167ff39fa916bc2684462d7c89e2e811). [CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49240446860). Produksi belum berubah. Langkah berikutnya adalah uji penerimaan di ponsel.

## 2026-12-14 — COYABAG, editor produk ponsel tahap 2

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** Di ponsel, operator melihat foto atau contoh warna, SKU, harga, berat dan saldo per varian. Tautan media membuka warna yang dipilih. Tinjauan publikasi mengarahkan operator ke bagian yang perlu diperbaiki. [Kandidat 08fb465](https://github.com/notyourgas/coyabag/commit/08fb46581b592cf0b9939cf5f79c2fa344ffcf66). [CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49220488074). Produksi belum berubah. Langkah berikutnya adalah uji penerimaan di ponsel.

## 2026-12-14 — COYABAG, perbaikan media editor tahap 1

**CONFIRMED / LOCAL_VALIDATED / NOT_DEPLOYED.** Editor produk menampilkan sampul, foto umum dan foto warna sebelum operator membuka pengelola lengkap. Pratinjau bisa diperbesar dan dicoba ulang tanpa kehilangan input. [Kandidat 5a69537](https://github.com/notyourgas/coyabag/commit/5a695371cba2a17418d41ad03a6d79eb3f58ba55). [Empat pemeriksaan CI lulus](https://github.com/notyourgas/coyabag/actions/runs/49142109805). Produksi belum berubah. Aktivasi dan verifikasi langsung masih diperlukan.

## 2026-12-14 — COYABAG, dashboard produk aktif

**CONFIRMED / PRODUCTION_ACTIVATED.** Operator dapat mencari dan memfilter produk, membuka stok varian serta meninjau pilihan massal sebelum publikasi. Alur inventori dan persetujuan tetap mengikuti hak akses akun. Produksi menjalankan [20261213-bf515ee](https://github.com/notyourgas/coyabag/commit/bf515eedd83820b7f9cfb1ee6560861f02d215fc). Checkout aktif dengan 45/45 pemeriksaan lulus. Uji pembayaran QR baru dan pilot pengiriman fisik J&T masih terbuka.

## 2026-12-13 — COYABAG, checkout kembali aktif

**CONFIRMED.** Rekonsiliasi pembayaran selesai dan reservasi stok dilepas. API publik mengonfirmasi `COMMERCE_ACTIVE` pada rilis `20261210-4f13f6a` dengan kesiapan 45/45. Konfigurasi host QRIS diperbarui. Uji pembayaran baru masih terbuka. Kandidat admin `bf515ee` sudah terpasang di direktori rilis terpisah, dengan 739 tes lulus, satu dilewati dan pemulihan database terverifikasi. Pemeriksaan kandidat mencapai 43/45. Aktivasi menunggu bukti UAT dan persetujuan rilis yang terikat ke kandidat.

## 2026-12-13 — COYABAG, aktivasi tertunda

**CONFIRMED.** Pemeriksaan production sebelum deploy menunjukkan checkout terblokir pada rilis aktif `20261210-4f13f6a`. Rekonsiliasi pembayaran masih terbuka. Paket `bf515ee` sudah terverifikasi di direktori staging server. Pergantian rilis belum dilakukan. Verifikasi ulang kesiapan production setelah rekonsiliasi, lalu lengkapi UAT dan persetujuan untuk rilis baru.

## 2026-12-13 — COYABAG, penutupan regresi browser produk dan varian

**CONFIRMED / LOCAL_VALIDATED / CI_VERIFIED.** Kedua tes browser produk dan varian lulus dengan data sintetis di desktop dan seluler. Empat job CI lulus pada commit yang sama. Kandidat lokal `v1.0.0-rc.2026121307` lulus pemeriksaan manifest dan checksum. Perubahan mencakup dua skrip pengujian dan satu laporan. Sidik digital build dan lockfile sama dengan kandidat tahap 6 sebelumnya. UAT operator bisnis, pemeriksaan rilis aktif dan pemulihan sebelum rollout, serta pilot fisik J&T masih terbuka. Kandidat belum dideploy. [Source bf515ee](https://github.com/notyourgas/coyabag/commit/bf515eedd83820b7f9cfb1ee6560861f02d215fc). [CI kandidat](https://github.com/notyourgas/coyabag/actions/runs/49012244454).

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

Source [`fa369d31ab457287c86c4e36658829a1c6dccfda`](https://github.com/notyourgas/coyabag/commit/fa369d31ab457287c86c4e36658829a1c6dccfda), branch `codex/coyabag-admin-editor-20261212`, pushed. Baseline tahap2 `d6b3317b11c7231f16bd9fd864982f857e0cf4db`. Laporan `docs/admin-editor-stage3-20261212/README.md`.

## 2026-12-11 - COYABAG tahap 2: katalog, preview varian dan selection massal

**CONFIRMED — CI_RELEASE_BLOCKED.** [CI exact d6b3317](https://github.com/notyourgas/coyabag/actions/runs/48830582962) selesai: Frontend QA, Cart Browser QA dan MySQL lulus; MySQL 651 tests / 6.172 assertions. Backend QA berhenti pada audit dependency Composer existing sebelum build/suite SQLite. Gate tidak diabaikan; seluruh CI belum hijau dan kandidat belum siap rilis. Detail dependency tidak dimuat di knowledge publik.

**CONFIRMED — IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED.** Andreas meminta tahap 2 daftar produk, ekspansi varian, filter dan selection massal. Katalog kini memakai tabel parent/preview desktop dan kartu mobile dengan satu sumber props server. Preview maksimal enam varian per parent memperlihatkan SKU, status, harga/berat efektif dan saldo fisik/reservasi/karantina/tersedia; sisa varian melalui tautan existing. Search nama/slug/SKU, antrean status/perlu-tindakan, empat sort existing dan paginasi15 tetap terikat URL. Konteks filter/page/ekspansi kembali dari header editor/varian; navigasi lama di isi form belum seluruhnya dimigrasi.

Selection mengikuti aksi terpilih dan eligibility server, terbatas item eligible terlihat pada halaman aktif, native indeterminate dan maksimum25 menurut kontrak. Filter/page/aksi berubah membersihkan pilihan dengan feedback. Dialog membekukan revision/context yang ditinjau; satu POST memakai transaksi bulk existing. Stale/error mempertahankan pilihan, fokus error di dialog dan wajib review ulang, tanpa retry otomatis atau partial success client. View-only tidak memperoleh selection/CTA write/context mutasi; error katalog menampilkan hitungan tidak tersedia.

Build, 10 tes Node serta 18 tes fitur/286 assertions lulus. Smoke browser desktop,360/390/1024px mencakup search/select-all/indeterminate, pagination reset, expand6/8, return context, no-results, stale rejection lalu review ulang dan publish/archive pada database sintetis. Dataset77 produk/616 varian memverifikasi service query<=8 dan payload read-model page15/90preview<100KB. Service katalog masih membaca seluruh katalog untuk summary/readiness sebelum paginasi; DTO baru page-bound dan tanpa N+1, bukan klaim arsitektur SQL page-only.

Tidak ada deploy, migration, perubahan endpoint/permission server, kode write bulk, provider J&T atau payment flag. Production tidak diverifikasi ulang dan BUSINESS_READY tidak dinaikkan. Tahap2 selesai terbatas scope di atas; tahap3–5, full UAT checkout/operator dan pilot fisik tetap terbuka. Dependency release blocker tahap1 belum diremediasi; lockfile tetap.

Source [`d6b3317b11c7231f16bd9fd864982f857e0cf4db`](https://github.com/notyourgas/coyabag/commit/d6b3317b11c7231f16bd9fd864982f857e0cf4db), branch `codex/coyabag-admin-catalog-20261211`, pushed. Laporan pada `docs/admin-catalog-stage2-20261211/README.md`; baseline tahap0–1 `e679a73cfc643b00193ed8df65a7e2bc7921c332`.

## 2026-12-11 - COYABAG tahap 0–1: acuan terkoreksi dan fondasi admin

**CONFIRMED — CI_RELEASE_BLOCKED.** CI exact code `5e21b14c11f6190024789e4e18870f5ca604d796`: Frontend QA, Cart Browser QA dan MySQL lulus (646 tests / 6.075 assertions); Backend QA berhenti pada audit dependency Composer existing sebelum build/suite SQLite. Lockfile tidak berubah pada fondasi ini. Seluruh CI belum hijau; perlu dependency remediation dan pengujian ulang sebelum release. Laporan final source [`e679a73cfc643b00193ed8df65a7e2bc7921c332`](https://github.com/notyourgas/coyabag/commit/e679a73cfc643b00193ed8df65a7e2bc7921c332) hanya menambah hasil CI, tanpa perubahan runtime. Production tetap tidak berubah.

**CONFIRMED — IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED.** Andreas mengotorisasi tahap 0 koreksi acuan dan tahap 1 fondasi komponen/navigasi. Status terbaru ini menggantikan IMPLEMENTATION_NOT_STARTED pada catatan review sebelumnya; riwayatnya tetap disimpan. Stitch melaporkan koreksi 14 layar unik; pemeriksaan mandiri mengonfirmasi S19 all-or-none/eligibility/blocked CTA dan thumbnail Silver S06 tampil. Kontrak dan fixture demo dibekukan. Komponen button, badge, panel, field, feedback, data state, tabel dan dialog tersedia pada UI Kit internal existing. Skin katalog dengan header gelap/sidebar putih dan navigasi editor desktop/mobile termasuk Pengiriman diterapkan pada Form/Variants/Media; menu global berizin tetap tersedia. Font lokal dibundel dengan preload yang valid.

Build admin, 5 tes navigasi, 13 tes fitur (189 assertions), pemeriksaan browser desktop/360/390/1024 px, Escape/focus return dan persistensi sidebar lulus pada lingkungan disposable sintetis. Ini bukan full regression atau audit seluruh interaksi desain. Endpoint/schema/permission server tidak berubah. Production tidak dideploy atau diverifikasi ulang; tidak ada mutasi data bisnis, provider J&T atau payment flag. BUSINESS_READY tidak dinaikkan; UAT checkout/operator dan pilot fisik tetap terbuka. Tahap 2 katalog/selection, tahap 3 editor, tahap 4 varian/media dan tahap 5 publikasi/inventori belum selesai. Advisory build tooling existing memerlukan follow-up dependency sebelum rilis; detail kerentanan tidak dimuat publik.

Source [`5e21b14c11f6190024789e4e18870f5ca604d796`](https://github.com/notyourgas/coyabag/commit/5e21b14c11f6190024789e4e18870f5ca604d796), branch `codex/coyabag-admin-foundation-20261211` (pushed); baseline aplikasi `4f13f6af60a547eb60e8db273e15c10dd9fb7657`.

## 2026-12-11 - Hasil Stitch COYABAG direview dan strategi implementasi disiapkan

**CONFIRMED.** Andreas menyatakan hasil desain sudah dibuat di Stitch dan meminta review serta strategi implementasi. Project COYABAG beserta rangkaian 27 layar hasil generate ditemukan; sampel katalog, editor, varian, media, publikasi, inventori, batch dan mobile diperiksa, serta ekspor source S02 dianalisis. Temuan mencakup narasi batch berurutan yang bertentangan dengan transaksi atomik existing, produk tayang yang tidak eligible untuk batch publish, select-all di luar hasil filter, serta karantina dan approval inventori yang perlu dipertahankan. Ini temuan desain/prototype, bukan bug production baru yang telah dieksekusi. **PROPOSAL.** Strategi mem-port desain ke Laravel/Inertia/React existing melalui tujuh tahap, 24 pekerjaan dan pemetaan28 ID ke komponen/state; S03 menjadi state ekspansi S02. Prioritas koreksi perilaku diikuti fondasi komponen/katalog, editor, varian/media, publikasi/inventori, QA/UAT dan rencana rilis. Status DESIGN_REVIEWED_WITH_FINDINGS / IMPLEMENTATION_NOT_STARTED. Tidak ada edit/generation Stitch baru, implementasi aplikasi, deploy, perubahan data bisnis atau aktivasi provider pada review ini. Tidak mengklaim seluruh layar lolos QA, source27 layar tersedia, atau runtime diverifikasi ulang. UAT checkout/operator serta pilot fisik J&T tetap terbuka; BUSINESS_READY tidak dinaikkan. Provenance strategi [`9fd89ac92e94848f8f06a402c3d1d73755769620`](https://github.com/notyourgas/coyabag/tree/9fd89ac92e94848f8f06a402c3d1d73755769620/docs/admin-stitch-implementation-strategy-20261211), branch `codex/coyabag-stitch-implementation-strategy-20261211`; kontrak aplikasi dibaca pada `4f13f6af60a547eb60e8db273e15c10dd9fb7657`. OPEN: koreksi kontrak pada slice terkait, review visual client bila diperlukan, lalu implementation branch dan pengujian terikat kandidat saat pekerjaan implementasi diminta.

## 2026-12-11 - Brief redesign admin produk COYABAG untuk Stitch

**CONFIRMED.** Andreas meminta paket redesign area admin untuk pengelolaan produk berdasarkan video Seller Center yang diberikan client. Fokus pekerjaan beralih ke persiapan desain; uji checkout sampai fulfillment belum dilanjutkan. **PROPOSAL.** Paket menyusun 28 spesifikasi layar dan prompt desktop/mobile, design system, kontrak 40 field, pemetaan 25 kemampuan, 76 kriteria review, alur prototype dan board lokal. Pola tabel produk, ekspansi varian serta editor dengan navigasi bagian diadaptasi dari referensi. Stok tetap melalui transaksi inventori; penyimpanan data kerja dan publikasi katalog dibedakan. Status dokumen DESIGN_HANDOFF_READY; IMPLEMENTATION_NOT_STARTED. Belum ada project atau layar yang digenerate di Stitch. Tidak ada deploy, perubahan runtime, inventori, pesanan, pembayaran atau konfigurasi J&T pada pekerjaan ini. Status production terakhir tercatat tetap terpisah dari proposal desain; BUSINESS_READY tidak dinaikkan. Paket source [`f2e13747eb9a2010f06fdfa4728aa8e783f13888`](https://github.com/notyourgas/coyabag/tree/f2e13747eb9a2010f06fdfa4728aa8e783f13888/docs/admin-products-stitch-20261211), branch `codex/coyabag-admin-stitch-redesign-20261211`, berbasis kontrak aplikasi `4f13f6af60a547eb60e8db273e15c10dd9fb7657`. OPEN: review client atas S02 katalog, S06 editor dan S08 matriks varian; kemudian generation bertahap di Stitch dan implementasi sesuai gap backend. UAT checkout/operator serta pilot fisik J&T tetap terbuka.

## 2026-12-10 - Tracking resi uji J&T production mengonfirmasi pembatalan

**CONFIRMED / PRODUCTION_TRACKING_CREATED_CANCELLED_VERIFIED / PRODUCTION_ACTIVATED; BUSINESS_READY=false.** Pemeriksaan ulang pukul 18.08 WIB terhadap AWB sintetis yang sama kini menerima riwayat tracking production. Dua event terbaca: resi dibuat pukul 17.41.06 WIB dan pengiriman dibatalkan di J&T pukul 17.41.07 WIB. Dengan demikian pembatalan terkonfirmasi melalui respons cancel API sebelumnya serta riwayat tracking vendor. Satu request tracking dikirim; tidak ada create/cancel ulang, pickup atau mutasi data bisnis. Runtime tetap `20261210-4f13f6a`, source `4f13f6af60a547eb60e8db273e15c10dd9fb7657`. Bukti ini terbatas pada event created/cancelled untuk kiriman API uji prepaid/dropoff; pilot paket fisik, alur operator end-to-end, tracking perjalanan/delivery dan kasus 8/12 tetap terbuka. Waktu pemeriksaan tidak dipakai sebagai ukuran pasti keterlambatan propagasi tracking.

## 2026-12-10 - Uji create dan cancel J&T production berhasil

**CONFIRMED / PRODUCTION_CREATE_CANCEL_VERIFIED / PRODUCTION_ACTIVATED; BUSINESS_READY=false.** Atas instruksi Andreas, adapter live COYABAG membuat satu kiriman API sintetis di J&T production dan langsung membatalkannya sebelum dropoff. Create mengembalikan HTTP 200, status Sukses serta AWB; cancel mengembalikan HTTP 200 dan Sukses untuk referensi order yang sama. Hanya satu request create dan satu cancel dikirim. Origin dan tujuan menggunakan gudang COYABAG sendiri di Kartoharjo–Kota Madiun, prepaid EZ/dropoff tanpa COD/asuransi. Payload memakai model transient di memori dan factory/client aplikasi yang sedang aktif; tidak membuat pesanan belanja customer atau row shipment operasional pada database COYABAG, tidak mengubah inventory/pembayaran dan tidak meminta pickup. Tracking AWB uji belum tersedia saat diperiksa sebelum maupun sesudah cancel; kelulusan pembatalan berasal dari respons cancel vendor yang cocok, bukan riwayat tracking. Runtime tetap release `20261210-4f13f6a`, source `4f13f6af60a547eb60e8db273e15c10dd9fb7657`; health, dua worker dan readiness 45/45 tetap lulus. Pilot paket fisik, tracking AWB nyata yang tersedia, alur operator end-to-end serta kasus 8/12 masih terbuka.

## 2026-12-10 - COYABAG mengaktifkan J&T production dari Kartoharjo Madiun

**CONFIRMED / CI_VERIFIED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / COMMERCE_ACTIVE; BUSINESS_READY=false.** Storefront, API dan admin kini memakai immutable release `20261210-4f13f6a`, source `4f13f6af60a547eb60e8db273e15c10dd9fb7657` pada branch `codex/coyabag-jnt-account-contract`. J&T EZ menjadi sumber ongkir checkout serta provider order/tracking; delapan field credential tersimpan terenkripsi pada AdminSettings live. Sebanyak 7.285 area resmi versi `mapped-20261123` aktif, mencakup 38 provinsi dan 514 kota/kabupaten. Andreas memilih gudang live Kartoharjo–Kota Madiun untuk production, menggantikan origin Taman khusus pengujian; kode origin `MDN / MDN001`, origin tarif `MADIUN`. Scope tetap prepaid tanpa COD/asuransi, dengan dropoff. Pencarian tujuan bertanda tangan dan dua cek ongkir melalui API publik berhasil memakai J&T; tracking negatif menolak referensi sintetis tidak valid. Tidak ada order, AWB, create/cancel shipment production atau pembayaran nyata dibuat saat verifikasi. Readiness software 45/45 dan checkout aktif; uji paket fisik, create/cancel production dan tracking paket nyata masih pending. Rollback dipertahankan pada release `20260917-a386c42`, source `a386c427090fe882d884a1da495249613061196b`.

## 2026-12-09 - COYABAG memverifikasi akses production J&T

**CONFIRMED / PRODUCTION_ACCESS_VERIFIED_READ_ONLY / LOCAL_VALIDATED / CI_VERIFIED / IMPLEMENTED_NOT_DEPLOYED.** J&T menyatakan pengisian test case sesuai dan membuka akses production pada 9 Desember. Menu Production Credentials serta endpoint resmi diverifikasi pada portal terautentikasi. Delapan nilai credential disimpan sebagai hidden fields di item Bitwarden tersendiri dan lolos readback. Adapter COYABAG menerima dua tarif production dari Madiun dan penolakan satu referensi tracking sintetis tidak valid. Tidak ada create/cancel production atau pembacaan AWB customer nyata. Source `4f13f6af60a547eb60e8db273e15c10dd9fb7657`, branch `codex/coyabag-jnt-account-contract`, memisahkan base URL cancel dari order dan memperbarui empat paket backend. Audit dependensi turun dari 28 advisori menjadi nol; 719 tes backend lulus, satu dilewati, dengan 6.641 assertion. Storefront/backend live tetap release `20260917-a386c42`; provider J&T aplikasi belum diaktifkan.

## 2026-12-09 - COYABAG melengkapi pengujian sandbox J&T dari Madiun

**CONFIRMED / SANDBOX_VERIFIED / AWAITING_JNT_REVIEW / IMPLEMENTED_NOT_DEPLOYED.** Dua belas skenario test case J&T lulus dengan respons sandbox aktual dari origin Taman–Kota Madiun, meliputi empat tujuan order, prepaid tanpa asuransi/COD, penolakan orderid duplikat, tracking valid/tidak valid, dua cek tarif dan pembatalan. Kasus 2/4 tidak berlaku sesuai scope yang dikonfirmasi Andreas; kasus 8/12 ditunda atas instruksi Andreas dan belum dianggap lulus atau mendapat waiver J&T. Enam order sintetis dibuat dan seluruhnya dibatalkan setelah tes. Source adapter aplikasi `aa7b3f2ad1080907137346533dc0187e8409fc1f`; laporan source `0260e8575b60d005d799898533e8a737796bb9d3` pada branch `codex/coyabag-jnt-account-contract`. Dokumen hasil sudah diisi dan belum dikirim ke J&T. Akses production tetap menunggu verifikasi vendor.

## 2026-12-01 - Mapping J&T diuji dari checkout hingga fulfillment

**CONFIRMED / LOCAL_VALIDATED / CI_VERIFIED / IMPLEMENTED_NOT_DEPLOYED.** Tahap kedua memakai 7.285 area resmi, 38 provinsi dan 514 kota/kabupaten pada database pengujian terisolasi. Alur pencarian tujuan, ongkir dari Taman–Kota Madiun, checkout, packing, resi, dispatch, tracking dan pembatalan lulus dengan respons J&T simulasi. Snapshot ongkir/order kini menyimpan versi serta kode area J&T sehingga pergantian mapping tidak mengubah tujuan order lama. Kode pos tetap wajib diisi pelanggan karena file resmi tidak memuatnya. Source `aa7b3f2ad1080907137346533dc0187e8409fc1f`, branch `codex/coyabag-jnt-account-contract`. Aktivasi dan acceptance provider production masih terbuka.

## 2026-11-30 - COYABAG menyelesaikan pembaruan dependensi kandidat J&T

**CONFIRMED / LOCAL_VALIDATED / CI_VERIFIED / IMPLEMENTED_NOT_DEPLOYED.** Tahap pertama integrasi J&T selesai pada kandidat COYABAG. Audit Composer turun dari 47 advisori pada delapan paket menjadi nol. Sembilan paket diperbarui dan satu polyfill bawaan ditambahkan sesuai penyelesaian dependensi. Backend QA, Frontend QA, Cart Browser QA, dan MySQL 8 Integration lulus pada source yang sama. Tes lokal terfokus lulus 34 skenario dengan 175 assertion. Preview mapping tetap menghasilkan 7.285 baris valid dan nol error. Source `506fdd10a675dbfce3eeefb62e396a2c0bdf4df3` pada branch `codex/coyabag-jnt-account-contract`.

## 2026-11-25 - Mapping kecamatan J&T COYABAG lolos preview

**CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED.** Mapping cakupan resmi J&T berisi 7.299 baris untuk 38 provinsi dan 514 kabupaten/kota. Setelah 14 duplikat persis disisihkan, 7.285 baris unik lolos preview dengan nol error. Pembaca mendukung beberapa kecamatan lokal yang memakai satu kode area J&T dan mapping tingkat kecamatan dengan kode pos dari alamat pelanggan. Tes terfokus lulus 18 skenario dan 67 assertion. Source `f4086b338462990bbea368472dad65273f7f7242` pada branch `codex/coyabag-jnt-account-contract`. CI kandidat menemukan temuan pada audit dependensi backend. Penyelesaian temuan audit masih menjadi blocker rilis.

## 2026-11-17 - COYABAG memverifikasi empat API J&T di sandbox

**CONFIRMED / SANDBOX_VERIFIED / IMPLEMENTED_NOT_DEPLOYED.** J&T mengonfirmasi cek ongkir EZ, pembuatan resi, tracking, dan pembatalan kiriman sintetis dari server COYABAG. Aktivasi produksi menunggu akses produksi dari J&T, mapping gudang Madiun dan kecamatan, serta uji alur checkout dan fulfillment. Source `160e98dfb396bc8ff5e58ea69ce531dfd753835d` pada branch `codex/coyabag-jnt-account-contract`.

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

Updated: 20 September 2026
Evidence status: production deployed + production activated + public orders open

## Tujuan dokumen

Menjadi ringkasan fakta kanonik COYABAG dan memisahkan surface live dari
commerce activation. Detail berada di [DOSSIER](DOSSIER.md); keputusan owner
berada di [GAPS](../../GAPS.md#coyabag).

## Konteks

Storefront, API, admin, dan checkout publik live. Release 16 September 2026
menetapkan DM Instagram `@coyabag` sebagai customer care resmi dengan jam
layanan hari kerja 09.00-17.00 WIB dan ekspektasi balasan pada jam kerja.
Per 10 Desember 2026, ongkir checkout dan otomasi order/tracking memakai J&T EZ
dari gudang Kartoharjo–Kota Madiun. Cakupan mengikuti mapping aktif dan tarif
yang dikonfirmasi provider; pilot paket fisik production masih pending.

## Ringkasan

COYABAG adalah ecommerce tas streetwear dengan storefront React/Vite dan backend
operasional Laravel/Inertia.

Visual direction storefront: streetwear, hitam-putih, editorial product focus,
dengan Instrument Serif untuk display dan Plus Jakarta Sans variable self-hosted
untuk seluruh UI/body storefront serta admin; wordmark COYABAG tetap memakai
font logo resminya.

Detail Pengiriman production memakai review dialog sebelum membuat order
provider, menyerahkan paket ke kurir, atau membatalkan shipment. Operator
memeriksa fakta shipment/order, dampak provider dan stok, alasan pembatalan,
serta acknowledgement. Server menolak versi shipment lama sebelum panggilan
pembatalan provider. Exact source
`a96d1a90a708dff917fb7b006dff3187f699d9af` aktif pada immutable release
`20260901-a96d1a9`, dengan rollback `20260901-32d3419`.

Payment Detail production memakai review dialog terukur untuk approve,
clarification, dan reject. Operator melihat dampak keputusan, identitas bukti,
status pesanan, catatan, dan acknowledgement; server menolak tab lama ketika
payment, bukti, atau status pesanan sudah berubah. Exact source
`a84966925bb1ce4f9f22658362002e8e9b9d6b1d` aktif pada immutable release
`20260901-a849669`, dengan rollback `20260901-d09960c`.

## Target pengguna

- Customer fashion/streetwear.
- Owner/admin COYABAG.
- Operator order, inventory, payment, shipping, return, content, dan support.

## Surface production

- Storefront: `https://www.coyabag.com`
- API: `https://api.coyabag.com`
- Admin: `https://admin.coyabag.com`

Semua surface live. Checkout publik aktif melalui SagaDev Managed Gateway dan
shipping J&T EZ; health/readiness tetap fail-closed bila provider atau gate
produksi turun.

## Fitur storefront

- Homepage, shop, product detail, gallery, testimonial, lookbook, about, FAQ,
  privacy, terms, dan return policy.
- Variant/color, gallery, product specification, review, related products.
- Search, cart, wishlist, checkout UI.
- Responsive desktop/mobile.
- Canonical metadata, OpenGraph, Twitter image, robots, sitemap, dan structured
  data.

## Fitur backend/admin

- Detail retur mengarahkan keputusan item karantina ke antrean Inventory yang
  guarded. Restock atau disposal memerlukan review dampak, alasan, recent-auth,
  ledger append-only, dan audit trail; aksi langsung dari detail retur dihapus.
- Privacy Operations dengan review terstruktur, validasi, dan acknowledgement;
  Security Events dengan summary/filter/pagination; Activity audit dengan
  filter bernama, reset/empty recovery, dan detail panjang responsif.
- Support Access sementara dengan summary pending/active/history, konteks
  requester/scope/expiry, dan review approve/revoke ber-acknowledgement tanpa
  perubahan role permanen.
- Approval maker-checker dengan ringkasan antrean, expiry/SLA, status expired,
  pagination, alasan keputusan terkunci, serta review approve/reject yang
  memerlukan acknowledgement dan mencatat audit note.

- Admin session auth, RBAC, 2FA foundation, audit.
- Order, product, variant, inventory ledger, reservation.
- Payment, reconciliation, refund, return.
- Shipping, promo, CMS, customer, report.
- Privacy request, invoice, notification outbox, health.
- MySQL/Redis/queue/cron dan immutable release tooling.

## Status saat ini

Delivery: `PRODUCTION_DEPLOYED`. Activation: `PRODUCTION_ACTIVATED /
COMMERCE_ACTIVE / READY_FOR_PUBLIC_ORDERS`. Business readiness:
`BUSINESS_READY=false` karena residual bisnis di bawah masih terbuka.

- Storefront, API, dan admin sudah live di Hostinger.
- Runtime aktif memakai exact source
  `4f13f6af60a547eb60e8db273e15c10dd9fb7657` pada immutable release
  `20261210-4f13f6a`; rollback langsung `20260917-a386c42` memakai source
  `a386c427090fe882d884a1da495249613061196b`.
- J&T EZ production aktif sebagai sumber tarif checkout dan provider
  order/tracking. Mapping resmi versi `mapped-20261123` memuat 7.285 area aktif;
  gudang production Kartoharjo–Kota Madiun memakai `MDN / MDN001`.
  Scope prepaid/dropoff tanpa COD/asuransi. Credential tersimpan terenkripsi.
- Dua probe ongkir API publik dan tracking negatif lulus. Tampilan J&T dan
  total ongkir diperiksa di checkout desktop/mobile tanpa membuat pesanan.
  Uji satu create/cancel API production sintetis kini lulus dengan referensi
  sama dan AWB diterima. Tracking AWB uji kini mengonfirmasi event created
  dan cancelled. Alur operator end-to-end dan paket fisik masih pending;
  kasus 8/12 tetap ditunda.
- Soft Gallery Wave 1-6 aktif pada storefront. Katalog memakai komposisi editorial
  yang responsif, filter drawer mobile, Quick View, dan status stok per warna.
  Quick View membaca label stok dari selection server-authoritative sehingga
  varian tersedia tidak lagi keliru ditampilkan sebagai `Stok habis`.
- Product Detail mobile kini memakai galeri dengan proporsi stabil, judul
  maksimal 40 piksel, tombol simpan ringkas, susunan warna lalu jumlah secara
  vertikal, serta modal foto layar penuh dengan kontrol minimal 44 piksel.
  Guard browser memeriksa komposisi tersebut pada viewport 360 dan 390 piksel,
  bukan hanya ketiadaan overflow.
- Finalisasi mobile production mencakup storefront, Product Detail, sticky
  commerce CTA, footer accordion, checkout, admin, dan auth. Plus Jakarta Sans
  tetap aktif; kontrol kritis pada 360/390 piksel minimal 44 piksel tanpa
  horizontal overflow, overlap, page error, atau respons 5xx.
- Form detail checkout publik dimulai tanpa data identitas atau tujuan bawaan.
  Nama, nomor WhatsApp, email, tujuan, provinsi, kecamatan, alamat, dan kode pos
  hanya berasal dari pilihan atau input pelanggan; panduan memakai placeholder
  netral seperti `Nama Anda` dan `Nomor WhatsApp Anda`.
- Halaman pembayaran menampilkan QRIS provider yang tervalidasi langsung di
  dalam checkout/status pesanan, beserta countdown server. Tautan ukuran penuh
  tetap tersedia sebagai fallback; status lunas hanya berasal dari konfirmasi
  provider ke server, bukan dari membuka atau memindai gambar.
- Kanal customer care resmi adalah DM Instagram `@coyabag`. Jam layanan adalah
  hari kerja 09.00-17.00 WIB; ekspektasi publiknya adalah DM dibalas pada jam
  kerja. Storefront tidak menjanjikan SLA maksimum yang belum disetujui.
- Readiness software exact release `45/45`, acceptance software `15/15`,
  dan tiga sign-off legacy release tercatat dengan basis regression exact
  candidate, sandbox, probe read-only dan domain base yang tidak berubah.
  Catatan evidence membedakan software acceptance dari physical UAT yang
  belum dijalankan. Pemeriksaan keamanan hanya baseline delta; audit mendalam
  tidak diminta. SagaDev Managed Gateway verified; dua worker dan scheduler aktif.
- Native Linux/PHP 8.5 lulus 719 tes backend, satu expected skip, 6.641
  assertion; empat job CI exact source lulus termasuk MySQL 8 integration.
  Build source/storefront/admin, 2.496 file/aset, encrypted backup/offsite,
  isolated MySQL restore, migration additive serta impor area terverifikasi.
  Rilis mengubah schema mapping dan provider configuration, tanpa membuat
  order/payment/shipment production atau mengubah inventory customer.
- Operator dapat mengganti foto produk atau varian pada posisi media yang sama.
  File baru divalidasi dan staged sebelum transaksi; variant, urutan, serta
  primary state dipertahankan, sedangkan storefront tetap memakai snapshot
  publik lama sampai produk diterbitkan ulang.
- Pengiriman massal melakukan preflight seluruh pilihan sebelum mutasi pertama.
  Retry bersifat idempoten: shipment yang sudah dikirim dilewati dan hanya item
  yang masih siap yang diproses, dengan ringkasan race/partial yang eksplisit.
- Satu kasus historis barang sudah diserahkan tetapi payment gagal dicatat
  sebagai `order_write_off` yang auditable. Pencatatan tidak mengubah stok,
  status payment, atau status order dan aman diulang tanpa audit ganda.
- Storefront memulihkan komposisi editorial campaign yang diterima sebelumnya
  tanpa memutus media CMS, katalog, varian, stok, atau publish dari dashboard.
  Motion tetap tersedia dengan reduced-motion; consent pertama kini modal
  berfokus dan galeri mobile memberi area target aman tanpa overflow.
- Integrasi storefront tidak lagi meminta content key global
  `campaign_landing` yang tidak didukung API; fallback campaign tetap hanya
  digunakan pada route yang memang membutuhkannya. Plus Jakarta Sans kini aktif
  dan terverifikasi pada seluruh UI/body storefront serta admin; Instrument
  Serif tetap dipakai untuk display editorial.
- Snapshot 8 September 2026 pada release `20260908-1870383` pernah mencapai
  readiness `45/45` dan `COMMERCE_ACTIVE` melalui governance sole-owner. Bukti
  tersebut historis dan tidak menggantikan UAT/sign-off exact release terbaru.
- SagaDev Managed Gateway controlled trial sudah terhubung melalui Saga
  Platform release `20260828203505-bec577e`, exact source
  `bec577ec407c2fc8693ffea4cbb7c2adb5f70040`, dengan rollback
  `20260824104557-65f9ff4`. Satu instalasi dan satu service account scope minimum
  aktif; signed readiness serta callback fail-closed lulus. Batas trial adalah
  Rp500.000 per transaksi dan lima payment intent baru per hari.
- Readiness COYABAG pada release historis ini 42/42 (100%). Owner 2FA dan
  privacy/retention policy versi `2026.08-v1` sudah aktif, terverifikasi, dan
  disetujui dengan fingerprint yang cocok. Kebijakan publik memuat delapan
  bagian; audit tetap `report_only` dan tidak menghapus record.
- Launch UAT 15 langkah dan release sign-off sudah lulus. Readiness gate tetap
  enforced dan keputusan runtime adalah `COMMERCE_ACTIVE`.
- Release historis `20260901-d09960c` dengan exact material source
  `d09960c2b71c23fa3fbdeaccf5c8e75c4596f486` melayani production;
  rollback langsung `20260901-16922ab` tersedia dan readiness lulus 42/42.
  Indeks Pengaturan menampilkan ringkasan faktual, pencarian, empat kategori
  tugas, empty/reset state, serta badge approval pada lima bagian sensitif.
  Hitungan nilai tersimpan dibedakan secara eksplisit dari readiness provider.
  Tidak ada migrasi, aktivasi provider, atau mutasi konfigurasi. Rollback
  `20260831-36202a4` memuat Integration Settings Workflow.
  Integrations membagi konfigurasi menjadi lima disclosure aksesibel. Field
  yang dependensinya belum terpenuhi tetap terlihat tetapi dikunci dengan
  alasan public-safe dan nilai tersimpan dipertahankan. Aktivasi email owner
  memakai review provider, approval, expiry, acknowledgement exact, serta
  recheck backend yang fail-closed. Switch pertama auto-rollback karena
  verifier literal; guard dikoreksi dan exact artifact yang sama berhasil
  dipromosikan. Tidak ada migrasi, aktivasi provider, perubahan settings atau
  credential, maupun mutasi antrean/stok. Rollback `20260831-2b5bc5a`
  memuat Integration Provider Control.
  Provider console merangkum email, pengiriman, WhatsApp, dan media dengan
  status, mode, reason code, serta guidance public-safe. Tes email owner
  memakai recent auth, review tujuan termasking, acknowledgement, throttle,
  fingerprint konfigurasi, dan token sekali pakai; stale config, replay, dan
  review kedaluwarsa fail-closed. Production menunjukkan Resend/email delivery,
  manual shipping sembilan tujuan, dan VPS storage siap; WhatsApp belum
  dipilih. Tidak ada aktivasi provider atau email tes produksi pada release
  ini. Release rollback `20260831-b32d5bb` memuat Notification Recovery
  Control. Notification retry/cancel memakai review, recipient termasking,
  alasan,
  acknowledgement, recent auth, throttle, expected state, row lock, provider
  readiness, dan audit. Batch retry memakai fingerprint antrean serta provider;
  perubahan snapshot ditolak atomik. Production mempertahankan tujuh email
  sent dan lima WhatsApp pending karena channel belum dipilih; stale processing
  nol. Acceptance desktop/mobile lulus tanpa overlap atau document overflow.
  Release rollback `20260831-158a6dd` memuat Content Schedule Control.
  Publication queue kini terlihat dengan waktu WIB serta revision pada daftar
  dan editor. Save draft tidak dapat diam-diam menghapus schedule. Cancel dan
  reschedule memakai permission, recent auth, acknowledgement, alasan,
  throttle, row lock, exact revision, dan audit. Scheduler juga membawa exact
  revision sehingga cancel/reschedule race fail-closed; draft serta versi
  publik tetap utuh saat cancel. Acceptance desktop/mobile lulus tanpa overlap
  atau document overflow.
  Release `20260831-2b9614f` memuat Storefront Preview yang merender
  signed draft dan versi publik melalui
  komponen storefront aktual, dengan mode desktop/mobile, revision/expiry
  state, recovery, dan semua aksi commerce dibuat read-only. Capability
  sepuluh menit terikat revision, no-store, dan berada pada URL fragment agar
  tidak dikirim ke server/referrer; unsigned/stale/expired fail-closed dan
  payload internal direduksi. Acceptance desktop/mobile lulus tanpa overlap
  atau document overflow.
  Release `20260831-7a4bfa1` memuat Media Library dengan search,
  filter, summary, pagination, metadata, usage lineage, serta deletion guard
  permissioned dan fail-closed. Release `20260831-15c2daa` memuat Content
  Publication Control untuk
  publish, schedule, retract, rollback, revision guard, konversi WIB ke UTC,
  dan sinkronisasi state Inertia. Release `20260831-26c33f0` memuat Analytics
  dan Finance dengan satu
  periode bisnis Asia/Jakarta untuk
  preset 7/30/90 hari atau custom range maksimal 366 hari. Metrik, ledger,
  shipping summary, pagination, dan export mengikuti rentang yang sama;
  Analytics CSV membawa summary/tren/produk/promo, sedangkan CSV Finance dan
  shipping memakai UTF-8 BOM serta formula-injection escaping. Tampilan
  desktop/mobile memiliki loading, empty, error, accessible announcement,
  chart panjang yang dapat digeser tanpa document overflow, dan definisi
  metric lineage yang terlihat.
  Release lebih lama `20260830-22bb066` tetap memuat promo baru yang selalu
  disimpan nonaktif; persentase dibatasi 1-100 dan diskon
  tidak dapat melampaui subtotal. Aktivasi/deaktivasi memakai lifecycle
  server-authoritative, exact-state concurrency guard, acknowledgement,
  recent authentication, transaction lock, serta audit. Status scheduled,
  active, inactive, expired, dan exhausted tampil konsisten pada daftar dan
  editor responsif. Exact lineage production sudah berada pada remote branch
  kanonik. Payment Detail kini menunjukkan
  state sesi checkout server-authoritative, expiry, dan histori attempt aman;
  Finance dapat menyiapkan sesi hanya dengan `payments.manage`, recent auth,
  2FA, rate limit, serta state yang mengizinkan retry. Unknown attempt tetap
  fail-closed dan raw response, token, serta URL privat tidak dirender.
  Enam exception pembayaran lama pada snapshot fitur ini sudah ditutup oleh
  keputusan operator; exception high/critical aktif kini nol. Antrean exception
  tetap mewajibkan operator membuka review
  aman yang menampilkan nominal order/teramati, status provider/rekonsiliasi,
  referensi, usia kasus, dan guidance per tipe. Raw context terenkripsi tidak
  dirender; penyelesaian memerlukan recent auth, catatan minimal delapan
  karakter, serta konfirmasi pencocokan eksplisit dan tidak mengubah order
  menjadi paid. Detail pembayaran gateway kini juga menampilkan sepuluh hasil
  pencocokan terbaru dengan run, scope, provider, nominal pesanan, nominal
  teramati, selisih, dan waktu. Snapshot terenkripsi serta summary run tidak
  diteruskan ke browser; nominal provider yang hilang tidak ditampilkan sebagai
  nol dan selisih tetap fail-closed. Eligibility pemeriksaan provider kini
  server-authoritative: retry hanya tersedia untuk transaksi provider aktif
  yang pending atau membutuhkan recovery. Matched, simulasi, transfer manual,
  provider nonaktif, dan amount mismatch tertahan di backend sekaligus UI;
  mismatch diarahkan ke antrean exception sebelum pemeriksaan baru. Pengiriman
  memakai tarif manual yang siap pada sembilan kota. Shipment Detail kini
  memakai dialog aksesibel untuk exception dan delivery; status `delivered`
  memerlukan catatan 8-500 karakter serta acknowledgement eksplisit yang
  diperiksa ulang backend. Request tanpa konfirmasi tidak mengubah shipment,
  order, event, notifikasi, atau stok. Delivery API nasional belum diaktifkan.
  Customer Detail kini mengisolasi setiap kandidat konflik dalam dialog review
  aksesibel. Merge memerlukan target duplikat yang sama dengan konflik aktif,
  alasan 12-500 karakter, acknowledgement eksplisit, permission, dan recent
  authentication. Request tanpa target, target yang salah, atau tanpa
  acknowledgement ditolak sebelum relasi pelanggan atau audit berubah.
  Keputusan barang retur yang masih
  dikarantina kini memakai dialog terfokus dengan ringkasan jumlah, kondisi,
  keputusan, dan dampak saldo. Alasan 8-240 karakter wajib disimpan pada
  ledger dan audit; permission inventory, recent auth, lock transaksi, dan
  idempotensi tetap fail-closed. `Layak jual` mengurangi karantina dan menambah
  available tanpa mengubah stok fisik, sedangkan `Keluarkan stok` mengurangi
  stok fisik serta karantina tanpa menambah available. Alert stok rendah kini
  membuka antrean triase dengan severity, saldo
  tersedia, batas minimum, kekurangan menuju saldo aman, waktu pemicu, dampak
  storefront, navigasi sebelumnya/berikutnya, filter daftar, dan tautan ledger.
  Data berasal dari snapshot inventory server-authoritative. Adjustment tetap
  memakai permission, recent auth, revision, idempotensi, dan approval yang
  sudah ada; triase tidak menambah jalur mutasi stok baru. Semua movement
  ledger kini dapat ditinjau melalui detail read-only yang menampilkan saldo
  historis sebelum/sesudah, delta, alasan, actor, waktu, order terkait, serta
  lineage source/reversal. Movement terlindungi menjelaskan alasan reversal
  tidak tersedia; hanya movement eligible yang dapat diteruskan ke form
  reversal existing. Dialog adjustment Inventory
  kini memulihkan konflik revision dengan snapshot saldo server read-only,
  mempertahankan jumlah dan alasan yang sudah diketik, membandingkan saldo saat
  dialog dibuka dengan saldo terbaru, lalu meminta Owner/Admin memilih
  `Gunakan saldo terbaru` sebelum simpan dapat dilanjutkan. Snapshot memerlukan
  `inventory.manage`, memakai response `no-store`, tidak mengubah stok, dan
  menolak Finance. Editor Produk kini
  membandingkan draft basi dengan nilai terbaru dari server, mempertahankan
  draft lokal, dan mengunci simpan/arsip/publikasi sampai operator memuat ulang
  versi terbaru. Snapshot hanya tersedia bagi permission `products.manage`,
  bersifat `no-store`, serta tidak memuat varian, media, atau konteks publikasi.
  Owner/Admin kini dapat
  memilih maksimal 20 pesanan eligible pada daftar Pesanan lalu memindahkan
  batch secara atomik dari `confirmed/unfulfilled` menjadi
  `processing/picking`. Hanya pesanan non-simulasi dengan pembayaran `paid`
  yang eligible; satu guard basi atau item tidak eligible menolak seluruh
  batch tanpa mutasi parsial. Finance tidak menerima kontrol maupun akses
  route mutasi. Detail Pesanan juga
  menyediakan catatan internal append-only untuk owner/admin dengan permission
  `orders.manage`. Catatan tidak dikirim kepada pelanggan dan tidak tersedia
  pada response Finance; audit hanya merekam ID serta panjang catatan, bukan
  isinya. Daftar dibatasi pada 20 catatan terbaru dan input memblokir karakter
  kontrol. Alur review Pesanan juga
  mempertahankan queue, filter, sort, dan halaman saat operator membuka detail.
  Detail menyediakan kembali kontekstual serta navigasi pesanan sebelumnya dan
  berikutnya pada halaman hasil yang sama; path eksternal dan kode basi dibuang
  backend. Beranda Admin kini
  memfokuskan antrean `Perlu tindakan` pada kategori yang masih aktif secara
  default, menyediakan tampilan `Semua`, metadata prioritas server-authoritative,
  label urgensi tekstual, status `Tuntas`, live announcement, dan success empty
  state. Pencarian global Admin
  kini dapat dioperasikan end-to-end dengan ArrowUp/ArrowDown, Enter, dan
  Escape pada desktop maupun mobile. Opsi aktif mempunyai visual state serta
  kontrak `aria-activedescendant`/`aria-selected`; loading, error, dan query
  baru mereset pilihan basi secara aman. Target interaksi
  operasional untuk link pesanan/stok dan pagination kini minimal 40 px;
  checkbox/radio 24 px berada pada baris label minimal 40 px. Browser acceptance
  mengukur target Produk desktop/mobile dan Pesanan desktop secara langsung.
  Tiga wave UI/UX
  memoles 55 route Admin pada desktop, tablet, dan mobile: token tipografi,
  warna, spacing, radius, serta kontrol diseragamkan; shell berubah menjadi
  drawer adaptif di bawah 1100 px; workspace commerce, growth, content, dan
  operations mendapat state responsive yang konsisten. Seluruh interface tetap
  memakai Plus Jakarta Sans self-hosted dan Feather Icons, tanpa mengubah
  permission, data, provider, atau aktivasi commerce. Vite kini memakai satu
  entry CSS deterministik, media produk memakai pagination 12 item per halaman,
  dan pemulihan dynamic chunk dilakukan satu kali secara aman. Audit akhir 55
  route x 5 viewport mencatat nol document overflow, nol pelanggaran kontras,
  dan nol runtime error; sinyal clipping tersisa hanya elemen `sr-only` untuk
  aksesibilitas. Fondasi dashboard admin
  kini memakai Plus Jakarta Sans self-hosted, token warna/spacing/focus modern,
  hierarki panel dan kontrol yang lebih tenang, KPI mobile dua kolom, serta
  spacing wordmark/profile yang konsisten. Application shell menambahkan
  sidebar collapse persisten, breadcrumb, active route yang tepat, pencarian
  desktop/mobile dengan recovery state, shortcut keyboard, notification entry,
  menu akun kontekstual, dan mobile drawer dengan focus trap serta scroll lock.
  Beranda Admin kini dapat membandingkan tren terautentikasi 7, 14, atau 30
  hari. Pilihan tervalidasi backend, tersimpan di URL, mempunyai state
  loading/success/error aksesibel, dan mempertahankan snapshot valid terakhir
  saat refresh gagal. Grafik panjang bergulir di dalam panel pada mobile tanpa
  melebarkan halaman.
  Admin Pesanan kini dapat menyimpan maksimal lima tampilan antrean/filter per
  akun dan perangkat, menerapkan ulang setelah reload, serta menghapusnya.
  Kata pencarian pelanggan tidak pernah dipersistenkan; state lokal
  dinormalisasi melalui allowlist dan gagal secara aman tanpa mengubah pesanan.
  Admin Produk kini menyediakan seleksi dan bulk publish/archive yang
  responsive. Backend membatasi batch, memvalidasi revision dan publication
  context, menjalankan seluruh perubahan secara transaksional, serta mencatat
  audit; kegagalan satu item membatalkan seluruh batch tanpa perubahan parsial.
  Admin Inventory kini dapat mengekspor snapshot stok CSV sesuai antrean dan
  pencarian aktif. Export memuat saldo fisik, reserved, quarantine, available,
  threshold, status storefront, dan revision inventory; dilindungi permission
  `inventory.manage`, throttle, audit metadata tanpa PII, serta sanitasi formula
  CSV. State unduh dan hasilnya aksesibel di desktop maupun mobile.
  Owner/Admin juga dapat mengimpor file `sku,counted_stock` untuk meninjau
  hitungan fisik maksimal 100 baris. Import tidak mengubah saldo secara langsung;
  hasilnya menjadi draft stock opname yang tetap melewati revision guard,
  approval operator kedua, dan ledger. Preview bersifat actor-bound, single-use,
  kedaluwarsa 15 menit, permission-gated, throttled, dan ter-audit tanpa PII.
  Admin Pembayaran kini memiliki antrean server-authoritative untuk semua,
  review, exception, belum cocok, dan sudah cocok. Operator dapat mengurutkan
  pekerjaan tertua, terbaru, atau nominal terbesar; pagination mempertahankan
  filter. Desktop memakai tabel operasional dan mobile memakai kartu transaksi
  dengan status, waktu, serta tindakan yang dapat disentuh. Finance tetap
  menerima nama customer tersamarkan; konfigurasi provider serta aktivasi
  payment, order, dan commerce tidak diubah oleh workspace ini.
  Admin System Health tetap dapat
  dirender setelah import ikon Feather `Truck` yang hilang dipulihkan dan
  dikunci dengan regression test. Payment gateway sekarang
  memakai URL kembali HTTPS kanonik storefront dan menolak redirect internal
  yang tidak sesuai kontrak, sehingga kegagalan validasi tidak lagi terbaca
  sebagai sesi pembayaran ambigu. Owner tetap memiliki jalur UAT pembayaran
  nyata yang privat, signed, recent-auth, satu-link-satu-order, gateway-only,
  maksimal Rp100.000 termasuk ongkir, dan maksimal tiga link per hari.
  Capability tidak membuka checkout publik secara otomatis; controlled UAT
  sudah membuktikan satu alur pembayaran tanpa membuat payment intent baru
  pada acceptance release hotfix.
- Saga Platform exact source `eff4f5339571fd7f02fbc11c6cc61153d3def83e`
  aktif pada immutable release `20260829100759-eff4f53`; rollback
  `20260828203505-bec577e` tersedia. Adapter order COYABAG kini mengirim kontrak
  advanced order Tokopay lengkap untuk QRIS, waktu kedaluwarsa, item, dan URL
  kembali, serta menerima variasi URL checkout resmi secara fail-closed.
  Acceptance tidak membuat payment intent provider nyata; transaksi berikutnya
  tetap harus dijalankan melalui capability UAT owner yang baru.
- Pencarian tujuan manual hanya memakai kota/provinsi tujuan. Teks kota asal
  pada label tarif tidak lagi dapat memunculkan tujuan palsu.
- Admin Beranda memperbarui seluruh ringkasan melalui snapshot terautentikasi,
  permission-gated, rate-limited, dan private/no-store. Kegagalan refresh
  mempertahankan snapshot valid terakhir dan memberi recovery state aksesibel,
  sehingga operator tidak menerima angka kosong akibat gangguan sementara.
- Kontrak metadata tunggal lima route inti sudah `PRODUCTION_DEPLOYED`.
  Laravel dan React memakai kontrak title/description/schema yang sama,
  kontrak tidak lengkap gagal tertutup ke `noindex`, dan initial JavaScript
  lulus pada 110,5 KiB gzip. Duplikasi CSS hero dikonsolidasikan tanpa mengubah
  visual sehingga entry CSS kembali lulus gate 160 KiB.
- Hero homepage kembali ke komposisi campaign full-bleed hitam-putih versi
  sebelumnya dengan headline `BAGS FOR THE SCENE`. Foto memakai crop `cover`,
  gradient menjaga keterbacaan, dan tinggi desktop dibatasi 461–521 piksel.
  Carousel, CTA, Gallery share navigation, dan perbaikan featured card tetap
  aktif.
- Storefront 216/216, 16 skenario navigasi, 110 kombinasi responsive, 32 route
  accessibility pada desktop/mobile, serta pemeriksaan hero live pada 390,
  768, 1440, dan 1920 piksel lulus. GitHub Actions exact SHA tidak berjalan
  karena billing/spending limit akun, sehingga tidak diklaim hijau.
- Release sebelumnya `20260827-324a250` menjalankan exact source
  `324a2506694c42c9ae82ccd9f7041f314640e84c`.
- Filter dan preview Gallery kini tersimpan pada URL yang dapat dibagikan.
  Browser Back menutup preview dan mengembalikan fokus, deep link membuka foto
  valid di luar batas awal, dan tautan item usang dipulihkan tanpa menebak foto
  pengganti. Flow publik desktop/mobile lulus tanpa mutasi CMS atau commerce.
- Order Status kini menyediakan kontrol untuk menghapus akses pesanan dari tab
  aktif setelah detail terbuka atau saat kode tersimpan tidak valid. Hanya kode
  sesi yang cocok dan query URL yang dibersihkan; pesanan server tidak
  dibatalkan atau diubah.
- Setelah checkout berhasil, reload Cart kini menawarkan akses kembali ke
  pembayaran atau status demo terakhir. Hanya kode order yang disimpan pada
  sesi tab dan detail pembayaran tetap diverifikasi server. Checkout nyata
  tetap tersembunyi saat readiness diblokir.
- Detail checkout kini dipulihkan dari penyimpanan per tab selama maksimum 30
  menit. Draft tidak menyimpan token pilihan tujuan atau ID quote pengiriman,
  sehingga tujuan dan ongkir wajib diverifikasi ulang setelah restore. Status
  loading, tersimpan, dipulihkan, dihapus, dan gagal tersedia; draft dihapus
  setelah order berhasil.
- Modul draft dan API checkout dimuat saat dibutuhkan. Entry JavaScript awal
  404,9 KiB dengan gzip 111,5 KiB dan tetap di bawah budget 112 KiB.
- Product Detail menampilkan ukuran, material, kapasitas, dan perawatan dalam
  urutan stabil dari kontrak Admin/API. Field kosong diberi status sedang
  diverifikasi dan internal key tidak diekspos. Katalog live baru menerbitkan
  perawatan; tiga field lain tetap gap konten operator.
- Cart variant switch sekarang `PRODUCTION_DEPLOYED`. Cart page/drawer dapat
  mengganti warna exact, menyegarkan harga/media/stok/route/variant identity,
  menggabungkan destination satu kali, dan membatasi quantity ke stok live;
  pilihan sold-out atau tidak valid tetap gagal tertutup.
- Tujuh region detail horizontal `/our-product` sekarang keyboard-focusable,
  memiliki nama aksesibel dan focus indicator yang terlihat, serta dapat
  digeser dengan ArrowRight pada mobile. Ini menutup blocker accessibility yang
  sebelumnya memicu rollback candidate Cart.
- Storefront 211/211 dan Laravel 447 test dengan 446 pass serta satu
  intentional skip (4.236 assertions) lulus. Acceptance production lulus untuk
  32 route accessibility desktop/mobile, 110 kombinasi responsive, public smoke
  storefront/API/admin, worker, checksum, backup, dan postdeploy log gate.
- Readiness tetap 30/42 dengan 12 blocker; `commerceActivated=false`, TokoPay
  tetap terkunci, dan business readiness tetap blocked.
- Release sebelumnya `20260827-832a5f3` menjalankan simulator journey integrity
  dan discovery recovery.
- Alur simulator privat sekarang memakai presentasi khusus dari checkout,
  halaman simulator, konfirmasi demo, hingga timeline status. Seluruh layar
  menegaskan bahwa simulasi tidak masuk operasi order nyata.
- Browse-only discovery memulihkan cart recovery, availability varian,
  quick view, review/support, Bag Finder, Our Product, dan About berbasis CMS
  tanpa membuka transaksi yang belum siap.
- Perbaikan featured card tetap aktif, sedangkan override ProductGrid dipindah
  ke CSS lazy route. Entry CSS kembali memenuhi budget 160 KiB.
- Storefront 199/199 dan Laravel 450 test dengan 449 pass serta satu
  intentional skip lulus. Acceptance produksi juga lulus untuk 110 kombinasi
  responsive, 32 route accessibility desktop/mobile, 16 state runtime
  performance, dan crawler SEO 14 URL indexable serta empat route noindex.
- Readiness tetap 30/42 dengan 12 blocker; `commerceActivated=false`, TokoPay
  tetap terkunci, dan simulator bukan bukti payment production-activated.
- Storefront memakai arah editorial yang lebih ringkas: navigasi utama
  Koleksi/Galeri/Tentang, hero deterministik, empat model unggulan, dan satu
  blok lifestyle dengan foto client nyata. Copy publik memakai bahasa
  Indonesia yang lebih langsung dan tidak menampilkan label proses internal.
- Empat kartu model unggulan tidak lagi memakai tinggi tetap 218 piksel.
  Packshot memakai frame 4:3 dengan `contain`, sedangkan nama, copy, harga,
  metadata, dan swatch berada pada body vertikal yang tumbuh sesuai isi.
- Gallery memuat 20 foto client terkurasi dengan 16 foto awal dan empat foto
  tambahan; Lookbook memuat delapan scene lifestyle. Payload CMS parsial
  digabung dan dideduplikasi dengan koleksi terkurasi, sedangkan URL media dan
  destination yang tidak aman tetap ditolak.
- Saat commerce belum siap, Cart dan add-to-cart gagal tertutup pada satu
  kontrak `commerceEnabled`. Product Detail tetap dapat dibaca dan hanya
  menampilkan CTA marketplace HTTPS yang lolos allowlist Tokopedia/Shopee.
- Acceptance live lulus 110 kombinasi route/viewport, termasuk 390, 768, 1440,
  dan 1920 px, tanpa overflow atau gambar rusak. Storefront unit 198/198,
  build, metadata, navigation, security, API/admin smoke, worker, scheduler,
  checksum, backup, dan postdeploy log gate lulus.
- Readiness tetap 30/42 dengan 12 blocker; `commerceActivated=false`, CI exact
  SHA tidak diklaim, dan business readiness tetap blocked.
- Release sebelumnya `20260827-1e9dcdd` menjalankan exact source
  `1e9dcddb454be6857687f522a90d4a29f81ef341` dengan rollback
  `20260827-2dad82c`.
- Release sebelumnya `20260827-2dad82c` dengan exact source
  `2dad82c3e1cb41db2149915eb1977512e5fc6069` melayani production;
  rollback langsung `20260827-f2a238c` dipertahankan.
- Checkout memiliki simulator pembayaran privat melalui capability bertanda
  tangan dan berbatas waktu untuk demo client. Simulator tidak membuat
  pergerakan uang, omzet, reservasi stok, customer, pengiriman, fulfillment,
  invoice, atau notifikasi produksi.
- TokoPay tetap terlihat tetapi terkunci sampai credential dan UAT transaksi
  nyata lulus. Form pengiriman manual melengkapi provinsi, kecamatan, dan kode
  pos bila provider tidak menyediakannya.
- Route konten yang dikenal tetap dapat dibuka sebagai HTTP 200 `noindex` saat
  belum diterbitkan; route tidak dikenal tetap 404. Desktop/mobile, 196
  storefront test, 449 Laravel test dengan 448 pass dan satu intentional skip,
  110 kombinasi responsive, 32 pemeriksaan accessibility, full release gate,
  public smoke, workers, dan log checks lulus.
- Readiness tetap 30/42 dengan 12 blocker; simulator bukan bukti payment atau
  commerce sudah production-activated.
- Release sebelumnya `20260826-77ed929` dengan exact source
  `77ed9295b654848fb855c599721855b992487b35` melayani production;
  rollback langsung `20260826-0fd20c3` dipertahankan.
- Catalog menyatukan status preview, restock, dan ready dengan kontrak checkout
  serta stok varian live. Jumlah warna, stock filter, full filter drawer, dan
  empty-state recovery sekarang memakai state yang sama.
- URL lama dengan `stock=available` dapat dipulihkan tanpa membuang filter
  warna, pencarian, atau scene yang masih valid. Browsing tetap tersedia,
  sedangkan intent transaksi yang tidak valid tetap diblokir.
- Desktop/mobile public acceptance, 192 storefront test, 441 Laravel test,
  full release gate, dan performance budget lulus. Readiness tetap 30/42 dengan
  12 blocker; checkout/provider tetap fail-closed.
- Release sebelumnya `20260826-0fd20c3` menjalankan Homepage commerce truth dan
  wishlist recovery.
- Homepage menyelaraskan hero, status katalog, dan label etalase dengan kontrak
  checkout serta stok varian live. Commerce terblokir menampilkan `Katalog
  Preview` dan `Lihat Koleksi`; customer dengan produk tersimpan mendapat
  recovery wishlist. Managed campaign CMS tetap berlaku.
- Desktop/mobile public acceptance, 188 storefront test, 441 Laravel test,
  full release gate, serta initial-performance budget lulus. Entry JS turun
  dari 201.4 KiB ke 194.8 KiB. Readiness tetap 30/42 dengan 12 blocker;
  checkout/provider tetap fail-closed.
- Release sebelumnya `20260826-a575c3b` menjalankan Admin Payment workflow
  integrity.
- Admin Payments memasking identitas customer dan menonaktifkan pencarian nama
  untuk Finance, sementara Owner mempertahankan akses sesuai permission.
  Rekonsiliasi manual terikat provider aktif dan gagal tertutup sampai provider
  siap. Daily close ditolak bila review, exception, atau dana gateway settled
  yang belum matched masih terbuka; retry tetap idempotent.
- Control Desk pembayaran menyediakan status provider dan daily close,
  blocker actionable, konfirmasi, serta state loading/empty/error/success pada
  desktop dan mobile. 183 storefront test, 441 Laravel test, public smoke, dua
  worker, dan scheduler observation lulus. Readiness tetap 30/42 dengan 12
  blocker; checkout dan provider tetap fail-closed.
- Release sebelumnya `20260826-b6f1c55` menjalankan Admin Stock Opname recovery.
- Admin Stock Opname menyimpan edit sebelum dialog ditutup, mengizinkan angka
  dikosongkan kembali sebagai belum dihitung, dan membawa hitungan lengkap
  langsung ke review selisih. Approval kedaluwarsa memulihkan sesi ke review
  tanpa posting ledger; pengajuan ulang membuat approval revision-bound baru.
- Admin dan Owner terpisah menyelesaikan approval empat mata, dan variance hanya
  diposting sekali. Desktop/mobile acceptance, 183 storefront test, 436
  Laravel test, no-migration immutable deploy, public smoke, serta scheduler
  observation lulus. Readiness tetap 30/42 dengan 12 blocker.
- Release sebelumnya `20260826-d1950e6` menjalankan Admin Inventory storefront
  truth dan guided adjustment integrity.
- Admin Inventory memisahkan stok operasional dari stok yang benar-benar tayang
  pada snapshot storefront terakhir. Tujuh queue, status dampak storefront,
  dan alert stok tayang membantu operator memprioritaskan stok customer-visible.
- Adjustment meminta arah Stock Masuk atau Stok Keluar, membatasi alasan yang
  kompatibel, menampilkan saldo sebelum/sesudah, dan menolak kombinasi arah
  serta alasan yang tidak valid di server. Desktop/mobile acceptance, 183
  storefront test, 434 Laravel test, no-migration immutable deploy, dan public
  smoke lulus. Readiness tetap 30/42 dengan 12 blocker.
- Release sebelumnya `20260826-5184bfe` menjalankan Admin Media publication
  integrity.
- Admin Media membandingkan media mutable dengan snapshot produk immutable
  terakhir. Operator melihat state live, draft, arsip, baru, diubah, dan akan
  dihapus, beserta queue menunggu publish dan action ke checklist publikasi.
- Perubahan media tidak masuk katalog pelanggan sampai publish produk eksplisit.
  Desktop/mobile acceptance, 183 storefront test, 432 Laravel test, release
  gate, immutable deploy, dan public smoke lulus tanpa migration baru.
- Release sebelumnya `20260826-313aa8f` mengaktifkan Catalog V2 studio media.
- Katalog studio V2 memiliki 11 tipe, 31 warna, dan 372 file WebP fisik.
  Tujuh produk terverifikasi dipublikasikan dengan 21 varian dan 12 foto per
  varian: YONA, KIARA, GHEA, OLLA, XENA, KIMORA, dan ORLENA.
- Tipe C, D, E, dan I beserta medianya tetap tersimpan sebagai draft karena
  nama publik, harga, dan dimensi belum terverifikasi. Seluruh 31 foto interior
  memakai label landscape. Stok seluruh varian tetap nol sehingga checkout
  fail-closed.
- Sinkronisasi katalog memakai dry-run default, manifest SHA-256 terkonfirmasi,
  transaksi database, conflict/reservation guard, publication snapshot, serta
  preservasi order dan rollback data.
- Storefront 183/183 dan Laravel full 430 test dengan 429 pass serta satu
  intentional skip lulus. Browser public desktop/mobile membuktikan 7 produk,
  21 varian, 372 asset, 12 foto detail, tanpa gambar rusak atau `/api/api/`.
  Readiness tetap 30/42 dengan 12 blocker; provider dan commerce tetap
  fail-closed.
- Varian baru selalu dimulai nonaktif. Aktivasi memerlukan identitas, harga,
  berat, foto siap, dan alt text yang lengkap; aktivasi pada produk live masuk
  status menunggu publish dan belum tersedia di storefront.
- Publish produk mengikat varian pending ke snapshot baru secara atomik.
  Varian pending tidak dihitung sebagai pengganti varian live terakhir. State,
  remediation, stale-edit recovery, dan keyboard dialog telah lulus acceptance
  desktop/mobile.
- 427 Laravel test, focused variant regression, full RC, audit dependency,
  immutable deploy, dan public smoke lulus. Readiness tetap 30/42 dengan 12
  blocker; checkout dan provider tetap fail-closed.
- Release sebelumnya `20260826-3c2b8a7` menjalankan Admin Produk publication
  context integrity.
- Editor Produk memakai revision guard pada save, publish, dan archive. Publish
  juga mengikat konteks produk, varian, dan media yang diamati operator; tab
  lama ditolak tanpa mutasi dan draft lokal tetap tersedia untuk dipulihkan.
- State revision, loaded time, dirty, saving, conflict, success, dan pemulihan
  versi terbaru tervalidasi pada desktop/mobile. Migrasi revision bersifat
  aditif dan media staging dipertahankan bila transaksi publish gagal.
- 424 Laravel test, focused product regression, browser acceptance, full RC,
  audit dependency, immutable deploy, dan public smoke lulus. Readiness tetap
  30/42 dengan 12 blocker; checkout dan provider tetap fail-closed.
- Release sebelumnya `20260826-312caf4` menjalankan Admin Detail Pesanan payment
  review context integrity.
- Detail Pesanan menggunakan satu aturan eligibility yang sama dengan antrean
  pembayaran. Operator melihat status siap atau tertahan beserta alasan aman;
  keputusan mengikat sesi pembayaran, bukti, dan status pesanan yang diamati
  sehingga tab lama ditolak tanpa mutasi data.
- Dialog pemeriksaan mendukung focus trap, Escape, pengembalian fokus, dan
  pengumuman refresh yang sesuai state. PII Finance tetap termasking.
- Admin Pesanan memisahkan pembayaran siap diperiksa dari pembayaran tertahan
  karena sesi, bukti, atau prasyarat keamanan belum lengkap. Blocker tetap
  terlihat dengan alasan aman dan tujuan detail yang dapat ditindaklanjuti.
- Finance menerima nama pelanggan termasking dan tidak dapat mencari dengan
  nama; owner/admin mempertahankan pencarian sesuai permission.
- Beranda Admin kini menampilkan launch readiness authoritative khusus owner,
  memasking nama pelanggan untuk role tanpa permission manajemen pesanan, dan
  memisahkan heartbeat operasional dari riwayat aktivitas integrasi.
- Acceptance owner/finance desktop-mobile, 418 Laravel test, full RC, audit
  dependency, immutable deploy, dan public smoke lulus pada release tersebut.
- Release sebelumnya `20260826-c43e337` menjalankan Admin Pesanan payment triage
  and privacy integrity.
- Release sebelumnya `20260826-b45eb8d` menjalankan Admin Beranda role and
  readiness integrity.
- Release sebelumnya `20260826-ed5814f` menjalankan SEO truthfulness integrity.
- Route CMS dengan payload publik `verified=false` sekarang 404/noindex,
  memiliki title aman yang tidak kosong, dan tidak masuk sitemap. Konten
  terverifikasi tetap mendapat metadata dan structured data sesuai route.
- Sitemap production berisi 9 URL indexable; raw-HTML acceptance lulus 9 URL
  indexable serta 9 state noindex/missing tanpa URL preview lama.
- Release sebelumnya `20260826-5acbda3` menjalankan performance integrity.
- Runtime Framer Motion tidak lagi masuk initial static graph dan dimuat ketika
  section video mendekati viewport. Initial JavaScript turun dari 526.4 KiB ke
  403.0 KiB raw dan dari 149.5 KiB ke 109.7 KiB gzip tanpa menghapus video,
  hover product, keyboard control, atau reduced-motion.
- Public acceptance lulus 16 performance state, 24 motion state, dan 110
  responsive combinations desktop/mobile. HTML/API tetap no-cache sedangkan
  hashed assets memakai cache immutable satu tahun.
- Release sebelumnya `20260826-ed81263` menjalankan motion and interaction
  integrity berikut.
- Product rail hanya menampilkan kontrol ketika benar-benar overflow, menutup
  aksi di batas, bergerak satu kartu, dan mengumumkan produk aktif. Listener
  tetap benar setelah skeleton diganti lazy ProductGrid.
- Reduced-motion memakai perpindahan instan. Aksi review pada Product Detail
  memindahkan fokus keyboard ke heading review, bukan hanya viewport.
- Motion acceptance lulus 24 state desktop/mobile dan matriks responsive
  public live-API lulus 110 kombinasi. Storefront 177/177 dan Laravel 410 test
  dengan 409 pass serta satu intentional skip lulus; dependency audit bersih.
- Readiness tetap 30/42 dengan 12 blocker; checkout tetap disabled.
- Release sebelumnya `20260826-7547c4e` menjalankan accessibility integrity,
  termasuk neutral contrast WCAG AA dan Admin Inertia login smoke terstruktur.
- Release sebelumnya `20260826-f98e51f` menjalankan route recovery integrity.
- Area route kini memiliki recovery state eager untuk kegagalan lazy asset atau
  render. Header, navigasi, Cart, dan Footer tetap tersedia; pengguna dapat
  memuat ulang route atau kembali ke Beranda tanpa menghapus Cart tersimpan.
- Pesan error publik disanitasi, fokus diarahkan ke judul status, dan perubahan
  query tidak me-remount Bag Finder. Acceptance public live-API lulus 110
  kombinasi pada tujuh viewport.
- Current gate lulus 173 storefront test dan 410 Laravel test dengan 409 pass
  serta satu intentional skip.
- Release sebelumnya `20260826-7d6e0e7` menjalankan responsive navigation.
- Compact navigation sekarang berupa dialog lazy-loaded: full-width pada
  mobile kecil dan right sheet pada viewport compact yang lebih lebar. Scroll
  background dikunci, background inert, fokus terjaga, dan Escape, backdrop,
  explicit close, active destination, serta route focus handoff didukung.
- Deterministic dan public live-API acceptance lulus 110 kombinasi pada tujuh
  viewport 320x568 sampai 1920x1080. Performance budget, full RC, immutable
  deploy, metadata/asset smoke, dan zero server error delta lulus.
- Release sebelumnya `20260826-44edf06` menjalankan FAQ dan policy verification.
- FAQ dan tiga policy memerlukan konfirmasi halaman, catatan pemeriksaan
  internal, serta konfirmasi setiap jawaban/bagian sebelum publish atau
  schedule. Perubahan fakta, kategori, tautan, versi, atau tanggal berlaku
  membatalkan konfirmasi terkait.
- API publik meredaksi metadata pemeriksaan dan hanya mengirim konten yang
  dikonfirmasi. Payload legacy yang belum diperiksa sekarang tampil sebagai
  FAQ sedang disiapkan atau dokumen belum diterbitkan.
- 170 storefront test, 410 full Laravel test dengan 409 pass dan satu
  intentional skip, full RC, dependency audit, desktop/mobile acceptance,
  immutable deploy, dan public smoke lulus. Readiness tetap 30/42 dengan 12
  blocker.
- Release sebelumnya `20260826-4be4f28` menjalankan verifikasi fakta About Us.
- About Us memakai verifikasi fakta pada halaman dan setiap section story,
  warehouse, serta process. Draft belum lengkap tetap dapat disimpan, tetapi
  publish/schedule gagal tertutup sampai catatan dan seluruh konfirmasi lengkap.
- Perubahan fakta otomatis membatalkan verifikasi terkait. API publik menghapus
  catatan internal dan hanya menampilkan section terverifikasi. Production masih
  memakai empty state jujur karena belum ada fakta About yang disetujui owner.
- 168 storefront test, 408 full Laravel test dengan 407 pass dan satu
  intentional skip, full RC, dependency audit, desktop/mobile acceptance,
  immutable deploy, dan public smoke lulus. Readiness tetap 30/42 dengan 12
  blocker.
- Testimonials hanya menayangkan review berizin. Review creator/marketplace
  wajib memiliki sumber HTTPS aman dan dapat ditelusuri; review pelanggan
  langsung boleh tanpa URL publik.
- Tujuan produk testimonial bersifat opsional. Jika dipilih, produk dan warna
  harus aktif serta exact; target stale tidak membuka CTA. Admin memakai live
  product/variant picker dan publish/schedule guard, sedangkan draft belum
  lengkap tetap dapat disimpan.
- Production belum memiliki review berizin yang dipublikasikan, sehingga empty
  state tetap jujur dan homepage tidak membuat social proof pengganti.
- 166 storefront test, 406 Laravel test dengan 405 pass dan satu intentional
  skip, full RC, dependency audit, desktop/mobile acceptance, immutable deploy,
  serta public smoke lulus. Readiness tetap 30/42 dengan 12 blocker.
- Lookbook fallback menampilkan setiap varian aktif sebagai scene exact,
  termasuk YONA Black, YONA Cream, dan KIARA Black. Swipe, arrow, keyboard,
  reload, dan share URL mempertahankan scene produk/warna yang sama.
- CTA Lookbook memakai quantity Cart exact dan gagal tertutup pada sold-out,
  batas maksimum, destination stale, media tidak aman, atau varian nonaktif.
  Admin memakai live product/variant picker dan publish/schedule guard.
- 164 storefront test, 404 Laravel test dengan 403 pass dan satu intentional
  skip, full RC, dependency audit, desktop/mobile acceptance, immutable deploy,
  serta public smoke lulus. Readiness tetap 30/42 dengan 12 blocker.
- Gallery fallback mencakup media setiap varian aktif dengan handoff exact ke
  produk dan warna. CMS tetap menjadi authority; media editorial didahulukan
  dan visual duplikat dihapus secara deterministik.
- Tujuan produk/warna stale atau link eksternal non-HTTPS tidak membuka CTA
  menyesatkan. Preview mendukung swipe, arrow, Escape, focus trap, dan focus
  return. Admin menyediakan pemilih tujuan live dan menolak publish/schedule
  Gallery yang tidak valid.
- Release Gallery sebelumnya memakai source exact dan tetap tersedia sebagai
  rollback `20260826-0bffe6e`.
- Our Product memprioritaskan media varian yang dipilih untuk hero dan poster
  video, kemudian mempertahankan media editorial seri sebagai cerita produk.
- CTA memakai jumlah varian exact di Cart. Initial, partial, stock-limit, dan
  sold-out tampil jujur serta fail-closed; pengurangan quantity langsung
  memulihkan aksi yang valid.
- Pergantian media memakai reveal ringan yang menghormati reduced motion.
  Navigasi seri memindahkan fokus ke judul tujuan dan seluruh acceptance
  desktop/mobile, loading/error/retry/empty, full RC, serta public smoke lulus.
- Customer Returns memakai flow `Isi detail -> Tinjau dan kirim`. Review
  dibangun dari item dan quantity yang diizinkan server, menampilkan varian,
  alasan, penjelasan, serta tenggat, dan menjelaskan bahwa pengajuan belum
  berarti persetujuan.
- Quantity stale/berlebih dan state internal gagal tertutup. Retry setelah
  network error mempertahankan idempotency key; pembatalan hanya tersedia pada
  state `requested` tanpa refund serta memiliki safe-first focus, Escape, dan
  focus restoration.
- Order Status memiliki satu kontrol refresh untuk payment, delivery, dan order
  state. Kontrol selalu memakai order aktif yang sudah diverifikasi, request
  paralel dideduplicasi, dan network error mempertahankan detail terakhir.
- Timeline customer hanya memakai copy Indonesia yang diizinkan. Catatan
  operator, actor/correlation identifier, dan manual shipment note tidak
  melewati public API; unknown state dihilangkan fail-closed. Clipboard denial
  juga tidak lagi diklaim sebagai berhasil.
- Checkout Detail memvalidasi nama, penerima, WhatsApp, email, destination
  exact, alamat, kode pos, catatan, dan quote sebelum payment selection. Error
  summary serta error inline memindahkan fokus ke field yang perlu diperbaiki;
  penolakan server kembali ke Detail tanpa menghapus Cart.
- Form customer/destination dimuat sebagai lazy feature dengan skeleton dan CTA
  terkunci sampai field siap. Performance budget terbaru lulus pada entry 195,2
  KiB, initial JavaScript 146,8 KiB gzip, initial CSS 159 KiB, dan worst-route
  CSS 31,4 KiB gzip.
- Cart page dan drawer menyediakan bulk clear dengan konfirmasi inline yang
  memfokuskan `Batal` lebih dulu. Undo memulihkan identitas produk/varian exact
  dalam urutan semula dan tidak menduplikasi item yang sudah ditambahkan lagi.
  API failure dan blocked storage mempertahankan sesi; checkout tetap
  fail-closed sampai Cart authoritative.
- Wishlist menjelaskan ketika browser gagal menyimpan data: pilihan exact
  produk/varian tetap tersedia pada sesi aktif dan retry hanya mengonfirmasi
  setelah write berhasil. Update valid antartab diterapkan sekali lalu
  direkonsiliasi saat katalog siap; payload rusak diabaikan tanpa
  mengosongkan Wishlist aktif.
- Product Detail hanya menampilkan testimonial berizin yang ditautkan ke
  produk exact. Atribusi, sumber HTTPS aman, rating opsional, dan warna yang
  direview mengikuti CMS; review produk lain tidak bocor. Empty dan outage
  state tidak membuat kutipan atau rating pengganti.
- Product Card dan Quick View mengikuti jumlah varian exact di Cart. State
  parsial menampilkan jumlah di keranjang, sisa stok, dan `Tambah Lagi`; batas
  stok menonaktifkan pembelian sebagai `Sudah Maks.` dan pengurangan jumlah
  langsung memulihkan aksi.
- Filter warna katalog memilih varian kartu yang sama untuk media, harga, stok,
  detail, Quick View, dan cart. Filter tersedia serta urutan harga memakai
  varian tersebut. Warna habis dapat diperiksa, tetapi pembelian tetap
  fail-closed.
- Homepage campaign CTA mengikuti tujuan banner aktif, lalu tujuan global CMS,
  dan akhirnya fallback aman ke katalog. Tujuan internal memakai navigasi SPA;
  tujuan eksternal wajib HTTPS dan dibuka dengan isolasi tab aman.
- Admin Homepage dapat mengurutkan banner, melihat tujuan efektif pada preview,
  serta menolak tujuan unsafe atau konfigurasi CTA yang tidak lengkap saat
  publish/schedule. Deployment tidak mengubah konten homepage aktif.
- Dashboard Stock Opname menyediakan scope seluruh stok atau item perlu
  perhatian, blind count, autosave/resume, operator assignment, dan revision
  guard agar dua tab tidak menimpa hitungan terbaru.
- Review baru membuka stok sistem dan variance setelah seluruh hitungan lengkap.
  Sesi dapat dikembalikan ke recount tanpa kehilangan progres; approval
  Owner/Admin memvalidasi ulang revision inventory sebelum membuat ledger
  exact-once. Cancel/reject menutup sesi tanpa mengubah stok dan Finance tetap
  tidak memiliki mutation entry point.
- Loading, empty, error, autosave, review, recount, blocked, approval pending,
  success, desktop, dan mobile lulus acceptance. Full regression, build,
  security, migration, backup/rollback, serta public smoke lulus.
- Dashboard Inventory menyediakan saldo reservation-aware, enam antrean stok,
  alert aktif, pencarian literal, pagination, dan ledger immutable pada desktop
  serta mobile.
- Adjustment memerlukan revisi saldo yang dilihat operator, exact idempotency
  binding, dan stale guard yang tetap berlaku melalui approval perubahan besar.
  Reversal membuat movement lawan tanpa menghapus histori. Owner/Admin memiliki
  mutation entry point; role tanpa `inventory.manage` tetap ditolak.
- Loading, composition error/retry, honest empty, filtered empty/reset,
  projection before-after, blocked, success, tabel desktop, dan kartu mobile
  lulus acceptance.
- Dashboard Media Produk menyediakan antrean Semua, Perlu tindakan, Galeri,
  Varian, Video, dan Arsip. Workspace menampilkan storage readiness, cover
  galeri, serta coverage foto untuk varian aktif pada desktop dan mobile.
- Owner/Admin dapat mengunggah, mengedit placement/alt text, mengurutkan,
  mengarsipkan, dan menghapus media yang aman. Role view-only tidak menerima
  mutation entry point. Revision guard dan row lock menolak tab stale,
  duplikasi, serta urutan parsial.
- Media published pada produk aktif diarsipkan lebih dulu. File tetap
  dilindungi selama snapshot storefront aktif mereferensikannya; penghapusan
  fisik mempertahankan row database bila storage tidak mengonfirmasi hasil.
- Dashboard Varian menyediakan antrean Semua, Perlu tindakan, Aktif, dan
  Nonaktif. Owner/Admin dapat membuat, memperbarui, serta mengubah status
  varian; role view-only tidak menerima mutation entry point.
- SKU dan slug dinormalisasi serta dicegah duplikat tanpa membedakan kapital.
  Revision guard menolak tab stale, row lock menserialkan mutasi per produk,
  sedangkan varian dengan reservasi aktif dan varian aktif terakhir pada produk
  tayang tidak dapat dinonaktifkan.
- Harga/berat efektif, jumlah media, stok live, dan tautan ledger tampil pada
  workspace yang sama. Loading, error/retry, empty/filter, confirmation,
  processing, blocked, success, desktop, dan mobile lulus acceptance.
- Dashboard Produk kini memiliki antrean Semua, Perlu tindakan, Draft, Tayang,
  dan Arsip. Stok berasal dari inventory varian aktif, readiness publikasi dan
  exact next action berasal dari server, sedangkan role view-only tidak
  menerima mutation entry point.
- Loading, composition error/retry, honest empty, filtered empty/reset,
  pagination, tabel desktop, dan kartu mobile lulus acceptance. Active serta
  rollback release memakai shared storage setelah data persisten release lama
  direkonsiliasi tanpa overwrite dan recovery copy dipertahankan.
- Detail Pesanan kini memisahkan workspace Owner/Admin dan Finance. Finance
  menerima kontak termasking, riwayat pembayaran terbatas, serta hanya bukti
  yang lolos permission dan security gate; timeline tidak mengekspos actor ID
  atau correlation ID.
- Eligibility pembatalan, reservasi, alamat, invoice, payment review, refund,
  dan akses pelanggan berasal dari server. Mutasi sensitif menolak tab stale di
  dalam row lock; dialog keyboard, processing, blocked, retry, error, desktop,
  dan mobile lulus acceptance.
- Dashboard Pesanan membentuk antrean role-aware untuk attention, payment
  review, expiring, ready, active, dan completed. Filter/pencarian divalidasi
  server, kontak dimasking, dan setiap next action membuka detail pesanan yang
  tepat tanpa memutasi order dari halaman daftar.
- Loading, filtered-empty, composition error, success, pagination, tabel
  desktop, dan kartu mobile memiliki state eksplisit serta live announcement.
  Acceptance authenticated dan public desktop/mobile lulus.
- Dashboard Beranda menyajikan KPI, tren tujuh hari, prioritas, dan deskripsi
  berbeda untuk Owner, Admin, serta Finance. Antrean dan pesanan terbaru menuju
  workflow berizin yang tepat; kesehatan integrasi mengikuti status aktual,
  sedangkan stok rendah memakai availability dan threshold varian.
- Dashboard memiliki refresh/loading live-region, section error public-safe,
  tabel desktop, kartu pesanan mobile, serta grid KPI 2-by-2 tanpa horizontal
  overflow. Authenticated fixture dan public Login desktop/mobile lulus.
- Release sebelumnya `20260825-949a57b` menjalankan metadata server-side,
  Product schema dari varian aktif, utility/404 `noindex`, dan sitemap dinamis.
- HTML awal route publik kini dirender melalui metadata server-side yang
  otoritatif. Shop dan detail produk memiliki canonical, OpenGraph, Twitter,
  serta structured data yang mengikuti katalog aktif; route utilitas dan 404
  mengirim `noindex`.
- Sitemap production dibentuk dinamis hanya dari katalog aktif dan konten yang
  telah dipublikasikan. Fallback sitemap internal tetap tersedia secara
  fail-closed jika renderer atau backend sitemap gagal.
- Home memprioritaskan hero dan memuat foto lifestyle kartu hanya setelah
  pointer atau keyboard intent. Media scene/capacity nonkritis dimuat lazy;
  clean-context lab publik menurunkan image transfer 34,9% pada mobile dan
  20,3% pada desktop tanpa menghapus hover produk.
- Public acceptance lulus 12 runtime-performance state, 79 kombinasi
  responsif, 20 accessibility check, dan 14 motion state desktop/mobile.
- Hero dapat dijeda dan berhenti otomatis saat hover/focus, tab tersembunyi,
  atau reduced-motion. Navigasi manual tetap tersedia dan perubahan manual
  diumumkan melalui live region.
- Video teaser hanya berjalan ketika terlihat dan berhenti offscreen atau pada
  reduced-motion. Scroll progress, Gallery, Video Popover, dan reveal memakai
  transform/opacity tanpa animasi layout height, clip-path, atau blur.
- Fixture dan public live-API sama-sama lulus 14 state motion desktop/mobile;
  20 pemeriksaan accessibility dan 79 kombinasi responsif production tetap
  lulus.
- Storefront kini memiliki skip navigation, satu main landmark, focus dan
  announcement untuk route SPA, Search modal dengan focus trap/background
  inert/Escape/focus restoration, serta feedback ID unik untuk kartu produk.
  Fixture dan public live-API sama-sama lulus 20 pemeriksaan accessibility pada
  10 route desktop/mobile; 79 kombinasi responsif production tetap lulus.
- Storefront production tidak lagi menampilkan source fallback product ketika
  Laravel API sedang loading atau gagal. Home dan Search membedakan loading,
  ready, refreshing, stale, empty, error, disabled, retry, dan recovery;
  background refresh yang gagal mempertahankan katalog terakhir yang sudah
  terverifikasi.
- State acceptance lulus 12 flow pada mobile 320/390 piksel dan desktop 1440
  piksel. Postdeploy live-API tetap lulus 79 kombinasi route/viewport; focus
  recovery, live-region status, Helvetica UI, dan no-overflow terverifikasi.
- Integritas responsif storefront telah divalidasi pada 15 route, lima profil
  viewport dari mobile 320 piksel sampai desktop, dan mobile menu. Product card
  tidak lagi melampaui viewport kecil; target sentuh navigasi/CTA minimal 44
  piksel dan scroll-progress mobile tidak keluar dari layar.
- FAQ hanya menampilkan jawaban CMS published dari enam kategori stabil.
  Production belum memiliki jawaban approved, sehingga preparation state jujur
  menggantikan fallback provider atau marketplace dari source.
- Privacy, terms, dan return policy hanya tampil sebagai dokumen resmi setelah
  owner menerbitkan version, effective date, dan section lengkap. Admin
  menyediakan draft, preview, schedule, publish, retract, dan immutable
  rollback; operasi lifecycle policy dibatasi owner pada HTTP dan service.
- Loading, empty, partial, unavailable/retry, withdrawn, incomplete, ready,
  deep link, SEO runtime, dan responsive desktop/mobile lulus acceptance.
- Release sebelumnya `20260825-2697be4` menjalankan About Us managed content.
- About Us hanya merender cerita, warehouse, process, value, media, dan tujuan
  yang diterbitkan melalui CMS. Source-owned claim atau media tidak lagi mengisi
  konten yang belum lengkap.
- Admin menyediakan order, draft, preview, schedule, publish, retract, dan
  immutable rollback untuk bagian About. Publish membutuhkan cerita utama,
  minimal satu story dan warehouse, serta tujuan internal aman atau HTTPS.
- Production belum memiliki cerita About lengkap, sehingga customer melihat
  preparation state yang jujur. Loading, partial, unavailable/retry,
  broken/no-media, lazy route, dan responsive desktop/mobile lulus acceptance.
- Testimonials hanya menampilkan review CMS published yang memiliki reviewer,
  quote, tipe, sumber, dan konfirmasi izin eksplisit. Rating serta statistik
  hanya dihitung dari entri approved; source-owned social proof dan placeholder
  review tidak ditampilkan.
- Operator dapat mengatur urutan, reviewer, quote, tipe, sumber HTTPS, rating
  opsional, media, tujuan exact product/color, izin, dan lifecycle publish dari
  Admin. Empty, partial, error/retry, broken-media, native video, withdrawn
  content, dan responsive desktop/mobile lulus acceptance production.
- Production saat ini belum memiliki review approved published, sehingga route
  menampilkan empty state jujur dan preview homepage disembunyikan.
- Lookbook kini memakai scene CMS published sebagai sumber utama. Jika tidak
  ada scene published, storefront hanya membuat satu scene dari media milik
  setiap produk live; scene tidak pernah diarahkan diam-diam ke produk lain.
- Judul, story, media, urutan, dan tujuan produk/warna Lookbook dapat dikelola
  dari Admin. Exact variant, sold-out, missing product/media, loading,
  partial-content, empty/error/retry, keyboard, reduced motion, serta responsive
  desktop/mobile lulus acceptance production. Lookbook JS/CSS dimuat lazy.
- Gallery kini memakai media CMS published sebagai sumber utama. Jika CMS kosong
  atau sementara gagal, storefront hanya memakai media katalog published milik
  produk dengan tujuan produk/warna yang tepat; placeholder source dihapus.
- Kategori, urutan, alt text, image/video, dan tujuan Gallery dapat dikelola dari
  Admin. Filter, swipe/pointer/keyboard, reduced motion, focus-safe preview,
  loading/partial/empty/broken state, serta photos-only homepage handoff lulus
  acceptance production desktop/mobile. Gallery JS/CSS dimuat sebagai route
  assets lazy.
- Our Product kini merender seluruh seri published tanpa batas arbitrer. Story,
  media, alt text, varian, harga, stok, cart, dan detail produk mengikuti
  snapshot Laravel milik seri tersebut. Video hanya tampil jika dipublikasikan
  untuk produk itu; dua produk live saat ini jujur memakai static media.
- Loading, retryable error, empty catalog, missing media, exact variant, sold-out,
  cart, dan product-detail handoff lulus acceptance desktop/mobile. JavaScript
  dan CSS Our Product menjadi lazy route assets; schema publik
  `2026-08-24-our-product-v1` aktif tanpa fallback katalog lokal.
- Bag Finder kini menggunakan katalog Laravel live untuk lima langkah preferensi:
  scene, kapasitas, cara bawa, warna, dan budget. Hasil hanya memuat produk
  published/discoverable dengan varian berharga positif dan tersedia, disertai
  alasan rekomendasi, handoff exact variant ke detail/cart, URL shareable,
  preference recovery tanpa PII, serta loading/error/empty/no-match state.
- Build production memaksa API canonical dan menolak fallback katalog lokal;
  Browser desktop/mobile, unit, Laravel, security/dependency, build,
  backup, workers, scheduler, dan public smoke lulus.
- Rangkaian release sebelumnya menambahkan destination/quote integrity,
  payment-to-fulfillment, Delivery Order/AWB/pickup/label foundation, tracking
  webhook inbox, shipping finance ledger, cancellation/incident/refund
  workflow, command center, dan customer timeline.
- Migration additive terbaru, fresh backup/checksum, dua worker, operational
  monitor, serta 39 public smoke check desktop/mobile lulus.
- Readiness production resmi `30/42` atau 71%, `ready=false`, dengan 12
  blocker. COD, Delivery API, payment production, dan provider webhook eksplisit
  tidak diaktifkan.
- Release aktif memperbaiki discovery Beranda dan Katalog: tujuan scene selalu
  mengikuti produk live, alias `Campus Fit` selaras dengan `Campus/Kampus`,
  fallback aman kembali ke katalog, grid adaptif, facet berasal dari snapshot
  Laravel, stok memakai angka inventory, dan filter dapat dibagikan lewat URL.
- Loading, API error/retry, empty result, wishlist recovery, browser history,
  serta drawer keyboard lulus acceptance desktop/mobile. Full unit, build,
  backend, security/dependency, public smoke, worker, dan operational monitor
  juga lulus.
- Kartu produk kini memakai kontrak varian yang fail-closed untuk media, harga,
  stok, warna, dan cart. Sold-out tidak dapat ditambahkan, Quick View membawa
  varian terpilih, aksi mobile tidak bergantung hover, serta dialog/focus return
  lulus acceptance desktop/mobile.
- Quick View dan Video Tile dimuat per fitur; Media Chrome hanya membawa kontrol
  yang dipakai. Build production lulus budget entry 198,8 KiB dan total JS
  653,3 KiB.
- Detail produk kini mempertahankan warna terpilih dari kartu produk, Quick
  View, pencarian, editorial link, Bag Finder, dan cart melalui URL yang dapat
  dibagikan. Harga, stok, media, quantity, dan identitas cart mengikuti varian
  yang sama; varian sold-out atau batas stok tetap fail-closed.
- Galeri menangani nol, satu, atau banyak gambar tanpa kontrol palsu. Loading,
  API error/retry, invalid color, disclosure spesifikasi, sticky mobile action,
  serta related product lulus acceptance desktop/mobile. Product Detail dimuat
  sebagai lazy chunk 12,72 kB dan entry production tetap di bawah 200 KiB.
- Wishlist menyimpan satu warna/varian authoritative per produk, memigrasikan
  format ID lama setelah katalog live siap, dan mempertahankan data lokal saat
  API loading/gagal. Produk yang tidak lagi diterbitkan dihapus, warna yang
  hilang dipulihkan, dan varian sold-out tetap dapat dihapus.
- Kartu, Quick View, Detail Produk, Saved Bags, badge header, dan cart handoff
  berbagi state varian yang sama pada desktop/mobile. Product Grid menjadi lazy
  chunk 5,29 kB; entry production lulus budget pada 193,0 KiB.
- Cart production memakai identitas produk dan varian stabil, menggabungkan item
  legacy yang sama, membatasi jumlah ke stok live, serta menolak produk, varian,
  atau harga yang tidak lagi valid. API gagal tidak menghapus cart; storage
  perangkat yang gagal tetap mempertahankan sesi aktif dengan retry yang jelas.
- Drawer dan halaman Cart berbagi line item, total, remove/undo, media fallback,
  recovery notice, serta kontrol keyboard/touch desktop-mobile. Laravel wajib
  memvalidasi varian aktif dan published commercial snapshot sebelum quote atau
  order. Full acceptance lulus; entry production 197,8 KiB dan CSS 149,4 KiB.
- Checkout tidak lagi mengirim raw order token atau private access URL ke
  JavaScript. Akses browser memakai cookie order HttpOnly, Secure, SameSite Lax
  yang dibatasi ke path order; frontend hanya menyimpan order code dalam
  sessionStorage.
- Token legacy dimigrasikan satu kali lalu dihapus. Mutasi berbasis cookie
  memerlukan Origin storefront yang diizinkan, sedangkan signed recovery link
  terikat access generation dan kedaluwarsa setelah reissue.
- Full storefront/Laravel/security/build, browser fixture dan public
  desktop-mobile, backup, CORS, worker, serta operational monitor lulus.
- Cart juga menyegarkan katalog setelah reconnect, mendeduplikasi refresh, dan
  memverifikasi perubahan dari tab lain tanpa menghapus sesi ketika payload
  eksternal invalid. Handoff ke Checkout melakukan satu pemeriksaan terakhir;
  perubahan harga, stok, atau availability menahan customer pada Review Cart
  sampai pemeriksaan berikutnya bersih.
- Freshness, checking, changed, retry, offline, dan disabled-commerce states
  lulus desktop/mobile tanpa overflow atau browser error. Entry production
  tetap dalam budget pada 199,0 KiB; commerce tetap fail-closed.
- Quote pengiriman manual/external sekarang unik per penerbitan dan tidak lagi
  menimpa snapshot lama. Order menyimpan waktu terbit/kedaluwarsa, sedangkan
  Checkout menyaring quote kedaluwarsa, menahan submit, dan me-refresh quote
  otomatis sebelum masa berlaku habis.
- Admin Order Detail menampilkan provenance tarif yang aman dan operasional
  tanpa destination hash atau payload provider privat. Storefront 75/75,
  Laravel 317 pass/1 MySQL-only skip dengan 2.374 assertion, browser
  desktop/mobile, full build/security/dependency, backup, workers, scheduler,
  public smoke, dan operational monitor lulus.
- Payment dan confirmation memakai kontrak action server-authoritative. Order
  terminal/expired, pembayaran selesai/gagal, dan attempt ambigu tidak dapat
  membuat sesi baru atau mengekspos redirect usang. Customer mendapat refresh
  saat kembali dari gateway; unknown outcome tetap menunggu review operator.
- Storefront 78/78, Laravel 320 pass/1 MySQL-only skip dengan 2.405 assertion,
  browser desktop/mobile, full RC/security/dependency, backup, workers,
  scheduler, public smoke, dan monitor lulus. Entry production 199,6 KiB.
- Status pengiriman pelanggan kini berasal dari satu kontrak server-authoritative
  untuk no-shipment, persiapan, siap dikirim, dalam perjalanan, stale,
  exception, delivered, cancelled, dan returned. Event terakhir yang tersimpan
  menjadi sumber kebenaran; storefront tidak membuat resi atau janji kurir.
- Customer dan Admin Shipment Detail memakai state publik yang sama. Refresh
  berhenti pada state terminal/operator-required dan pulih setelah fokus atau
  koneksi kembali. Storefront 80/80, Laravel 322 pass/1 MySQL-only skip dengan
  2.449 assertion, browser desktop/mobile, full RC/security/dependency, backup,
  workers, scheduler, dan public smoke lulus. Entry production 199,0 KiB.
- Customer Returns kini memakai idempotency key yang terikat order dan payload,
  sehingga retry atau pengiriman concurrent tidak menggandakan permintaan,
  item, maupun notifikasi. Customer hanya dapat membatalkan state `requested`;
  pembatalan berulang aman dan quantity kembali eligible.
- Storefront dan Admin memakai return/refund state dari server. Instruksi publik
  dipisahkan dari catatan internal, dan customer tidak menerima provider
  reference atau detail review privat. Storefront 84/84, Laravel 326 pass/1
  MySQL-only skip dengan 2.494 assertion, browser desktop/mobile, full release
  gate, backup, worker, scheduler, dan public smoke lulus.
- Scheduler terminal expiry sudah fail-closed dan concurrency-tested.
- Release candidate source `264c6ac2ebec33c6471a4c49572ddcdc82b51cf2`
  merekonsiliasi
  cart tersimpan dengan katalog live setelah API siap, mempertahankan cart saat
  API gagal, dan menahan checkout sebelum verifikasi katalog selesai.
- Batch A pada release candidate tersebut memperbarui CommonMark dan Vite storefront/
  admin serta menutup advisory dependency yang terdeteksi pada baseline.
- Candidate lulus unit, build, browser desktop/mobile, Laravel, npm/Composer
  audit, dan secret scan lokal; branch remote sudah sinkron.
- GitHub Actions `main` exact-SHA run `31292840016` lulus pada seluruh empat job:
  Frontend QA, Backend QA, MySQL 8 Integration, dan Cart Browser QA.
- Source sudah fast-forward ke `main` tanpa history rewrite dan ditag immutable
  sebagai `v1.0.0-rc.3`. GitHub prerelease memuat source, storefront, admin,
  manifest, serta checksum yang menunjuk exact SHA yang sama.
- Release tersebut aktif di Hostinger sebagai immutable release
  `20260809-264c6ac`; rollback langsung `20260730-33637aa` dipertahankan.
- Guarded cutover, fresh backup/checksum, nol migration pending, storefront/API/
  admin smoke, dua queue worker, security header API/admin, browser desktop/
  mobile, dan tiga scheduler cycle lulus. Deployment manifest public-safe
  mencatat exact source dan artifact parity.
- Source hardening `599f19272e3f02c35b0ed654259ca5bad2273ee6` menutup
  inheritance header storefront ketika HTML/asset memakai cache policy
  location-level. Exact-main CI run `31300148412`, guarded Nginx deploy,
  browser dua viewport, dan postdeploy audit lulus; HTML dan asset kini
  konsisten mengirim HSTS, nosniff, frame policy, serta referrer policy.
- Source CI hardening `b739106018b6a8ddbdccabe3046623ed413ebf5d`
  memindahkan tiga job build/test ke Node 24, mem-pin seluruh 11 pemakaian
  GitHub Action ke full commit SHA, dan membatasi permission workflow ke
  `contents: read`. Branch run `31301386158` serta exact-main run
  `31301462116` lulus empat job dengan nol anotasi, termasuk nol warning Node
  20. Status perubahan ini `MAINLINE_SYNCED / CI_VERIFIED`; production tidak
  berubah.
- Status `LOCAL_VALIDATED / MAINLINE_SYNCED / CI_VERIFIED /
  PRODUCTION_DEPLOYED`. Activation dan business readiness tetap `BLOCKED`.
- Pada fase release tersebut, commerce nyata masih ditahan oleh blocker
  provider/operasional.

- Monitoring pembayaran order CoyaBag kini tersedia pada workspace SagaDev
  yang terlindungi. Saga Platform release `20260824104557-65f9ff4` menjalankan
  exact source `65f9ff4ee42926cabfe0ebd83de3ae1f1fcca7c0`; rollback langsung
  `20260804171621-0ab9d8e` dipertahankan.
- Control plane menyediakan tiga kontrak internal signed untuk readiness,
  create, dan status pembayaran order. Dashboard menampilkan agregat status,
  GMV, fee, net, dan settlement tanpa nama, email, telepon, atau alamat customer.
- Satu migration registrasi produk diterapkan, tetapi installation dan service
  credential CoyaBag tetap nol. Checkout publik tetap
  `PRODUCTION_READINESS_BLOCKED`; status ini adalah
  `PRODUCTION_DEPLOYED_MONITORING`, bukan payment production-activated.
- Saga Platform release `20260829033654-ec2a18b` pada exact source
  `ec2a18bf70c8e2ae19bfdb71d125ee318b6ca2f9` memperbaiki parser callback
  nominal resmi Tokopay dan menambah rekonsiliasi read-through yang memvalidasi
  reference, transaction ID, nominal, serta status provider sebelum promosi.
- Satu UAT pembayaran nyata terkontrol berhasil direkonsiliasi menjadi paid;
  payment lokal matched, order confirmed, dan fulfillment masuk picking tanpa
  pembayaran ulang. Ini bukti flow terkontrol, bukan aktivasi checkout publik.
- Full backend 974/974 dengan 11.106 assertion, contract 12/12, build, Pint,
  Composer/npm production audit, backup, HMAC boundary, service/journal, serta
  public storefront/API/admin smoke lulus. Rollback langsung tetap
  `20260829100759-eff4f53`.

## Residual business readiness

- Commerce sudah aktif dengan readiness software 45/45, owner 2FA, kebijakan privasi dan
  retensi, Launch UAT, release sign-off, email Resend, serta storage VPS yang
  terverifikasi.
- Exception pembayaran high/critical terbuka berjumlah nol. Satu kasus historis
  payment gagal dengan barang sudah diserahkan telah ditutup sebagai write-off
  auditable tanpa mengubah stok atau mengubah payment menjadi berhasil.
- J&T EZ production aktif untuk mapping 7.285 area, dengan tarif yang
  dikonfirmasi provider. Scope prepaid/dropoff tanpa COD/asuransi; pilot paket
  fisik serta tracking perjalanan/delivery masih pending. Create/cancel API
  dan tracking created/cancelled sudah terverifikasi untuk kiriman sintetis.
  Mapping nasional bukan jaminan coverage atau SLA semua tujuan.
- Seller identity, legal/tax, serta batas layanan pengiriman perlu disahkan
  sebagai informasi bisnis final sebelum status dinaikkan menjadi
  `BUSINESS_READY`.

## Belum boleh diklaim

- `COMMERCE_ACTIVE` tidak otomatis berarti seluruh exception lama sudah selesai.
- Satu transaksi terkontrol tidak membuktikan coverage operasional massal.
- Data dummy tidak boleh dipakai sebagai katalog production.

## Ide konten

- Streetwear product storytelling lewat storefront editorial.
- Di balik operasi inventory dan reservation.
- Mengapa ecommerce surface live belum otomatis siap menerima transaksi.
- Perjalanan dari prototype ke commerce fail-closed.
