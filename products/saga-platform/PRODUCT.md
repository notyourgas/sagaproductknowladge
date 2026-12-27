# Saga Platform Product Knowledge

## 2026-12-27 — Saga Member, API produksi pulih

**CONFIRMED / PRODUCTION_RECOVERY_VERIFIED / AUTH_CANDIDATE_NOT_DEPLOYED / BUSINESS_READY=false.** Pada 12:32 UTC, API Saga Member kembali `200` setelah Customer Platform dan PWA dibuka ulang dari state tersimpan terakhir. Backup database terenkripsi baru dan restore disposable lulus; monitor produksi dan backup terjadwal lulus. Release aktif tetap `20261128T191723Z-c8dc03e-r0u`. Perbaikan login persisten masih berupa kandidat source dan tidak ikut dipasang. Penyebab write pertama yang memicu state gagal belum teridentifikasi dari log.

## 2026-12-27 — Saga Member, sesi pelanggan persisten

**CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / PRODUCTION_UNCHANGED / BUSINESS_READY=false.** Kandidat auth mempertahankan sesi pelanggan dengan access token satu jam dan refresh token yang berotasi, tersimpan pada cookie HttpOnly. Aplikasi memulihkan sesi saat dibuka, mencoba refresh saat token kedaluwarsa, dan mempertahankan sesi saat jaringan sementara bermasalah. Masa idle maksimal 120 hari; batas absolut 365 hari. Logout manual, session revoked/invalid, sesi Owner satu jam, dan auth kasir tetap memiliki batas masing-masing. Password tidak disimpan dan RLS tidak diubah.

