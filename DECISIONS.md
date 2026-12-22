# Riwayat Keputusan Saga Product Knowledge

## DEC-357 — Voucher menggantikan gratis ongkir otomatis COYABAG

**CONFIRMED / PRODUCTION_ACTIVATED.** Atas arahan Andreas, gratis ongkir otomatis J&T EZ dinonaktifkan melalui konfigurasi produksi pada rilis aktif `20261222-2ee6bdd`. Checkout memakai tarif kurir normal sampai pembeli memasukkan voucher gratis ongkir yang valid. Pembuatan voucher menjadi tanggung jawab owner. [Source rilis](https://github.com/notyourgas/coyabag/commit/2ee6bddcce71dec5bbfde6414817fb5d0018c36e).

## DEC-356 — Gratis ongkir COYABAG tanpa minimum belanja

**CONFIRMED.** Pada 22 Desember 2026, Andreas menetapkan gratis ongkir tanpa minimum belanja untuk tujuan Jawa Timur, Jawa Tengah, dan Jawa Barat. Implementasi menerapkan kebijakan ini pada J&T EZ. [Source](https://github.com/notyourgas/coyabag/commit/a7e7362de5b569d951c4f2456cb4907224614c44).

## DEC-355 — Aktivasi dashboard produk COYABAG

**CONFIRMED / PRODUCTION_ACTIVATED.** Pada 13 Desember 2026, Owner menyetujui UAT perangkat lunak dan mengarahkan aktivasi dashboard yang terlaksana pada 14 Desember 2026 supaya operator dapat mengelola varian dari katalog. Alternatifnya adalah mempertahankan dashboard lama. Keputusan berlaku untuk rilis admin dan tidak memperluas lingkup pilot operasional. Lihat products/coyabag/PRODUCT.md dan GAPS.md. Produksi menjalankan [20261213-bf515ee](https://github.com/notyourgas/coyabag/commit/bf515eedd83820b7f9cfb1ee6560861f02d215fc). Checkout aktif dengan 45/45 pemeriksaan lulus. Uji pembayaran QR baru dan pilot pengiriman fisik J&T masih terbuka.

## DEC-354 — Melanjutkan regresi dan UAT COYABAG tahap 6

**CONFIRMED / CI_VERIFIED / NOT_DEPLOYED.** Empat job kandidat lulus, termasuk audit Composer di Backend QA serta 666 tes MySQL dengan 6.362 assertions. [CI commit 60938d5](https://github.com/notyourgas/coyabag/actions/runs/49010035364).

Kandidat lokal `v1.0.0-rc.2026121306` memiliki manifest dan checksum yang terverifikasi. Pemeriksaan browser tambahan untuk pesanan, pembayaran dan pengaturan integrasi lulus pada fixture. Rujukan rollback pada manifest berasal dari release production terakhir yang tercatat dan perlu verifikasi sebelum promotion.

**CONFIRMED.** Andreas menginstruksikan kelanjutan tahap 6 untuk menguji hasil redesign sebelum promotion. Pengerjaan mencakup regresi dan perbaikan kegagalan yang ditemukan, dengan simulasi lokal untuk tindakan operator. [Produk](products/coyabag/PRODUCT.md) dan [pekerjaan terbuka](GAPS.md).

[Source 60938d5](https://github.com/notyourgas/coyabag/commit/60938d5dd794b51c54e8a3fc61f98fca8881c80f) pada branch `codex/coyabag-admin-regression-20261213`. [Laporan tahap 6](https://github.com/notyourgas/coyabag/blob/60938d5dd794b51c54e8a3fc61f98fca8881c80f/docs/admin-regression-stage6-20261213/README.md).


## DEC-353 - Melanjutkan publikasi dan inventori COYABAG tahap 5

**CONFIRMED — CI_RELEASE_BLOCKED.** [CI exact 4a76cd8](https://github.com/notyourgas/coyabag/actions/runs/49008461189) selesai: Frontend QA, Cart Browser QA dan MySQL lulus; MySQL 665 tests / 6.350 assertions. Backend QA berhenti pada audit dependency di lockfile existing sebelum build/Node/suite SQLite. Lockfile tidak diubah dan gate tidak diabaikan; seluruh CI belum hijau dan kandidat belum siap rilis.

| Field | Isi |
|---|---|
| Tanggal | 2026-12-13 |
| Topik | Review publikasi, penyesuaian stok dan persetujuan |
| Keputusan | Andreas meminta tahap5 setelah tahap4 dan melanjutkan pengerjaan. |
| Alasan | Memperjelas snapshot publik serta dampak stok langsung/pending dalam alur operator. |
| Alternatif | Mengubah stok dari editor produk sebagai absolute set atau menganggap pending sudah diterapkan; tidak dipilih. |
| Dampak | Perbandingan publikasi dan dialog adjustment bersama dengan policy/receipt/revisi serta approval maker-checker; tidak memberi izin deployment redesign. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED; IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED; tahap6/regression/UAT dan dependency remediation tetap terbuka. |
| Dokumen terkait | [Product](products/coyabag/PRODUCT.md), [Dossier](products/coyabag/DOSSIER.md), [Gaps](GAPS.md) |

Melanjutkan DEC-352 tanpa mengubah pricing bisnis, permission server, aktivasi
J&T/payment atau BUSINESS_READY. Build/27 Node/87 fitur/951 assertions dan smoke
browser sintetis lulus pada scope laporan; production tidak diperiksa ulang.

Source [`4a76cd83b6cfcaeaa500f04e27abbcf0f917d423`](https://github.com/notyourgas/coyabag/commit/4a76cd83b6cfcaeaa500f04e27abbcf0f917d423), branch `codex/coyabag-admin-publication-inventory-20261212`, pushed. Baseline tahap4 `b2a1f0e496e8923019a0b8e169139a9264f657a8`; laporan `docs/admin-publication-inventory-stage5-20261213/README.md`.

## DEC-352 - Melanjutkan varian dan media COYABAG tahap 4

**CONFIRMED — CI_RELEASE_BLOCKED.** [CI exact b2a1f0e](https://github.com/notyourgas/coyabag/actions/runs/48978231120) selesai: Frontend QA, Cart Browser QA dan MySQL lulus; MySQL 659 tests / 6.251 assertions. Backend QA berhenti pada audit dependency Composer existing sebelum build/Node/suite SQLite. Lockfile tidak berubah, gate tidak diabaikan; seluruh CI belum hijau dan kandidat belum siap rilis.

| Field | Isi |
|---|---|
| Tanggal | 2026-12-12 |
| Topik | Varian dan media produk |
| Keputusan | Andreas meminta kelanjutan tahap4 setelah editor tahap3. |
| Alasan | Menghubungkan pengelolaan warna, harga/berat khusus dan foto ke guard server existing. |
| Alternatif | Bulk write varian, upload paralel atau mengganti snapshot langsung; tidak dipilih. |
| Dampak | Drawer varian, media per warna, upload satu file/request dan reorder atomic; tidak memberi izin deployment redesign. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED; IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED; tahap5/UAT dan batas browser tetap terbuka. |
| Dokumen terkait | [Product](products/coyabag/PRODUCT.md), [Dossier](products/coyabag/DOSSIER.md), [Gaps](GAPS.md) |

Melanjutkan DEC-351 tanpa perubahan pricing, permission, aktivasi provider atau BUSINESS_READY.
Build/23 Node/69 fitur/833 assertions lulus. Dialog native/console akhir serta
visual ulang header antrean belum terverifikasi setelah kontrol browser berhenti
karena URL jendela tidak dapat dipastikan.

Source [`b2a1f0e496e8923019a0b8e169139a9264f657a8`](https://github.com/notyourgas/coyabag/commit/b2a1f0e496e8923019a0b8e169139a9264f657a8), branch `codex/coyabag-admin-variants-media-20261212`, pushed. Baseline tahap3 `fa369d31ab457287c86c4e36658829a1c6dccfda`; laporan `docs/admin-variants-media-stage4-20261212/README.md`.

## DEC-351 - Melanjutkan editor produk COYABAG tahap 3

| Field | Isi |
|---|---|
| Tanggal | 2026-12-12 |
| Topik | Editor produk dan penyimpanan data kerja |
| Keputusan | Andreas meminta melanjutkan tahap3 setelah katalog tahap2 selesai lokal. |
| Alasan | Memperjelas pengelolaan field, acknowledgement save dan konflik tanpa mencampurkan publikasi. |
| Alternatif | Autosave/Save All lintas media-varian atau mengadopsi revisi baru di atas input dirty; tidak dipilih. |
| Dampak | Editor berbagian dengan revisi baseline, validasi, review konflik dan guard navigasi; tidak memberi izin deployment redesign. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED; IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED. Source fa369d31ab457287c86c4e36658829a1c6dccfda; tahap4–5 dan UAT tetap terbuka. |
| Dokumen terkait | [Product](products/coyabag/PRODUCT.md), [Dossier](products/coyabag/DOSSIER.md), [Gaps](GAPS.md) |

Melanjutkan DEC-350 tanpa perubahan pricing, permission server, aktivasi provider atau BUSINESS_READY.

Catatan validasi: **CONFIRMED — CI_RELEASE_BLOCKED.** [CI exact fa369d3](https://github.com/notyourgas/coyabag/actions/runs/48973169149) selesai: Frontend QA, Cart Browser QA dan MySQL lulus; MySQL 655 tests / 6.204 assertions. Backend QA berhenti pada audit dependency Composer existing sebelum build/suite SQLite. Lockfile tidak diubah; gate tidak diabaikan. Keseluruhan CI belum hijau dan kandidat belum siap rilis.

## DEC-350 - Melanjutkan katalog admin COYABAG tahap 2

| Field | Isi |
|---|---|
| Tanggal | 2026-12-11 |
| Topik | Daftar produk, ekspansi varian, filter dan selection massal |
| Keputusan | Andreas meminta melanjutkan tahap2 setelah fondasi tahap0–1 selesai lokal. |
| Alasan | Mengubah acuan katalog menjadi alur pengelolaan produk yang terhubung kontrak server. |
| Alternatif | Mengambil seluruh varian ke payload, selection lintas halaman atau melewati eligibility/atomicity; tidak dipilih. |
| Dampak | Preview6/page15, filter/sort existing, selection current-page sesuai aksi dan review revisi; tidak memberi izin deployment redesign. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED; IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED. Source d6b3317b11c7231f16bd9fd864982f857e0cf4db; tahap3–5 dan UAT tetap terbuka. |
| Dokumen terkait | [Product](products/coyabag/PRODUCT.md), [Dossier](products/coyabag/DOSSIER.md), [Gaps](GAPS.md) |

Melanjutkan DEC-349 tanpa perubahan pricing, permission server, aktivasi provider atau BUSINESS_READY.

Catatan validasi: **CONFIRMED — CI_RELEASE_BLOCKED.** [CI exact d6b3317](https://github.com/notyourgas/coyabag/actions/runs/48830582962) selesai: Frontend QA, Cart Browser QA dan MySQL lulus; MySQL 651 tests / 6.172 assertions. Backend QA berhenti pada audit dependency Composer existing sebelum build/suite SQLite. Gate tidak diabaikan; seluruh CI belum hijau dan kandidat belum siap rilis. Detail dependency tidak dimuat di knowledge publik.

## DEC-349 - Mengimplementasikan tahap 0–1 redesign admin COYABAG

| Field | Isi |
|---|---|
| Tanggal | 2026-12-11 |
| Topik | Koreksi acuan dan fondasi implementasi admin produk |
| Keputusan | Andreas meminta tahap 0 koreksi acuan dilanjutkan tahap 1 fondasi komponen/navigasi. |
| Alasan | Menyelaraskan desain dengan kontrak aplikasi sebelum melanjutkan perubahan layar produk. |
| Alternatif | Langsung mengganti seluruh admin atau mengadopsi perilaku prototype yang menyimpang; tidak dipilih. |
| Dampak | Fondasi pada branch terpisah, menu berizin tetap tersedia, implementasi tahap berikutnya masih terpisah. Instruksi ini tidak mengotorisasi deployment redesign. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED; IMPLEMENTED / LOCAL_VALIDATED / NOT_DEPLOYED. Source 5e21b14c11f6190024789e4e18870f5ca604d796. BUSINESS_READY tidak dinaikkan. |
| Dokumen terkait | [Product](products/coyabag/PRODUCT.md), [Dossier](products/coyabag/DOSSIER.md), [Gaps](GAPS.md) |

Melanjutkan DEC-348; persetujuan implementasi hanya scope tahap 0–1. Detail tahap selanjutnya tetap mengikuti strategi dan otorisasi yang relevan.

Catatan validasi: **CONFIRMED — CI_RELEASE_BLOCKED.** CI exact code `5e21b14c11f6190024789e4e18870f5ca604d796`: Frontend QA, Cart Browser QA dan MySQL lulus (646 tests / 6.075 assertions); Backend QA berhenti pada audit dependency Composer existing sebelum build/suite SQLite. Lockfile tidak berubah pada fondasi ini. Seluruh CI belum hijau; perlu dependency remediation dan pengujian ulang sebelum release. Laporan final source [`e679a73cfc643b00193ed8df65a7e2bc7921c332`](https://github.com/notyourgas/coyabag/commit/e679a73cfc643b00193ed8df65a7e2bc7921c332) hanya menambah hasil CI, tanpa perubahan runtime. Production tetap tidak berubah.

## DEC-348 - Menyiapkan redesign admin produk COYABAG melalui Stitch

| Field | Isi |
|---|---|
| Tanggal | 2026-12-11 |
| Topik | Paket UI/UX pengelolaan produk admin COYABAG |
| Keputusan | Menyiapkan paket redesign untuk Stitch berdasarkan video referensi Seller Center dari client; fokus saat ini pengelolaan produk. |
| Alasan | Operator/client meminta pengalaman admin yang mengikuti pola referensi. |
| Alternatif | Meneruskan uji checkout pada turn ini; fokus dialihkan ke paket desain sesuai arahan terbaru. |
| Dampak | Brief lengkap dan tiga layar utama menjadi bahan review; kontrak stok, publikasi dan permission existing dipertahankan. Tidak mengotorisasi deploy atau seluruh fitur marketplace. |
| Pemberi keputusan | Andreas, meneruskan masukan client |
| Status | CONFIRMED untuk permintaan paket; keputusan visual rinci PROPOSAL, implementasi belum dimulai. |
| Dokumen terkait | [COYABAG Product](products/coyabag/PRODUCT.md), [Dossier](products/coyabag/DOSSIER.md), [Gaps](GAPS.md) |

Catatan 11 Desember 2026: **CONFIRMED**, Andreas meminta review hasil Stitch dan strategi implementasi. Desain sudah tersedia dan review terbatas selesai; blueprint rinci tetap **PROPOSAL**, bukan persetujuan seluruh detail visual atau izin implementasi/deploy. Strategi source `9fd89ac92e94848f8f06a402c3d1d73755769620`; lihat [COYABAG Product](products/coyabag/PRODUCT.md).

## DEC-347 - Uji create/cancel J&T production terkontrol

Tanggal 10 Desember 2026. **CONFIRMED.** Andreas meminta uji create dan cancel production setelah integrasi diaktifkan. Scope pelaksanaan satu kiriman sintetis prepaid/dropoff berlabel API TEST, dari dan ke gudang COYABAG sendiri di Kartoharjo–Kota Madiun, langsung dibatalkan sebelum handoff. Alasan: memverifikasi kontrak API dengan credential production aktual. Alternatif berhenti pada sandbox/read-only tidak memenuhi permintaan baru ini. Dampak: satu AWB production diterima dan referensi yang sama dikonfirmasi batal; tidak membuat transaksi customer, pickup atau paket fisik. Tidak mengubah keputusan penundaan kasus 8/12 atau mengklaim tracking dan physical UAT selesai. Pemberi keputusan: Andreas. Status: PRODUCTION_CREATE_CANCEL_VERIFIED, physical UAT pending. Rujukan: [Product](products/coyabag/PRODUCT.md), [Dossier](products/coyabag/DOSSIER.md), [Gaps](GAPS.md).

## DEC-346 - Aktivasi J&T COYABAG dengan origin gudang live

Tanggal 10 Desember 2026. **CONFIRMED / PRODUCTION_ACTIVATED.** Andreas mengotorisasi deployment dan aktivasi J&T, lalu secara eksplisit memilih gudang live Kartoharjo–Kota Madiun untuk production. Alasan: origin harus konsisten dengan alamat warehouse tersimpan. Alternatif mempertahankan Taman dari pengujian tidak dipilih untuk production; histori sandbox Taman tetap valid untuk scope lamanya. Dampak: source `4f13f6af60a547eb60e8db273e15c10dd9fb7657`, release `20261210-4f13f6a`, memakai origin `MDN / MDN001`; alamat warehouse existing dipertahankan. Scope prepaid/dropoff tanpa COD/asuransi tetap. Ini bukan klaim physical UAT selesai atau waiver kasus 8/12. Pemberi keputusan: Andreas. Rujukan: [Product](products/coyabag/PRODUCT.md), [Dossier](products/coyabag/DOSSIER.md), [Gaps](GAPS.md).

## DEC-345 - Scope UAT J&T COYABAG dari Madiun

Tanggal 9 Desember 2026. **CONFIRMED.** Andreas menetapkan origin Taman–Kota Madiun, mengonfirmasi scope tanpa COD/asuransi sudah disetujui, dan meminta kasus perubahan berat serta pembatalan setelah pickup (8/12) dilewati sementara. Alasan: melanjutkan pengisian test case untuk verifikasi akses production. Alternatif mengikuti origin Jakarta pada template atau menunggu dua kasus berbantuan J&T tidak dipilih untuk putaran ini. Dampak: 12 skenario lain dijalankan dan lulus di sandbox; kasus 2/4 NOT_APPLICABLE, 8/12 DEFERRED_BY_OWNER. Penundaan bukan waiver atau PASS dari J&T dan bukan izin aktivasi production. Pemberi keputusan: Andreas. Status: scope diterapkan, dokumen hasil menunggu pengajuan/review J&T. Source laporan `0260e8575b60d005d799898533e8a737796bb9d3`, adapter aplikasi `aa7b3f2ad1080907137346533dc0187e8409fc1f`. Dokumen terkait: [COYABAG Product](products/coyabag/PRODUCT.md), [COYABAG Changelog](products/coyabag/CHANGELOG.md), [Gaps](GAPS.md).

## DEC-344 — Adopsi penggunaan ON SITE dengan identitas Arkarupa tetap

Tanggal 4 Desember 2026. **CONFIRMED.** Andreas meminta strategi pengadopsian dan mengikuti penggunaan website referensi ON SITE, dengan font/branding tetap. Arkarupa mempertahankan Plus Jakarta Sans/logo/nama/monokrom; alur perusahaan/proyek, wizard, editor volume dalam halaman, penawaran/baseline dan operasional mengikuti acuan tersebut. Penyesuaian harga draft dibatasi pada proyek; master/histori/approval/snapshot dan backend Laravel tetap. Alasan: menyelaraskan penggunaan dengan aplikasi referensi yang sudah dibuat. Alternatif mempertahankan alur R2/sidebar volume lama digantikan untuk bagian interaksi tersebut; DEC-336/337 dan kebutuhan data/draf pada DEC-338 tetap sepanjang tidak bertentangan. Dampak: rebaseline R2 belum dikerjakan ke strategi ADP delapan batch/32 ID, semuanya rencana; tidak ada deployment/aktivasi/izin baru. Pemberi keputusan: Andreas. Source strategi `385b7225c059a09d37e79b59a39d4c816d65462c`. Dokumen terkait: [Arkarupa](products/sagadevs/ARKARUPA.md), [Product](products/sagadevs/PRODUCT.md), [Changelog](products/sagadevs/CHANGELOG.md). Urutan batch merupakan PROPOSAL, bukan implementasi selesai.


## DEC-343 - Voucher studio dibatasi berdasarkan tanggal dan hari sesi

Tanggal 2026-12-03. **CONFIRMED.** Andreas meminta voucher persentase untuk seluruh sesi pada periode kampanye tertentu, khusus Senin–Jumat. Aturan disimpan sebagai cakupan semua paket, periode penukaran, rentang tanggal sesi dan hari sesi weekdays. Mode durasi digunakan tanpa kuota tambahan yang tidak diminta. Kode, nominal dan rincian kampanye tetap restricted; pembuatan voucher tidak menjadi izin banner, pesan customer, booking atau pembayaran uji. Alternatif hanya membatasi hari saat kode dimasukkan dapat memberi diskon pada sesi akhir pekan dan tidak memenuhi maksud sesi weekdays. Konfigurasi production tersimpan dan preview aturan lulus pada runtime yang sama. Pemberi keputusan: Andreas. [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md).

## DEC-342 - Perpanjangan Daily Dose hingga 31 Desember 2026

Tanggal 2026-12-02. **CONFIRMED.** Andreas meminta aktivasi kembali Daily Dose Rp12.000 sampai 31 Desember 2026. Alasan: melanjutkan penawaran lima minuman pilihan pada 09.00–14.00 WIB. Alternatif memperpanjang promo Studio atau seluruh menu tidak diminta. Dampak: akhir kampanye menjadi 1 Januari 2027 pukul 00.00 WIB eksklusif; aturan menu, tambahan berbayar, kanal dan voucher tetap. Status: production-activated melalui publikasi katalog revisi 28 / versi 215 pada 2 Desember 2026 setelah jeda layanan yang dikonfirmasi Andreas; readback publik/Owner, quote Rp60.000 untuk lima menu, serta batas tanggal/jam lulus. Aplikasi tetap pada source `486fe3dd804aa03e221aee342e9dfa92e8fe8d39`. Pemberi keputusan: Andreas. [SagaOPS](products/sagaops/PRODUCT.md).

## DEC-341 - Ekspor absensi custom date dalam Excel

Tanggal 2026-11-29. **CONFIRMED.** Andreas menyetujui implementasi dan aktivasi production untuk laporan absensi berdasarkan rentang tanggal dengan workbook Ringkasan dan Detail Harian. Alasan: memudahkan pengambilan data tanggal tertentu dan pembacaan di Excel. Alternatif CSV rekap bulanan saja belum memenuhi rincian harian. Rilis `838ddf2bf53b98c026352eeb9cdd5297de24778c` memakai rentang inklusif maksimal 62 hari dan data penuh dari server. Status: production-activated setelah Linux 51/51, pemulihan, monitor dan unduhan Owner terverifikasi; fixture blocker checkpoint sebelumnya telah ditutup. Payroll dan fakta absensi tidak diubah. Pemberi keputusan: Andreas. [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Changelog](products/sagaops/CHANGELOG.md).

## DEC-334 - Paket Coffee + Cheesecake Rp30.000 di Kiosk

Tanggal 2026-11-24. **CONFIRMED.** Andreas meminta paket satu cheesecake Original atau Brownies dengan satu Americano, Cafe Latte, Cappucino, Es Kopi Saga atau Saga Premium, total Rp30.000, berlaku sampai 30 November 2026. Alasan: memudahkan upselling melalui kategori khusus Kiosk. Alternatif mengubah harga satuan seluruh menu tidak dipilih karena harga normal harus tetap tersedia. Implementasi kode `bc08cd9101b1d05141a39a7cdcc8590c2ecccf39` dan kampanye sudah production-activated melalui katalog publikasi 27 / versi 212. Quote production dan kesamaan foto reguler terverifikasi; UAT fisik masih terbuka. Pemberi keputusan: Andreas. [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Changelog](products/sagaops/CHANGELOG.md).

## DEC-332 - Enam menu KopiSaga dalam Mont Blanc dan Bakery & Cheesecake

Tanggal 2026-11-20. **CONFIRMED.** Andreas menetapkan Garlic Bread Rp18.000, Sourdough Cranberry Cheese Rp18.000, Double Choco Rp16.000 dan tiga Montblanc masing-masing Rp18.000. Bakery digabung dengan cheesecake; kategori Mont Blanc dibuat untuk Or, Apple dan Berry Montblanc. Berry menggunakan satu irisan strawberry. Alasan: menu baru tersedia konsisten pada kasir dan kiosk dengan foto yang sama. Alternatif memisahkan bakery dari cheesecake tidak dipilih. Implementasi melalui publikasi katalog 26 / versi 209 pada runtime `58873e1d6f9efbc1b4c1a40d77f21b2b7f164359`; stok fisik, HPP dan promo tetap. Pemberi keputusan: Andreas. Rujukan: [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Changelog](products/sagaops/CHANGELOG.md).

## DEC-331 - Add-on dapat ditumpuk tanpa batas jumlah

Tanggal 2026-11-19. **CONFIRMED.** Andreas meminta semua additional print, waktu dan orang dapat ditumpuk berulang pada semua sesi. Pilihan yang sama harus menaikkan jumlah; admin juga dapat mengetik jumlah atau memakai tombol tambah/kurang. Validasi bilangan bulat positif, harga katalog server, izin/cakupan admin, idempotensi dan integritas tagihan tetap berlaku. Kapasitas peserta dan jadwal merupakan aturan terpisah; form link manual existing masih memerlukan pemrosesan tambahan oleh admin. Dampak: jumlah add-on tidak lagi tertahan satu per jenis dalam form booking manual. Implementasi production aktif pada source `d11a48f0fa96de9396aaaff7cf21af0016fc4b26`, release `20261119053217-d11a48f`; verifikasi independen dan Owner UI lulus. Alternatif mempertahankan pilihan tunggal tidak memenuhi kebutuhan operasional Andreas. Rujukan: [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md).

## DEC-330 - Paket internal aktif hanya pada booking manual

Tanggal 2026-11-19. **CONFIRMED.** Andreas meminta paket internal studio tersedia melalui admin atau link booking manual, disembunyikan dari website, mencakup seluruh pilihan background serta menggunakan add-on orang/cetak existing. Konfigurasi disimpan dan dibaca kembali pada production melalui sesi Owner. Tidak ada fitur add-on langsung pada form link manual baru; admin memeriksa pengajuan dan memasukkan tambahan sebelum konfirmasi. Data master studio dan bukti operasional tetap restricted. Alternatif mempertahankan paket belum tersedia ditolak oleh permintaan penambahan ini. Dampak hanya konfigurasi katalog; source/release dan harga SaaS tetap. Rujukan: [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md).

## DEC-329 — Prioritaskan Riwayat poin dan Scan QR Kiosk di Beranda

19 November 2026. **CONFIRMED.** Andreas menetapkan dua tombol Beranda: Riwayat poin di kiri dan Scan QR Kiosk di kanan. Pilihan ini menggantikan susunan tiga tombol DEC-328. Simbol P dan angka saldo mendapat baris utama, dengan progres XP dikelompokkan di bawahnya.

## DEC-328 — Sejajarkan tiga tombol cepat Beranda Saga Member

19 November 2026. **CONFIRMED.** Andreas memilih tampilan saldo dan XP dari referensi Beranda kedua. Letakkan Lihat kartu, Scan QR Kiosk, dan Reward poin di bawah kartu dalam satu baris. Tampilkan saldo dengan simbol P dan angka, Riwayat poin di bawahnya, serta progres XP di kanan. Besaran saldo tetap mengikuti format angka Indonesia. Implementasi dan status validasi tercatat di changelog Saga Platform. Keputusan ini digantikan oleh DEC-329.

## DEC-327 — Gunakan prototype r10 sebagai acuan tampilan Saga Member produksi

18 November 2026. **CONFIRMED.** Andreas menetapkan [prototype r10](https://851aca3c.saga-member-preview.pages.dev/) sebagai acuan tampilan dan pengalaman member pada website produksi. Data dan alur autentikasi serta transaksi mengikuti sistem produksi. Rincian rilis tercatat di changelog Saga Platform.

## DEC-326 — Aktivasi redesign Saga Member

18 November 2026. **CONFIRMED.** Andreas menyetujui implementasi dan aktivasi redesign Saga Member pada aplikasi produksi, mengikuti visual dan aturan check-in pada DEC-325. Alasan keputusan adalah menyelesaikan alur yang sudah ditinjau pada preview dan menghubungkannya ke akun, ledger, dan kiosk yang sebenarnya. Scope meliputi Beranda, Reward, Kartu, Akun, Riwayat, daily check-in dan QR kiosk. Kopi Saga dengan akun uji dipilih untuk UAT fisik. Bukti release ada pada changelog Saga Platform.

## DEC-325 — Preview redesign dan daily check-in Saga Member

Tanggal: 18 November 2026. Pemberi keputusan: Andreas. Status: **CONFIRMED** untuk desain/preview. Keputusan: memakai Instrument Serif + Plus Jakarta Sans dan palet coklat/hitam/ivory; member memindai QR di layar kiosk; daily check-in 1 poin per tanggal WIB dengan bonus 10 poin setelah tujuh hari berturut-turut (total 17), tanpa XP. Preview dipublikasikan di proyek Cloudflare Pages tersendiri untuk review, dengan data sintetis terpisah per browser. Alasan: mengevaluasi UI/UX, motion dan fitur sebelum integrasi. Alternatif total mingguan 10 poin tidak dipilih. Dampak: belum menjadi aktivasi loyalty/QR produksi. Dokumen terkait: products/saga-platform/PRODUCT.md, products/saga-platform/CHANGELOG.md, CHATGPT_MASTER_KNOWLEDGE.md, GAPS.md dan SYNC_STATUS.md.

## DEC-324 — Demo publik Arkarupa dan Change Log

14 November 2026. CONFIRMED. Andreas memilih prototype publik tanpa login berisi proyek terisi dan proyek kosong, dengan Plus Jakarta Sans, monokrom dan Change Log sebelum/sesudah. Penyimpanan browser memberi percobaan yang terpisah per proyek. Gunakan tujuh kode awal terverifikasi dan data fiktif. Katalog lengkap menyusul sebagai referensi bersama. [Detail rilis](products/sagadevs/ARKARUPA.md).

## DEC-323 — Batasi rollback dan relokasi backup historis VPS

10 November 2026. CONFIRMED. Andreas menetapkan maksimal dua rollback untuk tiap keluarga rilis, selain versi aktif. Pemangkasan VPS 10 November memakai target pemulihan yang dicocokkan dengan riwayat rilis dan salinan arsip yang bisa dibaca. Backup historis yang disetujui boleh dilepas dari VPS setelah dua salinan terenkripsi dan uji pemulihan diverifikasi. Simpan bukti pemulihan dan backup terbaru. Terapkan pemeriksaan yang sama saat retensi diperluas ke keluarga lain.

## DEC-322 — Pensiunkan prototipe Snap-and-Fit dari VPS bersama

10 November 2026. CONFIRMED. Andreas memilih memensiunkan prototipe untuk memberi ruang bagi proyek baru. Pemulihan database dan verifikasi arsip mendahului pelepasan runtime. Alamat API prototipe mengembalikan HTTP 410. Riwayat dan status source tercatat pada produk Snap-and-Fit.

## DEC-321 - Pisahkan visibilitas website dari status aktif paket SagaBook

Tanggal 2 November 2026. CONFIRMED. Pemberi keputusan: Andreas. Paket dapat disembunyikan dari website booking sambil tetap aktif untuk booking manual admin dan QR/link manual, dengan harga katalog server. Alasan: menyediakan paket operasional tertentu tanpa menawarkannya pada katalog website. Alternatif menyembunyikan dengan Draft menghentikan booking manual sehingga tidak memenuhi workflow. Dampak: kontrol visibilitas tersendiri, validasi booking publik dan schema aditif default tampil, dengan akses booking lama tetap didukung. Aktivasi production diminta secara eksplisit dan selesai pada source ce07e76f / release 20261102101058-ce07e76, independent verification 23/23 PASS. Konfigurasi katalog studio yang diminta disimpan dan dibaca ulang melalui Owner; rinciannya tetap restricted. Authenticated UI/manual/QR readback lulus tanpa booking/pembayaran baru. Rollback wajib mempertahankan batas visibilitas. BUSINESS_READY seluruh produk tetap mengikuti acceptance terpisah. Dokumen terkait: products/sagabook/PRODUCT.md, products/sagabook/DOSSIER.md, products/sagabook/CHANGELOG.md, changelog/PORTFOLIO_CHANGELOG.md, CHANGELOG.md, CHATGPT_MASTER_KNOWLEDGE.md dan SYNC_STATUS.md.

## DEC-320 - Gunakan VA Multiple Banks yang tersedia pada akun DOKU

Tanggal 1 November 2026. CONFIRMED. Pemberi keputusan: Andreas. Setelah meminta seluruh pilihan VA dan dropdown bertema, Andreas memilih layanan Virtual Account (Multiple Banks) dan login ulang Chrome untuk konfigurasi. Alasan: pelanggan memilih bank lalu melihat nomor VA langsung di SagaBook. Scope mengikuti kanal merchant aktif/terverifikasi, dengan pilot studio yang sama. Alternatif menampilkan bank tanpa metadata atau membuka semua tenant tidak dipilih. Dampak: dua belas kanal SNAP aktif, notifikasi dibaca ulang, key/credential dan Checkout existing dipertahankan. Source5ffda40 / release20261101095852-5ffda40 serta public readback/Owner preview terverifikasi. Mandiri/BCA/BJB belum terkonfigurasi pada daftar SNAP yang diperiksa. Paid/per-bank live/settlement/iPhone fisik tetap OPEN. Dokumen terkait: products/sagabook/PRODUCT.md, products/sagabook/CHANGELOG.md, CHATGPT_MASTER_KNOWLEDGE.md, GAPS.md dan SYNC_STATUS.md.

## DEC-319 - Perluasan bank dan pemilih bank sesuai tema

Tanggal 1 November 2026. CONFIRMED. Pemberi keputusan: Andreas. Setelah melaporkan booking berhasil, Andreas meminta semua bank/VA tersedia dan pemilih bank mengikuti font, warna serta tombol SagaBook. Alasan: dropdown bawaan browser tidak sesuai tampilan booking. Scope perluasan metode mengikuti status merchant terverifikasi; cakupan studio pilot tetap. Alternatif menampilkan bank tanpa metadata atau membuka semua tenant tidak dipilih. Dampak selesai: pemilih bank bertema pada source6f0c012 / release20261101060150-6f0c012 aktif. Perluasan bank belum dilaksanakan karena login DOKU kedaluwarsa; status/routing/notifikasi serta kontrak SNAP tiap bank perlu dibaca sebelum aktivasi. BRI satu studio tetap aktif, tanpa order/payment/refund/payout agent. Dokumen terkait: products/sagabook/PRODUCT.md, products/sagabook/CHANGELOG.md, CHATGPT_MASTER_KNOWLEDGE.md, GAPS.md dan SYNC_STATUS.md.

## DEC-318 - Publikasi rekomendasi kebijakan booking satu studio

Tanggal 1 November 2026. CONFIRMED. Pemberi keputusan: Andreas. Instruksi: sesuaikan kebijakan mengikuti rekomendasi dan aktifkan agar pemilik dapat mencoba booking sendiri. Scope satu studio milik founder. Keputusan: selaraskan teks reschedule dengan aturan efektif 24 jam dan satu kali gratis; jelaskan review pembatalan/refund, transparansi pembayaran serta persetujuan promo/foto terpisah. Alasan: teks lama 48 jam tidak sesuai aturan aktif dan pelanggan memerlukan ketentuan jelas sebelum booking. Alternatif mengubah angka aturan atau memberlakukan kebijakan ke seluruh studio tidak dipilih. Dampak: dua field kebijakan terpublikasi dan terbaca di UI; angka finansial, studio lain dan booking lama tidak diubah. Source8130fac / release20261101020512-8130fac tetap. Booking publik dan pilot BRI satu studio aktif, uji create/paid/settlement serta iPhone fisik tetap OPEN. Dokumen terkait: products/sagabook/PRODUCT.md, products/sagabook/DOSSIER.md, products/sagabook/CHANGELOG.md, CHATGPT_MASTER_KNOWLEDGE.md, GAPS.md dan SYNC_STATUS.md.

## DEC-317 - Burst sementara untuk menyelesaikan publikasi Cake

Tanggal30Oktober2026. CONFIRMED. Andreas menjawab "Ya, naikkan sementara"
untuk batas database1GiB, maksimal5menit, lalu dikembalikan. Alasan: penulisan
katalog sebelumnya mencapai batas384MiB. Alternatif menunda publikasi tidak
dipilih. Scope satu kali: selesaikan tiga Cake dan pengecualian Trial Opening;
tidak mengizinkan kenaikan permanen atau pembelian kapasitas. Dampak aktual:
47detik, batas352/384MiB kembali, CPU tetap, tanpa restart pada penyelesaian.
Publikasi15 dan read-back production lulus. Dokumen terkait:
products/sagaops/PRODUCT.md, products/sagaops/CHANGELOG.md, GAPS.md dan
SYNC_STATUS.md. Sumber: jawaban langsung Andreas serta verifikasi executor.

## DEC-316 - Harga tiga Cake dan pengecualian Trial Opening

Tanggal29Oktober2026. CONFIRMED. Pemberi keputusan: Andreas. Menu/Kiosk memakai
BURNT CHEESECAKE Rp22.000, BROWN CHEESE Rp23.000 dan ICEBERG CHEESECAKE
Rp25.000; ketiganya dikecualikan dari diskon TRIAL OPENING. Alasan: instruksi
harga dan pengecualian produk langsung dari pemilik. Alternatif diskon semua
produk tidak berlaku untuk ketiganya. Dampak: pricing dan aturan promo Cake;
stok fisik/HPP tidak berubah. Status awal dua draf/BLOCKED telah digantikan
pada30Oktober2026: publikasi15 aktif, tiga harga dan pengecualian diskon
terverifikasi pada katalog/quote Kiosk production.
Dokumen terkait: products/sagaops/PRODUCT.md, products/sagaops/CHANGELOG.md,
CHATGPT_MASTER_KNOWLEDGE.md, GAPS.md dan SYNC_STATUS.md.

## DEC-315 - Relokasi terbatas backup historis setelah salinan terverifikasi

Tanggal29Oktober2026. CONFIRMED. Pemberi keputusan: Andreas. Tiga grup backup
historis terenkripsi boleh dipindahkan ke penyimpanan lokal, dan file asal server
baru dilepas setelah seluruh ukuran danSHA256 sesuai. Backup terbaru, database
aktif, release aktif dan rollback wajib tetap tersedia. Alternatif menghapus
cadangan tanpa salinan atau memperluas izin pengarsipan aplikasi ditolak.
Dampak:18file historis berhasil direlokasi, backup terbaru dan uji pemulihan serta
salinan terenkripsi di luar server PASS. Ini izin satu kali untuk grup yang
disetujui, bukan izin penghapusan backup lain atau pemulihan database produksi.
Hotfix0ed0016 masih IMPLEMENTED_NOT_DEPLOYED karena blocker laporan terpisah;
izin ini tidak menonaktifkan health, readiness atau gate recovery. Sumber:
konfirmasi langsung Andreas dan bukti verifikasi executor. Dokumen terkait:
products/sagaops/PRODUCT.md, products/sagaops/CHANGELOG.md, GAPS.md, SYNC_STATUS.md.
## DEC-314 - QRIS Kiosk memakai total nota dan konfirmasi PIN staf

CONFIRMED. Andreas,28Oktober2026: nominal QRIS diisi otomatis dari total nota;
edit oleh staf tetap tersedia. Hapus input referensi merchant dan checklist
QRIS dari pop-up. Staf memeriksa pembayaran lalu memasukkan PIN dan konfirmasi;
bukti operasional dikelola staf di luar POS. Integrasi pengiriman WhatsApp
baru tidak termasuk scope ini. PIN, atribusi, guard pembayaran, audit dan
idempotensi bertahan; pembayaran manual bukan settlement otomatis.
Alternatif wajib mengetik nominal/referensi dan checklist digantikan untuk
mengurangi pekerjaan berulang. Source `a759f0303b984662639432ef6bf2e9c7857ff266`,
IMPLEMENTED_NOT_DEPLOYED; Linux159PASS, kapasitas/aktivasi mengikuti PRODUCT.
Tidak mengubah layout nota atau printer; keputusan HR DEC-313 tetap berlaku.
Pembaruan eksekusi28Oktober2026: dicakup source gabungan
`a759f0303b984662639432ef6bf2e9c7857ff266`, PRODUCTION_ACTIVATED,
Linux159PASS dan verifikasi native/Owner/browser PASS. Status
IMPLEMENTED_NOT_DEPLOYED di atas adalah checkpoint historis sebelum aktivasi.


## DEC-313 - Owner dapat menerima konflik pertukaran yang disepakati staf

Tanggal28Oktober2026. CONFIRMED. Pemberi keputusan: Andreas. Setelah kedua staf
sepakat melalui pengajuan/penerimaan rekan, Owner dapat menyetujui pertukaran
meski ada bentrok jadwal, cuti atau jeda istirahat; risiko operasional diterima
staf dan Owner. Konflik dicatat pada audit, tidak menjadi penolakan otomatis
untuk keputusan Owner. Batas keutuhan data/akses dan aturan generator roster
tetap. Alternatif penolakan otomatis seluruh konflik pada tahapOwner digantikan.
Dampak: keputusan dan pengalaman persetujuan HR serta kalender Admin diperbaiki.
Source3047ccbcae9559a98f9f50f18e771b71c2127f6e/NATIVE_VALIDATED147PASS,
IMPLEMENTED_NOT_DEPLOYED. Status aktivasi mengikuti products/sagaops/PRODUCT.md.
Dokumen: products/sagaops/PRODUCT.md, products/sagaops/CHANGELOG.md, GAPS.md.
Pembaruan eksekusi28Oktober2026: dicakup source gabungan
`a759f0303b984662639432ef6bf2e9c7857ff266`, PRODUCTION_ACTIVATED,
Linux159PASS dan verifikasi native/Owner/browser PASS. Status
IMPLEMENTED_NOT_DEPLOYED di atas adalah checkpoint historis sebelum aktivasi.

Validasi Owner pada satu pengajuan produksi sah setelah penerimaan rekan
PASS: pertukaran atomik, kepemilikan tarif, peringatan audit, readback API/SQL
dan kalender390/1280. Tidak membuat persetujuan rekan atau absensi palsu.


## DEC-312 - Memori database sementara untuk publikasi menu

CONFIRMED. Andreas, 27 Oktober 2026, memberi persetujuan langsung untuk
menaikkan sementara maksimum database dari384MiB ke1GiB selama maksimal5menit,
lalu mengembalikannya. Eksekusi aktual262detik, soft256MiB/hard384MiB kembali
berlaku, CPU dan batas aplikasi tetap. Tidak membeli kapasitas baru.
Persetujuan ini tidak mengizinkan kenaikan permanen atau penghapusan folder lama.
Publikasi katalog14 berhasil pada source3ee0a1bd9a0847ee7c4be952b4d83bc4d9afd26e.

## DEC-311 - Bagel dan Cake Coming Soon

CONFIRMED. Andreas, 27 Oktober 2026: munculkan Bagel dan Cake pada Kiosk,
Kasir dan e-menu; Cake berisi Cheesecake dan Tiramisu Cake, semuanya masih
Coming Soon. Menu terlihat tetapi tidak bisa dipesan; harga Cake belum
ditetapkan. Source 3ee0a1bd9a0847ee7c4be952b4d83bc4d9afd26e, katalog 142/publikasi
14. Tidak ada perubahan stok fisik/HPP.

## 2026-10-27 - Selisih kertas closing dihitung ulang saat input manual berubah

ID: DEC-SAGABOOK-CLOSING-LIVE-VARIANCE-20261027-01. CONFIRMED, Andreas.
Selisih menampilkan sisa yang belum dijelaskan: kekurangan3 dan rusak2 menjadi
kekurangan1; Invitation manual1 lagi menjadi0. Preview dan validasi mengikuti
angka tersebut tanpa menunggu simpan/submit. Jumlah manual tersimpan serta
pemakaian booking selesai tidak dihitung dua kali. Keputusan ini tidak mengubah
aturan konsumsi paket, hak akses, approval, stok asli atau activation cabang.
Implementasi source [34dcf2a](https://github.com/notyourgas/sagabook/commit/34dcf2af0dd11b0f4db150be6c88e2cd44fa6362),
LOCAL_VALIDATED; status rilis mengikuti products/sagabook/PRODUCT.md.

## 2026-10-27 - Kalender harian Admin Studio menampilkan masuk dan libur

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / FEATURE_AVAILABLE.
Source [d6aab1e](https://github.com/notyourgas/sagaops/commit/d6aab1eb327644ed58e381217dc83ea045625c1e),
rollback terpilih 41095e4ca48c59990ec1fe7309af63060cdd4dcd. Schema 37 tetap.

ID: DEC-SAGAPOS-ADMIN-DAILY-CALENDAR-20261027-01. Tanggal: 27 Oktober 2026 WIB.
Pemberi keputusan: Andreas. Status: CONFIRMED. Keputusan: tampilan jadwal Admin
Studio serupa Barista agar per hari terlihat siapa masuk dan siapa libur. Alasan:
daftar shift per orang sulit dipakai membaca pembagian harian. Alternatif tetap
memakai daftar ditinggalkan. Dampak: kalender dan pembacaan periode ditambahkan;
form tulis, data tersimpan, payroll dan kalender Barista tetap. Dokumen:
products/sagaops/PRODUCT.md dan products/sagaops/CHANGELOG.md.

## 2026-10-27 - Jadwal Admin Studio dipindah ke Jadwal dan shift

ID: DEC-SAGAPOS-ADMIN-SCHEDULE-NAV-20261027-01. Tanggal: 27 Oktober 2026 WIB.
Pemberi keputusan: Andreas. Status: CONFIRMED. Keputusan: pindahkan tabel/form
jadwal Admin Studio ke Jadwal & shift dan sediakan tombol navigasi antara
Barista dan Admin. Alasan: jadwal admin sulit ditemukan di Absensi. Alternatif
tetap menaruh form di Absensi tidak dipilih. Dampak: lokasi pengaturan berubah;
data, API dan pembatasan role sama. Dokumen: products/sagaops/PRODUCT.md dan
products/sagaops/CHANGELOG.md.

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / FEATURE_AVAILABLE.
Source [41095e4](https://github.com/notyourgas/sagaops/commit/41095e4ca48c59990ec1fe7309af63060cdd4dcd),
rollback terpilih 3d72045ebdf2a179d0b82c8b8fc4c4c704f156e6. Schema 37 tetap.

## 2026-10-26 - Tukar libur sukarela dengan peringatan hari beruntun

ID: DEC-SAGAPOS-VOLUNTARY-DAY-OFF-20261026-01. Tanggal: 26 Oktober 2026.
Pemberi keputusan: Andreas. Status: CONFIRMED. Keputusan: boleh melewati target
hari kerja berturut-turut ketika staf bertukar libur secara sukarela; Andreas
menerima bahwa ini risiko yang dipilih staf. Alternatif menolak otomatis tidak
dipilih. Dampak: khusus Tukar libur, tampilkan peringatan dan tetap wajibkan
penerimaan rekan serta ACC Owner. Benturan jadwal, cuti, minimum istirahat dan
batas jam mingguan tetap memblokir; aturan roster/tukar shift biasa tetap sama.
Dokumen terkait: products/sagaops/PRODUCT.md dan products/sagaops/CHANGELOG.md.

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / FEATURE_AVAILABLE.
Source [5637158](https://github.com/notyourgas/sagaops/commit/56371581e67c3f509bd5f2d55971d097bcb5e40b),
rollback terpilih 8ab730757a857f443b489a36e4cd0896e20cc26c. Schema 37 tetap.

## 2026-10-26 - Tukar libur staf dengan persetujuan rekan dan Owner

ID: DEC-SAGAPOS-DAY-OFF-SWAP-20261026-01. Tanggal: 26 Oktober 2026.
Pemberi permintaan: Andreas. Status/klasifikasi: CONFIRMED untuk permintaan fitur
Tukar libur; batas awal adalah keputusan implementasi executor. Alasan: perubahan
libur perlu kesepakatan kedua staf dan keputusan Owner sebelum perubahan jadwal.
Implementasi memakai permohonan existing, kategori/outlet sama, weekday dan jam
shift sama. Alternatif: pertukaran tanpa persetujuan atau lintas kategori; tidak
diterapkan. Dampak: jadwal masa depan, roster dan penanda libur berubah atomik
setelah ACC; fee mengikuti tarif penerima. Dokumen:products/sagaops/PRODUCT.md dan
products/sagaops/CHANGELOG.md. UAT operasional nyata masih terbuka.

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / FEATURE_AVAILABLE.
Source [8595714](https://github.com/notyourgas/sagaops/commit/859571454908de236fc8d7498a9a615f59adb4eb),
rollback terpilih 028ff1974a32b1fb7e1c217612df10b97c55745f. Schema 37 tidak berubah.

## DEC-310 - SagaBook Owner menyimpan koreksi stok langsung

| Field | Isi |
|---|---|
| Tanggal | 2026-10-26 |
| Topik | Koreksi kertas foto dan packaging dari sesi Owner |
| Keputusan | Owner tidak memerlukan persetujuan kedua untuk koreksi stok yang diajukan sendiri. Restock dan stok awal tetap simpan langsung. Pengajuan peran lain tetap diperiksa terpisah. |
| Alasan | Pengaju dan pemberi keputusan pada sesi ini adalah Owner yang sama; langkah persetujuan ulang tidak diperlukan. |
| Alternatif | Semua peran boleh mengoreksi langsung; mempertahankan persetujuan ulang untuk Owner. Keduanya tidak dipilih. |
| Dampak | Role efektif server menentukan koreksi langsung; request dan movement tetap diaudit. Lock version, tenant/cabang, saldo nonnegatif dan idempotency dipertahankan. Pengajuan Owner lama dapat diproses eksplisit, tanpa persetujuan massal. |
| Pemberi keputusan | Andreas, instruksi langsung dalam percakapan. |
| Status | CONFIRMED; mengganti sebagian DEC-111 khusus pengecualian Owner. Status delivery mengikuti SagaBook PRODUCT. |
| Dokumen terkait | [SagaBook](products/sagabook/PRODUCT.md), [Dossier](products/sagabook/DOSSIER.md), [Coverage](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## 2026-10-26 - Opening Saga Studio tersedia untuk Staff Admin

ID: DEC-SAGAPOS-STUDIO-OPENING-20261026-01. Tanggal: 26 Oktober 2026.
Pemberi keputusan: Andreas. Status/klasifikasi: CONFIRMED. Masukkan checklist
opening Saga Studio untuk Staff Admin, mengikuti 54 poin yang diberikan dan enam
tambahan yang disepakati. Pertahankan delapan kelompok/urutan, ringkasan WA per
kategori, jam otomatis, pemeriksa opsional, dan identitas akun sebagai paraf.
Alasan: persiapan studio mudah ditelusuri tanpa antrean persetujuan. Alternatif:
memakai template kopi atau menambahkan ACC; tidak dipilih. Dampak: Staff Admin
memakai template dan riwayat Studio tersendiri, tanpa espresso dan batas jam.
Dokumen terkait: products/sagaops/PRODUCT.md dan products/sagaops/CHANGELOG.md.

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / FEATURE_AVAILABLE untuk
opening Studio. Source [028ff19](https://github.com/notyourgas/sagaops/commit/028ff1974a32b1fb7e1c217612df10b97c55745f),
rollback terpilih a828b2b4215b685766d731558d7fb64e0193a6f6. Fitur Kopi Saga serta
perbaikan HR, laporan, printer dan kiosk sebelumnya tetap terbawa.

## 2026-10-26 - Checklist opening dan closing Kopi Saga tersedia di portal staf

ID: DEC-SAGAPOS-CHECKLIST-20261026-01. Tanggal: 26 Oktober 2026. Pemberi keputusan:
Andreas. Status/klasifikasi: CONFIRMED. Keputusan: checklist operasional staf
langsung dipublikasikan setelah isian lengkap, tanpa ACC PIC/Owner dan tanpa jam
maksimal. Kalibrasi espresso berupa Time/Yield/Dose; ringkasan WA menggunakan
kategori, nama petugas dan tanggal. Staf menyalin lalu mengirim sendiri.
Alasan: alur harian mudah dikerjakan dan laporan grup tetap singkat. Alternatif
yang diganti: antrean pemeriksaan/ACC serta batas waktu publikasi. Dampak: status
Draft -> Dipublikasikan, riwayat revisi, pemeriksaan Owner hanya membaca laporan.
Implementasi dan deploy telah diotorisasi Andreas dalam thread fitur checklist.
Dokumen terkait: products/sagaops/PRODUCT.md dan products/sagaops/CHANGELOG.md.

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / FEATURE_AVAILABLE untuk
checklist operasional. Source aktif [a828b2b](https://github.com/notyourgas/sagaops/commit/a828b2b4215b685766d731558d7fb64e0193a6f6),
rollback terpilih 683583011d74f089f0bb5a76479db45a852f68ee. Rilis ini mempertahankan
perbaikan HR, laporan, printer dan kiosk sebelumnya.

## DEC-309 - Saga Studio transfer manual sementara

| Field | Isi |
|---|---|
| Tanggal | 2026-10-26 |
| Keputusan | Matikan pilihan payment gateway untuk booking baru Saga Studio Madiun dan pertahankan transfer manual. |
| Alasan | Instruksi langsung Andreas agar customer memakai transfer manual selama gangguan gateway. |
| Alternatif | Menunggu pemulihan provider dengan pilihan gateway tetap tampil; tidak dipilih. |
| Batas dan dampak | Scope studio yang diminta; rekening, QR statis, integrasi bersama dan pengaturan lain tetap. Manual 09.00-21.00 WIB; di luar jam itu tidak ada metode bayar tersedia selama gateway off. Bukti transfer diverifikasi studio. |
| Pemberi keputusan | Andreas, percakapan langsung. |
| Status | CONFIRMED / PRODUCTION_CONFIG_ACTIVATED; Owner/DB/public readback dan checkout PASS tanpa membuat booking/order/pembayaran. |
| Provenance | Runtime tetap 20261025165636-ec440e5, source ec440e5119f145dfe76318f1e81bb641c995ac63; tanpa deploy aplikasi. |
| Dokumen terkait | [SagaBook](products/sagabook/PRODUCT.md), [Dossier](products/sagabook/DOSSIER.md), [Gaps](GAPS.md) |

## 2026-10-26 - Penyelesaian dan deploy perbaikan HR serta laporan

CONFIRMED Andreas: selesaikan semua perbaikan absensi/form dan penghambat rilis,
pastikan jam shift revisi sesuai, lalu deploy. Dilaksanakan pada source f104bd0;
HR FEATURE_AVAILABLE, reporting readiness pulih dengan audit/budget lama utuh.
Jadwal/tarif tidak diubah ulang; uji HP staf asli tetap OPEN. Detail/provenance
pada [SagaOPS](products/sagaops/PRODUCT.md). Ini tidak mengesahkan pembayaran,
payroll, reset credential atau mutasi bisnis lain.

## 2026-10-26 - Pengajuan lupa absen harus jelas dan dapat dikirim

CONFIRMED Andreas: perbaiki UI/UX form dan penyebab pengajuan gagal. Kandidat
1b87819 menormalisasi foto kamera yang ditolak karena EXIF/ukuran; bukan menghapus
validasi bukti. Foto tetap opsional, waktu WIB/shift/alasan terlihat, status
pengiriman terkonfirmasi dan pengajuan duplikat tidak dianggap gagal. Pengajuan
hanya diterapkan setelah pemeriksaan Owner. LOCAL_VALIDATED, Linux107tesPASS,
IMPLEMENTED_NOT_DEPLOYED karena readiness laporan produksi belum sehat.

## DEC-307 - Kopi Saga TRIAL OPENING30% semua menu

| Field | Isi |
|---|---|
| Tanggal | 2026-10-26 |
| Keputusan | Naikkan promo Kopi Saga existing20% menjadi30% semua menu, nama persis TRIAL OPENING. |
| Alasan | Instruksi langsung Andreas untuk kampanye pembukaan. |
| Batas | Tanggal akhir tetap1November2026 WIB; kanal tetap Kiosk, Member voucher stacking dan identitas histori retained. Tidak mengubah harga dasar atau nota/printer. |
| Dampak | Native catalog133/publication13 ACTIVE; native30menu/live2Kiosk quotes PASS,0fake sales/payment/print. Application9620e02 tetap, tanpa deploy baru. |
| Pemberi keputusan | Andreas, instruksi langsung pada percakapan. |
| Status | CONFIRMED / MASTER_DATA_PUBLISHED / PRODUCTION_ACTIVATED khusus kampanye; reporting-health follow-up terpisah. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Dossier](products/sagaops/DOSSIER.md), [Gaps](GAPS.md) |

## 2026-10-26 - Alasan terlambat tidak menghapus keterlambatan

CONFIRMED Andreas: shift08.00 tetap menerima absen07.00–09.00 dan staf yang
terlambat menjelaskan kendalanya. Kandidat076c629 mewajibkan alasan10–500karakter,
menyimpan waktu server asli dan menit keterlambatan untuk Owner. Kebijakan waktu
sudah aktif; kolom alasan IMPLEMENTED_NOT_DEPLOYED, Linux105tesPASS dan menunggu
pemulihan readiness laporan. Tidak mengubah GPS/selfie, riwayat atau payroll.

## DEC-306 - Ringkasan Harian SagaPOS mengurangi teks bertumpuk

| Field | Isi |
|---|---|
| Tanggal | 2026-10-26 |
| Keputusan | Andreas meminta riset public repo dahulu dan UI yang lebih mudah dipindai. Implementasi mempertahankan style/stack SagaPOS, memakai empat angka utama, lima tab dan detail opsional dalam halaman yang sama. |
| Alasan | Ringkasan lama menumpuk penjelasan, judul dan rincian sehingga angka penting sulit dibaca. |
| Alternatif | Memasang dashboard/framework baru atau menyalin template; menampilkan seluruh penjelasan bersamaan. |
| Dampak | Referensi shadcn/ui, Tabler dan Tremor; tidak menyalin kode/aset/dependency. Source9620e02 deployed, Linux161PASS dan native verification PASS;78%lebih sedikit teks default pada data sintetis sama. Aturan uang dan printer tetap. |
| Pemberi keputusan | Andreas meminta hasil; pemilihan pola dan detail teknis oleh executor. |
| Status | CONFIRMED / PRODUCTION_DEPLOYED / FEATURE_AVAILABLE; Chromebook UI UAT dan report-worker startup hardening OPEN, bukan whole-product BUSINESS_READY. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Dossier](products/sagaops/DOSSIER.md), [Gaps](GAPS.md) |

## DEC-305 - Harga Saga Clouds dan pemetaan Oyen Sunkist

| Field | Isi |
|---|---|
| Tanggal | 2026-10-26 |
| Keputusan | Cookie Cloud, Berry Cloud, Choco Cloud masing-masing Rp20.000; Oyen Sunkist mengikuti resep Orange dan mempertahankan Rp18.000. Tambahkan menu yang belum ada ke kasir/kiosk dan buat gambar yang sesuai. |
| Alasan | Menyamakan katalog jual dengan SOP dan instruksi harga Andreas. |
| Alternatif | Membuat Orange duplikat; menebak harga; memakai gambar tanpa rujukan resep. |
| Dampak | Native catalog130/publication12 aktif; empat ilustrasi AI diberi label. Promo kiosk20% existing tetap, harga dasarClouds20000. |
| Pemberi keputusan | Andreas, instruksi dan konfirmasi langsung pada percakapan. |
| Status | CONFIRMED / MASTER_DATA_PUBLISHED; stock fisik/HPP tidak berubah, staff/device UAT dan SOP final OPEN. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Kopi Saga Recipes](products/sagadevs/KOPI_SAGA_RECIPES.md) |

## DEC-304 - Ringkasan Harian SagaPOS menyatukan penjualan dan uang diterima

| Field | Isi |
|---|---|
| Tanggal | 2026-10-25 |
| Topik | Dashboard penjualan, pembayaran, promo/member voucher dan uang laci |
| Keputusan | Owner memakai satu Ringkasan Harian dengan tanggal/shift, detail sumber dan CSV. Bedakan sales, payment-event receipts, cash change, modal/handover, refund dan sumber pengeluaran; pisahkan promo/voucher/Invitation/manual tanpa hitung ganda. |
| Alasan | Andreas ingin memahami penjualan harian dan uang nyata tanpa berpindah banyak laporan. |
| Alternatif | Panel terpencar; menjumlahkan tender/modal sebagai omzet; menyamakan QRIS POS dengan saldo bank. |
| Dampak | Read-only report deployed ef43989/rollback eef035d, Linux161PASS serta native production reconciliation/recovery/monitor PASS. Printing, pembayaran, history dan KDS OFF tetap; independent catalogue edits dipertahankan. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED / PRODUCTION_DEPLOYED / FEATURE_AVAILABLE; authenticated Owner/Chromebook UI UAT OPEN, bukan whole-product BUSINESS_READY. QRIS settlement/voucher refund-net/offline unsynced visibility tetap terpisah. |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [Dossier](products/sagaops/DOSSIER.md), [Changelog](products/sagaops/CHANGELOG.md) |

## DEC-303 - Ganti PIN Kiosk ditempatkan pada Bantuan staf

| Field | Nilai |
|---|---|
| Tanggal | 2026-10-25 |
| Keputusan | CONFIRMED: hapus tombol ganti PIN dari popup pembayaran; gunakan Bantuan (?) atas layar → Staf · Ganti PIN Kiosk. |
| Alasan | Memisahkan pengaturan staf dari konfirmasi pembayaran pelanggan. |
| Batas | Aturan PIN awal, otorisasi, merchant evidence, idempotency dan pending payment tetap. |
| Pemberi keputusan | Andreas, instruksi langsung pada percakapan produk. |
| Provenance | Runtimeeef035d/rollback690d93e, Linux95PASS dan production read-back. |
| Residual | Synthetic desktop/mobile PASS; live Chromebook UI UAT OPEN. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md) |

## DEC-302 - Jeda KDS dan kosongkan antrean, simpan history transaksi

| Field | Nilai |
|---|---|
| Tanggal | 2026-10-25 |
| Topik | KDS SagaPOS sementara nonaktif |
| Keputusan | CONFIRMED: Owner dapat aktif/nonaktif/clear; saat ini KDS OFF dan antrean lama disembunyikan. |
| Alasan | Perangkat KDS belum dipakai; bersihkan percobaan tanpa merusak laporan penjualan. |
| Batas | Order, payment, kas, audit dan print jobs tidak dihapus, dibatalkan atau dibuat selesai. |
| Resume | Hanya pesanan baru sejak diaktifkan kembali; backlog selama jeda tetap tersembunyi. |
| Pemberi keputusan | Andreas, jawaban langsung: kosongkan KDS; simpan riwayat transaksi. |
| Provenance | Application690d93e/rollbackf60e293; ops-runnerc9aa362, Linux308+63PASS dan production read-back. |
| Residual | Live Owner UI UAT OPEN; checker bukan konsumsi bahan yang bergantung PREPARING; bukan whole-product BUSINESS_READY. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md) |

## DEC-301 - Prototype resep Kopi Saga sementara publik tanpa login

| Field | Nilai |
|---|---|
| Tanggal | 2026-10-25 |
| Topik | Akses prototype resep operasional Kopi Saga |
| Keputusan | CONFIRMED: publik tanpa login untuk sementara di Cloudflare Pages; menggantikan pilihan awal khusus staf pada sesi yang sama. |
| Alasan | Memudahkan review prototype lewat link. |
| Alternatif yang dipertimbangkan | Cloudflare Access dengan allowlist email staf. |
| Dampak | Pengunjung dapat membaca resep; noindex tidak membatasi akses. Login staf belum diterapkan. |
| Pemberi keputusan | Andreas, jawaban langsung 25 Oktober 2026. |
| Status | CONFIRMED untuk prototype; SOP final dan BUSINESS_READY belum disahkan. |
| Dokumen terkait | [Kopi Saga Recipe Book](products/sagadevs/KOPI_SAGA_RECIPES.md) |


## DEC-300 - Voucher Kiosk setelah lookup empat karakter unik

| Field | Isi |
|---|---|
| Tanggal | 2026-10-25 |
| Topik | Hilangkan kode lengkap ulang untuk voucher Kiosk |
| Keputusan | Suffix yang cocok tepat satu akun dapat membuka/memilih voucher POS milik Member. Cek nama; collision tetap meminta full code. Server ownership/outlet/expiry, assisted cash, PIN/payment/idempotency tetap. Kasir/reward tidak diperluas. |
| Alasan | Andreas meminta penggunaan voucher langsung setelah login. |
| Alternatif | Syarat full-code DEC298; memilih akun pertama saat collision; self-confirmed payment; memperluas semua benefit ke suffix. |
| Dampak | Runtimece2519d/rollback2c02618, Linux258PASS dan backup/off-host/restore/recovery/activation/monitor PASS. Suffix bisa ditebak, bukan autentikasi kuat. Patch HPP UNMANAGED sah aktif tanpa edit data stok. Nota/printer/promo/katalog112 tetap. Approved SSH code-release + read-only Owner guard tidak memerlukan login dashboard baru. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED / PRODUCTION_DEPLOYED / FEATURE_AVAILABLE; Invitation spesifik dan voucher pelanggan UAT OPEN, bukan BUSINESS_READY |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Dossier](products/sagaops/DOSSIER.md), [SagaOPS Changelog](products/sagaops/CHANGELOG.md) |

## DEC-299 - Air Mineral 750 ml di Kasir dan Kiosk

| Field | Isi |
|---|---|
| Tanggal | 2026-10-25 |
| Topik | Menu Air Mineral 750 ml |
| Keputusan | Tambahkan di POS dengan harga dasar Rp6000 dan pilihan Dingin/Suhu ruang tanpa tambahan harga. Gunakan native katalog, tanpa panas/gula/topping, perubahan printer atau stok palsu. |
| Alasan | Permintaan menu tambahan langsung dari Andreas. |
| Alternatif | Hanya draft; dua SKU terpisah; ikut memakai opsi kopi; mengarang HPP/stok/foto merek. |
| Dampak | Katalog112/publikasi10 aktif di Kasir/Kiosk pada runtimec03e44e6. Native publish/read-back/UI/quote PASS; existing promo Kiosk20persen memberi Rp4800 dan Kasir Rp6000. Menu lama/nota/printer/promo tetap; stok fisik tidak berubah, HPP/foto belum diberikan. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED / MASTER_DATA_PUBLISHED / PRODUCTION_ACTIVATED; tanpa code deploy atau transaksi uji production |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Dossier](products/sagaops/DOSSIER.md), [SagaOPS Changelog](products/sagaops/CHANGELOG.md) |

## DEC-298 - Voucher Member mudah dipakai dari menu Kiosk

| Field | Isi |
|---|---|
| Tanggal | 2026-10-25 |
| Topik | Voucher milik Member setelah login dan akses menetap di kiri bawah menu Kiosk |
| Keputusan | Tampilkan voucher POS-applicable dengan Gunakan, lepas dan refresh. Short lookup tetap identity/points only; verifikasi kode lengkap untuk voucher. Discovery baca-saja dan aktual cart/server/payment guards dipertahankan. Jangan mengubah customer/checker layout atau printer. |
| Alasan | Voucher sebelumnya hanya terlihat di keranjang dan batas empat karakter tidak cukup jelas di layar. |
| Alternatif | Membuka redemption dari short lookup; menghabiskan voucher saat dipilih; menyamarkan provider error sebagai kosong; mengubah printer/layout untuk perubahan UI. |
| Dampak | Runtimec03e44e6/rollbackb5daed2, Linux168PASS, recovery/backup/off-host/activation/monitor dan live entry/API/assets PASS. Member backend, core schema, harga/promo/QRIS dan closing unchanged. Tidak ada transaksi production palsu atau cetakan. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED / PRODUCTION_DEPLOYED / FEATURE_AVAILABLE; voucher pelanggan/transaksi sah UAT OPEN, bukan BUSINESS_READY |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Dossier](products/sagaops/DOSSIER.md), [SagaOPS Changelog](products/sagaops/CHANGELOG.md) |

## DEC-297 - Closing staff dan laporan cetak tanpa mengubah nota customer

| Field | Isi |
|---|---|
| Tanggal | 2026-10-25 |
| Topik | Finalisasi opening, pengeluaran, closing dan serah terima SagaPOS |
| Keputusan | Gunakan fondasi existing, hitung modal nyata dan pengeluaran sesuai sumber, lalu simpan laporan/intent atomik pada closing yang sah. Cetak laporan lewat Native/WebUSB shared queue, bukan transaksi palsu. Pertahankan permission Owner/reviewer, layout customer/checker, printer, harga, QRIS dan promo. |
| Alasan | Staf memerlukan rekonsiliasi kas dan laporan menu/benefit/biaya yang tetap terbaca walau printer atau jaringan bermasalah. |
| Alternatif | Catat hitungan tanpa snapshot; samarkan laporan sebagai order; hitung ulang histori dengan harga terkini; kirim ulang otomatis saat hasil kertas belum pasti. |
| Dampak | Runtimeb5daed2/rollbackfe61b52, Linux217PASS, recovery/backup/off-host/activation/monitor dan live API/UI PASS. Tidak ada core migration atau pelonggaran authority. Belum ada closing production atau cetak fisik untuk acceptance. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED / PRODUCTION_DEPLOYED / FEATURE_AVAILABLE; kertas closing dan actual operational UAT OPEN, bukan BUSINESS_READY |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Dossier](products/sagaops/DOSSIER.md), [SagaOPS Changelog](products/sagaops/CHANGELOG.md) |

## DEC-296 - Sapaan Kak sebelum nama customer pada template WhatsApp

- Tanggal: 25 Oktober 2026; klasifikasi CONFIRMED; pemberi keputusan Andreas.
- Keputusan: template WhatsApp selalu memberi sapaan Kak sebelum nama customer.
- Alasan: menjaga gaya komunikasi customer yang konsisten.
- Alternatif: mengedit setiap template manual; dipilih formatter bersama agar
  template existing dan preview mengikuti aturan yang sama.
- Dampak: konfirmasi, pengingat, hasil foto, notifikasi pembayaran, parameter
  provider dan pesan bantuan booking memakai satu sapaan Kak; nama tersimpan tetap.
- Status: atas izin deploy Andreas, source fdf821d0e7c044aeaf5109a52ec9cd42c7b963f9
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED pada release20261025033517-fdf821d,
  rollback20261025013902-7a57582. Gate native/recovery/verifier PASS; preview
  UAT production masih OPEN karena sesi admin berakhir. Tidak mengirim pesan
  customer nyata; BUSINESS_READY tidak diklaim.
- Dokumen: SagaBook PRODUCT/DOSSIER/CHANGELOG, master, portfolio, GAPS dan sync.

## DEC-295 - Nama nota dan aktivasi Grand Opening sampai1November

- Tanggal:25Oktober2026; klasifikasi CONFIRMED; pemberi keputusan Andreas.
- Keputusan: Kiosk memakai nama Member atau nickname nonmember pada nota;
  aktifkan voucher Member eligible dan diskon publik20persen sampai1November.
- Alasan: identifikasi pelanggan pada nota dan promo pembukaan yang bisa dipakai
  nonmember maupun digabung dengan satu voucher eligible.
- Alternatif: diskon tanpa batas waktu, semua kanal, penggabungan tanpa syarat,
  atau perubahan layout/printer, tidak diterapkan.
- Dampak: katalog103/revisi9 KIOSK saja; akhir eksklusif2November2026 00:00WIB.
  Voucher dahulu,20persen sisa eligible; batas voucher tunai/online/PIN tetap.
  Metadata Atas nama baru tidak mengubah byte historis atau spacing/feed/cut.
- Status: runtimefe61b52/rollback729f351 deployed; Linux161PASS/recovery/live
  PASS, kampanye activated. UAT nama kertas dan penukaran aktual OPEN. Tidak ada
  transaksi/pembayaran/cetakan production palsu atau perubahan produk lain.
- Dokumen: SagaOPS PRODUCT/DOSSIER/CHANGELOG, master, GAPS, portfolio dan sync.

## DEC-294 - Admin reschedule sesi lewat dengan biaya tetap Rp30.000

- Tanggal: 25 Oktober 2026; klasifikasi CONFIRMED; pemberi keputusan Andreas.
- Keputusan: admin dapat memilih tanggal/jam berikutnya untuk sesi yang sudah
  lewat, dengan charge Rp30.000 dan status pembayaran charge yang bisa diubah.
- Alasan: operator perlu memindahkan sesi terlewat dan mencatat penerimaan biaya.
- Alternatif: menolak no-show atau memakai persentase biaya sebelum sesi;
  keputusan ini memakai nominal tetap khusus sesi lewat.
- Dampak: slot tersedia dipindahkan langsung; biaya terpisah paid/unpaid,
  finance/ledger tunggal, audit, batas cabang dan closing terkunci tetap dijaga.
- Status: atas izin deploy Andreas, source7a575827 aktif pada release
  20261025013902-7a57582, rollback20261024032813-b96e4fd. Gate native/recovery dan
  verifier23/23 PASS. UAT alur admin production OPEN karena sesi berakhir;
  BUSINESS_READY tidak diklaim.
- Dokumen: SagaBook PRODUCT/DOSSIER/CHANGELOG, master, GAPS dan SYNC_STATUS.

## DEC-293 - Promo publik dapat digabung dengan voucher Member secara opt-in

- Tanggal:24 Oktober2026; klasifikasi CONFIRMED; pemberi keputusan Andreas.
- Keputusan: implementasikan sampai usable promo non-Member di Kiosk/Kasir dan
  penggabungan satu voucher Member bila Owner mengizinkan per promo.
- Alasan: promosi seperti Grand Opening tidak mensyaratkan keanggotaan dan
  pelanggan Member tetap dapat memakai voucher yang eligible.
- Alternatif: selalu eksklusif atau menumpuk semua benefit secara otomatis,
  tidak dipakai. Default penggabungan tetap OFF.
- Dampak: voucher dahulu, persen/rupiah atas sisa eligible, dua rincian/alokasi
  tercatat; tier/reward/manual/Invitation tetap terpisah. Kiosk tunai/online/PIN.
- Status: source/runtime729f351 deployed, rollback7b97534, Linux108PASS dan live
  Owner/Kiosk/preview PASS. Kampanye belum aktif; tanggal/syarat Owner serta UAT
  transaksi sah OPEN. Nota/printer/checker/QRIS/harga tidak diubah.
- Dokumen: SagaOPS PRODUCT/DOSSIER/CHANGELOG, master, GAPS, portfolio dan sync.

## DEC-292 - Copy rasa pelanggan dari SOP pada Kiosk

- Tanggal:24 Oktober2026; klasifikasi CONFIRMED; pemberi keputusan Andreas.
- Keputusan: susun dan terbitkan copy seluruh menu aktif agar pelanggan Kiosk
  memahami rasa; Magic Milk milky/gurih/silky/manis, tanpa membocorkan takaran.
- Alasan: copy dummy gula aren/berry tidak sesuai resep dan beberapa menu kosong.
- Alternatif: mengarang bahan/nutrisi atau mengubah harga/printer, tidak dipakai.
- Dampak:24detail data8/version100, ringkasan/detail/profil rasa di Kiosk, nutrisi
  dummy dihapus; varian dengan resep belum lengkap memakai deskripsi terbatas.
- Status: runtime7b97534 dan ingress eeec150 active; Linux59PASS/nginx/recovery/
  browser PASS. Harga/opsi/nota/printer tetap. UAT Chromebook/rasa/alergen OPEN.
- Dokumen: [SagaOPS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-291 - Harga tiga kopi khas Rp16000, Rp18000 dan Rp20000

- Tanggal:24 Oktober2026; klasifikasi CONFIRMED; pemberi keputusan Andreas.
- Keputusan: Es Kopi Saga Rp16000, Saga Premiyum Rp18000, Magnosiyum Rp20000.
- Alasan: koreksi harga dasar outlet pada katalog bersama Kiosk/Kasir/e-menu.
- Alternatif: mengganti produk/opsi atau redeploy binary lama, tidak dipakai.
- Dampak: publikasi7/version75 aktif, runtime6983408 tetap; harga produk lain,
  Es-only/modifier/foto/nota/printer/QRIS dan stok fisik tidak berubah.
- Status: domain sintetis/6production quote/live e-menu PASS; UAT Chromebook
  aktual OPEN, tanpa transaksi/cetakan. Histori tidak ditulis ulang.
- Dokumen: [SagaOPS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-290 - Coklat Premium dan Matcha Premium Rp20000 Hot/Es

- Tanggal: 24 Oktober 2026; klasifikasi CONFIRMED; pemberi keputusan Andreas.
- Keputusan: tambah dua menu, Coklat Premium dan Matcha Premium, masing-masing
  Rp20000, bisa Hot maupun Es; tidak mengganti menu reguler.
- Alasan: menambah pilihan Nonkop premium yang diminta outlet.
- Alternatif: mengganti harga reguler atau mengarang resep/HPP, tidak dipakai.
- Dampak: data6/version71 aktif,24produk/Nonkop5; foto representatif existing,
  recipe/HPP belum diberikan dan untracked. Sembilan Es-only/printer tetap.
- Status: test/docs7663183 pushed, runtime6983408 unchanged, local9PASS/
  production quote/live e-menu PASS; UAT Chromebook dan costing nyata OPEN.
- Dokumen: [SagaOPS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-289 - Semua menu Soda hanya dingin

- Tanggal: 24 Oktober 2026; klasifikasi CONFIRMED; pemberi keputusan Andreas.
- Keputusan: seluruh6menu kategori Soda tidak bisa Hot, hanya Es; pertahankan
  tiga kopi Es-only dan pilihan Hot kategori lain.
- Alasan: pilihan pelanggan harus sesuai penyajian outlet.
- Alternatif: mematikan Hot global atau sekadar menyembunyikan tombol, tidak
  dipakai. Gunakan scope opsi varian existing dan validasi quote server.
- Dampak: data publikasi5/version65 aktif; harga/foto/nota/printer tetap.
  Produk Soda baru perlu assignment yang sama; keranjang Hot lama perlu tinjau.
- Status: test/docs9e6fbcb pushed, runtime6983408 dipertahankan; local8PASS,
  production quote/live e-menu PASS, UAT Chromebook OPEN.
- Dokumen: [SagaOPS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-288 - Es Kopi Saga, Saga Premiyum dan Magnosiyum hanya dingin

- Tanggal: 23 Oktober 2026; klasifikasi CONFIRMED; pemberi keputusan Andreas.
- Keputusan: ketiga kopi khas tersebut tidak bisa Hot; terbitkan pilihan Es-only
  pada katalog bersama Kiosk/Kasir/e-menu, tanpa mengubah Hot menu lain.
- Alasan: menyesuaikan pilihan pemesanan dengan penyajian outlet.
- Alternatif: menyembunyikan tombol tanpa validasi server atau mematikan Hot
  global, tidak dipakai. Gunakan scope opsi varian existing dan publish.
- Dampak: data publication4/version63 aktif; harga/foto/gula/addon/nota/printer
  tetap. Keranjang Hot lama ditolak quote dan perlu ditinjau operator.
- Status: source test/docs74707aa pushed, runtime4c6b9cb unchanged; local7PASS,
  production quote/live e-menu PASS, UAT Chromebook OPEN.
- Dokumen: [SagaOPS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-287 - Pulihkan empat menu ke Soda, bakery tetap tersembunyi

- Tanggal: 23 Oktober 2026; klasifikasi CONFIRMED; pemberi keputusan Andreas.
- Keputusan: Brr Patabim, Tralalelow, Si Biyu dan Oyen Sunkist dipindah dari
  Mocktail ke Soda, dimunculkan kembali di Kiosk/Kasir serta e-menu website.
- Alasan: koreksi kategori, bukan menu yang belum tersedia.
- Alternatif: tetap menyembunyikan atau menduplikasi produk, tidak dipakai.
- Dampak: publikasi3/version61 aktif,6Soda/22produk; ID/harga/foto tetap,
  Bagel4 tetap arsip. Menggantikan bagian Mocktail DEC-285, bukan bagian bakery.
- Status: data PRODUCTION_ACTIVATED, test/docs ae4dda8 pushed, runtime4c6b9cb
  unchanged; read-back/live e-menu PASS, UAT Chromebook OPEN.
- Dokumen: [SagaOPS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-286 - Kontak website Saga Studio dan Kopi Saga

- Tanggal: 23 Oktober 2026.
- Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: gunakan nomor bisnis publik 085173358113 pada website Saga Studio dan Kopi Saga.
- Alasan: memperbarui tujuan kontak pengunjung sesuai nomor yang diberikan pemilik.
- Alternatif: mempertahankan nomor lama; digantikan oleh instruksi terbaru.
- Dampak: tautan WhatsApp kedua website; booking, transaksi dan status buka tetap.
- Delivery: `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED` untuk tautan kontak; pesan uji tidak dikirim dan BUSINESS_READY tidak dinaikkan.
- Terkait: [produk](products/sagadevs/PRODUCT.md), [changelog](products/sagadevs/CHANGELOG.md).

## DEC-285 - Foto kopi AI dan arsip sementara menu belum tersedia

| Field | Nilai |
|---|---|
| Tanggal | 23 Oktober 2026 |
| Klasifikasi | CONFIRMED |
| Topik | Katalog Kopi Saga untuk Kiosk/Kasir |
| Keputusan | Andreas meminta Magnosiyum memakai gambar kopi susu, empat latte ilustrasi AI, dan Mocktail/bakery disembunyikan sampai konfirmasi berikutnya. |
| Alasan | Menghindari gambar taro yang keliru dan pemesanan menu belum tersedia. |
| Alternatif | Menghapus produk atau mengubah harga/resep, tidak dipakai. |
| Dampak | Lima gambar, delapan produk dan dua kategori arsip yang bisa dipulihkan; katalog bersama18produk. Nota/printer tetap. |
| Pemberi keputusan | Andreas |
| Status | Publikasi data2/version52 aktif; asset592ef62 pushed, runtime4c6b9cb unchanged; UAT Chromebook OPEN. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md) |

## DEC-284 - HR bersama dengan kategori Staff Admin terpisah

| Field | Nilai |
|---|---|
| Tanggal | 23 Oktober 2026 |
| Klasifikasi | CONFIRMED |
| Topik | HR Kopi Saga dan Saga Studio |
| Keputusan | Andreas meminta kategori Staff Admin dengan kode karyawan berbeda dan tabel absensi terpisah dari Barista pada HR bersama. |
| Alasan | Membedakan pekerjaan administrasi dan operasional Barista dalam pengelolaan HR yang sama. |
| Alternatif | Mencampurkan absensi dan kategori staf tanpa pembeda tidak memenuhi permintaan. |
| Dampak | Kategori staff_admin, kode akun baru ADM-, tabel/filter absensi dan jadwal Admin tersendiri; batas organisasi/outlet dan hak akses tetap. |
| Pemberi keputusan | Andreas |
| Status | PRODUCTION_ACTIVATED source 6983408ad6e6470bb5d5b243535ff64ff5b52587; migrasi/recovery/Owner PASS, UAT staf nyata OPEN dan bukan BUSINESS_READY. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md) |

## DEC-283 - Invitation Kiosk dan otorisasi PIN tanpa ID

| Field | Nilai |
|---|---|
| Tanggal | 23 Oktober 2026 |
| Klasifikasi | CONFIRMED |
| Topik | Kiosk satu perangkat dan input sentuh |
| Keputusan | Andreas meminta Invitation pada pembayaran Kiosk, otorisasi tunai/QRIS cukup PIN tanpa ID, kode awal untuk penyiapan, serta keyboard layar. |
| Alasan | Mempermudah operasional perangkat sentuh dan kebutuhan acara undangan. |
| Alternatif | Tetap mengharuskan ID staf atau hanya menyediakan Invitation di Kasir, tidak dipakai. |
| Dampak | PIN unik mengikat staf/outlet dan izin kas; kode awal wajib rotasi dengan password akun sekali, tidak boleh operasional termasuk legacy. Bukti dana QRIS/nominal tetap, tanpa sesi Owner di Kiosk. Keyboard terbatas input SagaPOS. |
| Pemberi keputusan | Andreas |
| Status | PRODUCTION_ACTIVATED source4c6b9cb; UAT transaksi sah/Chromebook/fisik versi baru OPEN, bukan BUSINESS_READY. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md) |

## DEC-282 - Prioritaskan Invitation dua minuman SagaPOS

| Field | Nilai |
|---|---|
| Tanggal | 23 Oktober 2026 |
| Klasifikasi | CONFIRMED |
| Topik | Benefit sementara untuk acara undangan |
| Keputusan | Andreas meminta satu tombol Invitation; tepat dua unit minuman termurah gratis, sisanya dibayar. Implementasi sementara ditempatkan pada Kasir staf, default OFF per pesanan, online saja. |
| Alasan | Kebutuhan acara terdekat lebih mendesak daripada sistem voucher umum. |
| Alternatif | Voucher dashboard dan redemption umum ditunda sampai acara selesai; tidak membuka hadiah tanpa otorisasi di Kiosk publik. |
| Dampak | Harga server, tanpa stacking dan tanpa penerimaan uang fiktif untuk total nol; template/printer/checker tetap. Staf memeriksa undangan, belum single-use per orang. |
| Pemberi keputusan | Andreas |
| Status | PRODUCTION_ACTIVATED source38e35f4; UAT transaksi sah/fisik versi baru OPEN, bukan BUSINESS_READY. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md) |

## DEC-281 - Otorisasi mandiri kesiapan dan deploy SagaPOS

| Field | Nilai |
|---|---|
| Tanggal | 21 Oktober 2026 |
| Klasifikasi | CONFIRMED |
| Topik | Kualifikasi Linux dan deployment SagaPOS berikutnya |
| Keputusan | Andreas mengizinkan kesiapan, Linux dan deploy dalam scope SagaPOS tanpa pertanyaan izin ulang; executor tetap memverifikasi kuota gratis, memakai run terpisah terbatas dan gate rilis yang sah. |
| Alasan | Menghindari pekerjaan tertunda karena permintaan izin readiness yang berulang. |
| Alternatif | Meminta persetujuan baru untuk setiap run, tidak dipakai lagi selama scope/batas tetap sama. |
| Dampak | Rp0, proteksi Windows/browser, credential safety, least privilege, no production builder, backup/rollback, batas koreksi dan larangan transaksi palsu tetap berlaku. Tidak memberi izin layanan berbayar atau mengganti bukti commissioning fisik. |
| Pemberi keputusan | Andreas |
| Status | CONFIRMED; release470314d production verified, penerimaan Chromebook/offline tetap OPEN. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md), [Deployment governance](docs/UPDATE_PROTOCOL.md) |

## DEC-280 - Jersey Jago revisi visual eksperimental

| Field | Nilai |
|---|---|
| Tanggal | 20 Oktober 2026 |
| Topik | Revisi 02 prototype client |
| Keputusan | UI/UX lebih eksperimental; style detail produk mengikuti referensi Steal My Jersey dengan identitas Jersey Jago |
| Alasan | Permintaan koreksi visual Andreas setelah membuka preview |
| Alternatif | Mempertahankan komposisi revisi 01 |
| Dampak | Beranda editorial, quick look, PDP galeri/kondisi/ukuran/accordion dan aksi bag mobile; palette/font utama tetap |
| Pemberi keputusan | Andreas |
| Status | CONFIRMED untuk scope revisi; sign-off hasil revisi 02 OPEN |
| Dokumen terkait | [Jersey Jago](products/sagadevs/JERSEY_JAGO.md) |

## DEC-279 - Jersey Jago memakai prototype streetwear minimalis emas

| Field | Nilai |
|---|---|
| Tanggal | 20 Oktober 2026 |
| Topik | Arahan prototype visual client Jersey Jago |
| Keputusan | Streetwear minimalis dengan aksen emas menggantikan lime, Plus Jakarta Sans untuk interface dan Anton untuk headline; prototype serta temporary tunnel untuk review HP |
| Alasan | Mengikuti identitas brand dan referensi visual yang diberikan Andreas |
| Alternatif yang dipertimbangkan | Aksen lime pada brief awal, ditinggalkan sesuai koreksi Andreas |
| Dampak | Hanya prototype client terisolasi; tidak mengubah runtime COYABAG atau mengaktifkan transaksi |
| Pemberi keputusan | Andreas |
| Status | CONFIRMED untuk arah prototype; persetujuan desain final masih OPEN |
| Dokumen terkait | [Jersey Jago](products/sagadevs/JERSEY_JAGO.md) |

## DEC-278 - Modal, expense, ringkasan dan hitungan staf di Kasir

| Field | Isi |
|---|---|
| Tanggal | 2026-10-19 |
| Klasifikasi | CONFIRMED |
| Topik | Siklus operasional kas karyawan |
| Keputusan | Gunakan fondasi modal/expense/closing existing; Kasir menampilkan ringkasan harian dan menerima hitungan staf untuk review Owner. |
| Alasan | Andreas perlu mengetahui modal, omzet, pengeluaran, kas fisik dan serah terima tanpa pekerjaan harian di Back Office. |
| Alternatif | Tidak membuka kewenangan close Owner ke semua staf atau menjumlahkan modal sebagai omzet. |
| Dampak | Source589e2c229f94bc0deb6a6edc2004149128781e53, scope/RBAC existing; nota/printer/harga tetap. |
| Pemberi keputusan | Andreas. |
| Status | PRODUCTION_DEPLOYED 2026-10-20 source589e2c2; run Rp0 disetujui7m47s, Linux/package/recovery PASS; browser Owner/UAT karyawan OPEN, bukan BUSINESS_READY. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Dossier](products/sagaops/DOSSIER.md), [Gaps](GAPS.md). |

## DEC-277 - Nota pelanggan sebelum Checker Bar

| Field | Isi |
|---|---|
| Tanggal | 2026-10-19 |
| Klasifikasi | CONFIRMED |
| Topik | Urutan dua dokumen pada printer yang sama |
| Keputusan | Nota pelanggan dahulu lalu checker bar; masing-masing dipotong. |
| Alasan | Andreas meminta checker setelah nota pelanggan dicetak. |
| Alternatif | Urutan checker dahulu pada kandidat lama tidak digunakan. |
| Dampak | Runtime579e47960e1c86b6557c3e3143d05f8a838beec8; checker menunggu hasil kirim pelanggan atau review operator; tidak mengklaim kertas dari USB. |
| Pemberi keputusan | Andreas. |
| Status | PRODUCTION_DEPLOYED; Linux/recovery PASS; checker OFF sampai satu TEST Chromebook diterima. Bukan BUSINESS_READY. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Dossier](products/sagaops/DOSSIER.md), [Gaps](GAPS.md). |

## DEC-276 - Checker Bar ringkas pada printer existing

| Field | Isi |
|---|---|
| Tanggal | 2026-10-19 |
| Klasifikasi | CONFIRMED |
| Topik | Tiket produksi sebagai fallback tanpa device KDS |
| Keputusan | Satu checker per order setelah pembayaran terverifikasi, tanpa harga; antrean WebUSB yang sama, pengaturan dan penerimaan kertas terpisah. |
| Alasan | Andreas membutuhkan identitas pelanggan, waktu/nomor dan rincian pesanan untuk staf bar. |
| Alternatif | Routing station/per-cup dan printer baru ditunda; tidak memakai dialog cetak browser. |
| Dampak | Source50c455456852e4a57254e80d57974e8f149d8ae8; nickname opsional Kiosk/Kasir, ledger dan salinan beralasan; nota pelanggan/harga normal tetap. |
| Pemberi keputusan | Andreas. |
| Status | Riwayat source-only; delivery diperbarui pada DEC-277. Scope checker tetap, urutan final customer-first. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Dossier](products/sagaops/DOSSIER.md), [Gaps](GAPS.md). |

## DEC-275 - SagaPOS harga normal tanpa promo trial dan batas canary

| Field | Isi |
|---|---|
| Tanggal | 2026-10-19 |
| Klasifikasi | CONFIRMED |
| Topik | Harga normal dan pembayaran operasional SagaPOS |
| Keputusan | Hapus TRIAL99 otomatis serta kuota, nominal, window, satu item dan pembatas perangkat canary; gunakan harga normal. |
| Alasan | Andreas secara eksplisit mengonfirmasi harga normal tanpa batas trial/canary. |
| Alternatif | Mempertahankan diskon99% sambil menghapus kuota tidak dipilih. |
| Dampak | POSedce5a6c874e7d83676537dbb40ab4a99ec608ff, Platform690f56a170e6d9c17435026bc289ff9bfa372f68; source deployed, mode PRODUCTION dan limits=null, quote terautentikasi PASS. Paket/trial SaaS serta metode manual/cash tetap. |
| Pemberi keputusan | Andreas. |
| Status | CONFIRMED; menggantikan batas promo/canary DEC-146/DEC-209/DEC-210. QRIS nyata mode baru dan settlement UAT NOT_RUN; NOT_BUSINESS_READY. |
| Dokumen terkait | [SagaOPS](products/sagaops/PRODUCT.md), [Platform](products/saga-platform/PRODUCT.md), [Gaps](GAPS.md). |

## DEC-274 - SagaPOS rotasi wajib dua hari dan revisi Owner bulan berjalan

| Field | Isi |
|---|---|
| Tanggal | 2026-10-19 |
| Klasifikasi | CONFIRMED |
| Topik | Kontrak rotasi empat staf dan revisi jadwal yang sudah diterbitkan |
| Keputusan | Maksimal dua hari shift sejenis wajib; jumping shift boleh dengan jeda8jam khusus pergantian shift. Owner dapat merevisi slot mendatang yang belum dipakai pada bulan berjalan, menjaga histori terbit. |
| Alasan | Founder menolak streak empat hari dan meminta aturan generate serta konflik konsisten. |
| Alternatif | Preferred dua hari dengan rest11jam sebelumnya diganti; mengubah jam shift belum dipilih. |
| Dampak | Jeda umum11jam/max48jam/minggu/6hari dan staffingDEC-271 tetap. Source1a62d0b implemented/local regression; active4e9 masih policy lama, HR02FAIL danHR03NOT_RUN. |
| Pemberi keputusan | Andreas; jawaban eksplisit: Jeda8jam untuk pergantian shift. |
| Status | CONFIRMED; menggantikan rolling preferredDEC-272. IMPLEMENTED_NOT_DEPLOYED; bukan waiver histori/UAT atau reset allowance. |
| Dokumen terkait | [Product](products/sagaops/PRODUCT.md),[Dossier](products/sagaops/DOSSIER.md),[Gaps](GAPS.md) |

## DEC-273 - SagaPOS mengualifikasi WebUSB karena target adalah Chromebook

| Field | Isi |
| --- | --- |
| Tanggal | 2026-10-19 |
| Klasifikasi | CONFIRMED |
| Sumber | Koreksi OS dan instruksi Andreas; source be56b9e44f0b3c16eb08365923d297f5fb6f6023; guarded static deploy dan Owner readback |
| Keputusan | Gunakan fondasi web/RAW/template aktif untuk satu TEST WebUSB dahulu; layout, jarak dan autocut tidak diubah. Tidak memaksa Windows installer pada ChromeOS. |
| Batas | Rp0; tidak menonaktifkan proteksi, tidak menciptakan penjualan; initial USB chooser memerlukan klik. |
| Status | Halaman TEST deployed; Andreas mengonfirmasi nota keluar, layout/jarak sesuai dan autocut bekerja pada Chromebook. Payment auto-print belum aktif/selesai; NOT_BUSINESS_READY. |
| Penyelesaian | Developer mengintegrasikan device-authorized paid queue existing dengan recovery dan single consumer; jangan meninggalkan sesi Owner pada public Kiosk. |

## DEC-272 - SagaPOS rolling menjadi preferensi pada konfigurasi empat staf

DEPRECATED untuk posisi rolling; diganti [DEC-274](#dec-274---sagapos-rotasi-wajib-dua-hari-dan-revisi-owner-bulan-berjalan). Histori rilis dipertahankan.

| Field | Isi |
|---|---|
| Tanggal |2026-10-19|
| Topik |Prioritas staffing dan jeda saat generate roster4staf|
| Keputusan |Andreas menerima4staf1pagi/2sore Senin–Kamis dan2/2Jumat–Minggu, rolling2hari sebagai preferensi; rest11jam, max48jam/minggu dan6hari kerja berturut-turut tetap wajib.|
| Alasan |Shift15–23 ke07–15 hanya menyediakan8jam; larangan lebih dari2hari sejenis bertentangan dengan kebutuhan semua4staf selama3hari peak.|
| Alternatif |Tetapstrict dan menyatakan kebutuhan/jam saat ini tidak layak; tidak dipilih.|
| Dampak |Source36d8024 aktif; preset baru4staf preferred, stored strict tetap eksplisit. Aturan disimpan dan draft107penempatan0konflik dibuat atas permintaan Owner; belumpublish atau UAT staf/perangkat.|
| Pemberi keputusan |Andreas: persetujuan seluruh proposal dengan setting4staf, lalu satu correction90detik dalam sisa batas120detik.|
| Status |DEPRECATED posisi rolling olehDEC-274; kebutuhan staffingDEC-271 tetap. Histori keputusan dan rilis dipertahankan; bukan waiver UAT atau reset gate.|
| Dokumen terkait |[Product](products/sagaops/PRODUCT.md),[Dossier](products/sagaops/DOSSIER.md),[Gaps](GAPS.md)|

## DEC-271 - SagaPOS kebutuhan tetap empat staf per shift

Catatan19Okt: kebutuhan staffing tetapCONFIRMED. Keputusan rolling dan status
rilis setelah checkpoint ini mengikuti[DEC-272](#dec-272---sagapos-rolling-menjadi-preferensi-pada-konfigurasi-empat-staf).

| Field | Isi |
|---|---|
| Tanggal | 2026-10-19 |
| Topik | Staffing roster weekday dan peak |
| Keputusan |4staf; Senin–Kamis pagi1/sore2; Jumat–Minggu pagi2/sore2. Preset menggunakan jumlah tetap tersebut dan libur otomatis Senin–Kamis. |
| Alasan | Menghindari kebutuhan harian yang rancu dan konflik akibat pola5staf pada tim4staf. |
| Alternatif | Pola5staf dan Jumat belum peak digantikan untuk konfigurasi final yang akan diterapkan. |
| Dampak | Kandidat5d3cfeb menyiapkan generator/validator/UI; production belum diubah. Rest11/max48/6hari tetap; rolling preferensi masih NEEDS CONFIRMATION dan bukan keputusan yang disahkan oleh entri ini. |
| Pemberi keputusan | Andreas melalui permintaan pemeriksaan/perbaikan jadwal4staf. |
| Status | CONFIRMED kebutuhan staffing; IMPLEMENTED_NOT_DEPLOYED; bukan publish roster atau BUSINESS_READY. |
| Dokumen terkait | [Product](products/sagaops/PRODUCT.md),[Dossier](products/sagaops/DOSSIER.md),[Gaps](GAPS.md) |

## DEC-270 - SagaPOS Windows satu aplikasi dua mode operasional

Tambahan19Okt: Andreas mengizinkan runner GitHub2CPU/8GB maksimal15menit
hanya jika Rp0 terverifikasi, kemudian mengizinkan koreksi8menit dan kelanjutan
scope secara eksplisit. Tiga job selesai total13m14s; final20PASS,263baselinePASS
exact-input reuse/4retainedSKIP, packagePASS. Bukan fresh full suite atau UAT.
Source4e9e39b hanya koreksi test/workflow; arah produk, layout, proteksi, hak
production dan batas commissioning/UAT tidak berubah. Tidak ada biaya/billing baru.
Kelanjutan scope juga mencakup guarded deployment: backend4e9e39b dan native
ingress kini deployed, rollback36d8024; template6 unchanged dan autoOFF.
Paket Windows tetap6b9ecf2a/0.3.1 unsigned internal; penerimaan target bukan waiver.

| Field | Isi |
|---|---|
| Tanggal | 2026-10-19 |
| Topik | Kiosk, Kasir dan siklus shift dalam satu aplikasi |
| Keputusan | Andreas meminta satu aplikasi Windows dua mode, satu mesin printer, layout existing, alur buka shift sampai closing/serah terima, dan eksekusi mandiri dalam scope GOAL. |
| Alasan | Mempermudah pekerjaan petugas dan pemakaian Kiosk tanpa memasang aplikasi printer berlangganan terpisah. |
| Alternatif yang dipertimbangkan | Dua aplikasi operasional terpisah atau dialog print browser sebagai jalur utama tidak dipilih. |
| Dampak | Native/paket66eba8ac0.3.0.0 dan backend474add78 adalah histori. Native6b9ecf2a0.3.1.0 menambahkan recovery upgrade/ledger dan UI distinct maker/checker menurut kebijakan existing; bukan grant baru. Backend kandidat e0aa0ea5 mengintegrasikan exact production36d8024 tanpa mengubah native paket; belum promotion. Fresh-current recheck, akses petugas/RBAC, pembayaran terverifikasi, qualification dan commissioning tetap wajib; Rp0/proteksi Windows tetap, tanpa transaksi production palsu. |
| Pemberi keputusan | Andreas melalui GOAL satu aplikasi dua mode. |
| Status | CONFIRMED sebagai arah produk/izin scope; bukan persetujuan biaya, pelonggaran Owner, verified publisher, physical acceptance atau BUSINESS_READY. |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Dossier](products/sagaops/DOSSIER.md), [Gaps](GAPS.md) |

## DEC-269 - Exception physical UAT exact SagaView photo selection

| Field | Isi |
|---|---|
| Tanggal | 2026-10-18 |
| Topik | Gate physical evidence ba2d980/af6c139 |
| Keputusan | Andreas sebagai Owner memberi exception physical UAT untuk exact Studio ba2d980df3844a65afd7522cfbc16eda6af1136b dan backend af6c139f4063258300e94f3f23a93a684c4de51b serta menerima risiko perangkat/printer belum diuji. |
| Alasan | Melanjutkan deployment software melalui runner existing dengan seluruh gate teknis wajib; exception84/af6 lama tidak mencakup source baru. |
| Alternatif | Receipt physical UAT exact-pair; tidak membuat acceptance atau menggunakan exception lama. |
| Dampak | Canonical validator v2 PASS, native terminal0 dan runtime source/artifact/rollback/browser PASS. Hanya missing canonical physical evidence dikecualikan. |
| Pemberi keputusan | Andreas / Owner melalui jawaban langsung pada exact-pair question. |
| Status | CONFIRMED / PHYSICAL_UAT_EVIDENCE_WAIVED_BY_OWNER / UAT_EVIDENCE_NOT_VERIFIED. Bukan human/printer UAT, pilot atau BUSINESS_READY, dan bukan izin transaksi/provider/pesan nyata/DNS/credential/data correction. |
| Dokumen terkait | [Release](docs/releases/sagaview-photo-selection-activation-20261018.md),[SagaView Product](products/sagaview/PRODUCT.md) |

## DEC-268 - Tambahkan arsip dan hapus karyawan SagaPOS

| Field | Isi |
|---|---|
| Tanggal | 2026-10-18 |
| Topik | Lifecycle profil karyawan existing |
| Keputusan | Andreas meminta fitur arsipkan dan hapus karyawan. Implementasi existing native memakai Owner-only, arsip/pulihkan, dan hapus profil archived tanpa histori dengan konfirmasi. |
| Alasan | Mengelola karyawan yang tidak dipakai sambil mempertahankan histori usaha dan akses yang benar. |
| Alternatif | Penghapusan cascade histori dan pemberian hak Owner untuk tes tidak digunakan; Team/SaaS tetap jalur terpisah. |
| Dampak | App02b4588 production-active, rollback716cb91; qualification/recovery/read-only Owner smoke PASS. Tidak ada employee lifecycle write production untuk pengujian. |
| Pemberi keputusan | Andreas melalui permintaan fitur; batas implementasi ditentukan executor sesuai kontrak integritas existing. |
| Status | CONFIRMED; bukan persetujuan menghapus staf tertentu atau penutupan UAT/goal HR/mobile. |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [Gaps](GAPS.md) |

## DEC-267 - Exception physical UAT exact pasangan final SagaView

| Field | Isi |
|---|---|
| Tanggal | 2026-10-18 |
| Topik | Gate physical UAT kandidat Studio84e62a6 dan backendaf6c139 |
| Keputusan | Andreas sebagai Owner memberi exception physical UAT untuk exact Studio84e62a66f24405f58d3a0281b028636afc752915 + dedicated backendaf6c139f4063258300e94f3f23a93a684c4de51b, serta menerima risiko perangkat/printer belum diuji. |
| Alasan | Jawaban langsung Owner atas panel exact pasangan final; izin deployment umum sudah berlaku. |
| Alternatif yang dipertimbangkan | Receipt physical UAT canonical; menunggu penerimaan perangkat/printer. |
| Dampak | Native schema-v2 validator PASS; hanya missing canonical physical-UAT evidence dikecualikan. Seluruh gate teknis tetap wajib dan native/runtime rilis84/af6 PASS. Photo-selectionba2 tidak termasuk exception ini. |
| Pemberi keputusan | Andreas / Owner |
| Status | CONFIRMED / PHYSICAL_UAT_EVIDENCE_WAIVED_BY_OWNER / UAT_EVIDENCE_NOT_VERIFIED; bukan physical UAT PASS, pilot atau BUSINESS_READY. Bukan izin provider/transaksi/pesan nyata, DNS, rotasi credential atau koreksi data bisnis. |
| Dokumen terkait | [Aktivasi SagaView](docs/releases/sagaview-production-activation-20261018.md), [SagaView Product](products/sagaview/PRODUCT.md) |

## DEC-266 - SagaPOS desktop dengan printer bawaan dan distribusi langsung

| Field | Isi |
|---|---|
| Tanggal | 2026-10-18 |
| Topik | Saga Kiosk dan Saga Kasir Windows |
| Keputusan | Andreas meminta implementasi dua mode aplikasi memakai fondasi web/cloud dan mesin printer existing, tanpa ketergantungan Store/PrintNode/QZ terpisah; tool gratis diprioritaskan, biaya baru tidak diotorisasi. |
| Alasan | Pengaturan printer ada dalam aplikasi dan penerimaan harus sampai kertas, bukan sekadar source/build. |
| Alternatif | Browser printing/Store-only/layanan cetak berlangganan tidak menjadi jalur utama; unsigned/protection bypass tidak diterima. |
| Dampak | Source5a07221 kandidat nonaktif; signed direct distribution/install/backend/hardware masih OPEN. Andreas kemudian meminta uji pada PC executor dahulu karena laptop baru belum dapat diakses; bukan penerimaan laptop baru. |
| Pemberi keputusan | Andreas melalui GOAL dan balasan perubahan lokasi uji. |
| Status | CONFIRMED; bukan bukti installer tersedia, deployment, physical TEST atau BUSINESS_READY. |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [Gaps](GAPS.md) |

## DEC-265 - Exception physical UAT SagaView hanya pasangan afb/af6

| Field | Isi |
|---|---|
| Tanggal | 2026-10-17 |
| Topik | Penerimaan risiko belum diuji perangkat/printer |
| Keputusan | Andreas sebagai Owner memberi exception physical UAT untuk exact Studio afb3211730513c11b097b7830ce17d367a3fa76c + backend af6c139f4063258300e94f3f23a93a684c4de51b dan menerima risiko perangkat/printer belum diuji. |
| Alasan | Jawaban langsung Owner atas panel exact pasangan, terpisah dari izin deployment umum yang sudah berlaku. |
| Alternatif yang dipertimbangkan | Receipt physical UAT canonical untuk pasangan tersebut; menunggu penerimaan perangkat. |
| Dampak | Hanya missing canonical physical-UAT evidence yang dikecualikan, semua gate teknis tetap wajib. Percobaan afb gagal sebelum upload. Tidak meliputi kandidat final84e62a6/af6c139; gate final OPEN pada17Oktober lalu dipenuhi terpisah melalui DEC-267 pada18Oktober. |
| Pemberi keputusan | Andreas / Owner |
| Status | CONFIRMED untuk afb/af6; physical UAT tidak diverifikasi, bukan BUSINESS_READY atau persetujuan provider/transaksi/pesan nyata. |
| Dokumen terkait | [SagaView checkpoint](docs/releases/sagaview-native-readiness-checkpoint-20261017.md), [SagaView Product](products/sagaview/PRODUCT.md) |

## DEC-264 - Sandbox gratis dan kelanjutan aman berdasarkan rekomendasi

| Field | Isi |
|---|---|
| Tanggal | 2026-10-17 |
| Topik | Unblock qualified Linux HR/mobile SagaPOS |
| Keputusan | Andreas mengizinkan sandbox gratis dan pekerjaan aman berikutnya sesuai rekomendasi executor tanpa meminta lanjut berulang. |
| Alasan | Menutup blocker builder dan menyelesaikan qualification/release dengan bukti aktual. |
| Alternatif | Builder serving VPS, kapasitas berbayar, BIOS/restart, unrestricted retry atau fixture bisnis production tidak dipakai. |
| Dampak | Executor memilih satu15menit/2vCPU4GiB lalu mengomunikasikan satu sesi tambahan sama setelah setup timeout; total observed1719771/1800000ms, keduanya stopped/Hobby tanpa upgrade. Initial failure tetap, local HR95,37/120s dan gate Kasir/history/fullworkday tidak direset. Exact716cb91 qualified dan production-active; complete acceptance/UAT belum selesai. |
| Pemberi keputusan | Andreas melalui izin sandbox gratis dan kelanjutan rekomendasi17Oktober2026; pemilihan sesi/batas operasional oleh executor. |
| Status | CONFIRMED; bukan otorisasi biaya baru, destructive DB restore, payout, fake production facts atau reset gate exhausted. |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Dossier](products/sagaops/DOSSIER.md), [Gaps](GAPS.md). |

## DEC-263 - Allowance HR terfokus dan kebijakan lokasi native

| Field | Isi |
|---|---|
| Tanggal | 2026-10-17 |
| Topik | HR qualification serta konfigurasi absensi primary native SagaPOS |
| Keputusan | Andreas menyetujui tes HR maksimal120detik total, lokasi outlet dari tautan yang diberikan,radius100meter dan di luar radius masuk REVIEW. Nama staf/reviewer nyata ditunda; akun buatan untuk tes hanya database disposable. |
| Alasan | Review independen/audit perlu bukti aktual dan absensi memerlukan lokasi/kebijakan sah tanpa mengarang fakta usaha. |
| Alternatif | GPS diasumsikan bukti mutlak,review dianggap otomatis hadir,staf/absensi production palsu,meminjam budget stok dan reset gate Kasir/history/fullworkday ditolak. |
| Dampak |94,52detik terpakai/25,48tersisa;scoped focused/regression/native PASS. Policy2 tersimpan di active0033753 pada01.47WIB,operationalReadytrue;HR candidate4921586 belum deploy. |
| Pemberi keputusan | Andreas melalui jawaban allowance dan kebijakan absensi17Oktober2026. |
| Status | CONFIRMED;final acceptance1/36teknis,0/12operasional,NOT_BUSINESS_READY. Exception builder terpisah masih pending,tidak termasuk keputusan ini. |
| Dokumen terkait | products/sagaops/PRODUCT.md;products/sagaops/DOSSIER.md;GAPS.md;source4921586 HR/mobile ledger. |

## DEC-262 - Finalisasi HR dan mobile karyawan dengan acceptance nyata

| Field | Isi |
|---|---|
| Tanggal | 2026-10-17 |
| Topik | Finalisasi fitur existing HR/mobile SagaPOS |
| Keputusan | Andreas mengotorisasi implementasi, tes, dokumentasi, packaging dan guarded deployment scope existing;36acceptance teknis/12operasional dibekukan dalam ledger. |
| Alasan | Setiap role harus dapat menyelesaikan pekerjaan harian dengan uang, stok, jam kerja dan laporan yang konsisten. |
| Alternatif | Rebuild, skor tanpa denominator, Owner menggantikan Staff UAT, fixture production dan reset budget/retry ditolak. |
| Dampak | Source039b4e1/checkpoint66f2bb5 disiapkan tanpa mutasi HR production. Allowance HR120detik baru diminta, belum disetujui. Batas Kasir/history/fullworkday dan ownership printer dipertahankan. |
| Pemberi keputusan | Andreas, prompt GOAL finalisasi HR/mobile17Oktober2026. |
| Status | CONFIRMED untuk goal/otorisasi; executionIN_PROGRESS, candidateSOURCE_PREPARED_UNVALIDATED, NOT_BUSINESS_READY. |
| Dokumen terkait | products/sagaops/PRODUCT.md; products/sagaops/CHANGELOG.md; GAPS.md; ledger source66f2bb5. |

## DEC-261 - SagaPOS goal keseluruhan dan exception Kasir terbatas

| Field | Isi |
|---|---|
| Tanggal | 2026-10-16 |
| Topik | Penutupan semua fitur dan browser Kasir |
| Keputusan | Andreas menerima goal keseluruhan100% dan kebutuhan sesuai rekomendasi. Executor mempertahankan satu extra correction90s yang diajukan, tanpa order/payment/grant/business-data/builder/deploy. |
| Alasan | Bukti technical/operational harus terpisah; deploy Wave3 bukan semua fitur accepted. |
| Alternatif | Unlimited retry, resetFAIL3, score tanpa denominator, otomatis menganggap perangkat/providerPASS ditolak. |
| Dampak | Extra liveFAIL22.33s/90s, logout belumverified; kontrak3/3PASS. Sourceaa0670a memetakan19keluarga; active42f/rollback793 tetap. |
| Pemberi keputusan | Andreas / founder; batas eksekusi dikomunikasikan executor |
| Status | CONFIRMED / SOURCE_ONLY_FOLLOWUP / OPERATOR_UAT_PENDING / BUSINESS_READY=false |
| Dokumen terkait | [Produk](products/sagaops/PRODUCT.md), [Dossier](products/sagaops/DOSSIER.md), [Gaps](GAPS.md) |

## DEC-260 - SagaPOS packaging gratis tambahan, guarded deploy dan retensi terverifikasi

| Field | Isi |
|---|---|
| Tanggal | 2026-10-16 |
| Topik | Menutup packaging blocker dan mengaktifkan source Wave 3 |
| Keputusan | Andreas mengizinkan satu sesi packaging gratis maksimal10min/2vCPU4GB, guarded deployment, dan cleanup rilis lama yang terverifikasi. Ini menggantikan deploy HOLD DEC-258, bukan waiver recovery/access/payment. |
| Alasan | Application-focused Linux qualification sudah ada pada exact source; full Python stdlib merupakan blocker packaging aktual. |
| Alternatif | Membeli builder, memakai serving VPS sebagai builder, memotong guard, menghapus backup atau memaksakan business-ready ditolak. |
| Dampak | VM stopped140008ms/Hobby, packaging32s PASS. Hanya12folder recoverable dibersihkan1.84GiB; semua artifact/backup retained. Active42f7ab9e, rollback793dd760, encrypted recovery/Owner-restart PASS. Browser cashier_login FAIL setelah dua koreksi tetapOPEN. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED / PRODUCTION_ACTIVATED / OPERATOR_UAT_PENDING / BUSINESS_READY=false; tanpa provider/transaksi nyata atau grant/schema correction |
| Dokumen terkait | [SagaPOS Product](products/sagaops/PRODUCT.md), [SagaPOS Dossier](products/sagaops/DOSSIER.md), [Gaps](GAPS.md) |

## DEC-259 - Exception exact-pair akses/admin SagaView dan cleanup terbatas

Pembaruan 16 Oktober 2026: cleanup authorized telah selesai tanpa Force dan tanpa
mengubah policy. Exception tetap exact 446/af6; Studio tersebut di-rollback
setelah M3 hydration FAIL. Source pengganti afb/af6 memerlukan keputusan exact
baru, belum ada persetujuan. [Hasil dan next action](docs/releases/sagaview-policy-recovery-access-checkpoint-20261016.md).


- Tanggal: 15 Oktober 2026; klasifikasi/status CONFIRMED; pemberi keputusan Andreas.
- Keputusan: terima exception physical-UAT hanya exact Studio 446c518bf2e68b7ecadb54b779769a3ef465c25a
  + backend af6c139f4063258300e94f3f23a93a684c4de51b, dengan risiko perangkat/printer belum diuji.
  Izinkan cleanup hanya restore disposable task ini yang telah disebutkan secara privat.
- Sumber langsung: "Oke aku izinkan semuanya demi kebaikan dan deployment berjalan",
  sebagai jawaban kontekstual atas kedua pertanyaan spesifik tersebut.
- Alasan: menutup keputusan yang diperlukan untuk melanjutkan deployment yang sudah diotorisasi.
- Alternatif: menunggu bukti physical UAT canonical; tidak membypass technical gates.
- Dampak: receipt v2 validator PASS, tetapi recovery cleanup masih ditolak automatic
  approval review; perintah tidak dijalankan, receipt restore ineligible. Production
  tetap baseline; semua gate teknis dan batas provider/data/produk lain dipertahankan.
- Human UAT, pilot dan BUSINESS_READY belum diterima. Exception lama tetap historis.
- Dokumen terkait: [checkpoint](docs/releases/sagaview-access-admin-release-checkpoint-20261015.md),
  [SagaView](products/sagaview/PRODUCT.md), [Gaps](GAPS.md).
## DEC-258 - Sandbox integrasi untuk packaging dan recovery sintetis, deploy HOLD

- Tanggal:15 Oktober2026; pemberi keputusan Andreas; klasifikasi CONFIRMED.
- Keputusan: satu sandbox gratis baru maksimal15menit2vCPU/4GB untuk tes kandidat
  gabungan, packaging dan recovery sintetis/disposable. Sesi lama sudah ditutup.
- Alasan: menyiapkan kandidat yang tidak menimpa fitur printer/kiosk aktif.
- Alternatif ditolak: mengulang izin sesi lama, kapasitas berbayar, production
  sebagai builder, backup data production atau deploy pada scope persiapan ini.
- Dampak: sumber exact harus diuji ulang, failures retained dan allowance dibatasi;
  artifact/restore sintetis tidak menggantikan recovery production atau UAT.
- Dokumen terkait: [SagaPOS](products/sagaops/PRODUCT.md).


## DEC-257 - Exception physical UAT exact pasangan SagaView final

- Tanggal: 15 Oktober 2026.
- Klasifikasi/status: CONFIRMED.
- Keputusan: Andreas sebagai Owner menerima exception evidence physical UAT
  hanya Studio c3170e0a5ae785d2164acb3ea0310c1591d2f188 + backend
  b06780e320b60efb3b27048f9099e39c07e61545 dan risiko perangkat/printer belum diuji.
- Alasan: kandidat diperbaiki setelah CI/recovery/capacity gate; receipt exact
  pasangan sebelumnya dipertahankan sebagai histori dan tidak diperluas.
- Alternatif: menunggu canonical physical UAT exact pasangan sebelum rilis.
- Dampak: gate teknis tetap wajib; runtime kini terverifikasi, physical UAT,
  pilot dan BUSINESS_READY tetap belum diterima. Tidak mengaktifkan integrasi.
- Pemberi keputusan: Andreas, jawaban langsung Owner pada chat deployment.
- Dokumen terkait: [laporan rilis](docs/releases/sagaview-production-activation-20261015.md), products/sagaview/PRODUCT.md.

## DEC-256 - Satu sandbox gratis baru untuk qualification kandidat, tanpa deploy

- Tanggal:15 Oktober2026; pemberi keputusan Andreas; klasifikasi CONFIRMED.
- Keputusan: gunakan satu sandbox gratis baru maksimal15menit2vCPU/4GB untuk
  qualification kandidat SagaPOS, tanpa biaya tambahan atau deploy terlebih dahulu.
- Alasan: lanjut dari kelayakan runtime DEC-253 ke bukti kandidat exact Linux.
- Alternatif ditolak: upgrade berbayar, VM tambahan, production builder,
  pengulangan BIOS/restart, melemahkan assertion atau langsung deploy dari localPASS.
- Hasil: kandidat91f18c2+Platformd1a1a3b lulus canonical+W3 native/browser;
  satu correction allowlist unduhan resmi, initialFAILretained. Sandbox
  nonpersistent dihentikan454.686detik,cleanup/evidencechecksum terverifikasi.
- Batas: tidak ada packaging/artifact/aktivasi/production mutation. Bukan full
  Wave3, UAT operator, encrypted production recovery atau BUSINESS_READY.
- Status: dilaksanakan; persetujuan satu session telah dipakai, deploy HOLD.
- Dokumen: [SagaOPS Product](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-255 - Pasang tombol fullscreen kiosk ke production

- Tanggal:15 Oktober2026; pemberi keputusan Andreas; klasifikasi CONFIRMED.
- Keputusan: langsung deploy tombol fullscreen dan verifikasi penggunaannya.
- Alasan: kiosk perlu bisa memenuhi layar dari kontrol yang tersedia di aplikasi.
- Alternatif: fitur tetap source-only/lokal atau memakai shortcut browser saja.
- Hasil: source793dd76 aktif, rollback6e43822; browser Owner membuktikan fullscreen
  masuk/perpindahan menu/keluar, tanpa order/payment baru. Desain nota tetap aktif.
- Batas: tidak memberi izin transaksi nyata, perubahan stok/provider atau
  mengabaikan recovery/capacity. Bukan OS kiosk lockdown atau UAT seluruh perangkat.
- Status: PRODUCTION_ACTIVATED untuk kontrol fullscreen; BUSINESS_READY tidak berubah.
- Dokumen: [SagaOPS Product](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-254 - Aktifkan desain nota custom pada dashboard SagaPOS

- Tanggal:15 Oktober2026; pemberi keputusan Andreas; klasifikasi CONFIRMED.
- Keputusan: lanjutkan aktivasi desain nota custom di dashboard dan catat strategi
  penyelesaian residual. Bukan aktivasi otomatis QZ atau waiver trust Windows.
- Alasan: Owner perlu mengatur header/logo/footer dan visibilitas rincian nota.
- Alternatif: mempertahankan editor tanpa penyimpanan server; menunggu hardware.
- Hasil: addon schema dan runtime POSTGRES aktif di6e43822, rollbackdc0e7dc;
  recovery/native/monitor dan Owner save-publish-reload PASS. Default aktif2,
  branding/pilihan awal tidak diganti. Toggle mengatur tampilan, bukan transaksi.
- Batas: tidak ada TEST kertas baru, driver/sertifikat/payment baru; QZ OFF.
  Full/preview320 dan physical/device/workday acceptance belum selesai.
- Status: PRODUCTION_ACTIVATED untuk modul desain custom, NOT_BUSINESS_READY.
- Dokumen: [SagaOPS Product](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-253 - Satu sandbox gratis untuk kelayakan builder SagaPOS

- Tanggal:15 Oktober2026; pemberi keputusan Andreas; klasifikasi CONFIRMED.
- Keputusan: siapkan satu sandbox Linux sementara di akun Hobby terverifikasi,
  maksimal15menit,2vCPU/4GB; gunakan kuota gratis dan berhenti bila habis.
- Alasan: mencari builder terpisah tanpa BIOS/restart atau VPS serving sebagai builder.
- Alternatif ditolak: upgrade/biaya baru, hosted GitHub packaging, source credentials
  di VM, pemakaian production sebagai builder, dan menganggap persiapan sebagai deploy.
- Batas: izin ini feasibility saja, tanpa deploy, tambahan kapasitas, atau sandbox kedua.
- Hasil: runtime Node22.22.1/PHP8.5.4/PostgreSQL18.6/nonroot serta database sintetis
  restore/restart berhasil; VM nonpersistent dihentikan setelah326.074detik,
  tanpa source/secret/snapshot/port publik. Product qualification dan artifact belum.
- Status: keputusan dilaksanakan; bukan izin sesi baru, aktivasi atau BUSINESS_READY.
- Dokumen: [SagaOPS Product](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-252 - Arsip cache terverifikasi sebelum cleanup staging SagaPOS

- Tanggal:15 Oktober2026; pemberi keputusan Andreas; klasifikasi CONFIRMED.
- Keputusan: arsipkan cache build lama ke PC, verifikasi dahulu, baru bersihkan
  hanya cache terbukti tidak digunakan untuk memulihkan minimal sekitar1GB.
- Batas: database, backup, release aktif/rollback dan shared Git tidak disentuh;
  bukan izin belanja storage, servingVPSbuilder atau melemahkan guard/trust.
- Hasil: arsip terenkripsi lolos content-compare dan checksum PC; sekitar1.06GB
  pulih. Fresh package/backup-restore/recovery/guarded activation PASS. Source
  dc0e7dc production, rollback3cdea61; format TEST browser diperbaiki.
- Status: keputusan dilaksanakan. Tidak ada TEST baru; hardware, driver grafis,
  signed QZ belum diaktifkan; template persistence kemudian aktif lewat DEC-254.
  NOT_BUSINESS_READY untuk keseluruhan printer.
- Dokumen: [SagaOPS Product](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-251 - SagaPOS deploy web terlebih dahulu untuk TEST cetak

- Tanggal:15 Oktober2026; pemberi keputusan Andreas; klasifikasi CONFIRMED.
- Keputusan: deploy jalur web agar TEST cetak browser dapat dicoba sekarang.
- Alasan: memprioritaskan uji operator aktual setelah validasi source terfokus.
- Alternatif: menunggu seluruh commissioning driver/QZ dan desain server selesai.
- Dampak: kode web3cdea61 aktif, rollback95a6eda; packaging/recovery/monitor PASS.
  Owner aktual masuk Kasir, profil80mm/feed15/QZOFF tersimpan dan dialog TEST
  dikonfirmasi Andreas. Tidak ada transaksi uji atau perubahan payment/provider.
- Batas: bukan waiver trust driver, proteksi Windows, hasil kertas, full acceptance
  atau aktivasi schema/template. Driver grafis dan penyimpanan desain server OPEN.
- Status: PRODUCTION_DEPLOYED; NOT_PRODUCTION_ACTIVATED untuk hardware;
  NOT_BUSINESS_READY. Histori gagal dan batas correction lama tetap.
- Update fisik: kertas TEST keluar tetapi format belum diterima. Perbaikan
  source dc0e7dc kini PRODUCTION_DEPLOYED sesudah DEC-252, rollback3cdea61.
  Belum ada TEST fisik baru pada rilis perbaikan; acceptance hardware tetap OPEN.
- Dokumen: [SagaOPS Product](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-250 - SagaView physical-UAT evidence exception exact pasangan Oktober

- Tanggal: 15 Oktober 2026; pemberi keputusan Andreas / Owner; klasifikasi CONFIRMED.
- Keputusan: terima exception evidence physical UAT hanya untuk Studio
  `dcb5d49a77ffb56d64ae5a3608e0e30f2b3b0661` + backend
  `76e01c7f85064abcebcc3ea36ccf44286489d42b`, sesuai jawaban eksplisit Owner.
- Alasan: Owner menerima risiko perangkat/printer belum diuji.
- Alternatif: menyelesaikan physical UAT exact pasangan sebelum release.
- Dampak: receipt v2 lulus validator native dan berlaku sampai 16 Oktober 2026 pukul 13.21 WIB.
  Canonical UAT, pilot dan BUSINESS_READY belum diterima; source/test, recovery,
  capacity, lock, runtime dan rollback tidak di-waive. Source baru perlu binding
  exception yang sesuai. Tidak ada deployment/migration dari keputusan ini.
- Status: approval CONFIRMED; release tetap NO_GO karena browser/recovery/capacity.
- Dokumen: [status redacted](docs/releases/sagaview-owner-exception-status-20261015.md),
  [SagaView Product](products/sagaview/PRODUCT.md), [Gaps](GAPS.md).


## DEC-249 - SagaPOS prioritaskan dialog cetak browser tanpa signing QZ

| Field | Isi |
|---|---|
| Tanggal | 2026-10-15 |
| Topik | Jalur cetak nota SagaPOS |
| Keputusan | Prioritaskan dialog cetak browser karena kepemilikan certificate signing QZ belum diketahui. |
| Alasan | Andreas memilih opsi browser agar pekerjaan tidak menunggu material signing atau pembelian. |
| Alternatif | Melanjutkan signed QZ setelah sumber certificate resmi tersedia. |
| Dampak | Source `71581bc0fba4ef6dcbafb91f14d03de89eb1e385` mengoreksi TEST paper/feed dan logo-ready guard;5tes terfokus+check/type PASS. Bukan izin unsigned fallback, root override, pembelian, perubahan profil outlet otomatis atau aktivasi printer. |
| Pemberi keputusan | Andreas / founder, jawaban eksplisit prioritas dialog browser |
| Status | Kode web kini PRODUCTION_DEPLOYED di6e43822, rollbackdc0e7dc; desain server PRODUCTION_ACTIVATED sesuai DEC-254. Hardware NOT_PRODUCTION_ACTIVATED / NOT_BUSINESS_READY; QZ OFF. |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Dossier](products/sagaops/DOSSIER.md), [Gaps](GAPS.md) |

## DEC-248 - Qualification Linux lambat dilewati; packaging dan pengaman production dipertahankan

- Tanggal:13 Oktober2026; pemberi keputusan Andreas; klasifikasi CONFIRMED; status ACTIVE.
- Keputusan: lewati pengulangan qualification Linux yang timeout, lalu lanjutkan pekerjaan deploy yang diotorisasi. Histori gagal dan budget tetap tercatat; tidak diberi label PASS.
- Alasan: mengurangi penundaan dari software emulation setelah bukti source Windows dan focused Linux tersedia.
- Alternatif: mengulang native timeout tanpa perubahan, mengubah assertion/deadline atau menganggap paket Windows sebagai artifact Linux; tidak dipakai.
- Dampak: artifact POS95a6eda kini berhasil dipackage secara kanonik di Linux dan diverifikasi. Backup/restore tetap dijalankan; auth/isolation/integrity/rollback tidak dihapus. Akses operator masih dibutuhkan sebelum aktivasi. Tidak ada deployment/account/email nyata dari keputusan ini.
- Dokumen: PRODUCT/DOSSIER/CHANGELOG SagaOPS, portfolio/root changelog, MASTER, SYNC_STATUS dan GAPS. Source Platformc794ed6b memperbaiki helper authentication diagnostics; pricing/positioning tetap.

## DEC-247 — SagaPOS BIOS deferred; independent software and existing-builder discovery

- Tanggal:13 Oktober2026; pemberi keputusan Andreas; klasifikasi CONFIRMED; status ACTIVE.
- Keputusan: tunda perubahan BIOS/restart terkait virtualisasi; lanjutkan pekerjaan software independen dan cari builder Linux yang sudah tersedia.
- Alasan: unblock pengembangan tanpa menyulitkan Owner dengan perubahan BIOS sekarang.
- Alternatif ditolak: memaksa BIOS/restart, mengulang packaging pada serving VPS, hosted GitHub job, layanan berbayar baru atau melemahkan gate. WSL1 hanya opsi riset, bukan builder siap atau izin setup/restart otomatis.
- Dampak: satu reachable Linux host adalah production, sehingga tidak diterima sebagai builder terpisah. Proof native client disiapkan; timeout setup direkonsiliasi/fixture dihentikan, koreksi tertahan disk sebelum assertion. Tidak ada deploy/payment/stock/provider/permission mutation; budget dan failure history tetap.
- Dokumen: SagaOPS PRODUCT/DOSSIER/CHANGELOG, portfolio/root CHANGELOG, MASTER, GAPS dan SYNC_STATUS; source6e6aca7, current2a18c9d/rollback783017d. Business readiness tetap belum terverifikasi.

## 2026-10-08 — SagaPOS V7 founder decisions confirmed; setup guard qualified

`CONFIRMED / IMPLEMENTED_NOT_DEPLOYED / NOT_BUSINESS_READY`. Andreas confirmed one shared stock balance for the current pilot. Separate/grouped location configuration belongs to the subsequent SaaS stage and is not available or activated by this decision. D19 physical inter-location transfer is not applicable to the explicitly shared pilot; source/UI/API explanation, retained history, stock integrity and UAT remain required. This replaces the unresolved current-pilot topology decision without claiming a functional transfer passed.

Andreas accepted the recommended prospective-only D40 contract: historical rows remain visible as LEGACY_UNVERIFIED with unverified amounts separated for reconciliation; new actual checkout selections require MAIN/VARIANT/MODIFIER and immutable pricing/selection/adjustment snapshots. No historical backfill, guessed allocation or deletion. The historical exact-version target is explicitly revised; actual mixed-selection writer/report/native persistence/replay/CSV/role/visual/UAT implementation and qualification remain open.

Andreas authorized one extra attempt for the prepared setup check only. COMPLETE1/1 Windows PASS atc6f0b187438d8f405318a587a6587b306ca14b76 verifies the actual existing workflow admission formula, four engine scopes and slow-child timeout termination. All2.00s charged, seven-batch remaining1379.85s; no additional time/reset and no extra permission for other capped browser gates. Relevant workflow/test inputs unchanged through the committed V7 document update. Earlier failed attempts remain recorded. Linux D49 has not been rerun; resource peak, required native/global/original97/journeys/UAT and Owner login remain unresolved. Full acceptance0/49, Staff separate; no new package/stage/activation/business writes. Last runtime observation remains8 October04:52UTC activef05aea0/healthy/zero restarts, not a fresh deploy preflight.

Delivery: V7 strategy, current acceptance ledger and checkpoint committed/pushed at644f0920fdb131bc1da2bc07fb87b046ff09a42b. Scope decisions resolve inputs, not all implementation gates. Next sequence: resource admission, remaining B7/residual, shared-stock/D40 actual caller qualification, frozen candidate/journeys/required gates, authorized manual release and UAT/signoff. Source: Andreas direct decisions and [V7 strategy](https://github.com/notyourgas/sagaops/blob/644f0920fdb131bc1da2bc07fb87b046ff09a42b/docs/sagapos-v2/FULL_ACCEPTANCE_CLOSURE_STRATEGY_V7_20261008.md), [current checkpoint](https://github.com/notyourgas/sagaops/blob/644f0920fdb131bc1da2bc07fb87b046ff09a42b/docs/sagapos-v2/SEVEN_BATCH_CHECKPOINT_20261007.md). Impacted product SagaPOS/SagaOPS; PRODUCT, DOSSIER, product/portfolio/root changelogs, master knowledge, DECISIONS, GAPS and SYNC_STATUS updated. Earlier dated sections are historical.

## DEC-245 — Cleanup lokal unused-file dengan provenance dan proteksi data

- Tanggal:7 Oktober2026; Andreas; klasifikasi CONFIRMED.
- Keputusan: izinkan cleanup file sampah atau media/rollback/data yang memang
  tidak terpakai di drive lokal, untuk membuka resource task.
- Alasan: drive hampir penuh menahan acceptance/release.
- Alternatif: menghapus media/source/recovery/data ambigu dari usia/nama saja
  ditolak; hanya target disposable/recoverable yang dibuktikan boleh diproses.
- Dampak: inspeksi menemukan arsip installer duplikat byte-identical dengan
  seluruh20.383 file runtime. Automatic approval review menolak penghapusan
  arsip dan tiga cache:blocked by policy. Tidak ada deletion/reclaimed baru;
  tidak mencoba bypass. Manual exact-file cleanup diminta secara privat.
- Dokumen: SagaOPS PRODUCT/DOSSIER/CHANGELOG, GAPS, MASTER, SYNC_STATUS,
  PORTFOLIO/root CHANGELOG; source8049978, production tetap93c4e85.

## DEC-244 — Dua correction round tambahan D12/D33 setelah unblock

- Tanggal:7 Oktober2026; Andreas; klasifikasi CONFIRMED.
- Keputusan: izinkan maksimal dua ronde TAMBAHAN untuk masing-masing gate D12
  dan D33 setelah resource/akar masalah diperbaiki. Saat checkpoint0/2 digunakan.
- Alasan: batas dua ronde asli telah tercapai sebelum acceptance selesai.
- Alternatif: retry tanpa unblock, reset budget atau mengganti nama gate ditolak.
- Dampak: assertion, timeout, guard dan budget kumulatif asli tetap. Tidak
  mengotorisasi aktivasi provider/transaksi/stock/payroll atau bypass review.
- Dokumen: SagaOPS PRODUCT/DOSSIER/CHANGELOG, GAPS, MASTER, SYNC_STATUS,
  PORTFOLIO/root CHANGELOG; source8049978, production tetap93c4e85.

## DEC-243 — Jalankan tujuh batch acceptance SagaPOS dengan gate rilis tetap

- Tanggal:7 Oktober2026; pemberi keputusan Andreas; klasifikasi CONFIRMED.
- Keputusan: kerjakan tujuh batch strategi yang disetujui dan pastikan berjalan
  baik, mencakup49 screen serta Staff terpisah.
- Alasan: melengkapi visual, state, fungsi, role/data dan bukti exact candidate
  hingga acceptance penuh lalu siap guarded deployment.
- Alternatif: menutup route/screenshot saja atau menurunkan batas gate ditolak.
- Dampak: B1 dimulai, D12 bounded source fix dan13 complete Linux cases PASS;
  semua batch acceptance tetap OPEN. Source checkpointf8d65a7 pushed, production93
  tidak berubah. Otorisasi ini tidak mengaktifkan provider/transaksi/payroll/data
  nyata atau menghapus resource/correction/approval controls yang berlaku.
- Next: unblock resource/access dan review gate exhausted; lengkapi remaining
  contracts, candidate/recovery, activation dan authenticated UAT sesuai skill.
- Dokumen: SagaOPS PRODUCT/DOSSIER/CHANGELOG, GAPS, MASTER, PORTFOLIO,
  SYNC_STATUS, root CHANGELOG. Harga dan positioning tetap.
## DEC-242 — Hapus satu bundle transport lama setelah verifikasi source recovery

- Tanggal:7 Oktober2026; Andreas; keputusan CONFIRMED, tindakan selesai.
- Keputusan: hapus hanya bundle transport aa5fb454 yang tidak dipakai setelah
  exact bytes/hash, proses/alternate dan source lokal/GitHub diverifikasi.
- Alasan: menutup ruang staging tambahan; file dapat dibangun ulang dari Git.
- Alternatif: menghapus source/release aktif/rollback/data/secrets atau
  menurunkan guard ditolak. Tidak memperluas enam pasangan cleanup sebelumnya.
- Dampak:137961472 allocated bytes dilepas; current93/rollback5d/PID tetap;
  fresh stage projection85% masih berhenti, bukan janji kapasitas84%.
- Dokumen: SagaOPS PRODUCT/DOSSIER/CHANGELOG, GAPS, MASTER, SYNC_STATUS;
  source739940c729d715466fcb0dfba9b24b111b9aaea7, production tidak berubah.

## DEC-241 — Pindahkan hanya dua folder task dengan full verification dan junction

- Tanggal:7 Oktober2026; Andreas; keputusan CONFIRMED, final move BLOCKED.
- Keputusan: pindahkan dua folder source/evidence milik task ke drive lain,
  verifikasi seluruh file dan pertahankan junction pada lokasi asal.
- Alasan: drive sistem hampir penuh; source/evidence tetap recoverable.
- Alternatif: cleanup luas atau menghapus bukti/kandidat lain ditolak.
- Dampak:3622 file/180408962 bytes copied/hash-verified. Automatic approval
  review menolak penghapusan original: blocked by policy. Original tetap utuh,
  junction belum dibuat; source/evidence kerja lanjut memakai salinan tujuan.
- Dokumen: SagaOPS PRODUCT/DOSSIER/CHANGELOG, GAPS, MASTER dan SYNC_STATUS.

## DEC-240 — Roster SagaPOS hanya untuk kru operasional

- Tanggal: 7 Oktober 2026 WIB; pemberi keputusan Andreas; status `CONFIRMED`.
- Keputusan: barista dan kitchen aktif dijadwalkan; pengelola, HR, cashier dan
  peran lain tidak masuk generator, kalender atau penempatan/libur manual.
- Alasan: akun administrasi tidak membutuhkan shift dan mengacaukan kapasitas.
- Alternatif: menjadwalkan semua akun atau diam-diam menurunkan kebutuhan/rest,
  ditolak. Profil/akses administratif tetap tersedia pada fitur tim.
- Dampak: saved rules tetap eksplisit; review kembali draf untuk generate ulang;
  revisi publish hanya seluruh periode mendatang yang belum digunakan, riwayat utuh.
- Dokumen: SagaOPS PRODUCT/DOSSIER/CHANGELOG, master knowledge, GAPS,
  portfolio dan SYNC_STATUS. Source93c4e85bfb51dd3e064f73d1876b931a8149e41c,
  production activated; bukan authenticated Staff UAT atau BUSINESS_READY.

## DEC-239 — Akun QA Barista melalui UI Owner

- Tanggal/status: 7 Oktober 2026; CONFIRMED, setup/UAT masih pending.
- Pemberi keputusan: Andreas, menyetujui dan melakukan setup lewat UI Owner.
- Keputusan: satu profil QA Barista dengan hak minimum; tanpa jadwal, tarif
  atau transaksi tes; setup password lewat UI; suspend sesudah UAT.
- Alasan: positive Staff UAT perlu akun nyata; akun menambah roster/payroll.
- Alternatif ditolak: password di chat, role Owner, akun tak disetujui.
- Dampak: izin membuat profil tidak membuktikan akun sudah dibuat atau UAT lulus.
- Dokumen: SagaOPS PRODUCT/DOSSIER/CHANGELOG, GAPS, MASTER, SYNC_STATUS.

## DEC-238 — Arsip log sistem VPS dan pembatasan retensi

- Tanggal: 7 Oktober 2026 WIB.
- Klasifikasi/status: CONFIRMED / diterapkan, bukan aktivasi SaaS.
- Pemberi keputusan: Andreas, jawaban "Boleh" atas scope arsip log lama.
- Keputusan: arsip terenkripsi dan verifikasi salinan off-host sebelum native
  vacuum journal; retensi maksimal 256 MiB dan umur maksimal 7 hari.
- Alasan: menutup blocker kapasitas rilis tanpa menghapus data bisnis.
- Alternatif ditolak: menghapus DB, audit transaksi, backup, release; melemahkan
  batas disk; menyebut receipt rehearsal sebagai integrasi pusat live.
- Dampak: 746.2 MiB journal dilepas secara recoverable; stage/recovery Linux PASS,
  aplikasi live tetap utuh. SaaS belum activated/BUSINESS_READY.
- Dokumen: SagaOPS dan Saga Platform PRODUCT/DOSSIER/CHANGELOG, GAPS,
  master knowledge dan SYNC_STATUS; provenance SagaPOS 3d3543e17cfd5919f52bee09e172898dc3646084.

## DEC-237 — SagaPOS pilot gratis dengan approval manual

- Tanggal: 2026-10-07 WIB; pemberi keputusan Andreas; status `CONFIRMED`.
- Keputusan: "Gratis approval manual, dan lakukan 3 step nya itu". Pilot
  gratis, approval manual Owner SagaDev; bukan auto-billing/trial/expiry.
- Alasan: tenant baru perlu dapat mulai setelah review, tanpa keputusan
  komersial yang menghambat implementasi pilot.
- Alternatif ditolak: memilih paket berbayar sendiri, auto-approval, atau
  mengaktifkan pembayaran hanya karena formulir/UI tersedia.
- Dampak: menutup pricing pilot NEEDS CONFIRMATION pada DEC-236; tidak
  membatalkan gate deployment, isolasi tenant, atau izin provider transaksi.
  SagaPOS source 191f2c25044ade84f88c7e35b4d6aaadb7127f08 dan Platform
  c18134c2a9baeaf936af8ffb2f327e45c144f822 SOURCE_PUSHED/LOCAL_VALIDATED,
  IMPLEMENTED_NOT_DEPLOYED; produksi tidak berubah, BUSINESS_READY=false.
- Dokumen: [SagaOPS](products/sagaops/PRODUCT.md),
  [Platform](products/saga-platform/PRODUCT.md), [Gaps](GAPS.md).

## DEC-236 — Implementasi strategi closure SagaPOS dan gated deploy

- Commercial pilot unknown pada keputusan historis ini `DEPRECATED` oleh
  DEC-237; approval/gate produk dan izin deploy tetap berlaku.

- Kelanjutan 5 Oktober 2026: staf/closing approval teruji lokal pada SagaPOS `334d1024190a23fc73e16fa4e9a03133cb1e0145` (18 tes terkait, bukan native/full regression). Role/akun scoped, maker/checker berbeda dan ledger-bound grant; production unchanged. Native schema/runtime/RLS, central staff freshness, recovery dan guarded release/UAT masih terbuka. Ini penerapan DEC-236, bukan otorisasi/pricing/payment baru.

- Kelanjutan 5 Oktober 2026: Andreas meminta urutan berikutnya; lifecycle signed/ordered/replay/restart ditutup lokal pada SagaPOS `373cc8a3a89d2426bfd3edd6f2ea67ad33b83dc6` dan Platform `3c34dc6a4dea12ac3d83c4077e15a51a838ac1f4`. Tes19/19 dan63/63(817assertions) PASS. Staff/closing approval, native schema/runtime/roles, reconciliation dan release/UAT masih terbuka; production unchanged, bukan BUSINESS_READY. Ini penerapan DEC-236, bukan perubahan pricing/trial/payment/otorisasi.

- ID DEC-236; tanggal2026-10-05; pemberi keputusan Andreas; status `CONFIRMED`.
- Keputusan: kerjakan strategi penyelesaian sprint, pastikan berjalan baik dan deploy setelah ready. Izin tidak membatalkan gate atau menetapkan harga/trial/provider baru.
- Alasan: alur usaha perlu dapat dipakai, bukan wizard prototype saja.
- Alternatif ditolak: bypass fixture/production guard, menimpa current dengan prototype lama, mesin identity/POS kedua atau menyebut tes lokal sebagai seluruh wave selesai.
- Dampak: SagaPOS `cdfd73f9627f450b1e557c249e85874b4141c1b4`, Platform `57154a8931d7b7a415df5a523131e39d1ecac6d2`. Before→after: sesi300detik→refresh pusat dalam horizon absolut maksimal8jam; respons checkout hilang→durable attempt key+lookup order+konfirmasi terkunci sampai hasil diketahui; menu tunggal→Owner tambah/pilih menu immutable; harness direct→signed HTTP provisioning via existing outbox. Wave1/2 PARTIAL LOCAL, Wave3 BLOCKED native schema/runtime paired dan UAT/release, Wave4–6 belum selesai. Production read-only service/DB/health ready, paymentMode GATEWAY existing, Table DEMO/Kiosk static demo OFF; tidak diubah. Artifact/backup/rehearsal/activation/authenticated smoke/monitor NOT_RUN; bukan BUSINESS_READY.
- Dokumen: [SagaOPS](products/sagaops/DOSSIER.md), [Platform](products/saga-platform/DOSSIER.md), [Gaps](GAPS.md). Pilot/pricing/terms tetap `NEEDS CONFIRMATION`.

## DEC-235 — Selesaikan SagaPOS Sprint 4 dan strategi celah

- Tanggal: 2026-10-05. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: lanjut Sprint4 terakhir pada roadmap prototype, lalu petakan kekurangan/celah dan strateginya.
- Alasan: pendaftar yang sudah onboarding perlu mencoba alur toko, bukan hanya mengisi wizard.
- Alternatif implementasi ditolak: mesin transaksi kedua, menyalin Kopi Saga, mengaktifkan QR/provider dari pilihan form atau menyebut prototype sebagai business-ready.
- Dampak: source `4045cfb3b4bea355f13bd641521358e077887bec` pushed/local validated; tenant scoped menu→shift→cash→KDS→ledger close. Enam wave lanjut adalah `PROPOSAL`, bukan keputusan pricing/deploy/provider otomatis.
- Dokumen: [SagaOPS](products/sagaops/DOSSIER.md), [Gaps](GAPS.md). Production tidak diubah.

## DEC-234 — Lanjutkan SagaPOS Sprint 3

- Tanggal: 2026-10-05. Topik: approval akun dan onboarding SaaS.
- Keputusan Andreas `CONFIRMED`: lanjut Sprint 3, pastikan berjalan baik setelah Sprint 2 lokal.
- Alasan: menghubungkan pengajuan yang sudah tersedia ke persiapan toko sebelum operasional.
- Alternatif ditolak dalam implementasi: akun/password kedua, approve browser palsu, menyalin Kopi Saga atau mengaktifkan payment otomatis.
- Dampak: source `9ede3a808b97071d488aad09df59f4ac194df999` local validated/pushed, approval controller dan identity contract Platform existing dipakai ulang; bukan otorisasi production/pricing/provider baru.
- Dokumen: [SagaOPS](products/sagaops/DOSSIER.md), [Gate tersisa](GAPS.md).

## DEC-233 — Lanjutkan SagaPOS Sprint 2

- Tanggal: 2026-10-05. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: lanjutkan Sprint 2 dan pastikan alur berjalan baik setelah landing/form Sprint 1.
- Alasan: pendaftaran perlu tersimpan pada antrean approval Platform, tidak berhenti pada ringkasan frontend.
- Alternatif implementasi: queue/identity produk kedua atau aktivasi paket fiktif; ditolak. Gunakan kontrak dan queue Platform existing, data sintetis untuk pengujian lokal.
- Dampak: SagaPOS `3327dc2d4faef4245802f339b8e1f03ca9300716`/Platform `45752bc8f3eea08446fe7db053290d70fa83eca2` pushed dan local validated; tidak memberi izin pricing, signup production atau provider mutation baru.
- Dokumen terkait: [SagaOPS](products/sagaops/DOSSIER.md), [Platform](products/saga-platform/DOSSIER.md), [Gaps](GAPS.md).

## DEC-232 — Website/form SagaPOS lebih dahulu, gaya Saga

- Tanggal: 2026-10-05. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: Sprint 1 fokus landing/form sederhana dengan navbar, animasi dan detail fitur, hitam/putih/orange; desain awal cukup sederhana bergaya SagaView/SagaDev.
- Alasan: calon usaha perlu pintu pendaftaran yang mudah dipahami sebelum approval dan onboarding operasional.
- Alternatif: menuntaskan seluruh onboarding/aktivasi dahulu; tidak dipilih untuk Sprint 1.
- Dampak: source `adbe7807cff2cffbcff21393440fd00a96f80a7c` local validated dan pushed; pengiriman aplikasi/approval/login Platform Sprint 2, tidak ada deploy atau account creation.
- Dokumen terkait: [SagaOPS](products/sagaops/DOSSIER.md), [Gaps](GAPS.md).

## DEC-231 — SagaPOS diarahkan menjadi SaaS multi-bisnis

- Tanggal: 2026-10-05. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: bisnis lain mempunyai identitas/slug dan onboarding sendiri, tidak mewarisi nama, menu, data atau kredensial Kopi Saga.
- Alasan: SagaPOS harus dapat dioperasikan dan dijual ke coffeeshop/usaha lain secara terpisah.
- Alternatif: menyalin instalasi Kopi Saga lalu mengganti logo/URL; ditolak karena scope data dan runtime tidak terisolasi.
- Dampak: source `a64e467` baru fondasi slug/provisioning; signup, runtime tenant, paket/billing dan UAT terpisah belum selesai. Production tidak berubah; `BUSINESS_READY=false`.
- Dokumen terkait: [SagaOPS](products/sagaops/DOSSIER.md), [Gaps](GAPS.md).

## DEC-230 — Riwayat utama dan Beranda editorial Member

- Tanggal: 2026-10-05. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: tambah Riwayat pada navigasi bawah dan gunakan kembali desain Beranda lama yang sederhana tetapi menarik; Andreas mengizinkan deploy bersama perbaikan Akun.
- Alasan: riwayat penting lebih mudah ditemukan, Beranda tidak menjadi daftar fitur atau riwayat penuh, pengaturan singkat tidak memerlukan perpindahan halaman penuh.
- Alternatif: Riwayat tetap sekunder atau membawa seluruh backlog source ke production; tidak dipilih.
- Dampak: Beranda/Promo/Riwayat/Akun, editorial illustration dan panel Akun native; Platform tetap authority. Source `179603d8a39447045a6ebfb2354abd7790aa66b2`/release `20261005T013000Z-bf3baba-r0u` aktif; iPhone/Member authenticated UAT terpisah, bukan BUSINESS_READY.
- Dokumen terkait: [Saga Platform](products/saga-platform/PRODUCT.md), [dossier](products/saga-platform/DOSSIER.md).

## DEC-229 — Pengingat stok kurang dari hasil closing

- Tanggal: 2026-10-04. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: hasil stock closing yang mencapai atau berada di bawah batas minimum bahan/outlet ditampilkan sebagai kebutuhan belanja kepada Owner dan Kepala Toko. Hitungan belum diposting perlu review; saldo resmi setelah posting menentukan prioritas belanja.
- Alasan: petugas yang bertanggung jawab dapat melihat apa yang kurang dan harus dipesan setelah tutup.
- Alternatif: PO otomatis atau notifikasi push tanpa review; tidak dipilih pada implementasi ini.
- Dampak: daftar in-app berscope outlet/role; tidak mengubah stok, tidak membuat pembelian, dan tidak mengubah hak persetujuan Owner.
- Delivery: source `1a60de56e41697d2ec35ba05f66f8bae16198152` push, local validated 15/15, dan production-activated 2026-10-05; rollback `60c77dcba62ff237fa78dec649949e5e7d91de43`. UAT nyata Kepala Toko/stock closing dan browser produksi masih terbuka; `BUSINESS_READY=false`.
- Terkait: [SagaOPS](products/sagaops/DOSSIER.md), [Gaps](GAPS.md).

## DEC-228 — Pilihan voucher otomatis atau input kode lintas checkout

- Tanggal:2026-10-04. Status:`CONFIRMED`; pemberi keputusan Andreas, permintaan mekanisme dan implementasi.
- Keputusan: setelah Member teridentifikasi, POS/kiosk dan Book menawarkan voucher eligible; alternatif input kode voucher. Kode dapat ditampilkan/disalin dari Member. Membuka kode bukan redemption dan kode tidak menggantikan identity proof.
- Alasan: mempermudah penggunaan voucher yang sama tanpa double-spend lintas produk.
- Alternatif: langsung consume saat membuka voucher atau menerima kode sebagai login; tidak dipilih.
- Dampak: Platform shared reserve/commit/release, paid proof authoritative, terminal unpaid release, ambiguous hold/retry; eligibility dan harga tidak menjadi client authority. NFC/provider baru tetap OFF.
- Delivery: source committed lokal dan local/native/browser validated, belum push/PR/CI/deploy. Grants/mapping target, dependency PHP Book dan paired recovery/authenticated UAT masih gate.
- Terkait: [Platform](products/saga-platform/DOSSIER.md), [POS](products/sagaops/DOSSIER.md), [Book](products/sagabook/DOSSIER.md), [Gaps](GAPS.md).

## DEC-227 — Voucher minuman standar dan masa pakai

- Tanggal: 2026-10-03. Status: `CONFIRMED`; pemberi keputusan Andreas melalui jawaban aturan Wave2.
- Keputusan: hadiah minuman cohort100 berlaku untuk semua minuman standar; tambahan/add-on tetap berbayar. Masa pakai30hari dihitung sejak voucher diterbitkan, bukan pendaftaran akun.
- Alasan: penerima dapat memilih minuman tanpa menggratiskan add-on atau memotong masa pakai sebelum voucher tersedia.
- Alternatif: menu minuman tertentu atau expiry dari tanggal daftar; tidak dipilih.
- Dampak: satu unit harga dasar dipotong lewat POS authoritative, quantity tambahan dan makanan tetap dibayar. Validity foto/birthday tidak otomatis mengikuti keputusan minuman ini.
- Delivery: backend `33567ed0d72f6b82d4965e91bf5e2da42bb70080`, Member `84f21a812d8ee2253d587c9428368db7448c58c4`, POS `8b2b45062c139e8bf2f3a9f93c26a094d0950d3e`; source lokal/LOCAL_VALIDATED/BELUM DEPLOY, belum push/PR/CI. Production tidak dimutasi.
- Menggantikan: hanya proposal validity minuman30hari pada DEC-226 menjadi `CONFIRMED`; cohort/50%Couple dan cutoff00WIB berstatusnya tetap.
- Terkait: [Product](products/saga-platform/PRODUCT.md), [Dossier](products/saga-platform/DOSSIER.md), [Gaps](GAPS.md).

## DEC-226 — Hadiah 100 pendaftar sejak 3 Oktober

- Tanggal: 2026-10-03. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: satu minuman gratis dan diskon50%Self Photo Couple khusus100 pendaftar pertama sejak3Oktober; hadiah foto bukan sesi Express gratis. Birthday satu item bebas pilihan menu adalah benefit terpisah, tidak dibatasi cohort100.
- Alasan: promo pendaftaran dan ulang tahun tanpa membagikan benefit yang salah.
- Alternatif: Express gratis dan minuman untuk seluruh pendaftar; dikoreksi Andreas, tidak dipakai.
- Dampak: Wave1 menyimpan hak pasangan di Platform; Member tidak menghitung kuota atau diskon. Urutan pendaftar memakai registration authority, bukan kecepatan klik klaim.
- Delivery: source lokal `ae33c49bf518e44ebfaec0c3cf72830e9bfa478f`, 345/345tes73berkas + focused PASS; LOCAL_VALIDATED/BELUM DEPLOY, hak pending/tidak bisa ditukar. Source belum push/PR/CI; production tidak dimutasi.
- Belum dikunci: masa pakai voucher30hari adalah `PROPOSAL`; cutoff00.00WIB adalah `ASSUMPTION`. Katalog/penukaran Wave2–3, birthdayWave4, dashboard/E2E/deployWave5 belum selesai.
- Terkait: [Product](products/saga-platform/PRODUCT.md), [Dossier](products/saga-platform/DOSSIER.md), [Gaps](GAPS.md). DEC-225 scope V1 tetap berlaku.

## DEC-225 — Scope Member V1 dan penyederhanaan Owner

- Tanggal: 2026-10-02. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: fokus V1 Member pada Beranda/Promo/Akun; kartu dan personalisasi, Points/expiry/riwayat, XP/perjalanan tier, voucher/Reward dan akun tetap. Dashboard Owner target Ringkasan/Member/Promo/Pengaturan.
- Alasan: terlalu banyak fitur membuat member dan operator kesulitan menemukan tugas utama.
- Alternatif: mempertahankan semua discovery/alat sebagai menu utama; tidak dipilih. Fitur pending disembunyikan, bukan dihapus.
- Dampak: Explore, booking/Quest baru, rekomendasi/SagaDay dan diagnostik keluar discovery V1; hak/klaim/history lama tetap reachable, domain authority dan permission tetap. Kuota, jadwal, masa berlaku setelah klaim, Owner-only password publish dipertahankan.
- Delivery: Wave 1 scope+wireframe source `7a76dda2aded9cd383287526305864b80a89bb59` tervalidasi lokal; bukan UI production baru. Wave 2–5 belum diselesaikan oleh keputusan ini.
- Terkait: [Product](products/saga-platform/PRODUCT.md), [Dossier](products/saga-platform/DOSSIER.md), [Gaps](GAPS.md). Histori fitur lama dipertahankan; fitur existing tidak menjadi janji discovery V1.

## DEC-224 — Newspaper, Passport, dan override frame internal Saga Studio

- Tanggal: 2026-09-30. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: Newspaper dibagi menjadi kategori 4R Rp15.000 dan A4 Rp25.000.
  Passport Rp25.000 menampilkan cover dan interior dua foto sebagai preview,
  tetapi hasil cetaknya lembar 4R untuk dipotong. Studio internal milik Saga
  mendapat batas praktis 10.000 frame aktif.
- Alasan: membedakan ukuran/harga Newspaper, menjaga Passport sesuai proses
  produksi nyata, dan menghindari batas katalog komersial pada studio sendiri.
- Alternatif: mencetak layout Passport preview atau membuat paket unlimited
  publik; tidak dipilih.
- Dampak: 26 frame baru published dan Studio release
  `20260930021641-6f28cfe` aktif. Paket komersial publik tidak berubah.
  Physical print/cut UAT tetap wajib sebelum `BUSINESS_READY`.
- Terkait: [SagaView](products/sagaview/PRODUCT.md),
  [dossier](products/sagaview/DOSSIER.md), dan [gaps](GAPS.md).

## DEC-223 — SagaPOS production permanen tanpa expiry layanan pilot

- Tanggal: 2026-09-29. Pemberi keputusan: Andreas. Status: `CONFIRMED`.
- Keputusan: layanan SagaPOS langsung production, tidak dibatasi timer pilot. Alasan: kebutuhan mencoba dan melanjutkan operasional tanpa aktivasi ulang layanan. Alternatif: renewal pilot berkala; ditolak oleh founder.
- Dampak: lifecycle PERMANENT diterapkan setelah schema35 activation pada source `64dc78e347204ba7823fef8283f0ee881f3e4ff5`; monitor tetap aktif. Owner auth/RBAC, expiry sesi, transaction integrity, backup/compatible rollback dan batas provider tetap. Ini bukan izin reward/campaign/payment baru atau janji BUSINESS_READY.
- Menggantikan: hanya batas expiry layanan pilot SagaPOS untuk rilis ini; histori tetap dan pilot produk lain tidak berubah. Dokumen: [Product](products/sagaops/PRODUCT.md), [Dossier](products/sagaops/DOSSIER.md), [Gaps](GAPS.md).

## DEC-222 — Wave 2–3 onboarding dan OTP paste, deploy setelah gate

- Tanggal: 2026-09-29. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: lanjutkan Wave 2–3 lalu deploy; OTP dapat ditempel tanpa mengetik manual.
- Alasan: akses mobile dan onboarding lebih mudah. Alternatif: mengetik enam digit.
- Dampak terbaru: mobile/200% text dan OTP paste lulus; onboarding Wave 2/3
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED pada `20260929T150800Z-a130945-r0u`.
  Tidak mengubah credential, database atau membuka fitur bisnis/provider lain.
- Provenance: backend `a1309455b4f3ca4cf0a4f34bbec1ac1422705ae9`, Member
  `a4870bb3dc428168083f4650f41ed5a466ba19cc`; recovery/Owner proof/monitor PASS.
  Google/OTP dan registrasi permanen dipertahankan; authenticated Google/iPhone
  UAT OPEN, BUSINESS_READY=false. Checkpoint source-only lama tetap pada changelog.
- Terkait: [Product](products/saga-platform/PRODUCT.md), [Gaps](GAPS.md).

## DEC-221 — Wave 1 onboarding public, tanpa deploy atau aktivasi bisnis

- Tanggal: 2026-09-29. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: kerjakan Wave 1 alur member baru/existing/incomplete; Google utama, OTP fallback, checkpoint Platform, profil/consent, minat opsional dan kartu masked.
- Alasan: mengembalikan onboarding yang jelas tanpa mengulang profil akun selesai.
- Alternatif: langsung polish spacing/deploy atau membuka semua benefit/provider; tidak dipilih dalam wave ini.
- Dampak: source lokal `LOCAL_VALIDATED` pada backend `a1309455b4f3ca4cf0a4f34bbec1ac1422705ae9` dan Member `0b15fa2187373f4c86f321f0ce17a931fe9b5dfa`; contracts/schema/provider unchanged.
- Batas: BELUM DEPLOY, source push/PR/CI NOT_RUN; BUSINESS_READY=false. Wave 2 mobile size/gap dan Wave 3 release/UAT belum dikerjakan. DEC-220 production Google tetap berlaku, tidak ada aktivasi baru.
- Terkait: [Saga Platform](products/saga-platform/PRODUCT.md), [gaps](GAPS.md), [portfolio](changelog/PORTFOLIO_CHANGELOG.md).

## DEC-220 — Google menjadi login utama Saga Member

- Tanggal: 2026-09-29. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik/keputusan: prioritaskan Google signup/login dan aktifkan di production; email OTP tetap fallback.
- Alasan: akses Member lebih sederhana tanpa kode email pada setiap login.
- Alternatif: OTP-only; tidak dipilih sebagai jalur utama.
- Dampak: Google `PUBLIC_MEMBERS` permanen pada exact release `20260929T135500Z-bef4223-r0u`; consent dan role boundary tetap. Email linking hanya Google-authoritative atau subject yang sudah terikat.
- Batas: business admission false dan provider bisnis/hardware OFF. Authenticated Google callback/iPhone UAT OPEN; BUSINESS_READY=false.
- Menggantikan: hanya batas Google OFF DEC-219 menjadi `DEPRECATED`; keputusan pendaftaran permanen dan histori lainnya tetap berlaku.
- Terkait: [Saga Platform](products/saga-platform/PRODUCT.md), [gaps](GAPS.md), [portfolio](changelog/PORTFOLIO_CHANGELOG.md).

## DEC-219 — Pendaftaran Saga Member permanen

- Tanggal: 2026-09-29. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: public Member signup/login.
- Keputusan: buka pendaftaran permanen dengan email OTP provider existing, tidak tergantung expiry pilot bisnis.
- Alasan: calon Member perlu membuat akun sendiri melalui link kanonik.
- Alternatif: closed cohort/internal-only OTP atau memperpanjang semua fitur bisnis; tidak dipilih.
- Dampak: email diverifikasi sebelum membuat Member, consent tetap wajib; tidak ada grant Owner/reviewer. Production registration/core aktif; provider canary accepted202, inbox dan authenticated new Member/iPhone UAT masih OPEN.
- Batas historis: Google OFF diganti DEC-220; Reward/Quest/POS/Book/payment/Push/broadcast/hardware tidak ikut dibuka; DEC-218 business pilot belum diaktifkan, BUSINESS_READY=false.
- Menggantikan: batas signup/OTP internal DEC-217; histori validasi/izin sebelumnya dipertahankan.
- Terkait: [Saga Platform](products/saga-platform/PRODUCT.md), [gaps](GAPS.md), [portfolio](changelog/PORTFOLIO_CHANGELOG.md).

## DEC-218 — Pilot Saga Member satu outlet selama tujuh hari

- Tanggal: 2026-09-29. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: scope pilot Saga Member / Customer Platform.
- Keputusan: Kopi Saga, tujuh hari, reviewer operasional independen dinominasikan dan Andreas tersedia untuk UAT iPhone fisik.
- Alasan: memvalidasi alur operasional pada satu outlet sebelum perluasan.
- Alternatif: rollout semua outlet atau membuka fitur tanpa acceptance; tidak dipilih.
- Dampak: window dimulai saat aktivasi exact candidate yang lulus gate, tidak memperpanjang window lama. Reviewer wajib identitas pribadi dan tidak self-approve. Cohort existing serta provisioning belum diputuskan/diselesaikan. Nominasi dan kesiapan iPhone bukan bukti UAT.
- Batas: bukan aktivasi production, perluasan email OTP DEC-217, registrasi publik, broadcast, payment, Push, NFC atau printer. Integrasi/recovery/UAT wajib; BUSINESS_READY=false.
- Terkait: [Saga Platform](products/saga-platform/PRODUCT.md), [gaps](GAPS.md), [portfolio](changelog/PORTFOLIO_CHANGELOG.md).

## DEC-217 — Saga Member OTP internal dan UAT alamat pemilik

- Tanggal: 2026-09-29. Status: `DEPRECATED` untuk batas signup/OTP internal, diganti [DEC-219](#dec-219--pendaftaran-saga-member-permanen); histori rilis/validasi dan batas bisnis lain dipertahankan. Pemberi keputusan Andreas.
- Keputusan: gunakan provider email OTP existing untuk login Member dengan internal allowlist dan UAT hanya ke alamat pemilik; lanjutkan Wave 1 lalu guarded deploy.
- Alasan: menguji login Member nyata setelah dashboard Owner tersedia.
- Alternatif: simulator saja atau registrasi publik; tidak dipilih untuk scope ini.
- Dampak: OTP bukan broadcast atau registrasi publik; akun lain tidak memperoleh izin pengiriman. Tidak mengizinkan POS/Book/Google/Push/payment/hardware atau perubahan saldo. Delivery dan verifikasi kode, iPhone/offsite serta business acceptance tetap gate terpisah; BUSINESS_READY=false.
- Terkait: [Saga Platform](products/saga-platform/PRODUCT.md), [gaps](GAPS.md).


## DEC-216 — Backup offsite ke komputer Windows pemilik

- Tanggal: 2026-09-28. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: tujuan backup otomatis di luar VPS adalah komputer Windows yang sedang digunakan Andreas, sebagai bagian strategi dashboard keuangan tiga outlet.
- Alasan: memakai perangkat yang sudah tersedia untuk salinan pemulihan terenkripsi.
- Dampak: penarikan DB/berkas/increment terenkripsi dan verifikasi checksum dijadwalkan setiap lima menit dalam sesi pemilik. Kunci disimpan terpisah dengan ACL pemilik. Ketika komputer offline/logout atau SSH gagal, backup lokal tetap berjalan dan offsite ditandai terlambat; ini bukan jaminan offsite saat komputer mati.
- Batas: tidak mengizinkan penghapusan ledger/backup, membuka API publik, data bisnis nyata, perubahan DNS, pembelian storage atau pesan customer. DEC-214/215 dan BUSINESS_READY=false tetap berlaku; RPO/RTO nyata serta UAT pengelola masih gate aktivasi.
- Terkait: [SagaDevs](products/sagadevs/PRODUCT.md), [gaps](GAPS.md), [portfolio](changelog/PORTFOLIO_CHANGELOG.md).

## DEC-215 — Backend keuangan sintetis di VPS biasa, preview tetap dummy

- Tanggal: 2026-09-28. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: kerjakan strategi lanjutan dan deploy; gunakan VPS yang biasa digunakan untuk backend. Preview Vercel tetap tanpa login, dengan role button dan data dummy sebagaimana DEC-214. Console authenticated Laravel/MySQL tersedia secara privat melalui SSH.
- Alasan: meninjau alur tiga outlet dengan satu pengelola sambil menguji fondasi server secara terisolasi.
- Alternatif: Hostinger atau backend publik; belum dipilih untuk aktivasi.
- Dampak: deployment privat sintetis diizinkan; tidak membuka data keuangan nyata, transaksi bank, DNS atau pesan customer. BUSINESS_READY=false; UAT operator dan recovery operasional tetap gate penggunaan nyata.
- Dokumen terkait: [SagaDevs](products/sagadevs/PRODUCT.md), [gaps](GAPS.md), [portfolio](changelog/PORTFOLIO_CHANGELOG.md).

## DEC-214 — Preview pribadi keuangan tiga outlet tanpa login

| Field | Keputusan |
|---|---|
| Tanggal | 2026-09-28 |
| Topik | Eksperimen dashboard keuangan multi-outlet |
| Keputusan | Andreas meminta build dan deploy Vercel; login dilewati, role berupa tombol yang bisa diganti dan data dummy. Penggunaan saat ini eksperimen pribadi nonkomersial. |
| Alasan | Meninjau alur dashboard untuk tiga outlet dengan satu pengelola. |
| Alternatif yang dipertimbangkan | Login/database operasional sejak awal; ditunda untuk tahap backend. |
| Dampak | Preview statis publik terpisah, localStorage browser, noindex; BUSINESS_READY=false. Tidak mengizinkan transaksi/data bisnis nyata. Scope VPS diperluas pada DEC-215; Hostinger/DNS tetap belum diaktifkan. |
| Pemberi keputusan | Andreas |
| Status | CONFIRMED |
| Dokumen terkait | [SagaDevs](products/sagadevs/PRODUCT.md), [gaps](GAPS.md), [portfolio](changelog/PORTFOLIO_CHANGELOG.md) |

## DEC-213 — Alur foto dan cutout Card mengikuti editor Frame

- Tanggal: 2026-09-25. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: pemilihan foto dan pengaturan subjek pada desain Card dua/tiga layer.
- Keputusan: foto Card dipilih lewat alur visual seperti Frame. Desain dua
  layer menampilkan foto asli langsung; desain tiga layer menampilkan hasil
  setelah penghapusan background lokal. Subjek cutout dapat diperbesar,
  diperkecil, dan digeser di dalam kartu. Pemeriksaan dan approval staf admin
  tetap menjadi gate review/ekspor.
- Alasan: operator dapat memilih foto dan menilai komposisi Card pada satu
  editor. Dropdown lama dan preview error sebelum cutout tidak memenuhi alur.
- Dampak: Studio `fbc186ace1179864c85664e28577d9860ee56abd` aktif pada
  `20260925164446-fbc186a`; harga, backend, katalog, dan jatah Frame reguler
  tidak berubah. UAT login dan cetak fisik masih terbuka;
  `BUSINESS_READY=false`.
- Terkait: [SagaView](products/sagaview/PRODUCT.md),
  [dossier](products/sagaview/DOSSIER.md), dan [gaps](GAPS.md).

## DEC-212 — Card tampil sebagai tab kategori preset SagaView

- Tanggal: 2026-09-25. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Keputusan: katalog Kartu Koleksi berada di tab khusus pada baris kategori
  preset, bukan panel di bawah seluruh Frame reguler. Tab dan tiap desain
  harus memperlihatkan pilihan serta jumlahnya; ringkasan menjelaskan
  pasangan dua kartu, lembar 4R, dan harga.
- Dampak: Studio `ed11e141d4a17d47dae37f7cea380cca35cb60a0` aktif pada
  `20260925160512-ed11e14`. Pilihan campuran dan batas kelipatan dua dari
  DEC-211 tetap berlaku; `BUSINESS_READY=false` sampai gate fisik/UAT.
- Terkait: [SagaView](products/sagaview/PRODUCT.md),
  [dossier](products/sagaview/DOSSIER.md), dan [gaps](GAPS.md).

## DEC-211 — Kategori Kartu Koleksi SagaView

- Tanggal: 2026-09-25. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: produk Card TCG pada SagaView untuk Saga Studio.
- Keputusan: satu kategori Card dengan satu harga per pasangan dua kartu,
  berlaku bagi semua desain. Pemilihan selalu kelipatan dua, boleh dicampur
  dengan Frame reguler dalam satu sesi, tetapi tidak memakai jatah Frame
  reguler. Dua kartu ditempatkan otomatis pada kanvas print 4R. Harga yang
  diputuskan kemudian adalah Rp25.000 per pasangan dan sudah disimpan oleh
  Owner di Dashboard. Tema dua layer mempertahankan background
  foto asli; tema tiga layer memakai cutout subjek di atas background desain.
- Alasan: variasi desain tetap sederhana untuk operator dan harga dapat
  ditentukan di satu tempat. Alternatif harga berbeda per desain tidak dipilih.
- Dampak: source backend/Studio Card aktif; 35 desain telah diterbitkan di
  akun Owner Saga Studio. Rute model/WASM cutout production telah diperbaiki
  dan flag cutout ON berdasarkan instruksi Andreas setelah uji cutout.
  Proof Epson L8050 dan receipt physical UAT belum tercatat;
  `BUSINESS_READY=false`.
- Terkait: [SagaView](products/sagaview/PRODUCT.md),
  [dossier](products/sagaview/DOSSIER.md), dan [gaps](GAPS.md).

## DEC-210 — Batas niat uji QRIS publik Kiosk dan Order Meja

DEPRECATED untuk harga promo dan batas canary SagaPOS: digantikan DEC-275
pada19Oktober2026. Keputusan dan bukti berikut dipertahankan sebagai histori;
ini bukan aktivasi payment flow lain.

- Tanggal: 2026-09-24. Status: `CONFIRMED` untuk batas Owner; pemberi keputusan Andreas.
- Topik: uji publik diskon QRIS 99% terpisah dari canary privat.
- Keputusan: target uji publik Kiosk/Order Meja, maksimum Rp100.000 **dibayar pelanggan** per transaksi, 100 transaksi, berakhir 1 Oktober 2026 pukul 23.59 WIB. Aktivasi hanya setelah kontrak gateway publik, batas subsidi, quota atomik, source dan release/payment gates lulus. Keputusan ini tidak memperpanjang canary privat atau mengizinkan transaksi otomatis.
- Alasan: Owner ingin menguji bersama partner dengan nominal dan jumlah transaksi terbatas. Alternatif memperluas `TRIAL99` privat ditolak karena boundary perangkat dan jendelanya berbeda. Batas keranjang Rp100.000/diskon Rp99.000 masih `PROPOSAL` untuk membatasi subsidi maksimum Rp9,9 juta.
- Dampak: source eligibility guard `a7a445254f64e86c7207c0af8803246b891f0532` tersedia, belum terpasang ke checkout, belum dideploy, `BUSINESS_READY=false`. Runtime simulator DEC-208 tetap berlaku sampai rilis baru lulus.
- Terkait: [SagaOPS](products/sagaops/PRODUCT.md), [dossier](products/sagaops/DOSSIER.md), [gaps](GAPS.md), dan [status sinkronisasi](SYNC_STATUS.md).

## DEC-209 — Pertahankan gateway canary existing saat menyiapkan e-menu publik

DEPRECATED untuk harga promo dan batas canary SagaPOS: digantikan DEC-275
pada19Oktober2026. Keputusan dan bukti berikut dipertahankan sebagai histori;
ini bukan aktivasi payment flow lain.

- Tanggal: 2026-09-23. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: rekonsiliasi kandidat e-menu read-only dengan mode pembayaran SagaPOS production yang sudah aktif.
- Keputusan: gateway canary production yang sudah aktif boleh tetap ON. Izin ini tidak memperluas scope ke transaksi uang nyata baru, payout, callback/provider mutation, atau perubahan provider. Kiosk dan QR Order Meja tetap memakai pembayaran simulator terisolasi; e-menu publik tetap katalog baca-saja tanpa checkout.
- Alasan: membuka katalog tidak boleh menimpa release gateway yang lebih baru atau mengubah batas pembayaran demo.
- Alternatif: mempromosikan artifact ingress lama yang mengasumsikan payment OFF ditolak; menonaktifkan gateway existing atau mengaktifkan transaksi riil untuk e-menu juga tidak dipilih.
- Dampak: renderer source `c8a811dbf90574c14b957e2668ddb0e22ce2d964` tersedia, tetapi `/menu` production masih 401 sampai runner/recovery/Owner gate dan authenticated smoke lulus. `BUSINESS_READY=false`.
- Terkait: [SagaOPS](products/sagaops/PRODUCT.md), [dossier](products/sagaops/DOSSIER.md), [gaps](GAPS.md), dan [status sinkronisasi](SYNC_STATUS.md).

## DEC-208 — E-katalog read-only; kiosk dan QR meja memakai transaksi simulasi

- Tanggal: 2026-09-23. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: pemisahan capability pada menu pelanggan SagaPOS.
- Keputusan: e-katalog hanya untuk melihat menu. Kiosk pelanggan dan QR pada meja dapat membuat cart, checkout, serta pembayaran simulasi agar alur masuk KDS dapat diuji. Keduanya harus berlabel demo dan tidak boleh mengubah fakta bisnis atau mengaktifkan provider payment.
- Batas terbaru: larangan provider di atas berlaku pada Kiosk/QR meja; izin terbatas untuk mempertahankan gateway canary POS existing dicatat pada DEC-209.
- Alasan: pelanggan perlu melihat flow transaksi end-to-end yang realistis, sedangkan katalog umum harus tetap aman sebagai preview.
- Alternatif: semua surface browse-only tidak dipakai karena tidak membuktikan KDS; transaksi uang nyata juga tidak dipakai karena payment belum diotorisasi/diaktifkan.
- Dampak: source `fbd178d8ac70ccb5888c95228cefa6d9b7f5e5ce` aktif dengan surface split, signed QR table, payment simulator, dan KDS demo projection. `BUSINESS_READY=false` sampai konten, visual, perangkat fisik, operator, serta recovery gate diterima.
- Terkait: [SagaOPS](products/sagaops/PRODUCT.md), [dossier](products/sagaops/DOSSIER.md), [gaps](GAPS.md), dan [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-207 — QRIS dan hardware diuji terakhir setelah fondasi siap

- Tanggal: 2026-09-22. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: urutan finalisasi business readiness SagaPOS dan Saga Member.
- Keputusan: QRIS dan hardware tetap disiapkan sejak awal melalui contract,
  simulator, idempotency, recovery, kill switch, device registry, print spooler,
  dan runbook. Acceptance uang nyata, settlement, printer, NFC, kiosk/KDS,
  jaringan, dan UPS dilakukan pada fase terakhir setelah data, flow, role,
  reporting, recovery, SOP, dan pilot simulasi siap.
- Alasan: pekerjaan software dan operasional dapat diselesaikan tanpa menunggu
  perangkat atau transaksi uang, tetapi provider/hardware tetap harus diuji
  sebelum status business-ready diberikan.
- Alternatif: mengaktifkan QRIS atau membeli/menguji hardware lebih awal tidak
  dipilih; melewati acceptance provider/perangkat juga tidak dipilih.
- Dampak: baseline dan phase order dikunci pada [Business Readiness
  Scoreboard](docs/SAGA_POS_MEMBER_BUSINESS_READINESS_SCOREBOARD.md). Keputusan
  ini bukan otorisasi transaksi nyata, pembelian hardware, atau provider
  activation.
- Terkait: [SagaOPS](products/sagaops/PRODUCT.md), [Saga Platform](products/saga-platform/PRODUCT.md), [gaps](GAPS.md), dan [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-206 — Staff Campaign QR memakai akun dan password terpisah

- Tanggal: 2026-09-21. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: autentikasi Staff untuk claim/redeem promo Saga Studio.
- Keputusan: trial memakai tepat satu akun Staff aktif dengan password berbeda
  dari Owner. Login tetap password-only tetapi berada pada route Staff khusus;
  password tidak boleh disimpan di source atau knowledge.
- Alasan: Staff dapat menjalankan Check & Redeem tanpa menerima akses dashboard
  atau password Owner.
- Alternatif: berbagi sesi/password Owner tidak dipakai. Banyak Staff tanpa
  identifier juga belum dipakai karena login password-only harus tetap tidak
  ambigu dan fail-closed.
- Dampak: exact source `d9f1bc829345390f1b649a372242a857777ee9c2`
  aktif; satu Staff production terprovisi, role guard dan logout lulus. Actual
  voucher redemption tetap memerlukan SOP dan UAT operasional terpisah.
- Terkait: [SagaBook](products/sagabook/PRODUCT.md),
  [dossier](products/sagabook/DOSSIER.md), [gaps](GAPS.md), dan
  [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-205 — Campaign Control memakai password-only untuk satu Owner

- Tanggal: 2026-09-21. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: autentikasi dashboard Saga Campaign QR.
- Keputusan: login dashboard cukup memakai password yang sama, tanpa kolom
  email. Backend harus memilih tepat satu Owner aktif dan tidak boleh menaruh
  password atau identity rahasia di source/browser.
- Alasan: menyamakan pengalaman masuk sederhana seperti dashboard SagaPOS
  sambil mempertahankan kontrol autentikasi production.
- Alternatif: form email+password lama tidak dipakai. Pemilihan akun berdasarkan
  kecocokan banyak password juga tidak dipakai karena ambigu dan lebih lemah.
- Dampak: source `abbda8c4210678a9783e5b350df4385f682ac19b`
  memperkenalkan flow dan kini tercakup dalam exact cumulative
  `d9f1bc829345390f1b649a372242a857777ee9c2`; hash password lama, lockout,
  audit, session, origin guard, dan secure cookie dipertahankan. Bila Owner
  aktif lebih dari satu, login fail-closed.
- Terkait: [SagaBook](products/sagabook/PRODUCT.md),
  [dossier](products/sagabook/DOSSIER.md), [gaps](GAPS.md), dan
  [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-204 — Saga Campaign QR SagaList diaktifkan dengan monitoring redemption aktual

- Tanggal: 2026-09-21. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: aktivasi campaign SagaList pada domain Saga Studio.
- Keputusan: jalankan seluruh strategi dan deploy Campaign QR pada
  `sagastudio.site/campaignqr`, memakai campaign 21 September-10 Oktober 2026,
  draw 11 Oktober pukul 00.05 WIB, serta voucher sampai 31 Desember 2026.
  Potensi nilai hadiah dikelola dengan kebijakan monitor redemption aktual,
  bukan dianggap sebagai biaya yang otomatis terealisasi.
- Alasan: campaign perlu dapat dicoba sekarang dengan visual sesuai referensi,
  integrasi SagaBook production, recovery, dan monitoring yang terjaga.
- Alternatif: mempertahankan holding page atau membuka write tanpa fakta/
  recovery terverifikasi tidak dipakai.
- Dampak: companion exact source
  `58bbc90fb0001942b2b86d0c1662b4ea2eb76eb3` aktif; runtime utama SagaBook
  dan root Saga Studio tidak berubah. Scan QR cetak dan kesiapan operasional
  draw/redeem tetap menahan `BUSINESS_READY`.
- Terkait: [SagaBook](products/sagabook/PRODUCT.md),
  [dossier](products/sagabook/DOSSIER.md), [gaps](GAPS.md), dan
  [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-203 - Checkout COYABAG tidak membawa identitas atau lokasi bawaan

- Tanggal: 2026-09-16. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: sumber data pelanggan pada form checkout publik COYABAG.
- Keputusan: nama, nomor WhatsApp, email, tujuan, provinsi, kecamatan, alamat,
  dan kode pos harus dimulai kosong. UI hanya memberi placeholder netral; order
  menerima data dari pilihan tujuan atau input pelanggan.
- Alasan: identitas operator dan lokasi contoh tidak boleh tampak sebagai data
  pelanggan, terbawa ke draft, atau masuk ke payload order.
- Alternatif: prefill identitas owner, kota umum, atau alamat contoh tidak
  dipakai. Autofill yang secara eksplisit disimpan pengguna tetap merupakan
  fitur browser dan bukan default aplikasi.
- Dampak: source `f60267263e1249098205c9928f0ac0590b9315b7` aktif pada release
  `20260916-f602672` tanpa migrasi atau perubahan payment, order state, dan stok;
  rollback `20260916-f6bfdbf` tersedia.
- Terkait: [COYABAG](products/coyabag/PRODUCT.md),
  [changelog](products/coyabag/CHANGELOG.md), dan
  [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-202 — Maksimal satu libur terjadwal per tanggal pada SagaPOS

- Tanggal: 2026-09-16. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: batas libur harian pada roster SagaPOS.
- Keputusan: dalam satu tanggal dan lingkup roster aktif, maksimal satu staf dapat mempunyai libur terjadwal. Generator, edit manual Owner, dan publish wajib menegakkan batas yang sama. Sakit, izin, dan cuti yang disetujui tetap diproses sebagai exception approval dan tidak disamarkan sebagai libur terjadwal.
- Alasan: coverage perusahaan tidak boleh berkurang karena dua staf dijadwalkan libur pada hari yang sama, tetapi keadaan darurat yang disetujui tetap harus direkam secara benar.
- Alternatif: menumpuk libur ketika hari yang diizinkan tidak cukup tidak dipakai. Sistem mengeluarkan konflik dan meminta Owner memperluas hari libur atau menyesuaikan jadwal.
- Dampak: source `e117d1f8d22cb1fbfa8b3c2740a3d3e0bcffca83` aktif di production tanpa migration baru; rollback `4c50671bdee1c0122b9ee2fa2e4337d0ae3d190e`. Draf lama perlu di-Generate ulang; authenticated Owner UAT dan `BUSINESS_READY` tetap terpisah.
- Terkait: [SagaOPS](products/sagaops/PRODUCT.md), [dossier](products/sagaops/DOSSIER.md), [gaps](GAPS.md), [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-201 — Bahan olahan memakai transformasi stok tanpa pengurangan ganda

- Tanggal: 2026-09-16. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: mekanisme bahan yang diproses menjadi bahan baru pada SagaPOS.
- Keputusan: bahan `MADE_IN_HOUSE` dibuat melalui batch produksi yang mengurangi bahan baku dan menambah bahan hasil secara atomik. Menu downstream mengurangi bahan hasil dan bahan langsung pada resep menu saja. Bahan baku tidak dikurangi lagi dan shortage bahan hasil berhenti tertutup tanpa fallback otomatis ke resep mentah.
- Alasan: stok, HPP, hasil aktual, dan susut harus dapat ditelusuri per tahap tanpa konsumsi ganda. Contoh Espresso memakai kopi dan air pada batch; Cafe Latte kemudian memakai Espresso dan susu.
- Alternatif: recursive explosion bahan mentah ketika menu dijual tidak dipakai karena menghilangkan jejak batch dan dapat mengurangi kopi/air dua kali. Linked void hanya tersedia sebelum hasil dipakai; setelah itu koreksi menjadi kejadian baru.
- Dampak: source `985aa1efaccaa59ecb7b6ba6dc27cb32ad92b270` aktif di production. Authenticated Owner UAT, data operasional nyata, dan offsite restore tetap gate terpisah; `BUSINESS_READY=false`.
- Terkait: [SagaOPS](products/sagaops/PRODUCT.md), [dossier](products/sagaops/DOSSIER.md), [gaps](GAPS.md), [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-200 — Flow HR operasional berjalan native di SagaPOS

- Tanggal: 2026-09-16. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: product boundary SagaPOS dan SagaWork untuk flow HR.
- Keputusan: Owner dan staf tidak membuka SagaWork untuk penggunaan HR sehari-hari. Akun staf, shift/roster, absensi, permohonan dan laporan disediakan pada domain dan runtime SagaPOS; jalur bridge lama ditutup pada production.
- Alasan: HR adalah salah satu fitur SagaPOS, bukan aplikasi terpisah bagi pengguna.
- Alternatif: mempertahankan halaman SagaPOS yang mendelegasikan runtime ke SagaWork tidak dipakai untuk flow aktif. Histori dan source SagaWork tidak dihapus.
- Dampak: source `537a9aef3363ac18cdef5f4dda518b5430dbb267` aktif di production. Payroll nominal/payout, performance, geofence/foto dan business UAT tetap gate terpisah.
- Terkait: [SagaOPS](products/sagaops/PRODUCT.md), [dossier](products/sagaops/DOSSIER.md), [gaps](GAPS.md), [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-199 — Roster SagaPOS memberi satu libur weekday per staf per minggu

- Tanggal: 2026-09-16. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: kebijakan generator jadwal bulanan staf SagaPOS.
- Keputusan: empat staf mendapat satu libur terjadwal di Senin–Kamis; lima staf atau lebih dapat memakai Senin–Jumat. Sabtu/Minggu dijadwalkan masuk kecuali ada izin yang disetujui. Izin akhir pekan menggantikan, bukan menambah, libur weekday pada minggu yang sama.
- Alasan: jadwal harus otomatis, mudah diperiksa sebagai matriks bulanan, dan menjaga coverage akhir pekan secara manusiawi.
- Alternatif: pemilihan jadwal satu per satu atau libur akhir pekan otomatis tidak digunakan. Owner tetap boleh mengedit draf sebelum review/publish.
- Dampak: source `2d47ee3cfe4da90c1325df5923bf739d52a35598` aktif di production tanpa migration baru; generator tetap menjaga batas role, bentrok, jeda, jam dan hari berturut-turut. Authenticated Owner UAT dan `BUSINESS_READY` tetap terpisah.
- Terkait: [SagaOPS](products/sagaops/PRODUCT.md), [dossier](products/sagaops/DOSSIER.md), [gaps](GAPS.md), [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-197 — HPP SagaPOS diedit sebagai pop-up resep tanpa wizard

- Tanggal: 2026-09-15. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: pengaturan HPP menu pada Owner Dashboard.
- Keputusan: Atur/Edit HPP membuka pop-up pada dashboard yang sama. Owner memilih bahan dari Database, memasukkan takaran per porsi, menambah beberapa bahan, dan melihat preview HPP/margin langsung; tidak memakai wizard tahap komponen.
- Alasan: pengaturan resep harus singkat dan mudah dipahami tanpa berpindah tampilan.
- Alternatif: workspace editor dan wizard Susun → Review komponen diganti; publish versi tetap keputusan terpisah agar draft tidak otomatis masuk transaksi.
- Dampak: source `99f16d84583e0fa9c0c562f1888eef3e21ba2d1f` aktif di production, rollback `c7b1e31d9de58572b19932e7a622f761e3c4b009`. Retention rilis/paket nonaktif yang diarsipkan menutup blocker disk; kapasitas 88%. Tidak mengubah schema/API, stok, menu tanpa HPP, published snapshot, payment, atau authority Member. Owner UAT dan `BUSINESS_READY` tetap terpisah.
- Terkait: [SagaOPS](products/sagaops/PRODUCT.md), [dossier](products/sagaops/DOSSIER.md), [gaps](GAPS.md).

## DEC-196 — Penerimaan stok SagaPOS cukup satu pop-up di Gudang

- Tanggal: 2026-09-15. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: interaksi Owner saat memasukkan stok Gudang.
- Keputusan: tombol Tambah stok masuk membuka dialog satu layar pada dashboard yang sama; tidak memakai wizard langkah demi langkah atau tab baru. Owner memilih bahan/satuan dan mengisi jumlah, dengan preview sebelum satu aksi simpan.
- Alasan: tugas menerima stok perlu cepat dan mudah dipahami tanpa memutus konteks stok saat ini.
- Alternatif: wizard tiga tahap sebelumnya diganti hanya untuk penerimaan Gudang; wizard Database Bahan dan HPP tidak termasuk keputusan ini.
- Dampak: biaya pembelian aktual/supplier dan batch yang diwajibkan tetap tersedia agar nilai stok, HPP, dan histori benar; native dialog mendukung keyboard, Escape, serta ponsel. Engine stok/API/permission dan payment tidak berubah. Source production `c7b1e31d9de58572b19932e7a622f761e3c4b009`; Owner UAT bisnis dan `BUSINESS_READY` tetap terpisah.
- Terkait: [SagaOPS](products/sagaops/PRODUCT.md), [dossier](products/sagaops/DOSSIER.md), [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-194 — Owner SagaPOS tidak login ulang untuk memakai HR

- Tanggal: 2026-09-07. Status: `CONFIRMED`; pemberi keputusan Andreas.
- Topik: autentikasi Owner dan workflow HR pada SagaPOS.
- Keputusan: Owner login satu kali ke SagaPOS lalu membuka seluruh fitur HR dari Owner Dashboard. Browser tidak meminta login SagaWork/HR kedua; jika sesi Owner tidak ada atau berakhir, pengguna dikembalikan ke login Owner SagaPOS.
- Alasan: mengurangi friction operasional Owner saat mencoba dan menjalankan fungsi workforce dari pusat kendali bisnis.
- Alternatif: login provider HR terpisah tetap tersedia hanya sebagai jalur non-production/legacy, bukan default workflow Owner production.
- Dampak: SagaPOS production memakai short-lived server-side delegation dengan exact identity binding, per-command authorization dan revocation. Keputusan ini tidak membuka anonymous HR, tidak mengaktifkan payment/payroll payout/hardware, dan tidak menjadikan synthetic workforce data `BUSINESS_READY`.
- Terkait: [SagaOPS](products/sagaops/PRODUCT.md), [SagaWork](products/sagawork/PRODUCT.md), [gaps](GAPS.md), [snapshot sinkronisasi](SYNC_STATUS.md).

## DEC-193 — R0 Owner-only SAGA Member pada domain asli

- Tanggal: 2026-09-07. Status: `CONFIRMED`; pemberi keputusan Andreas, pelaksana dan provenance Release Lead melalui laporan rilis exact source.
- Keputusan: deployment operasional terbatas tujuh hari pada [login Owner](https://app.sagamember.site/owner), menggunakan authoritative Customer Platform same-origin dan PostgreSQL persistent; source release branches dipush tanpa merge protected main. Hosted CI billing tidak dianggap PASS.
- Alasan: menjalankan login/session/consent/RBAC/audit/dashboard nyata untuk Owner dengan recovery teruji.
- Alternatif: D0 holding dan PUBLIC_DUMMY_DEMO tetap riwayat `DEPRECATED` untuk domain ini; bukan runtime R0 akhir.
- Dampak terbaru 2026-09-08: release `20260908T132140Z-f7e0a50-r0u` telah `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED` dan authenticated Owner technical UAT PASS. Consent sudah tercatat sebelum UAT final dan tidak dikirim oleh UAT ini; reward catalog masih kosong tanpa synthetic seed sehingga reserve/cancel `PENDING_DATA` dan acceptance bisnis belum selesai. `BUSINESS_READY=false`; pilot berakhir 2026-09-14T14:08:12.752Z. Payment/QRIS, provider/broadcast, NFC/printer, hardware dan customer lain OFF; tidak mengubah pricing, commercial promise atau authority produk lain.
- Terkait: [produk](products/saga-platform/PRODUCT.md), [dossier](products/saga-platform/DOSSIER.md), [gaps](GAPS.md), [snapshot sinkronisasi](SYNC_STATUS.md).


## DEC-192 - Saga POS memakai sagapos.site dan Hostinger VPS dengan activation terpisah

- Tanggal: 2026-09-07.
- Klasifikasi/status: `CONFIRMED`, aktif; pemberi keputusan Andreas.
- Topik: domain, hosting dan exposure Saga POS.
- Keputusan: gunakan `sagapos.site` beserta subdomain Saga POS pada Hostinger VPS; selesaikan containment, TLS dan private synthetic staging sekarang. Public production activation, transaksi nyata, payment canary dan hardware tetap membutuhkan gate serta otorisasi release terpisah.
- Alasan: zone DNS sudah terimpor sehingga setiap hostname harus segera dimiliki secara eksplisit dan tidak boleh jatuh ke virtual host produk lain sebelum runtime production siap.
- Alternatif: membiarkan DNS mengarah ke default host atau mengekspos fixture staging ke internet tidak diterima. Vercel preview dapat tetap menjadi artefak terpisah sampai cutover yang terverifikasi.
- Dampak: exact source `b14179ac9fd9dcc6ca4d15b479ac64e3b0e44ff8` mengaktifkan TLS, maintenance-only public hosts, private-only staging dan renewal evidence tanpa mengaktifkan aplikasi operasional. Keputusan ini menyelesaikan gate domain/TLS pada DEC-187, bukan gate identity/session, production runtime/database, offsite restore, monitoring, rollback, device/UAT atau payment.
- Dokumen terkait: [SagaOPS](products/sagaops/PRODUCT.md), [Dossier](products/sagaops/DOSSIER.md), [Changelog](products/sagaops/CHANGELOG.md), [DEC-187](#dec-187---saga-pos-memakai-postgresql-pada-vps-dengan-staging-privat).

## DEC-191 - Deploy integrasi HR ke SagaPOS ketika siap

- Tanggal: 2026-09-06.
- Klasifikasi/status: `CONFIRMED`, otorisasi bersyarat aktif; pemberi keputusan Andreas.
- Topik: rilis increment integrasi HR dalam scope aktif Kopi Saga.
- Keputusan langsung founder: "deploy saja kalau sudah ready".
- Alasan: hasil implementasi yang sudah diterima dapat dirilis tanpa menunggu permintaan izin ulang untuk increment siap dalam scope yang sama.
- Alternatif: menunggu persetujuan manual tambahan pada setiap increment; merilis sebelum readiness. Alternatif kedua tidak diizinkan oleh keputusan ini.
- Dampak: koordinasikan satu release window dengan pemilik task SagaPOS setelah source/QA, fresh joint-native, target/config, encrypted offsite backup/disposable restore serta rollback terverifikasi. Catat DEPLOYED terpisah dari ACTIVATED dan BUSINESS_READY. Izin tidak menghapus blocker transport, tidak mengizinkan retarget fixture/bypass atau perubahan prioritas produk lain.
- Batas: tidak mencakup pembayaran/payroll nyata, perluasan operasional Studio, performance activation atau acceptance pilot/perangkat/owner/finance yang belum terjadi. Saat pencatatan, source provider `6c245d7` native sintetis dan POS `f79a773` lokal; integrasi baru belum deployed publik.
- Dokumen terkait: [SagaWork Product](products/sagawork/PRODUCT.md), [SagaOPS Product](products/sagaops/PRODUCT.md), [Gaps](GAPS.md), [Master Knowledge](CHATGPT_MASTER_KNOWLEDGE.md).

## DEC-190 - SagaWork menjadi modul HR di SagaPOS untuk usaha sendiri

- Tanggal: 2026-09-06.
- Klasifikasi/status: `DEPRECATED` oleh [DEC-200](#dec-200--flow-hr-operasional-berjalan-native-di-sagapos); pemberi keputusan Andreas.
- Topik: satu pengalaman SagaPOS untuk operasional dan HR usaha sendiri.
- Keputusan: gunakan SagaWork sebagai mesin HR dalam SagaPOS; target usaha sendiri menggantikan rencana pilot eksternal. Kopi Saga F&B mengikuti prioritas operasional task POS terbaru; dukungan Saga Studio tidak otomatis mengganti atau memperluas prioritas tersebut.
- Alasan: owner dan staf mengakses operasional serta HR dalam aplikasi yang sama dan memakai kembali fondasi workforce.
- Alternatif: dua aplikasi pengguna yang terpisah tidak menjadi pengalaman akhir yang dipilih. Pemisahan database teknis tetap diperbolehkan.
- Dampak: koordinasi implementasi antar-task, identitas/permission eksplisit, PostgreSQL POS dan MySQL workforce, program 36 sprint dengan acceptance bertahap. Payroll/performance tidak diaktifkan otomatis. Scope/admission pilot lama pada DEC-105 diganti; data nyata/perangkat/finance tetap membutuhkan acceptance baru.
- Dokumen terkait: [SagaWork Product](products/sagawork/PRODUCT.md), [SagaWork Dossier](products/sagawork/DOSSIER.md), [SagaOPS Product](products/sagaops/PRODUCT.md), [Gaps](GAPS.md).

## DEC-189 - Workspace SagaWork menerima pin Google Maps yang tervalidasi

- Tanggal: 2026-09-05.
- Klasifikasi/status: CONFIRMED, aktif; pemberi keputusan Andreas.
- Keputusan: HR dapat menempel tautan pin Google Maps untuk mengisi koordinat Workspace, lalu memeriksa pin, radius, serta jarak/akurasi perangkat sebelum menyimpan.
- Alasan: menurunkan kesalahan input koordinat dan membuat setup geofence lebih mudah dipahami operator.
- Alternatif: salin latitude/longitude manual tetap dapat dipakai sebagai fallback, bukan jalur utama.
- Dampak: hanya host HTTPS allowlisted dan redirect yang tervalidasi ulang yang diterima; hasil resolver tidak otomatis mengaktifkan Workspace atau menggantikan review HR.
- Dokumen terkait: [SagaWork Product](products/sagawork/PRODUCT.md), [SagaWork Dossier](products/sagawork/DOSSIER.md), [SagaWork Changelog](products/sagawork/CHANGELOG.md).

## DEC-188 - Akses Staff SagaWork dibuat HR dengan password awal

- Tanggal: 2026-09-05.
- Klasifikasi/status: CONFIRMED, aktif; pemberi keputusan Andreas.
- Keputusan: HR membuat akses Staff dari record staf dan menyerahkan kode perusahaan, Employee ID, serta password awal; Staff wajib mengganti password tersebut sebelum sesi pertama. Flow Staff tidak memakai OTP atau invitation link.
- Alasan: lebih sederhana untuk tim pilot kecil dan sesuai pola operasional HR yang membuat akun staf.
- Alternatif: self-signup, OTP, serta invitation link tidak dipakai pada flow Staff pilot; privileged HR/Owner reguler tetap memakai kontrol MFA terpisah.
- Dampak: password awal sekali tampil, berumur 72 jam, tidak disimpan plaintext, dan reset mencabut seluruh sesi lama. Akun trial tetap tidak boleh dipromosikan menjadi akun pilot.
- Dokumen terkait: [SagaWork Product](products/sagawork/PRODUCT.md), [SagaWork Dossier](products/sagawork/DOSSIER.md), [SagaWork Changelog](products/sagawork/CHANGELOG.md), [DEC-103](#dec-103---sagawork-memakai-no-otp-staff-auth-dan-phased-synthetic-deployment).

## DEC-187 - Saga POS memakai PostgreSQL pada VPS dengan staging privat

- Tanggal: 2026-09-05.
- Klasifikasi/status: CONFIRMED, aktif; pemberi keputusan Andreas.
- Keputusan: pertahankan PostgreSQL, gunakan VPS existing untuk environment Saga POS terisolasi; domain menyusul.
- Alasan: selaras dengan kontrak durable PostgreSQL existing dan memungkinkan pembuktian integrasi sebelum exposure publik.
- Alternatif MySQL sebelumnya diganti oleh instruksi PostgreSQL terbaru; tidak dilakukan migrasi lintas engine.
- Dampak: private synthetic staging deployed pada source `a9d500722f3451aaf6f792f247c3fe5328b3b7ce`. Ini bukan izin transaksi nyata atau penerimaan operasional.
- Dokumen terkait: [SagaOPS](products/sagaops/PRODUCT.md), [Dossier](products/sagaops/DOSSIER.md).
- Gate tersisa: identity/session, durable parity, provider/member, hardware, offsite recovery, TLS/domain, UAT dan release approval.

## Tujuan

Menyimpan keputusan penting founder dan governance secara append-only agar
perubahan keputusan dapat ditelusuri oleh manusia maupun AI agent.

## Konteks

Dokumen ini hanya memuat informasi berstatus `CONFIRMED`. Usulan berada sebagai
`PROPOSAL`; informasi belum jelas berada di [GAPS](GAPS.md). Keputusan lama
tidak dihapus ketika berubah: statusnya menjadi `DEPRECATED` dan menunjuk ID
keputusan pengganti.

## Aturan ID dan lifecycle

- ID menggunakan format `DEC-001`, `DEC-002`, dan seterusnya.
- ID tidak digunakan ulang.
- Keputusan baru berstatus `CONFIRMED`.
- Keputusan yang diganti berstatus `DEPRECATED`.
- Field “Alternatif” bukan keputusan aktif.
- Implementasi keputusan tetap memerlukan source/release evidence.

## DEC-186 - Preview kartu memakai carousel dan kartu aktif tetap stabil

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-05 |
| Topik | Pemilihan desain Saga Member Card |
| Keputusan | Pilih tema untuk menampilkan desain A di bawahnya; geser berulang A sampai E dan kembali A. Kartu aktif di atas hanya berubah setelah Ganti ke desain ini ditekan. |
| Alasan | Andreas menginginkan browsing visual dengan geser dan pemisahan jelas dari kartu yang sedang dipakai. |
| Alternatif | Grid pilihan desain dengan tap; preview menggantikan kartu utama. |
| Dampak | Carousel preview, navigasi keyboard, dan explicit apply; unduhan dan spotlight tetap memakai kartu aktif. |
| Pemberi keputusan | Andreas |
| Status | CONFIRMED |
| Dokumen terkait | products/saga-platform/PRODUCT.md, products/saga-platform/CHANGELOG.md |

## DEC-185 - Rute Hari Saga memisahkan preview, konfirmasi, dan progres lokal

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-05 |
| Topik | Planner lintas Coffee dan Studio pada Jelajah public dummy Saga Member |
| Keputusan | Pengguna memilih urutan Coffee ke Studio atau Studio ke Coffee sebagai preview, lalu harus mengonfirmasi sebelum rute aktif berubah. Rute aktif memakai timeline dua langkah yang membuka Rencana Mampir dan Brief Pocket yang sudah ada; kembali ke Jelajah mengarahkan CTA ke langkah belum selesai. State memory-only dan reset/reload tidak boleh dianggap booking, transaksi, atau progres nyata. |
| Alasan | Jelajah memerlukan pengalaman lintas tenant yang terasa berguna dan berkelanjutan, tetapi public dummy harus tetap jujur serta tidak mengklaim persistence atau transaksi yang belum tersedia. |
| Alternatif | Mengubah rute langsung saat radio dipilih; membuat booking palsu; menyimpan progres di localStorage/backend; menambah dependency planner baru. |
| Dampak | Main `12e578e4cf7ca02326c5cf3bcc7ee65a9c2ed551`, PR #59, dan deployment `dpl_CduvhAn3kkzC9M3JJzmSJ7qkfn3a` menyediakan planner aksesibel tanpa backend, provider, persistence, atau dependency baru. Emoji Akses cepat tetap tanpa kotak internal. |
| Pemberi keputusan | SAGADEVS Product/UX/UI/Frontend/QA/Security review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-184 - Target Reward aktif tersambung ke Beranda dan kembali dari Quest

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-05 |
| Topik | Continuity target Reward pada Beranda public dummy Saga Member |
| Keputusan | Bila satu target Reward valid aktif, slot kelanjutan generik Beranda diganti dengan ringkasan target, gap Points, meter aksesibel, dan CTA Quest. Quest yang dibuka dari sana tetap berada dalam hierarchy Beranda dan kembali dengan target serta fokus pulih. State tetap memory-only, hilang saat reload, dan Quest demo tidak mengubah saldo. |
| Alasan | Target V40 kehilangan konteks ketika pengguna kembali ke Beranda; continuity lintas Reward, Beranda, dan Quest diperlukan tanpa menambah persistence atau klaim progres nyata. |
| Alternatif | Menambah kartu kedua; mempertahankan slot generik; menyimpan target di localStorage/backend; mengubah saldo setelah Quest demo. |
| Dampak | Main `72f38f1349903f1b9a6c80facbd617f27bbc920f`, PR #58, dan deployment `dpl_8hnbG6VkzVKpeCTQkzdyna3JE2Kq` menyediakan Home Reward Loop aksesibel tanpa backend, storage, provider, atau dependency baru. Emoji Akses cepat tetap tanpa kotak internal. |
| Pemberi keputusan | SAGADEVS Product/UX/UI/Frontend/QA/Security review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-183 - Reward Target Saga Member bersifat memory-only dan tidak mengubah saldo

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-05 |
| Topik | Continuity reward belum cukup Points pada public dummy Saga Member |
| Keputusan | Pengguna boleh memilih satu reward berstatus Points tidak cukup sebagai target, melihat saldo, kekurangan dan meter, lalu menuju Quest atau menghapus target. State hanya hidup di memori tab, hilang saat reload, dan tidak mengubah saldo atau membuka reward nyata. |
| Alasan | Reward terkunci sebelumnya menjadi dead-end; public dummy membutuhkan tujuan yang dapat dicoba tanpa menciptakan persistence, transaksi, atau klaim progres nyata. |
| Alternatif | Tombol mati tanpa tindak lanjut; localStorage; mutasi saldo dummy; backend/provider baru; klaim reward atau quest nyata. |
| Dampak | Main `14dba0de07fcafe0d6e08aa4a4c1b02f81005a5f`, PR #57, dan deployment `dpl_EFcJdeE7pLCxuZGR8u7hrynGYMjv` menyediakan Reward Target aksesibel tanpa backend, storage, atau provider. Emoji Akses cepat tetap tanpa kotak internal. |
| Pemberi keputusan | SAGADEVS Product/UX/UI/Frontend/QA/Security review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-182 - Brief Pocket Studio Saga Member bersifat memory-only dan jujur

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-05 |
| Topik | Continuity Studio pada public dummy Saga Member |
| Keputusan | Entry Studio membuka detail berfoto nyata dan Brief Pocket. Pengguna memilih tujuan personal, produk, atau bareng, meninjau tiga arahan foto, lalu boleh mengonfirmasi, mengedit, dan menuju checklist. State hanya hidup di memori tab, hilang saat reload, dan tidak boleh disebut booking. |
| Alasan | Entry Studio sebelumnya belum memberi tugas lanjutan yang jelas; public dummy memerlukan pengalaman yang dapat dicoba tanpa menciptakan booking, persistence, atau klaim operasional palsu. |
| Alternatif | CTA tanpa tujuan; formulir booking palsu; localStorage; backend/provider baru; klaim jadwal, harga, ketersediaan, atau layanan nyata. |
| Dampak | Main `8019eaf550bb6eb1c8e620e5372f2cf1ab782cd5`, PR #56, dan deployment `dpl_296rvEny9sGj3DfoeJejRqFMLmuV` menyediakan Studio Brief Pocket aksesibel tanpa backend, storage, atau provider. Emoji Akses cepat tetap tanpa kotak internal. |
| Pemberi keputusan | SAGADEVS Product/UX/UI/Frontend/QA/Security review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-181 - Rencana Mampir Saga Member bersifat memory-only dan jujur

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-05 |
| Topik | Continuity Coffee detail pada public dummy Saga Member |
| Keputusan | Satukan entry Coffee dari banner, Akses cepat, dan Jelajah ke detail outlet. Pengguna boleh memilih slot waktu dan mengonfirmasi Rencana Mampir, tetapi state hanya hidup di memori tab, hilang saat reload, dan tidak boleh disebut reservasi. |
| Alasan | Entry Coffee sebelumnya menjadi dead-end; public dummy perlu memberi langkah lanjutan yang dapat dicoba tanpa menciptakan klaim operasional, transaksi, atau persistence palsu. |
| Alternatif | CTA tanpa tujuan; formulir reservasi palsu; penyimpanan localStorage; backend/provider baru; klaim jam buka, jarak, stok, atau ketersediaan nyata. |
| Dampak | Main `1791e0319b1dc36d6b40f61e2e4a3b78cfd5c7a5`, PR #55, dan deployment `dpl_wT3spJ7gRBymCnANKwR4MuvFXweQ` menyediakan detail Coffee, pilihan waktu aksesibel, konfirmasi/edit, dan handoff Quest tanpa backend, storage, atau provider. |
| Pemberi keputusan | SAGADEVS Product/UX/UI/Frontend/QA/Security review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-180 - Emoji Akses cepat Saga Member tidak memakai fixed alignment box

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-05 |
| Topik | Ukuran dan wadah emoji pada kartu Akses cepat Saga Member |
| Keputusan | Tampilkan Coffee, Studio, Reward, dan Quest sebagai glyph emoji berukuran natural tanpa fixed width/height, padding, background, border, radius, atau shadow pada elemen emoji. Area sentuh dan alignment grid tetap menjadi tanggung jawab kartu induk. |
| Alasan | Andreas menegaskan emoji tidak perlu memiliki kotak di dalam kartu; fixed alignment box yang tidak terlihat juga tidak diperlukan. |
| Alternatif | Mempertahankan ruang alignment 42/38 px dari DEC-170; memakai inner box berwarna; mengganti emoji dengan Feather. |
| Dampak | Main `cd5bd4bcc5ce0bf836aad72f3a4dd02ae6c97842` dan deployment `dpl_GXQ4dDBK7YxehDZ3WoRDu8KN3V5f` memakai glyph natural, mempertahankan target sentuh kartu, dan lulus lima viewport tanpa overflow. Backend/provider/data nyata tetap OFF. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-179 - Promosi install Saga Member menunggu engagement dan capability

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-05 |
| Topik | Discoverability instalasi PWA di Beranda Saga Member public dummy |
| Keputusan | Tampilkan satu install nudge inline di Beranda hanya setelah dua perpindahan route dan hanya bila prompt Chromium tersedia atau iPhone Safari memiliki jalur manual. Capability sebelum engagement tidak boleh merender ulang Beranda atau menggeser fokus. Dismiss berlaku pada memori tab, prompt one-use dan gesture-only, serta browser unsupported/iOS non-Safari tidak mendapat CTA palsu. |
| Alasan | Pusat Instalasi V35 jujur tetapi hanya dapat ditemukan dari Profil; promosi pada arrival akan mengganggu tugas utama Beranda. |
| Alternatif | Banner install pada page load; CTA selalu aktif; modal; persistence lintas sesi; library atau telemetry baru. |
| Dampak | Main `9a5393d73bdc7b459d5522991da94a955b6f692d` dan deployment `dpl_AnBsZh4DKwh26ejsZdT5zMixHwqb` menambahkan nudge post-engagement, iOS handoff, status aksesibel, cache v50, dan acceptance tanpa backend/provider baru. |
| Pemberi keputusan | SAGADEVS Product/UX/UI/Frontend/QA/Security review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-178 - Instalasi Saga Member memakai capability progresif yang jujur

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-05 |
| Topik | Instalasi PWA Saga Member public dummy |
| Keputusan | Sediakan Pusat Instalasi dari Profil. Tombol install hanya aktif setelah browser menangkap `beforeinstallprompt` dan hanya dijalankan setelah gesture pengguna; status installed memakai `appinstalled` dan standalone display mode. iPhone Safari memperoleh panduan manual empat langkah. Browser yang belum mendukung tetap mendapat penjelasan, bukan CTA palsu. |
| Alasan | Instalasi perlu terasa native dan mudah ditemukan tanpa menjanjikan capability yang tidak tersedia pada browser atau mengaktifkan backend/provider nyata. |
| Alternatif | Memanggil prompt saat page load; menampilkan tombol install yang tidak bekerja; menyamakan alur iOS dan Chromium; menambah library eksternal. |
| Dampak | Main `bb7ed733e4481bf7b0c9391c507a2c2d30bd4ede` dan deployment `dpl_BwnL5PA2QqsosvMTbdpZVcLNuBog` menambahkan install concierge, metadata/icon PWA, panduan iPhone, offline cache, dan contrast hardening tanpa request backend. |
| Pemberi keputusan | SAGADEVS Product/UX/Frontend/QA/Security review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-177 - Privasi public dummy memakai pusat data browser-only

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-05 |
| Topik | Transparansi, export, dan reset data Saga Member public dummy |
| Keputusan | Sediakan Pusat Data Demo dari Profil yang menginventaris data contoh dan lokasi penyimpanannya. Export harus dibuat di browser tanpa identitas, session, provider, credential, atau token. Reset harus meminta konfirmasi, memilih Batal sebagai fokus awal, dan hanya membersihkan perubahan demo lokal. |
| Alasan | Panel privasi lama menyiratkan proses backend tetapi tidak memberi pengguna gambaran konkret tentang data demo atau kendali yang aman. |
| Alternatif | Mempertahankan panel details; meniru permintaan ekspor server; menghapus state tanpa konfirmasi; memasukkan identitas demo ke file export. |
| Dampak | Main `bb8307c1ee359a2c340ccbf3b4f9af388798b35d` dan deployment `dpl_2HGvjcGmgAAp14CZvQAcYZtAFvjy` menambahkan route, export, dialog reset, focus recovery, dan cache offline tanpa request backend atau penghapusan akun. |
| Pemberi keputusan | SAGADEVS Product/UX/Security review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-176 - Preferensi notifikasi public dummy bersifat memory-only

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-05 |
| Topik | Kendali kategori kabar dan jam tenang Saga Member |
| Keputusan | Sediakan route Notifikasi dari Profil dengan native switch untuk Aktivitas akun, Reward & Quest, dan Cerita & promo; radio untuk jam tenang; preview Inbox; state semua-off; serta pemulihan default. Perubahan berlaku langsung hanya selama tab terbuka. Push provider dan permission prompt tetap OFF. |
| Alasan | Member membutuhkan kendali yang jelas atas kabar in-app, tetapi persistence atau permission prompt akan memberi klaim palsu sebelum backend dan provider diotorisasi. |
| Alternatif | Tombol simpan tanpa backend; localStorage persisten; mengaktifkan Push; menyembunyikan state semua-off; menjadikan setting bagian dari halaman Profil yang padat. |
| Dampak | Main `cda26b0aa5291cd00003f56d3377a9de4219b441` dan deployment `dpl_7kv65g8maCeT8mEq2t6HnWNQwKi3` menambahkan preferensi aksesibel, live preview, dan recovery tanpa request backend atau storage write. |
| Pemberi keputusan | SAGADEVS Product/UX/Security review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-175 - Reward Passbook public dummy menyediakan recovery lab

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Empty, error, loading, dan recovery Reward Passbook Saga Member |
| Keputusan | Sediakan disclosure khusus public dummy untuk memperagakan kondisi `Aktif`, `Kosong`, dan `Gangguan`. Empty state harus menuju katalog; retry harus memberi loading segera, memulihkan reward aktif, dan membatalkan timer secara recoverable jika pengguna berpindah halaman. State hanya hidup dalam memori tab. |
| Alasan | Passbook V31 sudah memperjelas kepemilikan reward, tetapi tim belum dapat menguji failure/recovery dari UI dan empty state belum memiliki jalan keluar. |
| Alternatif | Mengubah fixture source setiap pengujian; menyimpan scenario di browser storage; menghubungkan backend sebelum otorisasi; membiarkan loading tertinggal setelah navigasi. |
| Dampak | Main `e1c54a6a6ea4bc2a3766af516fc17911e3ff9c37` dan deployment `dpl_5837edXEQ5NRDfTpuPcGv318f6aB` menambahkan recovery lab, live feedback, fokus kontekstual, target 44 px, serta stale-timer protection tanpa mengubah saldo 128 atau mengirim request backend. |
| Pemberi keputusan | SAGADEVS Product/UX/Security review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-174 - Reward milik pengguna disusun sebagai Reward Passbook

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Hierarki reward aktif dan riwayat Saga Member |
| Keputusan | Tampilkan reward milik pengguna sebagai `Reward Passbook`: satu pass aktif dominan dengan status, expiry, referensi demo tersamarkan, progres tiga tahap, dan CTA dialog; pisahkan reward terminal ke riwayat dengan alasan penyelesaian tanpa CTA. Status unknown atau expired harus gagal aman ke riwayat. |
| Alasan | Daftar datar sebelumnya belum membedakan reward yang siap dipakai dari reward selesai sehingga keputusan berikutnya kurang jelas. |
| Alternatif | Mempertahankan daftar datar; memberi CTA pada seluruh status; menyimpan pass ke backend sebelum integrasi nyata aktif. |
| Dampak | Main `1ce0242239cef53234bee58b73c2f99e97ea03c3` dan deployment `dpl_BPs9noWMA1cZUVirdDPmNP5nvgcu` menambahkan passbook, dialog native aksesibel, dan history terminal tanpa mengubah saldo 128 atau mengirim request backend. |
| Pemberi keputusan | SAGADEVS Product/UX review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-173 - Penukaran Reward demo menghasilkan Reward Pocket

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Kejelasan hasil penukaran dan handoff crew Saga Member |
| Keputusan | Penukaran Reward eligible membuat satu `Reward Pocket` yang hidup selama tab aktif. Pocket memuat reward, biaya Points, referensi demo tersamarkan, dan langkah crew; CTA membuka dialog native berlabel `DEMO / TIDAK BERLAKU UNTUK TRANSAKSI`. Pembatalan harus reversible dan refresh menghapus state. |
| Alasan | Toast sementara tidak cukup menjelaskan apa yang diperoleh pengguna atau langkah berikutnya, sedangkan backend dan transaksi nyata belum boleh diaktifkan. |
| Alternatif | Mempertahankan toast; menyimpan voucher di localStorage; menghubungkan penukaran nyata; menampilkan QR/kode yang menyerupai alat bayar. |
| Dampak | Main `64da605fe707b44f6ebf781e7c17250f10a8026e` dan deployment `dpl_3q6jh5d7apx4NgiBgYmJFVHqQMEL` menambahkan pocket memori-tab, dialog crew, focus recovery, dan cancellation tanpa mengubah saldo 128 atau mengirim request backend. |
| Pemberi keputusan | SAGADEVS Product/UX review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-172 - Identifikasi Saga Member ditempatkan sebelum katalog Kiosk

| Field | Isi |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Urutan identifikasi Member dan personalisasi Kiosk Saga POS |
| Keputusan | Setelah pelanggan memilih Dine In atau Takeaway, Kiosk menampilkan pilihan identifikasi Saga Member melalui capability NFC atau Member Code sebelum membuka katalog. Member tervalidasi mendapat sapaan, rekomendasi dari produk aktif, dan kategori `Untukmu`; guest tetap dapat lanjut tanpa akun. |
| Alasan | Identitas lebih awal memungkinkan rekomendasi relevan sebelum pelanggan memilih menu dan menghindari interupsi Member setelah cart selesai. |
| Alternatif yang dipertimbangkan | Mempertahankan Member setelah cart; meminta Member saat welcome; memblokir guest sampai identitas berhasil. |
| Dampak | Flow/progress Kiosk berubah menjadi lima tahap, resolver Member harus public-safe, raw credential tidak boleh dipersistenkan ke draft, dan NFC harus menunjukkan status unavailable sampai hardware/UAT nyata tersedia. Payment authority, harga server, promo, dan canary tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / IMPLEMENTED / PUBLIC_DEMO_DEPLOYED / MEMBER_SESSION_RECOVERY_ACTIVE / MEMBER_LOCAL_FIXTURE / NFC_NOT_RUN / PRODUCT_PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`; runtime source `172c56a1435196e2edf46d6348884b33094c1ac9`, deployment `dpl_H4Pqewf4wL46PZWTqEbpwUgKD8Mb` |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Dossier](products/sagaops/DOSSIER.md), [SagaOPS Changelog](products/sagaops/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-171 - Quest Saga Member menjadi journey simulasi yang dapat diulang

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Hierarchy, feedback, dan ketercobaan halaman Quest Saga Member |
| Keputusan | Ubah detail Quest menjadi journey tiga milestone dengan progres determinate, syarat kunjungan eksplisit, simulasi lokal sampai completion, CTA Reward demo, dan reset. State simulasi hanya hidup dalam memori tab dan tidak boleh mengubah saldo atau memanggil backend. |
| Alasan | Halaman sebelumnya terlalu polos dan hanya menampilkan angka, progress bar, paragraf, serta CTA Coffee; pengguna belum dapat memahami atau mencoba siklus Quest secara utuh. |
| Alternatif | Mempertahankan kartu statis; membuat progres persisten di browser; menghubungkan transaksi nyata sebelum backend diaktifkan. |
| Dampak | Main `8fadccbf96665701b2ecf1fb98a98a762ccdde65` dan deployment `dpl_57MXHh67m11Pr6twjpyMRTGcDD4V` menerapkan presenter fail-closed, milestone, live status, motion aman, dan UAT lintas mobile. Backend/provider/data nyata tetap OFF. |
| Pemberi keputusan | SAGADEVS Product/UX review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-170 - Emoji Akses cepat Saga Member tanpa kotak kecil

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Presentasi emoji pada kartu Akses cepat Saga Member |
| Keputusan | Tampilkan emoji Coffee, Studio, Reward, dan Quest secara langsung tanpa background, border, radius, shadow, atau warna wadah per-kategori. Pertahankan ruang alignment tak terlihat dan target sentuh pada kartu utama. |
| Alasan | Andreas menilai kotak kecil di dalam kartu membuat emoji terasa berlapis dan meminta presentasi yang lebih ringan. |
| Alternatif | Mempertahankan kotak berwarna; menghapus ruang alignment; mengganti emoji dengan Feather. |
| Dampak | Main `7c72ebdbbb3088820dcbb56fcc1df3f9b90fd477` dan deployment `dpl_HzgJW5FataWqGqL6qsJuyJio8AeX` menghapus seluruh permukaan visual wadah emoji, mempertahankan alignment 42/38 px, dan menjaga target kartu minimal 44 px. Backend/provider/data nyata tetap OFF. |
| Pemberi keputusan | Andreas |
| Status | `DEPRECATED` oleh `DEC-180`; riwayat V28 tetap dipertahankan |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-169 - QRIS yang melewati countdown harus masuk handoff server

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Anti-double-payment dan recovery P08-P09 |
| Keputusan | Saat countdown QRIS mencapai `00:00`, tutup visual QR dan lakukan tepat satu status check authoritative; client tidak boleh menetapkan status payment terminal. |
| Alasan | Polling production berhenti setelah enam percobaan. Tanpa handoff, QR tetap terlihat dan label mengaku mengecek meski tidak ada request baru, sehingga pelanggan berisiko scan ulang. |
| Alternatif | Membiarkan QR terlihat; mengulang polling tanpa batas; menetapkan expired dari jam client; hanya menyediakan tombol manual. |
| Dampak | Exact source `1c383ef861b706728a0d712a02c0a9bda7596d17` aktif melalui deployment `dpl_CF5mvsKEMD7QsYhNhTDxLPvy65aN`; P08 memblokir rescan dan P09 tetap bergantung pada server truth. |
| Pemberi keputusan | SAGADEVS Product/UX/Security review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / KIOSK_PUBLIC_DEMO_PRODUCTION_DEPLOYED / PRODUCT_PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `products/sagaops/CHANGELOG.md` |

## DEC-168 - Booking manual mendukung nominal DP custom

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Fleksibilitas DP booking manual SagaBook |
| Keputusan | Pertahankan bayar lunas dan DP 50%, lalu tambahkan DP custom sebagai nominal Rupiah exact agar operator dapat mencatat kesepakatan customer di bawah atau di atas 50%. |
| Alasan | Nominal DP operasional tidak selalu tepat 50%; pencatatan harus tetap berada dalam workflow dan ledger SagaBook. |
| Alternatif | Memaksa DP 50%; memasukkan pembayaran sebagai catatan bebas; memakai persentase custom di browser. |
| Dampak | Source `1dd3c54f247c9463f51e8d7e0d678cc5eb50dd4c` menyediakan input nominal dengan validasi total server dan memakai engine installment existing tanpa migration baru. Production belum berubah. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagabook/PRODUCT.md`, `products/sagabook/DOSSIER.md`, `products/sagabook/CHANGELOG.md`, `products/sagabook/FEATURE_COVERAGE_LEDGER.md` |

## DEC-167 - Beranda Saga Member memberi satu langkah lanjutan kontekstual

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Hierarchy tindakan utama Beranda Saga Member |
| Keputusan | Setelah Akses cepat, tampilkan satu kartu `Lanjutkan dari sini` yang memilih langkah paling relevan dengan urutan quest aktif, booking terkonfirmasi, reward eligible, lalu Jelajah. |
| Alasan | Beranda perlu membantu pengguna mengambil keputusan berikutnya tanpa menambah deretan kartu yang bersaing atau menyembunyikan konteks progres. |
| Alternatif | Tidak memberi rekomendasi; menampilkan seluruh rekomendasi sekaligus; mengubah urutan berdasarkan data nyata sebelum backend aktif. |
| Dampak | Main `71b12cbdbbb9248f75fbce1a0ea3c0c486561f69` dan deployment `dpl_9f8jfjtWT91is9F1Rqbfh6VztSgz` menerapkan satu kartu keputusan dengan progressbar aksesibel, CTA 44 px, input defensif, dan label data contoh. Runtime tetap dummy; backend/provider/data nyata tetap OFF. |
| Pemberi keputusan | SAGADEVS Product/UX review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-166 - Perubahan Kiosk tervalidasi langsung dideploy ke public demo

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Default delivery perubahan Saga POS Kiosk |
| Keputusan | Setelah source dipush dan seluruh gate relevan hijau, deploy perubahan Kiosk ke stable Vercel agar Andreas dapat memeriksa dari HP. |
| Alasan | Andreas memakai HP sebagai perangkat review dan meminta hasil Kiosk tidak berhenti pada validasi lokal. |
| Alternatif | Berhenti pada local validated; hanya membuat preview; menunggu permintaan deploy terpisah setiap perubahan. |
| Dampak | Exact source `16ae7940be06dee154df5ef8ecd0ff04118d4b78` aktif melalui deployment `dpl_7mhsBWhDk2fM8Kv34YWRWePdSLRc`. Otorisasi ini tidak mengaktifkan gateway nyata, promo, canary, transaksi nyata, atau surface operator. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / KIOSK_PUBLIC_DEMO_PRODUCTION_DEPLOYED / PRODUCT_PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `products/sagaops/CHANGELOG.md` |

## DEC-165 - Ruang kanan header Kiosk diisi konteks kategori

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Hierarchy dan pemanfaatan ruang P03 Kiosk |
| Keputusan | Gunakan header dua kolom selebar konten: judul di kiri serta kategori aktif, jumlah menu, dan panduan kontekstual di kanan. |
| Alasan | Andreas menilai sisi kanan heading kosong dan meminta komposisi lebih menarik sekaligus tetap menjelaskan menu. Informasi kontekstual memberi fungsi nyata tanpa menambah ornamen atau langkah. |
| Alternatif | Memperbesar judul saja; menambah ilustrasi dekoratif; mempertahankan batas lebar 820 px. |
| Dampak | Source `16ae7940be06dee154df5ef8ecd0ff04118d4b78` mengurangi right gap 1080 px dari 148 menjadi 0 px, mempertahankan header ringkas pada dua viewport, dan tidak mengubah price/payment truth. Public deployment belum berubah. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `products/sagaops/CHANGELOG.md` |

## DEC-164 - Akses cepat Saga Member memakai emoji semantik

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Bahasa visual kartu Akses cepat Beranda Saga Member |
| Keputusan | Gunakan Coffee `☕`, Studio `📸`, Reward `🎁`, dan Quest `🎯` pada empat kartu Akses cepat. Prioritaskan Apple Color Emoji, sediakan fallback emoji sistem, dan pertahankan Feather untuk ikon sistem serta navbar. |
| Alasan | Andreas meminta shortcut terasa lebih langsung, ekspresif, dan mudah dikenali tanpa menambah aset atau kompleksitas. |
| Alternatif | Mempertahankan seluruh ikon Feather; memakai aset PNG emoji; memaksakan glyph Apple pada semua platform melalui aset eksternal. |
| Dampak | Main `ddfeebc9f9629d7e2bd8c862e1bc505bcd09d8fc` dan deployment `dpl_9Y5i6hKUeFUQA44zYCWR6eiUc473` menerapkan empat emoji dekoratif, label aksesibel, kotak 42/38 px, dan target sentuh minimal 44 px. Bentuk glyph mengikuti OS pengguna; backend/provider/data nyata tetap OFF. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-163 - Bootstrap session Kiosk harus atomik

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Reliability dan latency session Kiosk |
| Keputusan | Satukan create/resume session, snapshot, CSRF, dan force-fresh rotation dalam satu POST same-origin. Pertahankan endpoint lama hanya untuk kompatibilitas. |
| Alasan | Sequence tiga request menghasilkan expected 401 pada first load, sedangkan reset dua request berisiko jatuh pada instance serverless berbeda. |
| Alternatif | Tetap mentoleransi 401; menyimpan session di client; memindahkan payment truth ke browser. |
| Dampak | Exact source `410ad19b1641dc47e84c86dc0b8324082d01083b` menurunkan first load 3→1 request, reset 2→1 request, dan failed response 1→0 tanpa mengubah server-owned price/payment. Public deployment belum berubah. |
| Pemberi keputusan | SAGADEVS Product/Engineering review dalam mandat heartbeat Andreas |
| Status | `CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `products/sagaops/CHANGELOG.md` |

## DEC-162 - Label aktif Saga Member mengambang di atas navbar ringkas

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Struktur bottom navigation mobile Saga Member |
| Keputusan | Navbar tetap pendek dan icon-only. Kotak aktif hanya mengelilingi ikon, sedangkan nama menu tampil dalam badge kecil terpisah di atas navbar ketika tujuan tersebut aktif. |
| Alasan | Andreas mengoreksi bahwa label tidak boleh menjadi baris internal yang menambah tinggi navbar; hierarchy harus tetap satu baris ikon dengan label kontekstual mengambang. |
| Alternatif | Label aktif berada di dalam navbar; semua label selalu terlihat; ikon aktif diperbesar bersama teks. |
| Dampak | Main `9a3661781158723b43da2bcb6e1960b4edad607a` dan deployment `dpl_5295PJjEdxDbheZV6yZHareHWr2Q` menerapkan navbar maksimal 60 px, badge 28 px di atas bar, ikon 22 px, indikator 42 px, tombol 48 px, serta UAT semua rute. Backend/provider/data nyata tetap OFF. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-161 - Saga POS Kiosk dideploy sebagai public simulator demo

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Public delivery Saga POS Kiosk |
| Keputusan | Deploy Kiosk ke stable Vercel URL sebagai public demo dengan QRIS simulator; jangan aktifkan gateway, promo, canary, atau transaksi nyata pada release ini. |
| Alasan | Andreas meminta project dapat dibuka melalui link publik, sementara batas payment truth dan kesiapan outlet harus tetap aman dan eksplisit. |
| Alternatif | Menahan seluruh deploy sampai durable production tersedia; mengaktifkan payment nyata pada public demo; memublikasikan seluruh operator surface. |
| Dampak | Exact runtime `7fc4ff483b053db904511f8ae2106ce34ef975e8` aktif melalui deployment `dpl_66feChVVoBJnFbtMRZ5ofmuAVWK6` pada `https://saga-pos-kiosk.vercel.app/kiosk`. Surface publik Kiosk-only, state ephemeral, dan `BUSINESS_READY=false`. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / PUBLIC_DEMO_ACTIVE / OUTLET_PRODUCTION_NOT_ACTIVATED / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `products/sagaops/CHANGELOG.md` |

## DEC-160 - Bottom navigation Saga Member memakai ikon dengan label aktif

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Hierarki visual bottom navigation mobile Saga Member |
| Keputusan | Tampilkan ikon saja pada menu nonaktif. Label hanya muncul di atas ikon yang aktif; seluruh Feather icon wajib sama tinggi dan sejajar dengan distribusi jarak merata. |
| Alasan | Navbar lama menampilkan lima label sekaligus sehingga terasa padat dan mengurangi fokus pada tujuan aktif. |
| Alternatif | Mempertahankan semua label; memakai label di bawah ikon; membesarkan menu aktif hingga mengubah jarak antaritem. |
| Dampak | Main `f19bf3e2f0cd77d0a94af1021668aa342dc05feb` dan deployment `dpl_Cs4Uwe6CM8J6k7BRybdWrbEFxoad` menerapkan ikon 22x22 px, label aktif 12 px, indikator 42 px, target sentuh minimal 44 px, dan accessible name pada public dummy. Backend/provider/data nyata tetap OFF. |
| Pemberi keputusan | Andreas |
| Status | `DEPRECATED / REPLACED_BY_DEC-162` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-159 - P03 Saga POS memakai fixed touch canvas dan equal-height categories

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Ownership scroll dan ukuran kategori Kiosk portrait |
| Keputusan | Kunci seluruh halaman P03 ke viewport fisik. Hanya panel kategori dan product grid yang boleh digeser dengan sentuhan. Seluruh kartu kategori pada breakpoint yang sama wajib memiliki tinggi identik; foto boleh mengecil atau terpotong di dalam frame tanpa mengubah ukuran kartu. |
| Alasan | Kiosk adalah perangkat touch-screen; document scroll membuat layar terasa seperti web biasa, menggeser header/dock, dan card tidak seragam mengganggu pemindaian menu. |
| Alternatif | Mempertahankan document scroll; hanya memberi scroll pada rail kategori; membiarkan tinggi card mengikuti rasio foto. |
| Dampak | Source `5568c2f26da6668a60c0c2120740395b4a542ec6` menerapkan dynamic viewport height, internal touch scroll/containment, pemulihan posisi dua panel, serta card 132/124/118 px. Production dan payment tidak berubah. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `products/sagaops/CHANGELOG.md` |

## DEC-158 - Pemilihan desain Saga Member Card memakai preview lalu apply

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | State model pemilihan desain Saga Member Card |
| Keputusan | Pertahankan satu kartu aktif. Navigasi kategori/tema dan pemilihan varian hanya memperbarui preview; kartu aktif baru diganti setelah pengguna menekan `Ganti ke desain ini`. Dialog Pass dan ekspor PNG harus selalu memakai kartu aktif sampai apply. |
| Alasan | Pengguna perlu bebas membandingkan desain tanpa perubahan tidak sengaja pada identitas member yang sedang dipakai. |
| Alternatif | Mengganti kartu aktif langsung saat kategori atau varian disentuh; menyimpan setiap preview ke local storage; memakai preview pada dialog dan unduhan. |
| Dampak | Main `81e89e6b361277fda5370e51749e3bcc62f8cf3d` dan deployment `dpl_BgEheE2Ue2fnGp8WJj9S9zv8roWp` menerapkan dua state eksplisit, penanda `Preview`/`Dipakai`, CTA apply, persistence, dan parity dialog/export pada public dummy. Backend/provider/data nyata tetap OFF. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-155 - Beranda Saga Member memakai banner editorial foto penuh

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Arah visual carousel Beranda Saga Member |
| Keputusan | Jadikan referensi banner coffee editorial Andreas sebagai arah aktif: format pendek dan lebar, foto memenuhi kartu, overlay gelap menyatu, teks kiri yang tegas, serta CTA sederhana. Terapkan konsisten pada seluruh empat slide dan pertahankan satu stable public Vercel URL. |
| Alasan | Andreas menilai komposisi ini lebih kuat daripada banner sebelumnya; nested glass card menutupi foto dan terasa lebih generik. |
| Alternatif | Mempertahankan panel kaca inset; mengubah hanya slide Coffee; mengganti URL publik setiap iterasi. |
| Dampak | Main `1e8d64783cebdd21213c5c661d93a3dfd3235e41` dan deployment `dpl_3AG6DEUdFz12SrPfTq3twcAqEzw7` menerapkan V18 pada public dummy demo. Backend/provider/data nyata tetap OFF dan `BUSINESS_READY=false`. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-154 - Saga POS memakai portrait kiosk berpedoman pada Saga Member V5

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Brand guideline, UI/UX, dan execution wave Saga POS kiosk |
| Keputusan | Implementasikan seluruh wave customer kiosk portrait dengan visual language Saga Member V5 sebagai pedoman, sedangkan typography, sizing, spacing, dan touch geometry ditentukan code-native untuk layar 1080×1920 dan 720×1280. |
| Alasan | Customer flow perlu konsisten dengan ekosistem Saga, tetap terbaca pada monitor portrait, dan tidak bergantung pada teks atau layout hasil gambar generatif. |
| Alternatif | Menyalin screenshot secara pixel-perfect; mempertahankan kiosk landscape lama; memakai aset generatif untuk menu khas tanpa referensi penampilan. |
| Dampak | Source implementation `9a43a89`, current head `ca827e1`, menjalankan P01-P12, memakai Plus Jakarta Sans lokal, menguji dua viewport, serta membatasi aset generatif ke sembilan kandidat konvensional. Sembilan menu khas tetap fallback sampai brief tersedia. Production/canary tidak berubah. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / BUSINESS_READY=false` |

## DEC-149 - Saga Member memakai Contemporary Coffee Club V3

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-03 |
| Topik | Refinement visual dan interaksi Saga Member |
| Keputusan | Menjalankan seluruh batch redesign signifikan lalu deploy ke stable Vercel URL dengan primary hero code-native, visual route-specific, controlled gradient, local texture, restrained motion, Jelajah search/filter, dan Reward availability filter. |
| Alasan | Tampilan sebelumnya masih terasa AI-generated karena generated character hero, repetitive surface, dan hierarchy yang seragam. |
| Alternatif | Menambah dekorasi tanpa mengubah layout; mempertahankan generated character hero; mengganti stable URL; mengaktifkan backend/provider bersama redesign. |
| Dampak | Main `fd2d50c10ecbeafb5bf99525687da5a06f123013` dan deployment `dpl_7TMg8jigjcvMrxL6FegfF8wXhfrL` mengaktifkan V3 pada public dummy URL. CI, 86/86 test, UAT lima viewport, axe, offline/fallback, filter/search, dan remote smoke lulus. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_V3_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF / REAL_PROVIDER_OFF / REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-148 - Seluruh batch Gen Z UI Saga Member diintegrasikan ke public dummy demo

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-03 |
| Topik | Eksekusi dan release UI/UX mobile Saga Member |
| Keputusan | Menjalankan seluruh 10 macro phase, 34 batch, dan 136 micro-sprint integrasi UI, lalu memperbarui satu stable public Vercel URL setelah CI dan UAT lulus. |
| Alasan | Andreas meminta seluruh batch dikerjakan dan pengalaman Saga Member dapat langsung dicoba tanpa login serta tanpa mengaktifkan integrasi nyata. |
| Alternatif | Menyelesaikan hanya Beranda; mempertahankan aset sebagai review library; mengaktifkan backend/provider bersama UI; mengganti URL publik setiap deployment. |
| Dampak | Main `0612165bf24d7ee767a287b09c5319a617de6f4a` dan deployment `dpl_EfS6TXf6b7p2CmrzzfX5zGPnNMXz` mengaktifkan lima primary route, lima secondary route, 28 aset runtime/56 WebP, offline/fallback, dan mobile-only canvas. Canonical CI serta production UAT lima viewport lulus. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / SAGA_MEMBER_GENZ_UI_PRODUCTION_VALIDATED / PUBLIC_DUMMY_DEMO_ACTIVE / VERCEL_PRODUCTION_DEPLOYED / REAL_BACKEND_OFF / REAL_PROVIDER_OFF / REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-147 - Saga Member memakai visual contemporary Gen Z semi-editorial

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-03 |
| Topik | Arah visual library Wave A-E Saga Member |
| Keputusan | Mengganti arah aset 3D/vintage menjadi contemporary Indonesian Gen Z coffee-and-creator yang semi-editorial flat/vector-like, lalu melanjutkan regenerasi Wave B-E setelah Wave A diterima. |
| Alasan | Visual perlu terasa minimal, modern, relevan dengan coffee shop dan creator culture Gen Z, serta konsisten dengan UI mobile-first Saga Member. |
| Alternatif | Mempertahankan aset 3D; memakai gaya vintage/tradisional; memasukkan seluruh CTA/status/nilai bisnis ke dalam gambar. |
| Dampak | Exact local source `6be4ced` menambahkan 76 aset Wave B-E dan mempertahankan enam aset Wave A. Total 82 aset candidate mencakup hero, Jelajah, Member Pass, Profil, Quest, Reward, empty/system state, dan tekstur. UI fungsional tetap code-native. Test 76/76 dan browser review mobile lulus. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / LOCAL_VALIDATED / ASSET_LIBRARY_READY / UI_INTEGRATION_PENDING / PRODUCTION_UNCHANGED / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-146 - Saga POS memakai production-direct controlled TRIAL99 canary

DEPRECATED untuk harga promo dan batas canary SagaPOS: digantikan DEC-275
pada19Oktober2026. Keputusan dan bukti berikut dipertahankan sebagai histori;
ini bukan aktivasi payment flow lain.

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-03 |
| Topik | SagaDev Gateway live canary tanpa sandbox |
| Keputusan | Mengizinkan route SagaDev production-direct, promo private `TRIAL99`, maksimal lima transaksi awal, source push, dan penggunaan uang nyata. Harga katalog tidak diubah dan transaksi hanya boleh berjalan setelah production preflight lengkap. |
| Alasan | Owner memilih validasi langsung terhadap gateway nyata dengan monetary exposure sangat kecil, tetapi tetap membutuhkan fail-closed payment, callback, settlement, dan kill-switch control. |
| Alternatif | Menunggu sandbox; membuka promo 99% secara publik; langsung mengirim transaksi sebelum product/vault/callback siap. |
| Dampak | Exact source `d9598dd94200c8cd3e2fc1bbdf8245acec1f69cc` dipush dan lulus 112/112. Guard membatasi private allowlisted device, satu item, Rp130-Rp220 per payment, lima intent, total Rp1.100, non-stacking, window, host/callback/vault/settlement, dan kill switch. Preflight tetap blocked karena external inputs belum tersedia; tidak ada live transaction atau deployment. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / SOURCE_PUSHED / LOCAL_GUARDS_VALIDATED / PRODUCTION_CANARY_INPUTS_BLOCKED / LIVE_TRANSACTION_NOT_ATTEMPTED / PRODUCTION_UNCHANGED / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `products/sagaops/CHANGELOG.md`, `GAPS.md` |

## DEC-145 - Seluruh readiness wave Saga POS dieksekusi sampai evidence boundary

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-03 |
| Topik | Eksekusi W25-W34 Saga POS |
| Keputusan | Menjalankan seluruh wave sampai batas evidence yang benar-benar tersedia; pekerjaan lokal boleh ditutup, sedangkan verify/accept yang memerlukan sandbox, hardware, staf, pilot, release, activation, atau owner acceptance wajib fail-closed. |
| Alasan | Andreas meminta semua wave dilakukan, tetapi skor dan status produksi tidak boleh naik dari persiapan, simulator, atau asumsi eksternal. |
| Alternatif | Menandai seluruh ledger selesai; menunggu semua input sebelum mengerjakan W25; mengaktifkan staging/production tanpa dependency acceptance. |
| Dampak | Exact source `8b63df321c3a0f7aeba9080eea5ac044470a6d8c` menutup W25 lokal, menjalankan contract/preparation W26-W34, lulus 108/108 test dan enam migration, serta menaikkan readiness terverifikasi menjadi 84/100. Sembilan external wave tetap blocked; source belum dipush/merge dan production tidak berubah. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / W25_PASS_LOCAL / W26_W34_EXTERNAL_BLOCKED / IMPLEMENTED_NOT_DEPLOYED / PRODUCTION_UNCHANGED / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `products/sagaops/CHANGELOG.md`, `GAPS.md` |

## DEC-144 - Saga POS memakai readiness extension 10 wave dan 40 batch

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-03 |
| Topik | Program peningkatan readiness Saga POS dari 80 ke 100 |
| Keputusan | Membuat execution program lanjutan 10 wave, 40 batch, dan 160 micro-sprint dengan bobot dependency-ordered dari durable runtime sampai explicit owner business-ready decision. |
| Alasan | Sisa gap terutama memerlukan sandbox, hardware, staging, staff, pilot, dan operating evidence; pekerjaan perlu dipecah menjadi gate yang dapat diverifikasi tanpa menaikkan skor dari dokumentasi saja. |
| Alternatif | Menaikkan skor berdasarkan jumlah source task; satu mega-sprint tanpa gate; langsung deploy sebelum provider/hardware/pilot acceptance. |
| Dampak | Plan awal tervalidasi pada `0618da16b3ca4c4a31a2891730c53b1eb13f5abe`; eksekusi lanjut exact `8b63df321c3a0f7aeba9080eea5ac044470a6d8c` menutup empat batch W25 lokal, menjalankan preparation 36 batch eksternal, lulus 108/108 test, dan membawa readiness ke 84/100. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / PLAN_VALIDATED / W25_EXECUTED_LOCAL / W26_W34_EXTERNAL_BLOCKED / IMPLEMENTED_NOT_DEPLOYED / PRODUCTION_UNCHANGED / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `products/sagaops/CHANGELOG.md`, `GAPS.md` |

## DEC-143 - Saga POS memakai SagaDev Gateway dan owner-approved pilot policy

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-03 |
| Topik | Aturan pilot dan payment gateway Saga POS |
| Keputusan | Menerima rekomendasi aturan pilot Saga POS dan memakai SagaDev Gateway dengan product binding `sagaops`. PJP/acquirer berada di belakang SagaDev; Saga POS tidak menyimpan central merchant secret. QRIS refund pilot full-only dan manual-finance sampai capability API SagaDev disetujui. |
| Alasan | Menyatukan payment boundary lintas produk Saga, menjaga credential pusat, dan mencegah POS membuat paid/refund status dari asumsi atau endpoint yang belum tersedia. |
| Alternatif | Integrasi Midtrans/Xendit langsung; gateway provider-neutral tanpa keputusan; menganggap simulator atau refund lokal sebagai provider success. |
| Dampak | Policy lokal, signed gateway contract, settlement fields, manual refund RLS dan test diperbarui. Exact source `cf790474dbd34cb6b62db7e7da99705777b980f5` lulus 98/98; readiness menjadi 80/100. Sandbox/hardware/staging/pilot/production tetap fail-closed. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / LOCAL_CONTRACT_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / PRODUCTION_UNCHANGED / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `products/sagaops/CHANGELOG.md`, `GAPS.md` |

## DEC-142 - Seluruh strategi Saga POS dijalankan lokal dengan closure di akhir

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-03 |
| Topik | Eksekusi Saga POS untuk Kopi Saga Salak |
| Keputusan | Pilot memakai self-service kiosk + nota checker/KDS tanpa kasir permanen di open bar; Cashier Mode tetap mandatory fallback. Cash, QRIS, Member Code, Reward, thermal printer, dan NFC mandatory untuk eventual pilot. Seluruh strategi sprint yang aman dijalankan lokal sekarang; input/provider/hardware/staff/pilot yang belum ada dikumpulkan sebagai closure di akhir. |
| Alasan | Andreas ingin seluruh pekerjaan lokal selesai tanpa berhenti pada dependency yang dapat dilengkapi setelah implementation evidence tersedia. |
| Alternatif | Menunggu semua aturan, provider, dan hardware sebelum coding; menganggap simulator sebagai pilot pass; melewati Cashier fallback. |
| Dampak | Local lab mencapai M3 78/100 dengan lima surface, 96/96 test, dan ledger 24 wave/120 batch/480 micro-sprint. External/provider/hardware/staging/pilot/production tetap fail-closed dan `BUSINESS_READY=false`. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / LOCAL_SPRINT_EXECUTION_COMPLETE_WITH_EXTERNAL_CLOSURE / IMPLEMENTED_NOT_DEPLOYED / PRODUCTION_UNCHANGED / BUSINESS_READY=false`; source `d942ceaeffb5ba92ed412b0de87a4e057a3e7f7e` local branch |
| Dokumen terkait | `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `products/sagaops/CHANGELOG.md`, `GAPS.md` |

## DEC-140 - Saga Member memakai public dummy auto-demo tanpa login

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-03 |
| Topik | Penyederhanaan akses untuk finalisasi fitur dan UI/UX Saga Member |
| Keputusan | Gunakan satu aplikasi statis publik dengan seluruh data dummy yang langsung membuka Beranda. Login, password, OTP, cookie sesi, auth Function, backend dan provider tidak digunakan pada mode ini. |
| Alasan | Andreas ingin memusatkan pengerjaan pada fitur dan UI/UX tanpa hambatan konfigurasi security/login selama fase demo. |
| Alternatif | Mempertahankan login Andreas; melanjutkan protected Preview; mengaktifkan akun/backend/provider nyata. |
| Dampak | URL stabil dapat langsung dicoba dan diiterasi, tetapi bukan akun member nyata, production backend, pilot transaksi, provider activation, atau business-ready. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / IMPLEMENTED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED / BUSINESS_READY=false`; menggantikan DEC-139 untuk target Vercel aktif |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/saga-platform/CHANGELOG.md` |

## DEC-139 - Saga Member memakai protected Vercel D0 shell sebelum public activation

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-02 |
| Topik | Target deployment frontend Saga Member |
| Keputusan | Deploy frontend Saga Member ke Vercel terlebih dahulu sebagai shell D0 fail-closed pada plan existing tanpa biaya baru. Vercel Authentication tetap aktif; login, backend, data bisnis dan provider tidak dihubungkan. |
| Alasan | Menyediakan target distribusi frontend yang dapat diverifikasi tanpa membuka private VPS atau melewati prasyarat R0. |
| Alternatif | Membuka backend VPS ke internet; mempublikasikan fixture OTP; menunggu domain/TLS/provider sebelum menyiapkan target frontend. |
| Dampak | Target Vercel production berstatus READY dan browser-verifiable, tetapi produk tetap inactive dan bukan public launch, pilot, atau business-ready. |
| Pemberi keputusan | Andreas |
| Status | DEPRECATED untuk target Vercel aktif; digantikan DEC-140. Tetap dipertahankan sebagai histori deployment D0. |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `GAPS.md` |

## DEC-138 - Saga Member dipasang production-internal-alpha pada ring D0

| Field | Nilai |
|---|---|
| Tanggal | 2026-09-02 |
| Topik | Batas deployment production Saga Member |
| Keputusan | Gunakan existing private VPS tanpa biaya baru untuk deployment terisolasi D0. Seluruh business route/provider/public exposure tetap OFF; R0 hanya setelah domain, TLS, Resend, hashed allowlist, expiring passport dan UAT ulang. |
| Alasan | Memungkinkan verifikasi runtime/DR/rollback production tanpa membuka akses bisnis sebelum dependency aktivasi tersedia. |
| Alternatif | Menunggu seluruh provider/domain sebelum deploy; menambah layanan berbayar; mengaktifkan public lebih awal. |
| Dampak | Release production-class dapat diaudit, tetapi login/pilot/public/commercial/business readiness belum tersedia. |
| Pemberi keputusan | Andreas |
| Status | CONFIRMED |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `GAPS.md` |

## DEC-137 - Eksekusi seluruh Goal 0–6 dimulai dari aplikasi lokal yang dapat diuji

| Field | Isi |
|---|---|
| Tanggal | 2026-09-02 |
| Topik | Eksekusi seluruh goal dan testable local application |
| Keputusan | Andreas meminta seluruh rekomendasi dan Goal 0–6 dikerjakan dengan output aplikasi yang dapat ia coba. Eksekusi dimulai dari master plan/prompt serta one-command local pilot launcher; pekerjaan aman berjalan lokal/read-only/synthetic dan Rp0. |
| Alasan | Semua source yang sudah tervalidasi perlu menjadi pengalaman uji terpadu sebelum durable runtime, staging, provider atau production dibuka. |
| Alternatif yang dipertimbangkan | Langsung deploy ke Vercel Hobby; memulai Goal 6 sebelum predecessor; menunggu seluruh external gate sebelum membuat aplikasi lokal terpadu. |
| Dampak | Hub loopback menjalankan Member, Customer API dan SagaOPS UAT bersama credential sintetis runtime-only. Tidak ada provider, data nyata, VPS/DNS, deployment atau production mutation. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / ALL_GOALS_LOCAL_EXECUTION_STARTED / LOCAL_PILOT_LAUNCHER_VALIDATED / ZERO_NEW_SPEND / PRODUCTION_UNCHANGED`; ops `65615c4` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md` |

## DEC-136 - Goal 6 memakai zero-cost unattended preparation lane

| Field | Isi |
|---|---|
| Tanggal | 2026-09-02 |
| Topik | Strategi Goal 6 dan pekerjaan saat owner tidur |
| Keputusan | Andreas meminta strategi Goal 6 dibuat tanpa biaya dan tanpa owner-wait gate. Goal 6 didefinisikan sebagai Durable Portfolio Institution & Strategic Ecosystem Expansion. Preparation local/read-only/synthetic boleh berjalan unattended pada incremental budget Rp0; automatic safety checks tetap fail-closed. |
| Alasan | Perencanaan institusional dan ecosystem expansion perlu lengkap tanpa pembelian, data nyata, atau mutasi eksternal ketika owner tidak aktif. |
| Alternatif yang dipertimbangkan | Menunggu Goal 5 complete sebelum merancang; menghapus automatic safety checks; menganggap strategy sebagai izin mass expansion. |
| Dampak | Pack tervalidasi pada 22 wave, 132 batch, 44 macro-sprint, 528 micro-sprint, 66 risiko dan 22 checkpoint. Goal 6 execution, route, provider, data nyata, VPS/DNS, merge, deployment, activation, network expansion dan NFC tidak diotorisasi. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / GOAL6_STRATEGY_VALIDATED / ZERO_COST_UNATTENDED_PREP_READY / ENTRY_NO_GO / PRODUCTION_UNCHANGED`; ops `f557f31` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md` |

## DEC-135 - Seluruh preparation Goal 5 dijalankan pada boundary lokal zero-cost

| Field | Isi |
|---|---|
| Tanggal | 2026-09-02 |
| Topik | Eksekusi seluruh strategi Goal 5 |
| Keputusan | Andreas meminta semua strategi Goal 5 dikerjakan. Otorisasi ini menjalankan pekerjaan local/read-only/synthetic yang aman dan memberi disposition pada seluruh 480 unit; external route dan production tidak ikut diotorisasi. |
| Alasan | Semua strategy unit perlu memiliki evidence atau blocker eksplisit tanpa menganggap pekerjaan eksternal selesai. |
| Alternatif yang dipertimbangkan | Menganggap semua 480 unit pass; menunda seluruh local preparation; membuka route eksternal sebelum G417. |
| Dampak | Disposition akhir adalah 59 local pass, 119 partial local, 106 external gate dan 196 waiting prerequisite. Incremental spend Rp0; provider, data pelanggan, VPS/DNS, merge, deployment, activation, ring advancement dan NFC tetap dilarang. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / GOAL_5_ZERO_COST_PREPARATION_EXECUTED / ROUTE_EXECUTION_NO_GO / PRODUCTION_UNCHANGED / BUSINESS_READY=false`; ops `058ab3d` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md` |

## DEC-134 - Goal 5 memakai zero-cost unattended preparation lane

| Field | Isi |
|---|---|
| Tanggal | 2026-09-02 |
| Topik | Strategi Goal 5 dan pekerjaan saat owner tidur |
| Keputusan | Andreas meminta strategi Goal 5 dibuat tanpa biaya dan tanpa owner-wait gate. Goal 5 didefinisikan sebagai Sustainable Portfolio Expansion & Ecosystem Operating System. Local/read-only/synthetic preparation boleh berjalan unattended dengan incremental budget Rp0; automatic safety checks tetap fail-closed. |
| Alasan | Strategi dan pekerjaan persiapan aman perlu dapat berjalan mandiri tanpa pembelian atau risiko perubahan eksternal saat owner tidak aktif. |
| Alternatif yang dipertimbangkan | Menunggu Goal 4 complete sebelum merancang; menghapus semua safety boundary; menganggap Goal 5 sebagai mass launch. |
| Dampak | Pack tervalidasi pada 20 wave, 120 batch, 40 macro-sprint, 480 micro-sprint, 60 risiko dan 20 checkpoint. Goal 5 execution, route, provider, VPS/DNS, customer data, merge, deployment, activation dan NFC tidak diotorisasi. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / GOAL5_STRATEGY_VALIDATED / ZERO_COST_UNATTENDED_PREP_READY / ENTRY_NO_GO / PRODUCTION_UNCHANGED`; ops `075a3e8` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md` |

## DEC-133 - Seluruh preparation Goal 4 dijalankan pada boundary lokal zero-cost

| Field | Isi |
|---|---|
| Tanggal | 2026-09-02 |
| Topik | Eksekusi seluruh strategi Goal 4 |
| Keputusan | Andreas meminta seluruh strategi Goal 4 dikerjakan. Otorisasi ini mengeksekusi semua pekerjaan read-only/local/synthetic yang aman dan memberi disposition pada setiap unit, tanpa memperluas izin ke external route atau production. |
| Alasan | Seluruh strategy unit perlu dapat diaudit tanpa menganggap pekerjaan eksternal yang belum sah sebagai selesai. |
| Alternatif yang dipertimbangkan | Menganggap 432 unit seluruhnya pass; menunggu seluruh blocker sebelum menjalankan persiapan; mengaktifkan route eksternal tanpa exit Goal 3. |
| Dampak | Semua 432 micro-sprint terdisposisi menjadi 40 local pass, 107 partial local, 88 external gate, dan 197 waiting prerequisite. Incremental spend Rp0; route execution, provider, customer data, VPS/DNS, deployment, pilot dan production tetap dilarang. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / GOAL_4_ZERO_COST_PREPARATION_EXECUTED / ROUTE_EXECUTION_NO_GO / PRODUCTION_UNCHANGED / BUSINESS_READY=false`; ops `b1ec602` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md` |

## DEC-132 - Goal 4 memiliki preparation lane unattended tanpa biaya baru

| Field | Isi |
|---|---|
| Tanggal | 2026-09-02 |
| Topik | Strategy dan unattended preparation Goal 4 |
| Keputusan | Andreas meminta strategi Goal 4 yang dapat ditinggal tidur tanpa biaya dan tanpa owner-wait gate. Preparation lane diizinkan tanpa approval interaktif hanya untuk read-only/local, synthetic-only dan incremental budget Rp0. |
| Alasan | Perencanaan dan verifikasi lokal perlu dapat berjalan mandiri tanpa membeli layanan atau menunggu keputusan owner pada malam hari. |
| Alternatif yang dipertimbangkan | Menunggu seluruh Goal 3 selesai; menghapus seluruh safety gate; memulai external route saat owner offline. |
| Dampak | Strategy tervalidasi pada 18 wave, 108 batch, 36 macro-sprint dan 432 micro-sprint. Automatic safety checks tetap fail-closed; VPS/DNS, provider, customer data, payment, deployment, activation, merge dan production mutation dilarang. Goal 4 route execution tetap `PLANNED_NOT_STARTED`. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / GOAL4_STRATEGY_VALIDATED / ZERO_COST_UNATTENDED_PREP_READY / ROUTE_EXECUTION_NO_GO / PRODUCTION_UNCHANGED`; ops `e0c827c` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md` |

## DEC-131 - Goal 3 Saga Member memakai existing VPS/domain tanpa biaya baru

| Field | Isi |
|---|---|
| Tanggal | 2026-09-02 |
| Topik | Kebijakan biaya dan target runtime Goal 3 |
| Keputusan | Andreas menetapkan incremental infrastructure spend Rp0. Goal 3 tidak boleh membeli layanan baru; hanya domain dan VPS yang sudah aktif boleh direuse setelah audit capacity, collision, security, backup/rollback, dan monitoring lulus. |
| Alasan | Seluruh layanan berbayar baru ditunda; domain/VPS existing menjadi satu-satunya jalur runtime yang diizinkan saat ini. |
| Alternatif yang dipertimbangkan | Paid Render; managed database/cache; free tier disposable; tetap local-only. |
| Dampak | Audit read-only existing VPS selesai dan tidak mengubah runtime. Deployment tetap NO_GO karena disk root 83%, collision staging legacy, monitor staging gagal, PostgreSQL belum tersedia, durable source runtime belum siap, dan independent review belum terpenuhi. Tidak ada purchase, resource, billing, DNS, database, provider, pilot, atau production mutation. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / ZERO_NEW_SPEND_LOCKED / EXISTING_VPS_AUDITED / EXTERNAL_RUNTIME_NO_GO / STAGING_NOT_PROVISIONED / PROVIDERS_OFF / PILOT_NOT_STARTED / PRODUCTION_UNCHANGED`; ops `6129f1c` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `GAPS.md` |

## DEC-130 - Procurement staging Saga Member dibuka dengan cap Rp100.000

| Field | Isi |
|---|---|
| Tanggal | 2026-09-02 |
| Topik | Reopen external runtime dan reviewer Goal 3 |
| Keputusan | Andreas membuka kembali isolated staging/external-runtime procurement dengan cap maksimum Rp100.000 per bulan dan menunjuk dirinya sebagai owner reviewer. |
| Alasan | Goal 3 perlu bergerak dari local/canonical evidence menuju runtime terisolasi tanpa membuka production. |
| Alternatif yang dipertimbangkan | Tetap local-only; Render persistent topology dengan cap lebih tinggi; disposable free preview; alternatif isolated VPS. |
| Dampak | Self-review tercatat tetapi tidak diklaim independen. Fresh Render assessment menunjukkan satu paid web sekitar Rp124 ribu dan minimum persistent two-API topology sekitar Rp532 ribu per bulan, sehingga provisioning belum diizinkan dalam cap. Render access juga belum tersedia. Tidak ada billing/resource/provider/pilot/production mutation. |
| Pemberi keputusan | Andreas |
| Status | `DEPRECATED / SUPERSEDED_BY_DEC-131`; histori cap Rp100.000 dan hasil assessment tetap dipertahankan, tetapi kebijakan aktif kini incremental spend Rp0 dengan existing VPS/domain only; ops historis `515402d` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md`, `GAPS.md` |

## DEC-129 - Goal 3 Saga Member Platform berjalan hanya sampai local/canonical boundary

| Field | Isi |
|---|---|
| Tanggal | 2026-09-02 |
| Topik | Batas eksekusi Goal 3 Saga Member Platform |
| Keputusan | Jalankan seluruh sprint yang sah pada local/canonical boundary, tetapi pertahankan staging, external runtime, provider, pilot, dan production fail-closed sesuai keputusan Goal 2. |
| Alasan | Andreas meminta seluruh strategi sprint dijalankan, sementara keputusan aktif tetap melewati staging dan belum memberi authority external runtime atau production. |
| Alternatif yang dipertimbangkan | Mengklaim seluruh 480 sprint complete; memprovision external runtime tanpa gate; menunda seluruh pekerjaan Goal 3. |
| Dampak | 480 micro-sprint tercatat sebagai 124 local pass, 108 partial local, 118 external gate, dan 130 waiting. Goal 3 belum complete; independent review, external runtime/provider, commissioning, controlled pilot, dan production tetap memerlukan gate terpisah. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / GOAL_3_LOCAL_CANONICAL_EXECUTED / EXTERNAL_RUNTIME_NO_GO / STAGING_SKIPPED / IMPLEMENTED_NOT_DEPLOYED / PILOT_NOT_STARTED / PRODUCTION_UNCHANGED / BUSINESS_READY=false`; ops provenance `e3a5431` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md` |

## DEC-128 - Goal 2 Saga Member Platform diterima hanya sebagai local validated

| Field | Isi |
|---|---|
| Tanggal | 2026-09-01 |
| Topik | Final scope Goal 2 Saga Member Platform |
| Keputusan | Andreas menyetujui staging dilewati untuk saat ini dan menerima Goal 2 hanya pada state `GOAL_2_LOCAL_VALIDATED`. |
| Alasan | Seluruh acceptance lokal dapat ditutup dengan evidence segar tanpa membuat klaim external runtime yang belum diuji. |
| Alternatif yang dipertimbangkan | Menyediakan isolated staging sekarang; memakai mixed infrastructure; melanjutkan langsung ke production. |
| Dampak | Scope local-only ditutup. Staging, provider sandbox, independent review, commissioning perangkat/staff, controlled pilot, production, dan business readiness tetap deferred. Scope asli staging-and-pilot tidak diklaim complete. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / GOAL_2_LOCAL_VALIDATED / STAGING_SKIPPED / IMPLEMENTED_NOT_DEPLOYED / PILOT_NOT_STARTED / PRODUCTION_UNCHANGED / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md` |

## DEC-127 - Goal 1 Saga Member Platform diterima sebagai local internal alpha

| Field | Isi |
|---|---|
| Tanggal | 2026-09-01 |
| Topik | Final acceptance Goal 1 Saga Member Platform |
| Keputusan | Andreas menerima Goal 1 sebagai `COMPLETE_LOCAL_INTERNAL_ALPHA`. |
| Alasan | Ledger asli telah mencapai 191 local PASS, nol partial, satu conditional NFC N/A; clean-room, artifact restore, browser, security, load, recovery, dan Critical/High gate lulus. |
| Alternatif yang dipertimbangkan | Menahan status tetap technical-closeout sambil menunggu acceptance; memperluas acceptance langsung ke staging atau production. |
| Dampak | Goal 1 ditutup pada batas local internal alpha. Keputusan tidak memberi izin staging, provider nyata, external infrastructure, NFC, customer pilot, production deployment/activation, atau klaim business-ready. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / LOCAL_INTERNAL_ALPHA_ACCEPTED / IMPLEMENTED_NOT_DEPLOYED / PRODUCTION_UNCHANGED / BUSINESS_READY=false` |
| Dokumen terkait | `products/saga-platform/PRODUCT.md`, `products/saga-platform/DOSSIER.md`, `products/sagaops/PRODUCT.md`, `products/sagaops/DOSSIER.md` |

## DEC-126 - Deploy backend SagaView diteruskan dengan risiko kapasitas diterima

| Field | Isi |
|---|---|
| Tanggal | 2026-08-31 |
| Topik | Otorisasi production backend SagaView S373 |
| Keputusan | Andreas mengizinkan release memakai kapasitas lokal yang tersedia, tanpa melewati backup, restore, provenance, health, smoke, atau rollback. Studio Live Import aktif harus dipertahankan dan tidak boleh didowngrade. |
| Alasan | Kandidat backend telah lulus source gate; risiko margin kapasitas lokal diterima agar hardening dapat dipromosikan dengan recovery lengkap. |
| Alternatif yang dipertimbangkan | Menunda release sampai kapasitas lokal bertambah; menurunkan Studio ke kandidat kumulatif lama; melewati backup/rollback; mengklaim UAT pasangan baru dari receipt lama. |
| Dampak | Backend exact `5f642d83a9d23091f29cc356b2041bc310338812` aktif pada release `20260831080506-5f642d8`, Studio exact `8257f491bc0866bd0de814d0f3cd3e9dd6336b85` tetap aktif, dan current-pair UAT tetap residual. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / CURRENT_PAIR_UAT_PENDING / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaview/PRODUCT.md`, `products/sagaview/DOSSIER.md`, `products/sagaview/CHANGELOG.md`, `products/sagaview/FEATURE_COVERAGE_LEDGER.md` |

## DEC-125 - SagaView Live Import diaktifkan setelah UAT 14 gate

| Field | Isi |
|---|---|
| Tanggal | 2026-08-31 |
| Topik | Aktivasi production Live Import SagaView v0.21.0 |
| Keputusan | Andreas menyetujui deployment setelah menerima hasil UAT 14 gate. Production mengaktifkan mode pantau folder Lightroom dan mempertahankan Import sekali sebagai pilihan. |
| Alasan | Pemilihan foto perlu berjalan paralel dengan export Lightroom untuk mengurangi waktu tunggu operator dan customer. |
| Alternatif yang dipertimbangkan | Menahan fitur hanya pada query trial; deploy dengan flag mati; menghapus mode Import sekali; melanjutkan tanpa exact UAT receipt. |
| Dampak | Live Import aktif pada exact Studio source `8257f491bc0866bd0de814d0f3cd3e9dd6336b85` / release `20260831081456-8257f49`; rollback `20260828203620-47d68e7` tersedia. Foto/path/nama tetap lokal, override editor tetap warning+PIN-bound, dan monitoring studio tetap residual. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / SOURCE_PUSHED / UAT_ACCEPTED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / BUSINESS_READY=false` |
| Dokumen terkait | `products/sagaview/PRODUCT.md`, `products/sagaview/DOSSIER.md`, `products/sagaview/CHANGELOG.md` |

## DEC-124 - Staff dapat mengedit pengeluaran sendiri sebelum closing

| Field | Isi |
|---|---|
| Tanggal | 2026-08-31 |
| Topik | Koreksi kesalahan input pengeluaran harian oleh staff |
| Keputusan | Staff dapat mengedit nominal, metode pembayaran, kategori, dan catatan pada pengeluaran yang ia input sendiri sebelum closing tanggal/cabang disubmit. Tanggal, cabang, dan identitas pencatat tidak dapat diganti. |
| Alasan | Kesalahan input operasional perlu diperbaiki oleh pencatat sebelum angka menjadi bagian dari closing, tanpa melemahkan ownership dan jejak audit. |
| Alternatif yang dipertimbangkan | Semua koreksi oleh Owner; reversal append-only untuk setiap typo; mengizinkan edit setelah closing; backfill ownership row lama dari nama staff. |
| Dampak | Backend memverifikasi tenant/cabang, creator ID, status closing/reversal, optimistic version, dan mutex submit; ledger mempertahankan waktu kejadian serta audit mencatat before/after. Row legacy tanpa creator ID tetap terkunci dan memakai alur koreksi terkontrol. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; source `5fb50f65b2aadd801a4dbb8f0d49b694268fe6a6`; Playwright Staff mobile+desktop 2/2; production tidak berubah |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-123 - Deploy exact main SagaBook b37db081 disetujui

| Field | Isi |
|---|---|
| Tanggal | 2026-08-30 |
| Topik | Otorisasi production release kumulatif SagaBook |
| Keputusan | Andreas menyetujui deployment production hanya untuk exact source `b37db0810f64731e46f18d026452a6cf3f65e86c`, dengan full gate, fresh backup/restore, immutable artifact, atomic switch, verifier, rollback, dan authenticated read-only UAT tetap wajib. |
| Alasan | Kandidat exact main telah memiliki provenance dan acceptance contract lengkap, sementara deployment harus tetap fail-closed terhadap drift source, backup, atau runtime. |
| Alternatif yang dipertimbangkan | Menunda release; deploy source lain; melewati backup/UAT; membuat release paralel. |
| Dampak | Exact source aktif pada release `20260830042225-b37db08` dengan rollback `20260829175230-435dbfd`. Verifier 23/23, post-switch 37/37, dan Owner/Staff UAT lulus. Pilot dua studio serta provider canary tetap terpisah sehingga `BUSINESS_READY=false`. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / UAT_ACCEPTED / BUSINESS_READY=false` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-122 - Manual Booking OTS dapat dimulai dari waktu server saat ini

| Field | Isi |
|---|---|
| Tanggal | 2026-08-29 |
| Topik | Walk-in dadakan mendekati atau melewati jam tutup studio |
| Keputusan | Manual Booking menyediakan aksi `Mulai sekarang` untuk role yang memiliki capability override pada seluruh tenant. Waktu mulai wajib berasal dari timezone tenant di server dan boleh berada di luar jam operasional; client tidak boleh menetapkan ulang tanggal atau jam pada mode ini. |
| Alasan | Customer OTS dapat datang dadakan dan tetap dilayani berdasarkan kondisi nyata studio, termasuk ketika slot publik atau jam operasional sudah berakhir. |
| Alternatif yang dipertimbangkan | Memaksa admin memilih slot publik; hanya mengizinkan sebelum jam tutup; menerima waktu perangkat client; menonaktifkan guard konflik pada walk-in. |
| Dampak | Booking ditandai `walk_in` dengan provenance waktu dan audit. Payment hold, konflik resource, permission, tenant/cabang, idempotency, concurrency, dan stale guard tetap berlaku. Closing terkunci menggunakan adjustment request/revisi, bukan overwrite. Fitur default-on seluruh tenant dengan kill switch; email tetap memerlukan consent operasional eksplisit. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / UAT_ACCEPTED / BUSINESS_READY=false`; source `b2790d64232b24222c3bc383c3b445d760786f2d`, release `20260829062031-b2790d6`, rollback `20260829053952-804fb58`; residual pilot dua studio dan provider canary |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-121 - Closing dibagikan manual oleh admin tanpa konfigurasi grup

| Field | Isi |
|---|---|
| Tanggal | 2026-08-29 |
| Topik | Cara membagikan laporan Closing Operasional ke grup cabang |
| Keputusan | Konfigurasi grup WhatsApp tidak menjadi syarat preflight Closing Operasional. Setelah closing disubmit, admin menyalin teks atau membuka share sheet dan mengirim laporan secara manual ke grup cabang masing-masing. |
| Alasan | Admin sudah menangani komunikasi grup secara langsung; target dan status provider di UI menambah setup yang tidak diperlukan. |
| Alternatif yang dipertimbangkan | Mempertahankan satu target grup per cabang; otomatisasi provider; menghapus seluruh tab Bagikan. |
| Dampak | Warning konfigurasi grup dan panel target/status provider dihapus. Salin Teks, share sheet, audit aksi manual, serta warning rule konsumsi stok tetap dipertahankan. API, database, payment, permission, dan provider tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / BUSINESS_READY=false`; feature source `023c1e6a7d8d558254ac2acd18504e0f8b986499` aktif melalui cumulative source `91545d1f974b5e992cc661637c9e234ef504dbec`, release `20260828210027-91545d1`; authenticated UAT masih pending |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-120 - Add-on berbayar mengurangi consumable closing sesuai snapshot

| Field | Isi |
|---|---|
| Tanggal | 2026-08-28 |
| Topik | Kertas foto dan packaging untuk Add Person, Cetak 4R, dan add-on studio lain |
| Keputusan | Owner dapat menetapkan jumlah kertas foto dan packaging per unit add-on. Add Person maupun Cetak 4R yang sudah dibayar mengurangi stok sesuai kuantitasnya; rule yang berlaku disnapshot pada baris booking agar closing historis tidak berubah ketika katalog diedit. |
| Alasan | Add Person umumnya membawa satu cetakan tambahan dan Cetak 4R memakai satu lembar kertas, sehingga closing harus mencatat konsumsi fisik dari add-on selain konsumsi paket. |
| Alternatif yang dipertimbangkan | Menginput semua tambahan secara manual saat closing; membaca rule katalog terbaru untuk histori; menghitung add-on belum dibayar; menerapkan backfill otomatis tanpa review. |
| Dampak | Editor add-on mendapat wizard kertas/packaging, backend memakai rule versioned dan snapshot booking, closing menghitung paid/confirmed saja, serta rekonsiliasi lama default read-only dan fail-closed memakai manifest exact. Tidak ada migration baru. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / BUSINESS_READY=false`; source fitur `8203f0131a366b81b8922127d6cd6bda06357b2d` aktif melalui exact cumulative source `806adbe44b5d5ee2a2437fb3f066effd73c49b67`, release `20260828174039-806adbe`; authenticated UAT dan mapping legacy masih pending |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-118 - Email customer SagaBook adalah fitur basic default-on

| Field | Isi |
|---|---|
| Tanggal | 2026-08-28 |
| Topik | Entitlement dan default confirmation pembayaran serta reminder email SagaBook |
| Keputusan | Confirmation pembayaran, reminder H-1, dan reminder H-3 memakai Resend sebagai fitur basic untuk semua paket dan otomatis aktif bagi seluruh tenant lama maupun baru. Owner tetap dapat opt-out melalui Settings. Operational WhatsApp tetap channel terpisah dan off selama transisi provider. |
| Alasan | Email adalah recovery channel dasar agar customer tetap menerima konfirmasi dan dapat membuka kembali detail booking ketika tab tertutup, tanpa bergantung pada provider WhatsApp. |
| Alternatif yang dipertimbangkan | Opt-in per tenant; hanya paket berbayar tertentu; mengaktifkan WhatsApp bersamaan. |
| Dampak | 15/15 tenant production diaktifkan secara idempotent dan beraudit; tenant baru default-on. Aktivasi tidak membuat blast langsung karena outbox kosong dan reminder dry-run tidak menemukan booking eligible. Owner opt-out, provider guard, idempotency, tenant scope, dan audit tetap dipertahankan. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / PRODUCTION_DEPLOYED / TENANT_DEFAULT_ACTIVATED / BUSINESS_READY=false`; source `1af16b1331e8bb11af2d026317c93201b64816b9`, release `20260828112935-1af16b1`, rollback `20260828103607-92765aa` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-119 - COYABAG menunda 2FA hanya untuk fase demo

| Field | Isi |
|---|---|
| Tanggal | 2026-08-28 |
| Topik | Batas akses demo dan activation gate COYABAG |
| Keputusan | Owner 2FA boleh ditunda selama fase demo client agar login tidak menghambat presentasi, tetapi wajib diaktifkan sebelum persetujuan privacy/retention, release sign-off, dan commerce production activation. |
| Alasan | Demo perlu mudah diakses, sedangkan persetujuan legal dan transaksi nyata harus tetap terikat ke identitas owner yang terlindungi. |
| Alternatif yang dipertimbangkan | Memalsukan approval owner; menghapus gate 2FA dari production readiness; memaksa 2FA pada seluruh demo; membuka checkout nyata sebelum approval. |
| Dampak | Simulator demo tetap dapat dipakai sesuai DEC-112. Privacy policy dapat disiapkan sebagai draft, tetapi tidak dipublikasikan atau disetujui atas nama owner; checkout publik tetap fail-closed. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / CONDITION_FULFILLED`; owner 2FA dan policy approval aktif, provenance report `febf539`, aplikasi tetap release `20260828-10e516b`; commerce masih blocked oleh UAT dan sign-off |
| Dokumen terkait | [COYABAG Product](products/coyabag/PRODUCT.md), [COYABAG Dossier](products/coyabag/DOSSIER.md), [COYABAG Changelog](products/coyabag/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-117 - Draft frame SagaView tidak menghalangi Studio Console

| Field | Isi |
|---|---|
| Tanggal | 2026-08-28 |
| Topik | Hubungan lifecycle draft, akses Studio, dan kapasitas frame aktif SagaView |
| Keputusan | Draft frame boleh tetap belum selesai dan tidak menjadi prasyarat untuk membuka Studio Console. Ketika kapasitas aktif penuh, publish frame baru ditahan dengan alasan jelas, tetapi draft tetap aman dan Save Draft tetap tersedia. Owner membebaskan slot melalui archive yang dapat dipulihkan, bukan dipaksa menghapus frame atau draft. |
| Alasan | Operasional Studio tidak boleh berhenti karena pekerjaan authoring Owner; penghapusan sebagai satu-satunya jalan keluar berisiko kehilangan konteks dan membuat limit paket terasa seperti kerusakan aplikasi. |
| Alternatif yang dipertimbangkan | Memaksa semua draft dipublish; memaksa draft/frame dihapus; membiarkan pesan 422 generik tanpa kapasitas dan recovery. |
| Dampak | Owner Console menjadikan Studio sebagai aksi utama, menampilkan kapasitas, dan menyediakan archive/restore tenant-scoped, idempoten, revisioned, audited, serta aman terhadap concurrency. Aset, versi, draft, dan profile item dipertahankan. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / LOCAL_VALIDATED / DEVOPS_VALIDATED / SECURITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / BUSINESS_READY=false`; source/release `98f13a8d50f4ae0b97d787f1ab5e0896296007ec` / `20260828111443-98f13a8`, rollback `20260828071047-8063569` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md) |

## DEC-116 - Email customer SagaBook ramah, informatif, dan recoverable

| Field | Isi |
|---|---|
| Tanggal | 2026-08-28 |
| Topik | Copy dan recovery link pada email confirmation serta reminder SagaBook |
| Keputusan | Email confirmation pembayaran, reminder H-1, dan reminder H-3 memakai bahasa Indonesia yang ramah tetapi tetap informatif. Setiap tipe memiliki subject, heading, intro, dan CTA sesuai konteks; studio, lokasi, kode booking, jadwal, paket, dan total tetap ditampilkan. HTML dan plain text wajib membawa tenant-scoped booking-detail link beserta fallback URL agar customer dapat membuka kembali detail setelah tab tertutup. |
| Alasan | Customer perlu memahami status dan persiapan dengan cepat sekaligus mempunyai jalur pemulihan yang aman ketika tab pembayaran/booking sudah ditutup. |
| Alternatif yang dipertimbangkan | Copy generik yang sama untuk semua tipe; hanya tombol tanpa URL cadangan; link tenantless yang berisiko 404. |
| Dampak | Source production membersihkan subject dari control/bidi injection, meng-escape HTML dinamis, dan mempertahankan route tenant authoritative. Tidak ada perubahan booking/payment atau database. Outbox final kosong dan seluruh tenant toggle tetap opt-in mati; trial tanpa booking milik alamat UAT ditahan agar tidak membuat record sintetis atau recovery link 404. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / QA_VALIDATED / SECURITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / BUSINESS_READY=false`; source `92765aa96537573859de1562e3029616b380ea3a`, release `20260828103607-92765aa`, rollback `20260828101352-90172ed` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-115 - Email confirmation dan reminder SagaBook memakai Resend dengan aktivasi terpisah

| Field | Isi |
|---|---|
| Tanggal | 2026-08-28 |
| Topik | Provider email customer SagaBook untuk konfirmasi pembayaran dan reminder sesi |
| Keputusan | Gunakan domain email terverifikasi dan Resend untuk confirmation setelah pembayaran otoritatif serta reminder H-1/H-3. Email customer, outbox, signature webhook, idempotency, retry, timezone, stale cancellation, tenant permission, dan audit harus fail-closed. Seluruh tenant toggle default-off; code deployment tidak otomatis mengaktifkan provider atau mengirim customer email. WhatsApp tetap channel terpisah dan tersuspensi selama transisi provider. |
| Alasan | Customer memerlukan konfirmasi dan pengingat yang dapat diaudit tanpa menggantungkan booking/payment pada keberhasilan provider atau menyalakan pengiriman lama secara massal. |
| Alternatif yang dipertimbangkan | Mengirim langsung tanpa outbox; mengaktifkan seluruh tenant saat deploy; memakai WhatsApp yang sedang disuspensi; menerima webhook tanpa signature. |
| Dampak | Code email Resend aktif di production. Restricted sending credential dan signing secret telah dipasang melalui secret store; canary internal dan signed webhook round-trip lulus. Seluruh tenant toggle tetap opt-in mati, sehingga tidak ada customer automation massal dan tenant-linked UAT masih diperlukan. Booking/payment tidak berubah ketika email gagal. |
| Pemberi keputusan | Andreas / founder |
| Status | `DEPRECATED IN PART by DEC-118`; provider/webhook tetap `CONFIRMED / PRODUCTION_ACTIVATED`, tetapi aturan seluruh tenant toggle default-off diganti menjadi email basic default-on dengan Owner opt-out |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-111 - Koreksi stok SagaBook memakai maker-checker dan reversal append-only

| Field | Isi |
|---|---|
| Tanggal | 2026-08-27 |
| Topik | Governance opening stock, restock, koreksi fisik, dan reversal consumable SagaBook |
| Keputusan | Owner/Manager mengatur stok awal per cabang. Admin Cabang dapat restock dan mengajukan koreksi berdasarkan hitung fisik, tetapi pengaju tidak boleh menyetujui request sendiri. Reversal harus membuat mutasi lawan tanpa menghapus histori; konsumsi/reconciliation closing tidak dibatalkan dari halaman stok. Satu pack kertas tetap 20 pcs. |
| Alasan | Revisi stok harus bisa dilakukan operator tanpa kehilangan audit trail, menimpa saldo yang lebih baru, atau menggandakan mutasi saat retry. |
| Alternatif yang dipertimbangkan | Edit saldo langsung tanpa histori; mengizinkan self-approval; menghapus movement lama; membalik movement closing dari halaman stok. |
| Dampak | SagaBook menambah capability per role, optimistic lock, idempotency, correction request, approval/rejection, reversal append-only, PII-safe note, dan halaman Stok & Closing per cabang. |
| Pemberi keputusan | Andreas / founder |
| Status | `DEPRECATED IN PART by DEC-310` khusus larangan self-approval Owner; pengajuan peran lain dan audit append-only tetap berlaku. Histori awal: source `c21d9378e0ea0bd0352cd59ffb63b4499154093a`, PR #15, saat itu IMPLEMENTED_NOT_DEPLOYED. |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-108 - Workspace SagaWork adalah cabang operasional dalam Company

| Field | Isi |
|---|---|
| Tanggal | 2026-08-26 |
| Topik | Hierarki Company, Workspace/Cabang, Staff assignment, shift, policy, dan geofence SagaWork |
| Keputusan | Andreas menetapkan `Workspace` sebagai istilah user-facing untuk cabang/unit operasional di dalam satu Company. Satu HR dapat menangani satu, beberapa, atau seluruh Workspace sesuai scope. Staff mempunyai Workspace primer serta assignment sekunder/temporer; setiap Workspace dapat mempunyai Staff, shift, policy, timezone, dan GPS/geofence berbeda. Untuk MVP, Workspace menggunakan entity `location` yang sudah ada agar tidak membuat domain duplikat. |
| Alasan | Operasi multi-cabang memerlukan batas staf, jadwal, aturan jam kerja, dan titik attendance yang jelas, sementara schema SagaWork sudah menjadikan location sebagai tenant-safe operational scope. |
| Alternatif yang dipertimbangkan | Membuat entity Workspace baru yang menduplikasi location ditolak untuk MVP; menyamakan assignment tempat kerja dengan permission scope juga ditolak. Multi-zone dan multi-Company HR ditunda sampai ada evidence kebutuhan setelah pilot. |
| Dampak | Program finalisasi memakai 15 batch/Sprint F01-F60. Exact source/runtime `e2a0391` sudah mengaktifkan Workspace core, Staff assignment, scoped HR context, GPS setup preview, shift template dan schedule eligibility pada public synthetic trial dengan migrations `0024`/`0025`; real-pilot/production activation belum berubah. F01-F52 tetap critical path dan F53-F60 closed-beta/post-pilot. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PARTIALLY_IMPLEMENTED / PUBLIC_SYNTHETIC_TRIAL_DEPLOYED / REAL_PILOT_NO-GO` |
| Dokumen terkait | [SagaWork Product](products/sagawork/PRODUCT.md), [SagaWork Dossier](products/sagawork/DOSSIER.md), [SagaWork Changelog](products/sagawork/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-106 - Deploy seluruh kandidat SagaView yang aman setelah blocker ditutup

| Field | Isi |
|---|---|
| Tanggal | 2026-08-25/26 |
| Topik | Otorisasi guarded deploy SagaView S286/S287 dan recovery S288 |
| Keputusan | Andreas mengizinkan perbaikan blocker secara aman dan deployment seluruh kandidat SagaView yang telah memenuhi gate. Deployment wajib fail-closed, exact-source, backup/restore, rollback, smoke, dan tanpa menyentuh SagaBook atau produk lain. |
| Alasan | Kandidat estimate-only sudah siap, tetapi rollback retention dan packaging shared-storage harus ditutup sebelum traffic dipindahkan. |
| Alternatif yang dipertimbangkan | Menahan seluruh deploy; melewati gate; atau menggabungkan perubahan produk lain ditolak. |
| Dampak | Guard retensi dan rollback dipulihkan; backend/Owner exact `8d84c60...` dideploy sebagai `20260824211838-8d84c60`; Studio tetap pada exact release aktif karena tidak ada kandidat baru. Authenticated operator UAT tetap gate terpisah sebelum activation/business readiness. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-105 - SagaWork Pilot Canary 01 memakai scope Madiun dan performance OFF

`DEPRECATED` untuk target pilot aktif; diganti [DEC-190](#dec-190---sagawork-menjadi-modul-hr-di-sagapos-untuk-usaha-sendiri). Tabel berikut mempertahankan keputusan historis, bukan approval integrasi saat ini.

| Field | Value |
|---|---|
| Tanggal | 2026-08-25 |
| Topik | Scope dan admission pilot pertama SagaWork |
| Keputusan | Pilot public-safe `KANANTA-MADIUN-CANARY-01` adalah satu company/satu lokasi Kota Madiun, 5–10 Staff, mulai 26 Agustus 2026, default tiga hari, support enabled dengan default 09.00–18.00 WIB, manual attendance parallel run, dan performance OFF. |
| Alasan | Canary kecil membatasi blast radius, menjaga pembanding operasional, dan menghindari aktivasi performance sebelum KPI/legal/fairness evidence. |
| Alternatif | Cohort lebih besar, multi-location, performance ON, atau activation tanpa seluruh evidence ditolak untuk pilot pertama. |
| Dampak | Scope dapat disiapkan, tetapi real-data activation tetap NO_GO sampai exact roster/champion, seluruh 16 evidence, signed receipt, dan change window disetujui. |
| Pemberi keputusan | Andreas |
| Status | `CONFIRMED / PRE_ADMISSION / NO_GO` |
| Dokumen terkait | [SagaWork Product](products/sagawork/PRODUCT.md), [SagaWork Dossier](products/sagawork/DOSSIER.md), [SagaWork Changelog](products/sagawork/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-104 - S288 hanya boleh memulihkan rollback inactive

| Field | Isi |
|---|---|
| Tanggal | 2026-08-25 |
| Topik | Batas otorisasi recovery rollback SagaView S288 |
| Keputusan | Andreas menyetujui S288 untuk memulihkan exact release rollback inactive tanpa mengganti active release, menjalankan migration, mengubah database, atau mendeploy kandidat. Deployment kandidat memerlukan persetujuan terpisah. |
| Alasan | Kandidat tidak aman dipromosikan ketika rollback target hilang, sementara recovery harus memiliki blast radius minimum dan fail-closed. |
| Alternatif yang dipertimbangkan | Deploy kandidat langsung; membiarkan target hilang; menggabungkan recovery dan deployment dalam satu approval. |
| Dampak | Recovery dijalankan dua kali sesuai correction cap dan berhenti fail-closed. Cleanup menjaga production utuh. Akar cached staging path dan pointer-publication concurrency window kemudian ditutup secara disposable pada exact `51250078...`; retry production tetap memerlukan approval baru karena otorisasi awal sudah habis. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / EXECUTED_FAIL_CLOSED / ROOT_CAUSE_CLOSED_DISPOSABLE / RECOVERY_APPROVAL_REQUIRED`; kandidat tidak dideploy dan `BUSINESS_READY=false` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-103 - SagaWork memakai no-OTP staff auth dan phased synthetic deployment

| Field | Isi |
|---|---|
| Tanggal | 2026-08-25 |
| Topik | Authentication dan deployment SagaWork |
| Keputusan | HR membuat akun staff; staff login dengan nomor HP+password tanpa OTP. HR/Owner memakai email+password+TOTP. Prototype memakai protected Vercel synthetic preview tanpa custom domain; isolated Hostinger/MySQL staging boleh synthetic, sedangkan real data/provider/DNS/closed beta memerlukan final Go/No-Go Andreas. |
| Alasan | Onboarding staff perlu sederhana, tetapi privileged access dan aktivasi real-data membutuhkan kontrol lebih kuat. |
| Alternatif yang dipertimbangkan | OTP staff; public prototype; langsung production; custom domain sejak prototype. |
| Dampak | Source dan acceptance memisahkan staff/privileged auth, synthetic preview, isolated staging, serta activation gate. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / STAGING_DEPLOYED / NOT_PRODUCTION_ACTIVATED`; business readiness blocked |
| Dokumen terkait | [SagaWork Product](products/sagawork/PRODUCT.md), [SagaWork Dossier](products/sagawork/DOSSIER.md), [Gaps](GAPS.md) |

## DEC-102 - Staff lapangan mendapat guarded override Manual Booking

| Field | Isi |
|---|---|
| Tanggal | 2026-08-24 |
| Topik | Role operasional untuk availability override booking OTS/manual SagaBook |
| Keputusan | Staff lapangan harus dapat memakai guarded availability override bersama owner, manager, dan admin cabang karena staff adalah pelaksana sesi OTS. Finance admin tetap tidak mendapat capability. Seluruh guard konflik, alasan, acknowledgement, payment/provider hold, dan isolasi booking website tetap berlaku. |
| Alasan | Kondisi studio dan keputusan penempatan sesi ditangani langsung oleh staff lapangan; membatasi override hanya pada role elevated menghambat operasi OTS nyata. |
| Alternatif yang dipertimbangkan | Mempertahankan akses hanya untuk role elevated; memberi override kepada seluruh role termasuk finance; menghapus capability guard. |
| Dampak | Database existing, seeder, dan fallback permission memberi capability khusus kepada staff tanpa memperluas akses finance atau melemahkan safety S290. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `194864cc821fd93d3b97c86f5919b54ba4809dad`, release `20260824153350-194864c`, rollback `20260824141906-0dda935`; authenticated staff UAT residual dan `BUSINESS_READY=false` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-101 - Manual Booking dapat mengoverride slot dengan guard operasional

| Field | Isi |
|---|---|
| Tanggal | 2026-08-24 |
| Topik | Jam bebas dan availability override untuk booking OTS/manual SagaBook |
| Keputusan | Admin harus dapat memasukkan sesi sesuai kondisi studio tanpa terpaku slot tersedia. Jam bebas biasa tetap mengikuti availability; bypass penuh hanya untuk owner, manager, dan admin cabang dengan alasan, acknowledgement, catatan pengecualian, dan konfirmasi kapasitas saat konflik. Payment/provider hold tidak boleh dioverride dan website booking tetap strict. |
| Alasan | Sesi OTS dapat dimulai atau dialokasikan berdasarkan kondisi aktual studio yang tidak selalu sama dengan slot publik, tetapi konflik dan tanggung jawab operasional tetap perlu terlacak. |
| Alternatif yang dipertimbangkan | Membuka semua jam untuk seluruh staff; mengubah slot publik; bypass tanpa alasan/audit; mengizinkan override payment hold. |
| Dampak | Manual Booking memiliki mode standard, custom time, dan guarded override; lock exemption dibatasi, audit actor di-HMAC, badge/history tersedia pada kalender, list, detail, Activity, dan laporan, sedangkan website serta provider tetap fail-closed. |
| Pemberi keputusan | Andreas / founder |
| Status | `DEPRECATED / SUPERSEDED_BY_DEC-102`; source `0dda9350656d4454bfeed3744c35a3b7ff7673fa`, release `20260824141906-0dda935`, rollback `20260824094717-10462ca`; guard tetap berlaku tetapi pembatasan role diganti DEC-102 |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-100 - Bukti QRIS dan transfer OTS tersimpan privat pada booking manual

| Field | Isi |
|---|---|
| Tanggal | 2026-08-24 |
| Topik | Upload dan histori bukti pembayaran OTS Manual Booking SagaBook |
| Keputusan | Admin harus dapat mengambil foto/scan atau memilih bukti QRIS onsite dan transfer manual, lalu melihat bukti aktif maupun penggantinya di Booking Detail dan riwayat Activity. Upload bukti tidak boleh otomatis mengubah status bayar, nominal, booking, atau closing. |
| Alasan | Pembayaran OTS sering dikonfirmasi staf setelah sesi; studio memerlukan rekapan bukti yang dapat diaudit tanpa mengaburkan authority ledger pembayaran. |
| Alternatif yang dipertimbangkan | Menyimpan foto di perangkat/WhatsApp saja; menghapus file lama saat replacement; otomatis menandai booking paid setelah upload. |
| Dampak | JPG/PNG/WEBP/PDF maksimal 5 MB disimpan privat dengan viewer terautentikasi, tenant/cabang/role, signature/MIME/pixel validation, EXIF stripping, idempotency, audit, active/superseded ledger, dan late-evidence marker. Booking website/provider dan terminal state fail-closed. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `10462ca913530e61834b144ef95c33bf115f59c3`, release `20260824094717-10462ca`, rollback `20260824084125-49e4cef`; authenticated UAT residual dan `BUSINESS_READY=false` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-099 - Pembayaran booking OTS/manual dapat dikoreksi tanpa menyentuh provider

| Field | Isi |
|---|---|
| Tanggal | 2026-08-24 |
| Topik | Koreksi metode dan status pembayaran Manual Booking SagaBook |
| Keputusan | Booking yang dibuat staff/manual harus dapat mengoreksi metode dan status pembayaran dari Booking Detail. Nominal booking, booking website, payment session/callback provider, state terminal, dan closing submitted/approved tetap immutable. |
| Alasan | Customer OTS sering mengisi form lebih dulu lalu menyelesaikan pembayaran dengan metode atau status berbeda; operator memerlukan koreksi yang menjaga expected cash, laporan, dan closing. |
| Alternatif yang dipertimbangkan | Mengedit semua booking termasuk website/provider; membuat transaksi pengganti terpisah; mengubah database langsung tanpa audit. |
| Dampak | Metode cash, QRIS onsite, EDC, dan transfer manual serta status unpaid/pending/paid dapat dikoreksi sesuai role. Tenant/cabang, optimistic lock, idempotency, hashed audit reason, slot/hold, task transfer, checkout add-on non-onsite, expected cash, dan report change feed disinkronkan atomik; add-on onsite tetap terpisah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `49e4cefae4bccf83446b17bdedba841c4c74765c`, release `20260824084125-49e4cef`, rollback `20260824001354-9e4b44e`; authenticated Owner/operator UAT residual dan `BUSINESS_READY=false` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-098 - Kandidat kumulatif SagaView S272 diaktifkan setelah storage gate tertutup

| Field | Isi |
|---|---|
| Tanggal | 2026-08-24 |
| Topik | Guarded production deployment Gallery Frame SagaView |
| Keputusan | Seluruh kandidat SagaView yang sudah siap harus disinkronkan, direkonsiliasi, lalu dideploy dengan backup/restore, exact provenance, atomic switch, health/smoke, service/journal, dan rollback. Otorisasi tidak mencakup SagaBook atau produk lain. |
| Alasan | Gallery Frame Owner perlu kembali menampilkan preview yang dirujuk database secara konsisten, sementara activation sebelumnya wajib tetap fail-closed sampai shared storage dan backup gate benar-benar valid. |
| Alternatif yang dipertimbangkan | Menahan deployment; mengaktifkan tanpa rekonsiliasi backup; memindahkan kembali asset ke release-local storage. |
| Dampak | Backend/Owner S272 aktif dengan shared storage; seluruh 215 asset unik terbaca tanpa integrity error. Studio tutorial tetap pada release aktif sebelumnya. Tidak ada migration, payment/provider, atau upload foto/path/output customer. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; backend/Owner `fe2dcfc57...` / `20260824034431-fe2dcfc`, rollback `20260823091225-c828bd9`; authenticated Owner/operator UAT residual dan `BUSINESS_READY=false` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-097 - Fondasi operasional SagaBook dipromosikan sebagai satu release kumulatif

| Field | Isi |
|---|---|
| Tanggal | 2026-08-24 |
| Topik | Aktivasi production Manual Booking, promo, edit/reschedule, dan laporan |
| Keputusan | Seluruh kandidat operasional yang sudah lolos gate harus digabung pada exact source terbaru, blocker release diperbaiki, lalu dipromosikan melalui backup/restore dan atomic activation. Canary payment/QRIS/WhatsApp customer nyata tidak termasuk otorisasi ini. |
| Alasan | Owner/operator perlu segera mencoba alur operasional yang sinkron dari UI, API, backend, database, dan response tanpa membawa source parsial atau migration terpisah. |
| Alternatif yang dipertimbangkan | Deploy per fitur; menunda sampai operator/pilot tersedia; menjalankan canary provider customer bersamaan. |
| Dampak | Manual Booking direct-first/draft/jadwal/channel, promo visual opsional-voucher, safe edit/reschedule, channel reporting, branch scope, onsite payment, dashboard recovery, closing, dan reports aktif dalam satu release. Lima migration diterapkan dan rollback immutable tersedia. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `9e4b44e5...`, release `20260824001354-9e4b44e`, rollback `20260823203109-0af456c`; Operator UAT/pilot residual dan `BUSINESS_READY=false` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-096 - Manual Booking SagaBook memakai input langsung sebagai jalur utama

| Field | Isi |
|---|---|
| Tanggal | 2026-08-24 |
| Topik | Workflow input booking operasional Owner/operator |
| Keputusan | Manual Booking harus dapat diisi langsung untuk data customer dan detail operasional tanpa mewajibkan copy-paste form. Parser chat tetap tersedia sebagai opsi bantu, bukan prasyarat. |
| Alasan | Booking walk-in/OTA perlu dicatat cepat oleh admin, termasuk nama, WhatsApp, jumlah orang, resource, jadwal, dan pembayaran yang tidak selalu tersedia dalam format form customer. |
| Alternatif yang dipertimbangkan | Mempertahankan parser sebagai satu-satunya jalur; menambah form terpisah di luar dialog; menyimpan chat mentah sebagai sumber booking. |
| Dampak | Dialog menjadi direct-first; parser mengisi field terstruktur; chat mentah tidak dipersist atau dikirim ke API; polling/version refresh ditahan selama dialog terbuka; jadwal awal mengikuti timezone dan waktu klik; validasi, masking PII, tenant/cabang, permission, audit, idempotency, dan read-after-write tetap berlaku. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; direct-entry dan draft/schedule tercakup pada cumulative source `9e4b44e5...` / release `20260824001354-9e4b44e`; Operator UAT/pilot residual |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-095 - Tutorial customer membagi lima langkah menjadi tiga halaman

| Field | Isi |
|---|---|
| Tanggal | 2026-08-24 |
| Topik | Panduan awal Customer Flow SagaView |
| Keputusan | Setelah sesi pemilihan dimulai, customer harus melihat tutorial sebelum memilih frame. Lima langkah dibagi menjadi tiga halaman dengan maksimal dua langkah per halaman, satu judul utama, ikon flat besar, teks ringkas, dan warna yang mengikuti display preset; implementasi pertama memakai Bachelor. |
| Alasan | Admin memerlukan alat bantu penjelasan yang jelas, sedangkan lima langkah dalam satu layar dan judul/deskripsi ganda membuat informasi padat, sulit dibaca, dan menyisakan hierarchy visual yang membingungkan. |
| Alternatif yang dipertimbangkan | Satu halaman lima langkah; tutorial berupa teks saja; tutorial statis dengan warna yang tidak mengikuti preset. |
| Dampak | Customer memahami frame/foto, susun/review estimasi, serta consent/panggil admin sebelum masuk picker. Local-first/no-upload dan pembayaran off-app tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; Studio `ab2af26a...` / `20260823185455-ab2af26`; `BUSINESS_READY=false` sampai UAT studio nyata |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md) |

## DEC-094 - Add-on sesi SagaBook dibayar terpisah di lokasi

| Field | Isi |
|---|---|
| Tanggal | 2026-08-24 |
| Topik | Alokasi pembayaran add-on operasional SagaBook |
| Keputusan | Add-on yang dibuat admin saat sesi berlangsung adalah pembayaran onsite dengan metode dan status sendiri. Nilainya menambah total akhir booking dan expected cash closing, tetapi tidak mengubah subtotal checkout atau nominal sesi payment gateway yang sudah dibuat. |
| Alasan | Tambahan layanan di studio terjadi setelah checkout awal dan dibayar langsung di lokasi; memasukkannya ke ekspektasi gateway akan membuat status pembayaran, rekonsiliasi, serta closing tidak akurat. |
| Alternatif yang dipertimbangkan | Mengubah nominal sesi gateway lama; membuat payment gateway kedua otomatis; hanya mengubah tampilan tanpa ledger terpisah. |
| Dampak | Booking Detail Owner/Staff dan customer memisahkan booking awal, fee gateway, pembayaran onsite, dan total akhir. Backend, finance transaction, ledger, audit, serta closing memakai payment scope eksplisit; tidak ada migration. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; exact source `0af456c723fbdc6b3b569627b628ff52dd786b56`, release `20260823203109-0af456c`, rollback `20260823062531-55ede99`; authenticated Owner/operator UAT dan dua studio pilot masih residual, sehingga `BUSINESS_READY=false` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-093 - Harga cetakan tambahan menjadi authority Owner setelah jatah paket

| Field | Isi |
|---|---|
| Tanggal | 2026-08-23 |
| Topik | Harga cetakan Original tambahan dan workflow estimasi SagaView |
| Keputusan | Owner Dashboard harus dapat mengaktifkan dan mengubah harga rupiah cetakan Original tambahan. Jatah cetak gratis dari paket dipakai lebih dahulu; hanya cetakan di atas jatah yang menambah estimasi total. Pembayaran tetap ditangani staf di lokasi di luar aplikasi. |
| Alasan | Harga tambahan sebelumnya belum memiliki authority eksplisit di Owner Dashboard, sehingga operator tidak mempunyai satu sumber harga yang konsisten setelah jatah paket habis. |
| Alternatif yang dipertimbangkan | Harga tetap hanya disimpan lokal di Studio; semua cetakan dikenai harga; menambahkan proses pembayaran di aplikasi. |
| Dampak | Backend mempertahankan permission, version/checksum, stale conflict, idempotency, audit, dan preservasi setting; Studio tersambung memakai authority cloud. Tidak ada provider, QRIS, rekening, callback, status paid, atau upload foto/path/output. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; backend/Owner `c828bd9d...` / `20260823091225-c828bd9`, Studio `9f81f3d...` / `20260823093252-9f81f3d`; authenticated Owner UAT residual dan `BUSINESS_READY=false` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-092 - Template Booking memakai satu draft server untuk preview dan publish

| Field | Isi |
|---|---|
| Tanggal | 2026-08-21 |
| Topik | Arsitektur dan pengalaman Template Booking SagaBook |
| Keputusan | Global Brand, style dan teks per halaman, preset, Preview Live, serta Publish harus memakai satu snapshot draft server yang sama. Save harus memiliki revision/content hash, preview harus membuktikan draft exact yang dirender, Publish hanya boleh memakai revisi tersebut, dan editor harus memberi canvas mobile proporsional yang lebih besar. |
| Alasan | Preview sebelumnya dapat terlihat tidak berubah, beberapa kontrol tidak benar-benar terhubung, konflik tab tidak terdeteksi, dan layout membuat tampilan mobile terlalu kecil atau tertekan. |
| Alternatif yang dipertimbangkan | Tetap memakai localStorage sebagai authority; publish payload client langsung; autosave tanpa revisi; mempertahankan preview 360 piksel di bawah editor. |
| Dampak | Snapshot kanonik mencakup booking brand, enam warna, dua font, copy sembilan halaman, inheritance, button style, card radius, preset, dan asset font tenant-owned. Draft rehydrate, stale/no-op handling, server preview token/ACK, exact branch-scoped publish, serta canvas 390/430/460 aktif. DEC-091 dipertahankan sebagai keputusan historis save-before-publish tetapi detail tombol kontekstualnya digantikan satu aksi save kanonik. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; exact source `57635d4a6d29218797e1406385fed64d09abf2a0`, release `20260821091334-57635d4`, rollback `20260821073107-161ba76`; authenticated UAT residual dan `BUSINESS_READY=false` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-091 - Global Brand SagaBook wajib disimpan ke preview sebelum publish

| Field | Isi |
|---|---|
| Tanggal | 2026-08-21 |
| Topik | Workflow Template Booking dan Global Brand |
| Keputusan | Edit nama studio, warna, atau font pada Global Brand harus memiliki aksi kontekstual `Simpan untuk Preview`. Preview Live memakai draft yang sudah disimpan; Publish baru boleh dilakukan setelah save preview berhasil. Customer tetap melihat versi published sampai owner menekan Publish. |
| Alasan | Tombol save sebelumnya hanya berada di header sehingga mudah terlewat dan perubahan dapat dipublish tanpa checkpoint preview yang jelas. |
| Alternatif yang dipertimbangkan | Autosave setiap input; mempertahankan save hanya di header; membiarkan Publish langsung memakai form yang belum dipreview. |
| Dampak | Tab Global Brand memiliki tombol dan status dirty; Publish digate oleh state preview tersimpan; header Preview membuka draft preview. Endpoint draft/publish, schema, pricing, payment, dan permission existing tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `DEPRECATED IN PART BY DEC-092`; prinsip save-before-publish tetap `CONFIRMED`, tetapi tombol kontekstual Global Brand dan preview berbasis state browser diganti oleh satu save kanonik serta authority draft server. Release historis `20260821073107-161ba76`. |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-089 - Saga Product menjadi funnel bio dengan penawaran early adopter assisted

| Field | Isi |
|---|---|
| Tanggal | 2026-08-21 |
| Topik | Funnel penjualan SagaBook/SagaView, trial, dan early adopter |
| Keputusan | Aktifkan `sagatech.site/saga-product/` sebagai pintu mobile-first dari bio. SagaBook dan SagaView tetap dapat dipilih satuan; pengunjung dapat melihat UI aktual, video, penawaran, dan CTA trial. Penawaran menyebut trial 14 hari tanpa auto-charge. Early adopter yang berlangganan 1 bulan mendapat total masa aktif 2 bulan; kuota dikonfirmasi saat aktivasi. Tidak ada bundle price. Fulfillment dilakukan assisted per produk dan harus dikonfirmasi sebelum aktivasi. |
| Alasan | Owner studio membutuhkan satu tautan singkat yang menjelaskan masalah sebelum dan setelah sesi tanpa harus memahami arsitektur produk terlebih dahulu. |
| Alternatif yang dipertimbangkan | Mengirim PDF langsung pada pesan pembuka; menyatukan kedua produk sebagai bundle wajib; menaruh video/PDF pada Drive; menunda funnel sampai entitlement otomatis tersedia. |
| Dampak | SagaTech menambah landing, video first-party, viewer/PDF, link bio ber-UTM, WhatsApp, dan analytics allowlist. Runtime, pricing, entitlement, billing, dan business readiness SagaBook/SagaView tidak berubah. Lifecycle SagaBook DEC-029 tetap kanonik sampai release entitlement terpisah; GAP-010 menutup runbook fulfillment. |
| Pemberi keputusan | Andreas / founder |
| Status | Struktur landing dan urutan media `DEPRECATED` oleh DEC-090; trial, early adopter, assisted fulfillment, pilihan satuan, dan batas runtime tetap `CONFIRMED`. SagaTech V24 source `124f55191b2288fc8f2365b83c5472199fa0a310`, production historis `dpl_D1xLKDsFxrVxn3UC1BjP4ftz892x`. |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaView Product](products/sagaview/PRODUCT.md), [Gaps](GAPS.md), [Portfolio Changelog](changelog/PORTFOLIO_CHANGELOG.md) |

## DEC-084 - Rail SagaBook memakai satu ikon per modul bisnis

| Field | Isi |
|---|---|
| Tanggal | 2026-08-20 |
| Topik | Perilaku navigasi dua tingkat dashboard SagaBook |
| Keputusan | Rail kiri hanya berisi Operasional, Katalog, Organisasi, Keuangan, dan Pengaturan. Saat satu ikon dipilih, panel desktop/tablet hanya menampilkan grup tersebut; ikon kotak empat khusus membuka Operasional yang berisi Hari Ini, Task Center, Kalender, dan Booking. Item Operasional tidak boleh diduplikasi menjadi ikon rail terpisah. |
| Alasan | Founder menilai rail dan panel sebelumnya mendobel navigasi sehingga hirarki modul tidak jelas. |
| Alternatif yang dipertimbangkan | Mempertahankan tujuh ikon pintasan sekaligus lima grup; selalu menampilkan seluruh grup pada panel konteks. |
| Dampak | Candidate S260 memfilter panel berdasarkan route/modul aktif, tetap mempertahankan semua grup pada drawer mobile, dan menurunkan visibility modul dari capability user. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source S260 dipush, tervalidasi lokal, belum production-deployed |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md) |

## DEC-083 - SagaBook memakai arah visual dashboard SleekFlow-inspired

| Field | Isi |
|---|---|
| Tanggal | 2026-08-20 |
| Topik | Arah UI/UX dashboard admin SagaBook |
| Keputusan | Dashboard admin menggunakan pola visual SleekFlow sebagai referensi utama: rail modul navy, menu konteks terang, canvas biru-abu, active state biru, panel datar, dan Plus Jakarta Sans. Struktur capability dan identitas SagaBook tetap dipertahankan; aset serta merek proprietary SleekFlow tidak disalin. |
| Alasan | Founder menginginkan dashboard operasional yang lebih ringkas, modern, dan konsisten dengan pola SaaS omnichannel yang sudah familier. |
| Alternatif yang dipertimbangkan | Mempertahankan sidebar tunggal dan font sebelumnya; redesign tanpa referensi produk utama. |
| Dampak | Candidate S254 menerapkan shell dua tingkat dan token visual baru pada dashboard admin tanpa mengubah API, permission, database, atau booking flow. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source S254 dipush, tervalidasi lokal, belum production-deployed |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md) |

## DEC-079 - SagaTech Scope 2 menjadi qualification system

| Field | Isi |
|---|---|
| Tanggal | 2026-08-15 |
| Topik | Positioning dan journey kemitraan SagaTech |
| Keputusan | Scope 2 harus membantu calon mitra memilih model berdasarkan konteks operasi, sumber permintaan, budget, timeline, kesiapan, risiko, dan bukti sebelum handoff WhatsApp; sistem boleh menyatakan belum siap dan tidak boleh menjanjikan hasil finansial. |
| Alasan | Brosur harga saja tidak cukup menyaring kecocokan atau membangun trust yang dapat diperiksa. |
| Alternatif yang dipertimbangkan | Halaman paket statis; kalkulator ROI sebagai jalur utama; CTA WhatsApp tanpa brief. |
| Dampak | Decision Studio, Fit Engine, Risk Map, Proof Lens, dan Decision Passport menjadi journey kanonik Scope 2. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; production active pada `dpl_GTQ96ZbwH3RxxvyTqzZcwD3xHce1` |
| Dokumen terkait | [SagaTech Product](products/sagatech/PRODUCT.md), [SagaTech Dossier](products/sagatech/DOSSIER.md), [SagaTech Changelog](products/sagatech/CHANGELOG.md) |

## DEC-082 - SagaTech memisahkan public claim dan quotation lock Photobooth

| Field | Isi |
|---|---|
| Tanggal | 2026-08-17 |
| Topik | Commercial truth dan branded domain Photobooth |
| Keputusan | Website hanya memublikasikan harga mulai Rp45 juta, opsi booth lengkap/vendor lokal, ownership, self-service dengan PIC, dan batas scope yang stabil. Harga sistem-only Rp37 juta, exact device, renewal, DNP, ongkir, replacement, serta payment limits tidak menjadi janji publik dan harus dikunci pada quotation. Canonical utama adalah `https://sagatech.site`. |
| Alasan | Pertanyaan calon mitra membutuhkan jawaban lengkap tanpa mengubah harga promo, vendor terms, atau asumsi teknis menjadi janji permanen. |
| Alternatif yang dipertimbangkan | Memublikasikan seluruh jawaban chat; mempertahankan FAQ pendek; menjadikan Rp37 juta dan Rp375 ribu sebagai harga tetap. |
| Dampak | Halaman Photobooth, FAQ, simulator V5, quotation checklist, warranty matrix, local-booth handoff, metadata, dan release gate memakai satu commercial truth. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; production active pada `dpl_7kSjSQKiYTbq7HvfXqEvfqs7m7Zf` |
| Dokumen terkait | [SagaTech Product](products/sagatech/PRODUCT.md), [SagaTech Dossier](products/sagatech/DOSSIER.md), [SagaTech Changelog](products/sagatech/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-073 - SagaBook menyamarkan nomor customer secara default di admin

| Field | Isi |
|---|---|
| Tanggal | 2026-08-10 |
| Topik | Perlindungan PII pada Dashboard, Booking list, dan Booking Detail |
| Keputusan | Nomor WhatsApp customer harus tersamarkan secara default. Nomor lengkap hanya boleh diakses melalui tindakan eksplisit Tampilkan, Salin, atau WhatsApp oleh user yang lolos capability serta scope tenant/cabang. |
| Alasan | Data operasional tetap dapat dipakai saat diperlukan tanpa terus-menerus mengekspos PII pada layar dan payload utama admin. |
| Alternatif yang dipertimbangkan | Menampilkan nomor penuh untuk semua role operasional; masking berdasarkan role saja; menghapus akses nomor dari detail. |
| Dampak | Payload dashboard dimasking; endpoint akses PII memakai no-store dan audit tanpa nomor lengkap maupun empat digit terakhir; reveal browser bersifat sementara. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source S171 dipush, belum production-deployed |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-072 - AOGTIVITY memakai permanent participant access untuk fallback WA

| Field | Isi |
|---|---|
| Tanggal | 2026-08-10 |
| Topik | Login peserta dan fallback pengiriman manual |
| Keputusan | Peserta Approved menerima satu link personal yang dapat digunakan ulang sampai admin mencabut atau memutar pass. Link boleh berada pada Sheet Restricted milik founder untuk pengiriman WA manual; sesi browser tetap terbatas dan link bukan sesi permanen. |
| Alasan | Provider WA tidak tersedia, sedangkan operator memerlukan akses yang dapat disalin tanpa terus membuat magic link baru. |
| Alternatif yang dipertimbangkan | Magic link single-use 30 menit; OTP provider baru; login nomor telepon tanpa faktor kepemilikan. |
| Dampak | Migration 030 menambah pass ledger berversi; token HMAC memakai URL fragment dan tidak disimpan mentah; login memeriksa approval/role/banned/policy/status/version; revoke mencabut sesi; Sheet tetap projection dan MySQL tetap source of truth. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; production-deployed, human UAT pending |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-109 - Snap and Fit memakai profil biometrik akun dan topology prototype low-footprint

| Field | Isi |
|---|---|
| Tanggal | 2026-08-26 |
| Topik | Identity, biometric enrollment, dan deployment awal Snap and Fit |
| Keputusan | Customer dan fotografer login Google. Customer dapat membuat profil biometrik opsional sekali melalui liveness plus referensi depan/kiri/kanan, lalu menjalankan face search hanya pada event yang dipilih; BIB tetap fallback dan biometric bukan faktor login/payment. Untuk prototype Madiun 1–2 event/bulan, web tetap di Vercel dan satu API/worker boleh memakai systemd pada VPS shared hanya dengan project-only database/user, Redis ACL/namespace, path, port, Nginx, resource limit, backup, dan rollback. AWS Malaysia tetap provider target. |
| Alasan | Enrollment berulang memperberat pengalaman customer, sedangkan volume prototype belum membenarkan VPS baru. Event scoping, consent/deletion, dan logical isolation menjaga risiko tetap terbatas. |
| Alternatif yang dipertimbangkan | Selfie baru pada setiap pencarian; BIB-only; all-on-VPS; dedicated 4 vCPU/16 GB Docker sejak awal; OpenAI untuk face recognition. |
| Dampak | Source `2aef57a` mengimplementasikan Google OAuth/profile/lifecycle/deletion dan AWS plan. Protected preview exact `167896b`/deployment `dpl_FTPTFFb7Q4WWh6jcp7Bt42151d87` sudah READY dengan backend fail-closed. Real biometric, AWS apply, DNS, Tokopay test/live, dan public activation tetap memerlukan gate terpisah; produk tetap `LOCAL_VALIDATED`. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / LOCAL_VALIDATED / PROTECTED_PREVIEW_DEPLOYED` |
| Dokumen terkait | [Snap and Fit Product](products/snap-and-fit/PRODUCT.md), [Snap and Fit Dossier](products/snap-and-fit/DOSSIER.md), [Snap and Fit Changelog](products/snap-and-fit/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-001 — Repository sebagai single source of truth

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Tata kelola product knowledge |
| Keputusan | Repository `notyourgas/sagaproductknowladge` menjadi single source of truth publik untuk product, business, technical, marketing, dan operational knowledge Saga. Setiap informasi baru yang cukup jelas wajib disinkronkan lintas dokumen, di-commit, dan di-push ke `main`. |
| Alasan | Manusia dan AI agent membutuhkan sumber kanonik yang konsisten, terbarui, dan dapat diaudit. |
| Alternatif yang dipertimbangkan | Knowledge tersebar di percakapan/repo produk; update manual sesekali; update satu file tanpa impact analysis. |
| Dampak | Wajib pull terbaru, klasifikasi informasi, impact analysis, changelog, decision/gap/sync update, validation, commit, push, dan laporan SHA. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED` |
| Dokumen terkait | [README](README.md), [Update Protocol](docs/UPDATE_PROTOCOL.md), [Knowledge Governance](docs/governance/KNOWLEDGE_GOVERNANCE.md), [Sync Status](SYNC_STATUS.md) |

## DEC-002 — SagaBook dan SagaView dijual satuan

| Field | Isi |
|---|---|
| Tanggal | 2026-07-30 |
| Topik | Packaging self-photo SaaS |
| Keputusan | SagaBook dan SagaView memiliki paket serta harga masing-masing. Penjualan bundle ditunda. |
| Alasan | Kedua produk memiliki workflow, account role, entitlement, dan kesiapan operasional yang berbeda. |
| Alternatif yang dipertimbangkan | Menjual hanya sebagai bundle; menyatukan pricing kedua produk. |
| Dampak | Pricing, FAQ, sales messaging, subscription, dan landing harus product-scoped. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaView Product](products/sagaview/PRODUCT.md), [Business Strategy](docs/business/BUSINESS_STRATEGY.md) |

## DEC-003 — Trial dua fase

| Field | Isi |
|---|---|
| Tanggal | 2026-07-30 |
| Topik | Trial SagaBook dan SagaView |
| Keputusan | Trial berjalan 14 hari: hari 1–7 full access dan hari 8–14 plan-limited. Activation tetap harus dibuktikan per produk. |
| Alasan | Pengguna perlu merasakan nilai lengkap sebelum memasuki batas paket. |
| Alternatif yang dipertimbangkan | Trial 7 hari; trial 14 hari dengan akses penuh sepanjang periode; trial tanpa batas product-scoped. |
| Dampak | Backend enforcement, UI countdown, FAQ, pricing, sales copy, entitlement, dan analytics harus konsisten. |
| Pemberi keputusan | Andreas / founder |
| Status | `DEPRECATED` untuk SagaBook oleh DEC-029; tetap berlaku untuk SagaView sampai ada release product-scoped baru. |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaView Product](products/sagaview/PRODUCT.md), [Master Knowledge](CHATGPT_MASTER_KNOWLEDGE.md) |

## DEC-004 — Identity dapat sama, akses tetap product-scoped

| Field | Isi |
|---|---|
| Tanggal | 2026-07-30 |
| Topik | Account, role, dan entitlement |
| Keputusan | Identity dapat ditautkan ke organisasi/produk lain, tetapi role, membership, session, entitlement, subscription, trial, data, dan payment ledger tetap terpisah per produk. Owner SagaBook tidak otomatis menjadi Admin SagaView. |
| Alasan | Menghindari privilege escalation dan kebingungan account lintas produk. |
| Alternatif yang dipertimbangkan | Satu role global; satu session global; entitlement otomatis berdasarkan email yang sama. |
| Dampak | Authentication, permission, account linking, billing, audit, dan integration contract harus product-scoped dan deny-by-default. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED` |
| Dokumen terkait | [Authentication and Permissions](docs/technical/AUTHENTICATION_AND_PERMISSIONS.md), [Saga Platform](products/saga-platform/PRODUCT.md) |

## DEC-005 — Finance Tracker Go adalah SagaFin

| Field | Isi |
|---|---|
| Tanggal | 2026-07-29 |
| Topik | Identitas produk finance |
| Keputusan | Finance Tracker Go dan SagaFin adalah produk yang sama dan tidak boleh dihitung sebagai dua produk. |
| Alasan | Menghindari duplikasi roadmap, status, dan knowledge. |
| Alternatif yang dipertimbangkan | Mempertahankan keduanya sebagai produk terpisah. |
| Dampak | Registry, reporting, feature scope, changelog, dan knowledge memakai nama SagaFin dengan provenance nama lama. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED` |
| Dokumen terkait | [SagaFin Product](products/sagafin/PRODUCT.md), [Portfolio](docs/SAGA_PRODUCT_PORTFOLIO.md) |

## DEC-006 — Repository knowledge bersifat public-safe

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Security dan privacy repository |
| Keputusan | Repository tidak boleh menyimpan secret, credential, token, PII, raw receipt/callback, tenant/device/account identifier, database dump, private evidence URL/path, atau detail vulnerability exploitable. |
| Alasan | Repository dibagikan kepada manusia dan AI agent serta tersedia publik. |
| Alternatif yang dipertimbangkan | Menyimpan evidence operasional mentah di repository yang sama. |
| Dampak | Hanya ringkasan public-safe yang disinkronkan; evidence restricted tetap berada pada store berizin. |
| Pemberi keputusan | Andreas / founder dan governance repository |
| Status | `CONFIRMED` |
| Dokumen terkait | [Knowledge Governance](docs/governance/KNOWLEDGE_GOVERNANCE.md), [Data Privacy](docs/technical/DATA_PRIVACY.md) |

## DEC-007 — Status delivery, activation, dan business readiness dipisahkan

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Readiness dan klaim |
| Keputusan | Local validation, deployment, provider activation, dan business readiness adalah status berbeda. Dummy, fixture, simulation, log lokal, atau HTTP 200 tidak membuktikan provider/business activation. |
| Alasan | Mencegah klaim progress yang melampaui evidence. |
| Alternatif yang dipertimbangkan | Satu status gabungan untuk seluruh readiness. |
| Dampak | Product docs, changelog, sales claim, AI answer, dan release report wajib menyebut evidence level secara eksplisit. |
| Pemberi keputusan | Andreas / founder dan governance repository |
| Status | `CONFIRMED` |
| Dokumen terkait | [Status Legend](docs/STATUS_LEGEND.md), [Deployment Process](docs/technical/DEPLOYMENT_PROCESS.md) |

## DEC-008 — Paket, limit, dan trial SagaBook/SagaView

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Kontrak komersial produk self-photo SaaS |
| Keputusan | SagaBook: Basic Rp500.000/bulan (1 cabang, 3 staff), Growth Rp950.000/bulan (3 cabang, 10 staff), Pro Rp1.500.000/bulan (maksimal 10 cabang, 30 staff self-service); kebutuhan di atas Pro memakai kontrak Custom. Trial hari 1–7 memakai full access dengan guardrail 2 cabang, owner + 4 staff, dan 30 booking aktif/confirmed; hari 8–14 grace read-only; setelah hari 14 suspended. SagaView: Growth Rp200.000/bulan (1 device, 10 frame aktif, 3 preset, offline 24 jam, 2 GB aset frame cloud, laporan dasar) dan Pro Rp500.000/bulan (4 device, 50 frame aktif, 10 preset, offline 168 jam, 10 GB aset frame cloud, laporan lanjutan, activity log, priority support); kebutuhan di atas Pro memakai penawaran Custom. Kontrak trial SagaView tetap product-scoped dan tidak diubah oleh release platform SagaBook ini. Booking SagaBook serta sesi/foto SagaView dipasarkan sebagai unlimited dengan fair-use; foto SagaView tetap lokal dan tidak dihitung sebagai storage cloud. Trial tidak auto-charge dan tetap product-scoped. |
| Alasan | Customer membutuhkan paket yang mudah dibandingkan, sementara sistem memerlukan batas server-authoritative yang aman dan dapat diaudit. |
| Alternatif yang dipertimbangkan | Pro tanpa batas; paket multi-term publik; satu harga/bundle; trial tanpa guardrail. |
| Dampak | Pricing, entitlement, quota, UI, billing, sales copy, trial, dan acceptance test wajib konsisten. Implementasi dan production activation tetap membutuhkan provenance source/release. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; limit frame SagaView 10/50 pada keputusan ini `DEPRECATED` oleh `DEC-039`, sedangkan harga dan benefit lainnya tetap |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaView Product](products/sagaview/PRODUCT.md), [Business Strategy](docs/business/BUSINESS_STRATEGY.md) |

## DEC-009 — Policy default, privacy, offboarding, dan support

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Policy operasional produk self-photo SaaS |
| Keputusan | Policy default SagaBook dapat dioverride tenant: satu reschedule gratis minimal 24 jam sebelum sesi; pembatalan minimal 48 jam menerima refund 100% dikurangi fee provider yang tidak dapat dikembalikan; 24–48 jam menerima 50%; kurang dari 24 jam atau no-show tidak mendapat refund; refund selalu membutuhkan persetujuan operator; pembatalan oleh studio menawarkan refund penuh atau reschedule gratis. Baseline kedua produk: data aktif selama subscription, akses export 14 hari setelah offboarding, penghapusan data operasional maksimal 30 hari setelah permintaan terverifikasi, audit/security log 90 hari, tiket support 180 hari, dan catatan keuangan/legal mengikuti hukum yang berlaku. Support Senin–Sabtu 10.00–18.00 WIB; P1 maksimal 4 jam kerja, P2 1 hari kerja, P3 3 hari kerja. Foto SagaView tetap lokal. |
| Alasan | Sales, billing, customer care, privacy, dan incident handling membutuhkan kontrak yang konsisten sebelum pilot bisnis. |
| Alternatif yang dipertimbangkan | Refund otomatis; policy tunggal yang tidak dapat dioverride; retention tanpa batas; SLA tanpa jam layanan. |
| Dampak | Legal copy, customer request, operator approval, retention job, support queue, onboarding, dan sales handoff harus menggunakan policy ini atau policy tenant yang lebih eksplisit. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED` |
| Dokumen terkait | [Data Privacy](docs/technical/DATA_PRIVACY.md), [Payment Flow](docs/technical/PAYMENT_FLOW.md), [Founding Studio Pilot](docs/business/FOUNDING_STUDIO_PILOT.md) |

## DEC-010 — Founding Studio Pilot dan exit criteria business-ready

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Validasi business readiness SagaBook dan SagaView |
| Keputusan | Jalankan Founding Studio Pilot 14 hari untuk minimal 3 studio per produk; studio yang sama boleh mencoba keduanya tetapi akun, subscription, bukti, dan evaluasi tetap terpisah. Onboarding assisted maksimal 60 menit, tanpa setup fee untuk cohort pertama, feedback hari 3/7/14, dan hari ke-15 kembali ke harga daftar atau berhenti. Business-ready membutuhkan seluruh exit criteria pada runbook pilot, termasuk penggunaan nyata, core journey minimal 95% tanpa engineer, provider/recovery/SLA lulus, tidak ada incident critical, dan minimal 2 dari 3 studio per produk melanjutkan berbayar. |
| Alasan | Deployment teknis tidak membuktikan produk dapat dijual dan dipakai bisnis nyata secara berulang. |
| Alternatif yang dipertimbangkan | Langsung mass launch; pilot tanpa target kuantitatif; satu cohort gabungan tanpa pemisahan produk. |
| Dampak | Status tetap `NEEDS CONFIRMATION` untuk business readiness sampai cohort menghasilkan evidence agregat yang memenuhi semua gate. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED` |
| Dokumen terkait | [Founding Studio Pilot](docs/business/FOUNDING_STUDIO_PILOT.md), [Status Legend](docs/STATUS_LEGEND.md), [Sales Strategy](docs/business/SALES_STRATEGY.md) |

## DEC-011 - SagaBook public privacy, retention, deletion, dan offboarding

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Kebijakan publik dan data lifecycle SagaBook |
| Keputusan | Andreas menyetujui seluruh keputusan P01-P18 untuk implementasi dan review legal. Studio menjadi Controller untuk data booking customer dan SagaBook/SagaDev menjadi Processor; SagaBook/SagaDev menjadi Controller independen untuk identity, billing, security, support, compliance, dan analytics teragregasi. Consent booking wajib berversi; marketing dan izin foto terpisah serta tidak preselected. Retention target: booking PII 24 bulan lalu anonymize; ledger 5 tahun atau lebih bila hukum mewajibkan; bukti transfer manual 90 hari; expired hold 30 hari; support conversation/attachment 180/30 hari; app/security-audit log 90/365 hari; backup encrypted rolling 30 hari. Paid cancellation memberi read-only/export 30 hari dan penghapusan data eligible maksimal 90 hari setelah jendela export. Persetujuan hanya mengizinkan implementasi dan legal review; policy tetap belum aktif dan belum dipublikasikan. |
| Alasan | Produk memerlukan kontrak data lifecycle dan batas klaim publik yang eksplisit sebelum penjualan SaaS tanpa batas. |
| Alternatif yang dipertimbangkan | Publikasi langsung tanpa legal/implementation gate; retention tanpa kategori; consent gabungan; penghapusan langsung tanpa export window. |
| Dampak | Source, UI consent, policy versioning, retention/deletion jobs, export/offboarding, incident runbook, vendor disclosure, legal pages, sales claim, QA, release, dan rollback harus mengikuti keputusan ini. Bila berbeda dengan baseline umum DEC-009, ketentuan SagaBook yang lebih spesifik pada DEC-011 berlaku. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [Data Privacy](docs/technical/DATA_PRIVACY.md), [Gaps](GAPS.md) |

## DEC-012 — Branding signature SagaBook dan SagaView

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Branding product surface |
| Keputusan | Semua surface aplikasi, public, dan customer SagaBook menampilkan tepat satu `Powered by SagaBook`; SagaView menampilkan tepat satu `Powered by SagaView`. Signature harus halus tetapi terbaca, accessible, responsif, tidak menutupi konten, dan tidak dimasukkan ke foto, hasil cetak, export, invoice, atau receipt. |
| Alasan | Produk memerlukan attribution konsisten tanpa mengganggu operasi atau artifact bisnis customer. |
| Alternatif yang dipertimbangkan | Tanpa signature; watermark fixed; watermark masuk ke output customer. |
| Dampak | Shell, storefront, template, visual regression, accessibility, forced-colors, dan public knowledge harus memeriksa presence tepat satu serta mencegah cross-brand label. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaView Product](products/sagaview/PRODUCT.md) |

## DEC-013 — SagaDevs sebagai parent hub dan Preview-only release

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Arsitektur public hub dan deployment SagaDevs |
| Keputusan | SagaDevs menjadi parent product hub dan overview layanan. SagaBook, SagaView, serta Sagafin tetap memiliki landing page masing-masing. UI/UX Sprint 1–5 dideploy sebagai Vercel Preview lebih dulu; domain production tidak diubah sampai visual UAT disetujui. Showroom harus menggunakan capture dan workflow source produk, bukan fabricated demo. |
| Alasan | Product discovery membutuhkan satu pintu yang konsisten tanpa mencampur product landing, pricing, account, data, atau operational workflow lintas produk; Preview menutup risiko visual sebelum promotion production. |
| Alternatif yang dipertimbangkan | Satu landing gabungan untuk seluruh detail produk; fabricated interactive demo; langsung promote ke production tanpa Preview UAT. |
| Dampak | Navigation, showroom, CTA, content ownership, deployment gate, noindex, dan future Super Admin harus menjaga boundary public hub versus produk. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED` |
| Dokumen terkait | [SagaDevs Product](products/sagadevs/PRODUCT.md), [SagaDevs Dossier](products/sagadevs/DOSSIER.md), [Portfolio](docs/SAGA_PRODUCT_PORTFOLIO.md) |

## DEC-014 — SagaDevs memakai source-preserving visual refinement

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Batas perubahan visual SagaDevs |
| Keputusan | Source, original style, keluarga font, komposisi tujuh section, dan fitur interaktif SagaDevs harus dipertahankan. Refinement hanya mencakup typography, hierarchy, spacing, density, placement, responsive behavior, restrained motion, performance, dan accessibility navigation. Arah redesign `ui-ux-sprints-1-5-preview-v1` ditolak. Setelah Motion Polish v3 disetujui, logo 3D diperbesar 1,5× dan digeser kiri sebagai `source-preserving-hero-scale-v4`, lalu dipromosikan ke production `sagadevs.com`. |
| Alasan | Founder menginginkan website yang lebih rapi tanpa kehilangan karakter, fitur menarik, dan familiaritas source sebelumnya. |
| Alternatif yang dipertimbangkan | Information architecture baru, font utama baru, penghapusan fitur lama, dan promotion langsung ke production. |
| Dampak | Audit dan perubahan berikutnya wajib memakai source composition sebagai baseline; penghapusan atau redesign komponen memerlukan keputusan baru. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED` |
| Dokumen terkait | [SagaDevs Product](products/sagadevs/PRODUCT.md), [SagaDevs Dossier](products/sagadevs/DOSSIER.md), [SagaDevs Changelog](products/sagadevs/CHANGELOG.md) |

## DEC-015 — AOGTICVITY memakai Master Recap 17 Agustus 2026

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Kontrak event dan identitas produk AOGTICVITY |
| Keputusan | Nama produk terbaru adalah AOGTICVITY. PDF Master Recap Lomba 17 Agustus 2026 menjadi sumber keseluruhan data aplikasi untuk 8 tim dan 10 lomba. Durasi boleh ditentukan sementara oleh sistem dan tetap dapat diubah admin; lomba dengan peserta seluruh tim tidak meminta input nama peserta. |
| Alasan | Public, player, leader, admin, live projection, dan backend harus memakai kontrak event yang sama tanpa memaksa data roster yang tidak dibutuhkan. |
| Alternatif yang dipertimbangkan | Mempertahankan konfigurasi lama enam tim; mengunci durasi sebelum konfirmasi; meminta nama peserta untuk setiap lomba seluruh tim. |
| Dampak | Master data, schedule builder, roster rule, result policy, UI semua role, migration, audit, UAT, dan knowledge publik memakai 8 tim/10 lomba. Klausa nama Tim 7/Tim 8 yang provisional diselesaikan oleh DEC-023; keputusan open lain tetap tercatat sebagai gap. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; klausa nama produk AOGTICVITY `DEPRECATED` oleh `DEC-047`, sedangkan kontrak master recap, 8 tim, 10 lomba, durasi editable, dan roster seluruh tim tetap berlaku |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-063 - Waktu hadir dan mulai AOGTIVITY sama-sama 14.30 WIB

| Field | Isi |
|---|---|
| Tanggal | 2026-08-08 |
| Topik | Penyamaan waktu hadir dan waktu mulai AOGTIVITY |
| Keputusan | Waktu hadir peserta dan waktu mulai acara sama-sama 14.30 WIB. Opening Tim & Yel-yel tetap 14.30, Sing Song 14.45, lomba pertama 15.00, dan estimasi selesai 19.20 WIB. |
| Alasan | Founder meminta label hadir dan mulai disederhanakan menjadi satu waktu yang sama. |
| Alternatif yang dipertimbangkan | Mempertahankan hadir 14.00; menggeser seluruh lomba; menghapus label hadir. |
| Dampak | Master data version 2026.6, hero, info, timeline, admin defaults, test, dan release memakai 14.30. Jadwal MySQL 10 lomba, roster, hasil, dan migration 027 tidak berubah. Security gate release sekaligus menutup advisory high dependency transitif dengan `nanoid` 3.3.17. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; runtime `f26da5e87dc8d56729befe5f9c538cd04038674d`, Hostinger `20260808T053225Z`, Vercel `dpl_CUkHFWTxh9jnuKWgW54Z1Np2h2Li`; human operational UAT tetap residual |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-070 - Nama Lingkarin Angka dan penugasan panitia AOGTIVITY final

| Field | Isi |
|---|---|
| Tanggal | 2026-08-09 |
| Topik | Finalisasi nama lomba dan pembagian panitia AOGTIVITY |
| Keputusan | `Trenggiling Bolak-Balik` diganti menjadi `Lingkarin Angka` pada slot 17.30 selama 20 menit. Master tetap berisi 10 lomba dan memiliki 12 penugasan panitia; Suit Karton serta Voli Air dibagi Grup A/B, sedangkan Name Tag Ripped memakai satu penugasan tanpa grup. |
| Alasan | Founder mengonfirmasi daftar lomba dan panitia final sebagai overlay terbaru terhadap master recap. |
| Alternatif yang dipertimbangkan | Mempertahankan nama lama; menggabungkan panitia lomba paralel; membuat grup semu untuk Name Tag Ripped. |
| Dampak | Master data version, agenda, detail lomba, admin master data, validation, tests, release, dan legacy slug memakai kontrak baru. Jadwal MySQL, peserta, roster, hasil, standing, serta schema tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; runtime `c9a6702094ea36088c44040656f638d3db28da57`, Hostinger `20260809T075137Z`, Vercel `dpl_D1ubBCWkFs6ENp9CqPz5Fv25zwYE`; authenticated operational UAT tetap residual |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-064 - Polling frame stabil dan paket hanya menagih tambahan kategori

| Field | Isi |
|---|---|
| Tanggal | 2026-08-08 |
| Topik | Stabilitas galeri dan kontrak harga paket SagaView |
| Keputusan | Polling cloud tidak boleh menerapkan ulang katalog ketika tenant, version, dan checksum identik; pilihan, urutan, URL aset, dan posisi scroll operator harus tetap. Original pertama termasuk paket dan bernilai gratis; frame kategori berbayar hanya menambahkan harga kategorinya. Extra Original berikutnya tetap mengikuti biaya extra print yang dikonfigurasi. |
| Alasan | Rekonsiliasi setiap polling membuat galeri tampak refresh dan pilihan berubah. Pricing lama mengenakan base print pada Special sehingga Original yang sudah termasuk paket ikut terhitung bayar. |
| Alternatif yang dipertimbangkan | Menghentikan polling; selalu rebuild katalog; memberi debounce visual saja; mengenakan base print untuk semua kategori; menjadikan Special pemakai credit paket. |
| Dampak | Runtime memakai fingerprint dan update in-place; package credit hanya untuk nonpremium; review membedakan surcharge kategori; paket stale direkonsiliasi saat simpan. Tidak ada migration atau perubahan artwork, foto customer, payment, subscription, device lease, SagaBook, maupun Saga Platform. |
| Pemberi keputusan | Andreas / founder melalui instruksi memperbaiki refresh frame dan menjadikan Original termasuk paket |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; backend `8fac4f681d45660da27afdd72ba36460d4bd6d0c` / `20260808134902-8fac4f6`, Studio `91d7bd7bf13d6dcf7d386431d652a9cf9f3cdefa` / `20260808134902-91d7bd7`; authenticated UAT tetap residual |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Master Knowledge](CHATGPT_MASTER_KNOWLEDGE.md), [Gaps](GAPS.md) |

## DEC-065 - Izin foto memakai empat tindakan dan galeri hanya untuk pilihan manual

| Field | Isi |
|---|---|
| Tanggal | 2026-08-08 |
| Topik | Penyederhanaan consent penggunaan foto pada akhir sesi SagaView |
| Keputusan | Setelah aksi lanjut pada Review, tampilkan empat tindakan: izinkan semua foto, hanya foto yang sudah dipilih, pilih beberapa foto secara manual, atau jangan gunakan foto. Semua tindakan selain pilihan manual harus menyimpan keputusan dan langsung melanjutkan penyelesaian sesi; hanya pilihan manual yang membuka wizard galeri. Tidak ada pilihan aktif otomatis. |
| Alasan | Wizard besar sejak awal menambah langkah, memuat banyak thumbnail yang belum dibutuhkan, dan membuat customer harus menyimpan ulang pilihan yang sebenarnya sudah eksplisit. |
| Alternatif yang dipertimbangkan | Mempertahankan radio + preview + satu tombol simpan; selalu membuka galeri; menghapus scope foto pilihan existing; memilih default otomatis. |
| Dampak | Dialog menjadi dua step choices/specific; persistence, policy snapshot, folder-copy, export, finish, permission, dan privacy boundary lama tetap dipakai. Tidak ada backend, migration, atau mutasi data lama. |
| Pemberi keputusan | Andreas / founder melalui instruksi alur pop-up empat tombol |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source S144 `76f06a8a59a1bb88ad140250faaf2db1a8f1ce51` aktif kumulatif melalui Studio S147 `df959ccbba2a69306d4aa50795b5aa35e875ffe43` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Master Knowledge](CHATGPT_MASTER_KNOWLEDGE.md), [Gaps](GAPS.md) |

## DEC-066 - S147 memakai exact-production integration dan guarded release

| Field | Isi |
|---|---|
| Tanggal | 2026-08-08 |
| Topik | Jalur integrasi dan release metadata no-upload SagaView |
| Keputusan | S147 wajib dibentuk dari exact source production, melewati local gate, authenticated UAT terkontrol, backup/restore, candidate+rollback rehearsal, atomic switch, live rollback, dan independent post-verification. Deployment berhenti fail-closed bila lineage, sesi aktif, data preservation, service, security header, smoke, atau rollback tidak hijau. |
| Alasan | Backend SagaView berbagi repository dengan SagaBook sehingga merge/rebase ke `main` dapat membawa perubahan produk lain. Boundary privacy juga memerlukan bukti runtime, bukan hanya test kandidat. |
| Alternatif yang dipertimbangkan | Merge ke repository `main` bersama SagaBook; deploy kandidat langsung; menunda release setelah semua gate hijau. |
| Dampak | Backend `0cda8a09` dan Studio `df959ccb` dirilis sebagai `20260808225730-0cda8a0` dan `20260808225730-df959cc`; rollback S146 tersedia; SagaBook dan Saga Platform tidak berubah. |
| Pemberi keputusan | Andreas / founder melalui persetujuan seluruh rekomendasi laporan harian |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; `BUSINESS_READY` tetap terpisah |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-067 - Metadata sesi historis dipertahankan tanpa cleanup production

| Field | Isi |
|---|---|
| Tanggal | 2026-08-08 |
| Topik | Penanganan metadata lokal historis SagaView |
| Keputusan | Lakukan dry-run agregat read-only, jangan mengubah row historis, redaksi field lokal pada response, dan larang field lokal baru pada client serta server. Cleanup production memerlukan keputusan founder baru. |
| Alasan | Redaksi read-time dan larangan write baru menutup exposure tanpa risiko mengubah riwayat sesi atau memerlukan rollback data. |
| Alternatif yang dipertimbangkan | Rewrite seluruh row saat deploy; cleanup bertahap; mempertahankan response lama tanpa redaksi. |
| Dampak | Sebelum/sesudah release tetap 31 sesi, 31 row berlabel folder, 15 row dengan key foto lokal, 14 row dengan key output lokal, dan nol embedded image. Tidak ada mutasi database; response live aman dan payload baru ditolak 422. |
| Pemberi keputusan | Andreas / founder melalui persetujuan rekomendasi default aman |
| Status | `CONFIRMED / PRODUCTION_ACTIVATED`; cleanup historis tidak diotorisasi |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Data Privacy](docs/technical/DATA_PRIVACY.md) |

## DEC-068 - Authenticated UAT SagaView dijalankan terkontrol

| Field | Isi |
|---|---|
| Tanggal | 2026-08-08 |
| Topik | Lingkungan dan data untuk UAT authenticated SagaView |
| Keputusan | Gate pre-release memakai credential, tenant, device, session, dan database sintetis/disposable. Production hanya menerima smoke nonmutating atau negative yang tidak mengirim foto/path/customer data. UAT operator pada folder Windows nyata tetap gate terpisah sebelum `BUSINESS_READY`. |
| Alasan | Auth/session boundary perlu dibuktikan tanpa memakai data customer, mengonsumsi entitlement perangkat nyata, atau mengubah tenant production. |
| Alternatif yang dipertimbangkan | Memakai akun/customer production; hanya unit test tanpa request pipeline; menunda seluruh release sampai UAT manusia. |
| Dampak | Focused backend authenticated flow dan browser acceptance selesai dengan data sintetis; live API 422, CORS, health, dan exact asset diperiksa tanpa mutasi customer. |
| Pemberi keputusan | Andreas / founder melalui persetujuan rekomendasi authenticated UAT terkontrol |
| Status | `CONFIRMED`; UAT Windows nyata dan `BUSINESS_READY` masih `NEEDS CONFIRMATION` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-069 - Screening SagaView berikutnya memprioritaskan export dan recovery lokal

| Field | Isi |
|---|---|
| Tanggal | 2026-08-08 |
| Topik | Prioritas screening vertikal berikutnya SagaView |
| Keputusan | Setelah S147, prioritas pertama adalah export/output dan recovery/quota pada Windows: permission/write failure, disk full, partial write, crash recovery, safe cleanup, retry/cancel, dan network capture no-upload. |
| Alasan | Area local-first tersebut paling dekat dengan hasil customer dan masih `NOT_SCREENED`; kegagalan filesystem dapat merusak output atau membuat operator mengulang pekerjaan. |
| Alternatif yang dipertimbangkan | Melanjutkan fitur baru; screening entitlement Owner; price/payment hold lebih dulu. |
| Dampak | Slice berikutnya dimulai dari failure matrix dan acceptance criteria, menggunakan filesystem sementara/data sintetis, tanpa mengubah pricing, provider, atau produk lain. |
| Pemberi keputusan | Andreas / founder melalui persetujuan seluruh rekomendasi laporan harian |
| Status | `CONFIRMED / READY` |
| Dokumen terkait | [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md), [SagaView Product](products/sagaview/PRODUCT.md) |

## DEC-062 - Kategori Owner authoritative dan urutan dikelola Studio

| Field | Isi |
|---|---|
| Tanggal | 2026-08-08 |
| Topik | Sinkronisasi dan urutan kategori frame SagaView |
| Keputusan | Owner Console menjadi sumber tunggal nama, status aktif, dan harga kategori. Studio Console wajib mengganti katalog lokal secara exact dari konfigurasi Owner dan tidak boleh mengarang kategori fallback. Studio boleh mengubah urutan kategori melalui satu simpan tenant/device-scoped dengan exact active set dan revision guard; urutan tersimpan berlaku pada Owner, Studio, dan default kategori customer, dengan `Original` sebagai tie-break deterministik ketika urutan sama. Metadata legacy yang tidak dikenali dipetakan saat dibaca ke kategori aktif pertama tanpa memutasi frame lama. |
| Alasan | Fixture `Basic`/`Premium` dan cache lokal membuat kategori Owner dan Studio berbeda, sedangkan urutan kategori belum dapat disesuaikan operator. Fallback diam-diam juga berisiko mengubah kategori/harga tanpa keputusan Owner. |
| Alternatif yang dipertimbangkan | Mempertahankan fixture Studio; menyinkronkan hanya nama tanpa status/harga; menyimpan urutan hanya di localStorage; selalu memaksa `Original` pertama tanpa memberi kontrol Studio; memigrasikan seluruh metadata legacy saat deploy. |
| Dampak | Owner rename mempertahankan slug dan sort order; Studio General menambah drag/naik/turun/satu simpan; API order memakai device credential dan optimistic revision; customer membuka kategori aktif pertama sesuai urutan; paket/promo direkonsiliasi. Tidak ada migration atau perubahan artwork, slot, foto customer, payment, subscription, device lease, session, atau produk lain. |
| Pemberi keputusan | Andreas / founder melalui instruksi menyinkronkan kategori Owner/Studio dan memberi pengurutan di Studio Console |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; backend `e6a7f97941c6b93f88fbd90e09044a4e8fa699b6` / `20260808020447-e6a7f97`, Studio `c4f664fc5ad6ec1ac3ef992fc7a75b9e7205b666` / `20260808020447-c4f664f`; authenticated Owner/Studio UAT tetap residual |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Master Knowledge](CHATGPT_MASTER_KNOWLEDGE.md), [Gaps](GAPS.md) |

## DEC-061 - Manajemen banyak frame memakai satu penyimpanan transaksional

| Field | Isi |
|---|---|
| Tanggal | 2026-08-08 |
| Topik | Manajemen metadata banyak frame SagaView |
| Keputusan | Owner dapat memilih maksimal 100 frame, menyiapkan perubahan nama, kategori, harga default/khusus, dan status per frame atau secara serentak, lalu menyimpan seluruh perubahan dengan satu tombol `Simpan semua`. Seluruh patch wajib divalidasi dan diterapkan dalam satu transaksi; jika satu target invalid, lintas workspace, hilang, tidak berizin, atau snapshot stale, tidak ada perubahan parsial dan edit UI harus tetap tersedia untuk retry. |
| Alasan | Menyimpan satu per satu memperlambat operator dan meningkatkan risiko kategori, harga, nama, atau status antar-frame tidak konsisten. |
| Alternatif yang dipertimbangkan | Tetap memakai save per frame; hanya memperluas batch kategori; auto-save setiap field; menerima partial success dan meminta operator mencari item gagal. |
| Dampak | Owner Gallery menambah dialog multi-frame dan satu CTA final; backend menambah endpoint metadata tenant-scoped dengan optimistic lock catalog/workspace; master, draft aktif, dan published aktif tetap mengikuti `DEC-057`. Artwork, slot, foto customer, pricing paket, payment, subscription, device, dan session tidak berubah. |
| Pemberi keputusan | Andreas / founder melalui instruksi menambahkan manajemen keseluruhan frame dan satu tombol save |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `369f01140e3db0144d189fb781acdad91cfe3fc5`; release `20260807173443-369f011`; authenticated Owner UAT tetap residual |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Master Knowledge](CHATGPT_MASTER_KNOWLEDGE.md), [Gaps](GAPS.md) |

## DEC-060 - Identitas administratif SagaView berasal dari workspace aktivasi

| Field | Isi |
|---|---|
| Tanggal | 2026-08-07 |
| Topik | Identitas workspace Studio dan akses Changelog Owner |
| Keputusan | Label akun/workspace administratif Studio wajib berasal dari konfigurasi aktivasi server-authoritative. `brand.studioName` tetap dapat diedit sebagai identitas visual, tetapi tidak boleh menentukan workspace aktif. Owner Dashboard wajib menyediakan Changelog pada kelompok `AKUN`, dan `Cloud vN` dijelaskan sebagai revision katalog per workspace, bukan versi aplikasi atau jumlah frame. |
| Alasan | Nama brand lama pada satu workspace membuat device yang benar terlihat seperti membuka akun lain. Changelog Owner juga hilang dari navigasi, sementara perbedaan angka Cloud antar-akun menimbulkan kesan versi aplikasi tidak sinkron. |
| Alternatif yang dipertimbangkan | Menyamakan brand secara manual setiap kali aktivasi; memakai nama brand sebagai identitas administratif; hanya menampilkan Changelog pada Studio; memaksa revision Cloud sama global untuk semua workspace. |
| Dampak | Studio shell memisahkan workspace server-authoritative dari brand editable; Owner menambah route/menu/data release Changelog; repair data hanya boleh exact-match, idempoten, transactional, dan audited. Revision katalog tetap tenant-scoped. Tidak ada perubahan pricing, entitlement, payment, device lease, session, foto customer, atau schema. |
| Pemberi keputusan | Andreas / founder melalui instruksi memperbaiki akun target dan memulihkan Changelog Dashboard |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; backend `c2a05076` / `20260807161105-c2a0507`, Studio `10bcaaae` / `20260807161105-10bcaaa`; authenticated Owner/Studio UAT tetap residual sebelum `BUSINESS_READY` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [Master Knowledge](CHATGPT_MASTER_KNOWLEDGE.md), [Gaps](GAPS.md) |

## DEC-059 - Durasi akhir Lomba 9, Lomba 10, dan Awarding AOGTIVITY

| Field | Isi |
|---|---|
| Tanggal | 2026-08-07 |
| Topik | Finalisasi durasi tiga blok terakhir AOGTIVITY 17 Agustus 2026 |
| Keputusan | Lomba 9/Voli Air berdurasi 30 menit pada 18.05–18.35, Lomba 10/Name Tag Ripped berdurasi 30 menit pada 18.35–19.05, dan Awarding & Closing berdurasi 15 menit pada 19.05–19.20. Ketiga durasi confirmed, tetapi tetap dapat diedit admin untuk recovery kondisi lapangan. |
| Alasan | Founder meminta ketiga durasi dipersingkat dan seluruh susunan acara dihitung ulang. |
| Alternatif yang dipertimbangkan | Mempertahankan 60/45/30 menit; mengurangi durasi tanpa menggeser blok berikutnya; mengubah jam mulai acara. |
| Dampak | Estimasi selesai berubah dari 20.20 menjadi 19.20 WIB. Master data version 2026.5, schedule builder, UI semua role, migration MySQL 027, audit, tests, release, dan rollback memakai kontrak yang sama tanpa mengubah peserta, hasil, atau assignment operator. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; runtime `d97547acf92d68ad8567401858b76e27adbd0f56`, Hostinger `20260807T161422Z`, Vercel `dpl_4oWi3Yt4x8BsGKDmMbBcA36A9JBP`, migration 027; human operational UAT tetap residual |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-058 - Rundown AOGTIVITY dimulai pukul 14.30 WIB

| Field | Isi |
|---|---|
| Tanggal | 2026-08-07 |
| Topik | Perubahan waktu operasional AOGTIVITY 17 Agustus 2026 |
| Keputusan | Registrasi ulang dan briefing dimulai 14.00 WIB. Acara dimulai 14.30 WIB dengan Opening Tim & Yel-yel 15 menit, Sing Song 15 menit, lima lomba, Break 15 menit, lima lomba, lalu Awarding & Closing. Durasi lomba dan penutupan tetap editable/provisional sampai dikunci panitia. |
| Alasan | Founder mengubah jam mulai acara menjadi 14.30 dan meminta seluruh susunan dihitung ulang sesuai durasi yang sudah ada. |
| Alternatif yang dipertimbangkan | Mempertahankan rundown 12.00; memotong durasi agar selesai pada jam lama; menggeser hanya opening tanpa menggeser seluruh lomba. |
| Dampak | Master data version 2026.4, landing, agenda publik, schedule builder, admin warning, reload lintas perangkat, timeline, test, dan migration MySQL 026 memakai kontrak yang sama. Jam provisional menghasilkan lomba pertama 15.00, Break 16.55, sesi kedua 17.10, Awarding & Closing 19.50, dan estimasi selesai 20.20 WIB. Migration mengarsipkan jadwal migration 025, menaikkan schedule version, menulis audit, dan menyediakan rollback tanpa mengubah peserta, hasil, atau assignment operator. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED` untuk struktur dua sesi; waktu hadir 14.00 `DEPRECATED` oleh `DEC-063` dan klausa durasi provisional `DEPRECATED` oleh `DEC-059`. Release historis aktif melalui runtime `6ec56e5b7e6859581d5a678a21b27971f10a5c14`, Hostinger `20260807T154156Z`, Vercel `dpl_6hKz6JJ2s2vogcLXQLFEBNEZuWEF`, migration 026 |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-057 - Kategori frame memakai harga default kategori kecuali ada override eksplisit

| Field | Isi |
|---|---|
| Tanggal | 2026-08-07 |
| Topik | Sinkronisasi kategori dan harga frame SagaView |
| Keputusan | Perubahan kategori single maupun batch wajib menyinkronkan master, draft aktif, dan published aktif secara transactional. Batch kategori menghapus override harga per-frame lama sehingga harga efektif mengikuti default kategori baru; override cabang yang memang eksplisit tetap berlaku. Setiap perubahan berhasil wajib menaikkan versi/checksum katalog dan revision workspace. |
| Alasan | Kategori published yang stale serta override harga lama membuat kategori dan harga di Owner/Studio berbeda setelah batch edit. Katalog perlu sinyal versi baru agar konsumen tidak memakai konfigurasi lama. |
| Alternatif yang dipertimbangkan | Hanya mengubah master; mempertahankan seluruh override lama; memaksa operator membersihkan harga satu per satu; memperbaiki data tanpa menutup jalur tulis. |
| Dampak | Service kategori, UI Galeri Frame, response audit, cache/catalog invalidation, recovery data terarah, test integrasi, release, dan UAT wajib mengikuti kontrak ini. Missing/cross-workspace membatalkan transaksi tanpa perubahan parsial. |
| Pemberi keputusan | Andreas / founder melalui instruksi memperbaiki kategori dan harga yang tidak sinkron |
| Status | `CONFIRMED`; production backend `f05c919a` / `20260807045115-f05c919`, Studio `05c5fda0` / `20260807045115-05c5fda`; authenticated Owner UAT masih residual sebelum `BUSINESS_READY`. |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [Feature Coverage Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md) |

## DEC-056 - Batch Import memiliki aksi selesai dan Galeri Frame mendukung batch kategori

| Field | Isi |
|---|---|
| Tanggal | 2026-08-07 |
| Topik | Penyelesaian Batch Import dan pengelolaan kategori banyak frame SagaView |
| Keputusan | Setelah batch import completed, failed, atau cancelled, Owner harus mendapat ringkasan dan tombol `Selesai` yang selalu terlihat; Escape dan tombol tutup juga harus dapat menutup dialog. Checkbox Galeri Frame digunakan untuk export atau mengubah kategori 1-100 frame terpilih ke kategori aktif tanpa membuka tiap frame. Batch kategori harus transactional, tenant+membership scoped, dan membatalkan seluruh aksi bila satu frame tidak tersedia atau lintas workspace. |
| Alasan | Operator tidak boleh terjebak pada dialog import panjang dan tidak perlu membuka puluhan frame satu per satu hanya untuk menyamakan kategori. |
| Alternatif yang dipertimbangkan | Hanya mengandalkan tombol tutup di header; auto-close tanpa ringkasan; edit kategori satu per satu; update parsial ketika sebagian frame invalid. |
| Dampak | Owner Console menambah footer status akhir, close via Escape, pilihan kategori massal, serta endpoint metadata tenant-scoped. Tidak ada perubahan artwork, slot, foto customer, pricing, payment, subscription, device/session, atau migration. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; backend source/release `f515dd7a1066b2c6b5244bb1f5bc48d306430768` / `20260807023502-f515dd7`; Studio source/release `05c5fda07a342d2977d8e6e3d836adb17a84605b` / `20260807023502-05c5fda`; authenticated Owner UAT tetap residual |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-055 - Owner dan Studio SagaView wajib memakai workspace yang sama

| Field | Isi |
|---|---|
| Tanggal | 2026-08-07 |
| Topik | Penyelarasan workspace Owner Console dan Studio Console SagaView |
| Keputusan | Tenant yang dikonfirmasi server menjadi sumber request Owner sebelum API pertama. Link Studio wajib membawa workspace target dan hasil aktivasi wajib cocok. Saat berpindah workspace, Studio mengarsipkan state dan metadata runtime lama per workspace, membersihkan state aktif lintas tenant, memulihkan target bila tersedia, lalu bootstrap dan reload. |
| Alasan | Komputer yang sebelumnya membuka studio lain tidak boleh menampilkan nama, pengaturan, katalog, antrean, atau referensi sesi workspace lama saat Owner membuka Studio Console workspace target. |
| Alternatif yang dipertimbangkan | Mempercayai tenant URL/session storage; memakai satu local state global; hanya mengganti nama studio; selalu menghapus seluruh state tanpa arsip per workspace. |
| Dampak | Owner launcher dan response API memperoleh verifikasi workspace; Studio state menjadi tenant-scoped. Tidak ada migration atau perubahan pricing, entitlement, payment, device/session, foto customer, maupun data tenant. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; backend source/release `85ec0f64f08d7f80769480e0b7217cad55dd1591` / `20260806224422-85ec0f6`; Studio source/release `07454264ad3c95d5fb5157135a333f6139bef054` / `20260806224441-0745426`; Owner UAT dua workspace nyata tetap residual |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-054 - Batch import SagaView memvalidasi workspace sebelum memilih file

| Field | Isi |
|---|---|
| Tanggal | 2026-08-07 |
| Topik | Pemulihan context tenant dan session pada Batch Import SagaView |
| Keputusan | Pemilih file dinonaktifkan sampai server memvalidasi tenant, membership, role staff, dan subscription untuk tab aktif. Target workspace wajib terlihat. URL/local storage tidak boleh mengalahkan server-auth tenant; context stale hanya boleh dipulihkan dalam session dan tenant yang sama. Preflight dan create harus terikat context tervalidasi, resume key harus tenant+membership scoped, dan perubahan context saat upload berhenti fail-closed dengan error bertipe serta pilihan file aman dipertahankan. |
| Alasan | Operator tidak boleh memilih 50-100 file lalu baru menerima pesan context generik, dan stale tab tidak boleh berisiko mengarahkan import atau resume ke tenant lain. |
| Alternatif yang dipertimbangkan | Validasi hanya setelah file dipilih; mempercayai URL/local storage; selalu memaksa login ulang; otomatis berpindah tenant tanpa konfirmasi server. |
| Dampak | Dua endpoint context dan middleware validasi ditambahkan tanpa migration. Pricing, entitlement, payment, device/session, foto customer, serta data tenant tidak berubah. Kandidat S133 tetap terpisah dan wajib direbase ke atas S134 sebelum deploy. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; backend source/release `902e5dd81919168b1978c8bfbcd62303920184a6` / `20260806212915-902e5dd`; Studio rebuild `20260806213012-3b66f8d`; authenticated Owner UAT 50-100 file nyata pada dua akun masih residual |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-053 - Rundown AOGTIVITY dimulai pukul 12.00 WIB dalam dua sesi lomba

| Field | Isi |
|---|---|
| Tanggal | 2026-08-07 |
| Topik | Struktur waktu dan urutan operasional AOGTIVITY 17 Agustus 2026 |
| Keputusan | Registrasi ulang dan briefing dimulai 11.30 WIB. Acara dimulai 12.00 WIB dengan Opening Tim & Yel-yel 15 menit, Sing Song 15 menit, lima lomba, Break 15 menit, lima lomba, lalu Awarding & Closing. Durasi lomba dan penutupan tetap editable/provisional sampai dikunci panitia. |
| Alasan | Founder memerlukan alur acara yang dimulai lebih awal, mudah dipahami peserta, dan memiliki jeda eksplisit di antara dua sesi berisi masing-masing lima lomba. |
| Alternatif yang dipertimbangkan | Mempertahankan mulai 13.00; menaruh seluruh 10 lomba tanpa break; mempertahankan Makan Bersama sebagai agenda setelah seluruh lomba. |
| Dampak | Master data version 2026.3, landing, agenda publik, schedule builder, admin warning, reload lintas perangkat, timeline, test, dan migration MySQL 025 memakai kontrak yang sama. Jam provisional menghasilkan Awarding & Closing 17.20 dan estimasi selesai 17.50 WIB. Migration mengarsipkan jam lama, menaikkan schedule version, menulis audit, dan menyediakan rollback tanpa mengubah assignment operator. |
| Pemberi keputusan | Andreas / founder |
| Status | `DEPRECATED` untuk kontrak waktu oleh `DEC-058`; release historis tetap `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED` pada runtime `1dc0532991bd8bf70ba3db906880581b34bd5329`, Hostinger `20260806T225940Z`, Vercel `dpl_7HfPz4QWhcAJqiajAei9RHZyXhk7`, dan migration 025 |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-052 - Hierarchy visual AOGTIVITY mengikuti poster event founder

| Field | Isi |
|---|---|
| Tanggal | 2026-08-06 |
| Topik | Identitas event dan visual system AOGTIVITY |
| Keputusan | AOGTIVITY menjadi nama acara utama, 17 Agustus 2026 menjadi tanggal resmi, dan Army of God Madiun menjadi identitas penyelenggara. Referensi poster diterjemahkan menjadi lime, navy, magenta, halftone, petir, spark, koin, dan handheld-console frame tanpa mengganti Plus Jakarta Sans atau kontrak mobile-first. |
| Alasan | Visual aplikasi perlu konsisten dengan materi acara resmi dan tidak lagi menampilkan Pixel Matchday sebagai seolah-olah nama event. |
| Alternatif yang dipertimbangkan | Mempertahankan header Pixel Matchday; menyalin poster sebagai background raster; mengganti font utama dengan pixel font. |
| Dampak | Landing/header, theme CSS, asset pipeline, dan regression visual berubah; role, auth, API, data, domain, dan infrastructure identifier tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; visual source `9543450696760666b9ec50a19f918c3381c5d9cf` aktif secara kumulatif melalui runtime `6ec56e5b7e6859581d5a678a21b27971f10a5c14`, Hostinger `20260807T154156Z`, dan Vercel `dpl_6hKz6JJ2s2vogcLXQLFEBNEZuWEF`; visual UAT founder tetap residual |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-051 - Batch import SagaView memiliki preflight, duplicate policy, dan control center

| Field | Isi |
|---|---|
| Tanggal | 2026-08-07 |
| Topik | Operasional lanjutan batch import 50-100 template frame SagaView |
| Keputusan | Sebelum upload, Owner harus melihat preflight kuota frame aktif, storage, dan estimasi publish/draft. Duplikat checksum+geometri harus dapat dilewati, dibuat copy, atau disimpan sebagai draft review. Batch harus memiliki riwayat, notifikasi selesai, cancel aman, laporan CSV, serta bulk retry gagal, publish draft, ganti kategori, dan remove draft/item gagal. Semua kontrol tetap tenant+membership scoped dan hasil yang sudah published/draft tidak boleh terhapus saat cancel. |
| Alasan | Resumable upload S121 sudah mengatasi putus jaringan, tetapi operator masih membutuhkan prediksi kapasitas, keputusan duplikat, recovery pasca-import, dan pengelolaan hasil puluhan frame tanpa membuka editor satu per satu. |
| Alternatif yang dipertimbangkan | Mempertahankan S121 tanpa control center; selalu skip duplikat; selalu auto-publish; menyediakan CSV saja; memindahkan seluruh processing ke browser. |
| Dampak | Backend menambah migration aditif untuk duplicate policy, counter skipped/removed, acknowledgement, fingerprint, dan relasi duplikat; tiga endpoint kontrol ditambahkan. Frontend menambah preflight, history, notification, CSV, selection, dan bulk actions. Pricing, Growth 50/Pro 100, payment, device/session, foto customer, dan source Studio tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source/release `b6af5797fb6fdcea499e727ee2bdb1e4dc666165` / `20260806200400-b6af579`; rollback S121 dipertahankan; authenticated Owner UAT import 50-100 file nyata pada dua akun masih residual |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-050 - Batch import SagaView memakai upload resumable dan antrean server

| Field | Isi |
|---|---|
| Tanggal | 2026-08-06 |
| Topik | Keamanan dan ketahanan batch import 50-100 template frame SagaView |
| Keputusan | Batch import menerima maksimal 100 `.sagaview-frame` atau satu ZIP. Upload harus memakai chunk, checksum, retry, dan resume; server menyimpan batch/item secara durable, memprosesnya serial melalui queue, serta memperlihatkan hasil per item. File invalid tidak membatalkan item valid, dan publish yang ditolak mempertahankan draft. ZIP harus fail-closed terhadap traversal, folder, entry non-template/duplikat, expanded size berlebih, dan compression bomb. |
| Alasan | Import 50-100 frame tidak boleh bergantung pada satu request/browser session atau mengalami kegagalan jaringan serupa export ZIP sebelumnya. Operator juga harus dapat melanjutkan pekerjaan tanpa mengulang seluruh batch. |
| Alternatif yang dipertimbangkan | Mempertahankan proses sequential di browser; satu upload/request besar tanpa resume; all-or-nothing import; auto-publish tanpa draft preservation; menaikkan timeout server saja. |
| Dampak | Backend menambah schema batch/item additive, endpoint upload/status tenant-scoped, queue serial, TTL purge, dan rate limit. Browser mengirim chunk 4 MB dengan SHA-256 dan maksimal lima retry otomatis. Growth tetap 50, Pro tetap 100; pricing, payment, device/session, foto customer, dan source Studio tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `e850d6c7542c10e97309ca045ebe2f700a488ebf`, backend release `20260806133407-e850d6c`, Studio release `20260806133407-3b66f8d`; authenticated Owner UAT 50-100 file nyata dan dua akun tetap residual |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-049 - ZIP bulk export SagaView disiapkan server-side

| Field | Isi |
|---|---|
| Tanggal | 2026-08-06 |
| Topik | Stabilitas export ZIP Galeri Frame besar |
| Keputusan | Satu atau dua frame tetap diunduh langsung. Tiga sampai 100 frame disiapkan sebagai satu ZIP tenant-neutral pada private temporary storage backend, lalu browser melakukan satu native download. Export ID harus deterministik agar retry idempotent, paket berumur 30 menit, akses tenant-scoped, dan satu kegagalan membatalkan seluruh arsip. |
| Alasan | ZIP client-side berhenti pada 39 dari 51 frame dengan `Network Error` karena browser memegang artwork dan paket besar di memori sekaligus. Server-side preparation mengurangi tekanan RAM browser dan tetap menghasilkan satu download. |
| Alternatif yang dipertimbangkan | Memperbesar timeout client-side; memecah menjadi beberapa ZIP; menurunkan batas pilihan; mempertahankan client-side ZIP dengan concurrency lebih kecil. |
| Dampak | Backend menambah endpoint authenticated tenant-scoped untuk prepare/download dan scheduler purge. Arsip tetap kompatibel dengan batch import, tenant-neutral, tanpa foto customer. Pricing, Growth 50/Pro 100, payment, device/session, schema, dan Studio source tidak berubah. Klausa `DEC-048` bahwa ZIP dibuat client-side menjadi deprecated; threshold satu-dua versus tiga atau lebih tetap berlaku sampai batas 100. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `ea432e977d02ada8f4b7289bfbd43c6e56941f9a`, backend release `20260806122125-ea432e9`, Studio release `20260806122126-3b66f8d`, rollback `20260806111019-555682b` / `20260806111020-3b66f8d`; authenticated Owner UAT 51 frame nyata, retry, dan dua akun tetap residual sebelum `BUSINESS_READY` mass-scale |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-048 - Tiga atau lebih bulk export SagaView dikemas sebagai ZIP

| Field | Isi |
|---|---|
| Tanggal | 2026-08-06 |
| Topik | Threshold packaging bulk export Galeri Frame SagaView |
| Keputusan | Satu atau dua frame terpilih tetap diunduh sebagai file `.sagaview-frame` terpisah. Tiga frame atau lebih dikemas menjadi satu ZIP client-side yang berisi file template tenant-neutral yang sama. ZIP hanya boleh diunduh setelah seluruh template berhasil disiapkan; kegagalan satu template membatalkan seluruh arsip tanpa partial download. |
| Alasan | Founder ingin export puluhan frame hanya memicu satu download agar browser tidak membanjiri operator dengan banyak file atau permintaan izin multiple-download. Threshold tiga mempertahankan alur sederhana untuk satu atau dua template. |
| Alternatif yang dipertimbangkan | Seluruh jumlah tetap direct download; dua atau lebih selalu ZIP; format bundle multi-template baru; ZIP server-side. |
| Dampak | Tombol/helper text Galeri Frame mengikuti jumlah pilihan; schema `.sagaview-frame`, sanitasi tenant/customer, dan import tetap kompatibel. ZIP dibuat di browser tanpa route, migration, pricing, entitlement, payment, device/session, foto customer, atau perubahan Studio source. Klausa DEC-044 bahwa setiap pilihan selalu diunduh terpisah menjadi deprecated, sementara selection/filter/export massal lainnya tetap berlaku. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / HISTORICAL PRODUCTION`; source `555682bb749fc2c97a16172bbf09de2b6d8026d4`, backend release `20260806111019-555682b`; klausa ZIP dibuat client-side `DEPRECATED` oleh `DEC-049`, sedangkan threshold satu-dua direct download dan tiga atau lebih ZIP tetap berlaku sampai batas 100 |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-047 - Nama produk menjadi AOGTIVITY dengan domain tetap

| Field | Isi |
|---|---|
| Tanggal | 2026-08-06 |
| Topik | Rebrand produk event dan batas compatibility identifier |
| Keputusan | Nama produk kanonik berubah dari AOGTICVITY menjadi **AOGTIVITY** untuk seluruh surface yang aman diubah. Domain root dan role tetap memakai `aogticvities.fun`. Slug repository/path deploy, environment variable, cookie/session prefix, database, service, header, cache prefix, dan identifier integrasi `aogticvity` dipertahankan agar sesi, data, integrasi, dan rollback tidak terputus. |
| Alasan | Founder meminta satu nama produk baru di seluruh pengalaman pengguna tanpa mengganti domain atau memaksakan migrasi identifier teknis yang berisiko. |
| Alternatif yang dipertimbangkan | Mengganti domain; mengganti semua identifier teknis sekaligus; hanya mengganti logo; mempertahankan nama lama. |
| Dampak | UI, metadata, PWA, aset, pesan WhatsApp baru, dokumentasi aktif, Better Auth, dan issuer TOTP baru memakai AOGTIVITY. Label TOTP yang telah tersimpan pada authenticator pengguna tidak dapat diubah dari server, tetapi kode lama tetap valid. Histori release mempertahankan nama lama sebagai provenance. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source runtime `e4c217b36a215b94922785f97a14b828ff87826a`, Hostinger `20260806T093015Z`, Vercel `dpl_2ZfuhtLs4v8crJ1g3NnRyv8TSzU9`; business readiness keseluruhan tetap `BLOCKED` |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-046 - Chatbot SagaDev product-scoped dan ditingkatkan melalui guarded knowledge evaluation

| Field | Isi |
|---|---|
| Tanggal | 2026-08-06 |
| Topik | Batas knowledge, gaya respons, dan peningkatan berkala chatbot SagaDev |
| Keputusan | Chatbot hanya membantu informasi produk SagaDev yang tersedia. Jawaban harus natural, hangat, ringkas, grounded pada dokumen `CONFIRMED`, membedakan production/candidate/roadmap, dan meminta maksimal satu klarifikasi bila pertanyaan masih mungkin terkait produk. Topik yang benar-benar di luar SagaDev dijawab dengan fallback natural yang mengarahkan kembali ke SagaBook, SagaView, atau produk SagaDev lain. Peningkatan per jam berarti knowledge sync, prompt/retrieval/RAG evaluation, drift monitoring, dan guarded rollout; bukan fine-tuning bobot otomatis. |
| Alasan | Founder ingin AI makin akurat mengikuti perubahan produk tanpa menjawab topik umum, mengarang status, mencampur produk, atau membocorkan data tenant/customer. |
| Alternatif yang dipertimbangkan | Menjawab seluruh topik umum; menganggap semua unknown sebagai knowledge gap; fine-tuning otomatis tiap jam; mengunggah dokumen/customer chat privat ke provider; menyatukan SagaBook/SagaView. |
| Dampak | Inventory surface/model/provider wajib didahulukan. Corpus hanya memakai knowledge canonical public-safe. Unknown produk tetap dapat menjadi knowledge gap/human handoff, sedangkan out-of-scope tidak membuat tiket palsu. Pertanyaan account-specific wajib melalui API terautentikasi/terotorisasi. Prompt injection, cross-tenant, secret, PII, payment, dan foto customer fail-closed. Promotion wajib memakai eval, backup/rollback, smoke, dan status AI terpisah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; implementasi awal source `73de3f5541006dbe9eeed0abc00a39fbe5989998` `AI_EVAL_VALIDATED / AI_KNOWLEDGE_NOT_PROMOTED`, production belum berubah |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md), [Master Knowledge](CHATGPT_MASTER_KNOWLEDGE.md), [Gaps](GAPS.md) |

## DEC-045 - Galeri Frame SagaView mendukung batch import dan auto-publish

| Field | Isi |
|---|---|
| Tanggal | 2026-08-06 |
| Topik | Import puluhan portable frame template tanpa membuka editor satu per satu |
| Keputusan | Owner dapat membuka `Batch import` langsung dari Galeri Frame, drag-and-drop atau memilih sampai 100 file `.sagaview-frame`, lalu sistem memvalidasi, membuat draft, dan mencoba mempublish setiap template valid secara berurutan. Kategori dicocokkan pada akun tujuan atau fallback ke kategori pertama/Basic dan tetap dapat diedit setelah import. |
| Alasan | Pemindahan katalog 40-50 frame antar akun tidak boleh mengharuskan operator masuk ke halaman editor dan mengimpor satu file demi satu file. |
| Alternatif yang dipertimbangkan | Mempertahankan import satu file; menerima hanya ZIP/bundle baru; menghentikan seluruh batch pada error pertama; membuang draft ketika publish gagal; mengabaikan category/key collision. |
| Dampak | Galeri memperoleh modal drag-and-drop, batas 100 file, progress dan status per file, strict decoder template v1, collision-safe key, category matching/fallback, sequential draft/publish, invalid-file continuation, serta draft preservation saat publish ditolak. Backend tetap mengotorisasi permission, entitlement/limit aktif, storage, dan publish. Tidak ada route, migration, pricing, payment, device/session, foto customer, atau Studio runtime baru. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `1657c16ca3e05dd442db66ad11177f13edae1d37`, backend release `20260806092647-1657c16`, Studio release `20260806092648-3b66f8d`, rollback `20260806071707-7397954` / `20260806071733-3b66f8d`; authenticated Owner UAT 40-100 file nyata pada dua akun masih residual sebelum `BUSINESS_READY` mass-scale |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-044 - Galeri Frame SagaView mendukung pilihan dan export massal

| Field | Isi |
|---|---|
| Tanggal | 2026-08-06 |
| Topik | Pemilihan banyak frame pada Galeri Frame SagaView |
| Keputusan | Owner dapat memilih frame satu per satu atau memakai `Pilih semua hasil` untuk seluruh frame yang sedang tampil sesuai pencarian/filter, lalu mengekspor semua pilihan. Pilihan di luar filter tetap dipertahankan sampai dikosongkan. Setiap frame tetap diekspor sebagai file `.sagaview-frame` terpisah agar kompatibel dengan import yang sudah aktif. |
| Alasan | Memindahkan keseluruhan atau sebagian besar katalog tidak boleh mengharuskan operator membuka dan mengekspor frame satu per satu. |
| Alternatif yang dipertimbangkan | Export per frame saja; select-all selalu seluruh katalog tanpa mengikuti filter; membuat format bundle baru yang belum kompatibel dengan import; mengekspor semua otomatis tanpa review pilihan. |
| Dampak | Galeri Frame memperoleh checkbox per kartu, select-all filtered results, partial state, jumlah pilihan, clear, dan sequential batch download. Jalur validasi serta sanitasi template versi 1 dipakai ulang; API, migration, pricing, entitlement, payment, device/session, foto customer, dan Studio runtime tidak berubah. Browser dapat meminta izin beberapa download. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `73979542ceeb8fc11e658c7d27346ca983dc163f`, backend release `20260806071707-7397954`, Studio release `20260806071733-3b66f8d`; klausa setiap frame selalu direct download `DEPRECATED` oleh `DEC-048`, sedangkan selection/filter/export massal lainnya tetap berlaku; authenticated Owner UAT tetap residual sebelum `BUSINESS_READY` mass-scale |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-016 — Deploy public prototype AOGTICVITY ke Vercel

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | Public prototype release AOGTICVITY |
| Keputusan | Deploy seluruh perubahan AOGTICVITY yang sudah lulus gate lebih dulu ke domain public Vercel agar dapat dicoba. Deployment publik tidak mengaktifkan MySQL/auth production yang belum aman. |
| Alasan | Founder membutuhkan URL yang dapat dibuka dari mana saja sebelum finalisasi auth, persistence multi-device, custom domain, dan UAT. |
| Alternatif yang dipertimbangkan | Menunggu seluruh backend production selesai; mempertahankan hanya dark staging internal; mempromosikan deployment lama dengan provenance yang salah. |
| Dampak | Public prototype tersedia di `https://olimpiade-kemerdekaan.vercel.app`; delivery menjadi `PRODUCTION_DEPLOYED`, tetapi activation tetap `NOT_PRODUCTION_ACTIVATED`. UI wajib tetap melabeli prototype dan API database fail-closed. |
| Pemberi keputusan | Andreas / founder |
| Status | `DEPRECATED` untuk klausa auth belum aktif oleh DEC-019; keputusan memakai public Vercel tetap berlaku sebagai histori delivery |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Status Legend](docs/STATUS_LEGEND.md) |

## DEC-017 — Fonnte tenant routing dan persiapan auto-trial SagaDev

| Field | Isi |
|---|---|
| Tanggal | 2026-07-31 |
| Topik | WhatsApp tenant routing dan signup trial SagaBook/SagaView |
| Keputusan | Implementasikan secara lokal routing Fonnte SagaBook dengan SagaDev-managed sebagai default, opsi token Fonnte milik studio, dan manual-only. Implementasikan secara lokal signup SagaBook/SagaView yang dapat mengaktifkan trial 7 hari tanpa approval owner atau verifikasi email. Deployment production auto-trial ditahan sampai ada approval baru. |
| Alasan | Studio memerlukan default WhatsApp yang siap dipakai tanpa kehilangan opsi membawa provider sendiri; calon pengguna juga membutuhkan onboarding trial yang lebih cepat, tetapi perubahan identity/provisioning harus tetap melewati release gate terpisah. |
| Alternatif yang dipertimbangkan | Satu credential global tanpa override; mewajibkan credential setiap studio; mempertahankan approval manual untuk semua signup; langsung mengaktifkan auto-trial di production. |
| Dampak | Routing credential harus tenant-scoped dan encrypted; delivery menyimpan sender snapshot; owner setting dan canary wajib diuji. Auto-trial harus idempotent, product-scoped, tepat 7 hari, tidak membuat tagihan, dan login tetap fail-closed sampai provisioning ready. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; production S71 `DEPLOYED` dan `ACTIVATED` pada release `20260731181921-378bcdf`; production S72 `HOLD` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaView Product](products/sagaview/PRODUCT.md), [Gaps](GAPS.md) |

## DEC-018 — AOGTICVITY memakai festival motion system

| Field | Isi |
|---|---|
| Tanggal | 2026-08-01 |
| Topik | Arah UI/UX dan motion AOGTICVITY |
| Keputusan | Buat keseluruhan UI/UX AOGTICVITY lebih fun dan hidup menggunakan public animation library yang layak, tetapi pertahankan mobile-first canvas, Plus Jakarta Sans, Feather-style icons, serta fungsi yang sudah ditentukan. Motion harus menarik tanpa membuat hierarchy, font, icon, spacing, atau workflow operator kembali berantakan. |
| Alasan | Founder menilai UI sebelumnya terlalu statis dan membutuhkan feedback/karakter yang lebih kuat setelah masalah hierarchy mobile dibereskan. |
| Alternatif yang dipertimbangkan | CSS animation saja; animasi dekoratif berat; mengganti font/icon/design system; redesign desktop lebar. |
| Dampak | Motion for React menjadi layer route/state/gesture/layout; canvas-confetti dibatasi ke success bernilai tinggi; reduced-motion wajib; visual QA mobile 400 px dan desktop mobile-canvas menjadi release gate. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source dan public production release terverifikasi |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Status Legend](docs/STATUS_LEGEND.md) |

## DEC-019 - AOGTICVITY memakai password auth tanpa MFA wajib di Vercel

| Field | Isi |
|---|---|
| Tanggal | 2026-08-01 |
| Topik | Public identity architecture dan kebijakan MFA AOGTICVITY |
| Keputusan | AOGTICVITY tetap memakai public Vercel dan admin MFA tidak wajib. Password auth harus tetap database-backed dengan forced bootstrap change, HttpOnly session, expiry, rate limit, RBAC, suspend/revoke, dan audit. Vercel memakai guarded HTTPS proxy ke backend Hostinger; MySQL tidak boleh dibuka ke internet. |
| Alasan | Founder menginginkan akses yang lebih sederhana dan tetap dapat dicoba melalui URL Vercel tanpa mengorbankan session server-side atau membuka database publik. |
| Alternatif yang dipertimbangkan | Tetap mewajibkan TOTP; membiarkan Vercel sebagai localStorage prototype; membuka MySQL langsung ke dynamic Vercel egress. |
| Dampak | MFA menjadi opsional. Public login dan database session aktif melalui Vercel; owner password claim telah diselesaikan pada release registrasi 2 Agustus 2026. Activation keseluruhan tetap menunggu operations UAT dan physical rehearsal. Klausa auth belum aktif pada DEC-016 digantikan oleh keputusan ini. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source dan public production runtime terverifikasi |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Status Legend](docs/STATUS_LEGEND.md) |

## DEC-020 - AOGTICVITY menghapus participant demo dan mengaktifkan registrasi MySQL

| Field | Isi |
|---|---|
| Tanggal | 2026-08-02 |
| Topik | Sumber data pendaftaran dan kesiapan trial AOGTICVITY |
| Keputusan | Hapus data participant demo dan localStorage registration. Finalisasi public registration agar submit tersimpan pada MySQL, muncul pada authenticated admin verification desk, dan dapat segera dipakai mendaftar. Canonical event master tidak dihapus. |
| Alasan | Form browser-local dan 80 participant fixture tidak dapat dipakai lintas perangkat atau dianggap sebagai pendaftaran nyata. |
| Alternatif yang dipertimbangkan | Mempertahankan demo sambil menunggu seluruh event workflow selesai; mengimpor fixture ke production; membuka database langsung dari Vercel. |
| Dampak | Registrasi memakai server validation, consent, anti-bot, rate limit, idempotency, receipt, transaksi, RBAC, optimistic concurrency, dan audit. Auth dan registration menjadi `PRODUCTION_ACTIVATED`; activation produk keseluruhan tetap menunggu rehearsal operasi hari-H. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source dan public production runtime terverifikasi |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-021 - AOGTICVITY mengikat link dan dashboard ke role admin

| Field | Isi |
|---|---|
| Tanggal | 2026-08-02 |
| Topik | Assignment role, navigasi, dan scope lomba AOGTICVITY |
| Keputusan | Admin menetapkan role akun dan tim leader. Pengguna tidak memilih role; setelah login server mengarahkan akun ke home kanonik admin, operator, leader, atau player. Leader hanya mengelola timnya, player hanya membaca profil/tim/penugasan terhubung, dan operator tidak memperoleh menu konfigurasi admin. |
| Alasan | Role berbasis URL atau pilihan pengguna berisiko membuka workspace yang salah dan membuat alur hari-H membingungkan. |
| Alternatif yang dipertimbangkan | Role selector setelah login; satu dashboard admin bersama untuk admin/operator; PIN tim leader; hanya menyembunyikan menu tanpa enforcement server. |
| Dampak | Route dan API memakai session/database sebagai sumber role. Perubahan assignment mencabut session lama. Roster perwakilan dan status lomba menjadi persisten, versioned, idempotent, permission-scoped, dan diaudit. UAT role nyata serta rehearsal multi-device tetap wajib sebelum business-ready. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source dan public production runtime terverifikasi, authenticated role UAT masih menunggu |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-022 - AOGTICVITY memakai taxonomy komunitas Teen dan Youth

| Field | Isi |
|---|---|
| Tanggal | 2026-08-04 |
| Topik | Kategori utama dan subcategory pendaftaran AOGTICVITY |
| Keputusan | Hapus kategori demo dari pendaftaran baru. Kategori final adalah `TEEN` dengan `CG teen 1` sampai `CG teen 6`, serta `SOUTH, WEST, CENTRAL` dengan `CG youth 1` sampai `CG youth 8`. |
| Alasan | Form dan operasi peserta harus memakai struktur komunitas aktual, bukan distrik dan nama CG contoh. |
| Alternatif yang dipertimbangkan | Mempertahankan South/Central/West; menyimpan label panjang sebagai primary key; menghapus atau menebak pemetaan record lama. |
| Dampak | UI memakai label final; persistence memakai kode stabil `Teen`/`Youth`; API dan MySQL menegakkan pasangan kategori-subcategory. Record lama dipertahankan sebagai legacy read-only agar audit dan rollback aman. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source dan public production runtime terverifikasi |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-023 - AOGTICVITY menetapkan nama final Tim 7 dan Tim 8

| Field | Isi |
|---|---|
| Tanggal | 2026-08-04 |
| Topik | Identitas dua tim terakhir AOGTICVITY |
| Keputusan | Tim 7 memakai nama **Team Kindness** dengan arti Kebaikan dan Tim 8 memakai nama **Team Patience** dengan arti Kesabaran. |
| Alasan | Founder meminta kedua tim memiliki nama buah Roh berbahasa Inggris agar konsisten dengan enam tim sebelumnya. |
| Alternatif yang dipertimbangkan | Tetap memakai Tim 7/Tim 8; nama buah Roh lain seperti Goodness, Gentleness, atau Self-Control. |
| Dampak | Label kanonik UI dan profil tim berubah; ID `team-7`/`team-8`, warna, anggota, assignment, roster, hasil, dan leaderboard tetap sama. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source, migration, Hostinger, dan public Vercel runtime terverifikasi |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-024 - AOGTICVITY memakai safe delete untuk peserta admin

| Field | Isi |
|---|---|
| Tanggal | 2026-08-04 |
| Topik | Penghapusan peserta pada platform admin |
| Keputusan | Admin memperoleh tombol `Hapus` dan filter Aktif/Dihapus. Aksi tersebut memakai lifecycle `Withdrawn`, bukan hard delete database: akses, sesi, assignment tim, dan roster dicabut sementara audit serta histori dipertahankan. |
| Alasan | Admin perlu menghilangkan pendaftaran ganda/batal dari operasi aktif tanpa merusak referensi hasil, roster, audit, atau recovery insiden. |
| Alternatif yang dipertimbangkan | Hard delete seluruh relasi; mempertahankan label Arsipkan; menyembunyikan record hanya di browser. |
| Dampak | Delete wajib admin-only, same-origin, idempotent, version-checked, transactional, dan memerlukan alasan audit. UI memisahkan record aktif dan dihapus; export hanya memuat peserta aktif. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source dan public production runtime terverifikasi, authenticated human UAT masih menunggu |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md) |

## DEC-025 - AOGTICVITY memakai agenda waktu mulai tunggal tanpa ikon lomba

| Field | Isi |
|---|---|
| Tanggal | 2026-08-04 |
| Topik | Kepadatan visual kartu agenda AOGTICVITY |
| Keputusan | Kartu agenda publik/peserta hanya menampilkan satu waktu mulai. Durasi dipindahkan menjadi teks `(n menit)` pada baris kategori dan ikon jenis lomba dihapus. |
| Alasan | Founder meminta layar agenda lebih sederhana, mudah dipindai, dan tidak memakai dua baris waktu atau ikon yang mengambil ruang judul pada mobile. |
| Alternatif yang dipertimbangkan | Mempertahankan rentang waktu; memindahkan durasi ke metadata desktop saja; menyembunyikan ikon hanya pada viewport kecil. |
| Dampak | Grid kartu menjadi waktu, informasi lomba, dan panah pada semua viewport. Lokasi, status, link detail, sumber rundown, auth, dan permission tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source dan public production runtime terverifikasi |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md) |

## DEC-026 - AOGTICVITY melonggarkan layout timeline resmi

| Field | Isi |
|---|---|
| Tanggal | 2026-08-04 |
| Topik | Spacing timeline resmi pada halaman Info AOGTICVITY |
| Keputusan | Timeline resmi memakai padding milestone 14 px, gap antarkartu 12 px, deskripsi full-width di bawah judul/status, dan jarak 16 px sebelum panel keselamatan. |
| Alasan | Founder menilai milestone dan panel keselamatan terlalu mepet, sementara badge status membuat deskripsi terasa sempit. |
| Alternatif yang dipertimbangkan | Hanya mengecilkan font; memindahkan badge status ke bawah; mengubah seluruh notification list global. |
| Dampak | Timeline Info lebih mudah dipindai pada mobile tanpa mengubah data timeline, daftar notifikasi lain, auth, role, atau permission. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source dan public production runtime terverifikasi |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md) |

## DEC-027 - AOGTICVITY menampilkan riwayat pemenang per lomba

| Field | Isi |
|---|---|
| Tanggal | 2026-08-04 |
| Topik | Riwayat kemenangan pada Standing resmi AOGTICVITY |
| Keputusan | Standing resmi menyediakan satu accordion untuk masing-masing dari 10 lomba. Hasil resmi menampilkan Juara 1/2/3; lomba tanpa hasil menampilkan status menunggu. |
| Alasan | Founder ingin standing tidak hanya memperlihatkan agregat tim, tetapi juga dapat ditelusuri sampai siapa pemenang pada setiap lomba. |
| Alternatif yang dipertimbangkan | Menampilkan hanya lomba yang selesai; mencampur draft operator; membuat halaman riwayat terpisah. |
| Dampak | Endpoint publik tetap mengecualikan `Draft`; `Published`/`Corrected` menjadi sumber podium. Public/player melakukan refresh periodik dan recovery focus/reconnect tanpa mengubah schema, permission, atau workflow scoring. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source dan public production runtime terverifikasi |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md) |

## DEC-028 - AOGTICVITY memisahkan pendaftaran pemain undangan

| Field | Isi |
|---|---|
| Tanggal | 2026-08-04 |
| Topik | Jalur pemain dari luar komunitas AOGTICVITY |
| Keputusan | Sediakan link pendaftaran tambahan untuk pemain undangan yang hanya meminta nama, nomor WhatsApp, status sudah/belum memiliki CG, dan consent. Public tidak memilih role atau tim; admin memilih tim saat approval. |
| Alasan | Pemain undangan tidak seharusnya dipaksa memakai taxonomy komunitas atau menentukan permission dan tim sendiri. |
| Alternatif yang dipertimbangkan | Memakai form komunitas yang sama; menambah field role/tim pada form public; menyimpan guest pada dataset terpisah. |
| Dampak | Guest tetap memakai participant identity kanonik, mendapat workflow WhatsApp/player/check-in/roster yang sama, tetapi sumbernya eksplisit. Approval guest admin-only, memerlukan roster Draft dan team assignment atomik; generator otomatis mempertahankan tim guest. |
| Pemberi keputusan | Andreas / founder |
| Status | `DEPRECATED`; digantikan DEC-032 untuk approval VIP tanpa tim dan generator seimbang |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-029 - SagaBook memakai trial aktif 7 hari

| Field | Isi |
|---|---|
| Tanggal | 2026-08-04 |
| Topik | Durasi trial dan lifecycle SagaBook |
| Keputusan | Trial aktif SagaBook berlangsung tepat 7 hari. Hari 8–14 menjadi grace read-only dan setelah hari 14 status suspended. Trial tidak auto-charge, tetap product-scoped, dan approval owner manual tetap berlaku sampai S72 auto-trial memperoleh release terpisah. |
| Alasan | UI, katalog pusat, subscription, dan lifecycle harus memakai satu durasi kanonik agar approval tidak menciptakan entitlement 14 hari yang bertentangan. |
| Alternatif yang dipertimbangkan | Mempertahankan trial aktif dua fase 14 hari; langsung mengaktifkan auto-trial; memperpanjang trial tanpa batas melalui approval. |
| Dampak | SagaDev Control Center, katalog SagaBook, migration/backfill, countdown, entitlement, FAQ, dan acceptance test memakai 7 hari aktif serta 7 hari grace. Subscription berbayar tidak diubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source `0ab9d8e3bff95a6c46425a376d93b732c22b7b52`, platform release `20260804171621-0ab9d8e` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [Master Knowledge](CHATGPT_MASTER_KNOWLEDGE.md), [Gaps](GAPS.md) |

## DEC-030 - AOGTICVITY memakai domain aogticvities.fun

| Field | Isi |
|---|---|
| Tanggal | 2026-08-05 |
| Topik | Domain kanonik dan hostname role AOGTICVITY |
| Keputusan | Domain kanonik adalah `aogticvities.fun`. Public memakai root, admin memakai `admin`, player memakai `app`, dan leader memakai `appl`; `www` diarahkan ke root. |
| Alasan | Founder membeli domain tersebut dan mengonfirmasi ejaannya sebelum aktivasi. |
| Alternatif yang dipertimbangkan | Tetap memakai URL Vercel; membeli ejaan singular; mengarahkan DNS langsung ke VPS Hostinger. |
| Dampak | Vercel tetap menjadi edge publik dan Hostinger tetap upstream/MySQL runtime. Auth allowlist, metadata, WhatsApp public origin, TLS, routing, smoke, serta rollback harus menggunakan domain baru. URL Vercel lama dipertahankan sampai cutover lulus. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; domain, DNS, TLS, runtime origin, dan role routing production-activated |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-031 - Storefront booking SagaBook selalu mobile

| Field | Isi |
|---|---|
| Tanggal | 2026-08-05 |
| Topik | Kontrak viewport dan batas produk storefront booking SagaBook |
| Keputusan | Website/storefront booking milik studio selalu memakai satu canvas mobile maksimum 460 piksel pada semua viewport, termasuk desktop dan monitor besar. Desktop hanya memusatkan canvas mobile; storefront tidak boleh memiliki rail/sidebar desktop, workspace dua kolom, canvas lebar, device/window frame, atau layout landing page. Optimasi desktop adaptif hanya berlaku untuk dashboard/admin SagaBook serta aplikasi/dashboard SagaView. |
| Alasan | Storefront adalah alur booking customer yang mobile-first, bukan landing page marketing atau workspace desktop. Konsistensi satu alur mengurangi drift antarlayar dan menjaga fitur booking tetap mudah dijangkau. |
| Alternatif yang dipertimbangkan | Canvas storefront 1040/1280 piksel; rail orientasi desktop; dua kolom pada monitor besar; landing page khusus desktop. |
| Dampak | Arah storefront lebar S94/S108 berstatus `DEPRECATED` dan digantikan S109. Seluruh preset, visual regression, automation heartbeat, accessibility, CTA, Maps/WhatsApp, checkout, confirmation, recovery, dan watermark harus mempertahankan canvas mobile pada setiap viewport. Dashboard SagaBook dan SagaView tidak dibatasi 460 piksel. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source `33de71c6b7ab8bf2c0b2cc8fd5fef327fb68f0a5` local-validated dan staging-ready, production belum berubah |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-032 - AOGTICVITY memakai access policy dan pembagian tim VIP

| Field | Isi |
|---|---|
| Tanggal | 2026-08-05 |
| Topik | Masa berlaku link peserta dan pembagian tim pemain luar |
| Keputusan | Admin dapat membuka/menutup link peserta dan memilih TTL 15 menit, 30 menit, 1 jam, 6 jam, atau 24 jam. Off menolak link baru dan link belum dipakai tanpa memutus sesi aktif. Pemain luar disebut VIP, disetujui tanpa tim, lalu ikut generator tim seimbang bersama peserta komunitas. |
| Alasan | Founder perlu mengendalikan periode akses dari dashboard dan meminta VIP tidak langsung ditempatkan pada tim saat approval. |
| Alternatif yang dipertimbangkan | TTL tetap 30 menit; off mencabut semua sesi; admin memilih tim VIP saat approval; VIP dipisahkan dari generator. |
| Dampak | Migration 021 menambah policy, idempotency, dan audit; UI admin mendapat kontrol access; approval VIP tidak memiliki team selector; generator mencakup VIP. Storage legacy `Guest` dipertahankan agar rollback aplikasi aman. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source dan public production deployment terverifikasi, operational activation menunggu UAT manusia |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-033 - Editor frame SagaView mempertahankan rasio dan kontrol geometri

| Field | Isi |
|---|---|
| Tanggal | 2026-08-05 |
| Topik | Kontrak preview frame, feather, dan penyesuaian slot foto SagaView |
| Keputusan | Artwork frame tidak boleh dipenyet ketika orientasi canvas berubah. Landscape harus mendukung putar kanan/kiri 90 derajat dengan pemetaan ulang slot. Deteksi memakai feather awal 4 px; operator dapat mengatur feather semua slot 0–12 px atau ±2 px, memindahkan slot pada canvas, resize dari empat titik sudut, dan tetap memakai input X/Y/W/H untuk presisi. |
| Alasan | Frame landscape sebelumnya terlihat terdistorsi, arah putar tidak bekerja, dan operator kehilangan kontrol feather serta resize visual yang dibutuhkan untuk menyesuaikan slot agar tidak terlalu mepet. |
| Alternatif yang dipertimbangkan | Memaksa artwork mengikuti rasio canvas; hanya menyediakan input angka; hanya menyediakan satu arah rotasi; menerapkan feather permanen tanpa kontrol operator. |
| Dampak | Editor frame menjaga rasio asli dan memberi kontrol geometri langsung tanpa mengubah tenant, device/session, foto local-first, payment, pricing, entitlement, atau output 4R. Regression harus mencakup kedua arah rotasi, feather, empat handle, drag-move, dan drag-resize. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source `9b4b68a126cbf5f98f67ddf562eedbc93df60a2f`, release production `20260805053500-9b4b68a` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-034 - Slot frame SagaView dibuat setelah auto-detect

| Field | Isi |
|---|---|
| Tanggal | 2026-08-05 |
| Topik | Urutan authoring frame dan pembuatan slot foto SagaView |
| Keputusan | Frame baru harus dimulai dengan 0 slot. Operator memasukkan PNG/WebP terlebih dahulu, lalu menjalankan `Deteksi otomatis`; hasilnya baru menjadi slot untuk diperiksa atau dikoreksi. Penambahan slot manual hanya tersedia setelah deteksi pernah dicoba, dan draft tanpa minimal satu slot tidak dapat disimpan. Frame existing tetap memuat slot tersimpan. |
| Alasan | Founder meminta slot tidak dibuat sebelum artwork frame tersedia karena sumber geometri harus berasal dari transparansi PNG dan proses deteksi, bukan placeholder satu slot. |
| Alternatif yang dipertimbangkan | Mempertahankan satu slot bawaan; menjalankan deteksi otomatis langsung saat file dipilih; membolehkan slot manual sebelum percobaan deteksi. |
| Dampak | Empty state, enable/disable action, draft validation, dan regression editor mengikuti urutan PNG -> deteksi -> review/koreksi -> save. Tenant, device/session, foto local-first, payment, pricing, entitlement, dan output 4R tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; source kumulatif `5906028703759d49ef930a7363c5efc293f6be97`, release production `20260805133709-5906028` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-035 - Setiap box slot SagaView memiliki rotate individual

| Field | Isi |
|---|---|
| Tanggal | 2026-08-05 |
| Topik | Kontrol orientasi individual pada slot foto frame editor SagaView |
| Keputusan | Setiap box slot foto memiliki ikon rotate kecil. Satu klik memutar geometri slot tersebut 90 derajat dengan menukar lebar dan tinggi di sekitar titik tengah serta menjaga hasil tetap berada di dalam canvas. Rotate tidak memutar artwork frame atau slot lain. |
| Alasan | Founder membutuhkan koreksi orientasi langsung pada masing-masing box tanpa mengubah keseluruhan frame. |
| Alternatif yang dipertimbangkan | Rotate hanya dari inspector; memutar seluruh frame; menyimpan angle bebas per slot; menampilkan ikon hanya pada slot aktif. |
| Dampak | Tombol rotate selalu terlihat dan accessible pada setiap slot, tetap kompatibel dengan drag, empat resize handle, feather, dan input X/Y/W/H. Tidak ada perubahan API atau metadata karena rotasi 90 derajat direpresentasikan sebagai pertukaran W/H. |
| Pemberi keputusan | Andreas / founder |
| Status | `DEPRECATED` oleh `DEC-036`; source `5906028703759d49ef930a7363c5efc293f6be97`, release production `20260805133709-5906028` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-036 - Rotate slot SagaView menggunakan drag sudut bebas

| Field | Isi |
|---|---|
| Tanggal | 2026-08-05 |
| Topik | Interaksi rotate individual pada slot foto frame editor SagaView |
| Keputusan | Ikon rotate pada setiap box adalah drag handle. Operator menahan ikon lalu menggeser ke kiri untuk sudut negatif atau ke kanan untuk sudut positif; box slot benar-benar miring tanpa menukar W/H. Sudut per slot disimpan pada metadata, diterapkan di preview Studio dan export PNG, serta dapat dikoreksi melalui keyboard atau input sudut dan reset. |
| Alasan | Founder mengoreksi implementasi klik 90 derajat karena kebutuhan sebenarnya adalah menyesuaikan slot dengan opening frame yang miring. |
| Alternatif yang dipertimbangkan | Pertukaran W/H 90 derajat; rotate seluruh artwork; input angka tanpa drag handle; rotasi hanya di preview tanpa persistensi/export. |
| Dampak | Kontrak metadata menambah angle opsional per slot dengan default 0 derajat untuk frame lama. Backend membatasi -180 sampai 180 derajat dan menolak rotated bounds di luar canvas. Drag, feather, empat resize handle, X/Y/W/H, customer transform, dan output 4R tetap tersedia. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; Owner/API source `0b655da4aeea270ce9048d853e7df09d42a36dd9`, release `20260805193458-0b655da`; Studio source `2121ebb80fa4238e91eef4003f852d34841e923f`, release `20260805193458-2121ebb`; commerce canary dipulihkan melalui lifecycle resmi sebelum gate 6/6 dan deployment |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-037 - Release UI SagaView tidak menunggu aktivasi subscription tenant

| Field | Isi |
|---|---|
| Tanggal | 2026-08-05 |
| Topik | Gate promosi frontend compact all-menu SagaView |
| Keputusan | Aktivasi subscription tenant dilewati untuk release frontend Studio `2b0331d5`. Seluruh gate teknis lain tetap wajib dan subscription, entitlement, payment, tenant isolation, serta data tenant tidak boleh diubah. Waiver ini tidak membuktikan UAT tenant berlangganan dan tidak mengubah status business readiness. |
| Alasan | Founder meminta pekerjaan UI/UX dilanjutkan tanpa menunggu aktivasi subscription tenant, sementara kandidat frontend tidak membawa migration atau perubahan kontrak bisnis. |
| Alternatif yang dipertimbangkan | Menahan seluruh release UI sampai subscription pilot aktif; mengaktifkan subscription hanya untuk melewati gate; mengubah entitlement. |
| Dampak | Source Studio `2b0331d53dc4c590dee5329ef892ea01fa4a8a97` dipromosikan setelah backup/restore, backend schema/route/security/backup, build, audit, atomic switch, service/header/journal, dan live browser acceptance lulus. Business readiness tetap `NEEDS CONFIRMATION` dan Founding Studio Pilot tetap wajib sebelum klaim mass-scale. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; release Studio `20260805170231-2b0331d`, rollback `20260805133709-57c0337` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-038 - Authoring SagaView memisahkan Simpan Draft dan Publish Frame

| Field | Isi |
|---|---|
| Tanggal | 2026-08-05 |
| Topik | Hasil penyimpanan frame pada Owner Console SagaView |
| Keputusan | `Publish Frame` menjadi CTA utama pada workspace Tambah Frame dan menjalankan save draft lalu publish. `Simpan Draft` tetap tersedia sebagai aksi sekunder yang hanya menyimpan pekerjaan privat. Bila publish gagal setelah draft tersimpan, draft tidak boleh hilang dan operator harus menerima alasan API yang spesifik. Kode frame ber-spasi dinormalisasi menjadi format slug. |
| Alasan | Founder menegaskan bahwa simpan draft dan publish memiliki hasil operasional berbeda; frame lengkap seharusnya dapat langsung dipublish tanpa harus menebak langkah lanjutan di galeri. |
| Alternatif yang dipertimbangkan | Tetap satu tombol Simpan Draft lalu publish dari Galeri Frame; auto-publish tanpa opsi draft; satu tombol dengan menu dropdown. |
| Dampak | Hierarki aksi editor berubah, tetapi kontrak draft privat tetap dipertahankan. Publish memakai endpoint existing secara berurutan, tidak mengubah tenant isolation, quota, payment, device/session, foto local-first, atau output 4R. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source Owner/API `9ee5bcca14ace7771a169bf8823df1e9ba7241c9`, branch `codex/s70-single-device-production-lineage`, release `20260805203055-9ee5bcc`; Studio source `2121ebb80fa4238e91eef4003f852d34841e923f`, release `20260805203055-2121ebb` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-039 - Limit frame aktif SagaView Growth 50 dan Pro 100

| Field | Isi |
|---|---|
| Tanggal | 2026-08-05 |
| Topik | Kapasitas frame aktif paket SagaView |
| Keputusan | Paket Growth mendukung maksimal 50 frame aktif dan Pro maksimal 100 frame aktif. Full-access trial mengikuti kapasitas authoring Pro 100; fase plan-limited mengikuti paket terpilih. Harga, device, preset, offline grace, storage aset frame, reports, support, payment, dan fair-use tetap. |
| Alasan | Founder meminta kapasitas Growth dinaikkan dari 10 ke 50 dan Pro dari 50 ke 100 agar katalog frame studio tidak terlalu cepat mencapai batas paket. |
| Alternatif yang dipertimbangkan | Mempertahankan 10/50; menaikkan Growth saja; menjadikan limit custom per tenant tanpa kontrak paket baru. |
| Dampak | Commercial policy, entitlement license/trial, katalog harga owner, validasi publish frame, metadata plan, test, dan release tooling harus menggunakan 50/100 secara konsisten. Migrasi bersifat additive dan rollback runtime tidak mencabut ekspansi entitlement yang sudah diberikan. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `c8538060f64cfabce46dc7f837531015673e7a1c`, branch `codex/sagaview-frame-limits-s116`, backend release `20260805155517-c853806`, Studio release `20260805155605-3b66f8d`; entitlement live Growth 50/Pro 100 |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Pitch Demo](products/sagaview/PITCH_DEMO.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [Master Knowledge](CHATGPT_MASTER_KNOWLEDGE.md) |

## DEC-040 - AOGTICVITY mengganti dua lomba menjadi lomba tim bola

| Field | Isi |
|---|---|
| Tanggal | 2026-08-05 |
| Topik | Pengganti Makan Kerupuk dan Balap Karung Helm |
| Keputusan | `cmp-2` menjadi Ambil Bola Pakai Sarung dan `cmp-8` menjadi Paralon Bola. Keduanya diikuti seluruh tim tanpa input nama perwakilan. Durasi awal 10 menit bermain ditambah 5 menit pergantian; pemenang ditentukan dari jumlah bola, dengan tie-break wajib untuk seri yang memengaruhi podium. |
| Alasan | Founder mengganti dua lomba individual menjadi permainan kerja sama tim: mengambil bola oleh satu anggota yang diangkat bersama memakai sarung, serta estafet bola melalui paralon dari anggota depan ke belakang. |
| Alternatif yang dipertimbangkan | Membuat ID lomba baru; mempertahankan lomba perwakilan; memakai ranking manual tanpa skor; mengizinkan publish saat seri belum diselesaikan. |
| Dampak | ID dan legacy URL dipertahankan. Event master, agenda/detail, roster player/leader, scoring operator/admin, standing, asset, migration/archive, rollback, safety, dan acceptance test mengikuti kontrak baru. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED`; source `5bc951e0b8747e113b69b18162a200c592b39d3c`, Hostinger `20260805T145857Z`, Vercel `dpl_DacHrH6BN3u3bbD4ckFje7rU3fST` |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-041 - Screening UI/UX dilanjutkan dengan integrasi fitur per fitur

| Field | Isi |
|---|---|
| Tanggal | 2026-08-06 |
| Topik | Heartbeat acceptance SagaBook dan SagaView |
| Keputusan | Setelah UI/UX sebuah fitur tervalidasi, heartbeat melanjutkan screening fitur tersebut secara end-to-end: UI state, frontend, network/API atau boundary local-first, backend/service, database/storage, response UI, failure/retry, permission/tenant-negative, dan data integrity. Coverage disimpan dalam ledger per produk dan tidak boleh diklaim penuh sebelum seluruh fitur prioritas hijau. |
| Alasan | Founder meminta pemeriksaan bertahap agar tampilan yang baik juga benar-benar terhubung ke data dan backend tanpa sukses palsu, schema drift, kebocoran permission, atau kehilangan data. |
| Alternatif yang dipertimbangkan | Hanya mengaudit UI/UX; mengaudit seluruh produk sekaligus tanpa ledger; menganggap mock/localStorage/fixture sebagai integrasi; memindahkan alur foto SagaView ke cloud. |
| Dampak | SagaBook mengikuti urutan auth sampai template publish. SagaView mengikuti urutan auth/device sampai dashboard/entitlement, tetapi ingest foto, editor, recovery, dan export tetap local-first dengan no-upload guarantee. Aktivasi subscription tenant tetap dilewati sampai instruksi baru, dan website booking yang sudah aktif tidak dinonaktifkan. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED`; kebijakan acceptance/heartbeat, bukan klaim bahwa seluruh integrasi sudah selesai |
| Dokumen terkait | [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [Gaps](GAPS.md) |

## DEC-042 - Metadata frame SagaView dapat dipindahkan lintas akun

| Field | Isi |
|---|---|
| Tanggal | 2026-08-06 |
| Topik | Export/import template frame pada Owner Console SagaView |
| Keputusan | Owner dapat mengekspor artwork frame dan metadata portable termasuk orientasi, posisi/ukuran slot, hasil feather, serta angle per slot; akun lain dapat mengimpornya sebagai draft baru lalu mengganti nama atau kategori. Import tidak boleh auto-publish atau menimpa frame existing. Paket harus tenant-neutral dan tidak membawa foto customer, identifier akun/tenant, device/session, credential, path lokal, atau payment. |
| Alasan | Setup frame dan peletakan slot yang sama tidak perlu diulang manual pada setiap akun. Draft-first dan collision-safe key menjaga operator tetap memeriksa konteks akun tujuan. |
| Alternatif yang dipertimbangkan | Mengulang upload/deteksi/koreksi secara manual; menyalin data langsung antar-tenant di server; import yang langsung publish; paket hanya metadata tanpa artwork. |
| Dampak | Owner Console mendapat file `.sagaview-frame`, checksum artwork/metadata, sanitasi field, import-as-draft, editable name/category, serta suffix copy. API authoring tenant-scoped yang sudah ada tetap menjadi boundary save; pricing, entitlement, payment, device/session, foto customer, dan output 4R tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `1158926b2be35887aff7dc8a09cb0111e8a71fc7`, backend release `20260806050513-1158926`, Studio release `20260806050546-3b66f8d`; authenticated Owner UAT lintas dua akun tetap residual |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-043 - AOGTICVITY menambah kategori Other Region

| Field | Isi |
|---|---|
| Tanggal | 2026-08-06 |
| Topik | Perluasan kategori utama dan subcategory pendaftaran AOGTICVITY |
| Keputusan | Tambahkan kategori utama `Other Region` dengan subcategory yang hanya terdiri dari `AOG Ponorogo` dan `AOG Magetan`. Kategori `TEEN` dan `SOUTH, WEST, CENTRAL` tetap berlaku tanpa perubahan. |
| Alasan | Founder membutuhkan jalur pendaftaran kanonik bagi peserta dari wilayah AOG di luar kategori Teen dan Youth yang sudah ada. |
| Alternatif yang dipertimbangkan | Memasukkan Ponorogo/Magetan ke kategori Youth; memakai input teks bebas; memakai jalur VIP untuk anggota komunitas Other Region. |
| Dampak | Source taxonomy, form publik/admin, validasi API, export, migration/constraint MySQL, test, dan knowledge memakai kode stabil `OtherRegion` serta dua label subcategory yang disetujui. Pasangan silang ditolak dan data existing tidak dimutasi. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source runtime `5a2d3ef3fdb21503f9a559334796cea656f1a087`, Hostinger `20260806T055642Z`, Vercel `dpl_4RtjNcViWkxN3fZSTZ15VWiumy5G`, migration 024 |
| Dokumen terkait | [AOGTICVITY Product](products/aogticvity/PRODUCT.md), [AOGTICVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTICVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-071 - SagaBook menggabungkan S168 dan S169 untuk release production

| Field | Isi |
|---|---|
| Tanggal | 2026-08-09 |
| Topik | Promosi manual deploy gate dan centered Background editor |
| Keputusan | Kandidat S168 dan S169 boleh digabung menjadi satu source integrasi dan dipromosikan melalui release immutable setelah seluruh Quality Gate, backup terenkripsi, checksum, disposable restore, rollback, service, dan public smoke hijau. |
| Alasan | Founder menyetujui penggabungan agar hardening deploy dan perbaikan area kerja Background masuk dalam satu kandidat yang memiliki provenance dan rollback tunggal. |
| Alternatif yang dipertimbangkan | Mendeploy dua kandidat terpisah; menahan S169 sambil hanya mempromosikan S168; tetap membiarkan keduanya lokal. |
| Dampak | Source/main `f69170a7e61080f90a3bcea7df1f22f5612f0369` aktif sebagai release `20260809153848-f69170a`, rollback `20260809083131-5c76735`. Deploy production kini manual-only dan editor Background terpusat. Provider canary, aktivasi subscription, authenticated Owner UAT, dan business readiness tidak ikut disetujui oleh keputusan ini. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; belum `BUSINESS_READY` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-074 - Indikator booking SagaBook mengikuti sembilan langkah universal

| Field | Isi |
|---|---|
| Tanggal | 2026-08-10 |
| Topik | Konsistensi progress customer dengan workflow booking |
| Keputusan | Indikator customer harus memakai urutan Lokasi, Paket, Jadwal, Background, Add-on, Detail, Review, Bayar, dan Selesai yang sama dengan workflow universal. Preset tetap hanya mengubah skin/data; fungsi lanjut/kembali dan skip Background tidak diubah. |
| Alasan | Indikator lima label sebelumnya membuat Background, Add-on, dan Review terlihat seolah menjadi Detail, sehingga posisi customer membingungkan. |
| Alternatif yang dipertimbangkan | Mempertahankan lima label; hanya menampilkan angka tanpa state; mengubah workflow agar mengikuti indikator lama. |
| Dampak | Storefront memakai progressbar dan sembilan marker semantik dengan state selesai, aktif, berikutnya, dan lewati; baseline visual/accessibility diperbarui. API, backend, database, payment, tenant, permission, dan production tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / UIUX_VALIDATED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; source `e70b2389a7488d7e9d30a399cb1863a8bd8fc4dc` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-075 - AOGTIVITY menambah opening transparan dan satu pertandingan Name Tag Ripped

| Field | Isi |
|---|---|
| Tanggal | 2026-08-13 |
| Topik | Rundown acara dan format Name Tag Ripped |
| Keputusan | Registrasi & Perkenalan Tim berlangsung 14.30-15.00, Opening AOGTIVITY 15.00-15.15, lima lomba lalu Break 15 menit, lima lomba berikutnya, dan Awarding & Closing 19.20-19.35. Break serta closing tampil di agenda publik. Name Tag Ripped tetap ID `cmp-10` dan durasi 30 menit, tetapi menjadi satu pertandingan bersama tanpa Grup A/B. |
| Alasan | Founder membutuhkan rundown transparan bagi peserta serta format Name Tag Ripped yang lebih sederhana tanpa pembagian dua grup. |
| Alternatif yang dipertimbangkan | Mempertahankan opening lama; menyembunyikan break/closing dari agenda; membuat entitas lomba baru; mempertahankan Grup A/B atau bracket tujuh pertandingan. |
| Dampak | Jadwal publik, detail agenda, schedule builder, migration/archive/rollback, dan acceptance test mengikuti jam baru. Sepuluh ID lomba, peserta, roster, hasil, operator, serta relasi data dipertahankan. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `0cbde68e91d5e35779f4d5708e9c63ec29e056fe`, Hostinger `20260813T164834Z`, Vercel `dpl_Gxp1T1LCi1RfSYXo5n4qr3DtoXTm`, migration 031-032 |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-076 - AOGTIVITY menetapkan lokasi final seluruh lomba

| Field | Isi |
|---|---|
| Tanggal | 2026-08-14 |
| Topik | Lokasi lomba dan awarding |
| Keputusan | Berdasarkan urutan agenda aktif, lomba 1-2 memakai Pendopo Utama; lomba 3, 5, 7, 9, dan 10 memakai Lapangan A; lomba 4, 6, dan 8 memakai Lapangan B; Awarding & Closing memakai Pendopo Utama. Ejaan lokasi pada antarmuka dinormalisasi tanpa mengubah maksud founder. |
| Alasan | Peserta dan panitia membutuhkan lokasi final yang eksplisit dan konsisten pada agenda publik serta backend operasional. |
| Alternatif yang dipertimbangkan | Mempertahankan arena lama; memakai kapitalisasi mentah yang tidak konsisten; mengubah urutan atau membuat ulang entitas lomba. |
| Dampak | Agenda publik, schedule builder, reload API, master recap, MySQL, acceptance test, migration/archive, dan rollback mengikuti lokasi final. Registrasi, Opening AOGTIVITY, Break, waktu, urutan, sepuluh ID kompetisi, peserta, roster, hasil, operator, dan relasi data dipertahankan. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `70aa749764cdeb6a5bc59b36438c23e22c3a1e66`, Hostinger `20260813T171101Z`, Vercel `dpl_EvVDPn38C6R5h56oyRNdzT8abHu6`, migration 033 |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md) |

## DEC-077 - AOGTIVITY menambah kategori VOLTAGE

| Field | Isi |
|---|---|
| Tanggal | 2026-08-14 |
| Topik | Perluasan taxonomy registrasi komunitas AOGTIVITY |
| Keputusan | Tambahkan kategori utama berlabel `VOLTAGE` dengan stable code `Voltage` dan tepat satu subkategori `ALL CG VOLTAGE`. Pasangan kategori-subkategori wajib konsisten pada form publik/admin, API, proyeksi laporan, dan MySQL. |
| Alasan | Founder membutuhkan pengelompokan seluruh CG VOLTAGE sebagai kategori kanonik tersendiri tanpa memetakan ulang kategori peserta lama. |
| Alternatif yang dipertimbangkan | Memakai kategori Youth; menambah banyak subkategori CG VOLTAGE; menyimpan label tanpa stable code. |
| Dampak | Source menambah kontrak taxonomy dan migration 034 dengan rollback fail-closed. Tidak ada peserta lama yang dimigrasikan/dihapus, MySQL tetap source of truth, dan kategori kini aktif pada form publik/admin, API, laporan, serta database production. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `f9f43e16d5fe885fbd12b4cf627bfbdd343b38e9`, Hostinger `20260814T053031Z`, Vercel `dpl_Bn3Y8p71Y3AZdK3p4iYam5aer9JF`, migration 034; backup/restore, preservation, test kandidat, dan public regression lulus |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-078 - SagaDevs mengaktifkan mobile-first bio link directory

| Field | Isi |
|---|---|
| Tanggal | 2026-08-14 |
| Topik | Link bio, portfolio, dan boundary homepage SagaDevs |
| Keputusan | Aktifkan `sagadevs.com/bio` sebagai link directory satu kolom maksimal 440 px yang tidak ditautkan dari homepage. Initial view hanya menampilkan website utama, dropdown `Lihat 8 Portfolio` yang tertutup secara default, dan Contact Us. Dropdown memuat Neo Ceramic, SagaView, SagaBook, Jersey, COYABAG, Sagafin, Saga Tech, dan Ayam Pemuda. |
| Alasan | Link bio harus ringkas, mobile-first, mudah dipindai, dan tidak memperpanjang atau mengubah navigation website utama. |
| Alternatif yang dipertimbangkan | Menampilkan seluruh portfolio sejak initial load; memakai layout desktop melebar; menambahkan route bio ke navigation homepage. |
| Dampak | Route baru memakai CSS terisolasi `/bio/styles.css`, target sentuh dan keyboard disclosure terverifikasi, homepage tetap tanpa link bio, dan seluruh portfolio membuka URL eksternal dengan guard aman. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; production `dpl_FZA1XUs3G4YKymqkqaFCMHnrAx3A`, rollback `dpl_5qvER4vn4H8m2CmpgmEtkcbnNxcU` |
| Dokumen terkait | [SagaDevs Product](products/sagadevs/PRODUCT.md), [SagaDevs Dossier](products/sagadevs/DOSSIER.md), [SagaDevs Changelog](products/sagadevs/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-080 - SagaBooth menjadi instant photobooth hybrid offline-first

| Field | Isi |
|---|---|
| Tanggal | 2026-08-16 |
| Topik | Product boundary, delivery model, stack, dan hardware roadmap SagaBooth |
| Keputusan | SagaBooth adalah software instant photobooth mandiri, bukan SagaBook atau SagaView. Internal assisted pilot didahulukan sebelum lisensi/SaaS. Runtime Windows memakai Electron dengan SQLite/filesystem lokal dan durable outbox; control plane memakai NestJS, MySQL 8.4 LTS, Next.js, serta target VPS/domain Hostinger. V1 menargetkan Canon R10/R50 dan DNP; Sony a6700/ZV-E10 II masuk qualification V1.1; QRIS wajib melalui PJP berizin. |
| Alasan | Booth harus tetap beroperasi dan pulih saat internet tidak stabil, sementara konfigurasi, lisensi, observability, dan audit dapat dikelola terpusat tanpa mencampur domain produk lain. |
| Alternatif yang dipertimbangkan | Web-only booth; cloud-first media; memakai SagaBook/SagaView sebagai runtime booth; mendukung semua kamera sejak V1; menyimpan media sebagai blob MySQL. |
| Dampak | M0 membakukan contracts, state machine, adapters/simulators, filesystem media, idempotency, payment verification, dan boundary aplikasi. Hardware/payment compatibility tetap tidak boleh diklaim sebelum implementation dan qualification nyata. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; exact source `c08765f3a5ab40ff39e5741c1abfc609006ceef5`, GitHub CI dan branch protection masih memiliki blocker akun/plan |
| Dokumen terkait | [SagaBooth Product](products/sagabooth/PRODUCT.md), [SagaBooth Dossier](products/sagabooth/DOSSIER.md), [SagaBooth Changelog](products/sagabooth/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-081 - AOGTIVITY menjadi public event hub tanpa login peserta

| Field | Isi |
|---|---|
| Tanggal | 2026-08-17 |
| Topik | Penutupan pendaftaran dan penyederhanaan akses informasi peserta |
| Keputusan | Tutup pendaftaran publik, tampilkan informasi bahwa pendaftaran sudah ditutup, dan hilangkan kebutuhan login peserta. Domain utama menjadi public event hub untuk agenda transparan, pembagian delapan tim, katalog/detail lomba, standing, pengumuman, dan info. Login tetap khusus admin/operator/leader. Direktori tim publik hanya boleh memuat nama dan team membership setelah roster Published/Locked. |
| Alasan | Daftar peserta dan pembagian tim sudah difinalkan; peserta lebih membutuhkan akses langsung ke informasi hari-H daripada onboarding dan session tambahan. |
| Alternatif yang dipertimbangkan | Mempertahankan form dalam mode disabled; mempertahankan participant login untuk membaca informasi; membuka roster saat Draft; menghapus backend historis beserta data. |
| Dampak | `/register` dan `/register/guest` menjadi halaman status ditutup; POST registration `410`; `/app` dan subdomain player redirect permanen ke public hub; route publik utama dapat dibuka tanpa akun. Auth panitia, MySQL source of truth, ID/relasi peserta, roster, hasil, dan audit tetap dipertahankan. Tidak ada migration atau mutasi data. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `a74221c4720b0afc59cadbf3f115e4934c4745e1`, Hostinger `20260816T185201Z`, Vercel `dpl_F2nGXwrWRSNerhKybbWUUikwz94G`; public registration dan participant login `DEPRECATED / CLOSED` |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-085 - SagaBook memakai satu urutan paket kanonik per cabang

| Field | Isi |
|---|---|
| Tanggal | 2026-08-20 |
| Topik | Urutan dan kategori paket pada website booking |
| Keputusan | Owner mengatur satu urutan paket per cabang dari menu Paket melalui drag-and-drop atau tombol naik/turun. Urutan yang sama berlaku untuk seluruh Template Booking. Kategori disimpan eksplisit sebagai Solo, Couple, Grup, Family, atau Lainnya; draft boleh diposisikan tetapi tetap tidak tampil publik. |
| Alasan | Sorting admin sebelumnya tidak memengaruhi website dan kategori diinferensikan dari kapasitas, sehingga urutan Couple/Group dan paket lain tidak dapat dikontrol secara konsisten. |
| Alternatif yang dipertimbangkan | Mempertahankan urutan database implisit; membuat urutan berbeda per template; mengurutkan hanya paket aktif; tetap menebak kategori dari kapasitas. |
| Dampak | Schema bertambah secara aditif; API reorder transaksional dan tenant/cabang-scoped; admin, preview, dan publik membaca urutan yang sama. ID paket, relasi booking, harga, availability, payment, dan permission authority dipertahankan. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / OWNER_UAT_APPROVED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; feature source `26a34eca77d63dfb3eea35678a7b63caed4ebce8`, exact release source `7ac5efd371b83162566120c7c832cb2c25943c71`, release `20260820080539-7ac5efd` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-086 - Area upload Foto Paket harus ringkas dan kontekstual

| Field | Isi |
|---|---|
| Tanggal | 2026-08-20 |
| Topik | Penyederhanaan UI/UX upload Foto Paket SagaBook |
| Keputusan | Area upload menampilkan satu header dan count, satu status yang sesuai state saat ini, satu dropzone utama, hasil upload, serta bantuan singkat. Teks berulang, status pasif yang tidak relevan, dan panduan panjang tidak ditampilkan bersamaan. |
| Alasan | Founder menilai tampilan sebelumnya terlalu padat, teksnya panjang, dan empat status sekaligus membuat proses upload lebih sulit dipindai. |
| Alternatif yang dipertimbangkan | Mempertahankan empat kartu status; hanya memendekkan copy tanpa mengubah hierarki; menyembunyikan semua petunjuk; membuat wizard upload terpisah. |
| Dampak | Form Paket lebih pendek dan satu CTA lebih jelas, sementara batas 10 foto, aturan file, cover pertama, validation, keyboard focus, live status, error placement, dan persistensi upload tetap dipertahankan. Shared upload surfaces memperoleh struktur ringkas yang sama tanpa perubahan backend. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / OWNER_UAT_APPROVED / UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; feature source `a6d585eb5627071f3a62c3bef342284598adb751`, exact release source `6d89fc14649f48886f38d39f66580a36e2784552`, release `20260820084829-6d89fc1` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-087 - Customer melihat satu biaya layanan gabungan

| Field | Isi |
|---|---|
| Tanggal | 2026-08-20 |
| Topik | Penyederhanaan breakdown biaya QRIS SagaBook |
| Keputusan | Ringkasan pembayaran customer menampilkan satu baris `Biaya layanan` sebesar selisih nominal final terhadap subtotal booking. Persentase SagaDev, biaya atau nama provider, dan paragraf penjelasan tidak ditampilkan; total dibayar via QRIS tetap eksplisit. |
| Alasan | Founder menilai customer sudah memahami konsep biaya layanan dan rincian internal membuat kartu pembayaran terlalu panjang. |
| Alternatif yang dipertimbangkan | Tetap menampilkan dua fee; mengganti nama provider saja; menyembunyikan seluruh fee dan hanya menampilkan total. |
| Dampak | Hierarki pembayaran lebih ringkas tanpa mengubah calculation, jumlah yang dibayar, ledger, settlement, audit, API, database, atau payment flow. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / OWNER_UAT_APPROVED / UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; feature source `63b17f9a6af5437e663db265a3f1f2c6305a4ce5`, exact release source `5a4e24fa67d28ab0e15c7d8110d7742f26d875a0`, release `20260820103024-5a4e24f` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-088 - Release S265 boleh melewati satu failed job Fonnte secara terbatas

| Field | Isi |
|---|---|
| Tanggal | 2026-08-20 |
| Topik | Pengecualian release gate Fonnte SagaBook S265 |
| Keputusan | Founder mengizinkan release S265 dilanjutkan meskipun Fonnte platform-managed disconnected, hanya bila tepat satu `failed_jobs_24h` menjadi satu-satunya failed smoke check. Exception harus tertulis di evidence; check lain, perubahan jumlah, atau scope berbeda tetap menghentikan atau me-rollback deploy. |
| Alasan | Perubahan S265 hanya pada presentasi biaya layanan dan founder menerima sementara bahwa notifikasi WhatsApp terkait belum sehat. |
| Alternatif yang dipertimbangkan | Menunggu reconnect Fonnte; menghapus failed job; retry otomatis; melewati seluruh smoke gate. |
| Dampak | S265 dapat diaktifkan tanpa menghapus audit atau melakukan blind retry. Fonnte dan notifikasi gagal tetap residual, readiness 80/100, dan `BUSINESS_READY=false`; exception bukan bukti provider sehat. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / IMPLEMENTED / PRODUCTION_ACTIVATED`; exact release source `5a4e24fa67d28ab0e15c7d8110d7742f26d875a0`, release `20260820103024-5a4e24f` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-090 - Saga Product memakai funnel mobile-only PDF lalu video

| Field | Isi |
|---|---|
| Tanggal | 2026-08-21 |
| Topik | Penyederhanaan sales funnel SagaBook dan SagaView dari bio |
| Keputusan | `/saga-product/` hanya menampilkan pilihan SagaBook dan SagaView. Setelah produk dipilih, owner langsung melihat viewer/PDF penawaran, video inline, lalu CTA trial. Semua viewport memakai mobile shell maksimum 430 px tanpa layout desktop alternatif. Bukti SagaView memakai UI aktual data dummy dengan frame TRIAL 3 enam slot; SPECIAL 17 dan ORIGINAL 14 tidak dipakai pada funnel V25. |
| Alasan | Owner studio perlu memahami penawaran secepat mungkin dari browser Instagram/TikTok tanpa melewati landing panjang, dan bukti frame harus konsisten serta mudah dibaca. |
| Alternatif yang dipertimbangkan | Mempertahankan landing panjang V24; membuat layout desktop terpisah; menampilkan video sebelum PDF; memakai UI/frame generatif. |
| Dampak | Funnel menjadi tiga tahap ringkas, media tetap first-party dan fullscreen, serta UI produk tidak dipalsukan. Trial/early adopter, runtime, pricing, entitlement, device/output, dan business readiness tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; source `6cfab80a9a06b50ec72e139b46ad5e4b3171f87a`, production `dpl_5S2BWzukN4Fat1xdpPVsx9kvFbFF`, rollback V24 `dpl_D1xLKDsFxrVxn3UC1BjP4ftz892x` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaView Product](products/sagaview/PRODUCT.md), [Portfolio Changelog](changelog/PORTFOLIO_CHANGELOG.md), [Master Knowledge](CHATGPT_MASTER_KNOWLEDGE.md) |

## DEC-107 - AOGTIVITY diarsipkan dan runtime Hostinger dipensiunkan

| Field | Isi |
|---|---|
| Tanggal | 2026-08-26 |
| Topik | Penutupan operasi AOGTIVITY setelah event dan pengurangan kapasitas VPS |
| Keputusan | Arsipkan AOGTIVITY/AOGTVT beserta runtime legacy Olimpiade, verifikasi arsip restricted di luar VPS, lalu pensiunkan backend, worker, timer, credential config, dan release Hostinger. Pertahankan database historis dalam keadaan cold karena ukurannya kecil dan berguna sebagai recovery layer. |
| Alasan | Event sudah selesai dan runtime tidak lagi dipakai, sedangkan VPS membutuhkan ruang. Arsip dan database cold menjaga recovery tanpa membiarkan service lama terus mengonsumsi kapasitas dan proses. |
| Alternatif yang dipertimbangkan | Membiarkan seluruh runtime aktif; menghapus tanpa arsip; menghapus juga database cold; hanya memangkas release lama tanpa memensiunkan service. |
| Dampak | Backend dan port origin AOGTIVITY/legacy tidak lagi aktif. Public edge/domain yang masih resolve bukan layanan operational. Reaktivasi memerlukan restore terkontrol, rotasi credential, deploy baru, smoke test, dan UAT. Produk serta database aktif lain tidak diubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / IMPLEMENTED / ARCHIVED / HOSTINGER_RUNTIME_RETIRED`; provenance detail berada pada evidence restricted dan tidak dipublikasikan |
| Dokumen terkait | [AOGTIVITY Product](products/aogticvity/PRODUCT.md), [AOGTIVITY Dossier](products/aogticvity/DOSSIER.md), [AOGTIVITY Changelog](products/aogticvity/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-110 - Closing operasional memakai satu snapshot stok dan laporan per cabang

| Field | Isi |
|---|---|
| Tanggal | 2026-08-26 |
| Topik | Kontrak Closing Operasional Studio SagaBook V1 |
| Keputusan | Satu pack berisi 20 kertas foto. Jumlah cetak dan packaging disimpan pada rule paket/add-on. Rusak/gagal, invitation, Google Review, dan sampel frame diisi admin serta mengurangi stok kertas. Laporan boleh dibagikan saat submit dengan status menunggu review, dan setiap cabang memiliki satu target grup. |
| Alasan | Operator memerlukan laporan closing konsisten yang berasal dari data dan stok authoritative, tanpa hitung ulang atau copy manual. |
| Alternatif yang dipertimbangkan | Template teks manual; stok tanpa ledger; angka global untuk semua paket; multi-group atau auto-send pada V1. |
| Dampak | SagaBook menambah snapshot rule historis, ledger append-only, physical count/variance, artifact teks/PNG privat, review/revision, dan delivery audit. Source dan additive migration sudah production-deployed, sementara mapping nyata, opening stock, target/provider, human UAT, feature activation, dan pilot tetap gate terpisah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / MERGED / PRODUCTION_DEPLOYED / FEATURE_OFF / NOT_PILOT_ACTIVATED`; feature commit `89e440138536eba7ad0e1042ffb4a031e07fd3e4`, PR #14, exact release source `69cb91370aacfdfe9c8c6db3799bd422f2079f0a`, release `20260826164130-69cb913` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md) |

## DEC-112 - Demo checkout COYABAG memakai simulator terisolasi lebih dahulu

| Field | Isi |
|---|---|
| Tanggal | 2026-08-27 |
| Topik | Batas payment demo dan payment production COYABAG |
| Keputusan | Gunakan simulator privat bertanda tangan dan berbatas waktu untuk demonstrasi client. TokoPay tetap terlihat tetapi locked sampai credential dan UAT transaksi nyata lulus. |
| Alasan | Client perlu mencoba alur checkout end-to-end tanpa membuka pembayaran nyata, membuat klaim provider palsu, atau mengotori data commerce production. |
| Alternatif yang dipertimbangkan | Membuka TokoPay tanpa credential/UAT; memakai manual transfer sebagai bukti gateway; menunda seluruh demonstrasi sampai commerce production-ready. |
| Dampak | Simulator dipisahkan dari uang, omzet, stok, customer, pengiriman, fulfillment, invoice, notifikasi, settlement, dan reporting production. Evidence simulator tidak boleh dipakai sebagai bukti payment provider atau commerce aktif. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / NOT_PRODUCTION_ACTIVATED`; exact source `2dad82c3e1cb41db2149915eb1977512e5fc6069`, release `20260827-2dad82c` |
| Dokumen terkait | [COYABAG Product](products/coyabag/PRODUCT.md), [COYABAG Dossier](products/coyabag/DOSSIER.md), [COYABAG Changelog](products/coyabag/CHANGELOG.md) |

## DEC-198 - Customer care COYABAG memakai DM Instagram pada jam kerja

| Field | Isi |
|---|---|
| Tanggal | 2026-09-16 |
| Topik | Kanal bantuan dan jam layanan publik COYABAG |
| Keputusan | Tetapkan DM Instagram akun resmi `@coyabag` sebagai kanal customer care. Jam layanan adalah hari kerja 09.00-17.00 WIB dan ekspektasi publik adalah DM dibalas pada jam kerja. |
| Alasan | Customer memerlukan satu kanal bantuan resmi dan batas waktu layanan yang jujur sebelum checkout publik dibuka. |
| Alternatif yang dipertimbangkan | Email atau WhatsApp sebagai kanal utama; layanan tanpa jam; SLA maksimum yang belum disepakati. |
| Dampak | Storefront memvalidasi host Instagram resmi, menampilkan kanal/jam/ekspektasi di footer dan flow bantuan, serta membuka support trust gate. Tidak ada credential/provider selection, payment, shipping, order, atau inventory mutation dari keputusan ini. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / READY_FOR_PUBLIC_ORDERS / BUSINESS_READY=false`; source `db60b17f7409d77e388edc8a82d7948499b22a80`, release `20260916-db60b17` |
| Dokumen terkait | [COYABAG Product](products/coyabag/PRODUCT.md), [COYABAG Dossier](products/coyabag/DOSSIER.md), [COYABAG Changelog](products/coyabag/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-113 - WhatsApp operasional SagaBook disuspensi selama transisi provider

| Field | Isi |
|---|---|
| Tanggal | 2026-08-28 |
| Topik | Batas runtime WhatsApp SagaBook selama rencana penggantian provider |
| Keputusan | Suspensi sementara seluruh dispatch WhatsApp operasional customer dan owner, termasuk routing tenant, retry, queue baru, dan closing delivery. OTP tetap dikendalikan secara terpisah dan tidak ikut dimatikan. Pertahankan dua delivery lama tanpa mutasi; release exception hanya boleh menerima exact count 2 bila itu satu-satunya failure audit dan suspend terverifikasi. |
| Alasan | Perbaikan 404 pascapembayaran perlu dapat dirilis tanpa mengirim melalui provider yang akan diganti, tetapi data integrity, provenance, dan batas OTP tidak boleh dilonggarkan. |
| Alternatif yang dipertimbangkan | Tetap mengirim melalui provider lama; mematikan OTP sekaligus; menghapus dua delivery agar audit hijau; menunda seluruh perbaikan pembayaran. |
| Dampak | Perbaikan payment return dapat aktif secara aman. WhatsApp operasional tidak boleh diklaim aktif atau sehat sampai provider pengganti, credential restricted, migration, UAT, dan canary berizin lulus. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; exact source `a9127dc4595f2d8d7e60094ac330cac76448b255`, release `20260827210830-a9127dc`, `BUSINESS_READY=false` |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [Gaps](GAPS.md) |

## DEC-114 - Booking Detail menyediakan tiga template WhatsApp yang dapat disalin

| Field | Isi |
|---|---|
| Tanggal | 2026-08-28 |
| Topik | Template komunikasi customer dari Booking Detail SagaBook |
| Keputusan | Setiap Booking Detail menyediakan aksi salin untuk Konfirmasi Sesi Foto, Pengingat Sesi Foto, dan Pengiriman Link Drive Foto. Pesan memakai detail booking terbaru dan dapat diedit melalui Template Editor. Booking Detail tidak membuka WhatsApp melalui tombol maupun API; admin menempel dan mengirim sendiri. |
| Alasan | Operator membutuhkan pesan customer yang konsisten dan siap ditempel tanpa mengetik ulang detail setiap booking. |
| Alternatif yang dipertimbangkan | Mempertahankan satu template hard-coded; menyalin template mentah dari halaman editor; langsung mengirim otomatis melalui provider. |
| Dampak | Renderer server-side, template default, placeholder allowlist, capability copy terpisah, tenant/cabang guard, serta audit public-safe ditambahkan. Copy tetap manual, tidak mengubah status atau delivery ledger, dan tidak melewati suspend provider. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PUSHED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / BUSINESS_READY=false`; exact source `68b978e533d2fcc23dd7be23ddf23b2328f51a6b`, release `20260828063524-68b978e`, rollback `20260828062330-4aae315`; authenticated clipboard UAT residual |
| Dokumen terkait | [SagaBook Product](products/sagabook/PRODUCT.md), [SagaBook Dossier](products/sagabook/DOSSIER.md), [SagaBook Changelog](products/sagabook/CHANGELOG.md), [SagaBook Ledger](products/sagabook/FEATURE_COVERAGE_LEDGER.md) |

## DEC-141 - SagaView S382 boleh diaktifkan dengan residual physical UAT

| Field | Isi |
|---|---|
| Tanggal | 2026-09-03 |
| Topik | Batas owner exception untuk activation SagaView S382 |
| Keputusan | Founder mengizinkan exact pair S382 dideploy dengan kondisi penyimpanan yang ada dan tanpa receipt physical UAT exact pair, selama seluruh gate source, backup, restore, provenance, health, public/security smoke, rollback, dan shared release lock tetap lulus. |
| Alasan | Perbaikan cumulative dan kompatibilitas build VPS sudah terverifikasi, sedangkan physical UAT memerlukan langkah operator terpisah. |
| Alternatif yang dipertimbangkan | Menahan deployment sampai physical UAT; melewati seluruh release gate; mengonversi receipt kandidat lama. |
| Dampak | Production dapat diaktifkan, tetapi pengecualian bukan bukti UAT. Physical UAT 12 gate, count 50/200/500, konfirmasi operator/reviewer, dan receipt final tetap residual; `UAT_ACCEPTED` dan `BUSINESS_READY` tidak boleh diklaim. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / IMPLEMENTED / PRODUCTION_ACTIVATED / PHYSICAL_UAT_EVIDENCE_PENDING / BUSINESS_READY=false`; backend `ceb33732144badbb929d212b0d5d7b3fd0e24474`, Studio `6bd8e54a0d472e700ec9acf00112f468656a0583` |
| Dokumen terkait | [SagaView Product](products/sagaview/PRODUCT.md), [SagaView Dossier](products/sagaview/DOSSIER.md), [SagaView Changelog](products/sagaview/CHANGELOG.md), [SagaView Ledger](products/sagaview/FEATURE_COVERAGE_LEDGER.md), [Gaps](GAPS.md) |

## DEC-150 - Saga Member memakai V4 Editorial Coffee Utility pada public dummy

| Field | Isi |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Arah visual dan deployment Saga Member public dummy |
| Keputusan | Terapkan seluruh batch perbaikan UI/UX sebagai V4 Editorial Coffee Utility, merge ke canonical main, dan deploy ke satu stable public Vercel URL. Runtime tetap memakai data dummy dan tidak mengaktifkan backend, provider, transaksi, atau data nyata. |
| Alasan | Founder meminta perubahan visual yang signifikan, lebih rapi, mobile-first, tidak terasa generatif, dan bisa langsung dicoba melalui satu link publik tetap. |
| Alternatif yang dipertimbangkan | Mempertahankan V3; hanya mengganti aset hero; menunda deployment sampai backend nyata aktif. |
| Dampak | Lima primary route, typography, palette, texture, gradient, effects, motion, dan navigation berubah pada static public demo. Private VPS D0, QRIS, Resend, Push, NFC, printer, real account, dan business readiness tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / IMPLEMENTED / SAGA_MEMBER_V4_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`; source `99ca02a06bb85d52570d35454cd5c3c0a0d4087d`, PR #18, deployment `dpl_58yvx5Me4wLb3xwgBMnaczZmmGGY` |
| Dokumen terkait | [Saga Platform Product](products/saga-platform/PRODUCT.md), [Saga Platform Dossier](products/saga-platform/DOSSIER.md), [Saga Platform Changelog](products/saga-platform/CHANGELOG.md) |

## DEC-156 - Saga Member Card memakai overlay stroke dan stepper tema satu baris

| Field | Isi |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Keterbacaan ekspor kartu dan navigasi tema Saga Member public dummy |
| Keputusan | Hapus rectangle di belakang identitas, Member ID, dan NFC pada preview serta PNG; gunakan stroke adaptif. Ganti rail tujuh tema dengan satu tema aktif dan tombol kiri/kanan yang siklik. |
| Alasan | Founder menemukan posisi rectangle pada PNG tidak presisi, rectangle menutupi artwork, dan rail tema kurang responsif pada mobile. |
| Alternatif yang dipertimbangkan | Memperbaiki ukuran rectangle; mempertahankan rail horizontal; memakai dropdown tema. |
| Dampak | Artwork lebih bersih, identitas tidak terpotong panel, pemilihan tema konsisten pada 320–430 px, dan target sentuh tetap 44 px. Backend, provider, NFC nyata, data, dan transaksi tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / IMPLEMENTED / SAGA_MEMBER_V21_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`; source `a788cce43fda9f12d12c4fbb9db9f69bf492f841`, PR #37, deployment `dpl_APiyaJGgW9v4BecMyGEHWT3TkELz` |
| Dokumen terkait | [Saga Platform Product](products/saga-platform/PRODUCT.md), [Saga Platform Dossier](products/saga-platform/DOSSIER.md), [Saga Platform Changelog](products/saga-platform/CHANGELOG.md) |

## DEC-157 - Hero Jelajah Saga Member memakai lockup dua baris rata tengah

| Field | Isi |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Hierarki typography hero Jelajah Saga Member public dummy |
| Keputusan | Pusatkan eyebrow, judul, dan deskripsi hero Jelajah; kunci judul menjadi dua baris `Temukan yang kamu` / `butuhkan.`; gunakan ukuran responsif 28-32 px dan spacing vertikal yang lebih lega. |
| Alasan | Founder menilai wrap tiga baris sebelumnya terlalu menumpuk dan meminta komposisi di tengah dengan line break serta jarak yang disengaja. |
| Alternatif yang dipertimbangkan | Mempertahankan wrap otomatis tiga baris; mengecilkan font tanpa mengubah komposisi; memakai satu baris yang akan terlalu sempit pada mobile. |
| Dampak | Hero lebih tenang dan mudah dipindai pada 320-430 px tanpa mengubah navigasi, data, backend, provider, atau transaksi. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / IMPLEMENTED / SAGA_MEMBER_V22_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`; source `7c82148e599fea9cd42eac1f8cb7f5bf617f310e`, PR #38, deployment `dpl_9qWcZtJ52cpwoRPgMXEVapJgpHhL` |
| Dokumen terkait | [Saga Platform Product](products/saga-platform/PRODUCT.md), [Saga Platform Dossier](products/saga-platform/DOSSIER.md), [Saga Platform Changelog](products/saga-platform/CHANGELOG.md) |

## DEC-151 - Saga Member memakai V5 Urban Coffee Club pada public dummy

| Field | Isi |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Finalisasi visual dan deployment Saga Member public dummy |
| Keputusan | Jalankan seluruh batch V5 Urban Coffee Club, merge melalui canonical main, dan deploy ke satu stable public Vercel URL setelah Preview, CI, dan UAT lulus. Runtime tetap memakai data dummy tanpa backend/provider nyata. |
| Alasan | Founder meminta peningkatan signifikan pada animasi, typography, warna, tekstur, gradient, dan effect agar tampilan lebih modern, editorial, serta tidak terasa AI-generated. |
| Alternatif yang dipertimbangkan | Mempertahankan V4; memperbanyak gambar generatif; mengubah URL publik; mengaktifkan backend/provider bersama redesign. |
| Dampak | Lima primary route dan route sekunder memakai hierarchy Urban Coffee Club, tiga local SVG texture, restrained gradient/effect/motion, minimum typography 12 px, touch target 44 px, dan nav clearance. Static public dummy berubah; private VPS D0, QRIS, Resend, Push, NFC, printer, real account, serta business readiness tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / IMPLEMENTED / SAGA_MEMBER_V5_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`; source `f11172a8540263c4394666fb4f722e15546f9bba`, PR #19, deployment `dpl_EQ64iVww84S8DsSbSLVY8W1MhVoW` |
| Dokumen terkait | [Saga Platform Product](products/saga-platform/PRODUCT.md), [Saga Platform Dossier](products/saga-platform/DOSSIER.md), [Saga Platform Changelog](products/saga-platform/CHANGELOG.md) |

## DEC-152 - Beranda Saga Member memakai V6 Daily Lobby pada public dummy

| Field | Isi |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Home experience dan deployment Saga Member public dummy |
| Keputusan | Jalankan seluruh sepuluh batch perbaikan Beranda sebagai V6 Daily Lobby, merge melalui canonical main, lalu promosikan exact Preview ke satu stable public Vercel URL. Runtime tetap data dummy tanpa backend/provider nyata. |
| Alasan | Founder meminta Beranda yang tidak polos, memiliki experience lebih khas, small-wide slideshow, serta typography dan sizing yang lebih matang. |
| Alternatif yang dipertimbangkan | Mempertahankan Home V5; autoplay dua detik; memperbanyak gambar generatif; mengubah route lain sekaligus. |
| Dampak | Beranda memiliki sapaan waktu lokal, compact wallet, empat-slide carousel, shortcut, context, tier, dan activity. Carousel memakai interval empat detik untuk keterbacaan, kontrol pause/manual/swipe, pause saat off-screen, serta reduced-motion. Runtime public dummy berubah; private VPS D0, QRIS, Resend, Push, NFC, printer, real account, serta business readiness tidak berubah. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / IMPLEMENTED / SAGA_MEMBER_V6_DAILY_LOBBY_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`; source `85a6f8bc4151e414bb0ca7235922162d0d914190`, PR #20, deployment `dpl_CqeoVBX1Q11ZKc4C4p2tVRkXkMLv` |
| Dokumen terkait | [Saga Platform Product](products/saga-platform/PRODUCT.md), [Saga Platform Dossier](products/saga-platform/DOSSIER.md), [Saga Platform Changelog](products/saga-platform/CHANGELOG.md) |

## DEC-153 - Beranda Saga Member memakai V7 Home Editorial Final pada public dummy

| Field | Isi |
|---|---|
| Tanggal | 2026-09-04 |
| Topik | Finalisasi pengalaman Beranda Saga Member public dummy |
| Keputusan | Lengkapi seluruh perbaikan Beranda menjadi V7 Home Editorial Final, validasi melalui Preview dan CI, lalu promosikan ke satu stable public Vercel URL. Runtime tetap data dummy tanpa backend, provider, transaksi, atau data nyata. |
| Alasan | Founder meminta seluruh rekomendasi Beranda dikerjakan: compact first fold, shortcut yang lebih kaya, prioritas daily context, storytelling tier/activity, motion, loading, dan fallback agar experience meningkat signifikan. |
| Alternatif yang dipertimbangkan | Mempertahankan V6; memperbanyak foto; mengubah route lain bersamaan; mengaktifkan backend/provider saat redesign. |
| Dampak | Beranda memakai shortcut dua kolom, agenda Studio prioritas, Points context, tier journey, activity timeline, progress carousel, serta placeholder foto sintetis Coffee/Studio dengan fallback. Mobile boundary 320–430 px, Plus Jakarta Sans, Feather icon, motion transform/opacity, public dummy runtime, dan business boundary tetap. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / IMPLEMENTED / SAGA_MEMBER_V7_HOME_FINAL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`; source `83b969d7c77a2ce8015fb087074d3d59e7acea39`, PR #21, deployment `dpl_7ZMPhGXxmfFG4SyUkXFZe2zWjGym` |
| Dokumen terkait | [Saga Platform Product](products/saga-platform/PRODUCT.md), [Saga Platform Dossier](products/saga-platform/DOSSIER.md), [Saga Platform Changelog](products/saga-platform/CHANGELOG.md) |
## DEC-195 - COYABAG memakai sole-owner governance untuk aktivasi publik

| Field | Isi |
|---|---|
| Tanggal | 2026-09-08 |
| Topik | Aktivasi checkout publik dan struktur owner COYABAG |
| Keputusan | Pertahankan tepat satu akun owner; jangan membuat owner kedua hanya untuk maker-checker. Aktivasi publik boleh dilakukan oleh sole active owner yang 2FA-nya terkonfirmasi setelah readiness, provider health, backup, worker, scheduler, UAT/sign-off, audit kritis, dan rollback lulus. |
| Alasan | COYABAG dimiliki dan dioperasikan oleh satu owner; akun kedua fiktif menambah kerumitan dan menurunkan kejujuran audit. |
| Alternatif yang dipertimbangkan | Membuat owner kedua; mempertahankan checkout tertutup; membypass approval tanpa guard atau audit. |
| Dampak | Checkout publik aktif pada source `187038317a5846bf121a197496aa404fde43892a` dan release `20260908-1870383`; tidak ada perubahan credential, provider selection, manual payment, atau soft-launch mode. Approval soft-launch lama ditutup sebagai superseded, bukan dipalsukan sebagai approval dua pihak. |
| Pemberi keputusan | Andreas / founder |
| Status | `CONFIRMED / PRODUCTION_ACTIVATED / COMMERCE_ACTIVE / READY_FOR_PUBLIC_ORDERS`; scope payment gateway dan shipping manual |
| Dokumen terkait | [COYABAG Product](products/coyabag/PRODUCT.md), [COYABAG Dossier](products/coyabag/DOSSIER.md), [COYABAG Changelog](products/coyabag/CHANGELOG.md) |

## DEC-246 - SagaPOS prioritaskan guarded deployment terpisah dari full acceptance

| Field | Isi |
|---|---|
| Tanggal | 2026-10-09 |
| Topik | Rilis akumulasi pekerjaan SagaPOS |
| Keputusan | Jalankan guarded deployment source yang telah committed/pushed memakai runner resmi dan validasi fungsi/recovery yang sesuai, lalu catat full-screen/97-module acceptance serta operator UAT sebagai tindak lanjut terpisah. |
| Alasan | Andreas memberi keputusan eksplisit agar pekerjaan segera dideploy tanpa menambah proses audit atau persetujuan baru. |
| Alternatif yang dipertimbangkan | Menunggu seluruh49 kontrak acceptance; mengaktifkan tanpa backup/restore/recovery/current/Owner/resource guards. |
| Dampak | Source8f02cef aktif, schema37 dan operational rollback51602bd terverifikasi. Required97 tidak diulang atau dinyatakanPASS; batas keselamatan/integritas, budget historis, provider dan data boundary dipertahankan. Full acceptance/BUSINESS_READY tetapOPEN. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED / PRODUCTION_ACTIVATED; bukan persetujuan aktivasi provider, transaksi uji produksi, penghapusan backup atau restore destruktif |
| Dokumen terkait | [SagaOPS Product](products/sagaops/PRODUCT.md), [SagaOPS Dossier](products/sagaops/DOSSIER.md), [SagaOPS Changelog](products/sagaops/CHANGELOG.md) |

## DEC-308 - Satu pin Maps publik untuk Kopi Saga dan Saga Studio

| Field | Isi |
|---|---|
| Tanggal | 2026-10-26 |
| Topik | Tujuan tombol lokasi kedua website bio |
| Keputusan | Gunakan [pin Kopi SAGA & SAGA Studio](https://maps.app.goo.gl/DDcpJm8HsEcLXbbK8?g_st=ic) pada kedua situs. |
| Alasan | Andreas memberikan tautan Google Maps pengganti. |
| Alternatif yang dipertimbangkan | Mempertahankan pin lama dan label sementara; digantikan instruksi terbaru. |
| Dampak | Kedua website production memakai pin yang sama; label sementara Kopi diperbarui. Tidak mengubah status buka, kontak atau transaksi. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED / PRODUCTION_ACTIVATED khusus Maps; bukan BUSINESS_READY |
| Dokumen terkait | [SagaDevs Product](products/sagadevs/PRODUCT.md), [Changelog](products/sagadevs/CHANGELOG.md) |


## DEC-333 - Arkarupa memakai monokrom dengan komposisi Holsite

| Field | Isi |
|---|---|
| Tanggal | 2026-11-20 |
| Topik | Palet dashboard dan prioritas desain |
| Keputusan | Putih, abu-abu dan hitam menggantikan palet biru/pastel/amber sebelumnya; komposisi dan navigasi Holsite serta Plus Jakarta Sans dipertahankan. |
| Alasan | Andreas meminta pewarnaan monokrom dan perbaikan desain bertahap dari level 1 menuju level 2. |
| Alternatif yang dipertimbangkan | Mempertahankan warna referensi Holsite; digantikan instruksi terbaru. |
| Dampak | Status tetap dibedakan dengan label, bentuk dan pola. Penilaian visual terpisah dari penerimaan teknis historis; tidak membuka akses atau aktivasi pilot. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED untuk monokrom/Plus Jakarta Sans; komposisi dan navigasi Holsite DEPRECATED sebagai target pengembangan sejak 24 November 2026, digantikan DEC-335. Runtime lama tidak diubah oleh keputusan ini. |
| Dokumen terkait | [Arkarupa](products/sagadevs/ARKARUPA.md), [Product](products/sagadevs/PRODUCT.md), [Changelog](products/sagadevs/CHANGELOG.md) |


## DEC-335 - Target UI/UX dan navigasi Arkarupa PMS mengikuti referensi baru

| Field | Isi |
|---|---|
| Tanggal | 2026-11-24 |
| Topik | Target desain dan strategi implementasi PMS |
| Keputusan | Andreas meminta strategi fitur, navigasi dan UI/UX mengikuti referensi PMS yang diberikan; sidebar Beranda/Proyek/Master Data/Pengaturan/Pusat Bantuan dan workspace RAB terintegrasi menjadi target baru. |
| Alasan | Referensi baru menjelaskan tampilan serta alur operasional modul yang diinginkan. |
| Alternatif yang dipertimbangkan | Mempertahankan navigasi/komposisi Holsite sebagai target; digantikan arahan baru. Palet monokrom dan Plus Jakarta Sans tetap. |
| Dampak | Detail tahap, rute, tab dan50kriteria masih proposal; tidak mengesahkan fitur sebagai selesai atau mengubah batas akses/approval. Pengadaan/keuangan tetap perlu jalur kontekstual. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED sebagai arahan target; implementasi parsial GelombangA/B kini DEMO_CODE_PUBLIC_VERIFIED pada source d98d542 dengan26/50acceptance. UAT/PILOT_READY terbuka; automation tetap PAUSED. |
| Dokumen terkait | [Arkarupa](products/sagadevs/ARKARUPA.md), [Product](products/sagadevs/PRODUCT.md), [Changelog](products/sagadevs/CHANGELOG.md) |


## DEC-336 - Role proyek Arkarupa tidak memperluas izin dan aturan pajak baru menunggu Andreas

| Field | Isi |
|---|---|
| Tanggal | 2026-11-24 |
| Topik | Batas implementasi GelombangB PMS |
| Keputusan | Pertahankan izin akun, membership dan approval saat ini; role tambahan perproyek hanya pencatatan tanggung jawab. Andreas akan mengirim aturan pajak/pembulatan baru, sehingga aturan baru belum diaktifkan. |
| Alasan | Jawaban Andreas pada klarifikasi implementasi GelombangB. |
| Alternatif yang dipertimbangkan | Memperluas izin lewat multi-role sebelum matriks final atau menebak pajak/pembulatan mockup; tidak dipilih. |
| Dampak | Tidak ada self-approval/bypass lintasproyek. B04–B07 core dan B08negosiasi/impor dapat dirilis; pajak/pembulatan B08 tetap OPEN/PIC Andreas. Formula demo tidak menjadi kebijakan pajak proyek nyata. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED batas kebijakan; nilai aturan pajak/pembulatan baru NEEDS CONFIRMATION. Implementasi source/runtime d98d542; automationPAUSED, bukan BUSINESS_READY. |
| Dokumen terkait | [Arkarupa](products/sagadevs/ARKARUPA.md), [Product](products/sagadevs/PRODUCT.md), [Gaps](GAPS.md) |


## DEC-337 — 24 November 2026 — Arkarupa tiga master dan kepemilikan harga

**CONFIRMED_REQUIREMENT; IMPLEMENTATION_NOT_DEPLOYED.** Andreas: AHSP dapat direvisi pada kebutuhan/koefisien nonharga; harga bahan dan tarif upah hanya melalui master sumber. Tiga master: AHSP, Bahan(tabBahan/Peralatan dengan jenisbiayaalat terpisah), Upah. Harga AHSP turunan read-only. Histori harga/koefisien dan snapshotRABapproved tetap; izin/no-self-approval tidak diperluas. Master didahulukan sebelum project-first/RABminimal. Source spesifikasi85154b3; runtimeC4245ad belum diganti. Pemetaan seluruhPDF berupa reviewed+kandidat, bukan imporproduksi.


## DEC-338 — 25 November 2026 — Arkarupa RAB draf nol dan panel volume kanan

Catatan 4 Desember 2026: bagian interaksi/sidebar volume dan urutan penyusunan mengikuti DEC-344. Kebutuhan sumber harga, draf, histori/izin dan snapshot tetap sepanjang tidak bertentangan; histori keputusan ini tidak dihapus.

| Field | Isi |
|---|---|
| Tanggal | 2026-11-25 |
| Topik | Memperjelas alur RAB proyek dan lokasi input ukuran |
| Keputusan | Owner menyusun semua item AHSP dahulu melalui [+] di kiri nomor Romawi dan dropdown inline. Item berukuran nol boleh disimpan draf. Dimensi diisi kemudian di panel kanan saat klik nama pekerjaan/kalkulator; tabel utama hanya satuan, volume dan harga. Tambah Baris, Batal/Terapkan; HP layar penuh. Plus Jakarta Sans dan monokrom dengan spacing/typography konsisten. |
| Alasan | Arahan dan screenshot Andreas untuk menghilangkan formulir item yang rumit dan menyamakan persepsi penggunaan. |
| Alternatif | Input P/L/T langsung di tabel atau mewajibkan ukuran positif sebelum menambahkan item; tidak digunakan untuk jalur utama baru. |
| Dampak | Memperjelas DEC-337; kepemilikan harga tiga master, izin dan snapshot tidak berubah. Nol draf berbeda dari harga kosong; total sementara dan final review harus jujur. Rincian strategi sembilan batch adalah PROPOSAL, bukan fitur terpasang. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED kebutuhan; IMPLEMENTATION_NOT_DEPLOYED. Source dokumen abd158324fe822f56b8bb1d13daa840594b9892b; runtime terakhir tercatat c4245ad, belum diverifikasi ulang pada tugas strategi. Automation PAUSED. |
| Dokumen terkait | [Arkarupa](products/sagadevs/ARKARUPA.md), [Product](products/sagadevs/PRODUCT.md), [Gaps](GAPS.md) |


## DEC-339 - Kode redeem paket voucher satu kali per akun dengan kuota teratur

| Field | Isi |
|---|---|
| Tanggal | 2026-11-28 |
| Topik | Klaim satu atau beberapa voucher melalui kode redeem di Saga Member |
| Keputusan | Satu kode dapat memberikan beberapa voucher sekaligus. Setiap akun hanya mengklaim sekali per kode. Owner dapat mengatur kuota akun; default satu akun per kode. |
| Alasan | Andreas meminta fitur input kode dan menyetujui kuota yang dapat diatur pada klarifikasi implementasi. |
| Alternatif | Kode selalu satu orang atau kode tanpa batas akun; tidak dipakai sebagai aturan tetap. |
| Dampak | Isi paket dan kuota disimpan atomik, retry tidak menggandakan hak; kuota hadiah pendaftaran tetap terpisah. Owner mengelola kode dan Member melihat voucher miliknya. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED pada release `20261128T080105Z-be2f0c5-r0u`. |
| Dokumen terkait | [Product](products/saga-platform/PRODUCT.md), [Dossier](products/saga-platform/DOSSIER.md), [Changelog](products/saga-platform/CHANGELOG.md) |


## DEC-340 - Paket kode kolaborasi foto gratis dan satu minuman setengah harga

| Field | Isi |
|---|---|
| Tanggal | 2026-11-28 |
| Topik | Dua manfaat sekaligus melalui klaim kode di Saga Member |
| Keputusan | Andreas meminta satu voucher Self Photo gratis untuk dua orang selama sepuluh menit, dan satu voucher diskon 50% untuk satu minuman all beverages. Kuota 200 akun, masa pakai 60 hari sejak klaim; satu kali per akun mengikuti DEC-339. |
| Alasan | Paket kolaborasi harus dapat diklaim dengan UI yang jelas dan dipakai sesuai manfaat yang dijanjikan. |
| Alternatif | Memakai hadiah pendaftaran Self Photo 50% atau membatasi minuman ke daftar standar; tidak memenuhi manfaat yang diminta. |
| Dampak | Template manfaat khusus, preview sebelum konfirmasi, klasifikasi minuman terbit serta booking sepuluh menit/nilai nol. Add-on tetap berbayar dan paket reguler tidak berubah. Parameter batas klaim 60 hari sejak aktivasi disampaikan saat pelaksanaan dan diterapkan; program aktif dengan batas klaim 27 Januari 2027 WIB. |
| Pemberi keputusan | Andreas / founder |
| Status | CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED. Member `20261128T191723Z-c8dc03e-r0u` (UI ringkas 29 November), kasir 5c5d571c dan Book 62a3ba67; kampanye ACTIVE, kuota 200/masa pakai 60 hari, Owner readback terverifikasi. |
| Dokumen terkait | [Platform](products/saga-platform/PRODUCT.md), [SagaBook](products/sagabook/PRODUCT.md), [SagaPOS](products/sagaops/PRODUCT.md), [Gaps](GAPS.md) |