Source: [frontend 1b4301c](https://github.com/notyourgas/saga-member/commit/1b4301ccd373420671c7b0de7e1405b1d7c540f5) dan [Customer Platform 795a0ab](https://github.com/notyourgas/saga-customer-platform/commit/795a0ab81f0dfc13063f885d232dbab4f561c19e). Static check dan 669 tes frontend lulus; 88 file tes platform lulus, termasuk simulasi jeda 7/30/90 hari, refresh, restart, invalid session, network retry, serta logout. Tiga tes opsional PostgreSQL native tidak berjalan. Browser auth belum dinyatakan PASS: pemeriksaan aksesibilitas login menemukan kontras rendah yang sama pada kandidat dan commit sebelumnya.

Kandidat belum dideploy. Pada pemeriksaan read-only 27 Desember, HTML publik merespons 200 tetapi `/v1/health` merespons 503. Jadi hasil login pada produksi dan pemulihan runtime belum diverifikasi; temuan runtime dicatat pada [GAPS](../../GAPS.md).

## 2026-12-21 — COYABAG, rilis gateway untuk QRIS di layar pembayaran

**CONFIRMED / PRODUCTION_DEPLOYED.** Saga Platform mengirim gambar QRIS dan tautan cadangan TokoPay sebagai dua field terpisah. Pemeriksaan kesehatan gateway dari checkout Coya Bag lulus. Rilis terverifikasi tanpa transaksi uang nyata. [Source Saga Platform](https://github.com/notyourgas/sagabook/commit/e3a4a325e03d5f5f2c310f05b613fc2f723e3d7c).

## 2026-11-29 - Klaim voucher lebih ringkas dan rata tengah

**CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED.** Menindaklanjuti arahan Andreas agar desain lebih padat, minim teks dan rata tengah, kartu kode kini memuat ikon hadiah kecil, judul “Klaim voucher”, input, tombol “Periksa kode” dan catatan satu kali per akun. Eyebrow dan paragraf pembuka dihapus; label input tetap tersedia bagi pembaca layar. Kolom kode dan header rata tengah, input tetap 48 px dan tombol minimal 46 px. Rincian manfaat, masa berlaku serta konfirmasi tetap muncul setelah pemeriksaan kode. Ini penyempurnaan visual; manfaat, kuota, login dan aturan klaim tidak berubah.

Frontend [cd21c677](https://github.com/notyourgas/saga-member/commit/cd21c677693eb26d331eb5b02d4b52fbaaaffd33), runner [e924e0c6](https://github.com/notyourgas/saga-customer-platform/commit/e924e0c61676558c56fa185c8e79253924e97ea2), release `20261128T191723Z-c8dc03e-r0u`. Backend tetap c8dc03e9 dan schema 15, dengan reader v5 yang sama untuk pemulihan UI. PASS: static contract, 658 tes frontend, browser/API sintetis 320/390/1440 termasuk error, preview tanpa alokasi, dua manfaat, konfirmasi, receipt, retry dan reload; tanpa overflow atau masalah aksesibilitas serius/kritis pada form. Runner 180 tes Python/26 Node dan rehearsal PostgreSQL 18 lulus; native Owner proof, backup/restore, switch→rollback→switch, backup dan monitor lulus. Delapan aset publik cocok dengan commit dan worker produksi cocok dengan source plus release ID; versi worker terverifikasi pada browser produksi anonim. Kasir dan Book tetap pada versi sebelumnya dan sehat. Tidak ada klaim atau transaksi customer produksi untuk UAT, hosted CI tidak dijalankan, dan BUSINESS_READY seluruh produk tidak disimpulkan.

## 2026-11-29 - Hierarki klaim kode voucher Member diperbaiki

**CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED.** Andreas meminta perbaikan desain setelah melihat form kode voucher yang padat. Reset margin global pada shell menimpa jarak judul/paragraf komponen; styling kini dibatasi ke komponen agar tetap konsisten. Form menampilkan ikon hadiah, judul serif “Klaim hadiahmu.”, deskripsi pendek, label di atas input dan tombol selebar kartu. Ukuran teks, jarak serta warna penjelasan membedakan informasi utama dan pendukung. Dua kartu manfaat, ketentuan, konfirmasi dan tanda terima mengikuti hierarki yang sama. Alur tetap periksa kode → baca manfaat → konfirmasi klaim → Voucherku; isi program, kuota dan masa berlaku tidak diubah.

Frontend [8d0299ed](https://github.com/notyourgas/saga-member/commit/8d0299ed5c477c7340af28819bf64f1c8c982c14) aktif pada `20261128T170937Z-c8dc03e-r0u`. Backend tetap [c8dc03e9](https://github.com/notyourgas/saga-customer-platform/commit/c8dc03e9a8ff2512d66a2f562262bad048bc1f92), schema tetap 15; runner [20fbd0c7](https://github.com/notyourgas/saga-customer-platform/commit/20fbd0c7c31613800e5da62b569a4261cb2d15d1) mengikat kandidat UI dan recovery ke backend v5 yang sama. Template/kode yang sudah aktif tetap kompatibel saat rollback UI. Tidak ada rilis kasir/Book atau aktivasi provider baru.

Validasi PASS: static contract, 658 tes frontend, browser/API sintetis pada lebar 320/390/1440 untuk error, preview tanpa alokasi, konfirmasi dua voucher, receipt, klaim ulang dan reload; tanpa overflow atau temuan aksesibilitas serius/kritis pada form. Runner 179 tes Python dan 25 Node, rehearsal PostgreSQL 18 dengan restart/restore/session logout serta replay dua manfaat pada reader sebelumnya lulus. Native produksi Owner proof, encrypted backup/restore, switch→rollback→switch, backup dan monitor lulus. Delapan aset publik cocok byte dengan commit dan service worker produksi cocok dengan source plus release ID yang disisipkan runtime. Browser produksi anonim memverifikasi versi worker baru; ini tidak menguji transaksi customer atau perangkat fisik. Hosted CI tidak dijalankan. Tidak ada blocker rilis UI yang tersisa; BUSINESS_READY seluruh produk tidak disimpulkan.

## 2026-11-28 - Paket voucher kolaborasi foto dan minuman aktif

**CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED.** Paket kode kolaborasi sudah dibuat melalui Owner terautentikasi dan dapat diklaim di Saga Member. Setiap akun mengklaim sekali dan menerima tepat dua voucher: satu sesi Self Photo gratis untuk maksimal dua orang selama sepuluh menit, serta diskon 50% untuk satu minuman dari seluruh beverages. Kuota total 200 akun; setiap voucher berlaku 60 hari sejak klaim. Batas klaim kode 27 Januari 2027 WIB, terpisah dari masa pakai voucher. Kode aktual tetap privat dan tidak ditulis di knowledge publik. Ini konfigurasi program khusus; default kode umum mengikuti DEC-339.

Alur Member: Reward → periksa kode → lihat dua kartu benefit dan masa berlaku → konfirmasi dua voucher → tanda terima dan Voucherku. Preview tidak mengurangi kuota; pengiriman ulang tidak menggandakan hak. Owner readback produksi membuktikan dua benefit, kuota 200, masa pakai 60 hari dan status aktif; pemeriksaan tersebut tidak melakukan klaim. Pemeriksaan kode tanpa sesi ditolak (401). Kasir mengklasifikasikan minuman dari katalog terbit, termasuk premium, dan mengalokasikan diskon hanya ke satu unit harga dasar. Add-on, makanan, es tambahan dan unit lain tetap dibayar. Replay read-only katalog aktual mencakup 34 minuman dan tujuh produk lain; pengujian menggunakan Member sintetis.

Member aktif pada `20261128T161900Z-c8dc03e-r0u`, backend [c8dc03e9](https://github.com/notyourgas/saga-customer-platform/commit/c8dc03e9a8ff2512d66a2f562262bad048bc1f92), frontend [245c8da9](https://github.com/notyourgas/saga-member/commit/245c8da9c41b2ad729b1316ea392f0e72cd76dfc), runner [c113914c](https://github.com/notyourgas/saga-customer-platform/commit/c113914c4d52d008928baff7c76225a9a9d8fe6b). Kasir aktif pada [5c5d571c](https://github.com/notyourgas/sagaops/commit/5c5d571ca40e5c08aef1f7f1a81826fce6ecdcc7), schema37 tetap, pembayaran GATEWAY dan ketersediaan commissioning offline dipertahankan. SagaBook aktif pada `20261128153109-62a3ba6`, source [62a3ba67](https://github.com/notyourgas/sagabook/commit/62a3ba675b6adf88ff6bc98f62c6ca8cc48668c2). Voucher foto mengatur sesi dua orang/sepuluh menit; booking yang sepenuhnya ditanggung dikonfirmasi bernilai nol tanpa membuat sesi gateway. Paket reguler lima belas menit dan add-on berbayar tetap berlaku. SagaView tidak dipindahkan.

Gate rilis PASS: 389 tes backend/87 berkas, 658 tes frontend, 21 tes native kasir/API Member tanpa skip, 177 tes Python dan 24 Node runner; browser nyata/API sintetis 320/390/1440 untuk preview, konfirmasi, receipt, retry dan reload tanpa overflow atau masalah aksesibilitas serius/kritis pada form. [Linux qualification 46162571510](https://github.com/notyourgas/sagaops/actions/runs/46162571510) lulus 289 tes, tiga skenario earn-points kondisional di-skip; bukti offline terikat tepat ke source 5c5d571c. Uji native PostgreSQL 18 dan pemulihan backup produksi terenkripsi membuktikan restore, restart serta recovery kandidat→versi lama→kandidat. R0 Member switch→rollback→switch lulus sebelum template baru dibuat; maintenance 4,991 dan 2,988 detik. Delapan aset Member dan delapan file backend Member/kasir cocok dengan commit. Book full PHP/build/persistence/audit wajib serta verifier independen 23/23 dan Owner readback lulus. Member memiliki backup dan monitor lulus sesudah konfigurasi kampanye disimpan, dan Owner proof tetap lulus pada payload v5. Hosted CI untuk Member/Book tidak dijalankan; keduanya memakai gate native.

Admission kapasitas telah diselesaikan dengan persetujuan eksplisit Andreas: retensi resmi menghapus enam folder versi kasir lama sekitar 1,03 GB, melindungi versi aktif, rollback dan seluruh backup. Cache source, cluster sintetis yang sudah berhenti serta salinan seed milik pengujian juga dibersihkan; data customer tidak ikut dibersihkan. Backup kasir terenkripsi, disposable restore dan salinan off-host dengan checksum lulus. Empat patch Symfony 8.1.12 memenuhi gate Book tanpa paket atau migrasi baru.

Template khusus membuat payload Member v5; downgrade ke reader lama diblokir sebelum dan sesudah drain. Recovery setelah aktivasi harus mempertahankan reader v5 serta dukungan foto dua-orang/sepuluh-menit dan diskon satu-unit di Book/kasir; gunakan versi kompatibel atau forward fix. Uji rollback sebelum kampanye tidak mengesahkan pengoperasian manfaat baru pada kode lama. Tidak ada grant, booking atau pembayaran customer produksi yang dibuat untuk UAT. Transaksi customer dan iPhone/Chromebook/printer fisik tetap OPEN; commissioning perangkat offline tidak diaktifkan oleh rilis ini. Audit security mendalam NOT_REQUESTED; BUSINESS_READY seluruh produk tidak disimpulkan.

## 2026-11-28 - Paket voucher kolaborasi foto dan minuman: kesiapan tiga aplikasi (checkpoint historis; ditutup)

**CONFIRMED ketentuan Andreas; LOCAL_VALIDATED pada Member/kasir; SagaBook PRODUCTION_ACTIVATED.** Satu paket kode kolaborasi direncanakan memberi tepat dua voucher: satu sesi Self Photo gratis untuk maksimal dua orang selama sepuluh menit, serta diskon 50% untuk satu minuman dari seluruh menu beverages. Kuota 200 akun, satu klaim per akun; voucher berlaku 60 hari sejak klaim. Parameter operasional batas klaim yang disampaikan saat pelaksanaan adalah 60 hari sejak aktivasi. Kode aktual tidak diterbitkan di knowledge publik. **Kampanye belum dibuat atau diaktifkan**, sehingga perubahan ini belum menjadi janji voucher yang sudah dapat diklaim.

Member menampilkan pemeriksaan kode, dua kartu benefit beserta masa berlaku, konfirmasi klaim, lalu tanda terima dan Voucherku. Preview tidak mengalokasikan voucher; retry mengembalikan hak yang sama. Kasir mengklasifikasikan beverages dari katalog terbit, mencakup menu premium dan menu baru, bukan daftar produk tetap. Diskon berlaku pada satu unit harga dasar; makanan, es tambahan, unit lain dan modifier tetap dibayar. Replay katalog produksi secara read-only membuktikan 34 minuman eligible dan tujuh produk lain dikecualikan, memakai Member sintetis tanpa transaksi produksi.

SagaBook aktif pada release `20261128153109-62a3ba6`, source [62a3ba67](https://github.com/notyourgas/sagabook/commit/62a3ba675b6adf88ff6bc98f62c6ca8cc48668c2). Ketentuan voucher terverifikasi dapat mengatur sesi dua orang/sepuluh menit dan menutup harga dasar sesi penuh. Booking yang sepenuhnya ditanggung dikonfirmasi pada nilai nol tanpa membuat sesi gateway; add-on tetap dibayar. Paket reguler lima belas menit tidak diubah. Tidak ada migrasi SQL baru. Rilis native beserta full PHP, build, persistence unit/browser, audit wajib dan restore terenkripsi/offsite lulus; verifier produksi independen dan Owner readback lulus. Empat dependensi Symfony diperbarui terbatas ke 8.1.12 untuk memenuhi gate rilis. SagaView tetap memakai runtime terpisah.

Kandidat Member backend [c8dc03e9](https://github.com/notyourgas/saga-customer-platform/commit/c8dc03e9a8ff2512d66a2f562262bad048bc1f92), frontend [245c8da9](https://github.com/notyourgas/saga-member/commit/245c8da9c41b2ad729b1316ea392f0e72cd76dfc), kasir [5c5d571c](https://github.com/notyourgas/sagaops/commit/5c5d571ca40e5c08aef1f7f1a81826fce6ecdcc7), dan runner [c113914c](https://github.com/notyourgas/saga-customer-platform/commit/c113914c4d52d008928baff7c76225a9a9d8fe6b) sudah dipush. Backend 389 tes/87 berkas, frontend 658 tes, native PostgreSQL 18 + API Member nyata 21 tes kasir tanpa skip, dan browser sintetis 320/390/1440 px lulus. Preview, dua benefit, konfirmasi, receipt, retry, reload dan overflow diperiksa; tidak ada pelanggaran aksesibilitas serius/kritis pada form. Native Member membuktikan restart, pemulihan, sesi tersimpan/logout, serta penolakan reader v4 terhadap payload v5. Payload v5 baru muncul setelah template manfaat khusus dibuat; pemulihan kemudian memerlukan reader yang kompatibel, bukan downgrade atau penghapusan data.

**BLOCKED pada admission kapasitas kasir, menunggu izin pembersihan retensi.** Backup kasir terenkripsi, pemulihan disposable dan salinan off-host dengan checksum sudah lulus; rilis berhenti sebelum staging/aktivasi ketika pengaman kapasitas volume menolak. Dry-run resmi mengusulkan enam folder versi lama (sekitar 1,03 GB), dengan current, rollback dan semua backup dilindungi. Tidak ada prune dijalankan tanpa jawaban Andreas. Member masih aktif pada release generik `20261128T080105Z-be2f0c5-r0u`; kasir masih `bc08cd9101b1d05141a39a7cdcc8590c2ecccf39`. Langkah berikut: keputusan retensi, native stage/recovery/aktivasi kasir, rilis Member, lalu Owner membuat dan membaca ulang paket kode. Tidak ada grant atau transaksi customer produksi dibuat untuk UAT. Hosted CI NOT_RUN, perangkat iPhone fisik/customer UAT OPEN, audit security mendalam NOT_REQUESTED; BUSINESS_READY seluruh produk tidak disimpulkan.

## 2026-11-28 - Kode redeem dapat memberikan beberapa voucher

**CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED.** Sesuai arahan Andreas dan DEC-339, Member dapat memasukkan kode redeem pada halaman Reward. Satu kode memberi seluruh isi paket sekaligus, satu kali per akun; pengiriman ulang mengembalikan voucher yang sama. Owner mengatur kuota akun (default satu, maksimum 10.000), waktu klaim, pilihan voucher dan jumlah setiap voucher (maksimum 20 per akun). Kode dapat dijeda atau dilanjutkan. Jeda hanya menghentikan klaim baru; voucher yang sudah diperoleh tetap mengikuti masa pakainya.

Owner memilih template penawaran aktif, termasuk minuman standar gratis, Self Photo Couple 50%, dan voucher diskon yang sudah diterbitkan. Server menyalin batas produk/outlet serta benefit saat kode dibuat. Masa pakai voucher mulai saat klaim berhasil. Klaim paket tidak mengurangi kuota hadiah pendaftaran atau stok penawaran template. Kode paket berbeda dari kode voucher individual yang dipakai di kasir/Book. Aturan satu voucher per transaksi, add-on berbayar, consent, sesi dan eligibility existing tetap berlaku. Daftar kode dan kuotanya hanya terlihat pada Owner.

Source backend [be2f0c53](https://github.com/notyourgas/saga-customer-platform/commit/be2f0c53e9d7435e6027ec76a8c4624628b5e602), frontend [a820fba9](https://github.com/notyourgas/saga-member/commit/a820fba97b0f6754b5d513d341415d736348420f), runner [28253e4b](https://github.com/notyourgas/saga-customer-platform/commit/28253e4baf47c07cccb56a590161d6d2959ae985), ketiganya sudah dipush. Artifact SHA-256 `c2f9a5f393bdd0733e0d0a37a9e469daca76bf0caf26fb7458721ef9b936c829`, contracts tetap `3279a02b6d06d3532190488f6abbcc59c312d120`. Static checks, 386 tes backend/86 berkas, 656 tes frontend, 165 tes Python dan 23 tes Node runner PASS. Browser fixture memakai API backend nyata: Owner 390/1440 px membuat paket, Member 320/390/1440 px menguji kode salah, tiga voucher, retry, reload dan overflow PASS. Native PostgreSQL 18 backup/restore, restart, replay dan quote Salted Caramel Rp18.000 PASS. Tidak ada transaksi atau kode pelanggan produksi yang dibuat dalam pengujian.

Tidak ada migrasi SQL baru (15 tetap 15). Payload menjadi v4 setelah kode pertama dibuat; reader lama wajib menolak agar hak pelanggan tidak terhapus. R0 memblokir downgrade sesudah ada data v4, termasuk pemeriksaan ulang setelah drain. Pemulihan setelah penggunaan fitur memerlukan reader v4 atau forward fix. Hosted CI NOT_RUN; login/transaksi pelanggan produksi dan perangkat iPhone fisik belum diuji; BUSINESS_READY seluruh produk tidak disimpulkan.

Production sudah berubah melalui jalur R0: release aktif `20261128T080105Z-be2f0c5-r0u`, backend/frontend sesuai source kandidat di atas. Fresh effective Owner proof, backup production terenkripsi/disposable restore, switch→rollback→switch, active backup dan monitor customer/member/public PASS. Delapan aset publik frontend dan lima file backend cocok byte-for-byte dengan commit. Authenticated Owner readback membuktikan dua template aktif (minuman gratis dan Self Photo Couple 50%) serta proyeksi kode tersedia, lalu sesi uji logout. Pemeriksaan kode tanpa sesi ditolak (401). Tidak ada kode/grant customer produksi dibuat oleh deployment. Konfigurasi hadiah, provider/push dan source POS yang aktif tetap dipertahankan. Next: Owner membuat kode sesuai program yang disetujui dan Member memakai kode pada perangkatnya. Sinkronisasi knowledge main HEAD mencatat aktivasi fitur terverifikasi; transaksi pelanggan dan UAT iPhone tetap terpisah.

## 2026-11-19 - Kandidat pembulatan poin belanja Kopi Saga

**CONFIRMED / LOCAL_VALIDATED.** Kandidat Customer Platform 039b35d46c5dcb1c07447c7cbb147e67b2915de7 menyiapkan aturan poin transaksi Kopi Saga sebesar satu poin per Rp1.000 belanja yang memenuhi syarat. Sisa lebih dari Rp500 dibulatkan naik. Nilai Rp16.500 menjadi 16 poin dan Rp16.600 menjadi 17 poin. XP mengikuti aturan yang berlaku. Koreksi transaksi merujuk versi perhitungan perolehan aslinya.

Perubahan ini belum diaktifkan di produksi. Verifikasi mencakup perhitungan, retry, refund dan kompatibilitas pembaca lintas aturan dengan data sintetis. Aktivasi dan verifikasi di kiosk fisik masih terbuka.

## 2026-11-19 - Pilihan notifikasi saat mulai memakai Saga Member

**CONFIRMED / PRODUCTION_ACTIVATED.** Saga Member menawarkan izin notifikasi setelah profil member baru selesai atau saat member lama masuk dengan perangkat yang belum terdaftar. Pilihan Izinkan notifikasi promo mendaftarkan perangkat setelah izin browser, lalu menyimpan preferensi Cerita & promo. Nanti dapat dipilih selama sesi berjalan. Pada iPhone yang membuka dari browser, dialog mengarahkan pemasangan ke Layar Utama. [Saga Member](https://app.sagamember.site/member).

Rilis 20261119T095053Z-6086df7-r0u memakai frontend 13cb02987fa0f456d0c1dbe0c095077de9bcc9af. Uji browser dengan akun sintetis memverifikasi onboarding, login kembali, penundaan dan perangkat aktif. Pemeriksaan aset publik, pemulihan, rollback dan aktivasi ulang lulus.

## 2026-11-19 - Notifikasi push terjadwal Saga Member

**CONFIRMED / PRODUCTION_ACTIVATED.** Owner dapat menjadwalkan pengumuman dalam WIB dan memilih pengiriman push. Pengiriman otomatis menjangkau perangkat yang memberi izin dan akun aktif yang menyalakan preferensi Promo. Pengiriman mengikuti jam tenang serta masa tayang pengumuman. Mengetuk notifikasi membuka pengumuman di Inbox. Member dapat mengatur izin perangkat di Akun. [Saga Member](https://app.sagamember.site/member).

Rilis 20261119T075352Z-6086df7-r0u memakai frontend fb6052493ad7da72dcfd62a31b4804f02260be75 dan Customer Platform 6086df7a2b377c88187c0286580665596c9250a2. Konfigurasi publik, service worker, enkripsi dengan data sintetis, simulasi PostgreSQL, rollback, aktivasi ulang, backup, dan monitor lulus. Penerimaan pada perangkat fisik masih belum terverifikasi. Belum ada pesan siaran yang diterbitkan sebagai bagian dari rilis.

## 2026-11-19 - Logo teks dua baris Saga Member

**CONFIRMED / PRODUCTION_ACTIVATED.** Logo teks menempatkan Saga dalam Instrument Serif di atas Member dengan jarak rapat. Ikon aplikasi, favicon, header, layar masuk, dan pendaftaran memakai susunan ini. Koleksi desain kartu tetap tersedia. [Saga Member](https://app.sagamember.site/member).

Frontend `637bf26cdb8bfc0bdb7343036764cb889f1761d1` aktif pada rilis `20261119T071811Z-3346b54-r0u` dengan Customer Platform `3346b547b3f0b5075dab43a9bece68492592b306`. Pemeriksaan aset publik mencocokkan SVG dan PNG 180, 192, dan 512 piksel. Uji tampilan Chromium dan WebKit pada viewport mobile, uji pemulihan PostgreSQL, rollback, dan monitor produksi lulus.

## 2026-11-19 - Voyager menjadi level awal member aktif

**CONFIRMED / PRODUCTION_ACTIVATED.** Akun aktif Saga Member mendapat level minimal Voyager sejak registrasi. Akun Pioneer dan Legend mempertahankan levelnya dan mendapat benefit yang sama. Diskon pembelian yang memenuhi syarat adalah 10% dengan batas Rp15.000 per transaksi. SagaPOS Kiosk memakai aturan dari Saga Member saat QR atau kode kiosk menghubungkan akun. Promo dan diskon member berlaku terpisah. Jika promo otomatis memberi potongan lebih besar, SagaPOS memakai promo itu. [Saga Member](https://app.sagamember.site/member).

Customer Platform `3346b547b3f0b5075dab43a9bece68492592b306` aktif pada rilis `20261119T064303Z-3346b54-r0u`. Frontend `fcca2eb6e77fb6fafd505ba6ff3a805d754fa2a1` dan SagaPOS `590c01fa984b0c94a62db4bbc13ee84f19cf9c48` menggunakan alur yang sudah tersedia. CI Linux, pemulihan PostgreSQL, rollback, dan monitor produksi lulus. Pengujian integrasi mencakup akun aktif lama dan baru, level lebih tinggi, tamu, akun nonaktif, batas diskon, dan promo. Pemeriksaan QR dan kode pada jalur produksi lulus. Transaksi berbayar pada kiosk fisik masih terbuka.

## 2026-11-19 - Feed promo SagaPOS tampil di Saga Member produksi

**CONFIRMED / PRODUCTION_ACTIVATED.** Beranda Saga Member membaca promosi yang terbit pada layar awal SagaPOS Kiosk. Pemeriksaan kedua endpoint produksi mencocokkan Daily Dose, Free Session, School Fiesta, termasuk judul, ringkasan, masa berlaku, dan poster yang tersedia. Chromium dan WebKit menguji pergantian banner dan pembukaan Detail promo dengan proyeksi akun simulasi. Feed ini menyediakan informasi kampanye. [Saga Member](https://app.sagamember.site/member).

SagaPOS aktif pada source `590c01fa984b0c94a62db4bbc13ee84f19cf9c48` dengan rollback `1a72a8d9197018dd07319167bc18994081bc0ab7`. Saga Member memakai rilis `20261119T044120Z-807c295-r0u`. Kualifikasi Linux, uji pemulihan PostgreSQL dan rollback, serta monitor produksi lulus. Uji kiosk fisik dan transaksi produksi masih terbuka.

## 2026-11-19 - Finalisasi UI/UX Saga Member aktif di produksi

**CONFIRMED / PRODUCTION_ACTIVATED untuk Saga Member.** Setelah otorisasi Andreas, rilis `20261119T044120Z-807c295-r0u` mengaktifkan frontend `fcca2eb6e77fb6fafd505ba6ff3a805d754fa2a1` dengan Customer Platform `807c2958e8aef9e04bb6192f580ec658cc0dbe64`. Beranda membuat check-in dan aksi kiosk lebih mudah ditemukan. Reward memisahkan katalog poin dan voucher, Riwayat Poin memuat penambahan serta pengurangan, dan struk tetap terhubung ke transaksi yang tepat. Kartu mempertahankan 35 pilihan desain. Akun, Quest bersyarat, Saga Studio, serta pemulihan sesi dan fokus mengikuti data atau kapabilitas server. [Saga Member produksi](https://app.sagamember.site/member).

Pemulihan PostgreSQL 18, backup, rollback, identitas aset publik, dan monitor lulus. Chromium dan WebKit menguji aset produksi dengan proyeksi member sintetis serta halaman masuk publik. Uji akun member produksi dan kiosk fisik masih terbuka. Status integrasi feed tercatat pada entri produksi Feed promo SagaPOS.

## 2026-11-19 - Banner promo Kopi Saga dan Saga Studio di Beranda Member

**CONFIRMED / LOCAL_VALIDATED.** Panel informasi promo di antara progres level dan Daily Check-in menampilkan kampanye layar awal SagaPOS Kiosk dari sumber yang sama: Daily Dose, Free Session, dan School Fiesta. Banner memakai nama, syarat, dan periode kiosk. Detail membuka promo yang sedang dipilih terlebih dahulu. Poster resmi Daily Dose dan Free Session dipakai kembali. School Fiesta memakai foto Studio dengan teks perpanjangan sampai 30 November 2026 karena poster awal memuat tanggal lama.

Frontend Saga Member `7602737cb32d783e31dd563505ab80b9b14af620`, SagaPOS `3f549731b7b0370f72c5cc09194411951b80c2ad`. Chromium dan WebKit memverifikasi poster dan detail pada viewport 320, 390, dan 1440 px. Uji kiosk mencakup batas waktu kampanye, navigasi, katalog Daily Dose, dan kelangsungan alur pesan. Promo duplikat disaring. Bagian ini mencatat validasi lokal saat kandidat promo dibuat. Status aktivasi tercatat pada entri produksi Feed promo SagaPOS.

## 2026-11-19 - Panel saldo dan XP ringkas aktif di Saga Member

**CONFIRMED / PRODUCTION_ACTIVATED.** Setelah otorisasi Andreas, Beranda menempatkan simbol P dan saldo di kiri, dengan total XP, target berikutnya, dan bar progres di kanan. Angka mengikuti lebar panel dan tetap dibaca dalam format Indonesia. Pada ukuran teks yang lebih besar, bagian XP dapat berpindah ke bawah.

Source Saga Member `ed78f585a369eb38a71af98fc8d5b37f941509b8`. Pada viewport 390 px, kedua panel selebar 342 px dan tinggi panel berkurang dari 150 menjadi 74 px. Pemeriksaan statis dan 643 tes frontend lulus. Chromium dan WebKit memverifikasi saldo, progres, dan dua aksi Beranda pada 320, 390, 430, dan 1440 px. Rilis `20261118T172927Z-807c295-r0u` memakai frontend tersebut dengan Customer Platform `807c2958e8aef9e04bb6192f580ec658cc0dbe64`. Uji pemulihan PostgreSQL 18, rollback, monitor, dan verifikasi aset publik lulus. Uji browser dengan aset produksi memakai akun dan saldo sintetis dan memverifikasi Riwayat poin serta akses ke Scan QR Kiosk. [Saga Member produksi](https://app.sagamember.site/member).

## 2026-11-19 - Riwayat poin dan Scan QR Kiosk di Beranda Saga Member

**CONFIRMED / LOCAL_VALIDATED.** Andreas menetapkan Riwayat poin di kiri dan Scan QR Kiosk di kanan pada satu baris selebar kartu. Riwayat membuka halaman mutasi poin. Kartu dan Reward dapat diakses melalui navigasi utama. Simbol P dan saldo dalam format Indonesia menjadi fokus di bagian atas panel. Total XP, bar progres, dan target level memakai satu bagian berlebar penuh di bawah saldo.

Source Saga Member `e6c3cc0a0f7ea3484871ac617b0d931d8bd99d27`. Pemeriksaan statis dan 643 tes frontend lulus. Chromium dan WebKit memverifikasi tombol, formulir kode kiosk, hierarki XP, saldo panjang, dan navigasi pada lebar 320, 390, 430, dan 1440 px. Tata letak dua baris ini menjadi kandidat lokal sebelum digantikan panel ringkas.

## 2026-11-19 - Tiga tombol cepat dan saldo poin di Beranda Saga Member

**CONFIRMED / LOCAL_VALIDATED.** Andreas memilih referensi Beranda kedua untuk tata letak saldo dan XP. Lihat kartu, Scan QR Kiosk, dan Reward poin berjajar sepanjang lebar kartu. Scan QR Kiosk menjadi tombol utama. Di kiri, ikon P mendampingi angka saldo penuh dengan ukuran yang menyesuaikan panjang angka. Riwayat poin berada di bawah saldo. Total XP, target level, dan bar progres berada di kanan.

Source Saga Member `29165b1f8d7fe5827d9419b12cf8edd7e932a46f`. Pemeriksaan statis dan 643 tes frontend lulus. Chromium dan WebKit memverifikasi tata letak, kartu klasik, saldo besar, navigasi, dan akses ke dialog QR serta kode kiosk pada lebar 320, 390, 430, dan 1440 px. Kandidat tiga tombol digantikan oleh revisi Riwayat poin dan Scan QR Kiosk. Kandidat ini belum pernah diaktifkan di produksi.

## 2026-11-18 - Lepas dan pindai ulang member di kiosk

**CONFIRMED / PRODUCTION_ACTIVATED.** Andreas meminta tombol Kembali mereset tautan member bila pelanggan salah pindai. Setelah akun terhubung, Kembali melepas akun dari sesi aktif dan kembali ke layar Tampilkan QR Kiosk. Aksi Ganti dari keranjang memakai pelepasan yang sama. Voucher, pilihan uang tunai, dan perhitungan harga dari akun lama dibersihkan. Item pesanan tetap tersedia. Bila pelepasan gagal, kiosk memberi pesan coba lagi dan mempertahankan akun yang masih terhubung.

SagaPOS aktif pada source `c339d6fa05509acb78c1a7af14dd5b6e3527ebe9` dengan rollback `9942cf49951d12256365490decf51fe119263f71`. Tes Chromium dan WebKit mencakup akun awal, kegagalan pelepasan, akun pengganti melalui QR dan kode kiosk, serta keranjang. Kualifikasi Linux, pemulihan PostgreSQL, pemeriksaan aset yang terpasang, dan monitor produksi lulus. **NEEDS CONFIRMATION.** Uji langsung reset di mesin fisik Kopi Saga masih terbuka.

## 2026-11-18 - QR dan kode sesi Saga Member di kiosk Kopi Saga

**CONFIRMED / PRODUCTION_ACTIVATED.** Andreas melaporkan tombol QR hilang saat kiosk mulai. Bootstrap dan reset kiosk kini membaca ketersediaan pairing. Layar Punya Saga Member? menampilkan aksi utama Tampilkan QR Kiosk. Panel menampilkan QR di atas dan kode sesi 8 karakter di bawah. Pelanggan bisa memindai QR atau memilih Pakai kode kiosk di Saga Member, lalu mengonfirmasi outlet di HP. Nomor kartu tidak perlu diketik di alur ini. QR dan kode berlaku dua menit serta ditutup setelah sesi berakhir. [SagaPOS Kiosk](https://kiosk.sagapos.site/kiosk) · [Saga Member](https://app.sagamember.site/member).

SagaPOS memakai source `9942cf49951d12256365490decf51fe119263f71`. Saga Member memakai rilis `20261118T122337Z-807c295-r0u`, frontend `611301257fd967e1e479a202fa6477d7136c2c07` dan Customer Platform `807c2958e8aef9e04bb6192f580ec658cc0dbe64`. Uji Chromium dan WebKit mencakup bootstrap, scan, input kode, konfirmasi dan akun yang muncul di kiosk uji. Validasi kiosk produksi memakai sesi uji API. **NEEDS CONFIRMATION.** Uji langsung di mesin fisik Kopi Saga masih terbuka.

## 2026-11-18 - Hierarki poin dan XP di Beranda Saga Member

**CONFIRMED / LOCAL_VALIDATED.** Andreas memilih ikon P yang lebih besar dan angka saldo di sebelahnya pada sisi kiri. Dua aksi disusun vertikal di sisi kanan dengan Lihat reward di atas Riwayat poin. Saldo memakai format Indonesia dan ukuran angka menyesuaikan panjangnya. Progres level menampilkan total dan target XP di bagian bawah.

Source `94485422784ae837e749dba6b186337c3b4bce2d` di branch `codex/member-home-points-stack-20261118`. Sebanyak 643 tes frontend lulus. WebKit dan Chromium memverifikasi tata letak, saldo besar, dan tujuan ketiga aksi pada 320, 390, 430, dan 1440 px. Kandidat tata letak ini digantikan oleh revisi Beranda 19 November 2026. Rilis produksi yang terverifikasi saat validasi adalah `20261118T122337Z-807c295-r0u`.

## 2026-11-18 - Perbaikan Safari dan koleksi desain Saga Member

**CONFIRMED / PRODUCTION_ACTIVATED.** Menindaklanjuti laporan Andreas dari iPhone, label Hari 1–7 pada Daily Check-in kini punya jarak dari tombol klaim, navigasi bawah memakai latar solid, dan sisi depan serta belakang kartu terbaca saat dibalik. Aksi Lihat kartu dan Scan QR Kiosk tetap berdampingan sepanjang lebar kartu. [Saga Member produksi](https://app.sagamember.site/member).

Pemilih kartu menghadirkan kembali 35 desain klasik dan mempertahankan tiga warna Saga r10. Member bisa mencoba desain di pratinjau, melihat desain aktif, lalu menyimpan pilihannya. Preferensi yang sudah tersimpan dibaca dari browser dan berlaku pada Beranda serta Kartu. Reward punya status memuat, gagal, dan kosong, informasi kedaluwarsa, serta filter Bisa ditukar untuk reward poin yang memenuhi syarat. Riwayat poin tetap bisa dibuka dari Beranda dan menampilkan mutasi tambah maupun kurang.

Rilis `20261118T111112Z-6a9977e-r0u` memakai frontend `fc21bb565293e0cf054a6cb9ce152b5a4fa5701c` dengan Customer Platform `6a9977eca8d910a7dbb2c17d8291e21f6347b8f4`. Validasi mencakup 641 tes frontend, 161 tes runner, WebKit dan Chromium pada 320, 390, 430, dan 1440 px, pemulihan PostgreSQL, rollback, serta pemeriksaan aset live. Pengecekan kamera simulasi dan sesi pairing di lingkungan produksi melengkapi uji integrasi sintetis QR sampai struk. **NEEDS CONFIRMATION.** Uji penerimaan di iPhone dan kiosk fisik Kopi Saga masih terbuka.

## 2026-11-18 - Tampilan prototype r10 di Saga Member produksi

**CONFIRMED / PRODUCTION_ACTIVATED.** Andreas meminta visual dan pengalaman member mengikuti prototype r10. Sebelumnya rilis memakai struktur layar lama untuk fitur redesign. Beranda, Reward, Kartu, Akun, Riwayat, level, pesanan, dan Momen Studio kini memakai tata letak, tipografi, aset, dan gerakan dari r10. Navigasi bawah mempunyai Scan QR di tengah, diapit Beranda, Reward, Kartu, dan Akun. Desktop menampilkan panel editorial dan panduan kiosk yang bisa dipakai. [Saga Member produksi](https://app.sagamember.site/member) · [Referensi r10](https://851aca3c.saga-member-preview.pages.dev/).

Saldo, reward, voucher, progres level, check-in, kode kasir, struk, dan Scan QR memakai layanan produksi. Kontrol simulasi dan panel review tetap khusus tautan prototype. Login dan pengaturan akun produksi tetap tersedia, termasuk keamanan perangkat, privasi, dan bantuan.

Rilis `20261118T104714Z-6a9977e-r0u` memakai frontend `a7012d2060d0ea5c0ddf4dcaabe6fbd60b14f273` dan paket SHA-256 `554fb22f2e733e1440e29e47d09221c504cebfd45bafeff1cdf4f083f36f5e47`. Customer Platform tetap `6a9977eca8d910a7dbb2c17d8291e21f6347b8f4` dan SagaPOS tetap `4338770705845f24ce18143f8c84f9fb562fec83`. Validasi mencakup 638 tes frontend, browser dengan sesi uji pada 320/390/1440 px, restore PostgreSQL 18, rollback ke versi sebelumnya, monitor, dan pemeriksaan aset produksi. Uji fisik kiosk dan kamera HP masih terbuka.

## 2026-11-18 - Redesign Saga Member, check-in, dan QR Kiosk

**CONFIRMED / PRODUCTION_ACTIVATED.** Andreas mengesahkan aktivasi redesign di produksi. [Saga Member produksi](https://app.sagamember.site/member) memakai Instrument Serif dan palet coklat, hitam, dan ivory. Beranda menempatkan Lihat kartu dan Scan QR Kiosk sejajar sepanjang kartu. Kartu bisa dibalik dan kode kasir dibuka lewat aksi khusus. Reward dan Akun menempatkan poin, voucher, dan riwayat di jalur yang mudah ditemukan.

Riwayat poin bisa dibuka dari Beranda, Reward, atau Akun. Riwayat memakai ledger server dan menampilkan waktu WIB, poin masuk atau keluar, saldo, dan rincian pesanan bila POS mengirim struk. Check-in memberi 1 poin per tanggal WIB dan 10 poin bonus setelah 7 hari berturut-turut, total 17 poin, tanpa XP. Member memindai QR sementara dari layar kiosk, melihat outlet dan mengonfirmasi hubungan akun. Setelah POS menyatakan pesanan lunas, struk dan alokasi poin mengikuti transaksi tersebut.

Rilis Member `20261118T101948Z-6a9977e-r0u`, frontend `3724a76bef2c652eeb50f0983c18633657b31245`, Customer Platform `6a9977eca8d910a7dbb2c17d8291e21f6347b8f4`, SagaPOS `4338770705845f24ce18143f8c84f9fb562fec83`. Runner native memverifikasi backup terenkripsi, restore terpisah, rollback, dan monitor produksi. Skema tetap 15 migrasi di Customer Platform dan 37 di SagaPOS.

Validasi kandidat final mencakup 638 tes frontend, tiga ukuran layar, basis data PostgreSQL 18, serta alur QR kiosk, pesanan pending, konfirmasi kasir, pengiriman struk sekali, dan isolasi akun pada lingkungan uji. Kualifikasi POS Linux lulus dengan 285 tes berhasil, tiga dilewati, dan nol gagal. Domain produksi melayani aset yang cocok dengan paket rilis. Browser pada domain produksi membaca QR dari kamera simulasi, dan kredensial mesin POS membuka dan membatalkan sesi QR sintetis dengan pembatasan sesi yang benar. UAT kamera HP dan penyelesaian satu pesanan di perangkat fisik Kopi Saga masih terbuka. Status BUSINESS_READY keseluruhan menunggu bukti UAT.

## 2026-11-18 - Kartu dan Akun preview Saga Member

**CONFIRMED / DEMO_PUBLIC_VERIFIED.** Atas arahan Andreas, [preview Saga Member](https://saga-member-preview.pages.dev/) menempatkan Tunjukkan kode ke kasir dan Scan QR Kiosk sejajar di bawah kartu. Kode tampil besar dalam panel kasir. Kontrol warna dan balik kartu tetap tersedia. Akun menonjolkan Riwayat poin, Voucherku dan Pesanan saya, diikuti tautan Kartu member, Level & benefit dan Momen Studio. Animasi perpindahan kartu dan saldo mengikuti preferensi kurangi gerakan.

Rilis r10: [versi immutable](https://851aca3c.saga-member-preview.pages.dev/). Uji browser lokal dan publik pada 320/390/1440 px meliputi aksi kartu, scanner demo, akses akun, gerakan dan pemeriksaan aksesibilitas Akun. Data bersifat sintetis per browser. Rilis ini berlaku pada preview.

**PROPOSAL integrasi produksi:** port komponen ke PWA Saga Member dengan ringkasan, reward, aktivitas dan mekanisme buka kode kasir yang sudah ada. Check-in dan QR kiosk/struk memerlukan kontrak server serta uji akun nyata dan POS. Status member produksi diperiksa secara read-only.

## 2026-11-18 - Pesanan dan struk pada poin pembelian preview Saga Member

**CONFIRMED / DEMO_PUBLIC_VERIFIED / NOT_BUSINESS_READY.** Atas arahan Andreas, [preview Saga Member](https://saga-member-preview.pages.dev/) menghubungkan Beranda, Reward, Scan QR dan pesanan contoh. Home menampilkan voucher aktif/status pesanan, tombol kiosk sesuai koneksi, progres check-in dengan sisa hari, dan konten Studio yang lebih ringkas. Reward memiliki filter Bisa ditukar, detail produk/outlet/ketentuan, serta tanggal berlaku dan riwayat voucher. Scanner memiliki keadaan menyiapkan/memeriksa/tidak tersedia, mencoba membuka kamera bila browser melaporkan izin sudah diberikan, dan tetap menyediakan kode manual. Sisa waktu koneksi ditampilkan. Animasi kartu/kiosk, struk dan sobekan voucher menghormati reduced motion.

Catatan penambahan/pengurangan poin kini dapat dibuka. Untuk pembelian contoh, rincian memuat Es Kopi Saga x1, Saga Premium x2, harga/kuantitas, subtotal, diskon voucher, total, waktu WIB, sumber transaksi dan saldo sebelum/sesudah. Pesanan PENDING tidak menambah poin; konfirmasi transaksi pada tab kiosk mengubahnya menjadi PAID dan menambah 20 poin sekali. Voucher yang dipilih belum terpakai sebelum konfirmasi; saat transaksi selesai, voucher diperiksa ulang dan digunakan tanpa pemotongan poin kedua. Struk historis disimpan sebagai snapshot. Catatan lama tanpa item tetap ditampilkan jujur; check-in/bonus/reward menampilkan rincian sesuai sumber, tanpa pesanan fiktif.

**Batas fixture:** alokasi pembelian 20 poin/20 XP, harga, diskon voucher dan masa berlaku contoh 30 hari hanya data desain, bukan formula/kebijakan loyalty produksi baru. Aturan check-in tetap 1 poin per hari dan bonus 10 setelah 7 hari beruntun, total 17. Data tetap sintetis/terisolasi per browser melalui IndexedDB. Source Customer Platform yang diperiksa memiliki rujukan sumber transaksi pada ledger; item pesanan belum disertakan pada projection yang dibaca. Kontrak integrasi berikutnya memetakan join ledger/pesanan, item snapshot, alokasi otoritatif server, ownership, replay serta koreksi/refund; ini PROPOSAL integrasi, belum endpoint/deployment produksi baru. Member, Customer Platform, SagaPOS, pembayaran, saldo dan database produksi tidak berubah.

Validasi: 19 unit test; browser lokal/publik untuk pending/paid, voucher, status antartab, struk rinci, persistence, kompatibilitas operasi preview lama, delapan konfirmasi ulang menghasilkan satu hadiah, dan isolasi browser. Pemeriksaan artifact publik, viewport 320/390/1440 px, aksesibilitas otomatis area berubah, motion normal/reduced dan daily lulus tanpa page error pada skenario yang dijalankan. Hosted CI NOT_RUN. Kamera fisik iPhone/Android, pairing lintas perangkat dan pembelian pelanggan produksi belum diuji; integrasi POS nyata tetap OPEN. Tidak ada blocker untuk preview ini. Next: Andreas menilai alur dan memutuskan scope integrasi produksi berdasarkan kontrak produk yang berlaku.

Provenance: release `saga-member-design-20261118-r8`, deployment `79e1ea93-75ff-4fdd-b9c9-cd8b83ddbe9b`, artifact ZIP SHA-256 `f2c4217d8cde4390cf4bd5637559685a85fe066d86d929252a9315e20b52a9e3`. Direct Upload pada project Pages khusus preview; rollback r7 tersedia. Sinkronisasi knowledge diterbitkan terpisah pada main HEAD, diterima tanpa konflik. Pricing/positioning produk tidak berubah.


## 2026-11-18 - Ikon flat SVG pada preview Saga Member

**CONFIRMED / DEMO_PUBLIC_VERIFIED / NOT_BUSINESS_READY.** Sesuai arahan Andreas, aksen di samping nama, panah aksi, reset dan indikator perangkat pada [preview Saga Member](https://saga-member-preview.pages.dev/) kini memakai SVG tetap. Simbol UI tidak lagi bergantung pada bentuk emoji/font perangkat. Ikon menggunakan garis seragam dengan isian tipis satu warna; bunga pada kartu menjadi emblem geometris tanpa wajah. Instrument Serif dan palet coklat/hitam/ivory dipertahankan. Tidak menambah library atau aset ikon pihak ketiga.

Perubahan hanya pada app.js, index.html, styles.css dan manifest. Adapter data, QR, model poin dan kode animasi identik dengan r6. Uji browser lokal 320/390/1440 px memeriksa SVG, semantik dekoratif, hilangnya simbol pictographic dari teks UI, ukuran layar, aksesibilitas area berubah, serta alur kartu, check-in, reward, riwayat poin, persistence dan isolasi browser. Artifact immutable publik cocok byte-for-byte dengan manifest dan rollback r6 tetap tersedia. Data tetap sintetis per browser; tidak ada perubahan atau aktivasi Member, POS, saldo pelanggan dan Customer Platform produksi. Hosted CI NOT_RUN; penilaian langsung perangkat Apple belum dilakukan.

Provenance: release `saga-member-design-20261118-r7`, deployment `9af5aea7-5ec4-4222-bdbe-ab8278669341`, artifact ZIP SHA-256 `199f81177ccee48d2ff721eea3e9708a04e887a2ebbc8fa1a6c9dc90c4267f44`. Scope diterima tanpa konflik; pricing/positioning dan aturan loyalty tidak berubah. Next: Andreas memeriksa konsistensi ikon pada perangkatnya. Knowledge disinkronkan terpisah pada main HEAD.


## 2026-11-18 - Riwayat poin serta Home, Reward dan Akun preview Saga Member

**CONFIRMED / DEMO_PUBLIC_VERIFIED / NOT_BUSINESS_READY.** Atas persetujuan Andreas, [preview Saga Member](https://saga-member-preview.pages.dev/) kini menyediakan Riwayat poin dari saldo Home, saldo Reward, dan menu Akun. Filter Semua/Masuk/Keluar menampilkan sumber aktivitas, waktu WIB, jumlah perubahan, dan saldo setelahnya. Saldo awal 128 poin diberi label contoh, bukan transaksi. Penggunaan voucher dipisahkan ke Reward > Terpakai tanpa potongan poin kedua. Riwayat kosong tidak mengarang transaksi.

Home menampilkan check-in lebih ringkas dengan dialog aturan dan XP menuju level berikutnya. Dua tombol sepanjang kartu tetap dipertahankan. Reward menonjolkan Es Kopi Saga dan biaya 100 poin, menyediakan Tukar 100 poin saat cukup atau target reward saat belum cukup, serta mengutamakan Voucherku jika ada voucher aktif. Akun berubah dari penjelasan panjang menjadi identitas singkat dan menu. Rekomendasi lanjutan Home/Reward yang pada r5 masih usulan kini sudah diterapkan pada preview. Instrument Serif, Plus Jakarta Sans, palet coklat/hitam/ivory, serta animasi kartu, foto reward dan stempel tetap dipertahankan. Aturan check-in tetap 1 poin sehari ditambah bonus 10 setelah 7 hari berturut-turut, total 17; check-in tidak menambah XP.

Validasi: 14 unit test, browser motion normal/reduced, daily, dan pengujian artifact publik lulus. Riwayat, saldo, filter, akses Home/Reward/Akun, kompatibilitas operasi tersimpan sebelum r6, voucher aktif, isolasi browser dan check-in bersamaan diverifikasi. Viewport relevan 320/390/1440 px serta pemeriksaan aksesibilitas otomatis area berubah lulus; tidak ada page error atau request API backend pada uji preview. Data tetap sintetis per browser melalui IndexedDB. Ini tidak mengubah Member, Customer Platform, POS, saldo atau transaksi produksi. Kamera fisik dan pairing lintas perangkat belum divalidasi; hosted CI NOT_RUN. Tidak ada blocker tersisa untuk preview ini; berikutnya penilaian desain oleh Andreas dan scope integrasi produksi terpisah.

Provenance: release `saga-member-design-20261118-r6`, deployment `beabbf1a-4014-4b1a-aa94-15d1847cf602`, artifact ZIP SHA-256 `f36cac8bfcc699d81b824655f527fbd3474ae7cb510c849b682ddcbaa3a244ce`. Rilis memakai Direct Upload pada project Pages khusus preview. Rollback r5 tetap tersedia. Sinkronisasi knowledge diterbitkan terpisah pada main HEAD; diterima tanpa konflik, pricing/positioning tidak berubah.


## 2026-11-18 - Dua aksi kartu pada Home preview Saga Member

**CONFIRMED / DEMO_PUBLIC_VERIFIED / NOT_BUSINESS_READY.** Pada [preview Saga Member](https://saga-member-preview.pages.dev/), Lihat kartu dan Scan QR Kiosk kini menjadi dua tombol sejajar yang sama lebar, dari tepi kiri sampai tepi kanan kartu. Sebelumnya keduanya terlihat seperti tautan kecil. Scan memakai tombol gelap dan Lihat kartu memakai outline ivory/coklat; target sentuh minimal 48 px. Perubahan mengikuti umpan balik Andreas dan mempertahankan Instrument Serif, Plus Jakarta Sans, palet serta alur kartu/scanner yang ada.

Uji lokal dan publik membuktikan alignment/lebar tombol di 320/390/1440 px, fokus keyboard, tujuan kartu/scanner, serta hash artifact. Alur check-in, reward dan pairing antartab tetap lulus; data sintetis tiap browser terisolasi. Aturan poin/XP, adapter penyimpanan, Account dan konten Reward tidak diubah. Perbaikan lanjutan Home/Reward masih usulan untuk dibahas. Rilis ini hanya mengubah preview; Member, POS dan Customer Platform produksi tidak disentuh.

Provenance: release `saga-member-design-20261118-r5`, deployment `50d7568c-c4af-4061-aa5f-db63b17cd5e8`, artifact ZIP SHA-256 `0d25aab55e7c48d463fb3ae86defb56c6d324cc5c5c0f518dfe47a708152f291`. Tiga aset presentasi berubah; r4 tetap tersedia sebagai pemulihan. Hosted CI NOT_RUN untuk Direct Upload statis. Kamera fisik, pairing lintas perangkat dan UAT pelanggan tetap di luar bukti preview. Sinkronisasi knowledge terpisah pada main HEAD.

## 2026-11-18 - Preview redesign Saga Member di Cloudflare Pages

**CONFIRMED / DEMO_PUBLIC_VERIFIED / NOT_BUSINESS_READY.** Atas arahan Andreas, preview redesign Saga Member tersedia di [Cloudflare Pages](https://saga-member-preview.pages.dev/). Visual memakai Instrument Serif regular/italic bersama Plus Jakarta Sans, dengan coklat, hitam, dan ivory. Beranda, kartu interaktif, reward, level/aktivitas, Studio dan animasi photostrip dapat dieksplorasi.

Daily check-in pada preview memberi 1 poin per tanggal WIB; 7 hari berturut-turut mendapat bonus 10 poin, sehingga total satu rangkaian 17 poin. Hari terlewat mengulang rangkaian tanpa menghapus poin sebelumnya; check-in tidak menambah XP. Ini aturan yang dikonfirmasi untuk eksplorasi, belum aktivasi program loyalty produksi. Simulasi QR kiosk memakai tab dalam browser yang sama; bukan integrasi mesin POS fisik.

Data sintetis tersimpan terpisah per browser melalui IndexedDB, tanpa login, kredensial pelanggan, API produksi, atau database shared. Reset/penghapusan data browser menghapus percobaan. Live artifact cocok dengan manifest; check-in/reload, klaim/penggunaan/riwayat, sinkronisasi antartab, isolasi pengunjung dan check-in bersamaan lulus tanpa error JavaScript atau request API ke backend. Tiga belas unit test lulus. Kamera fisik, pairing lintas perangkat dan UAT akun pelanggan belum dibuktikan. Rilis ini tidak mengubah aplikasi Member, Customer Platform, POS, saldo, atau transaksi produksi.

Provenance: release `saga-member-design-20261118-r4`, deployment `2a48bccf-d69f-4c3f-8686-7401df7f9e12`, artifact ZIP SHA-256 `2e450559837c4ac3144548d044dd74e81c46a7f1da3b403fa0749e442253c935`. Direct Upload pada proyek Pages khusus preview; tidak ada predecessor pada rilis pertama. Hosted CI NOT_RUN; validasi lokal dan publik dicatat terpisah dari kesiapan operasional. Next: Andreas menilai desain/flow sebelum integrasi produksi. Sinkronisasi knowledge diterbitkan terpisah pada main HEAD.

## 2026-11-18 - Saga Member tetap masuk setelah browser ditutup

**CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED.** Sesuai permintaan Andreas, sesi pelanggan Google dan OTP yang sebelumnya berakhir setelah satu jam kini disimpan melalui cookie persisten HttpOnly/Secure selama 90 hari sejak penggunaan terautentikasi terakhir. Membuka ulang browser atau PWA tidak memerlukan login selama cookie dan sesi masih valid. Logout tetap menghapus cookie dan mencabut sesi; pencabutan sesi dari server tetap berlaku. Sesi lama yang masih valid diperpanjang saat digunakan; sesi yang sudah kedaluwarsa memerlukan login sekali lagi. Kebijakan Owner tetap 60 menit. Penghapusan data browser atau mode privat dapat mengharuskan login kembali.

Backend [288062e0](https://github.com/notyourgas/saga-customer-platform/commit/288062e08052bffd5ea37cc3bfc81a293f0c9503), runner [341262c0](https://github.com/notyourgas/saga-customer-platform/commit/341262c034f1b15565a3d32e817e6442ee4e2c81), keduanya sudah dipush. Release aktif `20261118T062353Z-288062e-r0u`, artifact SHA-256 `6b92958aac383792e73fde26fe3907f200ce30c602e2c7559fc48461835d2a45`. Frontend tetap `1efb1968860cd4a34f158aff2359b86dc6411499` dan contracts tetap `3279a02b6d06d3532190488f6abbcc59c312d120`. Penyembunyian voucher terpakai dan mapping 24 minuman tetap dipertahankan. Tidak ada migrasi schema, perubahan provider, pembayaran, stok, atau aktivasi produk tetangga. Cookie digunakan oleh alur bootstrap Member yang sudah ada; token tidak disimpan dalam cache aplikasi atau localStorage.

Validasi: static check dan 379 tes backend pada 83 berkas PASS; 156 tes Python dan 22 tes Node runner PASS. Browser Chrome disposable membuktikan tutup-buka penuh, autentikasi setelah simulasi dua hari dengan sessionStorage kosong, serta logout. Native PostgreSQL 18 membuktikan persistence setelah restart, pembacaan oleh versi sebelumnya, logout/revocation dan backup/restore dengan schema tetap 15→15. Fresh effective Owner proof, backup production terenkripsi/disposable restore, switch→rollback→switch, active backup dan monitor customer/member/public PASS. Dua file backend berubah serta dua aset utama Member production cocok byte-for-byte dengan commit. Hosted CI NOT_RUN; uji pelanggan memakai fixture terisolasi, bukan login Google/OTP pelanggan nyata atau uji perangkat iPhone. BUSINESS_READY seluruh produk tidak disimpulkan. Next: verifikasi penggunaan biasa pada perangkat pelanggan; tidak ada blocker tersisa pada rilis sesi persisten ini. Sinkronisasi knowledge diterima pada main HEAD secara terpisah dari source aplikasi.

## 2026-11-07 — Voucher terpakai disembunyikan dari tampilan Member

`CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Sesuai permintaan Andreas, voucher berstatus authoritative `REDEEMED` disaring dari daftar Member, termasuk hadiah minuman, foto, ulang tahun dan voucher nominal. Voucher aktif dan status belum terpakai lain tetap mengikuti data Platform. Tab Milik saya menampilkan empty state ketika seluruh voucher sudah dipakai; loading/error memakai penyaringan yang sama. Perubahan hanya presentasi dan tidak menghapus claim, expiry atau histori penukaran di backend.

Frontend [Saga Member `1efb1968`](https://github.com/notyourgas/saga-member/commit/1efb1968860cd4a34f158aff2359b86dc6411499), runner [Customer Platform `a1c58799`](https://github.com/notyourgas/saga-customer-platform/commit/a1c5879961768f5d9310b27ee102c94912129463), kedua branch sudah dipush. Release aktif `20261107T054032Z-c423884-r0u`, artifact SHA-256 `c87d7c7287d665535d8e3a332489f61ef74e83d750d1bac74bcf0330049fa276`; backend aplikasi tetap `c4238845274e867d17e852f9012c67369c451861` dan contracts tetap `3279a02b6d06d3532190488f6abbcc59c312d120`. Mapping 24 minuman dari koreksi 2 November tetap utuh. Tidak ada perubahan pembayaran, stok, claim atau aktivasi produk tetangga.

Validasi: static/accessibility contract dan 638 unit tests PASS; enam browser cases lokal serta enam cases memakai aset production pada lebar 390/1280 untuk mixed/spent-only/stale projections PASS. Kedua aset berubah cocok byte-for-byte dengan source. Runner 155 Python/21 Node tests, native PostgreSQL 18 backup/restore, schema tetap 15→15, write compatibility, restart persistence, fresh effective Owner proof, production encrypted backup/restore, switch→rollback→switch, active backup dan customer/member/public monitor PASS. Pengaman transport Nginx tetap dipertahankan. Hosted CI tidak dijalankan; browser memakai proyeksi sintetis untuk menguji presentasi, bukan login/transaksi Member nyata atau BUSINESS_READY seluruh produk. Tidak ada blocker tersisa pada penyembunyian voucher terpakai; tampilan memakai status terbaru saat data Member dimuat/diperbarui.

## 2026-11-02 — Voucher minuman Member: Salted Caramel dan katalog standar

`CONFIRMED / PRODUCTION_ACTIVATED` untuk koreksi konfigurasi dan mapping voucher, bukan rilis artifact aplikasi baru. Voucher hadiah pendaftaran masih memakai daftar 18 minuman awal sehingga Salted Caramel Latte dan lima menu standar baru ditolak meskipun claim masih berlaku. Mapping kini mencakup 24 minuman: tambahan Butterscotch Latte, Caramel Latte, Salted Caramel Latte, Strawberry Tea, Vanilla Latte dan Yuzu Tea. Kebijakan DEC-227 tetap satu harga dasar minuman; add-on berbayar, expiry dan status redeemed tetap dipertahankan. Makanan, minuman premium dan voucher Studio tidak diperluas.

Sumber koreksi: [Customer Platform `ccba12e5`](https://github.com/notyourgas/saga-customer-platform/commit/ccba12e5c4aea740b81aba9ef3e054be8208fe13), branch `codex/member-standard-voucher-catalog-20261102`, sudah dipush. Backend aplikasi tetap `c4238845274e867d17e852f9012c67369c451861`, frontend tetap `38101d42fabd51745dc9a65aac7c971a0882c193`, release tetap `20261023T051613Z-c423884-r0u`; artifact POS tidak berubah. Koreksi memakai R0 locks, fresh effective Owner proof, native snapshot repository/CAS, validasi seluruh snapshot, config digest dan inverse recovery terfokus.

Validasi: tiga tes regresi PASS (scope, retry/recovery, satu harga dasar/add-on, expired/redeemed/outlet negatif), native detached snapshot restore dan inverse PASS; seluruh voucher minuman belum terpakai lolos Salted Caramel serta lima tambahan, sedangkan cheesecake dan Matcha Premium tetap ditolak. Endpoint voucher authoritative yang dipakai kasir mengonfirmasi diskon Salted Caramel Rp18.000. Setelah koreksi, runtime mencatat penukaran Salted Caramel committed; pengujian agent sendiri tidak menukar voucher atau membuat pembayaran/penjualan/stok. Customer/member/public health dan encrypted backup/disposable restore sebelum serta sesudah koreksi PASS. Hosted CI tidak dijalankan; ini bukan BUSINESS_READY seluruh produk. Tidak ada blocker tersisa pada penolakan Salted Caramel; menu baru berikutnya tetap memerlukan admission katalog voucher yang eksplisit.

## 2026-10-31 - DOKU Virtual Account aktif pada gateway pusat

CONFIRMED / PRODUCTION_ACTIVATED untuk provider DOKU VA. PAID_ACCEPTANCE_OPEN dan SETTLEMENT_ACCEPTANCE_OPEN; BUSINESS_READY tidak diklaim.

Gateway pusat Platform dan SagaBook telah beralih dari TokoPay ke DOKU Checkout production, dengan credential terenkripsi tersinkron. Source/runtime tetap SagaBook [22c7266](https://github.com/notyourgas/sagabook/commit/22c72666dad83cc0da4b1a820ca3883dc7aaadca) dan Platform [6677c66](https://github.com/notyourgas/sagabook/commit/6677c66b8783a3b6a55b97686293b2b54e5cf2d3); aktivasi ini mengubah konfigurasi, bukan merilis source baru. Credential TokoPay lama dipertahankan tanpa perubahan untuk callback/inquiry transaksi asal dan modul operational yang tetap memakai TokoPay. Order tidak pasti tidak dibuat ulang.

Allowlist production kedua runtime membatasi checkout ke 11 VA: BNI, BRI, BSI, CIMB, Permata, Danamon, BTN, BNC, BSS, Sinarmas dan DOKU. Daftar layanan merchant menunjukkan QRIS masih UPDATING; QRIS tidak dimasukkan ke allowlist. BCA, Mandiri dan BJB belum dikonfirmasi aktif. Maybank aktif pada layanan VA SNAP tetapi belum tercantum pada daftar DOKU Checkout yang diperiksa, sehingga belum dimasukkan. Nilai metode dicocokkan dengan [dokumentasi DOKU Checkout](https://developers.doku.com/accept-payments/doku-checkout/configuration/supported-payment-methods).

Andreas mengonfirmasi bahwa DOKU telah menyetujui penggunaan merchant untuk menerima dana booking studio mitra/pelanggan SagaBook. Satu checkout uji tanpa pembayaran berhasil dibuat melalui adapter yang sudah dirilis: HTTP 200 dan URL valid, lalu satu inquiry HTTP 200/PENDING. Uji ini tidak membuat booking pelanggan atau pembayaran, dan tidak membuktikan setiap bank, callback paid, lisensi setelah paid, atau settlement nyata. Label kelengkapan credential pada UI tetap dibedakan dari provider acceptance.

Readback production menunjukkan DOKU configured dan credential aligned di kedua runtime; health kedua aplikasi 200 dan layanan terkait active. Proyeksi publik profil gateway pusat mengikuti DOKU. Pilihan Owner yang menonaktifkan metode otomatis tidak diubah. Tidak ada perubahan harga/surcharge, refund atau payout. Otomatisasi payout DOKU tidak diaktifkan; fee/net/dana tersedia tetap memerlukan statement terpercaya.

Pemulihan harus mempertahankan kode handler DOKU/TokoPay saat menghentikan order DOKU baru. Sesudah terdapat order DOKU, jangan otomatis rollback ke kode lama yang kehilangan handler, mengalihkan order tidak pasti ke provider lain, atau restore database. Transfer manual mengikuti konfigurasi Owner yang sudah diverifikasi; TokoPay tidak dianggap kembali sehat hanya karena credential historis tersedia.

## 2026-10-24 - Pemulihan layar kosong sebelum login Saga Member

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED untuk konfigurasi ingress Member, berdasarkan laporan Andreas dan pemeriksaan runtime 24 Oktober. Pengiriman JavaScript terpotong pada koneksi terbatas sehingga hanya header terlihat. Pengaturan proxy khusus Member dikoreksi dengan backup konfigurasi, shared release lock, validasi Nginx dan graceful reload.

Uji TCP terbatas sebelum perbaikan menerima 192.512 dari 272.675 byte dan gagal; sesudahnya menerima seluruh 272.675 byte dengan hash sesuai source. Kompresi aset statis juga diaktifkan: 15 aset cocok dengan source setelah dekompresi, dengan transfer 232.193 dari 770.040 byte. Halaman login publik tampil tanpa error JavaScript; endpoint anonim tetap 401, layanan sehat, PID aplikasi dan state runner tetap, serta tidak ada error transport Member baru pada pemeriksaan sesudah perbaikan.

Source operasional [657faf779667be1903fc7b85e3d10677aa12cb3a](https://github.com/notyourgas/saga-customer-platform/commit/657faf779667be1903fc7b85e3d10677aa12cb3a) memuat runbook dan regresi preservasi konfigurasi; empat tes Nginx relevan PASS. Ini bukan binary runner atau release aplikasi baru: runtime tetap frontend `38101d42fabd51745dc9a65aac7c971a0882c193`, backend `c4238845274e867d17e852f9012c67369c451861`, release `20261023T051613Z-c423884-r0u`. Tidak ada migrasi, perubahan akun/provider, atau transaksi. Refresh pertama pelapor masih tampak kosong; log menunjukkan pemuatan panjang sehingga kompresi ditambahkan. Konfirmasi ulang pada Safari iPhone setelah kompresi masih OPEN; login Google/OTP nyata dan BUSINESS_READY tidak disimpulkan. Hosted CI NOT_RUN untuk perbaikan ini.

## 2026-10-23 - Login Saga Member aktif di production

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED, berdasarkan otorisasi deploy Andreas dan terminal runner serta verifikasi publik pada 23 Oktober. Status ini menggantikan belum-deploy pada checkpoint login lokal di bawah.

Frontend [38101d42fabd51745dc9a65aac7c971a0882c193](https://github.com/notyourgas/saga-member/commit/38101d42fabd51745dc9a65aac7c971a0882c193) aktif pada release `20261023T051613Z-c423884-r0u`. Backend tetap `c4238845274e867d17e852f9012c67369c451861`; contracts tetap `3279a02b6d06d3532190488f6abbcc59c312d120`. Login memakai logo Google resmi, judul/ilustrasi lebih ringkas, pilihan email yang rapi dan disclosure “Akun & privasi”. Fokus awal tetap pada judul ketika Google tersedia. Konfigurasi provider dan fitur tetap; tidak ada perubahan data atau migrasi.

Runner [ec4fa263e9f3861e0c11fa97993158c262be4c2c](https://github.com/notyourgas/saga-customer-platform/commit/ec4fa263e9f3861e0c11fa97993158c262be4c2c) mengikat artifact SHA-256 `52ab69297833add901413d537dde72d379b53d82196dc12a24638718f584152a`. Owner efektif, native PostgreSQL 18 recovery dua artifact dengan 15 migrasi tetap, backup terenkripsi/disposable restore produksi, switch, rollback, pemasangan ulang dan monitor PASS. Rollback terverifikasi ke `20261021T092428Z-c423884-r0u`. Maintenance switch final sekitar 2 detik. Frontend 637 unit test dan 16 kasus UI lokal PASS; runner 158 tes Python dan 20 tes Node PASS.

Empat aset HTTPS cocok persis dengan source, service worker terikat release baru, dan halaman publik mobile 320/390px serta desktop 1440px menampilkan logo dan kedua tombol masuk tanpa horizontal overflow. Disclosure dapat dibuka/ditutup. Verifikasi ini bukan login Google/OTP akun nyata; authenticated Member UAT belum dijalankan untuk rilis ini dan BUSINESS_READY tidak disimpulkan. Hosted CI NOT_RUN; gate lokal/native digunakan. Tidak ada deploy produk tetangga atau aktivasi provider/transaksi baru.

## 2026-10-23 - Login Saga Member lebih ringkas; tervalidasi lokal

CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED, berdasarkan permintaan Andreas untuk merapikan login, mengurangi teks dan menambahkan logo Google.

Judul dan ilustrasi lebih ringkas; Google tampil pertama saat aktif, memakai logo resmi yang di-host bersama aplikasi dan tombol putih. Form kode email tetap mengikuti flag runtime. Penjelasan akun dan privasi tersedia melalui “Akun & privasi”. Fokus awal tidak membuka keyboard email saat Google tersedia; state busy/error dan pembesaran teks tetap didukung. Provider, backend, pencatatan consent dan data tidak diubah.

Source [38101d42fabd51745dc9a65aac7c971a0882c193](https://github.com/notyourgas/saga-member/commit/38101d42fabd51745dc9a65aac7c971a0882c193), branch `codex/member-login-ui-20261023`. Static check PASS, unit 637/637 PASS, serta 16 kasus browser pada lebar 320/375/390/430/1440px dan teks 100%/200% PASS: logo, aksesibilitas, overflow, provider gates dan viewport pendek. Ini bukti UI/fixture; autentikasi Google/email produksi belum divalidasi untuk kandidat.

Production tidak berubah: pemeriksaan read-only 23 Oktober masih menunjukkan frontend `eb96eb0327e3d77808ece2d77ae48d0e7739b631`, release `20261021T092428Z-c423884-r0u`. Deployment kandidat dan authenticated UAT masih OPEN; milestone ini tidak mengubah BUSINESS_READY. [Catatan source](https://github.com/notyourgas/saga-member/blob/38101d42fabd51745dc9a65aac7c971a0882c193/docs/login-ui-20261023.md).

## 2026-10-21 - Saga Member Reward tidak lagi freeze saat dibuka

CONFIRMED berdasarkan instruksi deploy Andreas dan pemeriksaan runtime serta
browser terautentikasi pada 21 Oktober 2026. Frontend
`eb96eb0327e3d77808ece2d77ae48d0e7739b631` aktif pada release
`20261021T092428Z-c423884-r0u`; backend tetap
`c4238845274e867d17e852f9012c67369c451861`. Daftar Reward yang belum tersedia
kini diinisialisasi sebelum render. Promo, Penawaran, Milik saya, pembaruan
katalog dan buka ulang setelah reload berhasil tanpa error baru. Status
PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED untuk perbaikan ini; bukti tersebut
tidak menetapkan BUSINESS_READY seluruh produk.

## 2026-10-19 - SagaPOS harga normal tanpa promo trial dan batas canary

CONFIRMED source **690f56a170e6d9c17435026bc289ff9bfa372f68** aktif pada release
**20261019110853-690f56a**, menggantikan **20261018111126-3a7ecda**.
Pembayaran operasional SagaOPS memakai mode PRODUCTION tanpa window, kuota dan
batas nominal canary; readiness mengembalikan limits=null. Harga normal dan
penghapusan TRIAL99 otomatis ditangani source POS **edce5a6c874e7d83676537dbb40ab4a99ec608ff**.
Autentikasi produk, signature callback, validasi nominal, idempotensi, pembatas
laju dan kill switch tetap. Ini tidak mengaktifkan payment flow produk lain.

Native runner exit0; manifest, backup terenkripsi/offsite/restore terikat
kandidat, service dan boundary PASS. Schema, dependency dan aset tidak berubah.
CI MySQL Platform serta test-and-visual PASS; agregat gagal hanya SagaAI
terisolasi di luar runtime yang dirilis. Signed readiness dan quote kasir normal
PASS tanpa transaksi provider nyata. Penutupan recovery lokal COYABAG sebelumnya
tetap mengikuti entri historisnya, bukan dinyatakan selesai oleh milestone ini.
Real-payment/settlement UAT mode baru OPEN; NOT_BUSINESS_READY.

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

## 2026-10-16 - Pemulihan TLS layanan akun pusat

`CONFIRMED / PRODUCTION_DEPLOYED`: sertifikat akun pusat diperbarui dan jalur
renewal diperbaiki, memulihkan koneksi autentikasi SagaView. Perubahan infra
99c33e3c pushed; source runtime aplikasi, database dan provider tidak diubah.
[Batas validasi](../../docs/releases/sagaview-login-tls-recovery-20261016.md).

## 2026-10-14 - Sinkronisasi source dan pemetaan repo

`CONFIRMED / SOURCE_SYNC_VERIFIED`; scope hanya backup source, ref dan dokumentasi.

| Surface | Repository/ref kanonik | Exact source | Status |
|---|---|---|---|
| operator-onboarding | [Source](https://github.com/notyourgas/sagabook/tree/source/current-platform) | `d1a1a3bb482fb48514ceaeae0fee2b0ffe13da20` | `SOURCE_PUSHED` |
| member-frontend | [Source](https://github.com/notyourgas/saga-member/tree/source/current) | `5291abaacde225c570ce89217781dcd49bb530e9` | `SOURCE_PUSHED` |
| customer-platform | [Source](https://github.com/notyourgas/saga-customer-platform/tree/source/current) | `162ee83d1ee1a29c37443dbaccad52f16ce635e4` | `SOURCE_PUSHED` |

Catatan release 14 Oktober dalam SagaOPS mencatat Platform runtime `c794ed6b1fd5a5803c3c68496c8964660d4f89ac`, POS runtime `95a6eda74593b731361a5c65c70f829276f33180`, provisioning native dan akses Owner demo yang terverifikasi. Ini menyelaraskan dokumen lintas produk dengan [observasi release](../sagaops/PRODUCT.md); bukan pemeriksaan runtime baru. Frontend Member `5291aba` dan Customer Platform `162ee83` kini mempunyai branch remote yang memuat source; sebelumnya catatan source lokal tidak membuktikan push. Full module/workday/employee/device/provider acceptance tetap terbuka.

Source/ref diverifikasi melalui Git remote pada 14 Oktober. Tidak ada deployment, migration, perubahan data/provider atau UAT runtime baru. Lihat [registry source](../../docs/SOURCE_REGISTRY.md) dan [ringkasan sinkronisasi](../../docs/SOURCE_SYNC_20261014.md). Pricing, positioning dan batas BUSINESS_READY tidak diubah.

## 2026-10-11 - SagaPOS Owner server printer preparation released; physical gates remain open

**CONFIRMED / SOURCE_PUSHED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / AUTHENTICATED_OWNER_SCOPED_UAT_PASS**: application **fa86a24d102f1766d30d5d48bbd493dca20b8c7e** is active/ready on schema37, reporting POSTGRES with worker READY and compatible operational rollback. This supersedes the prior03e35d8 active-runtime snapshot. Owner at **Kasir > Menu kasir > Pengaturan nota** can inspect and record server preparation for the current outlet/browser: USB/Bluetooth,58/80mm, model, Windows queue preference and footer. Optimistic revisions reject stale saves; existing device/audit tables persist preparation atomically. No new migration or dependency. Server preparation does not silently change manual local profiles. Browser reference is not an authenticated PC/driver/queue binding; all responses keep hardware dispatch OFF and physicalCommissioned/terminalAuthenticated false. The identified XH-80UL is USB/LAN; generic Bluetooth settings are not proof of Bluetooth hardware support.

**CONFIRMED qualification/release**:10 focused cases without skips pass on disposable native PostgreSQL18.6/schema37 and installed Chromium153, desktop1486/mobile390;947-module static and TypeScript checks pass. Scope includes restart persistence, race/stale revision, outlet/terminal separation, Owner/non-Owner boundaries, strict validation, origin/CSRF, atomic fault rollback, browser stale revision/storage failure, scoped accessibility/overflow and independent local profile settings. Existing original/copy snapshots and financial/order/payment/fulfillment/cash-session facts remain unchanged by preparation. Official artifact170,383,360bytes SHA25675137cd96cff0f9f652192634617c3fa0b433f9b9f4321e70651995c2de7bee7, admission/staging, encrypted disposable restore, current/candidate/compatible recovery rehearsal and exact full-artifact/three encrypted recovery-piece offhost hashes pass. Managed independent offsite remains UNVERIFIED.

**CONFIRMED live software scope**: fresh effective Owner and source-matched assets pass; server GET returns unconfigured/OFF/uncommissioned, extra scope query422, missing CSRF403 and forged commissioning body422. Actual cashier-origin desktop/mobile pass read-only server controls, local USB80/Bluetooth58 persistence, synthetic manual TEST80/58 with browser print stubbed, queue read-only and scoped serious-critical accessibility/overflow/page-error findings0. No production device/preparation/queue/order/payment writes were created. Own test sessions logged out and shared vault session preserved. Qualification fixture/static timeout failures, transient release lock contention and private live verifier failures remain retained. PowerShell WebSession carried a previous request header into a no-CSRF probe; verifier now clears headers per request and original403 assertion passes. Application activated once, without relaxing gates/assertions or resetting the original shared time balance; limited correction operations used existing explicit continuation authorization.

**NEEDS CONFIRMATION / full acceptance OPEN**: unit remains unavailable. B09 server preparation/manual TEST software is delivered; trusted PC/Windows queue provisioning, constrained bridge signing/dispatch and bridge TEST remain NOT_IMPLEMENTED pending one real transport bench. B10 physical24 original cases and100 dummy receipts, cutter/sensor/disconnect/UNKNOWN recovery are NOT_RUN. B11 application release is complete; one-PC/outlet/unit hardware canary remains OPEN. B12 SOP/opening/failure/closing/canary checklist is delivered; operator training/sign-off, peak shift and product pilot **10days AND>=200orders** remain OPEN. Close matching vendor-supported driver trust/Windows11/self-test/test-page/reboot, real paper calibration, one bridge bench and constrained commissioning adapter, then physical qualification, canary and pilot. UNKNOWN never auto-retries after possible send and is not PRINTED solely from print promise/spool status. Original physical24 worksheet remains unchanged NOT_RUN_HARDWARE_UNAVAILABLE. Full suite DEFERRED_NOT_PASS; hosted CI NOT_RUN; restricted-role/operator/device acceptance and independent managed offsite remain residual; all49/BUSINESS_READY=false.

Reason/source: Andreas requested all remaining batch9-12 steps and a closure strategy while hardware cannot be connected. Production changed only by qualified code activation; hardware/provider/pricing/trial/other products not activated. Knowledge delivery **partially accepted** for software milestone with physical gates open. Source branch codex/sagapos-redesign-continuation-20261007; source documentation **ff166d480361a87c011b50ed69455518c08d7b3c**. Affected PRODUCT/DOSSIER/product and portfolio/root CHANGELOG/MASTER/GAPS/SYNC_STATUS; separate knowledge main HEAD. [Immutable batch9-12 execution and next gates](https://github.com/notyourgas/sagaops/blob/ff166d480361a87c011b50ed69455518c08d7b3c/docs/sagapos-v2/PRINTER_B09_B12_EXECUTION_20261011.md), [updated commissioning SOP](https://github.com/notyourgas/sagaops/blob/ff166d480361a87c011b50ed69455518c08d7b3c/docs/sagapos-v2/PRINTER_COMMISSIONING_RUNBOOK_20261011.md). No private evidence paths, tenant/device identities, receipt facts or credentials are published.

## 2026-10-11 - SagaPOS manual TEST receipt print deployed; physical commissioning pending

**CONFIRMED / accepted software milestone / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / AUTHENTICATED_OWNER_SCOPED_UAT_PASS**: application **03e35d8db04bb4143028a8b7d3df5b56cd01b251** is active and ready, superseding the prior95ab58b printer runtime snapshot. Owner can use **Kasir > Menu kasir > Pengaturan nota > Cetak contoh TEST**. It prints a synthetic TEST/Bukan transaksi sample using the current58/80mm draft and escaped outlet/footer, without saving the draft or creating an order, payment, receipt lookup or durable queue job. Browser/Windows dialog selects the printer manually. Requested dialog is not physical print confirmation. USB/Bluetooth profiles select layout; the identified XH-80UL is USB/LAN and is not qualified as Bluetooth hardware.

**CONFIRMED validation/release scope**: five affected cases passed without skips: three profile/validation/storage cases and two browser journeys covering manual TEST plus original/archive/refund/failure/session regression. Desktop1486/mobile390 cover USB80/Bluetooth58, synthetic labels, escaping/control rejection, print-media72/50mm/no overflow, nested-click guard, print failure, draft/no storage write and zero business writes. Official artifact170,352,640bytes SHA256 e9941fe7e85c22db878a9393eea369128e01892afa0aabc92360565ad4686231, encrypted disposable restore, current/candidate/operational schema37 rollback rehearsal and offhost full-artifact/three encrypted recovery-piece hashes passed. Fresh recovery age/resource/assertion guards remain. No new dependency, migration or provider activation. Existing durable frozen snapshots and queue hardware guard remain.

**CONFIRMED live scope**: fresh effective Owner, four source-matched assets, receipt/queue access boundaries and hardware-dispatch503/CSRF403 passed; actual cashier-origin desktop/mobile passed TEST80/58 with browser print stubbed, profile persistence, queue read-only and zero scoped serious-critical accessibility/overflow/page-error/business-write findings. Own test sessions logged out. An initial private verifier encoded the expected middle-dot text incorrectly; failures were retained and UTF-8/equivalent JS escapes corrected the verifier. Original assertions then passed, without changing the application or repeating activation. This is technical Owner software UAT, not physical/operator acceptance.

**NEEDS CONFIRMATION / remaining closure**: unit is still unavailable. B09 manual TEST preparation is delivered; server commissioning, exact Windows queue binding, trusted bridge/transport/signing, paper/cover/cutter/disconnect/UNKNOWN recovery and physical24-case/endurance100/canary/operator sign-off remain OPEN. Hardware dispatch stays **OFF**. The original24-case worksheet remains NOT_RUN_HARDWARE_UNAVAILABLE. Close vendor-supported driver trust/Windows11/self-test/test-page/reboot, calibrate real TEST paper, bench one transport, implement the constrained commissioning adapter, then physical acceptance/canary and separate product pilot. Full suite **DEFERRED_NOT_PASS**, hosted CI **NOT_RUN**, independent managed offsite **UNVERIFIED**, all49/**BUSINESS_READY=false**. Generic settings, print promise, spool status and screenshots do not close paper acceptance.

Reason/source: Andreas requested remaining authorized stages while the printer cannot be connected. Production changed to03e35d8 once; physical dispatch, pricing/trial and other products were not activated. Source branch codex/sagapos-redesign-continuation-20261007; separate source documentation **ab71369297382febef6551a4d6819b93dc8a1e57**. No budget reset or additional seconds; one scoped read-only correction slot used the existing explicit continuation permission. Knowledge sync **partially accepted** for software delivery with physical gates open; separate main HEAD. Affected PRODUCT/DOSSIER/product and portfolio/root CHANGELOG/MASTER/GAPS/SYNC_STATUS. [Immutable TEST release checkpoint and closure strategy](https://github.com/notyourgas/sagaops/blob/ab71369297382febef6551a4d6819b93dc8a1e57/docs/sagapos-v2/PRINTER_B09_TEST_EXECUTION_20261011.md), [updated commissioning SOP](https://github.com/notyourgas/sagaops/blob/ab71369297382febef6551a4d6819b93dc8a1e57/docs/sagapos-v2/PRINTER_COMMISSIONING_RUNBOOK_20261011.md).

## 2026-10-07 01:02 WIB — Retry approval dan restore MySQL Platform terverifikasi

`CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`.
Source `14d59da446270d1ebfba63c1389157cc2743a5b7` pushed: event SagaPOS tanpa adapter kini tercatat sebagai retry, tidak jatuh ke produk lain. Runner native pilot gratis hanya membackup/migrasikan Platform. 52 tes/575 assertions dan restore MySQL kandidat PASS. Belum production-activated karena authenticated Owner gate belum lulus.
Sumber: source pushed, regresi terfokus, native restore dan verifikasi live.

## 2026-10-07 00:38 WIB — Kapasitas pulih; kandidat tersimpan dan recovery Linux PASS

`CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`.
Andreas mengizinkan arsip log sistem lama dan pembatasan retensi (DEC-238).
Arsip terenkripsi dan pemulihan streaming/checksum serta salinan off-host PASS;
746.2 MiB log lama dilepas, retensi maksimal 256 MiB/7 hari. Database,
audit transaksi, backup dan release tetap utuh; aplikasi produksi tidak restart.
Before proyeksi staging 85% BLOCKED → after 84% PASS tanpa melemahkan batas.

Source SagaPOS terbaru `3d3543e17cfd5919f52bee09e172898dc3646084`;
Platform tetap `c18134c2a9baeaf936af8ffb2f327e45c144f822`, keduanya pushed.
Perbaikan runner menolak checksum schema kosong; tes Windows/Linux, static,
type dan shell PASS. Artefak immutable/stage/off-host checksum PASS.
Linux restore PG18 → schema apply/replay → boot kandidat → rollback-current
boot → boot ulang PASS, order tidak berubah. Backup DB/kunci/media terenkripsi
dan restore disposable PASS; salinan off-host checksum PASS.
Credential pusat pada rehearsal tetap sintetis disposable, bukan integrasi live.
Receipt sebelumnya untuk kandidat `191f2c2` ditolak karena checksum schema kosong,
meski runner lama mencetak PASS. Bukti boot bukan izin untuk mengabaikan receipt.

Produksi observasi 00:37 WIB tetap SagaPOS
`452f05525bda7b290c38a20a5aa854b8f9867af9`, rollback
`03b4c343903ba22ea9c1978f17d3ed6de063512c`; Platform
`aeb17ba9316252a6b2de0357cdcad6f7bd184589`. Health/services PASS;
Gateway existing tidak berubah. SaaS belum diaktifkan; `BUSINESS_READY=false`.
Sisa: MySQL-target/runner khusus Platform; adapter/credential pusat terlindungi;
dukungan activator SagaPOS untuk receipt/schema/flag SaaS dan rollback config;
kemudian fresh authenticated UAT. Ini pekerjaan executor, bukan approval ulang.
CI_NOT_RUN mengikuti SKIP_GITHUB. Entri kapasitas BLOCKED di bawah HISTORICAL.
Sumber: keputusan Andreas, source pushed, arsip/checksum dan runner VPS aktual.


## 2026-10-07 — SagaPOS pilot gratis/manual: native PASS, rilis tertahan kapasitas

`CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`.
Keputusan Andreas (DEC-237): pilot gratis dengan approval manual Owner SagaDev,
tanpa tagihan otomatis atau masa trial/expiry buatan. Keputusan pricing yang
sebelumnya NEEDS CONFIRMATION ditutup untuk pilot ini, bukan paket komersial lain.

Source SagaPOS `191f2c25044ade84f88c7e35b4d6aaadb7127f08`; paired Platform
`c18134c2a9baeaf936af8ffb2f327e45c144f822`, keduanya pushed.
Before native gate FAIL → after native PostgreSQL runtime scoped tenant,
staf, cash/KDS/closing, suspend/access-check dan atomic additive schema replay
teruji. 20 regresi aplikasi + 3 native/staf PASS, tanpa skip; Platform 41 tes/
519 assertions PASS pada SQLite. Static/typecheck PASS; browser 390/768/1440
tanpa overflow/page error, axe violations 0. Bukan full suite semua produk.

Immutable Linux artifact PASS, SHA256
`972fa6542f34b3f0983a5f45664c88403f8cf8d56e4177f70ab725e1d22601b5`;
Copy artifact off-host sudah checksum-verified PASS; bukan backup DB produksi.
Gate sebelum staging BLOCKED: artifact 169789440 bytes, reserve 406687744
bytes; proyeksi disk 85%, batas runner <85%. Tidak mengubah threshold,
menghapus data/release/backup atau mengaktifkan kandidat.

Produksi observasi 7 Oktober 00:19 WIB: SagaPOS active
`452f05525bda7b290c38a20a5aa854b8f9867af9`, rollback
`03b4c343903ba22ea9c1978f17d3ed6de063512c`; Platform active
`aeb17ba9316252a6b2de0357cdcad6f7bd184589`. Owner read-only smoke dan 12
surface probes PASS; Gateway existing tetap GATEWAY; QRIS merchant belum
tersimpan. Tidak ada order, provider, payout, schema atau plan mutation produksi.

Next: ruang staging/recovery yang aman; Linux encrypted restore/boot→rollback→
reboot dan paired Platform MySQL/protected adapter/Platform-only activation;
kemudian authenticated tenant UAT. Jalur credential sintetis rehearsal hanya
disposable, bukan bukti SagaDev live. Toko baru pilot cash saja; kiosk,
stock/HPP, QRIS/Gateway dan printer belum tersedia untuk toko baru.
Izin deploy sudah ada, tidak memerlukan approval ulang; sisa teknis milik
executor. CI_NOT_RUN sesuai SKIP_GITHUB. `BUSINESS_READY=false`.
Source keputusan Andreas, source/tests dan preflight read-only terbaru.
Entry native FAIL 6 Oktober di bawah adalah HISTORICAL, digantikan milestone ini.

## 2026-10-05 — Boundary staf SagaPOS lokal

`CONFIRMED`: integrasi staf/closing pada SagaPOS source `334d1024190a23fc73e16fa4e9a03133cb1e0145` LOCAL_VALIDATED, belum deployed. Platform source `3c34dc6a4dea12ac3d83c4077e15a51a838ac1f4` unchanged; assertion pusat tetap Owner-only. Akun staf tidak berubah menjadi Owner pusat: izin/credential lokal memakai TeamAccess org/outlet-scoped dan event lifecycle durable. Refresh entitlement pusat untuk staf/freshness saat delivery outage masih release gap. Ini kelanjutan DEC-236, bukan perubahan pricing/trial, provider atau izin pembayaran nyata; bukan BUSINESS_READY.

## 2026-10-05 — SagaPOS lifecycle terurut, source-only

`CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`;
sumber arahan Andreas untuk melanjutkan urutan closure (DEC-236).
SagaPOS `373cc8a3a89d2426bfd3edd6f2ea67ad33b83dc6`, Platform `3c34dc6a4dea12ac3d83c4077e15a51a838ac1f4`.
Before: lifecycle belum diterapkan pada tenant lokal → after: event signed
pusat mengubah akses account secara durable, dengan ordering installation,
binding subscription, receipt hash dan audit existing. Suspend/arsip menolak
baca/tulis; event lama/provisioning retry tidak membuka ulang. Restore arsip
belum memberi akses, bahkan jika ada entitlement tetapi identity belum relink.
Tes SagaPOS19/19 dan Platform63/63(817assertions), static/type/PHP/Pint/diff,
restart/disposable restore dan browser/a11y tiga viewport PASS. Bukan full suite,
native Postgres atau human UAT. Tidak ada payment/provider/payout mutation.
Production active `4c07c06fd4427fb33aebf2d2959a19472fbf2ed9`, rollback
`1a60de56e41697d2ec35ba05f66f8bae16198152`, service/DB/Nginx aktif,
health ready/GATEWAY existing/Member PROVIDER/Kiosk static demo OFF; links12/12.
Dua tabel SaaS tetap belum ada di live; manifest35, draft receipt hanya lokal.
Production unchanged; artifact/recovery rehearsal/activation/smoke/monitor NOT_RUN.
BUSINESS_READY belum; staff/closing approval, native role/multi-worker,
paired schema/runtime integration, event outage/reconcile/crash lease dan UAT
masih terbuka. Tidak mengklaim seluruh Wave1 atau semua sprint selesai.



## 2026-10-05 — Closure SagaPOS Wave 1/2 parsial, bukan deploy

`CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`:
Platform `57154a8931d7b7a415df5a523131e39d1ecac6d2`, paired SagaPOS `cdfd73f9627f450b1e557c249e85874b4141c1b4`.
Central refresh memperbarui assertion maksimum300detik dalam window absolut
maksimal8jam tanpa password tersimpan; status user/membership/link/organization/
installation/subscription/revoke diperiksa kembali. Dedicated SagaPOS adapter
memakai dispatcher existing, tidak fallback ke SagaBook bila belum dikonfigurasi.
Platform32/32(302assertions)/Pint/PHP PASS; signed HTTP provisioning lokal PASS.
Belum release Platform/POS atau aktivasi tenant/paket/payment live.

## 2026-10-05 — SagaPOS Sprint 4 menggunakan akun pusat, lokal

`CONFIRMED`: SagaPOS source `4045cfb3b4bea355f13bd641521358e077887bec`
menghubungkan akun tenant hasil kontrak approval/identity existing ke uji
cash/KDS/closing. Source Platform `45752bc8f3eea08446fe7db053290d70fa83eca2`
tidak berubah; sesi tetap assertion-bounded, provisioning production/lifecycle
dan refresh operasional belum terimplementasi dalam slice ini. Tes SagaPOS
63/63 termasuk native local Platform integration PASS; bukan release Platform.

## 2026-10-05 — Kontrak existing dipakai SagaPOS Sprint 3 lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: SagaPOS source
`9ede3a808b97071d488aad09df59f4ac194df999` memakai controller approval, provisioning-results,
sessions/exchange Platform existing `45752bc8f3eea08446fe7db053290d70fa83eca2`.
Tidak ada source/release Platform baru. Regresi40/40 dan integrasi SagaPOS lokal
PASS; fixture trial bukan keputusan pricing baru. [Detail](DOSSIER.md).

## 2026-10-05 — Profil jenis usaha signup SagaPOS, source-only

`CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`:
source `45752bc8f3eea08446fe7db053290d70fa83eca2` menerima enum opsional
jenis usaha pada signup existing dan memastikan error internal API berupa
JSON. Regresi identity/adapter/API-error40/40 dan Pint PASS; SagaPOS memakai
antrean existing dalam pengujian SQLite terisolasi. Tidak ada katalog/paket,
credential, provider, tenant operasional atau production yang diaktifkan.
[Detail](DOSSIER.md).

## 2026-10-05 — Typography/layout Member aktif production

`CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`: source Member
`9fa7f3f1299abce7409eec332441c79001fdbb23`, release
`20261005T031100Z-bf3baba-r0u`, aktif di https://app.sagamember.site/member.
Judul/body, gutter/gap, tombol/ikon, login/onboarding, voucher dan panel Akun
kini konsisten. Backend/contracts/schema/POS/provider tetap versi aktif.
Backup/disposable restore, actual rollback/reswitch, monitor, Owner authenticated,
hash empat CSS publik dan login Chromium/WebKit320–430/200% PASS.
Source app/runner lokal NOT_PUSHED/NO_PR/CI_NOT_RUN; authenticated Member dan
iPhone fisik belum diuji pada kandidat ini, `BUSINESS_READY=false`.
Entri lokal dan rilis sebelumnya di bawah adalah histori. [Detail](DOSSIER.md).

## 2026-10-05 — Ritme typography/layout Member, lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: Member
`9fa7f3f1299abce7409eec332441c79001fdbb23` menyamakan ukuran judul/body,
gutter, gap, tombol/ikon, login/onboarding, voucher dan panel Akun.
38 layar/state lulus Chromium/WebKit pada 320–430/768/1440 px dan teks 200%;
628 unit serta regresi interaksi synthetic lulus. Backend/contracts/database,
provider dan production tidak dimutasi. Source lokal NOT_PUSHED/NO_PR/CI_NOT_RUN;
iPhone fisik belum diuji, bukan BUSINESS_READY. [Detail](DOSSIER.md).

## 2026-10-05 — Beranda, Riwayat dan Akun Member aktif

`CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`: Member
`179603d8a39447045a6ebfb2354abd7790aa66b2`, release
`20261005T013000Z-bf3baba-r0u`, tersedia di https://app.sagamember.site/member.
Navigasi menjadi Beranda, Promo, Riwayat, Akun. Beranda kembali berilustrasi
editorial; Riwayat memiliki pencarian/filter/detail/pagination; Akun memakai
hub ringkas dan panel edit/notifikasi tanpa perpindahan layar penuh.
Backend/contracts/database tetap versi aktif, bukan kandidat keamanan/voucher
Book yang masih lokal di bawah. Platform tetap authority; tidak ada provider baru.
Recovery/monitor dan Owner authenticated browser PASS; Member authenticated
serta iPhone fisik belum diuji pada kandidat ini, `BUSINESS_READY=false`.
[Detail rilis](DOSSIER.md).

## 2026-10-04 — Penukaran voucher lintas Member/POS/Book, source lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: backend `b4d883db1d3c0c4503d682745bb7a5cf3d72da4a`, Member `685d74da2f4fb81e82583f967ca4b905ddd87bc4`, contracts `466ac94e09254782308b3a6979e240d114259655`. Voucher milik Member mempunyai kode unik yang dapat ditampilkan/disalin; membuka kode tidak memakai voucher. POS dan Book memilih voucher dari identitas Member terverifikasi atau input kode. Platform tetap authority eligibility, discount dan shared reserve/commit/release; Book mempunyai gate integrasi terpisah dari POS. Source committed lokal, belum push/PR/CI/deploy. NFC/provider baru tidak diaktifkan. [Detail dan gate rilis](DOSSIER.md).

## 2026-10-04 — Pengaman recovery rilis Member, lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: runner commit
`d0da6d0f1c57d82b80a1b5376b91ce0026cc5ca8` menolak jalur recovery yang belum kompatibel
sebelum mutasi layanan/rilis. 123 tes runner lulus; kandidat backend/Member/contracts tidak berubah.
Source runner belum push/PR/CI/deploy. Akses jaringan VPS dari executor belum tersedia;
ini bukan bukti password salah atau gangguan global. Recovery yang kompatibel, target-bound
backup/restore, actual Book/POS, expiry/custody seluruh copy, Owner/iPhone tetap diperlukan.
Production unchanged/BELUM_DEPLOY; bukan BUSINESS_READY.

## 2026-10-04 — Member recovery dan retensi SQL, follow-up lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: backend
`adc05074b8782c6fca6483694d6478a44d6240d5` menggantikan kandidat backend7406361.
Member `0c0b694bfeaee0da5eb4213fa60ecc0767585a19` dan contracts
`9629ba8a748c2e402ff582a73c83bf3f82fca6cd` tidak berubah.
Attribution event, penghapusan history SQL yang terbatas per Member setelah30hari,
dan recovery checkpoint terenkripsi terpisah diimplementasikan lokal.
85berkas backend dan3tes native PostgreSQL18 PASS: whole-old-backup restore,
state transaksi/voucher/autentikasi terbaru serta data Member lain tetap terjaga.
Migration16 additive;15migration lama byte-identical. Tidak ada dependency/provider baru.
Ini recovery state Member, bukan replay seluruh database/provider lintas produk.
Production erasure tetapOFF; actual Book/POS/all-scope receipts, seluruhcopy backup expiry,
custody checkpoint production, Owner enrollment dan iPhone fisik masih pending.
Source commit lokal, belum push/PR/CI/deploy; production unchanged, bukan BUSINESS_READY.
Bagian kandidat sebelumnya di bawah adalah histori, bukan status candidate terbaru.

## 2026-10-04 — Member: akun dan recovery, kandidat lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: backend
`7406361d06c1930b0ff8136ae7698d9c1fb758a3`, Member
`0c0b694bfeaee0da5eb4213fa60ecc0767585a19`, contracts
`9629ba8a748c2e402ff582a73c83bf3f82fca6cd`. Owner authenticator dan single-use recovery,
profil legacy yang belum lengkap, koreksi Owner yang diaudit, kontinuitas multi-tab,
serta admission pendaftaran bersama diperkuat. Ranking/hak100 akun tetap; bukan jaminan100orang unik.
Member620tes, contracts31tes/54operasi, API/proxy/browser responsive dan native PostgreSQL18
encrypted restart/disposable restore lulus. Source belum push/PR/CI.
Artifact lokal `7a3b039deb2957a6d37be152ff30795abb316c2cb455acdbad7a2b9a7e03aece`;
packaging/dependency audit PASS bukan deployment. Mode recovery memerlukan jurnal independen;
replay penuh, all-copy retention, actual Book/POS, enrollment Owner dan iPhone fisik tetap pending.
Production unchanged/BELUM_DEPLOY; bukan BUSINESS_READY. Tidak ada migrasi/dependency/provider baru.

## 2026-10-03 — Member: penutupan kontrol lokal, belum rilis

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: Customer Platform
`2e2e1ef4f7dcffa84c32e188fd78c98c522a9dc0` dan Member
`92d279c74cb6f6d1292bcb1d9f9a0f58aec78ba0` memperkuat kontinuitas login,
admission manfaat setelah profil/persetujuan selesai, permintaan privasi, kelengkapan
ekspor milik sendiri dan ketahanan API. Authority, ranking/kuota serta hak lama dipertahankan.
Backend82berkas, Member619tes, integrasi mobile/Owner dan PostgreSQL18 synthetic
restart/restore lulus. Commit source lokal; belum push/PR/CI/deploy/activation/UAT production.
Tidak ada migrasi, dependency, provider/hardware atau perubahan production.
Faktor tambahan Owner/enrollment, aturan akun-versus-orang first100, actual Studio/POS,
downstream/backup production dan iPhone fisik masih OPEN. Bukan BUSINESS_READY.
Lihat entri dossier dan changelog tanggal yang sama.

Refresh provenance 2026-10-04 WIB: shared contract `3279a02b6d06d3532190488f6abbcc59c312d120`
dengan 28 operasi lulus compatibility. Exact source-pair dan immutable artifact lokal PASS;
artifact SHA256 `2c3e5fb45e9ba9432106fd60e7c865fda8c8c0541a0e4b9a4d2de3e7fd2454c5`.
Packaging bukan deployment; recovery production dan authenticated UAT tetap OPEN.


## 2026-10-03 — Wave 5 kontrol hadiah Owner dan penutupan celah lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: sebelum Owner belum mempunyai kontrol campaign hadiah otomatis; sekarang tersedia konfigurasi dengan password, kuota/status agregat, jeda, lanjut dan akhiri penerbitan. Platform tetap authority; Member hanya projection. Pengaturan awal PAUSED, katalog/outlet wajib diizinkan, expiry hak lama tidak diubah. Cohort100 tetap untuk minuman + Couple50%; birthday independen dari cohort.

Backend `cc2d3cf4b8458b9fef93a75a400801821379918e` (`codex/member-gift-campaigns-wave5-20261003`), Member `7babb1937cd1881abaa62b88f04d7124e8609839` (`codex/member-gift-campaigns-wave5-ui-20261003`), POS unchanged `154b29d0e7aa4db6125df0b1ac2572d5b083c104`. Commit source lokal bersih, belum push/PR; CI_NOT_RUN. BELUM DEPLOY; tidak ada mutasi production, provider/hardware/Book/schema/dependency.

Backend77berkas isolated tanpa skip, Member614unit/static, Owner browser320/360/375/390/430/1440+Axe/keyboard/200%text/reducedmotion dan3nativePOSgift PASS. Perbaikan: endpoint guard client tepat, konfigurasi katalog immutable dan scope drift ditolak, restore legacy tidak meninggalkan campaign aktif, snapshot campaign v2 menolak old v1-only writer. Gagal tulis PostgreSQL nyata memberi503 dan hold; restart memulihkan state committed. Snapshot synthetic terenkripsi berhasil dipersist/restore/restart pada PostgreSQL baru. Bukan production database backup restore, actual rollback, authenticated production/iPhone UAT atau BUSINESS_READY.

`NEEDS CONFIRMATION`: masa pakai Couple/birthday serta aturan29Februari; fixture30hari/7hari/FEB28 bukan keputusan baru. Owner sekarang dapat mengisi pilihan eksplisit, tanpa default aktivasi. OPEN: actual katalog lengkap dan outlet, rollback binary kompatibel v2 serta candidate-bound production recovery/artifact/Owner/runtime/lock/UAT/deploy. Old writer ditolak untuk mencegah kehilangan data, bukan dijadikan rollback yang aman. Adopsi campaign legacy dan pengumpulan DOB untuk profil lama belum ditambahkan; Member tanpa DOB belum eligible birthday. Source/minimum controls lokal CLOSED; rilis Wave5 tetap IN_PROGRESS. Sumber: Andreas meminta lanjutWave5 lalu cari kekurangan dan kerjakan; tidak ada konfirmasi policy baru. Knowledge delapan dokumen diperbarui terpisah pada main HEAD setelah provenance source.

## 2026-10-03 — Wave 4 birthday menu, terintegrasi lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: Wave 4 menyediakan kandidat hadiah ulang tahun satu menu makanan/minuman gratis, independen dari cohort100. Platform menerbitkan dan menghitung benefit; Member menampilkan hadiah/status/expiry; POS menukar satu base unit eligible, add-on/unit lain tetap dibayar, tanpa stacking. Lifecycle existing menangani cart binding, retry/restart, cancel dan paid commit.

Backend `7edd0a1f1552d0c59d88ac00a8aee8592e0281a3` (`codex/member-birthday-wave4-20261003`), Member `3f55bb9672930696a89104d5ad2a08e25e84f452` (`codex/member-birthday-wave4-ui-20261003`), POS `154b29d0e7aa4db6125df0b1ac2572d5b083c104` (`codex/birthday-wave4-pos-20261003`). Source commit lokal bersih, belum push/PR; CI_NOT_RUN. BELUM DEPLOY; production tidak dimutasi.

Backend 362 tes/76 isolated files, Member 613 unit/static serta browser320/360/375/390/430/Axe/keyboard/200%text/reducedmotion/unavailable, POS742module/TypeScript dan7/7native integration PASS. Native snapshot/restart/CAS lokal bukan encrypted production backup restore, actual production rollback, authenticated production/iPhone fisik UAT atau BUSINESS_READY. Tidak ada dependency/shared-package/schema/provider/hardware baru.

`NEEDS CONFIRMATION`: masa pakai birthday dan aturan29Februari; fixture168jam/7hari+FEB28 hanya test, rekomendasi7hari belum keputusan Andreas. Validity foto Wave3 juga tetap OPEN. Issuance trusted defaultOFF, actual all-food/drink catalog/outlet completeness wajib. Kandidat menerbitkan sekali per member/tahun, window mulai00WIB ulang tahun, expiry tetap dari birthday; lazy reconcile pada startup/registration/readMember/scopedPOS, bukan scheduler/notification baru dan tidak backfill setelah expired. Profil lama tanpa DOB tidak menerima hadiah; tidak ada forced onboarding/DOB-editor baru. Wave4 implementasi lokal CLOSED; Owner campaign controls, konfirmasi policy, exact compatible reader/writer, candidate-bound recovery/UAT/deploy Wave5 OPEN. Book unchanged. Riwayat source-only Wave1–3 di bawah tidak berarti telah deploy. [Detail](DOSSIER.md).

## 2026-10-03 — Wave 3 Self Photo Couple, penukaran kasir lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: cohort100 yang sama kini mempunyai jalur penerbitan dan penukaran voucher50% satu harga dasar Self Photo Couple; unit tambahan, Group dan add-on tetap dibayar, tidak stacking. Member menampilkan hak/status/validity dari Platform. Kasir/kiosk memakai binding cart authoritative dan lifecycle durable existing; retry respons hilang/restart tidak menggandakan redemption.

Backend `14a6ca2ecb05c21c324d7dade6922c77b4b6d281` (`codex/member-registration-gifts-wave3-20261003`), Member `c798ff2c419002a43f3578db7c29697d84caa391` (`codex/member-registration-gifts-wave3-ui-20261003`), POS `4c87c69da362334b509c559b5cc5f61937aa88da` (`codex/registration-gifts-wave3-pos-20261003`). Source commit lokal bersih, belum push/PR/CI; BELUM DEPLOY, production tidak dimutasi.

`NEEDS CONFIRMATION`: masa pakai foto; 720jam hanya fixture test, bukan keputusan Andreas. Cutoff00WIB tetap `ASSUMPTION`. Issuance defaultOFF, trusted constructor policy membutuhkan validity dan actual catalog/outlet admission. Online SagaBook discount belum ditambahkan; Book tetap authority booking/jadwal. OPEN: birthdayWave4, dashboardcampaign dan exact paired reader/writer/recovery/UAT/releaseWave5; older readers/writers belum boleh dipakai sesudah issuance. [Detail](DOSSIER.md).

## 2026-10-03 — Wave 2 voucher minuman, lokal terintegrasi

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: backend `33567ed0d72f6b82d4965e91bf5e2da42bb70080`, Member `84f21a812d8ee2253d587c9428368db7448c58c4`, POS `8b2b45062c139e8bf2f3a9f93c26a094d0950d3e`. Cohort100 Wave1 mendapat satu voucher minuman otomatis pada issuance yang diotorisasi; semua minuman standar, add-on berbayar, 30 hari sejak diterbitkan sesuai Andreas. Platform menjaga kuota/status; POS memakai satu harga dasar dari katalog dan Member hanya menampilkan hak. Native PostgreSQL/retry/restart/Rp0/kiosk serta mobile320–430 PASS. Source commit lokal belum push/PR/CI/deploy; production tidak dimutasi. Katalog/outlet nyata, Writer/reader kompatibel dan gate rilis pasangan masih diperlukan; fotoCouple Wave3/birthday Wave4/dashboard/release Wave5 belum aktif. [Detail](DOSSIER.md), [keputusan](../../DECISIONS.md#dec-227--voucher-minuman-standar-dan-masa-pakai).

## 2026-10-03 — Hadiah pendaftaran Wave 1, fondasi lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: backend `ae33c49bf518e44ebfaec0c3cf72830e9bfa478f` mencatat satu cohort 100 registrasi publik terverifikasi sejak 3 Oktober: masing-masing satu minuman gratis dan diskon 50% satu Self Photo Couple. Hak berpasangan, replay-safe dan restart-safe; masih pending/tidak bisa ditukar, bukan voucher promo aktif. 345 tes/73 berkas + focused concurrency/HTTP PASS. Source commit lokal belum push/PR/CI/deploy; Member UI, schema, POS/Book dan production tidak dimutasi. Wave 2–5 serta masa pakai voucher masih terbuka. [Detail](DOSSIER.md), [keputusan](../../DECISIONS.md#dec-226--hadiah-100-pendaftar-sejak-3-oktober).

## 2026-10-03 — Login/onboarding lama aktif production

`CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`: Member `6f07e1ec6a92f319792ce9fa4de8450a5232f746`, release `20261002T170000Z-d8c060d-r0u`, artifact SHA256 `3f09b98b3b4c71b1942643d8034ad596a622fc85a2b237b62a23639f00c6747c`. Desain berilustrasi lama kembali, Google utama/OTP fallback, profil satu langkah dengan telepon/WhatsApp dan tanggal lahir opsional tersimpan di Platform. Backend/contracts/schema/POS/provider unchanged. 610 Member, 145 runner/15 Node, native PostgreSQL15→15, encrypted recovery/disposable restore/actual rollback/reswitch/monitor/authenticated Owner/public mobile320–430 PASS. Source commit lokal, CI_NOT_RUN; knowledge sync terpisah. Google Member/iPhone fisik UAT OPEN, bukan BUSINESS_READY. Catatan lokal sebelumnya adalah histori sebelum deploy. [Detail](DOSSIER.md).

## 2026-10-02 — Koreksi desain login dan profil Member V1, lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: Member `6f07e1ec6a92f319792ce9fa4de8450a5232f746` memulihkan desain login/onboarding lama dan telepon/WhatsApp serta tanggal lahir opsional yang tersimpan di Platform. Google utama/OTP fallback dan onboarding satu langkah dipertahankan. 610 unit/static dan browser320–430/200%/Axe/invalid-input/restart PASS. Source belum push/PR/CI; backend/database/provider/production tidak berubah. Bukan Google nyata/iPhone UAT atau BUSINESS_READY. [Detail](DOSSIER.md).

## 2026-10-02 — Saga Member V1 aktif production

`CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Member `140e7b1dbfd4ca5f0e909862779b7a58105e06cc` kini aktif: Beranda/Promo/Akun, kartu dan personalisasi browser-local, XP/perjalanan, voucher/Reward; Owner Ringkasan/Member/Promo/Pengaturan. Release `20261002T125500Z-d8c060d-r0u`, artifacte53067a, backendd8/contracts3279 unchanged. Recovery terenkripsi/disposable restore, actual rollback/reswitch, monitor, exact public health dan authenticated Owner browser/read/logout PASS. POS5bbb kompatibel dan dipertahankan, bukan deploy POS baru oleh run ini. iPhone fisik serta representative Member/POS-redemption UAT OPEN; bukan BUSINESS_READY. Catatan lokal di bawah adalah histori sebelum rilis. [Detail](DOSSIER.md).

## 2026-10-02 — Pemeriksaan ulang Wave 5: kandidat perbaikan V1

`CONFIRMED / LOCAL_VALIDATED / IN_PROGRESS / BELUM DEPLOY`. Kandidat Member `140e7b1dbfd4ca5f0e909862779b7a58105e06cc` menggantikan kandidat lokal 86b9c7c: konsistensi pergantian akun, identitas Reward yang hilang, dan saldo tersedia dari Platform diperbaiki.609 Member, dua journey API/mobile, Owner sintetis enam viewport serta worker upgrade/rollback PASS. Artifact `e53067a85121a8b4e4920681a9eba98ad39e0ab7318d22d8b3527cef78df8d96`, runner lokal5e668cd/140+14tests dan PostgreSQL18.6 disposable restore/restart15→15 PASS. Backend/contracts/POS/provider unchanged; production Member81fc239 tetap. Authenticated production recovery/Owner/current/lock dan iPhone fisik masih OPEN, bukan BUSINESS_READY. [Detail](DOSSIER.md).

## 2026-10-02 — Wave 5 kandidat V1 siap lokal, belum production

`CONFIRMED / LOCAL_CANDIDATE_PREPARED / IN_PROGRESS / BELUM DEPLOY`. Member `86b9c7c299e0b8a8d1f015066dfe780dec1a28e3` membawa Wave1–4; immutable artifact `03be636bf3e1d2e36ad04cf3d3e40541cd57cad06f11d6c03fce4fa49d2ea680` memakai backendd8/contracts3279 tanpa perubahan schema/provider/POS.605Member, API lokal/mobile, production-worker upgrade/rollback sintetis dan PostgreSQL18.6 restore/restart15→15 PASS. Runner lokal exact-pair e77cc82/140+14tests PASS; belum installed. OPEN: fresh production recovery/Owner/lock/current dan authenticated kandidat/iPhone fisik. Production tetap frontend81fc239; bukan BUSINESS_READY. [Detail](DOSSIER.md).

## 2026-10-02 — Wave 4 Owner Member V1 selesai lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`. Source Member `f83d0343bd3c5f08136532799964d6da5b7ce9d9` mengganti enam menu teknis menjadi Ringkasan/Member/Promo/Pengaturan dengan loading per area. Laporan/audit tetap reachable; voucher dan Reward dipisahkan, formulir dibuka saat perlu, kolom benefit relevan saja. Snapshot503 tidak mengizinkan tindakan,403 membersihkan data ditolak,401 kembali login. 605/605 unit/static, browser enam lebar/Axe/200% text dan actual Owner→API→PostgreSQL native restart/previous-binary roundtrip PASS. Source commit lokal belum push/PR, production/backend/schema/POS/provider tidak berubah. Wave 5 release/iPhone/autentik OPEN; bukan BUSINESS_READY. [Detail](DOSSIER.md).

## 2026-10-02 — Wave 3 Promo Member V1 selesai lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`. Source Member `3eb0611f570daa1ef755e4900939a9eaa6755222` menutup Promo V1 dengan dua tab Penawaran/Milik saya, review sebelum klaim, kuota/jadwal/masa pakai dari Platform, serta status voucher dan reservasi Reward. Retry respons hilang menggunakan kunci yang sama; data stale tidak mengizinkan klaim baru. 605/605 Member, 34/34 backend focused dan 9/9 lintas POS PostgreSQL native PASS dengan data sintetis. Source commit lokal belum push/PR; backend/database/runtime POS/provider/production tidak berubah. Wave 4 Owner dan Wave 5 release/iPhone/autentik tetap OPEN; bukan BUSINESS_READY. [Detail](DOSSIER.md).

## 2026-10-02 — Wave 2 inti Member V1 selesai lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`. Wave 2 Member V1 source `378e48569f49a17f8adcc9df1e1db325733faf33` (`codex/member-v1-wave2-20261002`, commit lokal, belum push/PR): tiga tab Beranda/Promo/Akun; onboarding nama+consent; kartu dan personalisasi per akun di browser, Points/expiry/XP/perjalanan dari Platform. 598/598 unit/static PASS; browser synthetic terintegrasi320/360/375/390/430, 200% text, Axe critical/serious nol, card reload/storage failure/account-switch, stale503/offline recovery dan expired-session/return path PASS. Backend complete-profile contract1/1 PASS, fixture restart/reset PASS. Backend/database/POS/Owner/provider/production tidak berubah; bukan Google nyata/iPhone/Owner production UAT atau BUSINESS_READY. Wave 3 Promo/POS, Wave 4 Owner, Wave 5 release/UAT tetap berikutnya. Personalisasi tidak cross-device; hak lama tetap. [Detail](DOSSIER.md).

## 2026-10-02 — Scope Saga Member V1 dipersempit, Wave 1 lokal

`CONFIRMED` keputusan Andreas; delivery **LOCAL_SPEC_VALIDATED / NOT_DEPLOYED**. Target Member tiga tab Beranda/Promo/Akun, tetap kartu + personalisasi, Points/expiry/riwayat, XP/perjalanan tier, voucher/Reward dan akses akun penting. Target Owner empat area Ringkasan/Member/Promo/Pengaturan. Explore, booking/Quest discovery baru, rekomendasi/SagaDay dan diagnostik disembunyikan; hak lama tetap reachable. Scope ini belum mengganti UI production. Source rancangan `7a76dda2aded9cd383287526305864b80a89bb59`; [rincian](DOSSIER.md), [keputusan](../../DECISIONS.md#dec-225--scope-member-v1-dan-penyederhanaan-owner).

## 2026-10-02 — CustomerPlatform Member history guard dirilis

`CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`: Member backend `d8c060d4a4dbca6156b60a9c155c8f97a3581e59`, unchanged frontend81fc239/contracts3279, POSfa5df6c. Guard menolak completion riwayat yang belum terbukti; bukan aktivasi penghapusan SQL. Full72file tests/native artifact15→15, production recovery/rollback/reswitch and public authenticated Owner read PASS. Global erasure OFF; separate Platform backend unchanged. [Detail](DOSSIER.md).

## 2026-10-02 — CustomerPlatform Member backend d6b3c45 aktif

`CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`: backend `d6b3c45f1bbb5e197692caedee7fc34cbced1125`, frontend `81fc23904c983c04efe2c40f49f9e723d5a55074` unchanged, contracts3279a02; POSb945ab5 aktif. Stored-case coordinator tersedia pada source runtime, tetapi penghapusan nyata masih OFF. Recovery/rollback/reswitch, monitor dan public Owner login/session/dashboard read PASS. Backend Platform terpisah tidak berubah; BUSINESS_READY global closure tidak diklaim. Histori source-only di bawah mendahului rilis ini. [Detail](DOSSIER.md).

## 2026-10-02 — CustomerPlatform dalam Member: coordinator closure POS lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`: source Memberd6b3c45 memiliki reusable coordinator dari stored deletion case, persisted intent/write freeze/original active timestamp, adapter POSb945ab5 preflight/close/readonly readback. Native exact paired PostgreSQL18.6 PASS untuk lost ACK/restart dengan pembayaran/HPP utuh. Akun ditutup oleh Platform Member, bukan POS; receipt association bukan global erasure. Worker production OFF; tidak mengubah source backend Platform terpisah. [Detail](DOSSIER.md).

## 2026-09-30 — E2E-1 scope Reward kasir lokal

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`. Platform source `56f89fde527a04122e413d7fe03421ba9f38cfa8` mengikat quote dan siklus reservasi Reward mesin pada scope outlet kredensial; produksi menolak operasi Reward dari kredensial tanpa scope saat request. Backend 56 berkas dan POS outbox/cross-product 6/6 PASS lokal. Member/POS source dan production tidak berubah dalam slice ini; native PostgreSQL, rekonsiliasi historis, batas machine read, UAT iPhone autentik dan release pasangan final tetap OPEN. `BUSINESS_READY=false`.

## 2026-09-30 — E2E-0 baseline selesai lokal; E2E-1 masih berjalan

`CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`. Platform `497f413c2932063fe9880c11f145becf862c5869`, Member harness `ac3aca353ad501a1f7b257cfc3de85a713ffe835`, dan POS `7207429d4a092ce16e9a9acd139fd99065eabe80` mengikat refund pada receipt earn authoritative dan outbox POS tersimpan. Receipt refund membawa scope dari entry asli dan replay identik. Backend 55 berkas, Member browser 320–430 px, seam 14 pemeriksaan, serta POS cross-product/outbox 6/6 lulus lokal. Native PostgreSQL, rekonsiliasi zero-allocation/lama, iPhone/authenticated UAT, scope machine read/reward dan release pasangan final masih OPEN. Production tidak berubah; `BUSINESS_READY=false`.

## 2026-09-29 — E2E-0/1: integration checkpoint lokal, belum deploy

`CONFIRMED / IMPLEMENTED_NOT_DEPLOYED / IN_PROGRESS`. Andreas meminta E2E-0/1 dan mengizinkan koordinasi dengan SAGAPOS Implementation Lead. Backend lokal `2202beefab8448361efbb423c1d671ca83c262be` pada `codex/member-e2e01-access`; Member harness `1f9f73047f7c8cbc26343ae8cc487b66ba58c988` pada `codex/member-e2e01-acceptance`. Keduanya belum dipush. Candidate POS yang digunakan sebagai baseline: `e894e01f2712ed5d9de8abb959e77375ac0c03d3`; contracts/dependency/migration tetap.

Before integrasi belum memiliki bukti replay/refund lintas projection yang lengkap -> after kontrol akses operator eksplisit, commerce scope/provenance terikat kredensial, referensi alokasi authoritative untuk refund POS, dan koreksi refund Rupiah kumulatif digunakan ulang. Platform tetap authority Points/XP; Member hanya projection. Focused final backend 43/43 dan Member unit 583/583 PASS. Synthetic seam sebelumnya lulus earn/pending/retry/refund, Member/Owner projection, pagination, offline dan restart; checkout di harness adalah simulator, bukan repository/outbox POS nyata. Perubahan source akhir belum memiliki full-suite/native/restore/browser acceptance.

Full suite terhenti pada disposable encrypted restore karena kapasitas disk lokal tidak memadai; browser harness terhenti pada restart health. E2E-0/1 belum COMPLETE. OPEN: kapasitas restore, POS atomic earn/refund outbox dan dispatch, final native PostgreSQL acceptance, scoped machine read/reward boundaries, personal operator workspace, mobile/iPhone authenticated UAT dan exact-pair release gates. Kompensasi generic Quest mempunyai dependency tersendiri dan tidak disisipkan ke slice ini.

Production **tidak berubah**: backend `a1309455b4f3ca4cf0a4f34bbec1ac1422705ae9`, frontend `a4870bb3dc428168083f4650f41ed5a466ba19cc`, release `20260929T150800Z-a130945-r0u`. Tidak ada deployment/admission/provider/payment baru; `BUSINESS_READY=false`. Next: sediakan kapasitas disposable, sambungkan POS ke kontrak receipt/refund, kemudian verifikasi kandidat akhir. Ini bukan audit security mendalam atau klaim aman produksi.


## 2026-09-29 — Wave1 reward kasir: checkpoint source, belum deploy

`CONFIRMED / IMPLEMENTED_NOT_DEPLOYED / UI_ACCEPTANCE_OPEN`. Permintaan Andreas: kerjakan Wave1 benefit Member dan lifecycle kasir. Source POS `e894e01f2712ed5d9de8abb959e77375ac0c03d3` pada `codex/cashier-member-reward-wave1-20260929`; Member `055f479c396039c8aaca1b3de98185f0d45955b1` pada `codex/member-pos-reward-wave1-20260929`; keduanya sudah dipush.

Before kontrak benefit tidak lengkap/local fixture -> after benefit IDR scoped dengan product/quantity atau fixed/percentage-cap, exclusive stacking, version/fingerprint; reserve terikat checkout, commit/release dari fakta pembayaran tersimpan, replay/restart tanpa double-spend. Member17/17 dan POS25/25 focused PASS nol skip; POS static689/schema35/TypeScript PASS. Regresi browser promo3/3 PASS, tetapi browser reward FAILED karena fixture navigasi membuka kontrol tambahan yang bukan Member & reward. Batas dua correction round dihormati; ledger sprint diterima1/2. Ini bukan full-suite/native-production/Owner UAT PASS.

Production **tidak berubah**; health SagaPOS22:36WIB ready=true pada `64dc78e347204ba7823fef8283f0ee881f3e4ff5`/schema35. Reward default OFF, Member business admission tidak diubah, tidak ada reward/points/campaign/payment activation baru. `BUSINESS_READY=false`. Next: perbaiki navigasi tes melalui kontrol Member & reward yang sudah ada, tutup desktop1440/mobile390+Axe, lalu exact-pair native/release acceptance dan approved reward mapping/admission. Hold pembayaran ambigu tidak dilepas oleh timer; orphan-before-persistence reconciliation dan refund provider/ESB (Wave2) tetap OPEN. Local refund tidak mengklaim reverse reward provider.


## 2026-09-29 — Onboarding Wave 2/3 dan OTP paste aktif (DEC-222)

`CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; release
`20260929T150800Z-a130945-r0u` aktif pada `https://app.sagamember.site`
pukul 22:09 WIB. Backend `a1309455b4f3ca4cf0a4f34bbec1ac1422705ae9`,
Member `a4870bb3dc428168083f4650f41ed5a466ba19cc`, contracts
`755ed1dccaf07c3576b6680faf2404f4724669bf`; artifact SHA-256
`b7d39bf0ef7ad742c2bf19b54b43ab733e03db59e922dd90e2425eed11ed4c8f`.

Before login langsung menutup onboarding dan paste belum terdeploy -> after
welcome, Google utama/OTP fallback, profil + consent, minat opsional, kartu
masked authoritative dan completion/resume server-owned. Akun selesai tidak
dipaksa mengulang; kegagalan offline/retry tidak mengganti data dengan fixture.
Tombol Tempel kode, paste native enam digit dengan spasi/tanda hubung dan
autofill tersedia; tidak auto-submit, menyimpan atau mencatat clipboard.
Mobile reflow memperbaiki padding, input, tombol, judul dan kartu pada teks 200%.

583 unit, check, synthetic API/proxy serta 60 kombinasi core/320-430 px/100-200%
dan 12 state legacy/9 viewport PASS; Axe tanpa pelanggaran. Native PostgreSQL
18.6 menguji unchanged 15->15, old/new writes, restart dan restore PASS.
Runner 100 tes Windows/Linux serta 11 tes screening PASS. Encrypted production
backup/disposable restore, actual Owner credential proof, switch->rollback->
switch, database preserved dan customer/member/public monitor PASS.
Backup terenkripsi sebelum/sesudah cutover disalin ke host terpisah dan checksum
cocok; dekripsi/restore di host offsite tidak diklaim. Production asset bytes
dan anonymous mobile smoke diverifikasi terpisah dari authenticated UAT.

Google/OTP PUBLIC_MEMBERS dan registrasi permanen existing dipertahankan.
Reward, Quest, POS/Book, payment, Push, broadcast, NFC/printer/hardware tetap OFF;
businessFeaturesAdmitted false. Tidak ada migration, dependency baru atau akun
synthetic/OTP nyata dikirim untuk verifikasi produksi. App source push/PR/hosted
CI NOT_RUN demi menjaga Vercel lama; knowledge push terpisah, bukan deployment.
Personal Google/iPhone authenticated UAT OPEN dan BUSINESS_READY=false.
Keyboard-height browser adalah simulasi, bukan uji keyboard fisik iPhone.
Audit security mendalam NOT_REQUESTED. Checkpoint DEC-222 di bawah adalah
histori yang digantikan outcome ini; tidak menghapus evidence gagal sebelumnya.
Sumber: otorisasi Andreas, exact Git source, immutable artifact, tes dan runtime.
Next: Andreas/Mahesa menguji login Google, resume onboarding dan paste OTP di iPhone.

## 2026-09-29 — OTP paste lokal; Wave 2/3 belum dirilis (DEC-222)

`CONFIRMED`; Andreas meminta Wave 2–3 lalu deploy, serta paste OTP.
Tombol **Tempel kode**, paste native (termasuk spasi/tanda hubung), dan autofill
tersedia pada source Member `0f1aaa1b5c78a13ba8b03ccc64f5244fda66e958`, branch
`codex/member-onboarding-wave2`. Clipboard hanya dibaca saat ditekan; kode
invalid/izin ditolak memberi panduan, tidak mengirim OTP otomatis atau menyimpan
clipboard. Browser synthetic API/proxy positif/negatif PASS; bukan UAT produksi.
Backend Wave 1 tetap `a1309455b4f3ca4cf0a4f34bbec1ac1422705ae9`; contracts,
database, dependency dan provider tidak berubah. App push/PR/CI NOT_RUN.

Layout Wave 2 masih working-tree checkpoint, bukan candidate hijau: tes 200%
text/320 px menemukan overflow judul profil 22 px setelah dua correction rounds.
Diagnosis DOM-only wrapping menghilangkan overflow, tetapi source belum diterapkan
dan matriks belum PASS. `sagadevs-deployment` menghentikan promotion; tidak ada
packaging, backup/restore atau deploy baru. Static check dan 583 unit working-tree
PASS tidak menggantikan gate visual. Next: tutup wrapping judul, selesaikan matriks
mobile, lalu freeze pair/recovery/guarded release tanpa meminta ulang izin deploy.

Monitor live customer/member/public PASS; production tetap
`20260929T135500Z-bef4223-r0u`, backend `bef42238eebe1e19fec3e542f3e685a14ac7917d`,
Member `712d03546ea85de842827fba5ac2c706db35af98`. Google dan OTP PUBLIC_MEMBERS
serta registrasi permanen existing tetap aktif; paste baru BELUM DEPLOY.
Authenticated Google/iPhone UAT OPEN, businessFeaturesAdmitted false dan
BUSINESS_READY=false. Audit security mendalam NOT_REQUESTED. Dokumen terdampak:
Product, Dossier, changelog produk/portfolio/root, Master, Decisions, Gaps, Sync.
Sumber: permintaan Andreas, exact source commit, tes lokal dan monitor runtime.

## 2026-09-29 — Wave 1 onboarding lokal (DEC-221)

`CONFIRMED`; Andreas menyetujui Wave 1 onboarding, source/test lokal saja.
Before public login melewati welcome dan menutup onboarding setelah consent ->
after welcome, Google utama/email fallback, profil + consent, minat opsional,
kartu masked dengan Points/XP/tier dari Platform, lalu Home. Akun selesai tidak
mengulang/menimpa profil; akun belum selesai melanjutkan checkpoint Platform
setelah reload/re-login. WhatsApp dan tanggal lahir opsional; push/benefit OFF
bukan langkah wajib dan tidak dijanjikan aktif.

Backend `a1309455b4f3ca4cf0a4f34bbec1ac1422705ae9`; Member
`0b15fa2187373f4c86f321f0ce17a931fe9b5dfa`; branch source
`codex/member-onboarding-wave1`. Contracts, dependency/lockfile dan migrations
unchanged. Backend static check + 52 isolated test files PASS; focused API,
identity dan database restart 13/13; Member static check + 583/583 PASS.
Local API/proxy/browser PASS untuk resume, konflik versi, offline/retry,
sesi kedaluwarsa, akun selesai, 320-430 px, keyboard, Axe dan OTP simulator.
Google primary UI diuji; authenticated Google/iPhone production UAT tidak dijalankan.

Status `LOCAL_VALIDATED / BELUM DEPLOY / CI_NOT_RUN / BUSINESS_READY=false`.
Source committed lokal; push/PR source NOT_RUN karena trigger deployment remote
belum diverifikasi. Tidak ada deployment/activation baru, perubahan Vercel,
atau aktivasi reward/POS/Book/Push/payment/broadcast/hardware. Rilis production
terakhir yang tercatat tetap `20260929T135500Z-bef4223-r0u`; bukan verifikasi
runtime baru pada Wave 1. Next: Wave 2 ukuran/gap mobile, lalu Wave 3 release
preflight dan authenticated iPhone/Google UAT sesuai otorisasi.

## 2026-09-29 — Google login utama production (DEC-220)

`CONFIRMED`; Andreas meminta Google sebagai prioritas dan aktivasi production.
Before Google OFF -> after tombol Google utama untuk signup/login permanen di
https://app.sagamember.site/member; email OTP tetap fallback. Penautan email
hanya untuk Gmail/Google Workspace yang authoritative; email pihak ketiga yang
belum terikat perlu OTP. Consent tetap wajib; tidak ada grant Owner/reviewer.

Release `20260929T135500Z-bef4223-r0u`: backend
`bef42238eebe1e19fec3e542f3e685a14ac7917d`, Member
`712d03546ea85de842827fba5ac2c706db35af98`, contracts
`755ed1dccaf07c3576b6680faf2404f4724669bf`, artifact
`2db8b5987e416303bc5eb86cfe76f47784548a00455abe536ae07690490c548d`.
`PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / CI_NOT_RUN / BUSINESS_READY=false`.
Source lokal committed; push/PR NOT_RUN, Vercel lama tidak diubah.

Backend52 isolated files dan final focused10, frontend582, local integrated
browser320-430/keyboard/200% text/Axe/OTP fallback, runner100 Windows+Linux,
native PG18.6 unchanged15, encrypted backup/disposable restore, off-host encrypted
copy/checksum, actual Owner proof, rollback/data retained/reactivation dan monitor
PASS. UI Google utama dan redirect ke account chooser resmi terverifikasi;
authenticated Google callback/consent dan iPhone UAT masih OPEN. Pendaftaran
Member sebelumnya dikonfirmasi pemilik, bukan bukti Google callback.

Google dan email OTP `PUBLIC_MEMBERS` ON; business admission tetap false,
Reward/Quest/POS/Book/payment/Push/broadcast/hardware tetap OFF. Tidak memperpanjang
pilot atau expiry sesi; milestone ini hanya login. DEC-220 mengganti batas Google
OFF DEC-219 saja; checkpoint di bawah adalah histori, bukan runtime terbaru.
Dokumen terdampak: Product/Dossier/Changelog Saga Platform, Portfolio, Master,
Decisions, Gaps, Sync Status dan root Changelog; sumber instruksi Andreas dan
exact runtime release. Next: operator login Google dengan email membership yang
sama dan verifikasi kembali ke akun; tidak menerima consent otomatis.

## 2026-09-29 — Pendaftaran Member permanen production (DEC-219)

`CONFIRMED`; keputusan terbaru Andreas membuka pendaftaran Member permanen
(DEC-219). Before akun baru ditolak dan OTP internal-only -> after signup/login
email publik via provider existing, tanpa mengikuti expiry pilot bisnis.
Link kanonik: https://app.sagamember.site/member. Akun dibuat setelah verifikasi
email; persetujuan tetap wajib dan tidak ada grant Owner/reviewer otomatis.

Production `20260929T125600Z-612f23f-r0u` telah `PRODUCTION_DEPLOYED /
PRODUCTION_ACTIVATED`: backend `612f23fddd446347ae9d1259f898c4f050291fae`,
Member `0a8d693aef5e30ca04a7b5d96b40afe4ef2fb0ed`, contracts
`755ed1dccaf07c3576b6680faf2404f4724669bf`, artifact
`ac8a97d7c8e5eb9349bce2256279627bce7329fcc79d1b0e85f5336563eddb0b`.
Source lokal committed; push/PR/hosted CI NOT_RUN. Vercel lama tidak berubah.

Validasi lokal backend52 test files, frontend581 tests, runner100 tests dan
synthetic integrated browser signup/consent/restart/Owner-denial PASS.
Native PostgreSQL18.6 migrations15 tetap; encrypted backup/disposable restore,
off-host encrypted copy/checksum, current Owner proof, actual rollback retaining
data, final reactivation dan monitor PASS. Canary OTP nyata ke alamat pemilik
mendapat202 pada endpoint aplikasi yang benar dan accepted by provider;
inbox receipt, verifikasi kode, akun Member nyata baru dan iPhone UAT OPEN.
Tidak menyamakan respons202 dengan delivered-to-inbox atau authenticated UAT.

Public registration serta user-initiated email OTP ON; business window tetap
CLOSED. Reward/Quest, POS/Book business integration, Google/Push, broadcast,
payment/QRIS/NFC/printer tetap OFF. DEC-218 tidak memulai pilot bisnis dengan
signup ini. `BUSINESS_READY=false`; historical checkpoints di bawah bukan
status live terbaru.

## 2026-09-29 — Scope pilot tujuh hari disetujui; belum diaktifkan

`CONFIRMED`; keputusan Andreas: pilot satu outlet Kopi Saga selama tujuh hari,
reviewer operasional independen dinominasikan, dan Andreas tersedia untuk UAT
iPhone fisik. Before scope pilot menunggu keputusan -> after outlet, durasi,
reviewer dan pelaksana UAT ditetapkan. Window dimulai saat aktivasi kandidat
yang lulus gate, bukan tanggal persetujuan atau perpanjangan window lama.

Kandidat tetap backend `44493febf0f88ab571b3def3f127f4ea909dfaaf` /
Member `40bfb59230813000ba8171b2f7afce67b1dfb5a2`, BELUM_DEPLOY.
Monitor fresh: core `20260929T093800Z-e428b20-r0u` aktif; business pilot
`PRODUCTION_PILOT_WINDOW_CLOSED`. Provisioning akun reviewer pribadi, pilihan
cohort existing, POS/Book acceptance, native recovery/rollback dan authenticated
iPhone UAT tetap OPEN. Tidak ada perubahan runtime, provider atau data bisnis.
DEC-217 tidak diperluas: OTP nyata hanya allowlist pemilik yang sudah diotorisasi;
registrasi publik, broadcast, payment, Push, NFC dan printer tetap OFF.
`BUSINESS_READY=false`. Lihat [DEC-218](../../DECISIONS.md).

## 2026-09-29 — Owner governance dan admission atomik: kandidat lokal, belum deploy

`CONFIRMED`; tindak lanjut permintaan Andreas menuntaskan empat area.
Before Owner hanya draft tanpa submit/review/publish -> after UI dan API cookie
menjalankan draft, submit, reviewer independen, publish; scope organisasi/CSRF
dan larangan self-approval tetap berlaku. Definisi Reward/Quest, status program
dan audit tersimpan satu transaksi repository PostgreSQL; live authority baru
berubah sesudah COMMIT. Kegagalan audit rollback, retry tidak duplikat,
reviewer revoked tetap ditolak setelah restart. Migration0016 additive.

Backend `44493febf0f88ab571b3def3f127f4ea909dfaaf`
(`codex/member-strategy-completion`), Member
`40bfb59230813000ba8171b2f7afce67b1dfb5a2`
(`codex/member-wave3-projection-v2`), contracts `755ed1d` unchanged.
Backend54file/check37/migration16 dan delta18/18 PASS; frontend583/583/check PASS.
Local actual API/proxy/browser Owner governance dan existing Member simulator,
320–430px/Axe/200%/reduced motion/offline-recovery PASS. Embedded PostgreSQL
transaction/restart bukan native target PostgreSQL atau human authenticated UAT.

Immutable pair SHA256
`819eb2ff1151d8585a59b341d375ce9f093341dbdbfcdde9b30bc159fca009af`
(22,467,792 bytes) inventory/extraction/dependency0/entropy0/session28/SW PASS.
Source migration compatibility15→16 PASS; target migration belum diterapkan.
Candidate `BELUM_DEPLOY`; source push/PR/CI NOT_RUN; production tetap
`20260929T093800Z-e428b20-r0u`, business pilot window closed.

Empat area tetap IN_PROGRESS: native target admission/recovery dan legacy cutover,
POS/Book live consumer + scoped reconciliation, physical iPhone/existing-member
UAT, final guarded cutover. Checkout POS sedang berubah oleh pekerjaan lain;
tidak dioverwrite atau diklaim belum punya consumer dari checkout lama.
Browser Wave3 historis belum PASS dan correction budget tidak direset.
Pilot baru memerlukan scope/cohort/operator/waktu; izin deploy existing tidak
dipakai memperpanjang window expired. Providers/payment/hardware/public
registration tidak diaktifkan; BUSINESS_READY=false. Knowledge push terpisah
bukan deployment aplikasi; tidak ada keputusan founder/pricing baru.


## 2026-09-29 — Strategi Member: refund Quest lokal, deployment belum dilakukan

`CONFIRMED`; Andreas meminta implementasi strategi dan deploy. Source lokal
`3901ab495cce6b4ff62a57b4829339585e6d2270` (`codex/member-strategy-completion`)
menutup gap refund commerce ke generic Quest: allocation-bound compensation,
compound retry/restore dan atomic rollback; Points yang sudah digunakan masuk
compensation review tanpa saldo negatif. Legacy progress tanpa allocation
provenance memerlukan rekonsiliasi. Client tetap projection server-owned.

Focused19/19, full backend54file/static37/migration15-source/proxy/preflight-source
dan HTTP embedded PostgreSQL persist/reopen PASS. Bukan native production
PostgreSQL/browser/iPhone atau authenticated UAT. Tidak ada perubahan SQL,
dependency, contracts, client atau provider activation. Source committed lokal;
app push/PR/CI/deploy NOT_RUN. Candidate BELUM DEPLOY; production core unchanged
`20260929T093800Z-e428b20-r0u`, strategi Wave1–5 IN_PROGRESS/BUSINESS_READY=false.

OPEN: Owner publish program PostgreSQL, actual POS/Book consumer, gate browser
dua correction rounds yang belum PASS, genuine Member/native iPhone UAT,
exact artifact/native target recovery/offsite/rollback dan scope pilot.
Google/Push/public registration/payment/hardware tidak diaktifkan implisit.
Delapan dokumen knowledge diperbarui; knowledge commit/push terpisah bukan
deploy aplikasi, dan tidak mengubah keputusan founder lama.


## 2026-09-29 — Wave 5 v2: milestone recovery lokal, belum deploy

`CONFIRMED`; Andreas meminta Wave5. Before restore backup legacy belum
sepenuhnya terisolasi dari runtime tujuan -> after restore memakai isi backup
dan default legacy yang kosong, tetap atomik bila validasi gagal. Sesi,
Points/XP, reservasi, Inbox dan bukti replay Book terjaga setelah encrypted
disposable restore/restart lokal. Backend `e945fe36a3210109a5f200ca840850bfd930201a`
(`codex/member-wave5-restore-isolation-v2`), Member `bcf0a66` dan contracts
`755ed1d` unchanged. Backend53file/static, focused4/4, contracts29/29,
migration15->15 byte-identical source-only, dependency audit0 dan diff PASS.
Tidak ada schema/dependency/API/client/provider baru; app-source push/PR/CI
NOT_RUN. `LOCAL_VALIDATED / COMMITTED / IN_PROGRESS / BUSINESS_READY=false`.
Candidate BELUM DEPLOY; production unchanged `20260929T093800Z-e428b20-r0u`.
OPEN: acceptance Wave2/3/4, native iPhone/genuine Member login UAT, immutable
artifact dan native target-bound recovery/offsite/old-runtime rollback/pilot.
Next tutup acceptance sebelum cutover; knowledge sync bukan deployment.

## 2026-09-29 — Wave 4 v2: booking delivery recovery lokal

`CONFIRMED`; sumber: Andreas meminta lanjut Wave4, exact source, tests lokal
dan monitor production 29 September 2026. Before delivery tanpa mapping sudah
dianggap processed dan replay tidak membedakan perubahan isi -> after event
tetap recoverable setelah verified mapping, retry identik deduplicated,
changed-payload conflict ditolak dan event lama tidak mengganti status terbaru.
Fingerprint normalized source facts tersimpan pada snapshot existing. Legacy
snapshot tetap load; retry processed legacy tanpa bukti payload fail closed
dan memerlukan rekonsiliasi sumber, bukan menghapus receipt.

Backend `694330028b73e22c2356f838a9cc8e35d9122329`
(`codex/member-wave4-book-events-v2`), delta4files dari Wave3 `733fea0`.
Member unchanged `bcf0a66d5c4c3db1a0835e686c9b13e6722cffc8`;
contracts unchanged `755ed1dccaf07c3576b6680faf2404f4724669bf`.
Tidak ada dependency, SQL migration, provider atau UI runtime baru.
Backend53file/static, focused17/17, actual localhost authenticated delivery,
concurrent duplicate, Member bookings/summary dan embedded PostgreSQL
close/reopen PASS. API adapter/render Member membaca status authoritative dari
actual API PASS; focused Member20/20. Bukan browser UAT atau consumer SagaBook nyata.
Secret scan delta tanpa high-confidence finding; diff check PASS.

`LOCAL_VALIDATED / COMMITTED / IMPLEMENTED_NOT_DEPLOYED / CI_NOT_RUN /
IN_PROGRESS / BUSINESS_READY=false`; source push/PR NOT_RUN. Production unchanged
`20260929T093800Z-e428b20-r0u`, customer/member/public monitor PASS.
SagaBook tetap authority booking; receiver tidak membuat booking/payment/Points.
Connector nyata, Google/Push, registrasi publik dan business providers tetap OFF;
OTP hanya izin internal allowlist Wave1 sebelumnya.
OPEN: actual SagaBook consumer/scoped machine admission, browser handoff-return,
legacy replay reconciliation, native production recovery; Wave4 Inbox/Push dan
operator-role/privacy/support acceptance belum ditutup. Sisa Wave2/Wave3 tidak
retroaktif disebut selesai. Next lanjut consumer/return-path dan scope mapping
W4-P1 sebelum activation; knowledge sync terpisah, bukan deploy aplikasi.



## 2026-09-29 — Wave 3 v2: governed Reward/Quest admission lokal

`CONFIRMED`; sumber: permintaan Andreas untuk lanjut Wave3, source commit,
tests lokal, dan monitor runtime pada 29 September 2026. Before publish hanya
metadata -> after draft berisi definition tervalidasi, maker-submit-review
independen-Owner publish memasukkan Reward/Quest aktual ke authority Platform.
Katalog Member mengikuti organization/context, periode, stock/budget dan outcome
server; retry publish/reserve/claim tidak menggandakan efek. Close/reopen database
lokal mempertahankan definition, hold, grant, claim dan rekonsiliasi.
Member menerima EXPIRED/BUDGET_BLOCKED/COMPENSATED, tidak menentukan completion
dari penghitung demo atau cached claim, serta membaca ulang saldo setelah reserve.

Backend `733fea02f8405ed9caf3c584f2de7e5055cd63b5`
(`codex/member-wave3-publishing-v2`); Member
`bcf0a66d5c4c3db1a0835e686c9b13e6722cffc8`
(`codex/member-wave3-projection-v2`). Shared contracts tetap
`755ed1dccaf07c3576b6680faf2404f4724669bf`; tidak ada migration/dependency baru.
Backend53file/static, Member582/582/static, localhost authenticated API sintetis,
scope denial, concurrent retry, embedded PostgreSQL close/reopen dan
reconciliation PASS. Secret scan delta tanpa temuan high-confidence dan audit
production dependency0. Bukan native production PostgreSQL atau real-user UAT.

`LOCAL_VALIDATED / COMMITTED / IMPLEMENTED_NOT_DEPLOYED / CI_NOT_RUN /
IN_PROGRESS / BUSINESS_READY=false`; source push/PR NOT_RUN.
Production tidak berubah: `20260929T093800Z-e428b20-r0u`,
monitor customer/member/public PASS. Reward/Quest dan registrasi publik tetap OFF;
OTP internal allowlist mengikuti izin Wave1, tidak diperluas.
Wave3 belum selesai: UI governed create/edit/preview/pause/archive, admission
atomik normalized PostgreSQL, lifecycle refund generic Quest dan browser/UAT
candidate baru masih OPEN. Repository normalized menolak definition admission
secara eksplisit, bukan diam-diam mempublikasikan metadata saja.
Gate browser historis Wave3 FAILED dan dua correction rounds telah dipakai;
tidak dijalankan ulang atau disebut PASS pada milestone ini. Wave2 residual
policy/event mapping tetap OPEN. Next: tutup jalur normalized PostgreSQL dan
Owner UI sebelum readiness/deploy. Histori di bawah bukan status candidate baru.



## 2026-09-29 — Wave 2 v2: milestone rekonsiliasi refund lokal

`CONFIRMED`; Andreas meminta lanjut Wave2 pada roadmap v2 loyalty/transaksi,
bukan mengulang Wave2 self-service lama. Before partial refund belum konsisten
pada pembulatan kumulatif -> after Platform menyimpan bukti nilai eligible asli
dan menghitung koreksi Points/XP dari sisa transaksi; refund tanpa perubahan
Points tetap tercatat, retry/restart tidak menggandakan koreksi, bukti lama yang
ambigu tidak ditebak. Client tetap proyeksi; tidak ada schema/dependency baru.

Backend `8cc072480ed9392eccc3e042e975b7efa3466eea`
(`codex/member-wave2-loyalty-v2`); Member acceptance helper
`0d089dbd7d2bf66cfb36d951a6ab84ed41a803a2`
(`codex/member-wave2-loyalty-browser`), tanpa perubahan aset UI runtime.
Shared contracts tetap `755ed1dccaf07c3576b6680faf2404f4724669bf`.
Backend51file/static, frontend580/580/static, focused provider/Owner8/8,
embedded PostgreSQL close/reopen/concurrent retry serta scoped API denial PASS.
Browser actual localhost API/proxy dengan identitas sintetis membuktikan
Owner/Member sama49Points/49XP, dua koreksi, cursor20+7, offline recovery,
320–430px/Owner1440,200%text/reduced motion/focus/Axe/console PASS.
Bukan native production PostgreSQL, SagaPOS nyata atau iPhone fisik.

`LOCAL_VALIDATED / COMMITTED / IMPLEMENTED_NOT_DEPLOYED / CI_NOT_RUN /
IN_PROGRESS / BUSINESS_READY=false`; source push/PR NOT_RUN. Production
tidak berubah dari Wave1 `20260929T093800Z-e428b20-r0u` (monitor segar PASS).
OTP nyata hanya internal allowlist sesuai izin sebelumnya; capture Member
berakhir timeout tanpa sesi tersimpan, genuine delivery/login acceptance OPEN.
Registrasi publik, broadcast, reward/quest/POS/Book/Google/Push/payment/hardware
tetap OFF. Sisa Wave2: Owner policy preview/draft/version/publish, scoped paid
event mapping/replay/drift/out-of-order dan lifecycle refund lanjutan; tidak
mengklaim seluruh Wave2 selesai. Knowledge delapan dokumen disinkronkan terpisah
dari source aplikasi; histori di bawah bukan status baru.


## 2026-09-29 — Wave 1: Owner mobile lulus, OTP internal diaktifkan

- `CONFIRMED`; Andreas meminta Wave 1 lalu deploy dan mengizinkan email OTP nyata melalui provider existing serta UAT terbatas ke alamat sendiri. Before dashboard overflow dan OTP OFF -> after shared grid/panel sizing diperbaiki, Overview/Members/Audit lulus authenticated Owner browser; OTP server dibatasi internal allowlist. Member lain yang terdaftar tidak diberi izin pengiriman; registrasi publik dan broadcast tetap OFF. Customer Platform authority, Member hanya projection client via same-origin API.
- Exact active release `20260929T093800Z-e428b20-r0u`: backend `e428b20a2c104085ee75e9b2ccffe79cc20c5542`, Member `c8f180e6108a8fffbf03cfc2c805766251b328e5`, contracts `755ed1dccaf07c3576b6680faf2404f4724669bf`, artifact SHA256 `5c289bd2acb9c5f76312c468d03bd2b85b27b99346f466b06f956a198c79b1cf`. Source lokal committed; push/PR NOT_RUN dan CI_NOT_RUN, Vercel lama tidak disentuh.
- Backend51file, frontend580/580, contract29/29, synthetic API/browser core, native PostgreSQL18.6 empat tahap, immutable review, encrypted production/disposable restore dan schema15->15 tanpa migration baru PASS. Runner correction `43c4bbf5d5cc6b0057891edf67fb94a170ebc1bd` dengan99tests PASS membedakan label identity admission PWA dari batas delivery backend, bukan bypass. Switch pertama auto-rollback karena mismatch label; koreksi exact, guarded rollback/database-preserved dan reactivation PASS. Final switch1.931detik, active backup/restore serta customer/member/public monitor PASS.
- Authenticated real Owner final browser PASS: login password-only, session reload, consent existing, read-only summary/directory/audit, CSRF/closed-business denial, Overview/Members/Audit320/360/375/390/430/1440, 200%text, reduced motion, keyboard/focus dan Axe. [Owner](https://app.sagamember.site/owner), [Member](https://app.sagamember.site/member). `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / IN_PROGRESS / BUSINESS_READY=false`. Member OTP delivery/code verification dan authenticated Member/iPhone PWA masih OPEN; konfigurasi aktif bukan bukti email delivered. Reward/quest/POS/Book/Google/Push/payment/hardware tetap OFF. Offsite restore/business acceptance terpisah. Histori sebelumnya tidak menjadi status live.


## 2026-09-29 — Saga Member core aktif; acceptance mobile masih terbuka

- `CONFIRMED`; strategi dan eksekusi atas permintaan Andreas. Before Owner hanya akses keamanan inti -> after dashboard read-only Overview/Members/Audit tersedia, Member core self-service server-owned diaktifkan untuk sesi yang sah. [Owner](https://app.sagamember.site/owner) dan [Member](https://app.sagamember.site/member) memakai same-origin API; Customer Platform tetap authority. Tidak memasukkan Wave3 yang belum diterima atau membuka provider.
- Exact active release `20260929T072700Z-a7b5756-r0u`: backend `a7b5756d8c690aa8102680101fc1905be10ca678`, Member `2e49f5cea9e7f4b9f64b701a26a1f1e87f5a17c8`, contracts `755ed1dccaf07c3576b6680faf2404f4724669bf`, artifact SHA256 `28a645cf067a25cae31aa9927bc5432e0fe75741d0d9e62a435b71cdb31d17f3`. Source lokal committed; push/PR NOT_RUN dan CI_NOT_RUN untuk menghindari trigger Vercel lama yang belum terverifikasi. Knowledge dipush terpisah; bukan CI/source push aplikasi.
- Backend51file/contract29/additive compatibility/artifact review PASS. Native PostgreSQL18.6 empat tahap, encrypted production backup/disposable restore, schema15->15 tanpa migration baru, genuine Owner proof, actual rollback/database-preserved dan final activation PASS. Routing maintenance existing dipakai kembali secara exact, bukan ditambah duplikat; runner `311ac1f375f99dbd0cfeb0c0ccf0f35c5eab04b3`,123Python tests PASS. Final switch2.427detik; monitor/customer/member/public, timers dan active backup/restore PASS.
- Authenticated Owner functional probe: password-only login/reload, consent yang sudah diterima, summary/directory/audit200, closed business503, CSRF denial dan Axe0 PASS; logout dilakukan. **Full browser acceptance NOT_PASS**: dashboard390px memiliki document476px akibat intrinsic sizing header/toolbar/grid. UAT helper `cda45a81c103e83e17730155382b5b0b462f5374` terikat exact frontend, checkpoint setelah dua koreksi; bukan full authenticated UAT PASS. Next: satu slice perbaikan sizing Owner, red-green320–430/1440 dan200%text, lalu rilis frontend exact serta scoped UAT ulang.
- `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / IN_PROGRESS / BUSINESS_READY=false` hanya untuk core. account/ownerRead/memberLogin/memberCore ON; emailOtp dan provider OFF berarti login OTP Member baru belum tersedia. Authenticated real Member/iPhone PWA, independent offsite restore dan business acceptance OPEN. Reward/quest, POS/Book consumer, Google/Push, payment/hardware dan registrasi publik tetap OFF; seluruh-wave completion tidak diklaim. Tidak mengubah password, menerima consent otomatis, mengoreksi saldo/data customer atau mengaktifkan provider.


## 2026-09-29 — Wave 5 / S9: recovery dan regresi kandidat lokal

- `CONFIRMED`; permintaan Andreas lanjut Wave5. Backend `5ba980f70baca4514b9c1c9a39f525387f02d743` pada `codex/member-wave5-recovery`, Member bersih `2e49f5cea9e7f4b9f64b701a26a1f1e87f5a17c8`, contracts tetap `2635a52ac28f7b996bf21b0565c0fa3a940a4ce9`. Before recovery belum dijamin all-or-nothing -> after snapshot divalidasi lengkap sebelum mengganti state; compatibility legacy tetap. Tidak mengambil perubahan Wave3 yang belum diterima; tidak ada perubahan client, migration atau dependency.
- Bukti source lokal: focused recovery3/3 red-green, full backend51file dan check PASS; backup whole-platform terenkripsi dipulihkan ke database disposable embedded PostgreSQL/PGlite dan restart, kesamaan state/idempotency/replay protection PASS. Browser API/proxy synthetic Owner+Member core PASS termasuk320–430px, 200%text, reduced motion, focus, Axe, offline/stale/retry. Source migration15->15 byte-identical. Bukan native production PostgreSQL, backup production/offsite, physical artifact rollback atau authenticated production/iPhone UAT.
- `LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / CI_NOT_RUN / BUSINESS_READY=false`; Wave5 keseluruhan `IN_PROGRESS`. Source commit lokal, push/PR/deploy NOT_RUN. Monitor read-only29September12:38WIB healthy pada core-only `20260929T032900Z-3e43ee8-r0u`, bukan kandidat Wave5. Wave3 reward/quest browser dan operator publish, Wave4 POS/Google/Push serta Book consumer UAT tetap OPEN; provider/payment/hardware OFF. Next: tutup acceptance lintas-wave, freeze satu pasangan lengkap, immutable artifact dan native target-bound recovery/rollback, lalu guarded release serta genuine Owner/Member UAT. Knowledge disinkronkan terpisah dari source tanpa mengubah checkout canonical yang dirty.


## 2026-09-29 — Wave 4 / S7: keandalan handoff Saga Book, lokal saja

- `CONFIRMED`; atas permintaan Andreas lanjut Wave4. Customer Platform source `a3c356aea3b1c77a795b2aecdf95411344e2a6c6`, branch `codex/member-wave4-book-handoff`, berbasis Wave2 tanpa mengambil perubahan Wave3 yang belum diterima. Handoff Member mengikuti identity/scope/return path Platform, validasi waktu/tujuan dan single-use bertahan setelah restart. Saga Book tetap authority booking; handoff tidak membuat booking, payment atau Points.
- Validasi source: 50 file tes backend dan static/migration source checks PASS; focused regression/API/disposable embedded PostgreSQL restart PASS. Bukan native production PostgreSQL, browser/iPhone UAT atau integrasi consumer Saga Book nyata. Tidak ada perubahan frontend, schema, shared-contract pin atau dependency.
- `LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / CI_NOT_RUN / BUSINESS_READY=false`; source commit lokal, belum push/PR/deploy. Monitor read-only 29September12:28WIB PASS untuk core-only release `20260929T032900Z-3e43ee8-r0u`, bukan kandidat Wave4. SagaPOS, SagaBook provider, Google, Push, payment dan hardware tetap OFF.
- Wave4 keseluruhan `IN_PROGRESS`: slice S7 lokal selesai, tetapi consumer contract/return-path UAT dan recovery/release masih OPEN; S6 SagaPOS serta S8 Google/Push belum diselesaikan pada run ini. Wave3 browser acceptance dan operator publish masih OPEN, tidak diklaim selesai atau dimasukkan kandidat ini. Consumer Saga Book harus memakai tenant/audience eksplisit sebelum aktivasi; pengujian provider nyata memerlukan otorisasi/UAT khusus. File knowledge terdampak: Product/Dossier/Changelog Saga Platform, Portfolio, Master, root Changelog, Sync Status dan Gaps.


## 2026-09-29 — Wave 2 / S3 Member inti: local validated, belum deploy

- `CONFIRMED`; Andreas meminta lanjut Wave2. Source backend `e9ecc3d135ab79603a266c9517961a7999981144`, Member `2e49f5cea9e7f4b9f64b701a26a1f1e87f5a17c8`, di atas Wave1; shared contracts tetap `2635a52ac28f7b996bf21b0565c0fa3a940a4ce9`. Before self-service ditolak atau hanya mengubah browser -> after explicit memberCore, profil/undo dan preferensi versioned, Inbox read/deep-link/read-all tersimpan, privacy request EXPORT/CORRECTION/DELETION retry-safe; Home/ledger/Pass tetap proyeksi Platform. Permintaan penghapusan tidak langsung menghapus akun.
- Backend49berkas dan frontend580/580 serta check PASS. Actual synthetic API/proxy/browser: sim OTP existing, consent, profile/undo, failure+reload preferences, Inbox persistence, privacy ambiguous retry tanpa duplikasi, masked Pass/focus, cursor20+5, offline stale/recovery, 320/360/375/390/430, root text200%, reduced motion, Axe serious/critical0 pada layar yang diuji; saldo/XP tidak berubah. Embedded PostgreSQL restore/restart PASS; migration15->15 byte-identical. Bukan native PostgreSQL production/iPhone PWA atau authenticated production UAT.
- `LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / CI_NOT_RUN / BUSINESS_READY=false`; source branch codex/member-wave2-core dan codex/member-wave2-core-ui belum push/PR. Production tetap core-only `20260929T032900Z-3e43ee8-r0u` (read-only monitor29September11:41WIB PASS), bukan kandidat Wave1/2. Tidak ada schema/backfill, mutasi data production, email nyata, deploy atau activation dari run ini.
- OPEN: runner dan immutable artifact harus mengikat pasangan Wave1+2, backup terenkripsi/disposable restore, native recovery/rollback, target migration journal, genuine Owner dan authenticated UAT kandidat. Real existing Member OTP tetap membutuhkan otorisasi provider/UAT khusus. Reward/quest/SagaPOS/SagaBook/Google/Push/payment/hardware tidak ikut dibuka. Wave2 implementation milestone selesai lokal; operational delivery masih IN_PROGRESS. Knowledge dipisahkan dari source melalui checkout bersih; checkout canonical yang dirty dipertahankan.

## 2026-09-29 — Wave 1 Member/Owner: slice lokal tervalidasi, belum deploy

`CONFIRMED`: backend `34535d9edc9159436b93edadad3295491f7105c9` dan Member `28ec581ce30f3bc94842bac4c1374b003b3760a1`, contracts tetap `2635a52ac28f7b996bf21b0565c0fa3a940a4ce9`. Sebelum Owner berhenti di akses inti dan Member existing terikat registrasi/pilot; sesudah explicit Owner read-only dan existing-only login terimplementasi. Registry organisasi hasil restore tidak mengarang link outlet/tenant atau izin koreksi saldo; Member tidak menjadi Owner dan akun baru tidak dibuat.

Backend 48 berkas tes, frontend 577/577, check, embedded PostgreSQL restart/restore, source migration15->15 byte-identical, dan browser API/proxy nyata dengan identitas sintetis PASS. Owner search/cursor/detail/audit, enam lebar320–1440, Member OTP simulator/consent/reload/logout-all serta Axe serious/critical pada halaman yang diuji lulus. Bukan native PostgreSQL production, native iPhone PWA, full offline/accessibility matrix atau authenticated production UAT.

`LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / CI_NOT_RUN / BUSINESS_READY=false`; source push/PR belum dilakukan. Monitor read-only 29September11:31WIB: active core-only `20260929T032900Z-3e43ee8-r0u`, backend `3e43ee82bc4e000c90157316363292b3de329c9b`, Member `e611619f05724f1458e0b235637faf69cc7d62ff`, account available; business admission/registrasi publik false, provider eksternal OFF. Snapshot recovery lama di bawah bukan status live sekarang. Tidak ada deploy, schema/backfill, perubahan saldo atau pengiriman email dari Wave1.

OPEN: runner/artifact harus diikat pasangan Wave1 dan izin ownerRead; backup terenkripsi/disposable restore/rollback serta genuine Owner UAT kandidat baru. Member real OTP memerlukan otorisasi provider dan UAT terkontrol terpisah. Wave1 IN_PROGRESS; tidak membuka wave bisnis lain atau mengklaim semua fitur aktif.

## 2026-09-29 — Saga Member: runner produksi diperbaiki, aplikasi belum diganti

- `CONFIRMED / PRODUCTION_TOOLING_APPLIED_ONLY`: runner source `9be3adcd31bb650369ead9f8f401a130edc935e9` / tree `aba2787a58fae5321bd571c48c326d66d8347364` memperbaiki pencocokan mode runtime historis pada jalur recovery, tanpa mengubah expiry, verifikasi Owner, binding rilis lain atau provider OFF. Audit source/package independen: 117/117 tes Python PASS, termasuk suite runner91 dan focused5 sebagai subset, bukan tes tambahan.
- Pemasangan runner saja pada 06.16 WIB dan penutupan proses pada 06.18 WIB diterima independen: helper tetap, runner lama diarsipkan, natural exit0 dan lock/proses/file descriptor terkait bersih. Metadata kandidat kemudian berhasil menjadi `PREFLIGHTED` pada 06.23–06.25 WIB. Ini persiapan recovery, bukan penggantian aplikasi atau bukti Owner terbaru.
- Pada bukti retarget tersebut, aplikasi current masih backend `cb51362a67c1193c894f4a7e467fce2408a2b1d3` / frontend `33b3524629cf7eb1b7ad640473d92190aed26353`; kandidat backend `71b2618ff1814ab333c8e69f8b57d30fa737af33` / frontend `5c1bd92d0eef55cc5bc53e726fd05b9bd826579d` belum deploy/aktif. Hasil PostgreSQL18 private empat tahap pada kandidat/helper tidak berubah tetap scoped, bukan backup produksi atau run ulang pada runner baru.
- OPEN: backup terenkripsi dan restore produksi disposable, genuine Owner proof terbaru, penggantian aplikasi serta auth-core UAT. `IMPLEMENTED_NOT_DEPLOYED / CI_NOT_RUN / BUSINESS_READY=false` untuk kandidat aplikasi; provider/payment dan data bisnis tidak diaktifkan. Snapshot lama di bawah dipertahankan, bukan status live baru.

## 2026-09-28 — Saga Member: paket dan recovery nonproduction terverifikasi

- `CONFIRMED / VERIFIED_NON_PRODUCTION_PACKAGE_AND_RECOVERY / READY_FOR_RELEASE_LEAD_AUTHORIZATION`: immutable package SHA256 `48e9ec58ea01f07fc137cbc25ca8e1f3837acbe80dbc768a96fe6e0d22c53e00`,22453283bytes. Exact four-source: Member `c40d18094eacae3555f6689c5dc30dc718500787`, runner `783e6e286cbfde5fdf5e0c1e50e29dde56de1db7`, Platform `8b1e8fefdbd32c08835764f78c95f65d0d21c718`, contracts `755ed1dccaf07c3576b6680faf2404f4724669bf`. Physical artifact/source binding diterima QA independen.
- Dua restricted extracts cocok inventory1583entri. Synthetic PGlite tiga tahap dan actual PostgreSQL18.6 tiga tahap backup/restore/forward compatibility lulus; original natural terminal0/dualEOF/scoped cleanup diterima. Synthetic dan native tetap bukti terpisah, bukan production backup atau pengujian login/UAT.
- **IMPLEMENTED_NOT_DEPLOYED / BUSINESS_READY=false.** Jendela/otorisasi recovery production Member masih pending; belum prepare/retarget/restart/renew/provider/activation. Snapshot lama package-pending digantikan untuk gate nonproduction ini saja; availability production belum diverifikasi ulang. Source Member tetap SKIP_GITHUB/CI_NOT_RUN. Next: Release Lead menerima handoff dan keputusan Owner window, lalu fresh target/recovery/release gates.

## Histori 2026-09-28 — Saga Member: containment expiry dan maintenance tervalidasi lokal

- `CONFIRMED`: source Member lokal `c40d18094eacae3555f6689c5dc30dc718500787` dan runner `783e6e286cbfde5fdf5e0c1e50e29dde56de1db7` diterima QA source. Status `LOCAL_VALIDATED / SOURCE_QUALIFIED / IMPLEMENTED_NOT_DEPLOYED / CI_NOT_RUN / BUSINESS_READY=false`.
- Source kini memakai exit78 untuk expiry dengan kebijakan service yang mencegah restart berulang pada kondisi itu. Halaman maintenance disiapkan untuk dokumen Member; API tetap JSON503, service worker dan runtime config tetap respons503 terpisah, dengan no-store dan header server yang sudah ada dipertahankan.
- Validasi lokal: Member571/571 dan runner98/98. Ini tidak membuktikan pemulihan layanan produksi. Pemeriksaan HTTP28September masih app502/API503; paket lama tidak menjadi kandidat baru untuk pasangan commit ini.
- Next gate: keputusan Owner untuk jendela pilot/recovery baru, paket immutable baru, fresh recovery/release gates dan acceptance operasional. Push source Member, PR dan hosted CI tetap tidak dijalankan sesuai SKIP_GITHUB; sinkronisasi knowledge terpisah.

## 2026-09-22 — Saga Member ↔ Saga Platform projection aktif dan sehat

- `CONFIRMED`, cut-off 2026-09-22 07:10 UTC: Saga Member release `20260922T070500Z-cb51362-r0u` aktif pada [Member](https://app.sagamember.site/member) dan [Owner](https://app.sagamember.site/owner), sementara Saga Platform release `20260922060607-aeb17ba` aktif pada [console produk Saga Member](https://platform.sagasuper.tech/products/sagamember).
- Customer Platform tetap authority untuk identitas, loyalty, dan ledger. Saga Member hanya mengirim metadata readiness/capability minimum ke Saga Platform melalui kontrak HMAC bertanda tangan; tidak ada pemindahan authority account, Points, reward, atau transaksi.
- Jalur outbound tetap deny-by-default dan hanya membuka satu host Saga Platform yang telah ditinjau. ACK terbaru menutup insiden pengiriman lama yang sudah tersupersesi, sehingga Owner menampilkan status integrasi `HEALTHY` dengan nol isu terbuka dan Platform menyimpan proyeksi terbaru yang sehat.
- Backend 47 file test, frontend 566/566, contracts 20/20, Platform adapter 14 test/65 assertion, browser multi-viewport, dependency/security scan, encrypted backup/disposable restore, actual rollback rehearsal, activation, active backup, monitor, dan authenticated Owner UAT PASS.
- Provenance: backend `cb51362a67c1193c894f4a7e467fce2408a2b1d3`, frontend `33b3524629cf7eb1b7ad640473d92190aed26353`, contracts `2635a52ac28f7b996bf21b0565c0fa3a940a4ce9`, Platform `aeb17ba9316252a6b2de0357cdcad6f7bd184589`, artifact Member `907d522233b55eba176e8378051614e18f34c001dc160e381d99e97311ec3205`.
- Delivery `SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / AUTHENTICATED_OWNER_TECHNICAL_UAT_PASS / PLATFORM_PROJECTION_HEALTHY / BUSINESS_READY=false`. Payment, hardware, independent offsite restore, dan business/operator acceptance tetap gate terpisah.

## 2026-09-22 — Saga Member Wave 7 recovery console aktif

- `CONFIRMED`, cut-off 2026-09-22 04:39 UTC: release `20260922T043720Z-fa5ce30-r0u` aktif di [Owner](https://app.sagamember.site/owner) dan [Member](https://app.sagamember.site/member), dengan Customer Platform `fa5ce3038e749bbe3153d88b9c10d2244075cb82`, Member `23bd2bb16c66cca82e9a2faae8ef53b08ddc41a3`, dan shared contracts `2930b1b3db2774482e17341d83677029e86cbf95`.
- Owner Operations kini menampilkan riwayat event terproses/gagal yang dapat difilter serta replay dead-letter yang scope-aware. Replay wajib memakai alasan, referensi bukti, dan idempotency; payload atau bukti mentah tidak dipublikasikan ke UI.
- Reward dan Quest menampilkan state workflow, aksi yang diizinkan, dan blocker lifecycle secara eksplisit. Wave ini tidak membuka bypass maker-checker, step-up, terms, payment, hardware, atau editor Tier mutable.
- Backend 46 file test, focused 24/24, frontend 566/566, browser acceptance empat viewport, runner 60/60, dependency audit nol, synthetic forward compatibility, encrypted backup/disposable restore, actual rollback rehearsal, final activation, authenticated Owner UAT, monitor, timer, dan active backup PASS. Rollback awal menemukan mismatch policy public predecessor; kandidat dikembalikan ke release lama, runner diperbaiki dan diuji, lalu fresh state/recovery chain dipromosikan.
- Status `SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / AUTHENTICATED_OWNER_TECHNICAL_UAT_PASS / BUSINESS_READY=false`. Replay event bisnis nyata, acceptance operator, independent offsite restore, dan efek eksternal payment/hardware tetap gate terpisah.

## 2026-09-21 — Saga Member onboarding density dan motion aktif

- `CONFIRMED`, cut-off 2026-09-21 13:55 UTC: release `20260921T134857Z-f0ab22a-r0u` aktif di [Member](https://app.sagamember.site/member) dengan Customer Platform `f0ab22a719bf98dc5c4d835203960e7d3ef8e84c`, Member `657a482f511edb9d71d012342102fffc0ec4eb31`, dan shared contracts `2930b1b3db2774482e17341d83677029e86cbf95`.
- Onboarding tetap mobile-first tetapi kini lebih padat: chrome disesuaikan per layar, ruang kosong berlebih dihapus, minat memakai baris ikon Feather, kartu Member mengikuti rasio CR80, dan motion dibatasi pada transform/opacity 120–180 ms dengan `prefers-reduced-motion`.
- Frontend 561/561 dan visual production 12 state pada delapan viewport lulus dengan overflow horizontal nol serta Axe nol pelanggaran. Artifact immutable, dependency/security scan, backup/restore, actual rollback rehearsal, final activation, active backup, monitor, dan public health PASS; 14 migrasi tidak berubah dan tidak ada mutasi database.
- Sesuai instruksi eksplisit Andreas, Bitwarden dilewati hanya untuk rilis UI ini; credential/provider/auth tidak diubah dan authenticated Owner UAT tidak dijalankan ulang. Public registration tetap OFF, provider tetap internal-allowlist-only, dan `BUSINESS_READY=false` sampai UAT akun/perangkat nyata, callback Google/OTP, serta acceptance bisnis selesai.

## 2026-09-21 — Saga Member UI/UX handoff fidelity aktif

- `CONFIRMED`, cut-off 2026-09-21 09:33 UTC: release `20260921T092500Z-f0ab22a-r0u` aktif di [Member](https://app.sagamember.site/member) dengan Customer Platform `f0ab22a719bf98dc5c4d835203960e7d3ef8e84c`, Member `628bbd8b6051c53ce3af9a80af7a689e4ccb025c`, dan shared contracts `2930b1b3db2774482e17341d83677029e86cbf95`.
- Dua belas state onboarding kini mengikuti handoff visual final: welcome, email, OTP, error, profil, minat, notifikasi, aktivasi, kartu, benefit, dan completion. Copy, aset, spacing, typography, kontrol 52/56 px, safe area, reduced motion, serta ikon Feather dikunci dalam satu kontrak UI mobile-first.
- Data tier, Points, XP, member code, dan masa reward tetap berasal dari Customer Platform; Member hanya menampilkan proyeksi. Member code ditampilkan sementara selama 60 detik, request API dibatasi 12 detik, dan event onboarding tidak mencatat PII.
- Frontend 561/561, 12 state pada delapan konfigurasi viewport, Axe nol pelanggaran, overflow nol, immutable artifact, backup/disposable restore, rollback rehearsal aktual, final activation, active backup, monitor, serta authenticated Owner technical UAT lulus.
- Public registration dan auto-provisioning tetap OFF. Payment/gateway, Push delivery, NFC, printer, hardware, real-device acceptance, independent offsite restore, dan business acceptance tetap terpisah. Status `SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / AUTHENTICATED_OWNER_TECHNICAL_UAT_PASS / BUSINESS_READY=false`.

## 2026-09-21 — Saga Member onboarding handoff v1 aktif

- `CONFIRMED`, cut-off 2026-09-21 08:07 UTC: release `20260921T080154Z-f0ab22a-r0u` aktif di [Member](https://app.sagamember.site/member) dengan Customer Platform `f0ab22a719bf98dc5c4d835203960e7d3ef8e84c`, Member `7d00530d08fadaa5ad61fe81c40978393caf02fc`, dan shared contracts `2930b1b3db2774482e17341d83677029e86cbf95`.
- Flow mobile-first mencakup welcome, email, OTP, error OTP, profil, minat, primer notifikasi, aktivasi, kartu digital, benefit, dan completion. Profil, pilihan minat, keputusan notifikasi, serta progres onboarding disimpan server-side dan dapat dilanjutkan setelah sesi terputus.
- Visual production pada 320, 390, dan 1440 px lulus tanpa overflow, error browser, atau pelanggaran Axe critical/serious. Full frontend 558/558, backend 43 isolated files, E2E terintegrasi, immutable artifact, backup/disposable restore, actual rollback rehearsal, final activation, monitor, database health, dan authenticated Owner login lulus.
- Public registration dan auto-provisioning tetap OFF. Flow ini tersedia untuk akun internal yang telah diprovision; payment/gateway, Push delivery, NFC, printer, hardware, independent offsite restore, dan business acceptance tetap terpisah. Status `SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / AUTHENTICATED_OWNER_TECHNICAL_UAT_PASS / BUSINESS_READY=false`.

## 2026-09-21 — Login Google Saga Member aktif untuk Owner internal

- `CONFIRMED`, cut-off 2026-09-21 07:17 UTC: release `20260921T071505Z-b8d24e3-r0u` aktif di [Member](https://app.sagamember.site/member) dengan Customer Platform `b8d24e322bd47425822e6dff0b0140c58652287d`, Member `0de0b9c3204df3da43fd9605d5ec3a445935379e`, dan shared contracts `2930b1b3db2774482e17341d83677029e86cbf95`.
- Tombol `Masuk dengan Google` memakai Authorization Code + PKCE, `state`, `nonce`, redirect resmi, serta cookie sementara `HttpOnly`, `Secure`, dan `SameSite=Lax`. Provider hanya menerima akun Google yang sudah terikat pada cohort Owner internal; public registration dan auto-provisioning akun baru tetap OFF.
- Kandidat awal ditolak monitor karena health flag OIDC salah dan otomatis rollback. Kandidat pengganti memakai source serta artifact baru; backup/disposable restore, actual rollback rehearsal, final activation, monitor, timer, active backup, login Owner lama, dan public OAuth-start contract seluruhnya PASS.
- Delivery `SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / GOOGLE_OIDC_INTERNAL_OWNER_ACTIVE / AUTHENTICATED_GOOGLE_CALLBACK_UAT_PENDING / BUSINESS_READY=false`. Andreas masih perlu memilih akun Google pada consent screen untuk menutup UAT callback end-to-end; payment/gateway, Push, NFC, printer, hardware, public registration, dan independent offsite restore tetap gate terpisah.

## 2026-09-21 — Provider SagaPOS dan email OTP Saga Member aktif

- `CONFIRMED`, cut-off 2026-09-21 05:10 UTC: release `20260921T050306Z-421e461-r0u` aktif di [Member](https://app.sagamember.site/member) dan [Owner](https://app.sagamember.site/owner), dengan Customer Platform `421e46143124a450bad8bee480cea6b622bdb20b`, Member `35e348c32a1fa230deffef984105bf15fbcdfdae`, dan shared contracts `2930b1b3db2774482e17341d83677029e86cbf95`.
- SagaPOS memakai machine credential terikat dan capability-scoped untuk lookup Member, quote benefit, commerce write, dan reward write. Health, credential binding, serta provider lookup UAT lulus tanpa membuat transaksi sintetis.
- Email OTP melalui Resend aktif untuk allowlist internal; request production diterima dan pesan terbaru berstatus delivered. Public registration tetap OFF. Gmail dapat dipakai sebagai alamat email OTP, tetapi Google OAuth atau tombol `Masuk dengan Google` tetap OFF karena OAuth Client ID/Secret belum tersedia.
- Immutable artifact `d9abaf09c14429a52502eb3df62726a018dd1756bc9c8c07b5216fde38822399`, 14 migrasi tanpa perubahan schema, encrypted backup/disposable restore, actual rollback rehearsal, final activation, health/monitor, dan active backup PASS. Egress email tetap deny-by-default dengan allowlist jaringan provider terbatas.
- Delivery `SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / EMAIL_OTP_DELIVERY_PASS / SAGAPOS_PROVIDER_UAT_PASS / PILOT_ACTIVE / BUSINESS_READY=false`. Verifikasi kode OTP terbaru oleh Owner, Google OAuth, payment/gateway, Push, NFC, printer, hardware, independent offsite restore, dan business UAT tetap gate terpisah.

## 2026-09-21 — Saga Member dan Customer Platform terintegrasi pada production R0

- `CONFIRMED`, cut-off 2026-09-21 03:04 UTC: [Member](https://app.sagamember.site/member) dan [Owner](https://app.sagamember.site/owner) aktif pada release `20260921T025500Z-453db12-r0u`; Customer Platform `453db12b3756150b7f194f8dd12b5e2baa2f3ae6`, Member `da8cfcce2145fb6a498d2173eb7889e8be9b6c57`, dan kontrak bersama `2930b1b3db2774482e17341d83677029e86cbf95`.
- Customer Platform tetap authority. Member menjadi projection client melalui 28 operasi Member Session yang dibagi bersama. Account, privacy, reward, quest, Saga Card, dan SagaBook aktif pada pilot internal; public registration, email OTP, Push, gateway/payment, NFC, printer, dan hardware tetap OFF.
- PostgreSQL memuat 14 migrasi terverifikasi. Exact artifact `0410fb2a0d173adcbf2ed598b5675bb5c65a8d50811f83dea008a57c2cb7fb2f`, encrypted backup/disposable restore, switch, actual rollback rehearsal, reactivation, monitor, timer, dan active backup PASS.
- Authenticated Owner technical UAT melalui domain publik PASS untuk login Bitwarden in-memory, secure cookie, reload sesi, scope/CSRF containment, mobile/desktop, accessibility, dan logout. Consent sudah tercatat sebelumnya dan tidak dikirim ulang oleh automation.
- Status `SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / AUTHENTICATED_OWNER_TECHNICAL_UAT_PASS / PILOT_ACTIVE / BUSINESS_READY=false`. Integrasi provider SagaPOS nyata, payment, hardware, business UAT, dan independent offsite restore tetap gate terpisah.

## 2026-09-10 — Saga Member fresh guarded production release

- `CONFIRMED`, cut-off 2026-09-10 03:45 UTC: [Owner](https://app.sagamember.site/owner) dan [Member](https://app.sagamember.site/) aktif pada release `20260910T034155Z-f7e0a50-r0u`; Customer Platform `f7e0a50bf64164c034c39de24cb364fa898f43b0`, Member `e53fea930dec88411d8c8147c6a3530086f991d6`.
- Fresh immutable artifact, production dependency audit nol, encrypted backup/disposable restore, tujuh migration byte-identical, switch rehearsal, actual rollback, final activation, monitor, dan post-UAT active backup seluruhnya PASS. Failed candidate sebelumnya dipertahankan terpisah dan tidak dipakai ulang.
- Authenticated Owner technical UAT PASS untuk secure cookie, session reload, scoped dashboard, CSRF dan commerce containment, accessibility, mobile/desktop, serta logout. Consent yang sudah tercatat tidak diubah oleh automation.
- Customer Platform tetap authority; Member tetap projection client. Provider email/gateway/Push, payment, machine commit, NFC, printer, dan hardware tetap OFF. Status `LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / AUTHENTICATED_OWNER_UAT_PASS / PILOT_ACTIVE / BUSINESS_READY=false`; business/physical UAT tetap terpisah.

## 2026-09-08 — Saga Member R0 Owner pilot final production release

- `CONFIRMED`, cut-off 2026-09-08 13:41:46 UTC: [Owner](https://app.sagamember.site/owner) dan [Member](https://app.sagamember.site/) aktif pada release `20260908T132140Z-f7e0a50-r0u`; backend `f7e0a50bf64164c034c39de24cb364fa898f43b0`, frontend `6cbddfb27df1e0bb9a02959621b780f74a1fb28a`.
- Customer Platform tetap authority PostgreSQL/account/privacy/reward; Member tetap projection client. Exact manifest, dependency audit nol, encrypted backup plus disposable restore, tujuh migrasi tanpa perubahan schema, atomic switch, actual rollback rehearsal, reactivation, monitor dan backup job seluruhnya PASS.
- Authenticated Owner browser UAT PASS untuk secure cookie, session reload, dashboard, CSRF containment, accessibility serta viewport mobile/desktop. Consent Owner sudah tercatat sebelum UAT final; UAT ini tidak mengirim consent baru dan bukan acceptance bisnis Andreas.
- Reward catalog authoritative masih kosong. Tidak ada synthetic seed; reserve/cancel tetap `PENDING_DATA` sampai satu reward nyata disetujui Owner. Payment/QRIS, provider email/gateway/Push, broadcast/marketing, NFC, printer dan hardware mutation tetap OFF.
- Status `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / AUTHENTICATED_OWNER_TECHNICAL_UAT_PASS / BUSINESS_READY=false`. Rollback menunjuk release R0 sebelumnya; pilot tujuh hari tetap berakhir 2026-09-14T14:08:12.752Z.

## 2026-09-07 — SAGA Member R0 Owner-only di domain asli

- `CONFIRMED`, cut-off 2026-09-07 14:18:33 UTC: [login Owner](https://app.sagamember.site/owner) telah `PRODUCTION_DEPLOYED` dan `PRODUCTION_ACTIVATED` pada Hostinger dengan authoritative Customer Platform API same-origin dan PostgreSQL persistent.
- Release `20260907T140646Z-75d56d5-r0`; backend `75d56d5b4255046a0506cebf5cc6002dec8f69f1`; frontend `8ce4f37d49f0eeeee51664fda0bca7e3f92c6d8e`. Provenance: [laporan rilis source](https://github.com/notyourgas/saga-customer-platform/blob/3842dd412a3140525be17060ee603f4c5f4e08af/docs/PRODUCTION_R0_RELEASE_2026-09-07.md).
- Login Owner nyata menggunakan cookie aman, session, CSRF, consent, RBAC, audit dan dashboard organisasi yang ditentukan server. Customer Platform tetap authoritative; Member hanya projection client. Akun/customer lain tidak diimpor.
- PASS: backend 96 tes, frontend 463 tes, dependency audit nol, tujuh migrasi, encrypted backup lokal dan disposable restore, rollback rehearsal, health/monitoring, serta browser autentikasi same-origin, mobile/desktop dan pemeriksaan accessibility otomatis. Hosted GitHub CI terblokir billing dan **tidak** diklaim PASS; release branches pushed, protected source main tidak di-merge.
- `PILOT_ACTIVE` untuk penggunaan bisnis masih `PENDING_OWNER_FIRST_USE_CONSENT`; `BUSINESS_READY=false`. Owner harus meninjau dan memberi consent sendiri sebelum business UAT dashboard. Pilot tujuh hari berakhir 2026-09-14T14:08:12.752Z; bukti login teknis bukan persetujuan privacy atau acceptance bisnis.
- Payment/QRIS, external commerce/marketing, NFC dan printer tetap OFF. Runtime dibatasi Owner-only snapshot bridge; normalisasi repository skala dan independent offsite recovery belum terverifikasi. Pricing, janji sales, commercial tenant dan aktivasi produk Saga lain tidak berubah.
- Catatan D0, PUBLIC_DUMMY_DEMO dan kandidat lokal sebelumnya tetap riwayat `DEPRECATED` untuk status runtime domain ini; riwayat itu tidak menggantikan snapshot R0 di atas. Tidak ada credential, PII, identifier privat atau raw recovery evidence dalam sinkronisasi ini.


## 2026-09-07 — Customer Platform explicit Owner Member Cohort candidate

- `CONFIRMED` implementation candidate pada exact source `b379b53d3a45ad72586157d258571cf64d05edc0`, PR Customer Platform #9.
- Endpoint read-only Owner Member Cohort menghitung hanya member yang memiliki link konteks terverifikasi eksplisit. Organization total dideduplikasi, sedangkan hasil per outlet/tenant bersifat non-additive dan tidak boleh dijumlahkan lintas scope.
- Owner mengikuti scope organisasinya; Manager hanya exact outlet assigned. Staff, Support, Finance, member session, dan machine connector credential ditolak. Read sukses diaudit dan dipersist sebelum respons.
- Payload hanya memuat jumlah member/link, status lifecycle, Tier, classification, freshness, dan limitations. Member ID, nama, email, Member Code, Points balance, detail booking, transaksi, dan revenue tidak ditampilkan.
- Link writer tetap internal sampai connector identity, approval, rotation/revocation, dan retry contract disahkan. Raw provider reference tidak disimpan; hanya hash bukti. Tidak ada atribusi yang ditebak dari client, balance, booking, atau transaksi.
- Seluruh 20 file test/80 test, focused4, static/migration, dependency audit nol, secret dan diff checks lulus lokal. Hosted CI kembali tidak memulai step karena billing/spending-limit account.
- Delivery `SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; `JOINT_VALIDATED=false`, `STAGING_READY=false`, `PRODUCTION_DEPLOYED=false`, `PRODUCTION_ACTIVATED=false`, dan `BUSINESS_READY=false`.

## 2026-09-07 — Customer Platform scoped Owner Operations Summary candidate

- `CONFIRMED` implementation candidate pada exact source `f7cb9fb75a946d19eb9fc59d6fc3fa5b559179b4`, PR Customer Platform #9.
- Endpoint read-only Owner Operations Summary menyediakan health operasional per organisasi, outlet, atau tenant tanpa memindahkan authority. SagaPOS dan SagaBook tetap menjadi sumber fakta transaksi/booking; Saga Member tetap projection client.
- Kredensial operator terpisah dari machine connector token, di-hash in-memory, digabung dengan assignment RBAC persisted, rate limit, fail-closed scope, dan no-existence-leak. Manager hanya dapat membaca outlet assigned; staff, support, dan finance ditolak pada endpoint ini.
- Payload hanya berisi aggregate topology/device/event/dead-letter/reconciliation/capability, freshness, classification dan limitation flags; tidak memuat data member, saldo, nama, transaksi mentah, booking detail, credential, atau provider data. Audit read sukses persisted dan lolos restart.
- Seluruh 19 file test, static/migration check, dependency audit nol, secret-scan dan diff check lulus lokal. Hosted CI tidak memulai step karena billing/spending-limit account, bukan kegagalan aplikasi.
- Delivery `SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; `JOINT_VALIDATED=false`, `STAGING_READY=false`, `PRODUCTION_DEPLOYED=false`, `PRODUCTION_ACTIVATED=false`, dan `BUSINESS_READY=false`.

## 2026-09-06 — Saga Member notification preference continuity

- Classification: CONFIRMED implementation; PUBLIC_DUMMY_DEMO only, no real account/backend/provider/customer activation and no added service/dependency.
- Profil notification choices now remain during activity refresh and route navigation. Previously refresh silently restored defaults. Native switches, radios and polite status remain mounted during edits rather than replacing the screen. Summary copy explicitly describes a simulation, not actual notification delivery.
- Urungkan perubahan restores the exact last successful edit, including default reset; no-op does not overwrite recovery. Global reset/reload clears it, cancelling reset retains it, and offline demo export reflects current selection. All state remains memory-only.
- High-contrast switch thumbs now use system colors instead of disappearing white-on-white. Native radio-arrow focus uses a cancellable next-frame adjustment when hidden by fixed chrome, without changing focus. Canonical320–430 canvas, self-hosted Jakarta/Feather,44px controls and200% text remain supported.
- Existing Motion13.2.0 MIT bundle unchanged; native switch120ms CSS feedback replaces repeated preview fades, reduced motion final-state. Gzip net+791B across app/UI/model/existing Inbox CSS, no new stylesheet layer or dependency.
- Source2359899268ecd31a9400fbcd33fab0ed0278eec5, PR81. Full local PASS338 units including24 new, focused86 browser checks, additional keyboard55 checks and exact-baseline offline PWA upgrade/recovery. Dependency audit0; diff/secret-pattern checks and synthetic diagnostic redaction passed.
- Final CPU4x synthetic switch dispatch20 samples per phase: baseline max33.1ms, candidate max2ms;20/20 inputs retained vs0/20. Handler only, not field INP. Matching verified public gzip with CPU4x/150ms/1.6Mbps gave three cold candidate document LCP samples2.048/2.052/2.248s, CLS0; baseline2.108/2.044/2.116s. Document LCP refers to Beranda startup, not settings SPA LCP; no LCP improvement claim. Initial uncompressed local stress exceeded4s and was not equivalent to public encoding; evidence retained.
- Delivery: IMPLEMENTED_NOT_DEPLOYED. PR81 merged to canonical main6549e1131b9354cddfa9bdbac90dac7dc924d132; source tree matches candidate2359899. Exact PR CI34001736560 PASS; main CI34002178122 could not start because hosted CI execution is account-restricted (zero test steps), not a failed application test. No retry loop, paid capacity, gate bypass, Preview deployment or production promotion. Resume exact-main CI after CI capacity is restored, then Preview/public UAT. Prior healthy Production dpl_J1C5cmm16JPLYSBanwtHNAYSaiEH remains unchanged. Physical devices/native screen readers/field vitals/comprehensive monitoring remain unverified.
- Research: [W3C switch pattern](https://www.w3.org/WAI/ARIA/apg/patterns/switch/), [status messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html), and [MDN forced colors](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/forced-colors) informed stable native controls, mounted feedback and system colors. Heuristic/synthetic review, not a real-user survey. Other Saga products unchanged.


## 2026-09-06 — Saga Member Inbox read recovery

- Classification: CONFIRMED. Scope PUBLIC_DUMMY_DEMO only. No real account, backend, payment, Push/provider, customer or device activation; no new service or dependency.
- Inbox now offers Urungkan after Tandai semua dibaca. Only the originally unread messages are restored; later explicitly opened messages are excluded, and previously read messages stay read. Recovery is memory-only, with no expiry timer, and reset/reload clears it.
- Browser Back restores the message focus when visible or the selected filter when the newly read message is hidden. Counts stay consistent after remount: the old Studio view showed6 while displaying2; it now shows2 of6. Bulk actions keep the DOM/live status mounted instead of losing focus to the page.
- Demo Inbox no longer aliases the reset fixture: old mark-all then reset left0 unread; reset now restores3 initial unread. Refresh retains local read state. No real notification is sent or changed.
- Message title/body wrap fully; typography is14px title,13px body,12px metadata. At200% text, recovery controls scroll only enough to remain above navigation; returning from the last unread message also brings the fallback filter into the visible rail and viewport. Canonical320–430 mobile canvas, self-hosted Plus Jakarta Sans, Feather and warm palette retained.
- Existing Motion13.2.0 MIT bundle unchanged. Inbox filter uses transform-only140ms, maximum5 rows and cancellation of prior filter motion; eight rapid-filter samples showed no instantaneous or settled serious contrast finding after removing text fades. Reduced motion remains final-state. Gzip deltas: app+1175B, memberUI+14B, existing Inbox CSS+122B; no new stylesheet layer.
- Source candidate3cb56a143c934e11c0d010b4cb2526e95fe35c07, PR80. Full local suite PASS with314 units including20 new, focused86 browser checks across five widths/both motion modes plus touch, reset/reload, offline and forced colors. CPU4x synthetic mark/undo handler20 samples max12.8ms; not field INP/LCP or physical-device/native-screen-reader certification. Dependency audit0 and diff/secret-pattern checks passed.
- Delivery: SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED. PR80 merged to canonical mainfb8732241a2c35033afce07ce13abfe80bcd27c7; exact PR CI33998989893 and main CI33999378160 PASS. Preview dpl_2uqNyBccehi7rZpQV4MSE43YEWpu READY and six remote UAT suites PASS. Production dpl_J1C5cmm16JPLYSBanwtHNAYSaiEH READY at the unchanged https://saga-member-platform.vercel.app, deployed2026-09-06 06:56 WIB; static build output2s. All19 public artifact hashes match canonical source and all six public UAT suites PASS (Inbox86, Activity83, bootstrap91, carousel80, motion14, navigation38). Exact-deployment last-hour error-log query returned0 records; this is not comprehensive monitoring or verified drains. Rollback target remains prior Ready dpl_6VUq3tMsuXcwY9tRPkip3DvWhQuN; rollback not executed. No business readiness or real-service activation claim.
- Research: [W3C status messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) and [focus order](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html) informed mounted feedback and focus recovery. Heuristic/synthetic review, not a user survey. Other Saga products unchanged.


## 2026-09-06 — Saga Member searchable Points history

- Classification: CONFIRMED. Scope remains PUBLIC_DUMMY_DEMO, no real account/backend/provider/payment/customer activation and no added service cost.
- Activity now searches example entries by title, Coffee/Studio/reward source, status and displayed date, intersected with the existing direction filters. Bounded80-character Unicode-normalized word search is local to the tab/history; the query is not sent to a server or added to demo exports.
- Results retain original detail indices; query/filter/count survive Back/Forward and refresh. Clear search retains direction; empty-state Tampilkan semua resets both. Balance128 and all-history totals are unchanged and explicitly distinguished from filtered results.
- Accessibility deepening: stable heading names the ledger even when empty; IME composition suppresses pending announcements; refresh restores focus/reading position. At320px/200% text, the prior public page overflowed15px and truncated7 activity titles; candidate layout has0 overflow and0 clipped titles at320/390px. Input min48px, clear44px, existing mobile-only canvas and Plus Jakarta Sans retained.
- Typing animates no rows; explicit filtering/reset animates at most five distinct rows, reduced-motion final state. Existing Motion13.2.0 MIT bundle unchanged; CSS/native input suffice. No added dependencies, dependency audit0. Normalized gzip deltas: app+573B, member UI+255B, experience model+120B, existing ledger CSS+481B; no new stylesheet layer.
- Source candidate ea3ea3ced1752ad40e18ea5255ce2ed94ccd3f09, PR79. Focused83 checks passed across five widths/both motion settings, detail/history/refresh/empty/IME/Unicode/long input, native touch, cached offline search, axe and200% text. CPU4x synthetic input handler samples3.6–9.7ms; initial lab CLS0–0.00014. These are not field INP/LCP or physical-device/assistive-technology certification.
- Delivery verified: full local suite passed294 unit tests and all browser acceptance; one earlier full regression used the superseded result-count copy and its assertion was corrected without relaxing row/detail checks. Exact PR CI33995734267 passed; canonical main3e73e5c1a0d52defbe614080e735e850b7aded24 is tree-identical to candidate and main CI33996138009 passed. Preview dpl_8zpqKGT4QETETH35ng6VfKEN2yPi Ready with all five UAT suites passing. Production dpl_6VUq3tMsuXcwY9tRPkip3DvWhQuN Ready at https://saga-member-platform.vercel.app, static PWA build6.356s;18-file public/source parity and all five public UAT suites passed (Activity83, bootstrap91, carousel80 plus touch/autoplay, lifecycle, navigation38). Error-level15-minute query returned no entries; comprehensive monitoring/drains unverified. Rollback target dpl_DmrqdqKxbYi2SbiqnTpWkgNn2oKW. Status SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED only; no real-service activation or business readiness.
- Research: W3C status messages and focus order informed count/focus continuity; MDN compositionstart and CSS container queries informed IME cancellation and text-aware row reflow. Heuristic/synthetic review, not a user survey. Other Saga products unchanged.

## 2026-09-06 — Saga Member Home startup and reading-position continuity

- Classification: CONFIRMED. Scope remains PUBLIC_DUMMY_DEMO only, with no real account, backend, payment, provider or device activation and no added service cost.
- Home boot snapshots history before DOM writes, avoiding a forced full-Home layout at that point. Ordinary navigation still captures the actual current scroll; browser scrollRestoration is not overridden.
- Native reload with normal motion previously shifted a350px reading position to358px in four baseline replays. Initial reveal is now skipped for restored reload/back_forward documents only; fresh visits and subsequent SPA transitions retain editorial motion, press feedback and cleanup. Existing photos, copy, typography, color and hierarchy are unchanged.
- Source `42a91044887d74d4326e5fb34dced49e719814b7`, PR #78; exact PR CI 33992940224 passed. Focused 91 cases passed across five widths and both motion settings, including focus, reload, ten actual cross-document back_forward entries, 200% text/44px controls, restored-Home accessibility and actual cached offline bootstrap/back. Physical iOS/native screen readers and Firefox/WebKit remain unverified.
- Final-source CPU4x loopback ABBA (6 samples/cohort): history-call medians 157.05/176.75ms baseline versus 2.3/2.7ms candidate; LCP 528/578 versus 490/504ms. These are lab samples with cohort drift, not an overall or field speedup claim. Startup long tasks remain; lab CLS 0. Existing Motion 13.2.0 MIT, no new dependencies, normalized app gzip +246B and Motion bundle +798B including full upstream license notices; dependency audit 0. A build unit guard checks all four bundled packages' license texts.
- Delivery verified: 278 unit tests and the full local acceptance suite passed on unchanged final source; one earlier local Studio run recorded Chromium ERR_NO_BUFFER_SPACE, followed by passing unchanged focused/full reruns. Canonical main `2a5bfc50d9751d96088852a2084b0c91c6168743` is tree-identical to final candidate; main CI 33993669879 passed. Preview `dpl_Bmeqo5So5BYbpd3WvaaMVqHmWkRg` Ready and all four UAT suites passed. Promoted production `dpl_DmrqdqKxbYi2SbiqnTpWkgNn2oKW` Ready at https://saga-member-platform.vercel.app, static PWA build 6.896s; 16-file source/public parity and all four public UAT suites passed (bootstrap 91, carousel 80 plus touch/autoplay, motion lifecycle, navigation 38). The 15-minute error-level runtime query returned no entries; monitoring/drains and field behavior remain unverified. Rollback target `dpl_7BXJZjDVD1zE95EGy8duiCHtVcej`. Status SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED, not real-service activation or business readiness.
- Research: official web.dev synchronous-layout/long-task guidance and MDN browser scroll restoration. Reason: preserve reading position while reducing unnecessary synchronous startup work; no unrelated product changes.

## 2026-09-06 — Saga Member Home carousel continuity and text resilience

- Classification: CONFIRMED. Scope: Saga Member public dummy UI/UX demo only. No backend, database, account, payment, device or provider activation; no added service cost.
- Home starts its four-story carousel at the natural origin without resolving slide geometry or creating a no-op settle animation. Later slide moves retain measured offsets and the existing gap.
- Grabbing a moving banner now continues from its visible transform, not the destination offset. A controlled390px replay measured takeover jumps365/229/116/0px before,0px after, at1/45/90/179ms. This closes a user-visible interruption defect.
- Home grid tracks may shrink and section headings wrap for enlarged text. At320px with200% text, previous document width366px overflowed; candidate passes all five canonical widths without clipping or smaller44px targets. Default photos, copy, palette, typography and hierarchy remain unchanged.
- Source PR #76 and corrective PR #77 merged. Final application `5c1a68e53e06a4dc75ebbf2469c64fd0efbcb31d`, canonical main `8182d0851fadf05afb1445e6a867f1033e528188`; exact corrective PR CI33990189385 passed. Earlier PR76 CI33989202911 passed; initial CI33988580286 failed a screenshot/autoplay test setup and was superseded. Final full local suite passed265 unit tests and all acceptance. Canonical CI33990598345 is tracked separately from local validation.
- Focused acceptance passed80 cases including20 timed interruptions, five widths, resize/remount/reduced motion,200% text/44px controls; four emulated native-touch cases verify geometry/inert. A later true-touch Play replay exposed sticky compatibility mouseenter; corrective source5c1a68e53e06a4dc75ebbf2469c64fd0efbcb31d / PR77 uses pointer hover excluding touch. Existing4000ms autoplay interval is unchanged; corrected pause observations last4250ms and native touch Play/Pause is verified separately. Physical iOS and native screen readers remain unverified.
- CPU4x loopback ABBA6 samples/cohort on intermediate d6 source measured initial-show145.6/143.4ms baseline versus0.45/0.55ms candidate, with inconclusive total startup benefit. Final5c1 measurement showed substantial baseline cohort drift (LCP1662 versus562ms), so no overall speedup ratio is claimed. Initial long tasks remain; no field INP or mobile-network LCP claim. CLS0 in these lab samples.
- Existing Motion13.2.0 MIT plus platform DOMMatrixReadOnly; no new library, unchanged Motion bundle. Normalized gzip deltas: app+387bytes, CSS+22bytes. Dependency audit0 and staged secret-pattern scan0 findings. Cache versionv67-carousel-initial supports the upgrade.
- Delivery verified: canonical main CI33990598345 passed. Preview `dpl_2hALcaR92CRWHofrrgQaK4jza1mm` Ready with carousel, lifecycle and navigation UAT passing; promoted production `dpl_7BXJZjDVD1zE95EGy8duiCHtVcej` Ready at the existing stable Saga Member URL. Static PWA production build6.642seconds;16-file final-source public parity and all three public UAT suites passed. Error-level runtime log query returned no entries in its15-minute observation window; this is not comprehensive monitoring certification, drains unverified. Rollback `dpl_BuNCzTVEGJfbfNBpTWQJpJGXWVH3`. Status PUBLIC_DUMMY_DEMO_VALIDATED, not real-service activation or business readiness.
- Source: official web.dev layout guidance, MDN DOMMatrixReadOnly documentation, exact source/CI and browser acceptance. Other Saga products are unaffected. Residual: initial long tasks and real-device/field verification.

## 2026-09-06 — Saga Member navigation keyframe read batching

- Final verification: test-only PR CI 33986894177 and canonical main CI 33987457269 passed; reused Preview passed all three suites, final public lifecycle and final-source artifact parity passed. No duplicate deployment was required.
- Classification: CONFIRMED. Scope: Saga Member PUBLIC_DUMMY_DEMO; production runtime changed, no real backend, account, database, payment or provider activation.
- Navigation captures the actual in-flight indicator transform before route DOM writes, then supplies explicit Motion keyframes. Instrumented indicator style reads after writes decreased from 2 to 0. Visual dimensions and interaction contract are unchanged.
- Runtime application `e5609078d983c67a37b3febdf1becb9eaf37e720`, PR #74, canonical runtime `c57789a287bb3504402d2fa45fdffefe9f3cb185`; exact PR CI 33985408632 and canonical CI 33985760194 passed.
- Production `dpl_BuNCzTVEGJfbfNBpTWQJpJGXWVH3` Ready at the existing stable Saga Member Vercel URL; preview `dpl_C7T6PpEKVYBau4uvfFXbjhGwm89p`. Static PWA build 6.882 seconds; 16-file public artifact parity passed. Rollback remains `dpl_CvegfXP37dCzjXxbg4xw7EvN6UUP`.
- Test-only PR #75 settles route focus and finite motion before accessibility assertions. Earlier focus setup and mid-fade contrast checks failed; corrected steady-state checks pass without weakening thresholds. This is not an intermediate-frame accessibility certification. Final test source `89f24ae9a5df744d15e3f5d1aef492f8eb980883` has identical runtime inputs.
- Final local suite passed, including 256 unit tests. Focused browser coverage includes 20 viewport/route read cases, 10 timed interruptions and 5 DPR3 emulated-touch destinations; public navigation passed 38 checks and corrected lifecycle passed. Physical iOS and native screen readers remain unverified.
- CPU4x loopback ABBA lab synchronous-handler medians: baseline 32.55/33.15 ms versus candidate 14.20/13.30 ms. Overall frame-speed improvement is inconclusive; no field INP or network-throttled LCP claim. Initial long tasks remain.
- Existing Motion 13.2.0, MIT; no added dependency or service cost, bundle gzip +48 bytes, dependency audit 0 findings. Error-log scan returned 0 records; external log drains not checked.
- Source: Saga Member runtime, acceptance tests, exact-commit CI and deployment verification. Next scoped investigation: Home carousel initial offsetLeft measurement; preserve swipe, resize, keyboard and offline behavior. Other Saga products are unaffected.

## 2026-09-06 — Saga Member motion lifecycle and live preferences

- CONFIRMED: finished/cancelled animation controls are released, held buttons restore their original transform, stale route callbacks cannot restart motion, and live reduced-motion changes finish nonessential animations. Resize cancels the old navigation endpoint. Deferred visibility cleanup prevents an old dialog-close callback from closing a freshly reopened Pass, Points or Reward dialog. Existing visual design and membership data are unchanged.
- Source PR #73; application commits `a5de6c735953a4e4120e4f776cb9557bf139cc3b` and `5e93ffdd06cfcc0e8e77c3b1e9763564c2589e4d`; canonical main `78b5a8f372d96b9d34ff505e7c5362173ce49a38`. Exact final PR CI `33983447084` and main CI `33983779158` PASS. Source contract: `docs/MOTION_LIFECYCLE.md`.
- Validation: 254 unit tests and full final local regression PASS. Fourteen grouped motion checks across five mobile widths, 100 presses, three dialog families, live preference changes, keyboard, text 200%, warm offline and synthetic visibility transitions PASS locally, in Preview and publicly. Baseline retained 8 captured animations after reduced-motion change; candidate retained 0. This is not a heap-byte or field-performance measurement.
- Delivery: PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO. Validated Preview `dpl_9MXvJoKBnrATUv4BCWKAPmmegZQ1`; production `dpl_CvegfXP37dCzjXxbg4xw7EvN6UUP` Ready at https://saga-member-platform.vercel.app . Public parity PASS for 16 files; post-deploy error-log scan returned zero records. Rollback target: `dpl_7Bdtp3EurLJVhmvgLuR8YwJavtLz`. Promotion created a new deployment and its output was independently verified.
- Scope: Motion 13.2.0 MIT retained, no new dependencies or spend, +565 bytes gzip for the Motion bundle, cache v65-motion-lifecycle. Live payments, database and external providers remain OFF; no BUSINESS_READY claim.
- Residual: one initial local compound reward-recovery assertion failed without an established product cause; per-condition diagnostics were added and focused/full reruns passed. Native screen readers, physical iOS, full forced-colors visual audit, field INP and heap savings remain unverified. Follow-up: measure initial route rendering separately. W3C animation-from-interactions is an AAA criterion, not whole-site certification.

## 2026-09-06 — Saga Member navigation layout ordering

- CONFIRMED source: PR #72, application `adb1b5753ae9f5bac471ad9a710a56998f5eaf35`, canonical main `6ae36be04bbc5f91d8b602a7fd430fb37fae9774`. Navigation geometry is read before route DOM writes; compact icons, floating labels, parent-route selection and resize behavior remain unchanged. No feature or provider activation.
- Validation: 240 unit tests and full local regression PASS; 38 dedicated navigation checks across five mobile widths, keyboard, rapid transitions, reduced motion and resize PASS locally, in Preview and publicly. Dependency audit zero findings. Exact PR CI `33979688755` and canonical main CI `33980023032` PASS.
- Delivery: PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO. Preview `dpl_Em7mnV3qkSRxUeHXp5ZHQigG9iVP` passed UAT; production `dpl_7Bdtp3EurLJVhmvgLuR8YwJavtLz` Ready at https://saga-member-platform.vercel.app . Public parity PASS for 16 files including Motion bundle. Rollback: `dpl_7NnDqjma6986HfMP73VSAtcGxeCd`. Vercel promotion created a new deployment, so parity was checked after Ready rather than assuming identical build output.
- Performance: initial instrumented results looked faster, but two uninstrumented before/after pairs did not establish consistent total latency improvement. No percentage speedup, field INP improvement, or all-long-tasks-fixed claim. Follow-up: isolate remaining route style and motion initialization cost.
- Scope: PUBLIC_DUMMY_DEMO only; no new dependency or spend. Offline cache v64-navigation-layout; raw generated originals and local diagnostic evidence excluded from Vercel upload. Customer Platform, live payments, database, auth and providers remain OFF.

## 2026-09-05 — Saga Member photo recovery and enlarged-text reflow

- CONFIRMED: editorial photos on Quest/Reward now retain geometry on failure and expose an explicit keyboard-safe retry, without automatic request loops or cache-busting URLs. Quest progress and Reward summary reflow for text enlarged to 200%. Photo browser QA is included in test:all. Member-card state, balances and provider boundaries are unchanged.
- Source PR #70, application `6f9e2545f2be77022fa62ffcfebe32eaa829839e`; test-only PR #71, `b178f9a900d78bd5c0ac386a1ca96177c24354c4`; canonical main `e856dba0d92c99576cfead06c60bcb274982cae3`. Exact PR/main CI runs `33976400964`, `33976718147`, `33977254145`, `33977589426` PASS. The previously pending editorial-assets main CI `33974937030` is also confirmed PASS.
- Production changed to Vercel `dpl_7NnDqjma6986HfMP73VSAtcGxeCd`, Ready, https://saga-member-platform.vercel.app . Validated Preview `dpl_33LRdZmUBYSNSwgkUwXETueaZwbu` reused because the test follow-up did not change public assets. Public parity: 15 files PASS. Rollback: `dpl_Dq8V3vea2vz3i26kryY1hCWuPmBp`.
- Local isolated full regression and 237 unit tests PASS. Local/Preview/public focused UAT covers four routes and five canonical mobile viewports, text 200% at 320/430, image decode, keyboard recovery, delayed/rapid retry, first offline Quest/Reward after Home warm-up, and zero serious/critical axe findings on the normal matrix. Forced colors and rapid navigation checked locally. Scope is not WCAG certification or physical iOS/VoiceOver UAT.
- No dependency added; Motion 13.2.0 MIT retained, native HTML/CSS recovery, related runtime +893 bytes gzip. Dependency audit zero vulnerabilities; targeted credential scan PASS, not exhaustive. Lab CLS0 and twelve CPU4x post-render motion windows without long tasks; initial route-render long tasks remain a future optimization item, not claimed resolved. No field-performance or user-survey claim.
- Sources informing error capture and decorative-image semantics: https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/error_event and https://www.w3.org/WAI/tutorials/images/decorative/ . PUBLIC_DUMMY_DEMO only; no real data/provider activation, no paid service, not BUSINESS_READY. Next single slice: investigate initial Reward render performance.



## 2026-09-05 — Saga Member editorial page photography v2

- CONFIRMED, requested by Andreas: replace generic artwork with generated editorial photography. Quest and Reward use new coffee banners; Studio and Member Moments use prepared synthetic photographs. Eight responsive WebP derivatives total 191,478 bytes; original assets retained. Native text, controls, member-card preferences and loyalty behavior unchanged.
- Source PR #69, commit `ce79251db00c1f0a8ae6512d31b61c5296d89fd4`; canonical main `b936a0de47a81c2a05d977ecb083c32ad8dd404e`. PR quality run `33974643875` PASS. Local full regression and focused local/Preview/public browser checks PASS: four routes, five mobile widths, decoded images, no overflow, zero serious/critical axe findings. Public 12-file parity PASS. Main post-merge CI `33974937030` pending at this snapshot, not claimed green.
- Production changed: Vercel `dpl_Dq8V3vea2vz3i26kryY1hCWuPmBp`, Ready at stable https://saga-member-platform.vercel.app . PUBLIC_DUMMY_DEMO only; generated imagery is not actual outlet/product/customer photography. No paid service, backend/provider activation or real transaction. Not BUSINESS_READY. Rollback deployment `dpl_7jNe5QeJz89pb8aCg5sSgcNuA8eM`.
- No new dependency. Production dependency audit and targeted credential-pattern scan PASS; not an exhaustive security audit. Next: observe post-merge CI and continue page-specific improvements.


## 2026-09-05 - Saga Member: Jelajah dengan foto editorial

- CONFIRMED: PR #67 mengintegrasikan foto editorial sintetis pada Jelajah; source `9563ddcee00559aab8f31c1b0adf1a20b3775c43`, main artefak `5aa7d1765dfa08b307d72666225a95731f92c7ab`. Coffee menjadi kartu utama, Studio/Quest tetap ringkas; teks dan CTA terpisah dari foto. Foto diberi disclaimer AI, bukan foto outlet/produk asli. Label proximity tanpa geolokasi dihapus.
- Kartu melebar untuk teks 200% melalui container query; loading tidak mengubah geometri, error tetap menyisakan CTA, enam WebP diprecache. Search/filter/reset, query kembali dari detail, navigasi Coffee-Studio, dan kartu member tersimpan tetap terjaga. Tidak ada perubahan fitur/provider produk lain.
- Local check/build, 234 unit tests dan full browser regression PASS. Focused Preview UAT: lima viewport 320-430px, keyboard, target 44px, axe serious/critical 0, teks 200%, forced colors, delayed/error images, warm offline PASS. Lab CPU4x 24 pergantian filter: CLS 0, tanpa long task pada window interaksi. DPR2/3 local: pertama membuka Jelajah saat offline sesudah hanya Beranda dibuka tetap berhasil; desktop tetap satu canvas 430px. Bukan physical iOS/VoiceOver, sertifikasi WCAG, survei atau field LCP.
- Library baru: tidak ada. Motion 13.2.0 MIT tetap; picture/srcset dan CSS native. Enam aset total 97.650 byte, delta runtime +777 byte gzip terhadap baseline ternormalisasi; dependency audit 0 vulnerability. Riset: https://www.w3.org/WAI/tutorials/images/decorative/ , https://web.dev/articles/optimize-lcp , https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Containment/Container_queries .
- Preview `dpl_3DaZ9i88iEKUka3Kehvkx8fXDJA5` Ready, exact 14-file parity dan remote Jelajah UAT PASS. Koreksi instrumentasi audit CSP ada pada PR #68; aplikasi tidak melonggarkan CSP. Folder public identik, tree `45f85d2f30a62db8cf67637cc719bd0c8baba678`.
- SUDAH DEPLOY: Production `dpl_7jNe5QeJz89pb8aCg5sSgcNuA8eM` Ready pada https://saga-member-platform.vercel.app ; promosi Preview yang sama. Artefak source `5aa7d1765dfa08b307d72666225a95731f92c7ab`, canonical QA main `379225a0b375ea5db7c8074dc7704443c2b0edd1` memiliki public tree identik. PR #68 source `8d5261274219e48d2e5e66293491302d44967730`, exact CI `33970579494` dan main CI `33970922092` PASS. Public exact 14-file parity, full Jelajah UAT dan smoke lima viewport PASS; console/error backend/eksternal 0. Rollback tersedia ke `dpl_4uY3SuLduGAc6HcoVP6NBFEJD1ib`. Status maksimum `SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED`; backend/auth/provider/data nyata OFF, PRODUCTION_ACTIVATED=false, BUSINESS_READY=false. Next slice: Quest editorial.

## 2026-09-05 - Saga Member: identitas kartu tanpa panel teks

- CONFIRMED source `fbb70797026acc55f123f5fe28d2144bd005d5d4`, PR #66 MERGED ke main `f06044444934433d1aad71a429f51b8dcb056ae0`; exact PR Quality CI `33963076236` PASS.
- Teks pada artwork mendapat halo kontras tipis tanpa kotak, simbol contactless mendapat garis luar dekoratif, dan label Member ID pada PNG tidak lagi transparan. Mode kontras tinggi menggunakan warna sistem tanpa artwork. Kartu atas tetap memakai desain tersimpan; kategori/geser hanya preview sampai Apply eksplisit.
- Local: 231 unit tests, browser regression, 35 desain x 5 viewport (320-430px) termasuk teks 200%, dan 35 ekspor PNG 1712x1080 PASS. Ekspor identik secara piksel pada mode normal versus forced-colors + teks 200%. Lima Polos DOM identik; raster berubah pada identitas. Axe serious/critical 0 dalam cakupan uji; bukan sertifikasi WCAG atau uji perangkat fisik iOS/VoiceOver.
- CPU4x local comparative soak: 900 pergantian desain, kartu aktif/fokus tetap, satu gambar preview, CLS 0, tanpa long task pada window interaksi; p95 waktu siap 42-49ms sebelum dan 46-50ms sesudah. Bukan jaminan field/slow-network. Upgrade cache v58/v59 ke v60 menjaga desain tersimpan dan Apply offline; exact module hashes diperiksa.
- Native CSS/SVG/Canvas; Motion 13.2.0 MIT tidak berubah. Tidak ada library/aset/provider baru pada rilis kartu; delta runtime +266 byte gzip, dependency audit 0 vulnerability. Riset heuristic: https://www.w3.org/WAI/WCAG21/Techniques/general/G18 dan https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-shadow .
- SUDAH DEPLOY: canonical main CI `33963396798` PASS. Preview `dpl_31HZh1bcer6S1JQNoWberAY7nC8t` lolos exact seven-file source parity dan remote card UAT sebelum promotion. Production `dpl_4uY3SuLduGAc6HcoVP6NBFEJD1ib` Ready pada https://saga-member-platform.vercel.app ; source parity, smoke lima viewport dan full public card UAT PASS. Diagnostik Chromium public: CLS 0, LCP 440ms unthrottled, tanpa long task pada window interaksi, request backend/external 0. Status maksimum `SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED`.
- PUBLIC_DUMMY_DEMO; backend, auth/provider dan data nyata OFF. PRODUCTION_ACTIVATED=false; BUSINESS_READY=false. Rollback `dpl_AVcUTWmJaCdgd62LV9RmQhdtsK5w`, schema preference v2 tetap. Berikutnya: halaman Jelajah, integrasi aset editorial baru beserta crop mobile dan fallback/offline. Tiga aset yang baru digenerate belum dipasang pada rilis ini.


## 2026-09-05 - Saga Member: validasi ulang pemulihan gambar kartu

- CONFIRMED: source `573bd46af092c953ae7b0f6c401221e0d247c8df`, PR #65 MERGED ke main `ef7e4dd4542450543b66821c4dda15bf3a55ad06`. Exact PR CI `33957691208` PASS. Dua hold sebelumnya terisolasi pada timing simulasi sentuh dan penantian lifecycle worker di harness; bukan alasan menonaktifkan assertion atau menambah workaround klik pada aplikasi.
- Kartu aktif tetap ketika kategori/preview digeser. Loading/error/retry artwork, Apply setelah decode, penanganan unduhan macet tanpa PNG kosong, dan preference lokal tetap dipertahankan. Regresi upgrade exact baseline v58 ke v59 kini wajib di CI: kartu tersimpan bertahan, browse offline tidak mengganti kartu, dan Apply eksplisit bertahan setelah reload.
- Local check/build, 226 unit tests dan seluruh browser regression PASS. Lima viewport 320–430px; keyboard, reduced motion, zoom teks 200%, forced colors, retry/timeout/export/offline; Axe serious/critical 0. Window interaksi raster CPU4x: CLS 0 dan tanpa long task >50ms. Review normal 35 desain mempertahankan komposisi; raster memiliki perbedaan resampling kecil dari background ke decoded img, bukan pixel-identical.
- SUDAH DEPLOY: main CI `33958073124` PASS; Preview `dpl_35vhyg1u6qUwJTqCmJdy5RiQvHFo` lolos remote card UAT dan exact source parity sebelum promotion. Production `dpl_AVcUTWmJaCdgd62LV9RmQhdtsK5w` Ready, source main `ef7e4dd4542450543b66821c4dda15bf3a55ad06`, pada https://saga-member-platform.vercel.app . Stable source parity, lima viewport smoke dan full remote card UAT PASS; Axe serious/critical 0, request backend/external 0, offline browse/apply PASS. Diagnostik Chromium stable: CLS 0, LCP 612ms unthrottled, tanpa long task pada window interaksi. Status maksimum `SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED`.
- Native Image/decode dan CSS; Motion 13.2.0 MIT tetap. Tanpa dependency/aset/provider/biaya baru; delta runtime gzip sekitar 2.1KB; audit dependency 0 vulnerability. Uji Chromium mobile synthetic, bukan survei, perangkat fisik iOS/VoiceOver atau field performance. Riset: https://web.dev/articles/service-worker-lifecycle dan https://github.com/microsoft/playwright/blob/v1.61.1/packages/playwright-core/src/server/frames.ts .
- PUBLIC_DUMMY_DEMO; backend/provider/data nyata OFF; PRODUCTION_ACTIVATED=false; BUSINESS_READY=false. Rollback ke deployment sebelumnya dengan schema preference v2 yang sama.


## 2026-09-05 - Saga Member artwork recovery: belum deploy

- Follow-up CONFIRMED: source terbaru `2ea81c0011802a39f5075c51bb4ae16df6133b7c`, draft PR #65 yang sama; 226 unit tests PASS. CI kandidat awal `33953135884` FAILED pada uji sentuh tambahan. Rehearsal upgrade PWA juga belum lolos saat reload offline; pemeriksaan controller/module-cache masih diperlukan. Perubahan fallback cache belum boleh disebut integration-validated. Release tetap HOLD; Production tidak berubah.

- CONFIRMED: source `0078b0f40cb7da34d6abb254211152c507539a1b`, draft PR #65 di repository saga-member, mengimplementasikan loading/error/retry gambar kartu, decode sebelum tampil, Apply menunggu gambar siap, bantuan yang mengikuti pembesaran teks, serta batas waktu unduhan tanpa menghasilkan kartu kosong. Browsing tetap hanya preview; kartu aktif tidak berubah tanpa Apply.
- Local: 224 unit tests PASS; regresi penuh dan uji artwork lima viewport/error/retry/timeout/export/zoom/offline lulus sebelum perluasan uji sentuh. Uji tambahan swipe lalu tap kategori masih RED dalam simulasi Chromium CPU4x. Gejala sama direproduksi pada Production lama; belum dipastikan apakah akar penyebab berada pada harness input atau aplikasi. Jangan menyebut semua UAT atau CI PASS.
- Status `IMPLEMENTED_NOT_DEPLOYED`; PR masih draft, belum merge dan belum Preview UAT. Production sehat sebelumnya tetap `dpl_62S5sGbHV3moHCyx51JH24ESQvGk` / source `92c93da151a149260e9ae258727002910a1acd6d` pada https://saga-member-platform.vercel.app . Next: selesaikan satu regresi sentuh ini pada branch yang sama, lalu ulangi seluruh gate sebelum release.
- Tanpa dependency atau biaya baru. Riset heuristic memakai MDN image.decode https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/decode ; bukan survei/perangkat fisik. PUBLIC_DUMMY_DEMO; backend/provider/data nyata tetap OFF; PRODUCTION_ACTIVATED=false; BUSINESS_READY=false.

## 2026-09-05 - Saga Member: simpan kartu dan kembali ke desain sebelumnya

- CONFIRMED dari reproduksi browser: sebelumnya kegagalan storage dapat terlihat sebagai Apply berhasil. Kini kartu aktif berubah hanya setelah penyimpanan dan pembacaan balik cocok; gagal simpan mempertahankan kartu aktif dan preview, dengan satu tombol Coba simpan lagi.
- Satu langkah kembali ke desain sebelumnya tersedia setelah Apply sukses, menampilkan nama tujuan. Undo juga harus berhasil disimpan; kegagalan bisa dicoba ulang. Undo berlaku untuk sesi berjalan, bukan riwayat akun permanen. Reset demo menghapus state undo.
- Live region tetap terpasang, fokus status terarah, pesan tidak hanya dibedakan lewat warna. Browsing kategori tetap preview-only; unduhan dan spotlight selalu memakai kartu aktif. CSS tap-grid lama yang tidak dipakai dihapus.
- Source `bb52209a392610fdada48c14c4e77748c5a98036`, PR #63. Local: 211 unit test; lima viewport; retry/undo/route/reload; keyboard; forced colors; zoom 200%; target 44px; failed-preview export exclusion; offline save/undo/reload. Axe serious/critical 0. CPU4x diagnostic: enam siklus touch apply/undo, CLS 0, tanpa long task >50ms atau animasi tersisa. Bukan uji perangkat fisik atau field metrics.
- Release main `92c93da151a149260e9ae258727002910a1acd6d`; PR #63 CI `33947277368` PASS. Test-only follow-up PR #64 (`d7cf47bf7c54b9834a6dfbce466ba30de8d87fe9`) menunggu final animation state sebelum full-page Axe; CI `33947676581` dan canonical main CI `33947882872` PASS. Run main sebelumnya `33947490867` gagal audit Reward Pocket dan tidak dipakai untuk deploy. Runtime Reward tidak berubah. Upgrade PWA lokal v57->v58 menjaga desain tersimpan dan tetap bekerja offline.
- Library tetap Motion 13.2.0 MIT dan platform storage API; tanpa dependency baru. Delta gzip empat file runtime +1529 bytes terhadap baseline, audit dependency 0 vulnerability. Review riset bersifat heuristic, bukan survei: MDN localStorage https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage dan W3C status messages https://www.w3.org/WAI/WCAG21/Understanding/status-messages .
- SUDAH DEPLOY: protected Preview `dpl_4dvXGjg1N2qyd9kgKQGcrjzF7EBm` lolos UAT sebelum promotion. Production `dpl_62S5sGbHV3moHCyx51JH24ESQvGk` Ready di https://saga-member-platform.vercel.app ; stable UAT PASS, HTTP200, app.js cocok dengan exact source dan cache v58. CPU4x stable diagnostic: LCP796ms, CLS0, long tasks0 pada window interaksi (bukan field/slow-network guarantee). Global storage denial lalu pemulihan juga lulus. Rollback tersedia ke `dpl_922msoyByZgWaSUeZak7USPNpusm` / source `630e9880f4ab6ee4c801fe89138447c5b91d6237`.
- PUBLIC_DUMMY_DEMO; backend/provider/data nyata tetap OFF. PRODUCTION_ACTIVATED=false; BUSINESS_READY=false.

## 2026-09-05 - Saga Member: gesture continuity kartu

- CONFIRMED: preview kartu kini memperbarui isi picker saja. Kartu aktif, route, carousel, tombol panah, posisi scroll dan fokus tetap terjaga; Apply tetap satu-satunya tindakan yang mengganti kartu aktif.
- Native touch mendapat gerakan horizontal terbatas, pembatalan aman, vertical scroll, pinch zoom dan reduced motion. Kontras Apply pada forced colors diperbaiki; palet Polos C/E serta PNG export memakai teks lebih terbaca (base contrast 4.78:1 dan 4.96:1).
- Source `4ae8dbc10782ca4431235583e4645269af11a1e9`, PR #61; release main `630e9880f4ab6ee4c801fe89138447c5b91d6237`. Exact PR CI `33944604109` dan canonical main CI `33944780752` PASS, termasuk 208 unit tests dan full browser suite.
- SUDAH DEPLOY sebagai public dummy pada https://saga-member-platform.vercel.app . Preview `dpl_DbYkPjk9hqd1DMP5voJGzphe4N8m` lolos browser UAT sebelum promotion ke production `dpl_922msoyByZgWaSUeZak7USPNpusm`; stable URL UAT juga PASS: lima viewport, native touch/cancel/rapid wrap, zoom 200%, forced colors, offline artwork/browse/apply, Axe serious/critical 0, request backend/external 0. Tidak ada dependency baru.
- Audit harness `fc0af0e56f825fb0e3d051a8fd1c88ead17c1925` (PR #62) memperbaiki injection Axe agar cocok dengan CSP Preview; CSP aplikasi tidak dilonggarkan. Pengukuran Chromium unthrottled stable: CLS 0, LCP 476ms, tanpa long task pada window interaksi; bukan field performance atau uji perangkat fisik. Rollback tersedia ke release sebelumnya `28ede587ff63bfe92f20d79d964b2892379cd3f3`.
- Riset: W3C carousel pattern https://www.w3.org/WAI/ARIA/apg/patterns/carousel/ dan MDN pointer cancellation https://developer.mozilla.org/en-US/docs/Web/API/Element/pointercancel_event . Review bersifat heuristic, bukan survei pengguna.
- PUBLIC_DUMMY_DEMO; backend/provider/data nyata tetap OFF. PRODUCTION_ACTIVATED=false dan BUSINESS_READY=false.


## 2026-09-05 - Saga Member: carousel preview kartu

- CONFIRMED, keputusan Andreas: tema menampilkan desain A langsung di bawahnya. Geser horizontal menampilkan B, C, D, E, lalu kembali ke A; navigasi keyboard dan tombol panah tersedia.
- Kartu aktif di atas tetap memakai desain tersimpan ketika tema atau preview berubah. Hanya tombol Ganti ke desain ini menerapkan pilihan; spotlight dan unduhan memakai kartu aktif.
- Source: `ded8459`, PR #60. Local validation: 208 unit test, tujuh tema, lima viewport mobile, drag, wrap, apply, reload, export, dan Axe serious/critical 0.
- Delivery: VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE. Canonical source `28ede587ff63bfe92f20d79d964b2892379cd3f3`; PR CI `33939894009` lulus. Production `dpl_2UELwMdmUswZXNPDmHAjtUxk6Gs7` Ready pada https://saga-member-platform.vercel.app. Remote card UAT lulus pada tujuh tema dan lima viewport, termasuk drag, wrap, apply, reload, spotlight, unduhan, dan Axe serious/critical 0.
- Backend/provider/data nyata tetap OFF; PRODUCTION_ACTIVATED=false; BUSINESS_READY=false. Tidak ada dependency baru.


Updated: 5 September 2026
Evidence status: production foundation + migration roadmap

## Tujuan dokumen

Menjadi ringkasan fakta kanonik Saga Platform. Detail product, experience,
business, technical, dan internal positioning berada di
[DOSSIER](DOSSIER.md). Keputusan terbuka berada di
[GAPS](../../GAPS.md#saga-platform).

## Konteks

Fondasi tertentu telah dipakai production, tetapi bounded-context migration dan
product adapter berlangsung bertahap.

## Ringkasan

Saga Platform adalah control plane SagaDev. Ia mengelola registry produk,
operator identity, product account, subscription, entitlement, audit,
readiness, launcher, dan integration contract.

Saga Platform bukan database gabungan seluruh operational data.

### Saga Member V42 Rute Hari Saga

- Saga Member canonical main `12e578e4cf7ca02326c5cf3bcc7ee65a9c2ed551`
  (PR #59) aktif pada production deployment
  `dpl_CduvhAn3kkzC9M3JJzmSJ7qkfn3a` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_F4aovXzG5KxrFic4TthNbeo3vbUk` diverifikasi.
- Jelajah kini memiliki planner progresif Rute Hari Saga. Pengguna memilih
  Coffee ke Studio atau Studio ke Coffee, mengonfirmasi urutan, lalu membuka
  Rencana Mampir dan Brief Pocket yang sudah ada sebagai dua langkah terkait.
- Mengganti opsi radio hanya mengubah preview; rute aktif baru berubah setelah
  konfirmasi. Kembali ke Jelajah mengarahkan CTA ke langkah berikutnya yang
  belum selesai dan menyediakan reset eksplisit setelah rute tuntas.
- State tetap memory-only dan hilang saat reload/reset. Tidak ada reservasi,
  transaksi, perubahan Points, backend, provider, atau persistence baru.
- Emoji Akses cepat Coffee, Studio, Reward, dan Quest tetap glyph natural tanpa
  kotak internal.
- Status: `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE /
  PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V41 Home Reward Loop

- Saga Member canonical main `72f38f1349903f1b9a6c80facbd617f27bbc920f`
  (PR #58) aktif pada production deployment
  `dpl_8hnbG6VkzVKpeCTQkzdyna3JE2Kq` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_FhwL7SE4nsZqMJZXHhL8z5q4VvZ9` diverifikasi dengan hash.
- Target Reward aktif kini menggantikan slot kelanjutan generik di Beranda,
  menampilkan kekurangan Points, meter aksesibel, dan tindakan menuju Quest.
- Quest yang dibuka dari Beranda kembali ke Beranda dengan target dan fokus
  tetap tersambung. Target tetap memory-only, hilang saat reload, dan Quest demo
  tidak mengubah saldo.
- Emoji Akses cepat Coffee, Studio, Reward, dan Quest tetap glyph natural tanpa
  kotak internal.
- Status: `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE /
  PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

## Prinsip arsitektur

- Operational workflow dan data tetap dimiliki masing-masing produk.
- Produk terhubung melalui adapter/event contract.
- Identity bersama tidak berarti permission bersama.
- Subscription dan entitlement memiliki `product_code`.
- Event perlu signature, contract version, nonce/idempotency, retry, dan audit.
- Product outage tidak boleh membuka akses secara default.

## Target pengguna

- SagaDev super admin/operator.
- Support, finance, release, dan product operation.
- Product owner yang melihat readiness dan subscription.

## Capability

- Product registry dan launcher.
- Organization, membership, dan product account.
- Trial/subscription/entitlement.
- Billing/reconciliation.
- Audit dan readiness.
- Provisioning/suspend/resume.
- Integration/event contract.
- Knowledge/Saga AI support boundary.

## Product boundary

- SagaBook menjadi pilot control plane.
- SagaView menjadi adapter pertama.
- SagaMenu, SagaOPS, SagaBio, dan SagaFin menyusul berdasarkan readiness.
- Client projects masuk registry terlebih dahulu, bukan entitlement SaaS.

## Status saat ini

Delivery: `PRODUCTION_DEPLOYED` untuk fondasi yang tercantum di bawah.
Activation: parsial. Business model eksternal: `NEEDS CONFIRMATION`.

- Fondasi production hidup bersama repo/schema SagaBook.
- Product account dan commerce flows sudah digunakan untuk SagaBook/SagaView.
- Pemisahan bounded context dan adapter dilakukan bertahap.
- Bukan rewrite total.

### Saga Member V40 Reward Target

- Saga Member canonical main `14dba0de07fcafe0d6e08aa4a4c1b02f81005a5f`
  (PR #57) aktif pada production deployment
  `dpl_EFcJdeE7pLCxuZGR8u7hrynGYMjv` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_8pqpU61SvCcPvQAVoCLe5zt1kwRU` diverifikasi dengan hash.
- Reward dengan Points belum cukup kini dapat dijadikan satu target. UI
  menampilkan saldo, kekurangan Points, meter aksesibel, handoff Quest, dan
  aksi hapus dengan pemulihan fokus.
- Target hanya hidup dalam memori tab, hilang saat reload, dan tidak menambah
  saldo atau membuka reward nyata. Backend, auth, provider, transaksi, dan data
  nyata tidak dipanggil.
- 201/201 test, PR/main CI, browser acceptance 320/360/375/390/430 px,
  keyboard, rapid action, invalid-ID recovery, focus recovery, 200% zoom,
  forced colors, reduced motion, offline, artifact hash, serta remote stable
  UAT lulus tanpa overflow, broken image, storage write, backend request, atau
  temuan Axe serious/critical.
- Emoji Akses cepat tetap glyph natural tanpa background, border, radius,
  shadow, atau kotak internal.
- Klasifikasi: `SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE /
  PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V39 Studio Brief Pocket

- Saga Member canonical main `8019eaf550bb6eb1c8e620e5372f2cf1ab782cd5`
  (PR #56) aktif pada production deployment
  `dpl_296rvEny9sGj3DfoeJejRqFMLmuV` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_4jEJu9Q74fvhCN4NbdjVYK8Un5ZY` diverifikasi dengan hash.
- Entry Studio kini membuka detail Saga Studio berfoto nyata dan Brief Pocket:
  pengguna memilih satu dari tiga tujuan foto, meninjau tiga arahan pose/properti,
  mengonfirmasi, mengedit, lalu dapat melompat ke checklist persiapan.
- Brief bersifat memory-only, hilang saat reload, dan tidak membuat booking,
  transaksi, penyimpanan, atau permintaan backend. Jadwal, ketersediaan, harga,
  serta operasional nyata tidak diklaim.
- 197/197 test, PR/main CI, browser acceptance 320/360/375/390/430 px, keyboard,
  rapid submit, invalid-value recovery, focus recovery, 200% zoom, forced colors,
  reduced motion, offline, artifact hash, dan remote stable UAT lulus tanpa
  overflow, broken image, storage write, backend request, atau temuan Axe
  serious/critical.
- Emoji Akses cepat tetap glyph natural tanpa kotak internal. Backend, auth,
  provider, QRIS, Push, NFC, printer, transaksi, dan data nyata tetap OFF.
- Klasifikasi: `SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE /
  PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V38 Coffee Detail + Rencana Mampir

- Saga Member canonical main `1791e0319b1dc36d6b40f61e2e4a3b78cfd5c7a5`
  (PR #55) aktif pada production deployment
  `dpl_wT3spJ7gRBymCnANKwR4MuvFXweQ` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_BfSV2b8jTf1bs38HHhhksSzzM4d5` diverifikasi dengan hash.
- Banner Coffee, Akses cepat Coffee, dan kartu Jelajah Coffee kini menuju satu
  detail outlet dengan foto nyata, menu demo, pilihan waktu yang aksesibel,
  konfirmasi memory-only, edit pilihan, dan handoff menuju Quest.
- Rencana Mampir adalah simulasi lokal: tidak membuat reservasi, tidak menulis
  storage, tidak menghubungi backend, dan hilang saat reload. Klaim jam buka,
  jarak, stok, harga transaksi, dan ketersediaan nyata tidak ditampilkan.
- 193/193 test, PR CI `33925578250`, canonical-main CI `33925766363`, browser
  acceptance 320/360/375/390/430 px, 200% zoom, keyboard, rapid tap, offline,
  forced colors, reduced motion, artifact hash, dan remote production UAT lulus;
  Axe serious/critical, overflow, broken image, dan backend request tetap nol.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, transaksi, data pelanggan,
  QRIS, Push, NFC, printer, dan provider nyata tetap OFF.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V37 Bare Quick Emoji

- Saga Member canonical main `cd5bd4bcc5ce0bf836aad72f3a4dd02ae6c97842`
  (PR #54) aktif pada production deployment
  `dpl_GXQ4dDBK7YxehDZ3WoRDu8KN3V5f` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- Empat emoji Akses cepat memakai ukuran glyph natural tanpa inner box:
  tidak ada fixed width/height, padding, background, border, radius, atau
  shadow pada elemen emoji. Area sentuh tetap dimiliki kartu induk.
- 190/190 test, PR CI `33919122407`, canonical-main CI `33919344362`, dan
  browser acceptance pada 320/360/375/390/430 px lulus; Axe serious/critical,
  overflow, broken image, console error, dan backend request tetap nol.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, transaksi, data pelanggan,
  QRIS, Push, NFC, printer, dan provider nyata tetap OFF.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V36 Home Install Nudge

- Saga Member canonical main `9a5393d73bdc7b459d5522991da94a955b6f692d`
  (PR #53) aktif pada production deployment
  `dpl_AnBsZh4DKwh26ejsZdT5zMixHwqb` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview artifact
  `dpl_2nKEoPK4DiTX7hEFD1uNFZhK63E8` divalidasi dengan hash dan dipromosikan.
- Beranda memberi ajakan install inline hanya setelah dua perpindahan route dan
  hanya saat browser menyediakan prompt nyata atau iPhone Safari memiliki jalur
  manual. Arrival tidak dirender ulang, fokus tidak bergeser, dan dismiss hanya
  berlaku pada memori tab.
- Prompt tetap one-use dan gesture-only; installed, accepted, dismissed,
  unsupported, serta iOS browser non-Safari tidak memperoleh CTA palsu.
- 190 test, PR CI `33916490835`, canonical-main CI `33916725768`, lima
  viewport plus text resize 200%, arrival stability, rapid tap, iOS Safari,
  offline, Preview hash, dan production remote UAT lulus dengan Axe
  serious/critical 0, overflow 0, cookie/storage write 0, dan backend request 0.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, transaksi, data pelanggan,
  QRIS, Push, NFC, printer, dan provider nyata tetap OFF.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V35 Install Concierge

- Saga Member canonical main `bb7ed733e4481bf7b0c9391c507a2c2d30bd4ede`
  (PR #51 dan #52) aktif pada production deployment
  `dpl_BwnL5PA2QqsosvMTbdpZVcLNuBog` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview artifact
  `dpl_69aXzYoqu6zC2yjt9ywJkYrLhTdV` divalidasi.
- Profil memiliki Pusat Instalasi yang membedakan installed, prompt-ready,
  dismissed, iPhone Safari manual, iOS browser lain, dan unavailable tanpa CTA
  palsu. Prompt hanya dipanggil setelah gesture pengguna.
- Manifest, icon 180/192/512, Apple metadata, standalone detection, offline
  cache `v49-install-contrast`, focus safety, forced-colors, reduced motion,
  target 44 px, dan body copy minimum 12 px tersedia.
- 188 test, canonical-main CI `33912518901`, lima viewport plus text resize
  200%, synthetic install lifecycle, iOS Safari, Preview artifact UAT, dan
  production remote UAT lulus dengan Axe serious/critical 0, overflow 0, dan
  backend request 0.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, transaksi, data pelanggan,
  QRIS, Push, NFC, printer, dan provider nyata tetap OFF.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V34 Pusat Data Demo

- Saga Member canonical main `bb8307c1ee359a2c340ccbf3b4f9af388798b35d`
  (PR #50) aktif pada Vercel production deployment
  `dpl_2HGvjcGmgAAp14CZvQAcYZtAFvjy` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_D9njs8ouSsEggD1mxHiWeF3aqZ31` divalidasi.
- Profil memiliki Pusat Data Demo yang menjelaskan cakupan data contoh,
  inventaris per kategori, lokasi penyimpanan, export JSON browser-only tanpa
  identitas/credential, dan reset perubahan demo yang terkonfirmasi.
- 184 test, PR CI `33904736090`, canonical-main CI `33904955721`, UAT lokal
  lima viewport plus text resize 200%, Preview artifact UAT, dan remote
  production UAT 390 px lulus tanpa overflow, request backend, response gagal,
  atau temuan Axe serious/critical. Cache offline `v47-demo-data-center`.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, transaksi, data pelanggan,
  QRIS, Push, NFC, printer, dan provider nyata tetap OFF.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V33 Notification Rhythm

- Saga Member canonical main `cda26b0aa5291cd00003f56d3377a9de4219b441`
  (PR #49) aktif pada Vercel production deployment
  `dpl_7kv65g8maCeT8mEq2t6HnWNQwKi3` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_J27d9AiWjLGwJ4iaZF9AtyebH7Nq` divalidasi.
- Profil memiliki route Notifikasi untuk mengatur Aktivitas akun, Reward &
  Quest, Cerita & promo, serta tiga opsi jam tenang. Preview Inbox, state
  semua-off, dan pemulihan default memberi hasil langsung yang dapat dipahami.
- Preferensi hanya hidup di memori tab dan kembali ke fixture awal saat reload.
  Native checkbox switch/radio, live region, focus recovery, target minimal
  44 px, reduced motion, dan cache offline `v46-notification-rhythm`
  diverifikasi.
- 179 test, PR CI `33898631243`, canonical-main CI `33898836214`, local UAT
  lima viewport plus text resize 200%, Preview artifact UAT, serta remote
  production UAT 390 px lulus tanpa overflow, request backend, response gagal,
  atau temuan Axe serious/critical.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; Push provider, backend, auth, transaksi,
  data pelanggan, QRIS, NFC, printer, dan pilot nyata tetap OFF.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V32 Reward Passbook Recovery Lab

- Saga Member canonical main `e1c54a6a6ea4bc2a3766af516fc17911e3ff9c37`
  (PR #48) aktif pada Vercel production deployment
  `dpl_5837edXEQ5NRDfTpuPcGv318f6aB` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_8BiwmoLjfu3Xi4L6C5rEQm8Z5HS9` divalidasi.
- Reward Passbook public dummy kini dapat memperagakan kondisi `Aktif`,
  `Kosong`, dan `Gangguan`; empty state menuju katalog, sedangkan retry
  melewati loading struktural lalu kembali ke reward aktif.
- Disclosure dan pilihan state memakai native button, `aria-expanded`,
  `aria-pressed`, live region, target minimal 44 px, serta motion
  transform/opacity 160 ms. Retry yang terinterupsi navigasi dibatalkan dan
  kembali ke gangguan yang dapat dicoba ulang tanpa stale update.
- Full 175 test, PR CI `33893637829`, canonical-main CI `33893844012`, local
  UAT lima viewport plus text resize 200%, serta remote production UAT
  320/360/375/390/430 px lulus tanpa overflow, request backend,
  page/console/request failure, atau temuan Axe serious/critical.
- State hanya berada di memori tab, saldo tetap 128, dan cache offline menjadi
  `v45-reward-recovery`. Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth,
  provider, transaksi, data pelanggan, QRIS, Push, NFC, printer, dan pilot
  nyata tidak aktif. `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V31 Reward Passbook

- Saga Member canonical main `1ce0242239cef53234bee58b73c2f99e97ea03c3`
  (PR #47) aktif pada Vercel production deployment
  `dpl_BPs9noWMA1cZUVirdDPmNP5nvgcu` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_LoZuWuXrwKwi4GmKkSRaY7gUHzyp` divalidasi.
- Area reward milik pengguna kini menjadi `Reward Passbook`: satu pass aktif
  dominan dengan expiry, referensi demo tersamarkan, status, progres tiga
  tahap, dan CTA dialog; riwayat terminal dipisahkan di bawahnya dengan alasan
  penyelesaian serta tanpa CTA yang menyesatkan.
- Status unknown atau expired gagal aman ke riwayat. Dialog native menandai
  reward sebagai `DEMO / TIDAK BERLAKU UNTUK TRANSAKSI`, menjaga focus trap,
  mengembalikan fokus ke pemicu, dan tidak mengubah saldo 128.
- Full 170 test, PR CI `33888107426`, canonical-main CI `33888310677`, local
  UAT lima viewport dan text resize 200%, serta remote production UAT
  320/360/375/390/430 px lulus tanpa overflow, request backend, page/console
  error, atau temuan Axe serious/critical.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, provider, transaksi, data
  pelanggan, QRIS, Push, NFC, printer, dan pilot nyata tidak aktif.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V30 Reward Pocket

- Saga Member canonical main `64da605fe707b44f6ebf781e7c17250f10a8026e`
  (PR #46) aktif pada Vercel production deployment
  `dpl_3q6jh5d7apx4NgiBgYmJFVHqQMEL` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_71xjbvjUpWHfvpj7HUqkaqRHqpqN` divalidasi.
- Penukaran Reward eligible kini membuat `Reward Pocket` yang persisten selama
  tab terbuka, berisi reward, biaya Points, referensi demo tersamarkan, dan
  tiga langkah handoff ke crew.
- CTA `Tampilkan ke crew` membuka dialog native dengan penanda eksplisit
  `DEMO / TIDAK BERLAKU UNTUK TRANSAKSI`; pembatalan simulasi menghapus pocket
  secara reversible dan mengembalikan fokus.
- State hanya berada di memori tab, refresh menghapusnya, saldo tetap 128, dan
  tidak ada request backend atau perubahan transaksi.
- Full 165 test, PR CI `33881639119`, canonical-main CI `33881866552`, local
  UAT lima viewport, dan remote production UAT 320/360/375/390/430 px lulus
  tanpa overflow, request backend, page error, atau temuan Axe
  serious/critical.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, provider, transaksi, data
  pelanggan, QRIS, Push, NFC, printer, dan pilot nyata tidak aktif.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V29 Quest Trail

- Saga Member canonical main `8fadccbf96665701b2ecf1fb98a98a762ccdde65`
  (PR #45) aktif pada Vercel production deployment
  `dpl_57MXHh67m11Pr6twjpyMRTGcDD4V` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_64f8r2QuYCgRUh2k8Zm5m8yCMf7S` divalidasi.
- Quest kini membentuk perjalanan tiga milestone dengan progres determinate,
  syarat kunjungan Kopi Saga Salak, dan tindakan yang berubah dari simulasi
  kunjungan ke Reward.
- Simulasi hanya hidup dalam memori tab, dapat diulang ke baseline `1/3`,
  tidak memanggil backend, dan tidak mengubah saldo, transaksi, atau Reward.
- Presenter membatasi target maksimal 12, count ke rentang aman, dan nama 64
  karakter; input rusak gagal aman.
- Full 160 test, PR CI `33876021566`, canonical-main CI `33876311688`, local
  UAT lima viewport, dan remote production UAT 320/390/430 px lulus tanpa
  overflow, request backend, console error, atau temuan Axe serious/critical.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, provider, transaksi, data
  pelanggan, QRIS, Push, NFC, printer, dan pilot nyata tidak aktif.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V28 Borderless Quick Emoji

- Saga Member canonical main `7c72ebdbbb3088820dcbb56fcc1df3f9b90fd477`
  (PR #44) aktif pada Vercel production deployment
  `dpl_HzgJW5FataWqGqL6qsJuyJio8AeX` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_3Rz3pgJQPQK8Uk5ts1FmZWhJz2nk` divalidasi.
- Emoji Coffee `☕`, Studio `📸`, Reward `🎁`, dan Quest `🎯` tampil langsung
  tanpa kotak kecil: background transparan, border/radius nol, dan tanpa shadow.
- Ruang alignment tak terlihat tetap 42 px atau 38 px pada layar kompak;
  target sentuh berada pada kartu utama dan tetap minimal 44 px.
- Full 157 test, PR CI `33872331545`, canonical-main CI `33872492134`, local
  UAT lima viewport, serta remote production UAT 320/390/430 px lulus tanpa
  overflow, console error, atau temuan Axe serious/critical.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, provider, transaksi, data
  pelanggan, QRIS, Push, NFC, printer, dan pilot nyata tidak aktif.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V27 Home Next Step

- Saga Member canonical main `71b12cbdbbb9248f75fbce1a0ea3c0c486561f69`
  (PR #43) aktif pada Vercel production deployment
  `dpl_9f8jfjtWT91is9F1Rqbfh6VztSgz` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_Cqwyq7CYcTuZWHXvhEuK6158BNiT` divalidasi.
- Beranda memiliki satu kartu keputusan `Lanjutkan dari sini` setelah Akses
  cepat. Data demo memprioritaskan quest aktif dan menampilkan rute
  Coffee -> Quest -> Reward, progres `1 dari 3`, serta CTA `Lanjutkan quest`.
- Presenter deterministik memilih quest aktif, booking terkonfirmasi, reward
  yang dapat ditukar, lalu fallback Jelajah. Nama konten dibatasi 64 karakter
  dan biaya reward non-finite ditolak agar UI tidak menampilkan nilai rusak.
- Progres memiliki semantic progressbar, `aria-valuetext`, label `Data contoh`,
  target sentuh CTA 44 px, dan reduced-motion tetap dihormati.
- Full 157 test, PR CI `33870609104`, canonical-main CI `33870891068`, local
  UAT lima viewport, serta remote production UAT 320/390/430 px lulus tanpa
  overflow, console error, atau temuan Axe serious/critical.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, provider, transaksi, data
  pelanggan, QRIS, Push, NFC, printer, dan pilot nyata tidak aktif.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V26 Quick Access Emoji

- Saga Member canonical main `ddfeebc9f9629d7e2bd8c862e1bc505bcd09d8fc`
  (PR #42) aktif pada Vercel production deployment
  `dpl_9Y5i6hKUeFUQA44zYCWR6eiUc473` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_8NGNLMHBBCxhkifVJWmbPwQWHnCc` divalidasi.
- Empat tujuan Akses cepat Beranda memakai emoji semantik: Coffee `☕`, Studio
  `📸`, Reward `🎁`, dan Quest `🎯`. Font stack memprioritaskan
  `Apple Color Emoji`, lalu fallback emoji bawaan sistem.
- Emoji bersifat dekoratif (`aria-hidden`); label teks tetap menjadi accessible
  name. Kotak ikon tetap 42 px dan menjadi 38 px pada breakpoint kompak,
  sedangkan target sentuh tetap minimal 44 px. Ikon sistem dan navbar tetap
  Feather.
- Full 154 test, PR CI `33868554807`, canonical-main CI `33868783645`, local
  UAT lima viewport, serta remote production UAT 320/390/430 px lulus tanpa
  overflow, console error, atau temuan Axe serious/critical.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, provider, transaksi, data
  pelanggan, QRIS, Push, NFC, printer, dan pilot nyata tidak aktif.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V25 Compact Navigation + Floating Label

- Saga Member canonical main `9a3661781158723b43da2bcb6e1960b4edad607a`
  (PR #41) aktif pada Vercel production deployment
  `dpl_5295PJjEdxDbheZV6yZHareHWr2Q` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_4ugw4zDsQ8pm5TUpPToPb2tqTucE` divalidasi.
- Bottom navigation menjadi bar icon-only setinggi maksimum 60 px. Nama menu
  aktif berada pada badge kecil terpisah di atas bar dan tepat di tengah ikon,
  bukan menjadi baris teks di dalam navbar.
- Lima Feather icon tetap 22x22 px, indikator aktif 42 px, tombol 48 px,
  baseline/gap seragam, accessible name eksplisit, dan reduced motion aman.
- Full 152 test, PR CI `33865512758`, canonical-main CI `33866066664`, local
  UAT lima viewport, serta remote production UAT 320/390/430 px lulus tanpa
  overflow atau console error.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, provider, transaksi, data
  pelanggan, QRIS, Push, NFC, printer, dan pilot nyata tidak aktif.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V24 Icon-only Bottom Navigation

- Saga Member canonical main `f19bf3e2f0cd77d0a94af1021668aa342dc05feb`
  (PR #40) aktif pada Vercel production deployment
  `dpl_Cs4Uwe6CM8J6k7BRybdWrbEFxoad` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_BvFUNzbwrCcDbXwCh9Q7VmDnsR7x` divalidasi.
- Bottom navigation kini menampilkan ikon saja pada menu nonaktif. Label hanya
  muncul di atas ikon menu aktif; lima Feather icon terkunci 22x22 px,
  baseline sejajar, jarak horizontal merata, dan indikator aktif ringkas 42 px.
- Full 152 test, PR CI `33863687837`, canonical-main CI `33864129398`, local
  UAT lima viewport, serta remote production UAT 320/390/430 px lulus tanpa
  overflow atau console error. Target sentuh tetap minimal 44 px dan seluruh
  item memiliki accessible name.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, provider, transaksi, data
  pelanggan, QRIS, Push, NFC, printer, dan pilot nyata tidak aktif.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V23 Member Card Preview & Apply

- Saga Member canonical main `81e89e6b361277fda5370e51749e3bcc62f8cf3d`
  (PR #39) aktif pada Vercel production deployment
  `dpl_BgEheE2Ue2fnGp8WJj9S9zv8roWp` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_2hcsR9LCdEi45WaQmfySuSmtuwRU` divalidasi.
- Kartu aktif kini dipisahkan dari pratinjau. Menggeser tema atau memilih
  varian hanya mengubah preview; preference baru disimpan setelah CTA
  `Ganti ke desain ini` ditekan. Dialog `Tampilkan Pass` dan ekspor PNG selalu
  memakai kartu aktif, bukan preview yang belum diterapkan.
- Full 150 test, PR CI `33860460618`, canonical-main CI `33861023848`
  attempt 2, local UAT lima viewport, dan remote production UAT lulus tanpa
  overflow atau console error. Attempt pertama main CI timeout saat download
  Chromium sebelum test berjalan; rerun exact commit lulus.
- Runtime tetap `PUBLIC_DUMMY_DEMO`; backend, auth, provider, transaksi, data
  pelanggan, QRIS, Push, NFC, printer, dan pilot nyata tidak aktif.
  `PRODUCTION_ACTIVATED=false` dan `BUSINESS_READY=false`.

### Saga Member V22 Jelajah Hero Typography

- Saga Member canonical main `7c82148e599fea9cd42eac1f8cb7f5bf617f310e`
  (PR #38) aktif pada Vercel production deployment
  `dpl_9qWcZtJ52cpwoRPgMXEVapJgpHhL` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_FeLM9U2xEoSs6SKTrDE9FcBfyANX` divalidasi.
- Hero Jelajah kini rata tengah dengan judul dua baris yang disengaja:
  `Temukan yang kamu` / `butuhkan.`. Ukuran judul responsif 28-32 px,
  line-height 1.12, serta jarak eyebrow dan deskripsi dibuat lebih lega.
- Full 148 test, PR CI `33858203877`, canonical-main CI `33858782863`, local
  UAT lima viewport, dan remote production UAT 320/390/430 px lulus tanpa
  overflow atau console error.
- Status tetap `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE /
  REAL_BACKEND_OFF / REAL_PROVIDER_OFF / REAL_DATA_OFF /
  PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V21 Member Card readability refinement

- Saga Member canonical main `a788cce43fda9f12d12c4fbb9db9f69bf492f841`
  (PR #37) aktif pada Vercel production deployment
  `dpl_APiyaJGgW9v4BecMyGEHWT3TkELz` melalui stable public URL
  `https://saga-member-platform.vercel.app`, setelah Preview
  `dpl_5p56eUtwhA8xw1keEskXkntcPEVi` divalidasi.
- Panel rectangle pada identitas, Member ID, dan label NFC dihapus dari preview
  kartu serta PNG. Teks memakai stroke/outline adaptif tanpa menutupi artwork.
- Pemilih tujuh tema berubah dari rail horizontal menjadi satu tema aktif dengan
  tombol sebelumnya/berikutnya yang siklik dan target sentuh 44 px.
- Full 147 test, PR CI `33856318571`, canonical-main CI `33856691901`, local
  mobile UAT, accessibility, PNG inspection, serta remote production UAT lulus.
- Status tetap `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE /
  REAL_BACKEND_OFF / REAL_PROVIDER_OFF / REAL_DATA_OFF /
  PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V20 Member Card 35 Collection

- Saga Member canonical main `d3e581b557df8aa1f3d701b9913680a61b4b8465`
  (PR #36) aktif pada Vercel production deployment
  `dpl_2scRKVtU4ekDsFSZ2xVJtVvsu1Bi` melalui stable public URL
  `https://saga-member-platform.vercel.app` setelah Preview
  `dpl_ARfnu2xy92vScv98wpadWDGXHoYj` berstatus Ready.
- Saga Pass memiliki 35 desain dalam tujuh tema: Polos, Kopi, Lucu, Retro,
  Futuristik, Retro Colorful, dan Cutie Duck; masing-masing tepat lima varian.
- Kartu memakai rasio CR80, identitas dinamis, pilihan lokal yang bertahan
  setelah reload, satu renderer untuk halaman/dialog crew, dan ekspor PNG
  1712×1080 yang diproses hanya di browser.
- 146/146 test, PR CI `33851882411`, canonical-main CI `33852445823`, local
  UAT lima viewport, remote production UAT tujuh tema, persistence, dialog,
  export, Axe, overflow, broken-image, dan console checks lulus.
- Status `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE /
  REAL_BACKEND_OFF / REAL_PROVIDER_OFF / REAL_DATA_OFF /
  PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V19 Studio Session Planner

- Saga Member canonical main `2858d5aea39008386387cf58668808386247edfd`
  (PR #35) aktif pada Vercel production deployment
  `dpl_GDMmw3ZZPUiAEgWfcthzdbiNniHw` melalui stable public URL
  `https://saga-member-platform.vercel.app` setelah Preview
  `dpl_2veZGPbrgdxPxZrEtPHsv6irbnxa` berstatus Ready.
- Halaman Booking kini menjadi planner persiapan Saga Studio: ringkasan sesi,
  progress native, dan tiga checklist untuk mood foto, outfit, serta waktu
  kedatangan.
- Checklist memakai checkbox native, label penuh sebagai touch target, status
  live, Feather icons, dan penyimpanan `sessionStorage` yang berakhir bersama
  tab demo. Handoff Saga Book tetap simulasi dan tidak mengubah booking.
- 140/140 test, PR CI `33842387433`, canonical-main CI `33842819870`, local
  UAT, serta public UAT 320/360/375/390/430 px lulus tanpa overflow, target
  kecil, browser error, atau Axe serious/critical.
- Status `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE /
  REAL_BACKEND_OFF / REAL_PROVIDER_OFF / REAL_DATA_OFF /
  PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V18 Editorial Story Banner

- Saga Member canonical main `1e8d64783cebdd21213c5c661d93a3dfd3235e41`
  (PR #34) aktif pada Vercel production deployment
  `dpl_3AG6DEUdFz12SrPfTq3twcAqEzw7` melalui stable public URL
  `https://saga-member-platform.vercel.app` setelah Preview
  `dpl_Fe54oYSjCaUGohBxUKp3gFaDm1Vd` berstatus Ready.
- Empat story Beranda kini memakai banner editorial foto penuh 160–168 px,
  solid scrim, radius 24 px, copy ringkas, dan CTA 44 px. Nested glass card
  di atas foto sudah dihapus.
- Slideshow empat detik, pause, previous/next, swipe, Feather icon, serta
  reduced-motion tetap dipertahankan.
- 136/136 test, PR CI `33840636398`, canonical-main CI `33840964968`, local
  UAT, dan public UAT 320/360/375/390/430 px lulus tanpa overflow, gambar
  rusak, target kecil, browser error, atau Axe serious/critical.
- Status `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE /
  REAL_BACKEND_OFF / REAL_PROVIDER_OFF / REAL_DATA_OFF /
  PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V17 Inbox Center

- Saga Member canonical main `537efb165da794fdebb881f74748fa1dcf60b8e9`
  (PR #32/#33) aktif pada Vercel production deployment
  `dpl_5b4D5EseVase3sVv3pbVx6sruzUd` melalui stable public URL
  `https://saga-member-platform.vercel.app` setelah Preview
  `dpl_4RpC7DeFjPGhf1gQZ1QZmdZYV1yn` berstatus Ready.
- Inbox berubah dari dua kartu pasif menjadi notification center mobile dengan
  jumlah belum dibaca, filter, kelompok waktu, kategori, deep-link, tandai
  dibaca per kabar, tandai semua, serta badge Profil yang ikut diperbarui.
- Seluruh isi tetap dummy dan read state hanya berlaku pada sesi presentasi.
  Push, backend, provider, transaksi, serta data pelanggan nyata tetap OFF.
- 133/133 test, PR CI `33838157171`/`33839130337`, canonical-main CI
  `33838557658`/`33839466275`, local dan public UAT 320/360/375/390/430 px,
  Axe, target sentuh, offline shell, serta Vercel inspection lulus.
- Status `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE /
  REAL_BACKEND_OFF / REAL_PROVIDER_OFF / REAL_DATA_OFF /
  PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V16 Points Ledger

- Saga Member canonical main `373742e361a7e702f25c71c7f2ec9edcfb9e6540`
  (PR #31) aktif pada Vercel production deployment
  `dpl_FttVUMWWb8JhwyCNFZxXHA2KY6eL` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- Halaman Aktivitas berubah menjadi riwayat Points bergaya ledger mobile:
  saldo tersedia, ringkasan Points masuk/dipakai/diproses, filter, kelompok
  tanggal, status, waktu, dan detail aktivitas dalam native bottom sheet.
- Detail hanya memakai data dummy dan referensi bantuan bertopeng. Navigasi,
  filter, fokus, Escape, reduced-motion, forced-colors, serta target sentuh
  minimal 44 px tetap dipertahankan tanpa dependency baru.
- 129/129 test, PR CI `33834451555`, canonical-main CI `33834835680`, audit
  dependency nol vulnerability, local UAT, Preview artifact verification, dan
  public UAT 320/360/375/390/430 px lulus tanpa overflow, console, page, atau
  runtime error.
- Status `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF /
  REAL_PROVIDER_OFF / REAL_DATA_OFF / PRODUCTION_ACTIVATED=false /
  BUSINESS_READY=false`.

### Saga Member V15 Human Copy & Moments

- Saga Member canonical main `d6efc0394f0c991d64dd657c4614b7fdc9dee048`
  (PR #30) aktif pada Vercel production deployment
  `dpl_DEZprmybhdvs1MZrE1ShFfUpAXNA` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- Carousel Beranda kini memiliki empat cerita: Kopi Saga Salak, Member Moments,
  Quest minggu ini, dan Saga Studio. Dua banner baru memakai photographic-style
  dummy asset responsif 480/960 WebP dengan solid text scrim.
- Copy aktif pada Beranda, Jelajah, Pass, Reward, Profil, Aktivitas, Inbox,
  Quest, Detail Reward, Booking, dan feedback/error disederhanakan menjadi
  bahasa Indonesia yang langsung menjelaskan aksi dan keadaan pengguna.
- Runtime disclosure menjadi `Mode demo · semua data hanya contoh`; jargon dan
  status teknis yang tidak membantu pengguna dihapus dari alur utama.
- 124/124 test, PR CI `33831396702`, canonical-main CI `33831772203`, audit
  dependency nol vulnerability, Preview artifact verification, serta public
  UAT 320/360/375/390/430 px lulus tanpa Axe serious/critical, overflow,
  broken image, unexpected HTTP, console, atau page error.
- Status `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF /
  REAL_PROVIDER_OFF / REAL_DATA_OFF / PRODUCTION_ACTIVATED=false /
  BUSINESS_READY=false`.

### Saga Member V14 Reward Route

- Saga Member canonical main `8221b86893b0a9bde620fb156ed3ee7f89b0a9ed`
  (PR #29) aktif pada Vercel production deployment
  `dpl_7tL3XVMo1NcFbEgEi3BhJzFdEgt4` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- Halaman Reward kini membuka dengan `Saga Match`: ringkasan reward yang cocok,
  memiliki langkah berikutnya, atau sudah selesai/tidak tersedia. Reward Store
  menjadi fokus sebelum Quest.
- Locked state tidak lagi menjadi disabled dead end. Kurang Points menunjukkan
  selisih eksplisit dan mengarah ke Coffee; syarat booking mengarah ke Studio;
  stok habis/expired tampil sebagai status terminal tanpa tombol palsu.
- Adaptor Motion kini menormalisasi Web Animations keyframe arrays sehingga
  filter, feedback, dan empty state tidak menghasilkan page error.
- 121/121 test, PR CI `33828131461`, canonical-main CI `33828444039`, audit
  dependency nol vulnerability, Preview artifact verification, serta public
  UAT 320/360/375/390/430 px lulus tanpa Axe serious/critical, overflow, atau
  HTTP/page error.
- Status `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF /
  REAL_PROVIDER_OFF / REAL_DATA_OFF / PRODUCTION_ACTIVATED=false /
  BUSINESS_READY=false`.

### Saga Member V13 Pass Spotlight

- Saga Member canonical main `18f86bc02cd2c69344f813a7b99e60484bcfc015`
  (PR #27 dan koreksi kontras PR #28) aktif pada Vercel production deployment
  `dpl_76ASTFPsosi3nvvCMgfJWdm5rCGX` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- Halaman Pass memiliki satu aksi dominan `Siapkan Pass demo` yang membuka
  presentasi fokus berisi nama dummy, tier, dan member code bertopeng. Mode ini
  tidak membuka QR, barcode, NFC, transaksi, identitas lengkap, atau koneksi
  provider.
- Native dialog mengunci fokus, dapat ditutup lewat tombol eksplisit atau
  Escape, mengembalikan fokus ke pemicu, dan langsung tersembunyi ketika page
  menjadi hidden. Motion hanya opacity/transform 140-180 ms dan menghormati
  reduced-motion.
- 116/116 test, dua PR CI, dua canonical-main CI, dependency audit nol
  vulnerability, Preview artifact verification, serta public UAT
  320/360/375/390/430 px lulus. Axe critical/serious nol pada modal di seluruh
  matriks.
- Status `CONFIRMED / SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED /
  VERCEL_PRODUCTION_DEPLOYED / PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF /
  REAL_PROVIDER_OFF / REAL_DATA_OFF / PRODUCTION_ACTIVATED=false /
  BUSINESS_READY=false`.

### Saga Member V12 Saga Compass

- Saga Member canonical main `b9fc1bf0eec01badccce0c59fd930cd840891421`
  (PR #26) aktif pada Vercel production deployment
  `dpl_83UwTsmrPTbWA9xYaAjDX3xV1tXT` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- Saga Compass mempertahankan query, kategori, scroll, dan fokus Jelajah ketika
  member membuka Booking atau Quest. Quest juga mempertahankan konteks nav asal
  dan menyediakan shortcut langsung ke Coffee.
- Filter memakai native toggle button dalam labelled group. Jumlah hasil
  diumumkan melalui polite live status; pencarian tanpa hasil menampilkan satu
  recovery action yang mereset query dan kategori tanpa memindahkan fokus saat
  member masih mengetik.
- Tidak ada dependency baru. Base UI Toggle Group 1.7.0 dievaluasi tetapi tidak
  diadopsi karena PWA framework-free ini cukup memakai native buttons; Motion
  13.2.0 tetap menjadi satu-satunya runtime motion.
- 113/113 test, PR CI `33820024498`, canonical-main CI `33820205830`, audit
  dependency nol vulnerability, Preview artifact verification, serta UAT lokal
  dan publik pada 320/360/375/390/430 px lulus tanpa overflow, request eksternal,
  kegagalan network, atau Axe critical/serious.
- Status `CONFIRMED / SAGA_MEMBER_V12_SAGA_COMPASS_PRODUCTION_DEPLOYED /
  PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF / REAL_PROVIDER_OFF /
  REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V11 Saga Signal

- Saga Member canonical main `f46903ee4d9a9ee1f976b8fe6b9176dd7f3db8df`
  (PR #25) aktif pada Vercel production deployment
  `dpl_7bnYiDDqTNhuki5TyDRM8yjzcvvZ` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- Saga Signal menyatukan feedback menu, Pass, Reward, privasi, profil,
  perangkat, support, refresh, sesi, dan handoff Saga Book menjadi satu pola
  outcome persisten dengan judul, konsekuensi, icon Feather, serta kontrol
  tutup eksplisit.
- Success/result diumumkan melalui polite `status`; kegagalan aksi memakai
  `alert`. Feedback tidak merebut fokus, mengembalikan fokus ke trigger saat
  ditutup, tidak auto-dismiss, tidak bertumpuk, dan memakai tombol 44 px.
- Tidak ada dependency baru. Motion 13.2.0 yang sudah dibundle lokal hanya
  menggerakkan transform/opacity 120-180 ms dan reduced-motion dihormati.
- 109/109 test, PR CI `33815212641`, canonical-main CI `33815469786`, audit
  dependency nol vulnerability, Preview artifact verification, serta UAT
  lokal dan publik pada 320/360/375/390/430 px lulus.
- Status `CONFIRMED / SAGA_MEMBER_V11_SAGA_SIGNAL_PRODUCTION_DEPLOYED /
  PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF / REAL_PROVIDER_OFF /
  REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V10 Journey Memory

- Saga Member canonical main `a9f41ac0c348cd168b3d65e1cade5f5271c196bd`
  (PR #24) aktif pada Vercel production deployment
  `dpl_TNCG8F7mQRAjx9RXBqHp3MfamChE` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- Journey Memory menghubungkan navigasi aplikasi dengan native History API.
  Browser Back/Forward dan tombol Back pada halaman sekunder kini memulihkan
  route, posisi scroll, serta fokus ke kontrol asal tanpa mengganti URL publik.
- Judul dokumen mengikuti halaman aktif dan perubahan route diumumkan melalui
  satu live region ringkas; seluruh konten utama tidak lagi diumumkan ulang.
- 106/106 test, PR CI `33810230630`, canonical-main CI `33810432264`, audit
  dependency nol vulnerability, Preview artifact verification, serta UAT
  lokal dan publik pada 320/360/375/390/430 px lulus.
- Status `CONFIRMED / SAGA_MEMBER_V10_JOURNEY_MEMORY_PRODUCTION_DEPLOYED /
  PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF / REAL_PROVIDER_OFF /
  REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V9 Story Rail

- Saga Member canonical main `cf702551b2b8d4cba5922938a3fb15f1919760cc`
  (PR #23) aktif pada Vercel production deployment
  `dpl_7tgMDC4unM5URo5Amxr92GQGUJDq` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- Story carousel Beranda kini merespons drag secara kontinu, memakai resistance
  dan velocity threshold, lalu settle selama 180 ms melalui Motion. Tombol
  sebelumnya/berikutnya 44 px menjadi alternatif single-pointer, keyboard,
  switch, dan voice-access yang eksplisit.
- Picker kecil diganti segmented story rail dengan counter dan progress.
  Autoplay, pause, focus/hover stop, reduced-motion, visibility pause, polite
  announcement, serta lifecycle cleanup tetap dipertahankan.
- 103/103 test, canonical-main CI `33804897926`, dependency audit nol
  vulnerability, browser UAT lokal dan publik pada 320/360/375/390/430 px,
  rapid tap, offline shell, Axe, serta no-backend/provider request lulus.
- Status `CONFIRMED / SAGA_MEMBER_V9_STORY_RAIL_PRODUCTION_DEPLOYED /
  PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF / REAL_PROVIDER_OFF /
  REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V8 Motion Foundation

- Saga Member canonical main `e676b860afd15279d6cf98b23595b246ff0780c3`
  (PR #22) aktif pada Vercel production deployment
  `dpl_7eXtKWzCtizRd4wKEZuZBPUj2UiC` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- V8 menambahkan motion system terpusat untuk hierarchy route, reveal konten
  saat masuk viewport, feedback tekan, dan indikator aktif bottom navigation.
  Implementasi memakai `motion@13.2.0` berlisensi MIT yang dibundle dan
  disajikan sendiri; runtime hanya menganimasikan `transform` dan `opacity`.
- Motion dibatasi 90-260 ms, tidak memiliki infinite loop, dibatalkan saat
  lifecycle route berakhir, dan menjadi tanpa animasi aktif saat preferensi
  reduced-motion menyala. Bundle motion 5,8 KB gzip, di bawah budget 20 KB.
- 100/100 test, canonical-main CI `33798937517`, audit dependency nol
  vulnerability, browser UAT lokal dan publik pada 320/360/375/390/430 px,
  motion navigation, offline shell, serta pemeriksaan tanpa request backend
  atau provider lulus.
- Status `CONFIRMED / SAGA_MEMBER_V8_MOTION_PRODUCTION_DEPLOYED /
  PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF / REAL_PROVIDER_OFF /
  REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V7 Home Editorial Final

- Saga Member canonical main `83b969d7c77a2ce8015fb087074d3d59e7acea39`
  (PR #21) aktif pada Vercel production deployment
  `dpl_7ZMPhGXxmfFG4SyUkXFZe2zWjGym` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- V7 mematangkan Beranda sebagai lobby harian mobile 320–430 px: sapaan dan
  wallet lebih ringkas, shortcut dua kolom, agenda Studio prioritas, status
  Points pendamping, tier journey editorial, serta activity timeline.
- Coffee dan Studio memakai placeholder foto sintetis terkurasi dengan WebP
  480/960. Carousel memiliki autoplay empat detik, progress waktu, pause,
  manual navigation, swipe, image loading/fallback, viewport/tab pause, dan
  reduced-motion. Teks, status, angka, CTA, serta Feather icon tetap code-native.
- 97/97 test, canonical-main CI `33790573528`, browser UAT lokal dan publik
  lima viewport, nol broken image/console error/overflow, serta route dan
  carousel interaction lulus.
- Status `CONFIRMED / SAGA_MEMBER_V7_HOME_FINAL_PRODUCTION_DEPLOYED /
  PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF / REAL_PROVIDER_OFF /
  REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V6 Daily Lobby

- Saga Member canonical main `85a6f8bc4151e414bb0ca7235922162d0d914190`
  (PR #20) aktif pada Vercel deployment
  `dpl_CqeoVBX1Q11ZKc4C4p2tVRkXkMLv` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- Sepuluh batch khusus Beranda mengubahnya menjadi `Saga Daily Lobby` dengan
  sapaan waktu lokal, membership wallet yang lebih ringkas, empat shortcut,
  konteks harian, tier journey, activity, dan carousel empat cerita untuk
  Coffee, Studio, Quest, serta Reward.
- Carousel berpindah setiap empat detik, dapat dijeda, dipilih manual, dan
  digeser; autoplay berhenti setelah interaksi, saat keluar viewport/tab, dan
  ketika reduced-motion aktif. Teks/CTA tetap code-native dengan Feather icon.
- 93/93 test dan canonical-main CI `33786940481` lulus. Browser UAT mencakup
  320/360/390/412/430 px, autoplay/manual/pause, axe nol critical/serious,
  touch target 44 px, offline shell, dan public remote UAT tanpa error.
- Status `CONFIRMED / SAGA_MEMBER_V6_DAILY_LOBBY_PRODUCTION_DEPLOYED /
  PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF / REAL_PROVIDER_OFF /
  REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V5 Urban Coffee Club

- Saga Member canonical main `f11172a8540263c4394666fb4f722e15546f9bba`
  (PR #19) aktif pada Vercel deployment
  `dpl_EQ64iVww84S8DsSbSLVY8W1MhVoW` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- V5 menjalankan 10 wave, 20 batch, dan 60 micro-sprint untuk memperbarui
  Beranda, Jelajah, Pass, Reward, Profil, serta route sekunder sebagai mobile
  Urban Coffee Club yang lebih editorial, ringkas, dan konsisten.
- Sistem visual memakai Plus Jakarta Sans, Feather icon, komposisi
  paper/espresso/lime, tiga tekstur SVG lokal, gradient terbatas pada wallet
  dan Pass, serta motion transform/opacity 90–180 ms dengan reduced-motion.
- 90/90 test dan canonical-main CI `33784325181` lulus. Browser UAT mencakup
  320/360/390/412/430 px, axe nol critical/serious, typography minimum 12 px,
  target sentuh 44 px, nav clearance, filter/search, feedback, secondary route,
  offline/fallback, dan public remote UAT.
- Status `CONFIRMED / SAGA_MEMBER_V5_PRODUCTION_DEPLOYED /
  PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF / REAL_PROVIDER_OFF /
  REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V4 Editorial Coffee Utility

- Saga Member canonical main `99ca02a06bb85d52570d35454cd5c3c0a0d4087d`
  (PR #18) aktif pada Vercel deployment
  `dpl_58yvx5Me4wLb3xwgBMnaczZmmGGY` melalui stable public URL
  `https://saga-member-platform.vercel.app`.
- V4 mengubah lima primary route menjadi mobile editorial utility: membership
  wallet dan tier story di Beranda, search-first Jelajah, Pass full-focus,
  Points/Quest/Reward utility, serta Profil dengan grouped settings.
- Sistem visual memakai Plus Jakarta Sans, Feather icon, espresso/paper/milk/
  Saga Lime, grain dan halftone lokal, gradient dua stop, serta motion
  transform/opacity maksimal 200 ms dengan reduced-motion.
- 90/90 test, canonical-main CI `33781525327`, UAT 320/360/390/412/430 px,
  axe nol critical/serious, offline/fallback, dan remote public UAT lulus.
- Status `CONFIRMED / SAGA_MEMBER_V4_PRODUCTION_DEPLOYED /
  PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF / REAL_PROVIDER_OFF /
  REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member V3 Contemporary Coffee Club

- Saga Member canonical main `fd2d50c10ecbeafb5bf99525687da5a06f123013`
  (PR #17) aktif pada Vercel deployment
  `dpl_7TMg8jigjcvMrxL6FegfF8wXhfrL` melalui stable URL
  `https://saga-member-platform.vercel.app`.
- Primary-route hero tidak lagi memakai karakter generated. Beranda, Jelajah,
  Pass, Reward, dan Profil memakai object art code-native, palet route-specific,
  warm gradient terkendali, Plus Jakarta Sans, dan Feather icon.
- Jelajah memiliki pencarian serta filter Coffee/Studio/Quest; Reward memiliki
  filter availability. Seluruh aksi tetap memakai fixture dummy dan tidak
  memanggil backend, auth, provider, atau data pelanggan nyata.
- CI PR `33778916626`, 86/86 test, UAT 320/360/390/412/430 px, axe nol
  critical/serious, offline shell, image fallback, filter/search, dan remote
  public smoke lulus.
- Status `CONFIRMED / SAGA_MEMBER_V3_PRODUCTION_DEPLOYED /
  PUBLIC_DUMMY_DEMO_ACTIVE / REAL_BACKEND_OFF / REAL_PROVIDER_OFF /
  REAL_DATA_OFF / PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

### Saga Member Gen Z mobile UI public dummy production

- Saga Member canonical main `0612165bf24d7ee767a287b09c5319a617de6f4a`
  (PR #15 dan contrast hotfix PR #16) aktif pada
  `https://saga-member-platform.vercel.app` melalui Vercel deployment
  `dpl_EfS6TXf6b7p2CmrzzfX5zGPnNMXz`.
- Program 10 macro phase, 34 batch, dan 136 micro-sprint sudah dieksekusi.
  IA mobile final adalah Beranda, Jelajah, Pass, Reward, dan Profil; Aktivitas,
  Inbox, Quest, detail Reward, dan Booking menjadi layar sekunder.
- Runtime memakai 28 aset approved dari library Wave A-E dengan 56 derivative
  WebP 320/640, registry surface, fallback legacy, feature flag rollback,
  Plus Jakarta Sans lokal, dan Feather-compatible icon.
- Canonical-main CI `33773061967` lulus. Production UAT lulus pada 320, 360,
  390, 412, dan 430 CSS px: nol overflow/broken image/console error, target
  sentuh 44 px, axe nol critical/serious, seluruh primary/secondary route,
  offline restart, dan broken-image recovery lulus.
- Status `CONFIRMED / SAGA_MEMBER_GENZ_UI_PRODUCTION_VALIDATED /
  PUBLIC_DUMMY_DEMO_ACTIVE / VERCEL_PRODUCTION_DEPLOYED / REAL_BACKEND_OFF /
  REAL_PROVIDER_OFF / REAL_DATA_OFF / PRODUCTION_ACTIVATED=false /
  BUSINESS_READY=false`. Ini adalah production-hosted dummy UI, bukan akun,
  transaksi, provider, pilot outlet, atau backend member production.

### Saga Member Gen Z visual library Wave A-E

- Andreas mengunci arah visual Saga Member sebagai contemporary Indonesian
  Gen Z coffee-and-creator: semi-editorial flat/vector-like, mobile-first,
  memakai espresso, kakao, karamel, cement, off-white, dan muted sage.
- Exact local source `6be4ced` menambahkan 76 aset Wave B-E; bersama enam aset
  Wave A, library tervalidasi berisi 82 aset. Cakupan B-E meliputi hero,
  Jelajah, Member Pass, Profil, Quest, Reward, empty state, system state, dan
  tekstur.
- Aset ilustrasi tidak memuat UI, logo palsu, status, CTA, points, XP, tier,
  atau nilai bisnis. Elemen fungsional tetap code-native dengan Feather icon
  dan Plus Jakarta Sans.
- Test 76/76, review mobile 390x844, 76/76 image load, nol broken image, nol
  horizontal overflow, dan axe WCAG A/AA nol violation lulus.
- Gate generation ini sekarang historis. Library sudah dipasang selektif
  route-by-route oleh main `0612165...`; 28 aset aktif dan 54 aset lain tetap
  menjadi candidate/fallback. Status aktif mengikuti bagian production di
  atas.

### Proposal integrasi UI/UX Saga Member Gen Z

- Exact local source `0f8fc5d` menyediakan strategy V2 untuk mengintegrasikan
  Wave A-E melalui 10 macro phase, 34 batch, dan 136 micro-sprint.
- Target IA memakai lima tujuan mobile: Beranda, Jelajah, Pass, Reward, dan
  Profil. Aktivitas direncanakan menjadi layar sekunder; viewport lebih lebar
  tetap menampilkan kanvas mobile maksimal 430 CSS px.
- Program mencakup registry aset, feature flag, route-by-route integration,
  state matrix, image optimization, offline cache, mobile UAT, Preview exact
  commit, stable-link rollout, dan rollback.
- Strategy telah disetujui dan dieksekusi. Statusnya `CONFIRMED /
  IMPLEMENTED / PRODUCTION_VALIDATED`; business readiness tetap false karena
  seluruh data serta integrasi nyata tetap OFF.

### Saga Member production internal alpha D0

- Saga Member main `9a914d148bb6773e03afd0c2b45efa39683afdb4`
  (PR #14) sekarang menjalankan `PUBLIC_DUMMY_DEMO` sebagai aplikasi statis
  publik pada `https://saga-member-platform.vercel.app`. Pengunjung langsung
  masuk ke Beranda tanpa login, password, OTP, cookie sesi, atau provider auth.
- Seluruh isi Home, Reward, Jelajah Saga, Aktivitas, dan Profil adalah fixture
  dummy/simulasi. Fungsi `/api/auth`, helper auth, serta empat environment
  variable auth lama telah dihapus dari runtime aktif; deployment Vercel tidak
  memiliki Function maupun environment variable.
- PR CI `33690103124` dan canonical main CI `33690188252` lulus. Unit 40/40,
  browser acceptance, Vercel acceptance, dependency audit nol vulnerability,
  serta remote UAT 390x844 dan 1440x900 pada URL stabil lulus tanpa request
  auth/backend/provider.
- Status kanonik demo ini `CONFIRMED /
  SAGA_MEMBER_PUBLIC_DUMMY_DEMO_VALIDATED / VERCEL_PRODUCTION_DEPLOYED /
  REAL_BACKEND_OFF / REAL_PROVIDER_OFF / REAL_DATA_OFF / BUSINESS_READY=false`.
  Ini adalah production-hosted demo, bukan login member nyata, production
  backend, pilot transaksi, provider activation, atau business-ready.

- Home dashboard mobile-first kini tervalidasi pada Saga Member main
  `c2754dcf5fe5cccc10993b0eb50a10003949c32e` (PR #10). Beranda menyajikan
  empat destinasi scan-first Coffee, Studio, Reward, dan Quest, progress tier,
  Points terdekat berakhir, booking berikutnya, aktivitas terbaru, Member Code
  bertopeng, structural skeleton, serta disclosure freshness yang fail-closed.
- Customer Platform main `7b58d2ae62c564312d4a6adfc696c1a4f1a243eb`
  (PR #8) menjadi authority untuk proyeksi `tierProgress` dan `pointsLots`
  publik tanpa mengekspos ID ledger atau referensi transaksi. Customer
  canonical main CI `33679725411` dan Member canonical main CI `33679750600`
  lulus.
- Full Member 40 test, browser UAT mobile/desktop, zoom 200%, reduced motion,
  offline shell, WCAG otomatis nol Critical/Serious, audit dependency, header
  keamanan, dan exact-asset protected Preview verification lulus. Status
  `SAGA_MEMBER_FINALIZATION_PREVIEW_VALIDATED`; Customer Platform baru belum
  dideploy, provider/ring/NFC tidak berubah, dan business readiness tetap
  false.
- URL publik kanonik Saga Member sekarang
  `https://saga-member-platform.vercel.app`. Alias stabil tersebut menunjuk
  exact Preview tervalidasi dari main `c2754dcf...`, memberi HTTP 200 publik,
  dan tetap menampilkan D0 fail-closed tanpa login, fixture interaktif, data,
  provider, atau backend production. URL deployment unik tidak menjadi link
  pengguna dan tidak ada `vercel --prod` atau promote.

- Consent akun berversi dan pemulihan sesi kini memiliki authority kanonik pada
  Customer Platform main `fa3502c5f022305293f0c4142315bfe60cc455a7`
  (PR #7). OTP mengembalikan kebutuhan consent; completion memakai CSRF dan
  optimistic member version; inventory sesi hanya mengekspos metadata aman;
  revoke perangkat lain dan logout-all bersifat member-scoped.
- Saga Member main `70e857393201ec212f832dd17681d1d20f96e821`
  (PR #9) menghubungkan recovery onboarding, consent persistence, daftar sesi,
  revoke perangkat lain, dan dialog konfirmasi aksesibel. Full 34 test,
  browser UAT mobile/desktop, WCAG otomatis nol Critical/Serious, zoom 200%,
  reduced motion, offline shell, audit dependency, dan D0 Preview check lulus.
- Slice tervalidasi pada protected Vercel Preview saja. Customer Platform baru
  belum dideploy, stable production D0 tetap deployment lama, dan tidak ada
  provider, API bisnis publik, alias production, ring, atau business-readiness
  yang diaktifkan. Status `SAGA_MEMBER_FINALIZATION_PREVIEW_VALIDATED`.

- Auth-entry hardening tersedia hanya pada protected Vercel Preview dari exact
  main source `f778a301a5e638f658a3bdce9e26c052e242bccd` (PR #8).
  UI email/OTP kini responsive, error tampil dekat input, dan Google jujur
  berstatus disabled sampai provider resmi diotorisasi.
- Artefak publik tidak lagi membawa OTP uji reusable atau placeholder token.
  Synthetic challenge bersifat acak, sementara, attempt-limited, single-use,
  replay-denied, dan hanya hadir pada loopback private simulation.
- PR CI `33667354949` dan canonical main CI `33667470527` lulus bersama 31
  test, browser mobile/desktop, WCAG otomatis, invalid-code/replay denial,
  dependency audit, serta exact-asset protected-preview checks.
- Status slice `SAGA_MEMBER_FINALIZATION_PREVIEW_VALIDATED`; stable production
  D0, private VPS, Customer Platform, database, Resend/Google, API bisnis,
  alias production, dan business readiness tidak berubah atau diaktifkan.
  Gap consent pada slice ini ditutup kemudian oleh authority commit
  `fa3502c5f022305293f0c4142315bfe60cc455a7` dan Member commit
  `70e857393201ec212f832dd17681d1d20f96e821`, tanpa deploy backend.

- Finalization slice pertama tersedia hanya pada protected Vercel Preview dari
  exact main source `346869577c5a2cfeb4d3bd9431f167f18cd10f99` (PR #7).
  Fondasi visual memakai Plus Jakarta Sans self-hosted, Feather-compatible SVG,
  palet espresso/coklat, abu-semen, putih, serta tekstur semen/kayu ringan.
- PR CI `33660604668` dan canonical main CI `33660963291` lulus. Unit/contract,
  browser mobile-desktop, WCAG otomatis, zoom 200%, reduced motion, keyboard,
  offline, audit dependency, dan remote preview asset/runtime checks lulus.
- Status slice `SAGA_MEMBER_FINALIZATION_PREVIEW_VALIDATED`; preview tetap
  terlindungi dan fail-closed. Stable production D0, backend VPS, database,
  login, provider, API bisnis, alias production, dan business readiness tidak
  berubah atau diaktifkan.

- Frontend fail-closed D0 dari exact Member source
  `c8c776407160c1af7692a068f6a3930ac6ea5b16` kini juga terpasang pada target
  production Vercel `dpl_6QdcYS8XUTTjV7v7tfQ4SL211Q73` dengan alias
  `saga-member-platform.vercel.app`. Target ini dilindungi Vercel
  Authentication dan hanya menampilkan shell inactive; ia bukan jalur login
  atau koneksi ke backend VPS.
- Remote build contract, security headers, exact-asset hash, dan browser UAT
  mobile/desktop lulus. Shell mengekspos nol form, nol navigasi member, nol
  console error, dan nol request API bisnis.
- Saga Member kini terpasang pada existing private VPS sebagai release
  `20260902T1526Z-f763fc1-2eaa353` dengan source Customer
  `f763fc19d8463cf2120387b0d06a57ffa5c868f7` dan Member
  `2eaa35334e59dc2656b98816db6bdc020c478a8f`.
- State kanoniknya `SAGA_MEMBER_PRODUCTION_DEPLOYED_INTERNAL_ALPHA` pada ring
  D0: runtime production dan database terisolasi aktif, tetapi seluruh route
  bisnis, provider, public registration dan exposure publik tetap OFF.
- Remote synthetic/Chrome UAT, forced RLS, backup/restore, checksum dan rollback
  rehearsal lulus. Denial D0 terbukti tidak mengubah revision/hash/timestamp.
- Ini bukan `PRODUCTION_ACTIVATED`, public app launch, multi-outlet, commercial
  tenant, business-ready, atau Goal 4 complete.
- R0 menunggu exact domain, DNS/TLS, Resend terverifikasi, hashed internal
  allowlist, activation passport berumur pendek dan UAT ulang. Gateway/QRIS,
  Push, SagaBook live connector, NFC, printer, outlet kedua dan R3-R6 tetap OFF.

### Riwayat Saga Member local internal alpha dan Goal 2 local validation

- Saga Member dan Customer Platform memiliki private canonical source terpisah
  dari Contracts dan SagaOPS.
- Local alpha membuktikan Email OTP fixture, Member PWA, Points/XP/Tier,
  Voyager, Reward, Card, Quest, Push in-app fallback, SagaBook handoff, dan
  server-owned authority/replay boundaries.
- Goal 1 tetap diterima sebagai `LOCAL_INTERNAL_ALPHA_ACCEPTED`. Goal 2 kini
  diterima hanya pada scope `GOAL_2_LOCAL_VALIDATED`; staging sengaja dilewati
  untuk scope saat ini.
- Status irisan ini: `CONFIRMED / SOURCE_PUSHED / GOAL_2_LOCAL_VALIDATED /
  STAGING_SKIPPED / IMPLEMENTED_NOT_DEPLOYED / PRODUCTION_UNCHANGED /
  BUSINESS_READY=false`; ia tidak mengaktifkan provider, customer pilot, atau
  production.
- Goal 3 kini dieksekusi sampai batas lokal/kanonik: 20 wave, 120 batch, dan
  480 micro-sprint tercatat; 124 `LOCAL_PASS`, 108 `PARTIAL_LOCAL`, 118
  `EXTERNAL_GATE`, dan 130 `WAITING_PREREQUISITE`. Paket ops privat exact
  `e3a54319dfcefe9a3f2774c24f496e51b04e7197` dan CI exact commit lulus.
- Status Goal 3: `GOAL_3_LOCAL_CANONICAL_EXECUTED /
  ZERO_NEW_SPEND_LOCKED / EXISTING_VPS_AUDITED / EXTERNAL_RUNTIME_NO_GO /
  STAGING_NOT_PROVISIONED / PILOT_NOT_STARTED /
  IMPLEMENTED_NOT_DEPLOYED / PRODUCTION_UNCHANGED / BUSINESS_READY=false`.
  Goal 3 belum complete; independent review, durable runtime, provider nyata,
  commissioning, pilot, dan production tetap gate terpisah.
- Pada 2 September 2026 Andreas mengganti opsi paid staging menjadi kebijakan
  nol biaya baru. Hanya domain/VPS yang sudah aktif boleh dipakai setelah audit
  fail-closed. Audit read-only menemukan disk root 83%, staging legacy yang
  bertabrakan, monitoring staging gagal, serta Customer Platform masih
  local-alpha tanpa durable PostgreSQL serving integration. Tidak ada purchase,
  resource, DNS, database, provider, pilot, atau perubahan production.
- Seluruh 432 micro-sprint Goal 4 kini memiliki disposition konservatif: 40
  `LOCAL_PASS`, 107 `PARTIAL_LOCAL`, 88 `EXTERNAL_GATE`, dan 197
  `WAITING_PREREQUISITE`. Baseline Goal 3 terbaru kembali lulus 17/17 local
  gate dan lima source candidate terinventaris sebagai clean/canonical.
- Statusnya `GOAL_4_ZERO_COST_PREPARATION_EXECUTED /
  ROUTE_EXECUTION_NO_GO / PRODUCTION_UNCHANGED / BUSINESS_READY=false`, bukan
  Goal 4 complete. Incremental spend tetap Rp0; tidak ada provider call,
  customer data, VPS/DNS, deployment, pilot, route scale, atau production
  mutation. Exact ops `b1ec6022e2cb3b0ceb6def9a9c73ce42ac0d8bd3` dan CI
  exact commit lulus.
- Strategi Goal 5 kini tervalidasi sebagai fase **Sustainable Portfolio
  Expansion & Ecosystem Operating System**: 20 wave, 120 batch, 40
  macro-sprint, 480 micro-sprint, 60 risiko, 20 automatic safety checkpoint,
  dan 108 trace row dari Goal 4. Preparation read-only/local/synthetic boleh
  berjalan tanpa owner-wait pada incremental budget Rp0.
- Status Goal 5 `STRATEGY_VALIDATED / ZERO_COST_UNATTENDED_PREP_READY /
  ENTRY_NO_GO / ROUTE_EXECUTION_NOT_STARTED / PRODUCTION_UNCHANGED`. G417 Goal
  4, exact route, independent review dan scope masih belum diterima; planning
  ini tidak mengizinkan purchase, provider, VPS/DNS, customer data, merge,
  deployment, activation atau NFC. Exact ops
  `075a3e86c852568b67797cfb40bb764e58434167`; CI exact commit lulus.
- Seluruh 480 micro-sprint Goal 5 kini memiliki disposition konservatif: 59
  `LOCAL_PASS`, 119 `PARTIAL_LOCAL`, 106 `EXTERNAL_GATE`, dan 196
  `WAITING_PREREQUISITE`. Dua belas kategori preparation lokal/Rp0 dijalankan;
  fresh source baseline kembali lulus 17/17 dan lima canonical candidate
  terinventaris clean melalui audit read-only.
- Status eksekusinya `GOAL_5_ZERO_COST_PREPARATION_EXECUTED /
  ROUTE_EXECUTION_NO_GO / PRODUCTION_UNCHANGED / BUSINESS_READY=false`, bukan
  Goal 5 complete. Tidak ada purchase, provider, data pelanggan, VPS/DNS,
  merge, deployment, activation, ring advancement atau NFC. Exact ops
  `058ab3dc4724b808d248e61b2c42de032c1a671a`; CI exact commit lulus.
- Strategi Goal 6 kini tervalidasi sebagai fase **Durable Portfolio Institution
  & Strategic Ecosystem Expansion**: 22 wave, 132 batch, 44 macro-sprint, 528
  micro-sprint, 66 risiko, 22 automatic safety checkpoint, dan 120 trace row
  dari Goal 5. Seluruh 10 role SAGADEVS tercakup.
- Status Goal 6 `GOAL6_STRATEGY_VALIDATED /
  ZERO_COST_UNATTENDED_PREP_READY / ENTRY_NO_GO /
  ROUTE_EXECUTION_NOT_STARTED / PRODUCTION_UNCHANGED / BUSINESS_READY=false`.
  Goal 5 belum complete dan G519 belum diterima; 365-day proof tidak dapat
  diganti simulasi. Preparation lokal/read-only/synthetic boleh berjalan tanpa
  owner-wait pada Rp0, sedangkan purchase, provider, data nyata, VPS/DNS,
  merge, deploy, activation, network expansion dan NFC tetap dilarang/OFF.
  Exact ops `f557f31bb0b04cfac4ac8399a33ab0ab4cc5336f`; CI run
  `33561290143` lulus.
- Program eksekusi Goal 0–6 kini memiliki one-command local pilot launcher dan
  hub loopback yang menghidupkan Member PWA, Customer API, serta SagaOPS
  operator UAT dengan credential sintetis runtime-only. Fresh component
  baseline lulus Contracts 11/11, Customer 47/47, Member 18/18 plus browser,
  dan SagaOPS 76/76.
- Status slice ini `ALL_GOALS_LOCAL_EXECUTION_STARTED /
  LOCAL_PILOT_LAUNCHER_VALIDATED / ZERO_NEW_SPEND /
  PRODUCTION_UNCHANGED / BUSINESS_READY=false`. Provider tetap simulator,
  data nyata tidak dipakai, NFC OFF, dan durable PostgreSQL/external runtime
  belum diterima. Exact ops `65615c42760e952f85acf4d1545464746e91673f`;
  CI run `33562643115` lulus.

## Gap utama

- Memisahkan control plane dari operational module tanpa merusak production.
- Multi-operator identity dan permission.
- Adapter per produk.
- Unified observability tanpa membocorkan business data.
- Saga AI grounded retrieval.

## Ide konten

- Mengapa multi-product platform tidak boleh menjadi satu database besar.
- Shared identity vs shared permission.
- Control plane untuk SaaS portfolio.
