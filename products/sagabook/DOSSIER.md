# SagaBook Dossier

## 2026-12-03 - Voucher studio untuk sesi weekdays tersimpan di production

**CONFIRMED / PRODUCTION_ACTIVATED khusus konfigurasi voucher.** Atas instruksi Andreas, voucher persentase baru pada studio founder disimpan lewat API promo native dengan akses Owner terautentikasi. Cakupan seluruh paket/cabang/resource, periode penukaran dan tanggal sesi dibatasi, serta hari sesi hanya Senin–Jumat. Pembatasan mengikuti tanggal sesi, sehingga memasukkan kode pada hari kerja tidak membuat sesi akhir pekan memenuhi syarat. Mode durasi tidak menambahkan kuota pemakaian. Kode, nilai diskon dan rincian operasional kampanye disimpan restricted, bukan dipublikasikan melalui knowledge ini; banner promosi baru tidak diaktifkan.

Readback memastikan seluruh aturan tersimpan. Preview voucher memverifikasi tujuh paket aktif, tanggal awal/akhir yang memenuhi syarat, penolakan Sabtu/Minggu dan tanggal di luar periode. Preview tidak membuat booking/pembayaran atau menaikkan jumlah pemakaian voucher; promo lama tetap utuh. Source runtime [1025bf87](https://github.com/notyourgas/sagabook/commit/1025bf875b29339e1e92a39e7b697d5e98ff6354), release `20261201143515-1025bf8`, diverifikasi langsung. Tidak ada perubahan kode, deployment, schema, harga SaaS atau pengaturan provider. BUSINESS_READY produk tidak dinilai ulang. Sumber: instruksi Andreas dan native API save/readback/eligibility. File terdampak: PRODUCT/DOSSIER/CHANGELOG SagaBook, portfolio/root changelog, master knowledge, sync status dan DECISIONS (DEC-343).

## 2026-12-01 - Tarif tunggal SagaBook aktif untuk perpanjangan

**CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED.** Paket SagaBook Rp400.000/bulan mencakup satu cabang. Setiap cabang tambahan Rp250.000/bulan. Custom domain opsional Rp100.000/akun/bulan. Pelanggan membeli dan memperpanjang domain sendiri. Pelanggan lama mengikuti tarif baru mulai perpanjangan berikutnya. Hak pada periode yang sudah dibayar berlaku sampai akhir periodenya.

SagaBook [1025bf87](https://github.com/notyourgas/sagabook/commit/1025bf875b29339e1e92a39e7b697d5e98ff6354) aktif pada rilis `20261201143515-1025bf8`. Komponen billing Saga Platform [a7a570f0](https://github.com/notyourgas/sagabook/commit/a7a570f0dc5ce2525531d2cd5d4f5957e3290e4e) aktif pada rilis `20261201145718-a7a570f`. Restore terisolasi dan pemeriksaan produksi lulus. Halaman harga dan katalog billing bertanda tangan memuat satu paket dengan simulasi Rp400.000, Rp650.000, dan Rp750.000. Pelunasan transaksi produksi belum diuji.

## 2026-11-30 - QRIS TokoPay aktif untuk checkout baru SagaBook

**CONFIRMED / PRODUCTION_ACTIVATED.** Pada rilis 20261130082014-c79627c, gateway pusat checkout SagaBook beralih ke TokoPay QRIS Simple Order melalui pengaturan Super Admin. Readback terautentikasi menunjukkan gateway produksi aktif dan terkonfigurasi. Proyeksi pembayaran semua studio dengan profil SagaDev Gateway aktif menampilkan QRIS TokoPay dan menghapus pilihan Virtual Account dari gateway pusat. Konfigurasi DOKU untuk callback transaksi lama tetap tersedia, dan provider di Saga Platform terpisah tetap DOKU. Health SagaBook merespons HTTP 200. Pembuatan QRIS telah diuji tanpa pembayaran. Pelunasan dan settlement TokoPay melalui checkout SagaBook belum diverifikasi.

## 2026-11-30 - Rilis jalur QRIS TokoPay SagaBook

**CONFIRMED / PRODUCTION_DEPLOYED.** Kode checkout TokoPay Simple Order [c79627ce](https://github.com/notyourgas/sagabook/commit/c79627ce13aa86d85a84eed9fa0622b7836d47c8) terverifikasi aktif pada rilis 20261130082014-c79627c. Backup terenkripsi, restore terisolasi, pemeriksaan runner dan verifikasi produksi independen lulus. Rilis pemulihan 20261128153109-62a3ba6 tersedia. Readback SagaBook masih menunjukkan DOKU sebagai provider pusat. Pergantian ke TokoPay menunggu autentikasi dan aksi pada panel Super Admin. Pembayaran lunas dan settlement TokoPay melalui SagaBook belum diuji.

## 2026-11-30 - Kandidat pemulihan QRIS TokoPay SagaBook

**CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED.** Andreas memilih TokoPay QRIS untuk checkout baru seluruh studio yang memakai SagaDev Gateway. Uji provider dari server SagaBook berhasil menghasilkan QRIS dengan Simple Order tanpa tautan bayar. Kandidat [c79627ce](https://github.com/notyourgas/sagabook/commit/c79627ce13aa86d85a84eed9fa0622b7836d47c8) memakai metode tersebut untuk QRIS gateway pusat produksi dan memakai halaman QRIS yang sudah ada. Uji kontrak checkout, pemakaian ulang sesi, callback router dan status lulus 27/27.

Rilis dan pergantian provider belum dilakukan. DOKU masih menjadi provider pusat SagaBook produksi pada release 20261128153109-62a3ba6. Runner membutuhkan minimal 4 GiB ruang kosong untuk verifikasi restore, melebihi kapasitas volume lokal yang tersedia. Pembayaran nyata dan settlement melalui SagaBook belum diuji.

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

## 2026-11-19 - SagaBook: kuantitas add-on bertumpuk pada semua paket

**CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED.** Atas instruksi Andreas, memilih add-on yang sama lagi pada booking manual kini menambah jumlahnya. Setiap baris menyediakan tombol tambah/kurang dan kolom jumlah bilangan bulat positif tanpa batas jumlah per jenis add-on. Berlaku untuk seluruh paket dan jenis add-on, termasuk print, waktu dan orang; ringkasan serta tagihan mengikuti jumlah dengan harga katalog server. Jalur add-on saat sesi tetap menerima penambahan berulang dan menjaga idempotensi retry.

Kapasitas peserta dan perpanjangan jadwal tetap aturan terpisah; jumlah add-on tidak otomatis mengubah keduanya. Form link manual existing tetap memerlukan admin untuk memasukkan tambahan. Tarif SaaS, entitlement dan visibilitas paket tidak berubah. Kandidat memperbarui dependency Laravel/Symfony secara terbatas untuk memenuhi pemeriksaan advisory wajib; tidak ada package baru atau migration/schema baru.

Source [d11a48f](https://github.com/notyourgas/sagabook/commit/d11a48f0fa96de9396aaaff7cf21af0016fc4b26) memuat perbaikan UI [377c915](https://github.com/notyourgas/sagabook/commit/377c915ce4fec674a8a59c41bc896fec1dacb305). Validasi kandidat final: 22 tes booking/add-on dengan 274 assertions, browser desktop/mobile dengan jumlah 101/125/150 serta native save/readback dan total, TypeScript/build, seluruh gate lokal wajib, serta pemeriksaan dependency PHP/npm lulus. Backup terenkripsi/offsite dan restore disposable dijalankan ulang untuk exact candidate final; bukti historis tidak diikat ulang. Sumber: instruksi Andreas, source dan hasil validasi native. Release `20261119053217-d11a48f` aktif dan terverifikasi: independent verifier 23/23 PASS, service sehat, maintenance mati dan migration tidak pending. Authenticated Owner UI production membuktikan pilihan berulang serta jumlah 100 untuk ketiga jenis add-on dan total preview sesuai katalog. Draft kosong tidak disimpan. Paket tersembunyi serta pilihan background tetap tersedia sesuai konfigurasi studio. Tidak ada transaksi/provider order produksi uji; BUSINESS_READY seluruh produk tidak diklaim. File terdampak: PRODUCT/DOSSIER/CHANGELOG SagaBook, portfolio/root changelog, master knowledge, sync status dan DECISIONS (DEC-331).

## 2026-11-19 - SagaBook: konfigurasi paket internal untuk booking manual

**CONFIRMED / PRODUCTION_ACTIVATED khusus konfigurasi katalog.** Atas instruksi Andreas, satu paket internal studio founder ditambahkan melalui API katalog native dengan sesi Owner terautentikasi. Paket aktif disembunyikan dari website dan tetap tersedia untuk admin serta link manual. Seluruh background aktif ditautkan; aturan konsumsi cetak dan packaging tersimpan eksplisit. Readback admin serta payload halaman publik/manual memverifikasi hasil, dan paket lama, relasi background lama serta tarif add-on existing tetap utuh. Detail master-data dan bukti operasional disimpan restricted.

Add-on orang/cetak tetap diproses admin. Link manual existing belum menyediakan pemilihan add-on atau menghitung otomatis biaya tambahan orang; pengajuan perlu diperiksa admin dan add-on berbayar dimasukkan sebelum konfirmasi. Batas peserta mengikuti kapasitas yang disetel pada paket; jatah gratis dijelaskan dalam deskripsi operasional, bukan aturan harga otomatis baru. Tidak ada booking/pembayaran uji atau perubahan stok fisik. Source aktif [ce07e76](https://github.com/notyourgas/sagabook/commit/ce07e76f9498591fcd1f7a15e0875f0e91fd619d), release `20261102101058-ce07e76`, diverifikasi ulang pada run ini. Tidak ada deployment kode atau migration baru; BUSINESS_READY dan uji transaksi nyata tidak diklaim. Sumber: instruksi Andreas, native API/readback, dan source runtime yang sama. File terdampak: PRODUCT/DOSSIER/CHANGELOG SagaBook, portfolio/root changelog, master knowledge, sync status, DECISIONS (DEC-330).

## 2026-11-02 - SagaBook: visibilitas paket aktif di production

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED untuk source [ce07e76](https://github.com/notyourgas/sagabook/commit/ce07e76f9498591fcd1f7a15e0875f0e91fd619d), release `20261102101058-ce07e76`. Milestone ini menutup status IMPLEMENTED_NOT_DEPLOYED pada checkpoint implementasi [14edc95](https://github.com/notyourgas/sagabook/commit/14edc95f7c7cb8b397ee5b09d7ac71f428a122c4). Pilihan Tampil/Sembunyikan di website sudah tersedia di Katalog > Paket > Edit, terpisah dari status aktif/Draft. Paket aktif tersembunyi tetap dapat dipilih pada booking manual admin dan QR/link manual yang diaktifkan studio; harga dihitung dari katalog server. Booking publik baru, availability publik, preview website dan pilihan pergantian paket customer menyaring paket tersembunyi. Detail dan retry pembayaran booking lama tetap didukung dengan akses sah.

Migration aditif visibilitas berhasil diterapkan; seluruh paket existing tetap tampil secara default. Uji restore MySQL dengan profil khusus membuktikan default boolean, perilaku hide, serta keutuhan paket, pengaturan, booking dan add-on sebelum/sesudah migration. Backup terenkripsi/offsite, checksum, disposable restore exact-candidate, seluruh gate native release, full PHP suite, build, persistence/browser dan audit wajib PASS; independent verifier 23/23 PASS dengan snapshot stabil, service sehat, maintenance mati dan migration tidak pending. Git Bash portable existing dipakai melalui konfigurasi environment yang didukung; working copy allowlist mengikuti LF repository. Batas memori ditambahkan hanya pada MySQL disposable lokal, tanpa perubahan konfigurasi MySQL production. Checkpoint gagal awal dipertahankan; tidak ada receipt historis yang diikat ulang atau assertion yang dilemahkan.

Authenticated Owner UI menyimpan paket aktif tersembunyi dan konfigurasi katalog studio yang diminta Andreas. Readback database serta payload publik/manual membuktikan paket tersembunyi tidak muncul di website tetapi tersedia pada jalur manual/QR. Form QR dan admin memuat harga katalog; kalkulasi paket ditambah add-on sesuai. Detail master-data studio disimpan restricted dan tidak dipublikasikan di knowledge; harga SaaS serta entitlement tetap. Pengaturan ini tidak mengubah stok fisik. Pengujian tidak membuat booking, pembayaran/provider order atau persetujuan privasi customer baru.

Rollback source sebelum fitur tersedia tetap memerlukan guard visibilitas setelah ada paket aktif tersembunyi: gunakan pembaca kompatibel atau tahan booking publik pada scope terdampak sampai aturan visibilitas terjaga. Tidak ada migrate-down atau restore database otomatis. Source rollback sebelum rilis tersimpan; ini bukan klaim actual rollback drill maupun BUSINESS_READY seluruh produk. Acceptance transaksi/provider/pilot lain mengikuti gate terpisah. Sumber: instruksi aktivasi dan konfigurasi Andreas, exact commit/release, native terminal result, independent verifier dan authenticated production UI/readback. File sinkronisasi: PRODUCT/DOSSIER/CHANGELOG SagaBook, portfolio/root changelog, master knowledge, sync status dan DECISIONS (DEC-321).

## 2026-11-02 - SagaBook: paket tersembunyi tetap tersedia untuk booking manual

CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED untuk source [14edc95](https://github.com/notyourgas/sagabook/commit/14edc95f7c7cb8b397ee5b09d7ac71f428a122c4), branch `codex/sagabook-package-visibility-20261102`. Atas permintaan Andreas, editor Katalog > Paket menyediakan pilihan **Tampil di website** atau **Sembunyikan dari website**, terpisah dari status aktif/Draft. Paket aktif yang disembunyikan tetap bisa dipilih pada booking manual admin dan QR/link booking manual yang diaktifkan studio, dengan harga katalog dihitung oleh server. Paket lama tetap tampil secara default; client lama yang tidak mengirim visibilitas mempertahankan pilihan tersimpan.

Sebelumnya menyembunyikan melalui Draft juga menghilangkan paket dari booking manual. Kini katalog dan preview website menyaring paket tersembunyi; submit/availability publik serta pilihan pergantian paket customer tidak dapat menawarkan paket tersebut. Detail booking lama dan retry pembayaran paket yang sama dengan token sah tetap berjalan. Izin katalog, scope studio/cabang, pemeriksaan paket aktif dan kontrol konflik edit dipertahankan. Fitur tidak mengubah nominal harga paket atau memperluas akses admin.

Validasi lokal: 105 test PHP dengan 825 assertions PASS (17 kontrak fitur/customer center dan 88 regresi katalog/publik/manual), dua test browser desktop/mobile PASS untuk hide/save/reload/show dan overflow, typecheck critical serta halaman paket, build Vite, PHP syntax, Pint migration/test baru dan diff check PASS. Peringatan chunk besar existing tetap ada. Tidak ada dependency baru. Production dan data production tidak diubah pada task ini; tidak ada deployment, migration production atau UAT production untuk fitur ini. Migration aditif visibilitas masih harus diterapkan sebelum kode pembaca kolom diaktifkan melalui jalur rilis terotorisasi. BUSINESS_READY tidak diklaim. Sumber: permintaan Andreas, exact source commit dan hasil validasi lokal; bukan pembacaan runtime baru. File terdampak: PRODUCT/DOSSIER/CHANGELOG SagaBook, portfolio/root changelog, master knowledge dan sync status.

## 2026-11-01 - VA Multiple Banks aktif pada pilot studio

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED untuk source [5ffda40](https://github.com/notyourgas/sagabook/commit/5ffda40ff0f2486cde943324e356a3a6f3140ca8), release `20261101095852-5ffda40`. Atas pilihan Andreas terhadap Virtual Account (Multiple Banks), dua belas kanal VA langsung aktif pada satu studio milik founder: BRI, BNI, BSI, CIMB Niaga, Permata, Danamon, BTN, Bank Neo Commerce, Bank Sahabat Sampoerna, Sinarmas, VA by DOKU dan Maybank. Pelanggan memilih bank pada dropdown bertema studio; nomor VA ditampilkan di SagaBook. Readback publik menunjukkan dua belas pilihan pada studio tersebut, nol studio di luar pilot; pratinjau Owner production memuat dua belas opsi.

Status Active/Aggregator/SNAP API1.1, BIN/prefix merchant serta notifikasi diperiksa per kanal melalui dashboard DOKU. Seluruh kanal menggunakan DGPC dan mendukung nominal terkunci tipe C; Danamon memakai DYNAMIC_BILL yang mendukung Closed Payment. Dua belas URL notifikasi tersimpan dan dibaca ulang menuju handler SNAP existing. Credential, key, global Checkout dan cakupan studio dipertahankan. Allowlist SNAP mengikuti kanal yang dikenal serta metadata merchant terenkripsi, terpisah dari daftar metode hosted Checkout. ID kanal dicocokkan dengan [SDK resmi DOKU](https://github.com/PTNUSASATUINTIARTHA-DOKU/doku-php-library/blob/main/src/Commons/VaChannels.php).

Focused PHP 29/29 dengan 206 assertions PASS, termasuk fixture pembuatan VA untuk setiap kanal, penolakan metadata/bank tidak tersedia, isolasi studio, pemakaian ulang sesi dan callback. Semua gate native release, backup terenkripsi/offsite, disposable restore exact-candidate dan verifier production independen 23/23 PASS. Pemulihan awal mengalami kegagalan lokal yang tidak terulang pada diagnosis dan retry kanonik sebelum rilis. Tidak ada perubahan schema, dependency, harga atau kebijakan booking; tampilan bank dari rilis sebelumnya tetap digunakan. Platform tidak dirilis ulang. Tidak ada booking/order/provider VA/payment/refund/payout baru oleh agent; agregat sesi SNAP tetap satu pending sebelum/sesudah aktivasi.

Mandiri, BCA dan BJB belum mempunyai konfigurasi SNAP pada daftar akun yang diperiksa, sehingga tidak ditawarkan sebagai kanal langsung; logo paket layanan bukan bukti konfigurasi masing-masing bank. Aktivasi ini tidak membuktikan create/paid setiap bank secara live, inquiry paid, settlement atau keyboard iPhone fisik. Acceptance tersebut tetap OPEN dan BUSINESS_READY tidak diklaim. Pemulihan harus menghentikan pembuatan SNAP baru sambil menjaga key dan handler transaksi asal; jangan restore database otomatis. Sumber: pilihan/izin Andreas, dashboard merchant, vault/runtime readback, source dan hasil validasi.

## 2026-11-01 - Pemilih bank mengikuti tema studio

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED untuk source [6f0c012](https://github.com/notyourgas/sagabook/commit/6f0c0120a42c9df2ba2c7c82a8253f376895ccfc), release `20261101060150-6f0c012`. Dropdown bawaan browser diganti pemilih bank dengan font, warna, radius, fokus dan penanda pilihan yang mengikuti tema booking studio. Daftar panjang dapat digulir; touch target, navigasi keyboard, typeahead dan Escape dipertahankan. Komponen dipakai bersama pada langkah Bayar dan halaman VA. Deskripsi metode menjelaskan nomor tampil di SagaBook ketika bank langsung tersedia.

Typecheck UIUX, build dan lima skenario browser desktop/mobile PASS, satu kasus khusus mobile sengaja dilewati pada desktop. Fixture sebelas bank membuktikan perilaku daftar panjang dan pewarisan tema, bukan aktivasi sebelas bank merchant. Pemeriksaan native release, backup terenkripsi/offsite, disposable restore exact-candidate dan verifier production independen PASS. Tidak ada dependency, backend, schema, harga atau kebijakan booking yang berubah pada rilis ini; rollback source `8130facb5307974e0becb857b8c50c786ca6bd62` tersedia.

Andreas melaporkan booking berhasil; readback agregat menunjukkan satu sesi SNAP menunggu pembayaran. Ini mendukung penerimaan alur BRI dan tidak membuktikan paid atau settlement. Pilihan langsung production tetap BRI pada satu studio milik founder. Permintaan perluasan semua bank masih OPEN: sesi DOKU kedaluwarsa, hanya metadata BRI tersedia di vault/runtime, dan login ulang diperlukan untuk membaca status, BIN/prefix serta notifikasi tiap bank. Perbedaan kode kanal Checkout/SNAP juga harus dicocokkan sebelum bank tambahan diaktifkan. Tidak ada bank tambahan atau perluasan studio yang diaktifkan oleh rilis UI ini. Paid/settlement dan keyboard iPhone fisik tetap OPEN; BUSINESS_READY tidak diklaim. Sumber: instruksi/laporan Andreas, source, browser fixture dan runtime verification.

## 2026-11-01 - Kebijakan booking satu studio dipublikasikan

CONFIRMED / PRODUCTION_ACTIVATED untuk publikasi teks kebijakan pada satu studio milik founder, atas instruksi Andreas agar pelanggan bisa mencoba booking sendiri. Teks lama reschedule gratis lebih dari 48 jam diselaraskan dengan aturan efektif: minimal 24 jam, satu kali gratis per booking; permintaan berikutnya atau dekat jadwal melalui admin. Pembatalan sukarela memakai acuan refund layanan 100% pada minimal 48 jam dan 50% pada 24 hingga kurang dari 48 jam, dengan verifikasi dan persetujuan operator. Kondisi mendesak, ketidakhadiran dan kegagalan layanan studio mendapat peninjauan; tidak ada larangan refund menyeluruh. Potongan provider harus aktual, terverifikasi dan diinformasikan.

Syarat booking menjelaskan konfirmasi setelah verifikasi pembayaran, nominal/batas bayar sesuai tagihan, penanganan pembayaran ganda atau status tertunda, kedatangan 10 menit sebelum sesi, serta persetujuan promo dan publikasi foto yang opsional dan terpisah. Kebijakan bertanggal 1 November 2026 berlaku untuk booking baru yang menyetujuinya; bukan perubahan perjanjian booking lama secara otomatis.

Perubahan data melalui layanan pengaturan existing terbatas pada dua field kebijakan. Kandidat dan readback admin/publik identik; digest pengaturan lain serta proyeksi gateway tetap sama. Kedua dialog kebijakan dibaca ulang pada UI pelanggan dan dialog panjang dapat digulir. Source tetap [8130fac](https://github.com/notyourgas/sagabook/commit/8130facb5307974e0becb857b8c50c786ca6bd62), release `20261101020512-8130fac`; tidak ada rilis kode baru, perubahan harga, angka aturan finansial, studio lain, booking, refund atau payout oleh agent.

Booking publik aktif dan BRI direct tetap CONTROLLED_PILOT_ENABLED hanya pada studio tersebut. Halaman dikembalikan ke awal untuk uji mandiri; formulir kontak kosong dan persetujuan tidak dicentang agent. CREATE_VA_ACCEPTANCE_OPEN / PAID_ACCEPTANCE_OPEN / SETTLEMENT_ACCEPTANCE_OPEN serta keyboard iPhone fisik OPEN. Publikasi kebijakan bukan bukti pembayaran/settlement atau BUSINESS_READY. Sumber: instruksi Andreas, implementasi aturan existing, guarded production readback dan UI pelanggan.

## 2026-11-01 - Pilot BRI SNAP pada satu studio

CONFIRMED / PRODUCTION_DEPLOYED untuk SagaBook source [8130fac](https://github.com/notyourgas/sagabook/commit/8130facb5307974e0becb857b8c50c786ca6bd62), release `20261101020512-8130fac`. CONTROLLED_PILOT_ENABLED untuk VA BRI langsung pada satu studio milik founder; readback menunjukkan satu studio mendapat opsi bank langsung dan nol studio di luar pilot. Platform tetap pada source `6677c66b8783a3b6a55b97686293b2b54e5cf2d3`; alur Checkout pusat dan pilihan Owner lain dipertahankan.

Payload DGPC kini memakai prefix Sub-BIN merchant yang terverifikasi, dengan pemeriksaan konsistensi BIN/prefix/nomor VA dan pembatasan studio pada proyeksi publik maupun pembuatan transaksi. Public key merchant sudah terdaftar dan cocok dengan vault; satu autentikasi B2B production berhasil. Konfigurasi runtime tersimpan terenkripsi; Token URL dan notification BRI SNAP tersimpan serta dibaca ulang pada DOKU. Tidak ada credential atau metadata routing akun di knowledge publik.

Focused PHP 17/17 dengan 86 assertions PASS; semua gate native release dan independent verifier 23/23 PASS. Fresh backup terenkripsi/offsite dan disposable restore exact-candidate PASS. Tidak ada perubahan schema, dependency, harga atau aktivasi payout. Perbaikan caret native dan field detail 16px dari rilis sebelumnya tetap berlaku.

CREATE_VA_ACCEPTANCE_OPEN / PAID_ACCEPTANCE_OPEN / SETTLEMENT_ACCEPTANCE_OPEN. Belum ada booking/order SNAP baru atau pembayaran pada checkpoint ini; uji end-to-end dan keyboard iPhone fisik masih terbuka. Pilot bukan pembukaan semua bank/studio dan bukan BUSINESS_READY. Saat menghentikan pembuatan VA baru, pertahankan handler serta key untuk transaksi asal; jangan mengembalikan pilot aktif ke kode yang belum memahami batas studio.

## 2026-10-31 - DOKU Virtual Account aktif pada gateway pusat

CONFIRMED / PRODUCTION_ACTIVATED untuk provider DOKU VA. PAID_ACCEPTANCE_OPEN dan SETTLEMENT_ACCEPTANCE_OPEN; BUSINESS_READY tidak diklaim.

Gateway pusat Platform dan SagaBook telah beralih dari TokoPay ke DOKU Checkout production, dengan credential terenkripsi tersinkron. Source/runtime tetap SagaBook [22c7266](https://github.com/notyourgas/sagabook/commit/22c72666dad83cc0da4b1a820ca3883dc7aaadca) dan Platform [6677c66](https://github.com/notyourgas/sagabook/commit/6677c66b8783a3b6a55b97686293b2b54e5cf2d3); aktivasi ini mengubah konfigurasi, bukan merilis source baru. Credential TokoPay lama dipertahankan tanpa perubahan untuk callback/inquiry transaksi asal dan modul operational yang tetap memakai TokoPay. Order tidak pasti tidak dibuat ulang.

Allowlist production kedua runtime membatasi checkout ke 11 VA: BNI, BRI, BSI, CIMB, Permata, Danamon, BTN, BNC, BSS, Sinarmas dan DOKU. Daftar layanan merchant menunjukkan QRIS masih UPDATING; QRIS tidak dimasukkan ke allowlist. BCA, Mandiri dan BJB belum dikonfirmasi aktif. Maybank aktif pada layanan VA SNAP tetapi belum tercantum pada daftar DOKU Checkout yang diperiksa, sehingga belum dimasukkan. Nilai metode dicocokkan dengan [dokumentasi DOKU Checkout](https://developers.doku.com/accept-payments/doku-checkout/configuration/supported-payment-methods).

Andreas mengonfirmasi bahwa DOKU telah menyetujui penggunaan merchant untuk menerima dana booking studio mitra/pelanggan SagaBook. Satu checkout uji tanpa pembayaran berhasil dibuat melalui adapter yang sudah dirilis: HTTP 200 dan URL valid, lalu satu inquiry HTTP 200/PENDING. Uji ini tidak membuat booking pelanggan atau pembayaran, dan tidak membuktikan setiap bank, callback paid, lisensi setelah paid, atau settlement nyata. Label kelengkapan credential pada UI tetap dibedakan dari provider acceptance.

Readback production menunjukkan DOKU configured dan credential aligned di kedua runtime; health kedua aplikasi 200 dan layanan terkait active. Proyeksi publik profil gateway pusat mengikuti DOKU. Pilihan Owner yang menonaktifkan metode otomatis tidak diubah. Tidak ada perubahan harga/surcharge, refund atau payout. Otomatisasi payout DOKU tidak diaktifkan; fee/net/dana tersedia tetap memerlukan statement terpercaya.

Pemulihan harus mempertahankan kode handler DOKU/TokoPay saat menghentikan order DOKU baru. Sesudah terdapat order DOKU, jangan otomatis rollback ke kode lama yang kehilangan handler, mengalihkan order tidak pasti ke provider lain, atau restore database. Transfer manual mengikuti konfigurasi Owner yang sudah diverifikasi; TokoPay tidak dianggap kembali sehat hanya karena credential historis tersedia.

## 2026-10-28 - Bukti order API QRIS masih gagal

CONFIRMED, uji baru yang diminta Andreas: tepat satu permintaan QRIS Rp10.000
pada 10.42 WIB, tanpa pembayaran, memakai kredensial production dalam memori.
Lookup referensi baru negatif sebelum/sesudah; provider status0 dan tidak ada
QR/link bayar/ID transaksi. Pesan internal penyebab belum terverifikasi dan
tidak diasumsikan sama dengan error historis. PROVIDER_QR_ACCEPTANCE_OPEN.
Runtime `20261027054325-34dcf2a`; gateway booking tetap off/manual on. Tidak ada
booking, pembayaran, perubahan pengaturan atau deploy; tidak ada retry otomatis.

## 2026-10-27 - Selisih kertas closing mengikuti pemakaian manual

CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED. Andreas meminta selisih kertas
langsung berubah setelah input rusak/gagal atau pemakaian manual diubah.
Contoh: sisa sistem100, fisik97, rusak2 menghasilkan selisih-1; tambahan
Invitation manual1 menghasilkan0. Menghapus input mengembalikan selisih.

Source [34dcf2a](https://github.com/notyourgas/sagabook/commit/34dcf2af0dd11b0f4db150be6c88e2cd44fa6362).
Form Owner/Staff dan Laporan, validasi alasan selisih, penjagaan saldo nonnegatif,
serta preview teks/gambar memakai perubahan jumlah manual terhadap snapshot
server. Jumlah manual yang sudah tersimpan tidak dihitung dua kali. Booking
Invitation selesai tetap masuk konsumsi otomatis menurut aturan paket/add-on;
kolom Invitation manual hanya untuk pemakaian tambahan di luar booking tersebut.
Packaging dan perhitungan keuangan tetap. Tidak ada perubahan backend, schema
atau dependency; server tetap menghitung ulang dan mencatat ledger saat submit.

17 tes kontrak, TypeScript UIUX, build dan12/12 skenario browser sintetis
desktop/mobile Owner, Staff dan Laporan PASS, termasuk buka ulang, sinkronisasi
serta pindah tanggal. Belum mengubah stok asli atau submit closing asli.
Native release `20261027054325-34dcf2a` aktif; rollback kode
`20261026073856-f866f92` tersedia dan kompatibel. Backup terenkripsi/offsite,
checksum, disposable restore MySQL, native gate wajib dan public smoke PASS.
Verifier independen 23/23 PASS; hash source terkait dan aset closing publik cocok
dengan release aktif. CI hosted tidak dijalankan; memakai runner lokal kanonik.
Closing Operasional cabang yang dilaporkan teramati aktif; task ini tidak mengubah
feature flag. UAT form production berlogin OPEN karena sesi browser lokal
kedaluwarsa; penerimaan closing asli tetap terpisah. Bukan BUSINESS_READY.

## 2026-10-26 - Koreksi stok Owner tanpa persetujuan kedua

CONFIRMED: Andreas meminta sesi Owner dapat merevisi/koreksi kertas foto dan
packaging tanpa meminta persetujuan dirinya sendiri. Server memakai role sesi
yang terverifikasi. Koreksi baru Owner langsung approved dan memperbarui saldo
sekali dalam transaksi yang sama; request, mutasi, pelaku dan alasan tetap
tercatat. Manager/Admin Cabang tetap mengajukan koreksi untuk pemeriksa lain.
Restock serta stok awal menggunakan simpan langsung existing. Pengajuan Owner
lama dapat diproses eksplisit oleh Owner yang sama; tidak disetujui massal.

Source [f866f92](https://github.com/notyourgas/sagabook/commit/f866f920ab99e26092ee0777f320f925c02dc01e).
Lock version, idempotency, saldo nonnegatif, scope tenant/cabang dan reversal
append-only dipertahankan. Field role dari body tidak memberi hak Owner.
Tidak ada migrasi schema atau dependency baru. DEC-310 mengganti sebagian
DEC-111 khusus pengecualian Owner; kebijakan peran lain dan histori tetap.

Local PHP stok15tes/112assertion, release safety20tes/267assertion,
TypeScript critical/UIUX, build dan browser desktop/mobile18/18 PASS.
Backup terenkripsi/checksum dan disposable restore MySQL stock_admin PASS,
terikat exact source; koreksi kedua bahan dan replay diuji pada cabang sintetis
kemudian rollback. CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED /
PRODUCTION_ACTIVATED / FEATURE_AVAILABLE. Native release
`20261026073856-f866f92` aktif; rollback kode `20261025165636-ec440e5`
tersedia dan kompatibel. Seluruh native gate lokal, public smoke dan verifier
production independen 23/23 PASS. CI hosted tidak dijalankan; memakai runner lokal
kanonik. Authenticated Owner read-only PASS: kedua tombol Koreksi Stok dan dialog
Koreksi stok langsung/Simpan koreksi terlihat; draft dibatalkan tanpa POST koreksi.
Pengajuan lama tidak diproses massal. Tidak ada blocker untuk fitur ini;
penerimaan mutasi stok asli oleh operator merupakan UAT operasional terpisah.
Tidak mengoreksi/restock stok asli atau membuat transaksi customer untuk UAT.
BUSINESS_READY seluruh produk tidak dinyatakan.

## 2026-10-26 - Operasi transfer manual sementara Saga Studio

CONFIRMED / PRODUCTION_CONFIG_ACTIVATED, keputusan Andreas DEC-309.
Booking baru Saga Studio Madiun hanya menawarkan transfer manual setelah
pengaturan Owner `qrisEnabled=false`, `manualTransfer=true` tersimpan.
Jam manual tetap 09.00-21.00 WIB; di luar jam tersebut tidak ada metode bayar
yang tersedia selama gateway dinonaktifkan. Bukti transfer diverifikasi studio.

Readback Owner/DB/public dan pemilihan manual di checkout PASS; pemeriksaan
tidak menekan tombol yang membuat booking. Hash seluruh kolom pengaturan selain
flag gateway/waktu pembaruan identik. Kredensial provider dan integrasi bersama
tetap; ini pengaturan pilihan checkout khusus studio, bukan pemulihan Tokopay.
Runtime `20261025165636-ec440e5`, source `ec440e5119f145dfe76318f1e81bb641c995ac63`
tetap, tanpa deploy aplikasi. Uji pembayaran nyata dan BUSINESS_READY OPEN.

## 2026-10-26 - UI dan copy bio Saga Studio sesuai status sudah buka

CONFIRMED / PRODUCTION_ACTIVATED untuk [bio Saga Studio](https://sagastudio.site/),
berdasarkan konfirmasi Andreas bahwa studio sudah buka dan promo semua paket
berjalan hingga tanggal sesi 1 November 2026. Pemeriksaan read-only mengonfirmasi
TRIALCUY aktif, diskon 50%, tanggal sesi 26 Oktober - 1 November 2026 inklusif.

Source Git lokal bio `d94b4e7a2db0b97d5203e8e8b5fd7331f11223de`, release
`20261026-d94b4e7-open-ux`; rollback `20261026-10bc2f5-photos` tersedia.
Copy status, footer, FAQ, navigasi, pencarian, metadata dan gambar pratinjau
berbagi tautan kini sesuai operasi studio. Konten pelanggan berbahasa Indonesia;
tagline merek dipertahankan. Encoding jumlah orang diperbaiki; pemeriksaan
build menolak karakter rusak serta klaim coming soon yang kedaluwarsa.

TRIALCUY dijelaskan sebagai diskon paket untuk tanggal sesi, bukan sekadar
tanggal pemesanan. Harga normal dan harga promo terlihat: Ber-Two/Ber-Tema
Rp25.000, Ber-Ramai Rp75.000, Ber-Peleton Rp100.000. Biaya tambahan mengikuti
checkout. Banner/harga promosi memakai batas tanggal Asia/Jakarta pada build
dan browser, lalu kembali ke harga normal sesudah periode berakhir.

Tipografi lebih terbaca: heading tidak terlalu rapat, deskripsi/FAQ16px,
detail utama14-15px. Booking dipindahkan sebelum foto utama; menu, filter,
pencarian dan penyimpanan kode referensi frame diperjelas. Foto/frame yang
belum tersedia tetap diberi label jujur. Tidak menambahkan janji refund,
pembatalan atau reschedule yang belum ditetapkan.

Check27 route,11/11 tes termasuk batas tengah malam WIB,22 route publik,
checksum26 aset publik, browser desktop/mobile, FAQ dan perbandingan harga PASS.
178 file protected termasuk98 varian frame dan66 varian foto identik.
Lima belas tautan booking tetap membuka SagaBook. Rilis pertama menunggu lock
rilis bersama; dilanjutkan setelah pemegang lock selesai tanpa bypass.
Production bio berubah; source/runtime SagaBook tetap `20261025165636-ec440e5`.
Tidak mengubah DB, aturan voucher, pembayaran, DNS atau backend campaign/rekrutmen;
tidak membuat booking/transaksi/pesan nyata. BUSINESS_READY seluruh produk
bukan hasil audit UI ini. Tidak ada blocker untuk perubahan bio ini.

## 2026-10-26 - Bio Saga Studio memakai foto sesi asli

CONFIRMED / PRODUCTION_ACTIVATED untuk [bio Saga Studio](https://sagastudio.site/),
berdasarkan instruksi Andreas memakai koleksi foto yang sebelumnya diberikan.
Sebelas foto asli terkurasi mengganti gambar konsep pada homepage, empat
paket, empat background Paper, galeri delapan foto, gambar pendukung dan
social preview. Galeri menyediakan kategori Portraits dan Groups.
Thunder Grey dan Slate Grey mengikuti pemetaan katalog yang telah dikoreksi.
Sebelas background lain menampilkan keterangan foto asli belum tersedia;
foto sesi tidak diklaim sebagai foto interior, produk cetak atau backdrop lain.

Source Git lokal bio `10bc2f549768c4aba4cd3493a37a60f76085c6ec`, release
`20261026-10bc2f5-photos`; rollback `20261026-bd80651-booking` tersedia.
Pipeline existing menghasilkan 66 varian AVIF/WebP dari 11 foto, dengan
nama netral dan metadata dihapus. Seluruh 98 varian artwork frame tetap identik.
Build/check 27 route, 8/8 tes, 22 route publik sesuai artifact, checksum 25
aset publik dan pemeriksaan browser PASS. Seluruh delapan foto galeri dimuat;
tampilan mobile 390px dan cek overflow 320px PASS. Enam belas tautan booking
masih menuju halaman Saga Studio di SagaBook.

Production bio berubah. Runtime SagaBook tetap `20261025165636-ec440e5`;
backend campaign/rekrutmen, harga, pembayaran, DB, DNS serta transaksi nyata
tidak diubah. Tidak ada blocker rilis foto; kelengkapan foto untuk sebelas
background masih OPEN. BUSINESS_READY seluruh studio tidak diklaim.
Nama album/file asal, identitas orang dan pemetaan Drive disimpan privat.

## 2026-10-26 - Booking dari bio Saga Studio terhubung ke SagaBook

CONFIRMED / PRODUCTION_ACTIVATED khusus tautan booking bio, berdasarkan
instruksi Andreas dan pemeriksaan runtime. Semua 16 tombol booking pada
15 halaman [bio Saga Studio](https://sagastudio.site/) kini membuka
[booking Saga Studio di SagaBook](https://app.sagabook.store/saga).
Sebelumnya tombol nonaktif dengan alamat lama; konfigurasi bersama kini
aktif dan keterangan booking/FAQ yang bertentangan sudah disesuaikan.
Pemilihan paket/frame di bio belum diteruskan sebagai deep link.

Source Git lokal bio `bd80651694e2e1f5a15fd43b17c24fd4b3e882ee`, release
`20261026-bd80651-booking`; rollback `20261023-37329b9-whatsapp` tersedia.
Build/check 27 route dan 7/7 tes PASS; assertion 16 tautan, checksum artifact,
manifest file, 22 route publik dan browser click-through ke empat paket PASS.
235 file artifact lainnya identik dengan baseline. Production bio berubah;
source/runtime SagaBook tetap release `20261025165636-ec440e5`. Tidak ada
perubahan DB/payment/DNS atau booking/pembayaran/pesan customer nyata.
BUSINESS_READY seluruh studio/produk tidak dinyatakan. Tidak ada blocker
untuk tautan ini; status pembukaan studio dan konten promo bio tetap terpisah.

## 2026-10-26 - Owner UAT dan aktivasi voucher tanggal sesi selesai

CONFIRMED / PRODUCTION_ACTIVATED / AUTHENTICATED_OWNER_UAT_PASS khusus fitur
voucher tanggal sesi. Sumber aplikasi tetap
[ec440e5119f145dfe76318f1e81bb641c995ac63](https://github.com/notyourgas/sagabook/commit/ec440e5119f145dfe76318f1e81bb641c995ac63),
release `20261025165636-ec440e5`; tidak ada deploy tambahan.
Akses Owner sah telah terverifikasi. Owner menyimpan rentang tanggal sesi,
semua paket, diskon persentase, dan status aktif melalui dashboard existing;
readback database dan UI sesuai. Delapan pemeriksaan endpoint publik PASS:
empat paket menerima tanggal awal, tanggal akhir diterima, tanggal sebelum/
sesudah rentang serta tanggal kosong ditolak. Kedua batas bersifat inklusif.
Blocker akses dan aktivasi pilot pada checkpoint sebelumnya RESOLVED.
Tidak membuat booking, provider order, pembayaran atau pesan customer nyata;
BUSINESS_READY seluruh produk dan perubahan kebijakan reschedule tidak diklaim.

## 2026-10-26 - Batas tanggal sesi voucher aktif di SagaBook

CONFIRMED / SOURCE_PUSHED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED.
Sumber: instruksi Andreas untuk menambah batas tanggal sesi dan mengaktifkan
voucher; source [ec440e5119f145dfe76318f1e81bb641c995ac63](https://github.com/notyourgas/sagabook/commit/ec440e5119f145dfe76318f1e81bb641c995ac63),
release `20261025165636-ec440e5`, rollback `20261025033517-fdf821d`.

Sebelumnya periode penukaran, hari dalam minggu dan jam sesi belum membatasi
rentang tanggal sesi. Kini owner dapat mengisi Tanggal sesi mulai/sampai;
kedua batas termasuk, satu hari diperbolehkan, dan kosong berarti semua tanggal.
Pemeriksaan voucher serta checkout memakai validasi server yang sama. Tanggal
sesi kosong/tidak valid/di luar rentang ditolak; scope cabang/studio/paket,
hari dan jam tetap berlaku. Update client lama mempertahankan rentang yang
sudah tersimpan. Akhir periode penukaran berupa tanggal berlaku sampai akhir hari.

Migrasi aditif menambah dua kolom DATE nullable; promo lama tanpa batas tanggal
tetap kompatibel. Native full PHP/build/persistence/browser/dependency runtime
lulus; tes terarah safety/release/rollback/tanggal 58/58 (664 assertions) PASS.
Backup terenkripsi/offsite, restore MySQL dengan probe tanggal sesi, terminal
aktivasi dan verifier independen 23/23 PASS. Rilis tidak membuat transaksi
provider atau mengirim pesan customer.

Authenticated Owner UAT dan aktivasi voucher pilot masih OPEN: akses tersimpan
yang tersedia belum menghasilkan sesi Owner sah. Voucher pilot tetap nonaktif,
belum diklaim siap digunakan. Konfigurasi tanggal/aktivasi dilakukan sesudah
akses Owner valid tersedia. BUSINESS_READY tidak diklaim. Kebijakan reschedule
booking yang sudah terkonfirmasi tetap existing; rollback kode setelah aktivasi
harus lebih dahulu menonaktifkan promo yang menggunakan rentang tanggal baru.

## 2026-10-25 - Aktivasi sapaan customer WhatsApp

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED atas izin deploy Andreas.
Source [fdf821d0e7c044aeaf5109a52ec9cd42c7b963f9](https://github.com/notyourgas/sagabook/commit/fdf821d0e7c044aeaf5109a52ec9cd42c7b963f9),
release `20261025033517-fdf821d`, rollback `20261025013902-7a57582`.
Sapaan Kak otomatis sebelum nama customer kini aktif pada template WhatsApp,
preview dan pesan bantuan/pembayaran booking; template atau nama yang sudah
memuat sapaan Kak tidak menggandakannya. Nama customer tersimpan tetap.
Gate native lengkap backend/build/persistence/browser/dependency runtime,
backup terenkripsi/offsite, restore MySQL dengan 149 migrations dan preservasi
data/timezone PASS. Verifier independen PASS; helper pada server, hash delapan
file source serta empat aset JavaScript publik HTTPS cocok. Halaman login
production tampil; sesi admin berakhir sehingga authenticated preview UAT
masih OPEN. Tidak mengirim WhatsApp customer nyata; BUSINESS_READY tidak diklaim.
CI aplikasi/browser dan MySQL PASS; agregat masih gagal pada audit dependency
Saga AI terpisah. Tidak ada migration/dependency/configuration baru.

Runtime sebelumnya dipertahankan sebagai rollback. Kendala Git credential
helper dan lokasi Bash lokal diperbaiki melalui pemilihan runtime/override
existing; source dan assertion tetap. Percobaan yang gagal berhenti sebelum
upload dan production tidak berubah pada percobaan tersebut.

## 2026-10-25 - Format nama customer pada WhatsApp

CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED.
Sumber: instruksi Andreas 25 Oktober 2026 dan
[fdf821d0e7c044aeaf5109a52ec9cd42c7b963f9](https://github.com/notyourgas/sagabook/commit/fdf821d0e7c044aeaf5109a52ec9cd42c7b963f9),
branch `codex/sagabook-whatsapp-kak-20261025`.
Nama customer pada template WhatsApp kini diberi sapaan `Kak` otomatis.
Template atau nama yang sudah diawali Kak tidak menghasilkan sapaan ganda.
Berlaku pada konfirmasi booking, pengingat termasuk H-1/H-3, link hasil foto,
notifikasi pembayaran, parameter nama provider, preview editor serta pesan
bantuan/pembayaran dari halaman booking. Nama tersimpan tetap.
Tes PHP 42/42 (230 assertions), tooling JavaScript 1/1, browser desktop/mobile
2/2, TypeScript terarah dan build PASS. Tanpa migration/dependency baru dan
tanpa mengirim pesan customer nyata. Production tidak diubah oleh pekerjaan
ini; deployment sapaan dan UAT production masih OPEN. Rilis reschedule yang
sudah aktif tidak diganti. BUSINESS_READY tidak diklaim.

Formatter bersama dipakai renderer server dan preview frontend. Placeholder
customer/customer_name tetap kompatibel dengan template existing. Sapaan Kak
literal sebelum placeholder dinormalisasi saat render, tanpa menulis ulang
template tersimpan. Snapshot antrean pesan lama tetap dipertahankan.

## 2026-10-25 - Aktivasi production reschedule admin sesi lewat

CONFIRMED Andreas mengizinkan deploy; PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED.
Source7a575827dac3630dd7bbc3c2d4305a1f1b00d9b4, release20261025013902-7a57582,
rollback20261024032813-b96e4fd. Source branch fitur terverifikasi tersedia di
remote; runner memakai pinned ancestor main sesuai kontrak existing.

Fitur sesi lewat/no-show, pemilihan tanggal/jam mendatang, charge Rp30.000,
paid/unpaid manual dan ledger tunggal kini berada pada runtime aktif.
Gate native lengkap (suite PHP, build, persistensi dashboard, browser dan audit
dependency runtime) PASS. Backup terenkripsi/offsite/checksum, restore MySQL
disposable serta preservasi data/timezone dengan149migrations PASS. Verifikasi
independen 23/23, manifest, service, queue journal, migration, rollback dan smoke
publik PASS. Source controller/service/komponen dan hash JS dashboard melalui
HTTPS cocok; endpoint perubahan biaya menolak akses anonim403. Booking publik
tampil tanpa error browser. Tidak ada schema/dependency baru pada delta fitur.

CI aplikasi/browser dan kontrak MySQL PASS; agregat CI gagal pada audit dependency
Saga AI yang terpisah. Sesi browser admin berakhir, sehingga authenticated UAT
admin/reschedule/penerimaan biaya tetap OPEN. Tidak ada mutasi booking atau
pembayaran customer untuk smoke; BUSINESS_READY belum ditetapkan.

## 2026-10-25 - Reschedule admin sesudah waktu sesi

CONFIRMED dari Andreas; source
[7a575827dac3630dd7bbc3c2d4305a1f1b00d9b4](https://github.com/notyourgas/sagabook/commit/7a575827dac3630dd7bbc3c2d4305a1f1b00d9b4),
SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED.

Booking Detail > Aksi lainnya > Bantu reschedule: pilih tanggal/jam, periksa
slot dan biaya, isi catatan lalu terapkan. Admin memerlukan assist_reschedule
dan manage_change_requests. Timezone tenant menentukan apakah sesi sudah lewat;
slot tujuan harus mendatang, tersedia dan sesuai jam buka. No-show boleh,
checked-in/berlangsung/selesai/cancelled/refunded/voided tetap ditolak.

Jadwal langsung confirmed dengan tagihan tetap Rp30.000 berstatus unpaid.
Riwayat reschedule menyediakan Ubah pembayaran biaya: paid/unpaid, metode
cash/EDC/transfer manual/QRIS dan catatan. Ini pencatatan oleh admin; tidak
membuat tagihan gateway. Pembayaran booking utama dan add-on tidak diubah.
Transaksi finance/ledger tunggal per reschedule, audit dan versi data mencegah
duplikasi/tab lama; unpaid dikeluarkan dari pemasukan dan closing yang sudah
submitted/approved tidak bisa diubah. Kebijakan sebelum sesi tetap existing.

Baseline production b96e4fdc digabung, termasuk Invitation dan perbaikan closing.
18 tes fitur/Invitation dengan 155 assertions, 30 regresi backend reschedule
dengan 266 assertions, empat skenario browser desktop/mobile dan regresi UI
existing, build dan TypeScript UIUX/critical PASS.
Tidak ada migration/dependency baru. Production belum berubah oleh perubahan
ini; deployment dan authenticated production UAT OPEN. Bukan BUSINESS_READY.

## 2026-10-23 - Pemulihan penolakan QRIS Tokopay, belum deploy

CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED.
Source [6c533b25945d6392c468739b7a2fec82e2ef3ad5](https://github.com/notyourgas/sagabook/commit/6c533b25945d6392c468739b7a2fec82e2ef3ad5), branch `codex/sagabook-payment-rejection-20261023`, baseline production `88e280a14ae4d20e0d005b61a1e6353b03195917`.

Sebelumnya penolakan provider ikut terkunci sebagai `creation_unknown`.
Kini penolakan hanya menjadi gagal jika tidak membawa bukti order/pembayaran
dan cek referensi asli juga mengembalikan `Data Not Found`; booking tetap
unpaid dan transfer manual mengikuti validasi/token existing. Error JSON API
advanced dapat memakai fallback simple sekali dengan referensi yang sama.
Timeout, lookup tidak pasti dan bukti order tetap terkunci; callback paid sah
tidak ditimpa. Diagnostik baru hanya menyimpan kode/tahap/status/fingerprint,
tanpa raw error, credential atau PII. Collection pending yang ditolak ditutup;
tidak ada kredit settlement/payout. Tanpa dependency atau migration baru.

Validasi: 87 tes / 745 assertions SQLite PASS; ulang native MySQL8.4.9
23 tes / 186 assertions, fresh migrations dan cleanup disposable PASS.
Ini bukan uji concurrent-worker nyata, full CI atau authenticated production UAT.
Kode production dan booking lama tidak diubah; `creation_unknown` existing
memerlukan rekonsiliasi referensi asli. Akses baca akun provider berhasil,
tetapi uji order terkontrol tidak menghasilkan QR; alasan provider spesifik
belum diketahui. Tidak ada pembayaran atau order production tambahan dari
perbaikan source ini. QRIS production belum dinyatakan pulih; BUSINESS_READY
belum ditetapkan. Next action: review/rilis kandidat melalui runner SagaBook
dan selesaikan penolakan merchant/API provider sebelum acceptance checkout.
[Kontrak perbaikan](https://github.com/notyourgas/sagabook/blob/6c533b25945d6392c468739b7a2fec82e2ef3ad5/docs/fixes/tokopay-order-rejection-20261023.md).

Update diagnosis terautentikasi 23 Oktober: `CONFIRMED`. Dashboard merchant
menunjukkan QRIS aktif dan webhook router pusat sudah benar. Whitelist IP
merchant bersama SagaBook/COYABAG ditambahkan sesuai persetujuan Andreas;
satu uji unpaid tambahan yang diotorisasi tetap ditolak tanpa QR, dan lookup
referensi kembali tidak menemukan order. Whitelist belum terbukti sebagai
akar penyebab. Tidak ada pembayaran, perubahan webhook, atau deploy aplikasi.
Atas instruksi Andreas, eskalasi WhatsApp dikirim ke CS dari tautan dashboard
resmi. CS membalas bahwa QRIS CUSTOM sedang mengalami kendala. Ini konfirmasi
gangguan channel dari provider; mapping ke kode API, alasan internal, ETA dan
kelayakan QRISREALTIME sebagai alternatif masih OPEN. Pertanyaan tindak lanjut
sudah dikirim. Next action: konfirmasi provider dan koreksi konkret sebelum
uji unpaid baru yang diotorisasi, lalu acceptance checkout SagaBook. Source
tetap `6c533b2` belum deploy; runtime masih release `20261023034820-88e280a`.
Files synced: PRODUCT, DOSSIER, product/portfolio/root CHANGELOG, master, GAPS,
dan SYNC_STATUS. Klasifikasi CONFIRMED berlaku pada observasi, bukan penyebab.

Pembaruan checkpoint 24 Oktober: CS kemudian menyatakan layanan pulih, tetapi
satu uji unpaid baru yang diminta Andreas pada akhir 23 Oktober tetap mendapat
status provider 0 tanpa QR/link dan lookup tidak menemukan order. Klaim pulih
belum terverifikasi untuk merchant/API SagaBook. Hasil terbaru sudah dikirim
ke CS untuk trace spesifik; tidak ada pembayaran, pergantian channel, booking
mutation atau deploy. QR acceptance tetap OPEN; tidak ada retry tambahan.

Uji ulang terbatas 24 Oktober pagi tetap ditolak tanpa QR. Keterangan provider
yang kini tertangkap adalah `ERR #200. Please contact administrator`, berada
pada field referensi sementara field error mengulang referensi uji. Makna
internal kode ini belum diketahui; detail aman sudah dieskalasi ke CS.
Ini bukan bukti pemulihan checkout; runtime dan kandidat source tetap sama.


## 2026-10-23 - SagaBook Invitation (Free) aktif di production

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED, berdasarkan otorisasi
deploy Andreas serta terminal runner dan verifikasi runtime pada 23 Oktober.
Source `88e280a14ae4d20e0d005b61a1e6353b03195917` aktif sebagai release
`20261023034820-88e280a`; rollback kompatibel
`20261018063915-8f9731a` tetap tersedia. Status ini menggantikan belum-deploy
pada checkpoint implementasi Invitation di bawah; bukan perubahan rilis lain.

Manual Booking dan OTS kini menyediakan **Invitation (Free)** untuk sesi dan
add-on awal gratis 100%, total Rp0 tanpa DP/tagihan atau penerimaan pembayaran.
Add-on tertentu juga dapat digratiskan pada booking berbayar maupun saat sesi;
tambahan berbayar berikutnya tetap tercatat sesuai metodenya. Harga katalog,
kuantitas, snapshot dan audit dipertahankan. Tidak ada migration/dependency baru.

Native full local gates, backup terenkripsi/offsite dan restore MySQL8.4 yang
terikat kandidat PASS; data historis/zona waktu terjaga dan migrasi tetap149.
Verifier independen PASS23/23;10 source runtime dan3 bundle HTTPS cocok hash.
Dua percobaan tertahan lock sebelum perubahan production disimpan sebagai
histori; percobaan terakhir lulus melalui runner locked setelah lock bebas.
CI exact candidate: job aplikasi/browser dan kontrak MySQL PASS; audit
production dependency Saga AI terpisah FAIL pada service yang tidak diubah.
Karena itu keseluruhan workflow CI tidak dinyatakan PASS.

UAT fitur production setelah login OPEN karena sesi browser masih di login;
Andreas diminta login langsung, tanpa password di chat. Tidak dibuat booking,
payment atau pesan customer nyata untuk pengujian. BUSINESS_READY belum
ditetapkan. Next action: review tampilan Invitation melalui sesi login valid.
Dokumen terdampak: PRODUCT/DOSSIER/CHANGELOG SagaBook, master knowledge,
portfolio/root changelog dan SYNC_STATUS.
[Source fitur](https://github.com/notyourgas/sagabook/commit/88e280a14ae4d20e0d005b61a1e6353b03195917).

## 2026-10-23 - SagaBook Invitation (Free), implementasi belum deploy

CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED.
Permintaan Andreas: sesi foto dan tambahan dapat gratis 100% melalui metode
**Invitation (Free)** pada Manual Booking/OTS dan Tambah Add-on Saat Sesi.
Source `88e280a14ae4d20e0d005b61a1e6353b03195917`, branch
`codex/sagabook-invitation-free`, baseline `8f9731a8babf123ea059fcb2b2e553f35118e3cb`.

Invitation sesi menggratiskan paket dan add-on awal, total Rp0 dan sesi
terkonfirmasi tanpa DP/tagihan. Add-on tertentu dapat dipilih gratis pada
booking berbayar, atau ditambahkan gratis saat sesi. Harga katalog, kuantitas,
snapshot dan audit tetap disimpan; tambahan berbayar selanjutnya tetap masuk
metode penerimaannya sendiri. Item gratis tidak menghasilkan penerimaan
finance/ledger, payment session atau baris transaksi pembayaran invitation.
Pilihan tersedia untuk admin sesuai hak akses existing, tanpa opsi gratis di
checkout publik. Tidak ada dependency atau migration baru.

Validasi: 47 feature tests / 452 assertions, TypeScript UIUX, build dan dua
skenario browser desktop/mobile PASS. Mencakup booking manual/OTS, retry,
nominal server Rp0, item gratis/berbayar campuran, laporan dan read-back.
Production tidak diubah oleh task ini; runtime snapshot sebelumnya tidak
diverifikasi ulang. Authenticated production UAT dan deployment belum dilakukan;
BUSINESS_READY tidak ditetapkan. Next action: review exact candidate dan proses
rilis terotorisasi. Dokumen terdampak: PRODUCT/DOSSIER/CHANGELOG SagaBook,
master knowledge, portfolio/root changelog dan SYNC_STATUS.
[Kontrak dan validasi source](https://github.com/notyourgas/sagabook/blob/88e280a14ae4d20e0d005b61a1e6353b03195917/docs/features/invitation-free-20261023.md).

## 2026-10-18 - Closing wizard production software aktif

CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED: source
`8f9731a8babf123ea059fcb2b2e553f35118e3cb`, release
`20261018063915-8f9731a`, compatible rollback `20261016201901-fb18716`.
Native runner exit0, fresh encrypted/offsite backup dan disposable restore,
verifier23/23 serta tiga source/dua HTTPS bundle checks PASS. Schema tetap149,
0pending; tidak ada API/dependency/aturan submit baru. Main tidak di-merge.
Enam browser closing sintetis PASS; authenticated wizard UAT masih OPEN karena
browser menyusul atas arahan Andreas. Ini bukan autosave atau BUSINESS_READY.
[Laporan teredaksi](../../docs/releases/sagabook-closing-wizard-production-20261018.md).

## 2026-10-18 - Closing mempertahankan input lokal saat refresh

CONFIRMED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED, source
`8f9731a8babf123ea059fcb2b2e553f35118e3cb`: preflight tidak lagi mengosongkan
model operasional pada refresh konteks yang sama. Hidrasi kas/catatan memakai
nilai closing, sehingga objek dashboard identik yang dimuat ulang tidak
menimpa edit lokal. Reports membersihkan draft pada pergantian cabang/tanggal.
Build/TypeScript, 11 kontrak dan 6 browser sintetis desktop/mobile PASS.
Reload penuh memakai draft server; deployment dan authenticated production UAT
untuk delta ini OPEN. Tidak ada perubahan backend/schema/aturan submit.
[Provenance dan batas validasi](https://github.com/notyourgas/sagabook/blob/8f9731a8babf123ea059fcb2b2e553f35118e3cb/docs/closing-wizard-draft-preservation-2026-10-18.md).

## 2026-10-17 - SagaBook account/file: rilis koreksi aktif, UAT tetap terbuka

`CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED` untuk runtime software:
source `fb187164c87f3023b1165d7838c640bf388fcaf8`, branch
`codex/sagabook-account-release-fixes-20261017`, repo `notyourgas/sagabook`,
release `20261016201901-fb18716`. Kandidat awal `ac59d789` tetap disimpan;
source final mencakup koreksi minimum dependency, fixture/browser, runner,
recovery/reconciliation dan routing OTP tanpa tenant. Main tidak di-merge.
Previous/rollback `6bd76eb6328b010d3d2631a507bd0ab2ee4eb8e9` /
`20261016195356-6bd76eb`; baseline awal `2b56868` juga dipertahankan.

Native locked runner terminal exit0; independent verifier PASS, 1.097 file
source aktif dan checksum archive/recovery bundle cocok. Backup terenkripsi,
checksum/offsite dan disposable MySQL8.4 restore terikat exact final source
PASS. Tiga migration sejak baseline awal telah diterapkan, total149;
follow-up OTP tidak menambah migration. Historical deadline, konfigurasi,
feature flags, private storage dan source central terpisah tetap sama.
HTTPS/asset/font/cookie/header/anonymous denial PASS; OTP invalid payload422,
wrong-origin403 tanpa pengiriman provider atau transaksi bisnis.

CI exact [38960481578](https://github.com/notyourgas/sagabook/actions/runs/38960481578):
aplikasi/browser dan MySQL8.4 PASS; isolated Saga AI dependency audit FAIL di
luar surface ini, sehingga bukan full monorepo CI PASS. Job PHP menyelesaikan
16.066 assertion dengan1.450 warning file_get_contents, bukan warning-free.
Regresi scoped recovery/boundary48test/502assertion PASS; browser sintetis
CI desktop/mobile PASS sesuai job, tidak dijumlahkan sebagai full produk.

Browser produksi desktop recovery/method switch terverifikasi melalui DOM;
mobile tertahan pop-up ekstensi Chrome dan capture native tidak tersedia.
Authenticated production acceptance, human UAT, real IdP/provider delivery
belum diterima; `BUSINESS_READY=false`. Next: tutup pop-up ekstensi Chrome,
lanjutkan browser mobile dan acceptance manusia dengan akun yang sah.
Tidak ada aktivasi provider, perubahan DNS/credential, pesan/pembayaran nyata,
restore DB bisnis, migrate-down atau backfill finansial otomatis.
Status NO_GO pada checkpoint lama adalah histori yang telah digantikan untuk
runtime software ini; acceptance eksternal tetap OPEN.

[Laporan release teredaksi](../../docs/releases/sagabook-account-file-production-release-20261017.md).

## 2026-10-17 - SagaBook account/file candidate: package siap, gate release belum lulus

> DEPRECATED sebagai status terkini: snapshot sebelum koreksi dan aktivasi.
> Kegagalan historis tetap sah; lihat milestone rilis aktif di atas.

`CONFIRMED`: candidate `ac59d789722e2bdd5e6ebb972078940504cdfbdc`, branch
`codex/sagabook-account-file-security-ux-20261015`, implementation
`7f8373c6aa09f9ab8d644d83b4de66dfb9a078b8`, repository `notyourgas/sagabook`.
Source exact bersih dan remote cocok; delta implementation→candidate tidak
mengubah application/dependency/migration. Paket immutable dan recovery bundle
terverifikasi; 3.216 canonical source files cocok. Status
`PACKAGED_NOT_DEPLOYED / NOT_PRODUCTION_ACTIVATED / BUSINESS_READY=false`.

Runtime produksi diperiksa ulang tetap `2b5686820866f43694f9ec9595d3c39f638db3a6`
/ `20261005125235-2b56868`, source artifact/build manifest cocok; service dan
HTTPS baseline sehat. Tidak ada deployment, migration, repair apply atau
perubahan konfigurasi/produk lain. Human UAT belum dilakukan.

CI exact candidate FAIL pada audit dependency dan satu expectation delivery
sintetis; audit isolated service juga gagal dan tidak disebut produk SagaBook
lulus. Produksi146/candidate149 migration: migration recovery handle sudah
allowlisted, dua pending bawaan sebelumnya belum release/rollback allowlisted.
Linux syntax/parser dan locked cancellation rehearsal PASS, rollback rehearsal
fixture serta actual schema compatibility FAIL. Fresh candidate-bound recovery
belum tersedia. Main pinning/ancestry valid; tidak ada merge/bypass.

Bukti lokal149 migration,180 executions/1.484 assertions dan npm audit0 temuan
tetap histori sintetis Windows, bukan hasil Linux/production baru. Next action:
delta minimal untuk gate gagal, rehearsal upgrade restore disposable dan
allowlist, exact SHA baru/recovery binding, lalu native locked release dan
independent/runtime/browser verification. Scope BFF/central terpisah tetap
harus dipetakan; tidak mengaktifkan provider atau pilot.

[Laporan release checkpoint](../../docs/releases/sagabook-account-file-deploy-checkpoint-20261017.md).

## 2026-10-15 - SagaBook: kandidat UI/UX tertahan gate release

`CONFIRMED`: candidate `ec7041032b83ef93c333fcafa5fcf80f242c1847`, branch
`codex/sagabook-uiux-finalization-20261015`, repo `notyourgas/sagabook`,
implementation `0d6d1bc1f9183de33c8b1b44e394b798de8ea1cb`. Selisih setelah
implementation hanya dokumentasi/evidence. Source artifact `20261015042748-ec70410`
siap dan 3.101 canonical file cocok; delivery PACKAGED_NOT_DEPLOYED,
activation NOT_PRODUCTION_ACTIVATED, human UAT BELUM DILAKUKAN,
BUSINESS_READY=false. Source candidate tetap utuh, tanpa merge atau deploy.

Quality run38678280188 gagal: MySQL contract PASS, 13 feature test gagal dan
audit dependency isolated service gagal; browser CI sesudahnya tidak berjalan.
Production read-only tetap `2b5686820866f43694f9ec9595d3c39f638db3a6` /
`20261005125235-2b56868`, health/service aktif; catatan source September di
bawah adalah histori cutoff lama. 146 migration applied, seluruh checksum lama
cocok. Dua pending aktual (commerce snapshot Member dan deadline DATETIME)
belum release/rollback allowlisted; fresh recovery juga stale/wrong binding.
Keputusan NO_GO; bukan aktivasi integrasi atau penerimaan operator/provider.
[Laporan artifact, CI, migration dan langkah unblock](../../docs/releases/sagabook-uiux-deploy-checkpoint-20261015.md).

## 2026-10-14 - Sinkronisasi source dan pemetaan repo

`CONFIRMED / SOURCE_SYNC_VERIFIED`; scope hanya backup source, ref dan dokumentasi.

| Surface | Repository/ref kanonik | Exact source | Status |
|---|---|---|---|
| booking-candidate | [Source](https://github.com/notyourgas/sagabook/tree/source/current-book) | `c5a140075ead52fa11f045251fe87b9602582bce` | `SOURCE_PUSHED` |
| public-booking-identity | [Source](https://github.com/notyourgas/sagabook/tree/source/current-booking-site) | `fc6915c4ace7aa2805adc67b69fe793bc7683cd7` | `SOURCE_PUSHED` |

Source voucher/commerce facts `c5a1400`, typed voucher `2b56868`, dependency/recovery candidate `e9e64df` dan booking identity `fc6915c4` kini tersimpan di GitHub. Kandidat Book dan Platform onboarding memiliki ref berbeda karena source yang tersedia mencakup perubahan berbeda; tidak dibuat merge aplikasi otomatis. Pernyataan belum push pada milestone lama merupakan histori yang digantikan untuk backup source saja. Status deployment/aktivasi setiap kandidat tetap mengikuti receipt releasenya.

Source/ref diverifikasi melalui Git remote pada 14 Oktober. Tidak ada deployment, migration, perubahan data/provider atau UAT runtime baru. Lihat [registry source](../../docs/SOURCE_REGISTRY.md) dan [ringkasan sinkronisasi](../../docs/SOURCE_SYNC_20261014.md). Pricing, positioning dan batas BUSINESS_READY tidak diubah.

## 2026-10-04 — Voucher Member otomatis dan kode manual

- `CONFIRMED`: source `5a5b2cc825f1c048a6768f0406cb88f9e69fd798`, branch `codex/member-voucher-code-book-20261004`; checkout ini belum mempunyai origin. Source lokal committed, bukan push/PR/CI/deploy/activation.
- Before -> after: Book belum memakai shared Member voucher; sekarang signed Member context dan consent menentukan voucher options, input kode dan durable reserve sebelum booking. Price/package/add-on server-owned, exact outlet/package mapping; kode tidak menggantikan session atau consent.
- Feature config default OFF; grants voucher outlet terpisah dari Book tenant handoff. Routes Book mempunyai sagaBook+voucher gate, POS activation tidak diperlukan. Legacy promo intact dan tidak ditumpuk dengan voucher Member.
- Tambahan satu tabel voucher checkout menyimpan binding retry, reservasi/outcome dan Book reference. Paid durable commits; proven terminal unpaid releases; pending/received payment dan missing authority tetap held. Late paid setelah release tidak auto-confirm. Refund tidak otomatis reissue. Pending hold menahan privacy closure; history final dipurge setelah30hari tanpa menghapus fiscal booking records.
- Focused PHP27tes/334assertions PASS; actual HTTP Book->Platform with GA policy PASS; Book UI synthetic automatic/manual320-430px dan console PASS. UI fixture bukan authenticated production UAT. Build PASS; typecheck critical existing bukan full-project TypeScript proof.
- Native MySQL8.4.9 focused4tes/74assertions PASS, fresh+additive migration, encrypted backup/checksum/disposable restore184tables PASS termasuk pending voucher binding, closure fence dan encrypted Member link. Local-only synthetic database; tidak menguji production provider/payment atau tenant nyata.
- Book PHP dependency audit existing menunjukkan4advisory; release gate belum hijau dan tidak disamarkan sebagai dependency PASS. Npm production audits nol; tidak menambah dependency. Target mapping/grant, immutable paired package/recovery dan authenticated Owner/iPhone/UAT masih terbuka.
- Rollback forward-only: jangan drop tabel berisi hold, jangan restore saldo dari UI; tutup admission baru tanpa menghentikan settlement/reconciliation pending. Old code tanpa reconciler bukan rollback aman untuk hold yang masih ada.

## Tujuan dokumen

Memberi konteks produk, pengalaman, bisnis, teknis, sales, dan konten SagaBook
dalam satu dokumen public-safe.

## Konteks dan status bukti

- Companion Campaign QR exact source
  `d9f1bc829345390f1b649a372242a857777ee9c2` menambahkan login password-only
  terpisah untuk tepat satu Staff aktif pada `/campaignqr/redeem/login`.
  Staff dapat membuka Check & Redeem tetapi tidak dashboard Owner; direct
  `/admin` mengembalikan redirect ke `/redeem`. Hash password tidak masuk
  source atau knowledge. Lockout, audit, session token ter-hash, same-origin,
  secure cookie, logout, dan fail-closed multi-Staff tetap berlaku. Exact-main
  52 pass/14 controlled skip, browser 89 pass/7 controlled skip, disposable
  MySQL auth 5/5, MySQL browser 9/9, dependency audit nol, migration ledger
  6/6, serta backup/restore 25/25 tabel dan 6/6 migrasi lulus. Vercel lulus;
  hosted GitHub job tidak mulai karena billing. Authenticated production UAT
  membuktikan login, redeem surface, admin role guard, dan logout tanpa redeem
  voucher nyata. Harness verifikasi pertama berhenti pada format redirect dan
  cleanup otomatisnya tidak selesai; state akun/sesi direkonsiliasi sebelum
  UAT koreksi lulus dan seluruh sesi Staff uji dicabut. Rollback kompatibel
  `abbda8c4210678a9783e5b350df4385f682ac19b`; tidak ada migration atau
  perubahan campaign/customer. Status `CONFIRMED / SOURCE_PUSHED /
  LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED /
  AUTHENTICATED_STAFF_LOGIN_UAT_PASS /
  AUTHENTICATED_OWNER_PASSWORD_ONLY_UAT_PENDING /
  BUSINESS_READY=NEEDS_CONFIRMATION`.

- Companion Campaign QR exact source
  `abbda8c4210678a9783e5b350df4385f682ac19b` memperkenalkan login dashboard
  password-only untuk satu Owner aktif. Form dan API tidak lagi memerlukan
  email; email tetap menjadi identitas internal/audit dan password hash lama
  tidak dirotasi. Lockout lima kegagalan, audit login, session token ter-hash,
  cookie HttpOnly/SameSite, dan same-origin guard tetap berlaku. Runtime
  membuktikan satu Owner aktif, satu field password, nol field email, invalid
  input 422, bad origin 403, serta service/health/public writes siap. Exact-main
  check 49 pass/12 controlled skip, browser 89 pass/7 controlled skip,
  disposable MySQL auth 3/3, MySQL browser 6/6, dependency audit nol,
  backup/restore 25/25 tabel dan 6/6 migrasi, serta public smoke lulus. Gate
  checksum kandidat awal berhenti sebelum activation; normalisasi migration
  diperbaiki pada source dan fresh release baru lulus. Rollback kompatibel
  `58bbc90fb0001942b2b86d0c1662b4ea2eb76eb3`; tidak ada migration atau
  perubahan data. Status `CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED /
  Perubahan ini kini tercakup dalam exact cumulative
  `d9f1bc829345390f1b649a372242a857777ee9c2`; authenticated Owner login
  password-only tetap pending.

- Companion Saga Campaign QR exact source kumulatif
  `d9f1bc829345390f1b649a372242a857777ee9c2` aktif di
  `https://sagastudio.site/campaignqr`; rollback kompatibel
  `abbda8c4210678a9783e5b350df4385f682ac19b`. Artifact exact-source,
  service non-root, MySQL 25 tabel/6 migrasi tanpa migration baru,
  backup/disposable restore, atomic activation, health, Nginx/TLS,
  public/security smoke, serta authenticated Owner UAT campaign sebelum
  perubahan login lulus. Public writes
  dan integrasi voucher SagaBook aktif dengan service contract; facts endpoint
  production mengonfirmasi cabang, kapasitas/buffer, pricing, hold policy,
  closing rule, print add-on, dan kesiapan stok tanpa mempublikasikan identifier
  atau data customer. UI mobile-first memakai delapan golden state dari welcome
  sampai thank-you, dengan ticket scratch/reveal dan tautan Instagram resmi.
  Campaign berjalan 21 September sampai 10 Oktober 2026 WIB, draw terjadwal 11
  Oktober pukul 00.05 WIB, dan voucher berlaku sampai 31 Desember 2026.
  Kebijakan budget adalah memonitor redemption aktual; potensi maksimum hadiah
  di atas budget bukan janji biaya aktual. Hosted GitHub Quality tidak memulai
  job karena billing, sedangkan exact-main local gates, Vercel, browser matrix,
  dan MySQL integration lulus. Status `CONFIRMED / SOURCE_PUSHED /
  LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED /
  AUTHENTICATED_STAFF_LOGIN_UAT_PASS /
  AUTHENTICATED_OWNER_PASSWORD_ONLY_UAT_PENDING /
  BUSINESS_READY=NEEDS_CONFIRMATION`.

- `DEPRECATED`: companion Saga Campaign QR exact source
  `0443012b0048eccbe43926b1b30e27988beb3025` adalah holding release yang aktif
  pada 20 September 2026 dan pertama digantikan activation exact
  `58bbc90fb0001942b2b86d0c1662b4ea2eb76eb3`; fungsinya kini tercakup dalam
  companion aktif exact `d9f1bc829345390f1b649a372242a857777ee9c2`. Artifact SHA-256
  `00b61ad673b5e09300964bb8f0ac39abd9a3e9a8ce1fdfd9bd40d2ad93453fdd`
  dibangun dari checkout exact source; service non-root, MySQL 25 tabel/6
  migrasi, encrypted backup/disposable restore, Nginx subpath, TLS renewal
  rehearsal, dan public smoke lulus. UI publik menampilkan holding state
  `SAGALIST BELUM DIBUKA`; endpoint registration dan integrasi voucher tetap
  fail-closed. Pada status historis itu SagaBook belum menerima token, voucher,
  booking, customer data, atau mutasi dari Campaign. Status historis
  `CONFIRMED / SOURCE_PUSHED /
  LOCAL_VALIDATED / PRODUCTION_DEPLOYED / DOMAIN_ACTIVE /
  PRODUCTION_ACTIVATED=false / BUSINESS_READY=false`.

- S425 exact source `bdef20a4ee2e4c8a699f88627c822e4c9164d5cb`
  aktif pada immutable release `20260914173811-bdef20a`, rollback kompatibel
  `20260910145632-1dadc30`. Service tenant-scoped mengelola task pembayaran
  add-on booking completed secara atomik: membuat/memperbarui task ketika masih
  pending dan menyelesaikan task/notifikasi ketika lunas. UI tidak lagi
  menyamakan toggle non-consuming yang belum disimpan dengan rule `0/0`
  persisten. Koreksi data production dibatasi pada satu rule legacy yang
  terverifikasi serta satu task stale terkait, bersifat idempotent, dan tidak
  mengirim Closing. Full PHP 1.384/1.384, focused QA/security 49/49, browser
  persistence 5/5, dependency audit nol, backup/disposable restore, verifier
  23/23, dan public/security smoke 3/3 lulus. Status `CONFIRMED / SOURCE_PUSHED /
  LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED /
  AUTHENTICATED_UAT_PENDING / BUSINESS_READY=false`.

- S424 exact source `1dadc3000d18c58a6f2ded18a1e052c6b2398ad0`
  aktif pada immutable release `20260910145632-1dadc30`, rollback kompatibel
  `20260907061232-afb62b3`. Rule add-on eksplisit `0 kertas / 0 packaging`
  sekarang dapat berlaku sejak add-on dibuat bila tidak ada histori konsumsi
  positif; histori konsumsi positif tetap immutable. Recovery UI bersifat
  capability-aware: Owner/Manager dapat membuka katalog, Staff mendapat
  instruksi eskalasi. Add-on legacy yang belum pernah disimpan sebagai rule nol
  tetap fail-closed dan memerlukan tindakan Owner/Manager; deployment tidak
  memutasi data tenant. Backup terenkripsi/disposable restore, exact-commit
  gates, verifier 23/23, service/journal, dan public-security smoke 3/3 lulus.
  Status `CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED / AUTHENTICATED_UAT_PENDING / BUSINESS_READY=false`.

- S402 exact source `afb62b3f9d7e61b29f57a9b4f35ad91e420c47ce`
  aktif pada immutable release `20260907061232-afb62b3`, rollback
  `20260906181822-9bab958`. MySQL 8.4 full rollback/reapply, backup terenkripsi
  dan disposable restore, verifier, authenticated Owner/Staff UAT read-only,
  actual rollback drill/reactivation, service/journal, serta public-security
  smoke lulus. Shared lock sudah dilepas; `BUSINESS_READY=false` karena pilot
  dua studio dan provider canary belum ditutup.

- Rilis gabungan S422/S423 exact source
  `9bab95864246708345f2c01321991b849c15c4b8` kini tercakup secara kumulatif
  dalam active exact `afb62b3f9d7e61b29f57a9b4f35ad91e420c47ce`, immutable
  release `20260907061232-afb62b3`, rollback `20260906181822-9bab958`. Full
  exact-main gates, multi-device browser acceptance, fresh encrypted
  backup/checksum/disposable restore, atomic activation, verifier,
  authenticated Owner/Staff UAT read-only, actual rollback drill/reactivation,
  service/journal, dan public-security smoke lulus. Shared lock sudah dilepas;
  `BUSINESS_READY=false`.

- S423 exact source `9bab95864246708345f2c01321991b849c15c4b8`
  mendaftarkan dialog Block Time sebagai editor aktif selama terbuka. Bootstrap
  dashboard dari interval, focus, visibility, invalidasi lintas tab, dan
  pemeriksaan versi release ditahan sehingga draft operator tidak dihidrasi
  ulang; feed notifikasi ringan tetap boleh berjalan dan refresh penuh pulih
  setelah dialog ditutup. Draft hanya in-memory, tanpa API, database, schema,
  permission, atau perubahan tenant. Playwright mobile/tablet/desktop 3/3,
  regresi dialog 7/7, regresi DP custom multi-device 6/6, backend 22/22 (217
  assertion), tooling dashboard 18/18, typecheck/build/design audit, serta
  audit dependency nol lulus. Status `CONFIRMED / SOURCE_PUSHED /
  LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED /
  AUTHENTICATED_UAT_PASSED / ROLLBACK_DRILL_PASSED / BUSINESS_READY=false`.

- S422 exact source `1dd3c54f247c9463f51e8d7e0d678cc5eb50dd4c`
  memperluas engine DP booking manual dengan plan `deposit_custom`. Operator
  memilih nominal Rupiah exact, sedangkan server tetap menjadi sumber
  kebenaran total dan menolak nilai kosong, non-integer, <=0, atau >= total.
  Nilai disimpan pada ledger cicilan yang sama dengan DP 50%; alur bukti,
  verifikasi, partially paid, pelunasan, Closing, report/export, pembatalan,
  koreksi append-only, permission, tenant/cabang, idempotency, dan concurrency
  tetap fail-closed. Tidak ada migration baru. Full Feature 1.341/1.341
  (15.125 assertion), focused 11/11 (133 assertion), typecheck/build, audit
  Composer/npm/OSV nol, dan visual 6/6 pada empat profil mobile 320-430 px
  serta desktop lulus tanpa overflow dengan target kontrol minimal 44 px.
  Status `CONFIRMED / SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED / AUTHENTICATED_UAT_PASSED / ROLLBACK_DRILL_PASSED /
  BUSINESS_READY=false`.

- Rilis kumulatif mobile exact
  `80c100c0c1aadf2a276fb8b0c424078718faa059` aktif sebagai immutable release
  `20260902162647-80c100c`, dengan rollback kompatibel
  `20260902154557-e0f2214`. Sidebar admin kini hanya memiliki satu active
  route, memakai kontras 5,699:1, dan menyaring menu berdasarkan capability
  Owner/Manager/Staff. Shell, Settings, Detail Booking, Promo, Jam Cabang, dan
  dialog Block Time sudah diuji terhadap safe area, fokus keyboard, Escape,
  backdrop, target 44 px, forced colors, reduced motion, zoom 200%, landscape,
  desktop 1440x900, serta tujuh ukuran mobile dari 320x700 sampai 430x932.
  Full Feature 1.361/1.361 (15.216 assertion), build, design audit, audit
  dependency, visual 19 passed dengan 11 controlled skips, encrypted backup,
  disposable restore, atomic activation, verifier, service/journal, dan
  public/security smoke lulus. UAT manual Andreas tidak dipetakan sebagai
  authenticated evidence karena kontrak kanonik mewajibkan exact surface,
  viewport, dan check dari runner read-only. Credential bridge belum aktif;
  actual rollback drill menunggu authenticated UAT tersebut. Status
  `CONFIRMED / PRODUCTION_ACTIVATED / AUTHENTICATED_OPERATOR_UAT_PENDING /
  ROLLBACK_DRILL_PENDING / BUSINESS_READY=false`.

- Block Time jam malam exact merge
  `e0f221435df3b2b8c92649fc0c69da70b1d207dc` dari PR #102 menyediakan
  pemilih jam/menit 24 jam yang konsisten sampai `23:59` di desktop dan mobile.
  Kalender harian serta preview dampak tidak lagi berhenti pada rentang jam
  hardcoded, dan edit dari `Semua Cabang` tetap memakai cabang asal block.
  Validasi server menolak nilai di luar `00:00-23:59`, collision ID lintas
  tenant, dan upaya Staff memindahkan block dari cabang yang tidak ditugaskan.
  Focused controller 11/11 (84 assertion), availability 6/6 (19 assertion),
  Playwright CRUD desktop 1/1, picker desktop/mobile 2/2, typecheck, build,
  Pint, diff check, dan main CI lulus. Fresh encrypted backup run
  `20260902T154254Z`, checksum, disposable restore, exact artifact, atomic
  activation, verifier independen 23/23, dan public/security smoke 3/3 lulus.
  Production aktif pada `20260902154557-e0f2214` dengan rollback
  `20260902061038-1ce62c9`. Status `CONFIRMED / SOURCE_PUSHED /
  LOCAL_VALIDATED / CI_PASSED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED / BUSINESS_READY=false`; authenticated operator UAT
  masih pending karena credential bridge lokal belum aktif.

- Exact merged source `1ce62c9d3d4afdef11fc3d8c2e8e83400fa8379d`
  menutup double count pada breakdown closing untuk pembayaran campuran.
  Owner/Staff memakai breakdown ledger server sehingga pembayaran awal
  Transfer Manual/QRIS dan add-on onsite Cash tetap pada metode masing-masing.
  Full Feature 1.325/1.325 (14.983 assertion), focused PHP 19/19 (141), unit
  3/3, Playwright closing 1/1, build/typecheck/format, audit dependency, dan
  dua run CI final lulus. Production aktif pada `20260902061038-1ce62c9`
  dengan rollback `20260902051946-c71ac54`; backup/restore, exact artifact,
  atomic activation, verifier 23/23, dan canary read-only PR Ponorogo lulus.
  Status `CONFIRMED / SOURCE_PUSHED / CI_PASSED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED / BUSINESS_READY=false`; authenticated Owner/operator
  UAT masih pending.

- Exact source `6da06fed08df020b4acab4a77c6ad3215ea32dad` memperbaiki
  anomali jam Add-on OTS pada laporan. Sumber masalahnya adalah `created_at`
  UTC yang sebelumnya diformat langsung sebagai jam tenant. Transaksi baru
  kini menulis tanggal/jam finansial dalam zona tenant, sementara laporan
  mengonversi baris historis dari UTC sebelum display dan in-memory sort.
  Tidak ada migration atau rewrite ledger. Focused 14/14 (89 assertion), full
  Feature 1.352/1.352 (15.142 assertion), typecheck, build, format, serta audit
  dependency nol lulus; PR #96 dan #98 lulus CI. Guarded release aktif pada
  `20260902044110-6da06fe` dengan rollback `20260901155248-9ebdcf1`.
  Production read-only canary membuktikan empat baris historis 4/4 mengikuti
  `Asia/Jakarta`. Verifier efektif 22/23 karena `origin/main` maju ke commit
  lain setelah rilis; seluruh pemeriksaan runtime lulus dan exact release tetap
  ancestor dari main. Status `CONFIRMED / SOURCE_PUSHED / CI_PASSED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / BUSINESS_READY=false`.

- S402 final source `afb62b3f9d7e61b29f57a9b4f35ad91e420c47ce`
  menutup gap query history closing lintas cabang pada MySQL. Kandidat awal
  dengan prefix tenant/date terbukti tidak dipilih optimizer dan masih
  filesort; correction full-column tenant+date+ordering kini dipakai sebagai
  covering index tanpa filesort. Pada MySQL 8.4.9 sintetis 120.000+120.000
  baris, p50 closing turun 406,5444 menjadi 0,2207 ms dan revision turun
  462,8893 menjadi 0,2730 ms. Rollback/reapply menjaga semua baris, database
  audit 98 tanpa failure, focused 41/41 (477 assertion), full Feature
  1.314/1.314 (14.859 assertion), typecheck/build, dan audit dependency nol
  lulus. Scope tenant/branch, permission, dan data bisnis tidak berubah.
  Status `SOURCE_PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`; release `20260907061232-afb62b3`, rollback
  `20260906181822-9bab958`, dan `BUSINESS_READY=false`.

- S401 exact `cd3a5e12d58d8e0b3aecf02b9470fad256396f2a` menutup gap
  kronologi receipt: schema v3 mewajibkan `executedAt` berzona waktu, kalender
  release/observasi valid, dan observasi tidak lebih awal dari UTC timestamp
  immutable release. TDD merah 10/11 menjadi hijau 11/11; pilot 22/22,
  authenticated UAT 15/15, typecheck/build, audit dependency nol, dan diff
  check lulus. Tooling-only; production tetap S385, UAT speaker dan pilot masih
  pending, serta `BUSINESS_READY=false`.

- S400 exact `f03f0db8a7f7018b9405a17c9e1beb79084fd752` menutup gap
  bahwa receipt otomatis/headless sebelumnya dapat memiliki bentuk yang mirip
  evidence dengar fisik. Schema v2 sekarang mewajibkan versi Chrome/Edge
  dotted-numeric, output speaker fisik, konfirmasi observasi manual, dan
  `automationOnly=false`; template pending sengaja fail-closed. TDD merah
  audio 7/10 dan pilot 17/22 menjadi hijau 10/10 dan 22/22, disertai
  authenticated UAT 15/15, typecheck/build, audit dependency nol, dan diff
  check. Tooling-only; production tetap S385, UAT speaker dan pilot masih
  pending, serta `BUSINESS_READY=false`.

- S399 exact `d86e8fc8fb7945042ee17a9130e01b53af29a752` menutup jalur
  bypass pilot yang sebelumnya hanya mengikat authenticated UAT dan otorisasi.
  Schema pilot v3 kini mewajibkan receipt physical audio UAT tervalidasi untuk
  exact source/release/digest otorisasi yang sama dan mengikat SHA-256 file
  aktual ke evidence pilot. Missing/failed/wrong-provenance receipt dan hash
  mismatch gagal tertutup tanpa membocorkan path. Tooling 22/22 + 9/9 + 15/15,
  typecheck/build, dan audit dependency nol lulus. Ini tooling-only; production
  tetap S385, UAT speaker fisik masih pending, pilot belum diterima, dan
  `BUSINESS_READY=false`.

- S398 exact `69c289958ec2acbcde27b56b915fcd1e8d21cbb2` menutup gap
  struktur receipt UAT audio fisik dengan generator template create-only dan
  validator fail-closed. Bukti hanya diterima untuk exact provenance S385,
  digest otorisasi tepercaya, Chrome/Edge, Owner/Staff, dan 20/20 gate. Schema
  menolak field tambahan atau marker PII/secret/URL/identifier dan mensyaratkan
  data sintetis, tanpa customer/provider pembayaran/WhatsApp, cleanup selesai,
  reviewer terkonfirmasi, serta Critical/High nol. Tooling 44/44 gabungan,
  typecheck/build, dan audit Composer/npm nol lulus. Perubahan hanya tooling,
  test, dan runbook; production tetap S385, UAT speaker fisik tetap pending,
  dan `BUSINESS_READY=false`.

- S397 exact `ff07a024a6017389343c965fc2c0046786b9ade3` membuktikan hard
  reload tidak memutar ulang booking yang sudah diklaim, sedangkan booking baru
  berikutnya tetap memutar satu batch tiga nada. TDD merah menerima nol nada
  setelah reload dan correction mempertahankan kontrak exact-once.
  Exact-commit Chromium lulus 17/17 skenario dengan 51 eksekusi pada mobile,
  tablet, dan desktop. Focused PHP 21/21 (113 assertion), unit 9/9,
  typecheck/build, audit dependency nol, dan diff check lulus. Tidak ada
  runtime/migration/deploy; production tetap S385 dan status
  `SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED /
  PRODUCTION_UNCHANGED / AUDIO_UAT_PENDING / BUSINESS_READY=false`.

- Acceptance kumulatif S386-S396 exact
  `a0fcba18556355e67ff8fb84f7aa24f35bdc3590` membuktikan satu event hanya
  berbunyi pada satu dari dua tab, refocus tidak replay, mode mute menahan
  event, aktivasi kembali tidak memutar event tertahan, serta nada booking
  `659.25/830.61/987.77 Hz` berbeda dari verifikasi pembayaran
  `783.99/1046.5/783.99 Hz`. Finance Admin tanpa `manage_booking_status`
  menghasilkan nol nada untuk verifikasi pembayaran/transfer manual, sedangkan
  booking web berikutnya tetap berbunyi sekali tanpa replay saat refocus.
  Mute Owner juga terbukti tidak bocor ke Finance Admin pada tenant/browser
  yang sama: Finance tetap aktif dengan tiga nada booking, sedangkan Owner
  tetap mute setelah login kembali dan menghasilkan nol nada. Gangguan 503
  sintetis pada request recovery tetap diam; booking baru sesudah pulih
  berbunyi satu rangkaian tiga nada dan refocus tidak replay. Browser offline
  juga tetap diam saat refocus; setelah reconnect, booking baru memutar tepat
  satu rangkaian `659.25/830.61/987.77 Hz` dan online/refocus berikutnya tidak
  replay. Expiry sesi 419 mengarah ke login tanpa nada; login ulang membentuk
  baseline senyap, lalu booking baru berbunyi tepat sekali tanpa replay saat
  refocus. Saat visibility state dashboard tersembunyi, booking baru juga
  memutar tepat satu rangkaian tiga nada; kembali visible/refocus tidak replay.
  Saat halaman tersembunyi dan lifecycle beku, booking staged tetap diam;
  resume, visible, dan focus memanggil feed lalu memutar satu rangkaian, dan
  lifecycle/focus kedua tidak replay. Saat halaman berada dalam simulasi
  bfcache, booking staged pada `pagehide` tetap diam; `pageshow` dan focus
  memutar satu rangkaian, lalu transisi/focus berikutnya tidak replay.
  Browser 16/16 dengan 48 eksekusi viewport,
  focused PHP 21/21 (113 assertion), unit 9/9, typecheck/build,
  serta audit dependency nol lulus. Runbook UAT fisik memiliki 10 gate.
  Tidak ada runtime/migration/deploy; status `SOURCE_PUSHED /
  LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / PRODUCTION_UNCHANGED /
  AUDIO_UAT_PENDING / BUSINESS_READY=false`.

- Audio notifikasi admin S385 aktif pada exact merged main
  `154ab5e8e7049e1f0155b304ae9da7c03363bc69`, immutable release
  `20260831041833-154ab5e`, dengan rollback
  `20260831025235-58e1303` yang tersedia dan kompatibel.
  Booking web baru dan verifikasi transfer mempunyai chime berbeda, kontrol
  suara per tenant/akun, autoplay recovery, deduplikasi polling/lintas tab,
  serta feed ringan yang tenant/cabang/capability scoped. Browser yang belum
  mendapat interaksi tidak mengklaim audio berhasil; dashboard harus tetap
  terbuka karena fitur ini bukan native push. Fresh encrypted backup/checksum/
  disposable restore, exact-commit release gate, verifier, report canary
  32/32, service/journal, migration pending 0, dan public/security smoke 3/3
  lulus tanpa exception. Status `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED /
  AUDIO_UAT_PENDING / BUSINESS_READY=false`; UAT speaker nyata masih
  diperlukan.

- Exact cumulative source S382
  `9d599c862cbdd4c650f53981a69da123ca4b3c7a` aktif pada immutable release
  `20260831010633-9d599c8`, dengan rollback
  `20260831004436-257df79`. Full exact-main 1.327/1.327 (14.883 assertion),
  artifact immutable, encrypted backup/checksum/disposable restore, migration
  compatibility, atomic switch, verifier 23/23, report canary 32/32,
  migration pending 0, service/journal, public/security smoke 3/3, dan
  authenticated Owner/Staff UAT read-only lulus. Rollback drill aktual
  mengaktifkan rollback lalu mereaktivasi S382 dengan health tetap hijau.
  Wrapper release memegang shared lock sendiri, cleanup interrupt-safe, menulis
  receipt cancellation terminal, dan tidak mengklaim deployment sebelum
  activation. Status
  `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / UAT_ACCEPTED /
  BUSINESS_READY=false`; pilot dua studio dan provider canary belum ditutup.

- Kandidat S378 `5fb50f65b2aadd801a4dbb8f0d49b694268fe6a6`
  telah dipush dan tervalidasi lokal. Pada Laporan/Pengeluaran, staff mendapat
  aksi edit hanya untuk pengeluaran yang dibuat oleh ID akunnya sendiri dan
  hanya sebelum closing tanggal/cabang disubmit. Field yang dapat dikoreksi
  adalah nominal, metode pembayaran, kategori, dan catatan; tanggal, cabang,
  serta pencatat tetap immutable. Optimistic lock mencegah overwrite dari tab
  lain, mutex cabang/tanggal mencegah race dengan submit closing, ledger
  mempertahankan waktu kejadian awal, dan audit menyimpan before/after serta
  waktu edit. Row legacy tanpa creator ID sengaja fail-closed, bukan dibackfill
  dari nama staff. Full PHP 1.320/1.320 (14.743 assertion), focused 47/47,
  frontend 6/6, Playwright authenticated Staff mobile+desktop 2/2,
  build/typecheck/diff, migration partial-state dan rollback/reapply, serta
  audit dependency nol lulus. Tabel detail menggabungkan respons mutasi
  otoritatif, dialog mengembalikan fokus ke tombol pemicu, dan mutex frontend
  menolak double-submit sinkron. Status pada tahap kandidat `CONFIRMED /
  SOURCE_PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; kandidat ini
  kemudian masuk ke exact cumulative release S378 yang tercatat di atas.

- Exact cumulative source S377
  `6489030c0cb51e6aa9dafd03a704d628c10f2cad` aktif pada immutable release
  `20260830162300-6489030`, dengan immediate rollback
  `20260830064046-4b4d6f6`. Toast notifikasi admin memakai offset fixed aman
  di bawah header pada mobile dan desktop tanpa menutup lonceng/navigasi;
  live-region, tombol tutup 44 px, forced-colors, reduced-motion, dan
  no-overflow dipertahankan. Full Feature 1.282/1.282 (14.484 assertion), Saga
  AI 18/18, visual S377 6/6, correction selector paket 2/2, build/audit,
  encrypted backup/checksum/disposable restore, artifact immutable, atomic
  switch, verifier 23/23, report canary 32/32, migration pending 0,
  service/journal/smoke, authenticated Owner/Staff UAT, dan rollback/restore
  drill lulus. Status `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED /
  UAT_ACCEPTED / BUSINESS_READY=false`.

- Exact cumulative source S370
  `4b4d6f645153ccbaaca0be7fc1cb7bf5518d787f` aktif pada immutable release
  `20260830064046-4b4d6f6`, dengan immediate rollback
  `20260830042225-b37db08`. Artifact, encrypted backup/checksum/disposable
  restore, migration rehearsal, atomic switch, verifier 23/23, report canary
  32/32, migration pending 0, service/journal, smoke/security 3/3, serta
  authenticated Owner/operator UAT pada mobile dan desktop lulus. Status
  `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / UAT_ACCEPTED /
  BUSINESS_READY=false`; dua studio pilot dan provider canary belum ditutup.

- Rehearsal exact-main S369 pada source
  `30c343eb7d140dd3c45cded0f1a91d4527cdd44b` membentuk empat artefak
  release identik pada dua disk fisik berbeda. Capacity minimum, NTFS/health,
  reparse guard, archive entry, manifest/checksum, Git bundle exact HEAD,
  rollback ancestry ke `b37db0810f64731e46f18d026452a6cf3f65e86c`, dua restore
  disposable, cleanup, dan receipt binding semuanya lulus. Kedua receipt
  byte-identik dengan SHA-256
  `351b067ae02ff89f3461ab4b37ea0b5253cfc47e4327c663fd67c553dc3e8757`.
  Tidak ada network production, data customer, atau mutasi production. Status
  `CONFIRMED / LOCAL_VALIDATED / RELEASE_ARTIFACT_READY /
  IMPLEMENTED_NOT_DEPLOYED`.

- Hardening release-evidence S368 pada feature source
  `f40cf22689c21463a303bd7893749e092433d751` telah merge melalui PR #79 ke
  exact main `30c343eb7d140dd3c45cded0f1a91d4527cdd44b`. Helper evidence menolak
  eksekusi dari checkout selain exact candidate worktree sebelum canary atau
  SSH, mencegah kontrak receipt lama dipakai pada kandidat baru. Regression
  merah lalu hijau, focused 30/30 (373 assertion), full PHP 1.307/1.307
  (14.670 assertion), parser, typecheck, build, format, diff-check, dan audit
  dependensi nol lulus. Status `CONFIRMED / MERGED / LOCAL_VALIDATED /
  IMPLEMENTED_NOT_DEPLOYED`; production tidak berubah.

- Exact cumulative source `b37db0810f64731e46f18d026452a6cf3f65e86c`
  aktif pada immutable release `20260830042225-b37db08`; immediate rollback
  `20260829175230-435dbfd` tersedia dan kompatibel. Fresh encrypted backup,
  checksum, capacity preflight, disposable restore, full release gate,
  verifier independen 23/23, kontrak post-switch 37/37, report canary 32/32,
  migration pending 0, service/journal, dan public/security smoke 3/3 lulus.
  Authenticated read-only Owner/Staff UAT mobile+desktop diterima tanpa mutasi,
  issue, PII, atau secret. Status `CONFIRMED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED / UAT_ACCEPTED / BUSINESS_READY=false`; pilot dua
  studio dan provider canary tetap residual gate.

- Closing Staff S359/S362 feature source
  `c50ef8b60487aee6775cc441151a6c8575500cdf` telah merge melalui PR #78 ke
  exact main `b37db0810f64731e46f18d026452a6cf3f65e86c` dan memisahkan tiga hal yang
  sebelumnya mudah tertukar: konfirmasi hitungan fisik, alasan selisih per
  material, dan catatan operasional umum. Selisih plus maupun minus kertas
  foto atau packaging dapat disubmit setelah material tersebut dikonfirmasi
  dan diberi alasan; nilai fisik nol juga dapat dikonfirmasi secara eksplisit.
  Preflight menampilkan blocker konkret, submit mengarahkan ke input pertama
  yang perlu diperbaiki, dan blocker ledger keras menyediakan tautan menuju
  pengaturan stok. Backend, workspace Staff, laporan Owner, teks, PNG, dan
  pemulihan draft memakai kontrak yang sama. Ledger tetap server-authoritative,
  rekonsiliasi tetap audited, dan `STOCK_UNINITIALIZED` maupun
  `INSUFFICIENT_STOCK` tidak dibypass. Full Feature 1.271/1.271 (14.428
  assertion), focused 17/17 (93), contract 9/9, browser 6/6, persistence
  18/18 pada baseline awal. Validasi ulang exact-main lulus focused PHP 17/17,
  full PHP 1.306/1.306, contract 9/9, browser mobile/desktop 12/12,
  TypeScript/build/Pint, npm/OSV nol, serta MySQL 8.4 disposable 10/10 dengan
  migrate-fresh dan cleanup bersih. Status `CONFIRMED / MERGED /
  LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; production tidak berubah.

- Hardening release S355 sudah merge pada exact main
  `04548e539c52924a9629a5db1670ee80bed99b93`. Media removable NTFS/ReFS yang
  sehat dapat menjadi mirror artifact bila benar-benar memakai disk fisik
  terpisah; kapasitas, reparse guard, filesystem/health, checksum, Git bundle,
  dan rollback ancestry tetap wajib lulus. Artifact exact-main dua salinan
  sudah tervalidasi, tetapi tidak ada deployment production. Status
  `RELEASE_ARTIFACT_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`.

- Manual Booking OTS `Mulai sekarang` aktif untuk seluruh tenant pada exact
  cumulative source `b2790d64232b24222c3bc383c3b445d760786f2d`, immutable
  release `20260829062031-b2790d6`; rollback
  `20260829053952-804fb58` tersedia dan kompatibel. Waktu mulai berasal dari
  jam tenant authoritative di server dan tidak dapat diganti oleh tanggal/jam
  client. Role dengan capability override dapat melayani walk-in di luar jam
  operasional, sementara payment hold, konflik slot/resource/linked resource,
  cross-midnight, tenant/cabang, permission, idempotency, concurrency, dan
  audit tetap fail-closed. Booking menyimpan `walk_in`, mode mulai, timezone,
  alasan override, dan waktu server; replay double-submit mengembalikan hasil
  awal. Bila closing tanggal tersebut sudah dikunci, sistem menyimpan revisi
  sebelumnya, membuat adjustment request dan task admin, lalu menghitung ulang
  ringkasan finansial tanpa menimpa kas fisik. Konfirmasi/reminder email hanya
  dijadwalkan bila consent operasional eksplisit tersedia; marketing consent
  tidak diasumsikan. Export menampilkan mode, timezone, dan override. Gate
  exact-main: PHP 1.296/1.296 (14.519), focused 17/17 (132), MySQL 8.4
  migration rehearsal, TypeScript/build, visual mobile/desktop, changed-file
  Pint, dependency audit nol, encrypted backup/disposable restore, verifier
  23/23, report canary 32/32, migration pending 0, journal 0 error, serta
  public/security smoke 3/3. Authenticated read-only Owner/Staff UAT lulus
  tanpa mutasi, PII, atau secret. Status `CONFIRMED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED / UAT_ACCEPTED / BUSINESS_READY=false`; pilot dua studio
  dan provider canary tetap gate bisnis terpisah.

- Exact cumulative source `804fb5868fb6a7d762b7c2621c653d318a8eef57`
  aktif pada immutable release `20260829053952-804fb58`; rollback
  `20260829051850-176949b` tersedia dan kompatibel. Release menutup target
  sentuh Staff 44 piksel serta menyelaraskan UAT dengan capability laporan
  operasional tanpa melonggarkan halaman owner-only. Full release gate, backup
  terenkripsi/checksum/restore disposable, verifier 23/23, canary 32/32,
  migration pending 0, journal 0 error, dan smoke/security 3/3 lulus.
  Authenticated read-only Owner/Staff UAT lulus pada 390x844 dan 1440x900:
  target minimum 44 piksel, accessibility check hijau, request failure,
  browser/server error, overflow, dan mutasi seluruhnya 0, serta tidak ada PII
  atau secret. Status `CONFIRMED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED / UAT_ACCEPTED / BUSINESS_READY=false`; pilot dua studio
  dan provider canary tetap gate bisnis terpisah.

- Booking-void financial integrity aktif pada exact cumulative source
  `3ae80ddada59b3c3eb23932c42c9fc9a4de60a6c`, immutable release
  `20260828233547-3ae80dd`; rollback `20260828220429-9a38252` kompatibel.
  Owner/manager dapat membatalkan booking manual salah catat dengan alasan
  terstruktur tanpa menghapus histori. Backend menyimpan ledger void dan
  snapshot asal, membuat reversal untuk transaksi manual, mengecualikan
  booking dari report/omzet/analitik paket, melepas slot, serta membuat revisi
  closing bila hari terkait sudah ditutup. Booking provider-paid/refunded
  tidak dapat memakai void dan tetap mengikuti alur refund; hard delete paid
  booking ditolak. Idempotency receipt, optimistic lock, tenant/branch scope,
  dan audit event mencegah retry ganda serta perubahan dari tab lama. Gate
  exact-main: PHP 1.287/1.287 (14.458), MySQL 8.4 booking-void 4/4,
  TypeScript/build, browser desktop/mobile, dependency audit nol, encrypted
  backup/disposable restore, verifier 23/23, canary 32/32, reconciliation
  score 100 tanpa finding, 0 migration pending, journal 0 error, dan
  public/security smoke 3/3. Status `PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED / BUSINESS_READY=false`; authenticated Owner/operator
  UAT belum berjalan karena credential bridge lokal tidak aktif.

- Styled XLSX aktif pada exact cumulative source
  `9a382520ccbfe8d3a8ebea0d64e7dfffc5be9e09`, immutable release
  `20260828220429-9a38252`; rollback `20260828210027-91545d1` kompatibel.
  Laporan umum mempunyai ringkasan, data utama, dan kamus status, sedangkan
  closing memisahkan ringkasan, keuangan, sesi/stok, audit/revisi, serta kamus
  status. Nilai Rupiah/tanggal/jam tetap typed; freeze pane, filter, width,
  wrap, warna status, dan print layout memudahkan review manusia. Formula
  injection dinetralisasi, CSV tetap kompatibel, dan hanya jalur export server
  yang authoritative. Exact-main lulus PHP 1.282/1.282 (14.404), focused
  workbook 3/3 (31), closing/report browser 12/12, TypeScript/build,
  dependency audit nol, openpyxl, encrypted backup/disposable restore,
  verifier 23/23, canary 32/32 scope, migration pending 0, journal 0 error,
  serta public/security smoke 3/3. Status `PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED / BUSINESS_READY=false`; authenticated Owner/operator
  UAT belum berjalan karena credential bridge lokal tidak aktif.

- Closing dan Task Manager S341-S344 aktif pada exact cumulative source
  `91545d1f974b5e992cc661637c9e234ef504dbec`, immutable release
  `20260828210027-91545d1`; rollback `20260828180149-7d82f30` kompatibel.
  Konfigurasi grup WhatsApp bukan prasyarat closing; admin menyalin teks atau
  memakai share sheet lalu mengirim manual. Laporan salinan memuat rekap sesi
  per paket, add-on, pemasukan, pengeluaran, dan net harian tanpa PII customer.
  Task integritas laporan menggunakan target server-authored untuk closing atau
  booking terkait, dilengkapi ringkasan masalah, tindakan yang disarankan, dan
  kondisi selesai. Sistem tetap hanya mendeteksi dan mengarahkan, tidak
  mengoreksi data bisnis otomatis. Repair/replay idempoten menyisakan 0 task
  legacy tidak terhubung dan 0 action hilang; satu warning closing valid tetap
  tersedia dengan tindakan spesifik. PHP 1.279/1.279 (14.373),
  TypeScript/build, browser serial 10/10, encrypted backup/disposable restore,
  0 migration pending, reconciliation 15 scope/0 gagal, verifier 23/23, serta
  public/security smoke 3/3 lulus. Status `PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED / BUSINESS_READY=false`; authenticated Owner/operator
  UAT belum berjalan karena credential bridge lokal tidak aktif.

- Wave B analitik booking per paket exact source
  `7d82f308da02357fd4de3677b96e81fd53be0424` aktif pada immutable release
  `20260828180149-7d82f30`; rollback `20260828174039-806adbe` kompatibel.
  Surface Owner menyediakan filter bulan/custom, ringkasan
  eligible/mapped/unmapped, reconciliation, drilldown per paket, CSV, scope
  cabang/resource, dan ETag. Gate exact tree: PHP 1.274/1.274 (14.344),
  focused 17/17 (174), TypeScript/build, browser desktop 3/3 dan mobile 2/2
  dengan satu skip terkontrol, changed-file Pint, dependency audit nol, fresh
  encrypted backup/disposable restore, 0 pending migration, service/journal,
  public/security smoke 3/3, serta read canary 32/32 tanpa mutasi. Invariant
  `eligible = mapped + unmapped` dan reconciliation seluruh scope lulus.
  Status `CONFIRMED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED /
  BUSINESS_READY=false`; authenticated Owner/Staff UAT nyata belum dijalankan
  karena credential bridge lokal tidak aktif.

- Release kumulatif S319-S322 exact source
  `806adbe44b5d5ee2a2437fb3f066effd73c49b67` aktif pada immutable release
  `20260828174039-806adbe`; rollback `20260828153427-21d87e9` kompatibel.
  Fitur consumable add-on dan rekap closing harian aktif bersama guard data,
  snapshot booking, paid-only aggregation, dan exactly-once closing. Full PHP
  1.273/1.273 (14.307), focused blocker 17/17 (89), TypeScript/build,
  changed-file Pint, dependency audit nol, encrypted backup/disposable restore,
  0 pending migration, report canary 32/32, DB audit 100/100, service/journal,
  serta public/security smoke 3/3 lulus. Satu relasi payment session terminal
  yatim yang memblokir percobaan pertama diperbaiki preserve-first tanpa
  menghapus session atau provenance provider; audit akhir orphan 0. Backfill
  add-on legacy tetap preview-only: scanned 47, mapped 0, unmapped 47,
  planned/changed 0, `applied=false`. Status `CONFIRMED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED / BUSINESS_READY=false`;
  authenticated Owner/Staff UAT dan mapping legacy masih pending.

- Batch konsumsi stok add-on S319-S322 exact source
  `8203f0131a366b81b8922127d6cd6bda06357b2d`: Owner dapat mengaktifkan dan
  mengisi kuantitas kertas foto serta packaging per unit add-on dari editor
  katalog. Backend menyimpan pasangan rule lengkap secara atomik, membuat
  versi baru hanya saat nilai berubah, membatch read rule, dan mempertahankan
  snapshot rule di baris booking ketika booking disinkronkan ulang. Closing
  mengambil snapshot authoritative dan hanya menghitung add-on paid/confirmed,
  sehingga Add Person dan Cetak 4R menambah pengeluaran fisik tanpa double
  count atau dipengaruhi edit katalog masa depan. Penghapusan add-on juga
  menghapus rule terkait dalam transaksi yang sama. Command rekonsiliasi lama
  default read-only, fail-closed pada manifest parsial, audit, dan idempoten;
  apply belum dijalankan. Full PHP 1.266/1.266 (14.250), focused 28/28 (208),
  full TypeScript, build, browser safety mobile/desktop 2/2, CRUD 1/1, serta
  Composer/npm/OSV audit nol lulus. Status `CONFIRMED / PUSHED /
  LOCAL_VALIDATED / UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / IMPLEMENTED_NOT_DEPLOYED / PRODUCTION_UNCHANGED`;
  tidak ada migration baru dan rollout production berada pada task koordinasi.

- Rekap closing harian S319 exact merged source
  `31e78b8f225d06ceb4f9823c2bdb0ff552ef7d37`: operator dapat membaca total
  sesi, jumlah per paket, kuantitas add-on, total pemasukan, pengeluaran, net,
  breakdown pembayaran, cash fisik, dan variance pada workspace serta artefak
  salinan yang sama. Agregasi berasal dari booking completed, snapshot katalog,
  normalized add-on, dan proyeksi finance server-side anti-double-counting
  dalam scope tenant/cabang/tanggal; PII customer tidak masuk report. Copy dan
  share tetap manual tanpa API pembuka WhatsApp. Full PHP 1.261/1.261 (14.210),
  contract 7/7, Playwright closing 3/3, typecheck/build/Pint, serta dependency
  audit nol lulus. Status `CONFIRMED / PUSHED / LOCAL_VALIDATED /
  QA_VALIDATED / SECURITY_VALIDATED / DATA_INTEGRITY_VALIDATED /
  IMPLEMENTED_NOT_DEPLOYED / PRODUCTION_UNCHANGED`; deploy dikonsolidasikan
  oleh task koordinasi dan authenticated UAT tetap pending.

- Combined exact-main S316-S318 source
  `21d87e9aa7fdb921e3877f5fd448ff7117128fc6`, immutable release
  `20260828153427-21d87e9`, rollback `20260828141625-9440c16`: task urgent
  tetap membawa target typed/server-authored dan gagal tertutup, sementara
  workspace report/closing S318 serta database guard aktif dalam release yang
  sama. Release wrapper memverifikasi binding backup tiga kali termasuk
  sesudah upload, sehingga pergantian backup terjadwal tidak dapat lolos dengan
  receipt stale. Full suite 1.259/1.259 (14.188 assertion), build/browser,
  audit dependency nol, encrypted backup/disposable restore, verifier 23/23,
  canary 32/32, DB audit 100, 0 pending migration, preview repair residual 0,
  service, dan public smoke lulus. Operational WhatsApp customer/owner tetap
  off, OTP tetap aktif, dan template WA tetap copy-only/manual. Status
  `CONFIRMED / PUSHED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`;
  authenticated Owner/operator UAT dan `BUSINESS_READY` masih pending.

- Reporting dan closing audit S318 exact source
  `933d523834dff668067e2296fce8cdb0db67e61e`, immutable release
  `20260828151033-933d523`, rollback `20260828141625-9440c16`: Owner dapat
  membaca revision history closing melampaui halaman awal, notes dan isi
  operasional lengkap, export yang aman, grafik pendapatan aksesibel, serta
  status integritas yang langsung dapat ditindaklanjuti. Backend membatch read
  model, membatasi export sebelum snapshot hydration, men-stream hash artifact,
  menjaga capability/tenant/cabang, dan menambah index baca dengan online DDL.
  Immutable runner lulus full test/build/E2E/audit, backup terenkripsi,
  disposable restore, migration contract, atomic switch, manifest, service,
  serta smoke publik. Pascarelease: 0 pending migration, report-read canary
  32/32, DB audit 100, dua delivery WhatsApp legacy dilepas dari reference
  booking dengan backup privat/audit dan tanpa penghapusan, serta rekonsiliasi
  tujuh hari memproses 15 scope tanpa failure dan membuat 6 temuan review-only
  tanpa koreksi data otomatis. Independent verifier mengonfirmasi seluruh gate
  runtime; remote `main` kemudian maju ke hotfix tooling-only sehingga exact
  main pointer dicatat terpisah dari active runtime. Status `CONFIRMED / PUSHED
  / QA_VALIDATED / SECURITY_VALIDATED / DATA_INTEGRITY_VALIDATED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; authenticated Owner/operator
  UAT dan `BUSINESS_READY` masih pending.

- Reporting dan closing detail S317 exact source
  `14652bb9f6f5715aad33936a4adc3a98f5bfc26c`, immutable release
  `20260828130503-14652bb`, rollback `20260828121721-cde8dd5`: dashboard Owner
  menyediakan trend pendapatan 7 hari, 30 hari, bulan berjalan, dan periode
  pilihan dari bucket server; grafik/bar dapat di-drill-down per tanggal dan
  filter tersimpan di URL. Kalender serta history closing dapat difilter dan
  dipaginasi, sedangkan detail menampilkan ringkasan cash, notes/review/
  correction, revisions, sessions, add-ons, expected/actual/variance stok,
  catatan, artifact, dan delivery tanpa menaruh data privat ke knowledge.
  Read model dan endpoint history/detail memakai capability, tenant, cabang,
  throttle, dan no-store. Cabang tanpa modul stok operasional dapat melakukan
  cash closing; ketika modul aktif, expected berasal dari ledger dan actual
  tetap hitung fisik manual. Full PHP 1.228/1.228 (13.892 assertion), focused
  38/38 (237), browser 3 pass/1 intentional skip, persistence 18/18,
  build/typecheck, Composer/npm production audit nol, backup terenkripsi
  `20260828T130052Z`, disposable restore, verifier 19/19, 0 migration pending,
  0 queue error, serta public/security smoke 3/3 lulus. Release exception
  menerima tepat dua delivery WhatsApp legacy hanya ketika suspend aktif dan
  tidak ada failure audit lain. Status `CONFIRMED / PUSHED / QA_VALIDATED /
  SECURITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`;
  authenticated Owner UAT dan `BUSINESS_READY=false`.

- Report-integrity task action contract S316 exact source
  `cde8dd53bb70541a88907e1e83774deaf9610bf6`, immutable release
  `20260828121721-cde8dd5`, rollback `20260828112935-1af16b1`: issue report
  mempunyai identity/fingerprint kanonik, task/notification lifecycle
  idempotent, dan action target bertipe dengan URL server-authored relatif
  `/admin/...`. UI report membuka issue tepat sesuai cabang/tanggal dan API
  tetap tenant/cabang/permission-scoped. Legacy task tanpa issue ditutup tanpa
  booking inference. Unique key serta CHECK database mencegah duplikasi/orphan
  aktif, termasuk bila rollback scheduler lama berjalan. Full PHP 1.222/1.222
  (13.822 assertion), focused combined 26/26 (359), focused final 33/33 (415),
  browser S316 4/4, persistence 18/18, build/typecheck, dependency audit nol,
  encrypted backup `20260828T115448Z`, disposable restore, verifier 19/19,
  0 migration pending, serta public/security smoke 3/3 lulus. Production
  preview menunjukkan `legacyTaskCount=0` dan `rollbackGuard=enforced`.
  Status `CONFIRMED / PUSHED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`;
  authenticated operator UAT dan `BUSINESS_READY=false`.

- Default email basic seluruh tenant exact source
  `1af16b1331e8bb11af2d026317c93201b64816b9`, immutable release
  `20260828112935-1af16b1`, rollback `20260828103607-92765aa`:
  confirmation pembayaran, reminder H-1, dan reminder H-3 aktif default untuk
  seluruh paket. Command aktivasi melakukan preflight provider/schema,
  pembaruan targeted DB+JSON, audit per tenant, dan replay idempotent tanpa
  mengubah konfigurasi WhatsApp atau setting lain. Production membuktikan
  15/15 tenant aktif, 15 audit event, replay 0 perubahan, outbox queued/retry
  kosong, serta reminder dry-run scanned/planned 0. Tenant baru default-on;
  Owner masih dapat opt-out melalui Settings. Provider/webhook siap dan
  WhatsApp customer/owner tetap off. Full PHP 1.219/1.219 (13.780 assertion),
  focused/release 30/30 (375), Node 18/18, Playwright 4/4, build/typecheck,
  dependency audit, backup terenkripsi `20260828T114345Z`, disposable restore,
  migration, service, rollback, dan public/security smoke 3/3 lulus. Auditor
  release 18/19 hanya karena remote main maju ke combined source S316 yang
  masih mencakup commit email ini. Status `CONFIRMED / PUSHED /
  PRODUCTION_DEPLOYED / TENANT_DEFAULT_ACTIVATED`; tenant-linked UAT dan
  `BUSINESS_READY=false`.

- Resilient customer email via Resend exact source
  `4aae315ce71933bf2d283a690fb060a95a29aa49`, aktif kumulatif pada exact
  production source `68b978e533d2fcc23dd7be23ddf23b2328f51a6b`, immutable release
  `20260828063524-68b978e`, rollback `20260828062330-4aae315`:
  `CONFIRMED / PUSHED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / PRODUCTION_DEPLOYED / EMAIL_PROVIDER_ACTIVATED /
  WEBHOOK_ACTIVATED`. Booking menyimpan email terenkripsi; pembayaran
  terverifikasi dapat membuat confirmation outbox exactly-once dan scheduler
  merencanakan reminder H-1/H-3 memakai timezone tenant. Dispatcher memeriksa
  ulang eligibility sebelum send, membatalkan reminder stale/reschedule, dan
  memakai idempotency stabil. Webhook memverifikasi signature raw body,
  membatasi payload/rate, dedupe event, serta menolak urutan status mundur
  tanpa mengubah booking/payment. Seluruh tenant toggle default-off. Full PHP
  1.207/1.207 (13.613 assertion), focused 7/7 (37), typecheck/build,
  dependency audit nol, fresh encrypted backup, disposable restore, migration,
  service, manifest, rollback, dan smoke/security 3/3 lulus. Restricted
  sending credential dan signing secret kini tersedia melalui secret store.
  Canary internal berizin diterima; signed `sent` dan `delivered` event masuk
  ke database, unsigned request ditolak `401`, public health `200`, queue/PHP
  aktif, dan window verifikasi tidak memiliki warning queue. Seluruh tenant
  toggle pada snapshot release provider masih opt-in mati; kontrak ini telah
  diganti oleh keputusan default-on seluruh tenant di atas. Tenant-linked confirmation/reminder,
  authenticated operator UAT, dan pilot belum dilakukan.
  `BUSINESS_READY=false`.

- Friendly customer email copy
  `92765aa96537573859de1562e3029616b380ea3a`, immutable release
  `20260828103607-92765aa`, rollback `20260828101352-90172ed`:
  confirmation, reminder H-1, dan reminder H-3 memiliki subject, heading,
  intro, serta CTA yang sesuai konteks. Ringkasan studio, lokasi, kode booking,
  jadwal, paket, dan total tetap tersedia. HTML dan plain text membawa recovery
  link tenant-scoped beserta URL cadangan sehingga detail booking dapat dibuka
  kembali setelah tab tertutup. Dynamic HTML di-escape, header text dibersihkan
  dari control/bidi characters, dan route tenantless tidak dipakai. Focused
  email 9/9 (90 assertion), pascarebase 23/23 (288), full PHP exact-commit,
  persistence 18/18, Playwright 4/4, format/build, dependency audit nol,
  encrypted backup `20260828T102722Z`, disposable restore, verifier 19/19,
  serta public/security smoke 3/3 lulus. First attempt berhenti sebelum VPS
  karena ENOSPC lokal; correction round kedua lulus setelah artefak duplikat
  dipindahkan secara recoverable. Outbox final kosong dan seluruh tenant toggle
  opt-in mati. Trial email ditahan karena alamat UAT belum mempunyai booking,
  sehingga tidak dibuat record sintetis atau recovery link 404. Status
  `CONFIRMED / PUSHED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`;
  tenant-linked UAT residual dan `BUSINESS_READY=false`.

- Salin template WhatsApp Booking Detail S313 exact source
  `68b978e533d2fcc23dd7be23ddf23b2328f51a6b`, immutable release
  `20260828063524-68b978e`, rollback `20260828062330-4aae315`:
  `CONFIRMED / PUSHED / QA_VALIDATED / SECURITY_VALIDATED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Setiap detail booking menyediakan Konfirmasi Sesi
  Foto, Pengingat Sesi Foto, dan Pengiriman Link Drive Foto yang dirender
  server-side dari template aktif tenant serta data booking terbaru. Editor
  tetap terpisah dari capability copy Staff; tenant/cabang, placeholder,
  status/jadwal/link, clipboard, cache, dan audit dipagari fail-closed. Copy
  manual tidak membuat delivery ledger, tidak mengubah state booking/hasil,
  tidak memanggil provider, dan tidak membuka WhatsApp. Full PHP 1.213/1.213
  (13.672 assertion), focused/release hardening, critical typecheck, build
  5.133 modul, dependency audit nol, fresh encrypted backup, disposable restore,
  migration, manifest, service, rollback, verifier 19/19, dan public/security
  smoke 3/3 lulus. Dispatch WhatsApp operasional tetap tersuspensi;
  authenticated clipboard UAT residual dan `BUSINESS_READY=false`.

- S309 plus hardening release transisi provider aktif pada exact source
  `a9127dc4595f2d8d7e60094ac330cac76448b255`, immutable release
  `20260827210830-a9127dc`, rollback `20260827125239-24a6bab`:
  `CONFIRMED / PUSHED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`.
  Seluruh URL return detail, transfer, QRIS, reschedule, dan callback menjaga
  slug tenant sehingga pembayaran sukses tidak berakhir pada path 404 tanpa
  tenant. Selama provider WhatsApp diganti, dispatch operasional customer dan
  owner disuspensi, retry/queue baru ditahan, dan OTP tetap terpisah. Dua
  delivery lama tetap utuh; exception release hanya berlaku jika verifier
  membuktikan persis dua record tersebut, tidak ada failure audit lain, dan
  suspend aktif. Fresh backup terenkripsi, checksum, disposable restore,
  artifact exact source, full/focused/browser/build/security/dependency gate,
  verifier 17/17, 0 migration pending, 0 queue error, dan smoke 3/3 lulus.
  Tidak ada canary WhatsApp atau pembayaran nyata; authenticated UAT, provider
  pengganti, dan pilot tetap menahan `BUSINESS_READY=false`.

- Closing Staff consumable stock sync exact source
  `24a6bab6d57aa3da2e1202a40ecf87210593832a`, immutable release
  `20260827125239-24a6bab`, rollback `20260827050516-1a69dce`:
  `CONFIRMED / PUSHED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`.
  Read model setting per cabang memisahkan global gate, branch opt-in,
  readiness ledger dua material, permission aktivasi, serta optimistic lock.
  Owner/Manager dapat mengaktifkan cabang siap; Admin Cabang hanya membaca dan
  Staff tidak memanggil endpoint pengaturan. Dialog Closing Staff sekarang
  memuat expected stock dari ledger backend, menjaga actual stock sebagai
  hitungan fisik, menyimpan draft lintas perangkat, dan mengirim ID plus
  lockVersion saat submit agar konsumsi tidak ganda. Production mempunyai
  tepat satu cabang ledger-ready dan cabang itu efektif aktif; aktivasi dicatat
  atomik melalui channel release yang disetujui Owner. Full PHP 1.188/1.188
  (13.391 assertion), focused/contract/browser/build/type/security/audit,
  fresh encrypted backup `20260827T125131Z`, disposable restore, exact release
  verifier 17/17, 0 migration pending, 0 queue error, dan public/security smoke
  3/3 lulus. GitHub Actions tidak memulai job karena billing akun, sehingga
  exact local/VPS gates menjadi release evidence. Authenticated Owner/Staff UAT
  dan closing bisnis pertama belum selesai; `BUSINESS_READY=false`. Tidak ada
  customer closing yang dimutasi untuk aktivasi, actual stock tetap manual,
  dan direct WhatsApp group delivery tetap default-off/non-scope.

- Release production S308 exact source
  `7e190cefbec7d3ee60b825bf61741ba81415f2e6` aktif pada immutable release
  `20260827120312-7e190ce`, rollback `20260827050516-1a69dce`:
  `CONFIRMED / PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`. S302-S307 terintegrasi tanpa migration delta. Fresh
  encrypted backup/offsite/disposable restore, exact receipt,
  archive/manifest/bundle, full release gate, DB audit 100, verifier 17/17,
  dan public/security smoke 3/3 lulus tanpa release exception. Authenticated
  Owner/Admin Cabang UAT, opening stock nyata, dan pilot tetap gate terpisah;
  `BUSINESS_READY=false`.

- Hardening release dua tahap S302-S303 exact source
  `40caa45a98ef9f3269368f10983572fb6c897659` pada PR #21 menambahkan
  preflight read-only sebelum pekerjaan release mahal dan pemeriksaan ulang
  tepat sebelum upload pertama. Pointer backup terakhir, checksum restore
  receipt, dan candidate commit harus masih cocok pada kedua tahap; drift
  berhenti sebelum evidence/packaging atau sebelum transfer artefak. Output
  hanya marker allowlisted dan `ops/deploy-sagabook` tetap mengulang gate
  otoritatif pada VPS. Full/focused test, negative case, build,
  typecheck, formatting, design, dan dependency audit lulus. Status
  `CONFIRMED / PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED` melalui S308.

- Recovery hardening stok dan release S297-S301 aktif pada exact source
  `1a69dce2e3fec4aa9b0b0f84d3249256a788b848`, immutable release
  `20260827050516-1a69dce`, rollback `20260826201936-2b22b83`:
  `CONFIRMED / PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`. Scope mencakup capacity preflight dua tahap,
  isolasi snapshot cabang, stale lock, draft-preserving conflict recovery,
  dan receipt delapan-field. Backup terenkripsi terbaru, offsite round-trip,
  disposable restore, DB audit 100, serta verifier independen 17/17 lulus.
  Authenticated Owner/Admin Cabang UAT, opening stock nyata, dan pilot tetap
  gate terpisah; `BUSINESS_READY=false`.

- Recovery dialog mutasi stok basi S300 exact source
  `d4dbae8e851c26a03c677cfee188f15fac630991` memperbarui PR #19. Dialog
  opening/restock/correction/review/reversal kini merekonsiliasi snapshot
  authoritative setelah mutation gagal, mempertahankan draft operator, dan
  menghitung ulang saldo proyeksi memakai `lockVersion` terbaru. Retry memakai
  idempotency key yang sama. Action yang hilang atau berubah status terkunci
  fail-closed dengan recovery eksplisit. Browser mobile/tablet/desktop 18/18,
  focused PHP 10/10, TypeScript/build/design/dependency/diff gate lulus.
  Status `CONFIRMED / PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED` melalui release `20260827050516-1a69dce`.

- Recovery snapshot stok basi S299 exact source
  `a235261f446ebbdbd066fbafabd04e17cbece07d` memperluas PR #19 dengan state
  stale eksplisit. Saldo lama tetap tersedia sebagai referensi saat refresh
  cabang aktif gagal, tetapi opening stock, restock, correction, approval,
  rejection, dan reversal dikunci sampai pembacaan authoritative berhasil.
  Waktu sinkronisasi terakhir dan live status membantu operator memahami
  provenance data. Browser desktop/mobile/tablet 15/15, focused PHP 10/10,
  TypeScript/build/design/dependency/diff gate lulus. Status `CONFIRMED /
  PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`.

- Hardening isolasi snapshot stok antarcabang S298 exact source
  `3c355f5ab279ec889369c2e87bbf7e30d89c0d60` mencegah saldo cabang sebelumnya
  tetap tampil ketika load cabang baru gagal dan mencegah respons request lama
  menimpa snapshot cabang aktif. Frontend mengikat snapshot serta urutan request
  ke cabang yang diminta dan menolak payload cabang yang tidak cocok. PR #19
  sudah push; focused PHP 10/10, browser desktop/mobile/tablet 12/12,
  TypeScript/build/design/dependency/diff gate lulus. Status `CONFIRMED /
  PUSHED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`.

- Hardening release S297 dari exact feature source
  `5a721c2d2da513caa3a133cf34e68be43016d32c`, terintegrasi melalui PR #18 ke
  exact main `7877afc0a8887829fa3cf26b53c431b8a5ec7f56`, menambahkan preflight kapasitas
  dua tahap pada disposable backup/restore. Minimum awal 4 GiB harus tersedia
  sebelum jaringan atau plaintext disentuh; setelah download, kebutuhan
  dihitung ulang dari ukuran backup terenkripsi dengan allowance pertumbuhan
  dan 1 GiB overhead. Receipt release wajib membawa status preflight yang
  lulus. Capacity-only mode membuktikan tidak ada jaringan, download,
  plaintext, atau MySQL. Status `CONFIRMED / MERGED / LOCAL_VALIDATED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; migration delta release terbaru
  nol.

- Administrasi stok consumable S13–S24 aktif pada exact source
  `2b22b835f7c72b96d569fd7c31e4aacdb56d4f49`, immutable release
  `20260826201936-2b22b83`, rollback `20260826192333-a916e1b`:
  `CONFIRMED / UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`.
  Halaman Pengaturan → Stok & Closing menyediakan branch selector, opening stock,
  restock, correction queue, approval/rejection, reversal append-only, dan
  histori. Admin Cabang menjadi maker; Owner/Manager berbeda menjadi checker.
  Optimistic lock menolak request basi, idempotency menjaga retry, saldo tidak
  dapat negatif, catatan menolak identifier customer, dan movement closing tetap
  tunduk pada lifecycle closing. Full PHP 1.174/1.174, focused release 25/25,
  Playwright mobile/desktop 4/4, build/typecheck, migration MySQL disposable,
  database audit 100, dependency audit nol, encrypted backup/restore, service,
  migration, dan public/security smoke lulus. Narrow Owner-approved exception
  hanya mencakup satu failed job WhatsApp existing. Verifier 17/17 membuktikan
  origin main, manifest, runtime, tabel/index/capability stok sinkron; opening stock nyata,
  authenticated UAT, dan pilot tetap gate terpisah.

- Closing Operasional Studio V1 feature commit
  `89e440138536eba7ad0e1042ffb4a031e07fd3e4` sudah merge melalui PR #14 dan
  masuk exact release source `69cb91370aacfdfe9c8c6db3799bd422f2079f0a`:
  `CONFIRMED / MERGED / PRODUCTION_DEPLOYED / FEATURE_OFF /
  NOT_PILOT_ACTIVATED`. Immutable release aktif
  `20260826164130-69cb913`; rollback `20260826104241-936499e`. Fitur
  memperluas closing
  existing dengan rule jumlah cetak dan packaging per paket/add-on, snapshot
  historis pada booking, stok kertas/packaging append-only, count fisik dan
  variance, empat note pengurang kertas, artifact teks/PNG privat, serta
  review/revision dan delivery audit. Target dibatasi satu grup per cabang dan
  direct delivery tetap optional/default-off; timeout ambigu masuk
  `needs_review`, bukan blind retry. Full PHP 1.162/1.162, focused 12/12,
  browser lifecycle, typecheck/build, migration, dependency, dan security gate
  lulus. Fresh encrypted backup/disposable restore, exact manifest, verifier
  independen, service/journal, nol migration pending, dan public/security smoke
  3/3 lulus. Core/direct-delivery flag tetap false; cabang opt-in, snapshot, dan
  delivery masih nol. Tidak ada group ID nyata, opening stock, pesan WhatsApp
  nyata, atau human UAT. Satu failed job existing dalam 24 jam diterima hanya
  dengan narrow release exception; `BUSINESS_READY=false`.

- Perluasan role override Manual Booking S291 exact source
  `194864cc821fd93d3b97c86f5919b54ba4809dad`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`.
  Staff lapangan kini memakai capability yang sama dengan owner, manager, dan
  admin cabang untuk membuat sesi manual di luar slot. Finance admin tetap
  tidak memiliki capability. Perubahan additive diterapkan pada database
  existing dan seeder/fallback permission, sedangkan reason, acknowledgement,
  extra-capacity confirmation, payment/provider hard block, website isolation,
  audit, serta badge/history S290 tetap utuh. Full/focused PHP, visual dua
  viewport, typecheck/build, dependency audit, migration rehearsal, encrypted
  backup/restore, database audit 100, exact verifier 17/17, service/journal,
  dan public/security smoke 3/3 lulus. Release aktif
  `20260824153350-194864c`; rollback `20260824141906-0dda935`.
  Authenticated staff UAT dan studio pilot tetap residual;
  `BUSINESS_READY=false`.

- Lifecycle jadwal Manual Booking exact source
  `c71ac5466e13f2a75903cc569bba0d9882933ea1`: `CONFIRMED /
  SOURCE_PUSHED / CI_PASSED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`. Booking direct-entry dan approved manual request
  dikunci sebagai sesi operasional permanen; status jadwal tidak lagi
  bergantung pada expiry pembayaran. Scheduler, payment-expiry service, dan
  lazy availability cleanup mengonversi hold manual legacy serta hanya
  mengakhiri provider session yang kedaluwarsa tanpa membatalkan booking.
  Booking manual `pending_payment` atau `pending_verification` dengan pembayaran
  `unpaid`/`pending` tetap terlihat di `Hari Ini`; bukti pembayaran tetap tidak
  mengubah status menjadi paid. Checkout web mempertahankan expiry dan release
  slot lama. PR #100/#101, dua putaran CI lengkap, MySQL 8.4, browser/visual,
  focused lifecycle 44/44 (322 assertion), dan web expiry regression 3/3 (13
  assertion) lulus. Release `20260902051946-c71ac54` aktif dengan rollback
  `20260902045540-e37520d`; backup terenkripsi, disposable restore, exact
  artifact, atomic switch, serta public smoke lulus tanpa exception. Satu
  record produksi terdampak dipulihkan secara atomik setelah bukti aktif dan
  ketiadaan konflik diverifikasi; kode booking dan data customer tidak masuk
  knowledge publik. Authenticated UAT/pilot tetap terpisah dan
  `BUSINESS_READY=false`.

- Override jadwal Manual Booking S290 exact source
  `0dda9350656d4454bfeed3744c35a3b7ff7673fa`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`.
  Dialog admin memiliki mode slot tersedia, jam bebas dengan availability
  ketat, dan override operasional. Mode override dibatasi owner, manager, serta
  admin cabang dan memerlukan alasan, acknowledgement, catatan untuk operational
  exception, serta konfirmasi kapasitas bila bertabrakan dengan booking/lock.
  Payment hold dan sesi provider aktif selalu memblokir; website booking tetap
  memakai kontrak availability standar. Record menyimpan mode, alasan,
  konflik, actor HMAC, role, timestamp, serta lock exemption yang terbatas;
  kalender, daftar, detail, laporan, dan activity menampilkan status override.
  Full/focused PHP, visual desktop/mobile, typecheck/build, security/dependency,
  migration fresh, encrypted backup/restore, database audit 100, manifest,
  exact verifier 17/17, service/journal, dan public/security smoke lulus.
  Release aktif `20260824141906-0dda935`; rollback
  `20260824094717-10462ca`; flag aktif global. Authenticated UAT dan studio
  pilot tetap residual; `BUSINESS_READY=false`.

- Bukti pembayaran OTS Manual Booking S289 exact source
  `10462ca913530e61834b144ef95c33bf115f59c3`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`.
  Booking Detail menyediakan capture kamera/scan dan pemilih file untuk JPG,
  PNG, WEBP, atau PDF maksimum 5 MB pada booking manual berpayment method QRIS
  onsite atau transfer manual. Panel detail dan Activity menampilkan bukti
  aktif, pengganti, waktu capture/upload, serta marker late evidence. Ledger
  append-only mempertahankan bukti yang diganti; storage dan viewer privat,
  tenant/cabang/capability terisolasi, nama file disanitasi, signature/MIME dan
  pixel cap divalidasi, serta gambar di-decode/re-encode untuk membuang metadata
  kamera. Upload tidak pernah menandai paid atau mengubah booking/closing;
  website/provider dan terminal state fail-closed. Full/focused/regression PHP,
  Node/browser, typecheck/build, security/dependency, encrypted backup/restore,
  migration, database audit 100, exact verifier 17/17, service/journal, dan
  public/security smoke lulus. Release aktif `20260824094717-10462ca` dengan
  rollback `20260824084125-49e4cef`; flag aktif global. Authenticated UAT dan
  studio pilot tetap residual; `BUSINESS_READY=false`.

- Sinkronisasi reschedule S287 exact source
  `50d9971c43405450f245464942765f85a2845f48`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`.
  Customer request mempertahankan jadwal lama sampai approval; admin approval
  memvalidasi slot, expiry, fee/payment dan memindahkan booking, lock/hold,
  task, audit, serta response secara atomik dan idempoten. Booking Detail dan
  Task Center menunjukkan riwayat, tujuan, biaya, status bayar, dan action,
  termasuk recovery untuk stale/retry/conflict/expiry/callback terlambat.
  Full PHP 1.137/1.137, browser desktop/mobile 10 lulus, typecheck/build,
  dependency audit nol, encrypted backup/restore serta MySQL migration rehearsal
  lulus. Release aktif `20260824092913-50d9971`; rollback
  `20260824084125-49e4cef`; database audit 100, 0 migration pending,
  service/journal dan public/security smoke lulus. Remote main telah maju ke
  descendant S289 sehingga verifier formal 16/17, namun exact release stabil
  dan ancestry valid. UAT operator/Owner serta studio pilot tetap residual dan
  `BUSINESS_READY=false`.

- Edit pembayaran Manual Booking S288 exact source
  `49e4cefae4bccf83446b17bdedba841c4c74765c`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`. Booking buatan staff/manual dapat mengubah metode
  cash, QRIS onsite, EDC, atau transfer manual dan status unpaid, pending, atau
  paid dari Booking Detail. Nilai booking tidak dapat diedit; website booking,
  provider-linked payment, terminal state, dan closing submitted/approved
  ditolak. Downgrade paid memerlukan role elevated dan sesi yang belum berjalan.
  Service mempertahankan tenant/cabang/capability, optimistic concurrency,
  idempotency, hashed reason audit, serta sinkronisasi status booking,
  slot/hold, task transfer, checkout add-on non-onsite, expected cash, dan
  report change feed secara atomik. Add-on onsite tetap terpisah. Full/focused
  PHP, Node, browser desktop/mobile, build, dependency audit, encrypted
  backup/restore, atomic activation, exact verifier 17/17, service/journal,
  migrasi, dan public/security smoke lulus. Release aktif
  `20260824084125-49e4cef`; rollback `20260824001354-9e4b44e`. Feature flag
  aktif untuk seluruh tenant. Authenticated Owner/operator UAT dan pilot nyata
  tetap residual; tidak ada mutation customer atau provider canary dan
  `BUSINESS_READY=false`.

- Fondasi operasional S286 exact source
  `9e4b44e5f6698b7284938fa1e4c948dd45c9e5d5`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`.
  Satu release menggabungkan Direct Manual Booking dan proteksi draft/jadwal,
  promo visual tanpa kewajiban voucher, edit Booking Detail yang dibatasi field
  aman, reschedule gratis/berbiaya, channel booking pada laporan/export, scope
  cabang ID-kanonik, pemisahan pembayaran onsite, serta hardening dashboard,
  laporan, dan closing. Backend mempertahankan permission, tenant/cabang,
  availability, concurrency, idempotency, audit, dan read-after-write; lima
  migration operasional sudah diterapkan dengan 0 pending. Full/focused PHP,
  Node, browser desktop/mobile, build, dependency audit, migration rehearsal,
  encrypted backup/restore, atomic activation, verifier 17/17, public smoke,
  dan Owner UAT read-only 12/12 route lulus. Release aktif
  `20260824001354-9e4b44e`; rollback `20260823203109-0af456c`. Operator UAT,
  provider canary nyata, dan dua studio pilot belum dilakukan;
  `BUSINESS_READY=false`.

- Proteksi draft dan default jadwal Manual Booking S284 exact source
  `f9b1af59726e524e9eee6fe895d19ff76fa94189`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / LOCAL_VALIDATED /
  IMPLEMENTED_NOT_DEPLOYED`. Manual Booking didaftarkan sebagai editor aktif
  agar polling dashboard dan pemeriksaan versi tidak mereset input selama
  dialog terbuka. Draft customer hanya berada di memory. Jadwal awal mengikuti
  timezone studio dan waktu pembukaan dialog, dibulatkan maju sesuai interval;
  availability mempertahankan pilihan yang valid atau memilih slot berikutnya
  tanpa mundur ke slot awal hari. Unit, browser desktop/mobile, zoom,
  keyboard/focus, forced-colors, reduced-motion, full/focused PHP, build,
  design, dan dependency audit lulus. Tidak ada migration dan production tidak
  berubah.

- Direct Manual Booking S283 exact source
  `d53c1a550d6b9b2dcf55758c3a30390574b5c689`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`.
  Dialog admin kini direct-first: customer, WhatsApp, jumlah orang, catatan,
  resource booking, jadwal, dan pembayaran dapat diisi terstruktur tanpa
  copy-paste form. Parser chat tetap opsional dan tidak mengirim atau menyimpan
  isi chat mentah. Frontend dan backend memvalidasi nomor, panjang field,
  kapasitas paket, sumber manual, serta bentuk resource; jumlah orang tersimpan
  dan terbaca kembali pada Booking Detail. Masking PII, capability,
  tenant/cabang, audit, idempotency, conflict/retry, dan read-after-write tetap
  fail-closed. Full PHP 1.108/1.108, focused final 10/10, 13 browser scenario,
  build, accessibility/viewport, design audit, database audit 100, migration
  rollback/reapply, dan dependency audit nol lulus. Production belum berubah.

- Hardening closing operasional S278 exact source
  `a53f21493c19a5b4374f47120348df9c04b41e63`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  DATA_INTEGRITY_VALIDATED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`.
  Deteksi overdue menggunakan timezone dan kalender cabang, membentuk task
  deterministik tanpa duplikasi, membuka kembali task bila closing kembali
  bermasalah, serta menyelesaikannya setelah closing beres. UI Owner/Staff,
  preflight, draft/retry, review, revision history, Task Center, export, API,
  database transaction, permission, audit, dan read-after-write telah diuji
  sebagai satu alur. Full regression 1.084/1.084 (12.581 assertion), focused
  closing 20/20 (174), database hardening 9/9 (46), browser closing dan Task
  Center, visual 26/26, build/typecheck, database audit 100, serta dependency
  audit nol lulus. Release `20260822202624-a53f214` aktif dengan rollback
  `20260822103441-7e28a8d`; source archive dan recovery bundle ber-SHA-256,
  encrypted backup/checksum/disposable restore, exact manifest, atomic
  activation, verifier 17/17, service/journal, migrasi 0 pending, serta
  public/security smoke 3/3 lulus tanpa exception. `BUSINESS_READY=false`
  sampai authenticated Owner/operator UAT serta dua studio pilot selesai.

- Closing operasional S276 exact source
  `7e28a8d6ddb2c114e4cf02aa35e329511cf2c452`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / DATA_INTEGRITY_VALIDATED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Workflow sekarang mencakup
  preflight ledger server, draft, submit, review approve/reject, koreksi,
  reopen, revision archive, resubmit, Task Center, audit, dan read-after-reload.
  Tenant/cabang/actor server-authoritative; capability, selisih wajib catatan,
  idempotency, optimistic lock stale-tab, dan task review/koreksi fail-closed.
  Gate backend, full regression, browser, accessibility, build, migration,
  dependency, backup/restore, database audit 100, service/journal, dan public
  smoke lulus. Release `20260822103441-7e28a8d` aktif dengan rollback
  `20260822064328-b033cdb`; authenticated Owner/operator UAT dan dua studio
  pilot tetap exit gate `BUSINESS_READY`.

- Perbaikan kontrol storefront `Cinematic Noir` exact source
  `b033cdb3bce72f65c055e3b00dad9e4c2c1a5216`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / LOCAL_VALIDATED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Filter paket tetap horizontal-scrollable tetapi
  tidak menampilkan scrollbar native. Navigasi foto memakai hit area 44x44
  piksel dengan disc visual 30x30 dan ikon 14 piksel, lengkap dengan
  aria-label, fokus keyboard, forced-colors, dan no-overflow. TypeScript,
  build, design 26/0, Cinematic 4/4, serta accessibility 3/3 lulus. Release
  `20260822064328-b033cdb` aktif dengan rollback
  `20260821215633-f6f850d`; encrypted backup/restore, source backup lokal+VPS,
  readiness 100/100, verifier 17/17, serta public/security 3/3 lulus tanpa
  exception. Data tenant, API, dan database tidak berubah;
  `BUSINESS_READY=false`.

- Perbaikan akurasi warna semantic dan lapisan nama cabang S274 implementation
  `5cf6d4bd3f09a63cc93f9d177092453bca793f76`, tercakup pada release source
  `77eda54273f3943da0f136245b90429a88a65978`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / LOCAL_VALIDATED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Warna Studio/Brand dan overlay cabang mengikuti
  computed token persis; renderer Cinematic menempatkan nama cabang di atas
  foto dengan scrim dan inspector layer deterministik. Browser 12/12, backend
  template 9/9 (229 assertion), full PHP 1.076/1.076 (12.507 assertion), build,
  TypeScript, npm/Composer audit, fresh encrypted backup/restore, verifier
  17/17, readiness 100/100, dan public/security 3/3 lulus. Release
  `20260822042930-77eda54` aktif dengan rollback
  `20260821215633-f6f850d`; tidak ada migration atau mutasi profile tenant dan
  `BUSINESS_READY=false`.

- Renderer halaman khusus `Cinematic Noir` exact source
  `f6f850df3796e653e5c7c69692ba06ced6befd63`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / LOCAL_VALIDATED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Implementasi membangun ulang sembilan halaman
  dengan HTML/CSS native dari pedoman visual, tidak mengimpor PNG ImageGen.
  State universal tetap utuh: loading/empty/error slot, konflik jadwal,
  voucher, payment failure, review correction, clipboard fallback, dan
  WhatsApp support. Layout aman pada 344/360/390/430/460 piksel, target sentuh
  minimum 44 piksel, safe area, reduced motion, forced colors, serta fokus
  keyboard eksplisit. Full PHP 1.076/1.076 (12.507 assertion), browser preset
  4/4, editor/publish/parity 8/8, accessibility/recovery 19 skenario, build,
  TypeScript, design audit, dan dependency audit nol lulus. Exact source aktif
  sebagai release `20260821215633-f6f850d` dengan rollback
  `20260821212120-1a7f5fb`; encrypted backup/checksum/disposable restore,
  source backup lokal+VPS, readiness 100/100, verifier 17/17, public smoke 3/3,
  dan security header 3/3 lulus tanpa exception. Published tenant profile tidak
  dimutasi; `BUSINESS_READY=false`.

- Template Booking text inspector S273 exact source
  `1a7f5fb80c422bf759c6092110d35c1606361cc3`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / LOCAL_VALIDATED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Empat semantic text color memisahkan heading
  halaman, nama studio, nama cabang pada overlay foto, dan nama cabang pada
  card/ringkasan. Nilai tersedia pada Global Brand serta override per halaman,
  masuk ke canonical hash, draft rehydrate, exact publish, dan public snapshot,
  dengan fallback snapshot legacy. Editor dan Preview Live memiliki inspector
  dua arah melalui hover/focus/pin, tanda seleksi, Escape, aria-live, target 44
  piksel, forced-colors, reduced-motion, dan no-overflow mobile/desktop.
  Boundary pesan preview dibatasi same-origin dan authority server yang cocok;
  raw query preview tanpa authority gagal tertutup. Full PHP 1.076/1.076
  (12.507 assertion), template matrix 12/12, accessibility/adaptive 21/21,
  Promotion Center ber-flag 4/4, build, formatter, dan dependency audit lulus.
  Tidak ada schema, pricing, payment, atau permission baru. Release immutable
  `20260821212120-1a7f5fb` aktif dengan rollback `20260821192026-64c1fc8`;
  encrypted backup/checksum/disposable restore, source backup lokal+VPS,
  verifier 17/17, public smoke 3/3, dan security header 3/3 lulus tanpa
  exception. Published customer profile tidak dimutasi; `BUSINESS_READY=false`.

- Preset booking `Cinematic Noir` production implementation source
  `fca0fe510f076243c739a03eff0f5f6f8d585aec`, tercakup pada release source
  `1a7f5fb80c422bf759c6092110d35c1606361cc3`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`. Arah visual
  dark editorial memakai photography-first layout, surface charcoal, satu
  aksen amber, heading Cormorant, body Nexa, radius 12 piksel, dan CTA solid
  tanpa gradient baru. Sembilan layout recipe tetap memakai workflow universal
  Lokasi, Paket, Waktu, Background, Add-on, Detail, Review, Pembayaran, dan
  Selesai; semuanya inherit Global Brand secara default. Wireframe 3x3 dan
  asset brief mendefinisikan ukuran 360/390/430/460, spacing, crop portrait/
  landscape, format WebP/AVIF, prompt, negative prompt, safe area, dan minimum
  touch target 44 piksel. Visual 3/3, accessibility enam preset 20/20, backend
  21/21 (378 assertion), TypeScript/build, XML, serta audit dependency lulus.
  Paket UI direction sembilan halaman dibangkitkan melalui built-in ImageGen
  pada branch referensi `4a40a1b180412c20090e81bfecdda766f6e78987`; manifest
  membatasi penggunaannya sebagai referensi HTML/CSS, bukan raster UI shipping.
  Release `20260821212120-1a7f5fb` aktif, tetapi preset baru berlaku untuk
  tenant hanya setelah dipilih, disimpan sebagai preview, lalu dipublish.
  Asset fotografi final tetap belum dibuat.

- Normalisasi orientasi foto cabang exact source
  `7afdf345cf32427d390c2d636ef1107833136ae8`: `CONFIRMED / PUSHED /
  QA_VALIDATED / SECURITY_VALIDATED / LOCAL_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`. Pipeline upload mengubah orientasi JPEG kamera
  menjadi piksel canonical sebelum resize dan membuang metadata, lalu memakai
  byte tersimpan untuk checksum serta kuota. Regresi sintetis membuktikan dua
  arah rotasi, preservasi PNG/WebP, upload sampai admin/public read, tenant dan
  permission-negative, serta response asset. PHP 270/270 (2.017 assertion),
  browser 2/2 mobile/desktop, build 5.132 modul, design audit 26/0, dan audit
  dependency nol lulus. Tidak ada migration atau perubahan workflow universal.
  Release `20260821163643-7afdf34` aktif dengan rollback
  `20260821124922-9bc208a`; backup terenkripsi exact commit, restore disposable,
  source backup lokal+VPS, verifier 17/17, public smoke 3/3, dan security header
  3/3 lulus. Foto lama yang sudah tersimpan miring tidak dimutasi otomatis.

- Template Booking semantic component colors exact release source
  `9bc208af60b9a9abc08c64ad463313d734cca734`, feature implementation
  `c8fd2103f7274bdb3d5d0d2a4748ca547f0f418b`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`. Tujuh token semantic Global/Custom mengatur heading,
  card/card text, primary button text, secondary button/text, dan border.
  Plain title transparan tanpa kotak; card, input, filter, payment method, CTA,
  dan secondary action memakai token aktif. Validator, canonical hash,
  rehydrate, exact publish, dan public snapshot mempertahankan seluruh token.
  Fallback legacy/manual `Minimal` juga mengikuti kontrak ini. Full PHP
  1.064/1.064 (12.336), focused 24/24 (916), visual final 23 pass/3
  intentional skip, build/audit, encrypted backup/restore, activation atomik,
  verifier 17/17, smoke/security 3/3, readiness 100/100, dan Chrome production
  sembilan halaman lulus. Registry `1.15.1`; release aktif
  `20260821124922-9bc208a`, rollback `20260821122634-c8fd210`;
  `BUSINESS_READY=false`.

- Template Booking token-parity hotfix exact release source
  `9fa050286ecacac6e04d154b36f899476bcab035`, feature implementation
  `0617dba3c5c8e73045c24f0db84b4ca6fb65c0f3`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`. Root, mobile canvas, header, card, input, primary,
  accent, foreground, dan muted renderer pada lima preset kini memakai token
  semantic aktif. Alias Elegant, Retro, dan Streetwear dipetakan ke token
  Global/Custom; gradient dekoratif tetap ada dengan pigment token-driven.
  Color-only Custom tidak lagi mengubah component variant atau radius preset,
  dan UI menyediakan `Ikuti preset`. S271 membuktikan lima preset, seluruh
  halaman inherited, enam token, isolasi Custom, save revision/hash/token,
  iframe ACK, family-solid, radius card 20px, dan CTA 16px. Full backend
  1.063/1.063 (12.282), visual matrix 9/9, build/type-check, dependency audit,
  backup/restore, activation atomik, verifier 17/17, public/security smoke 3/3,
  dan readiness 100/100 lulus. Registry `1.14.1`; release aktif
  `20260821112729-9fa0502`, rollback `20260821110414-0617dba`. Authenticated
  Chrome Owner UAT membuktikan background tersimpan `#ff0000`, preview revision
  3 siap, root/shell merah, dan surface terpisah tanpa menekan Publish;
  `BUSINESS_READY=false`.

- Template Booking editor v2 exact source
  `57635d4a6d29218797e1406385fed64d09abf2a0`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`. Snapshot kanonik menyatukan booking brand, enam warna,
  dua font, copy sembilan step, override/inheritance per halaman, button style,
  card radius, asset font tenant-owned, dan preset. Save memakai optimistic
  revision serta content hash; stale save/publish ditolak, publish tidak lagi
  menerima snapshot arbitrer client, dan preview memakai token server terbatas
  yang terikat tenant/user/revisi/hash. Preview hanya memberi ACK dari authority
  yang diinject setelah server merender draft exact. Draft rehydrate setelah
  reload; published profile bersifat hash-addressed dan scope global/cabang
  dikunci exact. Layout editor lebih ramping, preview sticky memakai kanvas
  proporsional 390/430/460 tanpa squeeze. Full backend 1.063/1.063 (12.265),
  browser gate 8/8, public accessibility 27/27, build/type-check/formatter,
  audit dependency, backup/restore, atomic activation, dan verifier 17/17
  lulus. Release aktif `20260821091334-57635d4`, rollback langsung
  `20260821073107-161ba76`. Authenticated Owner/operator UAT masih residual;
  `BUSINESS_READY=false`.

- Global Brand preview-save S269 exact release source
  `161ba76b8caa620741b76fe8d8d8bad18ec2841e`: `CONFIRMED / PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`. Owner mengedit nama studio, enam token warna, dan
  dua font di tab Global Brand, lalu memakai tombol kontekstual `Simpan untuk
  Preview`. Save menggunakan boundary draft tenant existing dan respons server
  menjadi sumber editor, local preview scoped, serta iframe Preview Live.
  Perubahan belum terlihat customer sebelum `Publish`; aksi Publish dinonaktifkan
  ketika draft form belum disimpan ke preview. Build, 12 feature test/160
  assertion, browser draft/publish recovery, brand iframe, adaptive layout,
  serta 18 accessibility test mobile/desktop lulus. Full backend 1.055/1.055
  (12.058 assertion), registry `1.13.0`, build, dependency audit, backup
  terenkripsi/offsite, restore disposable tiga database, atomic activation,
  verifier 17/17, public smoke 3/3, dan security header 3/3 lulus. API, schema,
  role/capability, pricing, dan payment tidak berubah.

- SagaTech V25 sales surface: `CONFIRMED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED` pada `https://sagatech.site/saga-product/`, production
  `dpl_5S2BWzukN4Fat1xdpPVsx9kvFbFF`, runtime source
  `6cfab80a9a06b50ec72e139b46ad5e4b3171f87a`. Hub hanya memilih produk;
  halaman SagaBook berurutan PDF interaktif, video inline, lalu CTA trial.
  Layout tetap mobile shell maksimum 430 px pada semua viewport. Tidak ada
  perubahan runtime SagaBook, pricing, billing, lifecycle, atau entitlement.

- SagaTech V24 sales surface: `CONFIRMED / PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED` pada `https://sagatech.site/saga-product/`, production
  deployment `dpl_D1xLKDsFxrVxn3UC1BjP4ftz892x`, runtime source
  `124f55191b2288fc8f2365b83c5472199fa0a310`. Surface memuat UI aktual,
  video, viewer/PDF penawaran, trial 14 hari tanpa auto-charge, dan early
  adopter 1 bulan berlangganan menjadi total 2 bulan aktif. Ini sales promise
  assisted, bukan perubahan runtime SagaBook; lifecycle DEC-029 tetap berlaku
  sampai ada release entitlement terpisah.

- Updated: 21 Agustus 2026 23:45 WIB
- Delivery: `PRODUCTION_DEPLOYED`
- Activation: `PRODUCTION_ACTIVATED`; current release
  `20260821163643-7afdf34`, exact release source
  `7afdf345cf32427d390c2d636ef1107833136ae8`, rollback langsung
  `20260821124922-9bc208a`, dan verifier independen 17/17 termasuk HTTP 3/3
  serta security profile 3/3
- Business readiness: `NEEDS CONFIRMATION`
- Host-storage recovery S267 exact
  `ad1285cf9d02fb700e2b952ba736698580e9e2a5`: `CONFIRMED / PUSHED /
  LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`. Runbook operator menetapkan
  freeze sebelum pemeriksaan, inventaris read-only, perlindungan backup/data/
  provenance, cleanup target eksplisit bertahap, floor existing 2 GiB, dan
  rerun backup/restore dari awal setelah kegagalan kapasitas. Contract 10/10
  serta scan destructive-command lulus. Blocker kapasitas ditutup untuk S269
  melalui cleanup exact duplikat transport yang sudah memiliki salinan
  persisten checksum-valid; tooling S267 tetap belum dideploy.
- Release tooling S266 exact `253c4e0b497a07ead472643b827d405538343ed7`:
  `CONFIRMED / PUSHED / QA_VALIDATED / SECURITY_VALIDATED / LOCAL_VALIDATED /
  IMPLEMENTED_NOT_DEPLOYED`. Setelah preflight awal, bundler memvalidasi ulang
  reparse-point dan volume root pada direktori output, staging, dan parent
  sumber segera sebelum mutasi/copy serta setelah copy. Drift yang sudah hadir
  pada setiap guard gagal tertutup. Focused release contract 16/16 (240), full
  backend 1.055/1.055 (12.050), build 5.132, parser PowerShell, Pint, npm audit,
  dan Composer audit lulus. Tidak ada perubahan UI, API, schema, data, tenant,
  payment atau provider. Tooling S266 belum dideploy; production saat ini S269.
- Combined service-fee UI S265 feature source
  `63b17f9a6af5437e663db265a3f1f2c6305a4ce5` dan exact release source
  `5a4e24fa67d28ab0e15c7d8110d7742f26d875a0`: `CONFIRMED / PUSHED /
  OWNER_UAT_APPROVED / UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Ringkasan customer
  menggabungkan service fee SagaDev dan provider menjadi satu `Biaya layanan`
  berdasarkan selisih customer payable dengan booking amount; total QRIS tetap
  eksplisit. Nama SagaDev, persentase, nama provider, status fee provider, dan
  paragraf penjelasan tidak dirender. Data split internal tidak diubah sehingga
  settlement dan audit tetap authoritative. Focused backend 19/19 (173),
  browser known/unknown provider mobile-desktop 4/4, build 5.132, design 26/0,
  screenshot, serta no-overflow lulus. Registry `1.12.2`; backup terenkripsi
  `20260820T102608Z`, offsite round-trip, dan restore disposable tiga database
  lulus. Founder menyetujui exception sempit hanya untuk satu failed job Fonnte;
  contract menolak exception bila ada check lain gagal atau jumlahnya berubah.
  Atomic activation dan verifier 17/17 lulus. Fonnte masih disconnected dan
  satu notifikasi verifikasi pembayaran tetap gagal tanpa blind retry/delete;
  readiness 80/100 dan `BUSINESS_READY=false`. Production aktif S265.
- Upload UI S264 feature source
  `a6d585eb5627071f3a62c3bef342284598adb751` dan exact release source
  `6d89fc14649f48886f38d39f66580a36e2784552`: `CONFIRMED / PUSHED /
  OWNER_UAT_APPROVED / UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Upload Foto Paket
  diringkas dari label ganda, empat kartu status, empty panel, dan tiga kolom
  panduan menjadi satu header, count singkat, satu current-state panel,
  dropzone, grid hasil, serta dua microcopy bantuan. Empty state menyebut foto
  pertama sebagai cover; input file tetap keyboard-focusable, status memakai
  live region, error tetap dekat tindakan, dan batas 10 file tidak berubah.
  Build 5.132 modul, design 26/0, browser Paket, tiga shared surface, dan E2E
  upload-persist lulus. Registry `1.12.1`; full release gate, dependency audit,
  encrypted backup `20260820T084630Z`, offsite round-trip, restore disposable,
  atomic activation, verifier 17/17, smoke 3/3, dan security profile 3/3 lulus.
  Tidak ada perubahan API, schema, tenant scope, permission, atau storage.
- Package ordering S263 feature source
  `26a34eca77d63dfb3eea35678a7b63caed4ebce8` dan exact release source
  `7ac5efd371b83162566120c7c832cb2c25943c71`: `CONFIRMED / PUSHED /
  OWNER_UAT_APPROVED / UIUX_VALIDATED / QA_VALIDATED / SECURITY_VALIDATED /
  PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Menu Paket menyediakan pengurutan per cabang
  dengan drag-and-drop dan kontrol naik/turun; satu urutan authoritative
  dipakai seluruh Template Booking. Kategori Solo, Couple, Grup, Family, dan
  Lainnya disimpan eksplisit. Draft tetap tidak publik, paket baru ditambahkan
  di akhir, dan save memakai transaksi, capability `manage_catalog`, scope
  tenant/cabang, serta stale-order 409. Full backend 1.055/1.055 (11.985
  assertion), focused final 42/42 (240), build 5.132 modul, design 26/0, visual
  mobile/desktop, dan E2E drag-save-reload lulus. Registry `1.12.0`; backup
  terenkripsi/disposable restore, migration rehearsal, atomic activation,
  verifier 17/17, public smoke 3/3, dan security profile 3/3 lulus.
- Navigation fix S262: klik ikon Pengaturan sekarang membuka Template Booking
  dan merender seluruh grup Pengaturan; Subscription & Billing tetap tersedia
  sebagai menu tersendiri. Full backend 1.051/1.051 (11.968 assertion), build
  5.132 modul, design audit 26/0, navigation lintas viewport, template dan UI
  contract 27/27, changelog 3/3, backup terenkripsi/disposable restore, atomic
  activation, dan verifier 17/17 lulus. `BUSINESS_READY=false` sampai
  authenticated Owner/operator UAT, dua studio pilot, dan provider canary
  nyata selesai.
- Dashboard production S261: shell SleekFlow-inspired memakai Plus Jakarta
  Sans, lima modul unik tanpa menu ganda, tombol minimize, preview sementara
  via hover/keyboard focus tanpa layout shift, dan tombol expand untuk pin
  terbuka. Full backend 1.051/1.051 (11.955 assertion), build 5.132 modul,
  design audit 26/0, focused responsive/toolbar, UI contract 26/26, backup
  terenkripsi/disposable restore, atomic activation, dan public verification
  lulus. Authenticated Owner/operator UAT, dua studio pilot, dan provider
  canary nyata tetap residual; `BUSINESS_READY=false`.
- Candidate dashboard S260 exact
  `54188003be44bb993add3a7daf2cf99e63fd1c45`: `PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / LOCAL_VALIDATED /
  IMPLEMENTED_NOT_DEPLOYED`; production tetap S244
- Candidate tooling S259 exact
  `e3b754f5bf2c6fe4e3c2bfd19bd920ddaf0cea2c`: `PUSHED / QA_VALIDATED /
  SECURITY_VALIDATED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; bundler
  release lokal menolak primary dan secondary local-letter yang berada pada
  disk fisik sama sebelum capacity check atau mutasi. Host validasi belum
  mempunyai dua disk fixed lokal yang memenuhi semua gate. Production tetap
  S244.
- Candidate tooling S258 exact
  `2b00e8c36cffd814d8e687202abb0bc0c1309bc6`: `PUSHED / QA_VALIDATED /
  SECURITY_VALIDATED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; bundler
  release lokal menolak path primary, secondary, dan staging yang melewati
  junction/reparse point sebelum capacity check atau mutasi. Production tetap
  S244.
- Candidate tooling S257 exact
  `622e2b76df0e2fb182e8bec4ccb50425877fce3f`: `PUSHED / QA_VALIDATED /
  SECURITY_VALIDATED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; bundler
  release lokal mewajibkan salinan primary dan secondary pada volume root
  berbeda sebelum mutasi. Ini independensi volume root, bukan disk fisik.
  Production tetap S244.
- Candidate tooling S256 exact
  `f43e011d9cc7d13270d5ead267fb57ba5453c260`: `PUSHED / QA_VALIDATED /
  SECURITY_VALIDATED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; preflight
  release menolak volume removable/unknown dan fixed filesystem selain
  NTFS/ReFS sebelum mutation, serta memeriksa health fixed Windows ketika
  probe tersedia. Production tetap S244.
- Candidate tooling S255 exact
  `74e082366afc544c69dc35e560c19c91424a63ff`: `PUSHED / QA_VALIDATED /
  SECURITY_VALIDATED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; bundler
  release lokal melakukan preflight ruang read-only dengan minimum 2 GiB per
  target sebelum mutasi, mengakumulasi target satu volume, dan gagal tertutup
  bila kapasitas kurang. Production tetap S244.
- Candidate dashboard S254 exact
  `02c4fff8a404fb9d9fcd57d657709ef442566f90`: `PUSHED /
  UIUX_VALIDATED / QA_VALIDATED / LOCAL_VALIDATED /
  IMPLEMENTED_NOT_DEPLOYED`; production tetap S244
- Availability empty-response recovery, manual-transfer initial-load recovery,
  dan Payment Monitor action recovery: `PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`
- Source kumulatif aktif: `ab9687c48b27840222001b461bfe33cf86d36ae1`,
  release `20260820064803-ab9687c`, rollback
  `20260820052220-62a7acb`. Exact source tersedia di remote `main`; archive, Git
  bundle, backup/restore, migrasi, atomic activation, smoke, service, journal,
  dan rollback terverifikasi.
- S73 provider-cleared payout pada source fitur
  `305baaaea324301e379d8594604e13f233a3976b` dan release source
  `7e617b7ba2ff280d137d4d4f263c60f5e7aa6f0a` pernah aktif sebagai release
  `20260818054003-7e617b7` dan sekarang menjadi rollback langsung S244.
  Collection yang berhasil tetap held sampai order terminal, maturity clearing,
  dan saldo tersedia konsisten. Snapshot hanya menyimpan fingerprint audit;
  batch mingguan tidak melakukan withdrawal atau transfer otomatis. Risiko
  refund setelah payout manual tetap ditangani reconciliation operator.
- Candidate S246 exact source `c6d6b39045a6df94071892b45678405a557f531f`
  mengunci request refund dan booking lalu menjalankan finance transaction,
  perubahan status, pelepasan slot, task/notifikasi, dan audit dalam satu
  transaksi database. Kegagalan final audit sintetis membuktikan seluruh write
  dan slot lock kembali ke before-state; double-submit tidak menduplikasi
  finance/audit dan tenant lain tidak dapat disentuh. Gate 39/39 (401
  assertion), database disposable 100/100, build, Pint, serta dependency audit
  lulus. Status `PUSHED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`;
  production, provider, schema, dan kebijakan carry-forward tidak berubah.
- Release S208 membuat manifest immutable sebagai satu sumber coverage untuk
  generator S207, validator S206, dan browser preflight S191. Tiga fixture
  booking dibuat future-relative sehingga regression tidak gagal palsu karena
  tanggal kalender. Focused 3/3, tooling 13/13, full backend 1.045/1.045
  (11.868 assertion), browser synthetic 4/4, build 5.116 modul, database
  disposable, npm/Composer/OSV, backup/restore, dan verifier 17/17 lulus.
  Tidak ada perubahan workflow runtime, API, schema, provider, subscription,
  atau data customer; authenticated UAT nyata dan pilot tetap residual.
- Tooling S207 source `a1e56bfc07df4a6c9105b3a61a8f2a2033535466`
  membuat template evidence UAT exact-provenance secara create-only. Dua role,
  seluruh surface, viewport 390x844/1440x900, dan check accessibility/security
  sudah disiapkan tetapi tetap `pending`/`null`; validator S206 menolaknya
  sampai UAT nyata lengkap. Focused 11/11, build 5.116 modul, npm audit nol,
  dan OSV memeriksa 114 paket Composer tanpa advisory. Tidak ada runtime,
  database, provider, atau production mutation; UAT nyata belum dilakukan.
- Tooling S206 source `8ce42d1af34627e84285261cdfca984906104356`
  menyediakan kontrak fail-closed untuk evidence authenticated UAT nyata.
  Owner/operator, surface, viewport, accessibility, zero-error/zero-mutation,
  exact source/release, PII/secret, dan residual gate divalidasi tanpa login
  atau akses production. Focused 6/6, full backend 1.045/1.045 (11.868), build
  5.116 modul, serta audit npm/Composer/OSV lulus. Actual UAT belum dilakukan.
- Tool operasi S201 pada source
  `948dea70c97b8e5d489e9cfb7bd5a5fe3e6acb61` sudah dipush dan tervalidasi
  lokal. Verifier PowerShell read-only membandingkan expected source/release/
  rollback dengan remote dan runtime, memeriksa manifest, service,
  maintenance, migration, journal, serta public smoke, lalu menghasilkan JSON
  public-safe. Verifikasi positif lulus 13/13 dan input commit salah gagal
  tertutup tanpa mutation; source ini belum dideploy dan tidak mengubah runtime
  S199.
- Hardening S202 source `2ad6cb6d830c48347a9578f73f4ce477c89cf385`
  menambahkan snapshot awal-akhir untuk remote main dan release/commit aktif.
  Verifier gagal tertutup bila pointer berubah selama pemeriksaan, tetap
  read-only, dan tidak mengubah runtime atau database. Positive production
  check lulus 16/16; expected commit salah menghasilkan status tidak deployed/
  activated tanpa mutation.
- Hardening S203 source `e67757fe15cdd388b3f59f9f21faeb17849b01e7`
  menambahkan profil security header public-safe dan memisahkan provenance
  deployment dari activation runtime. Exact runtime S199 stabil serta 3/3 URL
  merespons 200, tetapi hanya 1/3 profil header lulus karena header anti-MIME
  ganda pada dua halaman login. Output hanya berisi boolean/profile, tidak
  membawa nilai header mentah, dan `mutationPerformed=false`. Gap historis ini
  sudah ditutup release S205; verifier yang sama kini lulus 17/17.
- Candidate S204 source `2add43c0b7eaedf7db444ffe3a1330be9e80d813`
  menghapus kepemilikan ganda header anti-MIME pada source production:
  middleware tidak lagi menambah `nosniff` ketika edge ownership aktif, tetapi
  fallback tetap tersedia dan diuji untuk environment tanpa edge. Pemeriksaan
  Nginx read-only membuktikan domain app, platform, dan storefront SagaBook
  sudah memiliki edge header. Candidate lulus full regression, build, format,
  dan audit dependency; perubahan kini aktif melalui release S205.
- Candidate S205 source `50afa6e4a2096f0b111714121e9fa8042c219a8e`
  membawa packaging reproducibility ke lineage kandidat S204. Script menolak
  worktree kotor, commit selain HEAD, remote selain SagaBook, output relatif,
  output di dalam source, serta dua tujuan yang sama atau nested. Archive,
  Git bundle, metadata, dan manifest SHA-256 exact commit sudah dibuat pada
  dua lokasi terpisah dan checksum keduanya identik. Exact source kemudian
  dirilis melalui gate local-VPS; final verifier 17/17 mengonfirmasi source,
  release, rollback, service, journal, migration, HTTP, dan security header.
- Candidate S190 1b794e533788abf384af25e489a9b016669573fd
  menutup gap fresh draft -> preview untuk preset existing. UI kini memakai
  candidate settings yang benar-benar dikembalikan server setelah save, lalu
  menyimpan nilai itu ke preview tenant dan memuat ulang iframe. API/database
  membuktikan respons sama dengan profile draft per tenant; public tanpa preview
  tetap membaca published profile. Double activation satu request, recovery
  publish, permission/tenant-negative, multi-viewport, accessibility, full
  backend, build, dan audit dependency lulus. Schema, preset, workflow universal,
  credential, data customer, dan production tidak berubah.
- Candidate S189 `a8652ba5fd196f30930297064ea6625fd912a928`
  mengubah urutan reconciliation agar inquiry provider selesai sebelum expiry
  hold/session lokal. Status paid dari provider pada boundary expiry kini
  menang secara authoritative: session dan booking menjadi paid/confirmed,
  hold dikonversi, slot dipertahankan, dan collection tercatat satu kali.
  Replay tidak memanggil provider atau menambah event/collection. Acceptance,
  regresi payment/backend, enam recovery spec pada browser, build, database
  disposable 100/100, dan audit dependency lulus. UI, schema, credential,
  provider nyata, data customer, dan production tidak berubah; canary, UAT,
  pilot, serta deploy tetap gate terpisah.
- Candidate S188 `95a22d3bf27be9dca2e45fcbf6af5c01f40b6879`
  membuat reconciliation operator yang difilter tenant meneruskan scope yang
  sama ke expiry hold dan payment session. Booking, slot, settlement expiry,
  serta audit tenant lain tidak lagi dapat berubah dalam run tersebut;
  scheduler tanpa filter tetap kompatibel dan global. Acceptance lintas tenant,
  regresi command/payment/backend, enam visual recovery spec, build, database
  disposable 100/100, dan audit dependency lulus. Tidak ada perubahan UI,
  schema, provider, data customer, atau production; provider nyata, UAT, pilot,
  serta deploy tetap gate terpisah.
- Candidate S187 `94d2b59fe6c77cd74e9625a841f0798265d1eb73`
  memberi operator paket acceptance dan runbook untuk rehearsal reconciliation
  memakai database serta data sintetis. Gap provider-net dan legacy accounting
  terdeteksi read-only tanpa task, notifikasi, atau audit baru; tenant filter
  tidak bocor dan role `platform_support` tidak dapat membaca atau menjalankan
  reconciliation. Focused 8/8, regresi payment/backend 314/314, visual recovery,
  build, migration disposable, dan audit dependency lulus. Produk, API, schema,
  UI, provider, serta production tidak berubah; real provider inquiry,
  reconciliation, settlement, canary, UAT, pilot, dan deploy tetap terpisah.
- Candidate S186 `55f65940277b589165ec66f20b1a5a1d94953a26`
  mengunci satu closing per tenant/cabang/tanggal pada database dan backend.
  Retry identik mengembalikan row yang sudah ada tanpa audit kedua, sedangkan
  retry dengan actual cash berbeda mengembalikan konflik 409 serta row
  authoritative. Cabang di luar tenant ditolak. UI Owner, Staff, dan Report
  memakai lock sinkron, status loading, serta recovery copy; panel Closing yang
  sebelumnya tidak mempunyai tab kini dapat dinavigasi. Migration fresh,
  rollback, dan migrate ulang lulus; data production read-only tidak memiliki
  natural-key duplicate. Browser mobile/tablet/desktop, accessibility mode,
  focused backend, regresi report, build, dan audit dependency lulus.
  Production tetap S170; authenticated UAT, pilot, dan deploy terpisah.
- Candidate S185 `e1772b2b94bc9feae65ec2367b62ab00926b6622`
  mengganti tombol Filter inert pada Detail Transaksi dengan pencarian lokal,
  filter metode, reset, empty state, live region, dan pagination 10 baris.
  Ringkasan total tetap authoritative; rows tetap berasal dari response yang
  sudah capability dan tenant/cabang scoped. Tidak ada endpoint, schema, write,
  raw PII, atau audit payload baru. Keyboard Enter/Escape, target 44 px,
  forced-colors, reduced-motion, zoom/no-overflow, tiga viewport, full backend,
  database 100/100, build, dan audit dependency lulus. Production tetap S170;
  authenticated UAT, pilot, serta real provider/reconciliation tetap terpisah.
- Candidate S184 `f63713e1b8e7e9fa677fec7ed22fdb4c8573122f`
  mengaktifkan jalur export background existing sebagai satu primary action
  sesuai status. Kunci request stabil menjaga retry ambigu dan double-submit
  tetap satu row, satu job, dan satu audit; filter yang berbeda dengan kunci
  sama ditolak. UI membaca status authoritative sebelum download, menjaga
  pilihan cabang pada offline/permission denial, dan mengganti scope export
  ketika jenis/periode/cabang berubah. Format PDF palsu dihapus dari UI dan
  backend menolak format/rentang invalid tanpa write. Pesan job/audit
  public-safe, tiga viewport/accessibility, full backend, database 100/100,
  build, serta audit dependency lulus. Production tetap S170; tidak ada schema,
  deploy, credential/data customer, atau activation.
- Candidate S183 `12fd512ced523a41167b9b68cfad55eaa3b04e4e`
  menambahkan combined exit payment/status yang fail-fast atas backend,
  database, build, serta recovery browser. Exactly-once/replay/transisi,
  reconciliation concurrency, stale multi-tab, permission/tenant-negative,
  cancellation, QRIS/transfer, keyboard, screen reader, forced-colors,
  reduced-motion, dan no-overflow dibuktikan kumulatif. Pemisahan service
  notification publik menurunkan `BookingController` dari 931 menjadi 895 baris
  tanpa mengubah route, schema, atau workflow. Production tetap S170; deploy,
  provider canary, authenticated UAT, dan pilot tetap gate terpisah.
- Candidate S182 `67a64df3503cde2116666bdeb14cc70c19d61d15`
  menambahkan guard sinkron pada tombol draft/publish dan serialisasi publish
  per tenant. Retry konten published yang sama menjadi replay no-op untuk
  profil/audit, UI menjelaskan bahwa versi authoritative sudah aktif, dan
  respons gagal tetap menjaga draft. Public read-after-write, permission dan
  tenant-negative, tiga viewport, forced-colors, reduced-motion, target 44 px,
  serta lima preset existing lulus. Tidak ada schema, preset, workflow, data
  customer, atau runtime production yang berubah.
- Candidate S181 `34006a5a4a692778176834394ddee224e50193d9`
  membuat retry reminder aman terhadap double activation dan request replay.
  Write pertama tetap memakai transaction/row lock; replay state yang sama
  hanya mengembalikan hasil authoritative tanpa mutation atau audit kedua.
  Dashboard memisahkan status booking dari notifikasi, menyembunyikan kode
  internal, dan memberi fallback template manual ber-placeholder saat provider
  atau clipboard tidak siap. Outcome ambigu tidak dapat di-retry; role owner,
  recent-auth, tenant, dan audit public-safe tetap berlaku. Production tetap
  S170 dan tidak ada provider send/canary.
- Candidate S180 `d32d09b2267d1ccc867c70203737e112ea5fc1a1`
  menstandarkan dialog Manual Booking dengan scroll internal, header/footer
  stabil, target 44 px, dan proteksi draft. Create/read-after-write tetap
  memakai boundary booking existing; production tetap S170.
- Candidate S179 `7eac46e4681a48caa479bc02e859f7165257b192`
  menyatukan label, penyebab, expiry WIB, dan tindakan pembayaran pada detail
  customer, detail admin, serta Payment Monitor. Status asing berhenti aman
  sebagai `Perlu dicek`; production tetap S170.
- Candidate S175 `27ea36a27a22de165758962be307ab4cdd0e125a`
  menutup gap double-submit di tahap Bayar. Dua klik cepat hanya memanggil
  write booking dan create-session masing-masing sekali; customer mendapat
  status proses yang terbaca screen reader dan CTA stabil pada forced-colors
  serta reduced-motion. Booking-status read-after-write memakai database
  disposable. Production belum berubah.
- Candidate S174 `73f0ec20c44ded9fb9f31c2bbb134107ad160265`
  menutup ambiguity saat write booking publik sudah tersimpan tetapi respons
  jaringan tidak sampai ke customer. Storefront mempertahankan state dan
  memakai request yang sama saat retry; backend menahan race dengan transaksi,
  unique tenant scope, serta HMAC tanpa menyimpan kunci mentah. Dua respons
  identik menunjuk satu booking, hold, audit, dan notifikasi. Production belum
  berubah.
- Candidate S173 `e70b2389a7488d7e9d30a399cb1863a8bd8fc4dc`
  membuat posisi customer konsisten dengan sembilan langkah workflow tanpa
  mengubah urutan, aksi lanjut/kembali, skip Background, API, atau database.
  Marker selesai/aktif/berikutnya/lewati tetap terbaca pada forced-colors dan
  oleh screen reader; canvas tetap maksimum 460 piksel pada mobile, tablet,
  dan desktop. Production belum berubah.
- Candidate S172 `e111f40187a970cf6dc36cf76da5e25cbeaac55d`
  menyelesaikan alur create/update Task Center dari UI ke database dan kembali
  ke UI. Detail task hanya menonjolkan satu aksi utama per status; stale write
  ditolak dengan data terbaru, retry idempoten, draft bertahan saat permission
  ditolak, dan cabang yang tidak didelegasikan tetap tidak dapat dimutasi.
  Production belum berubah.
- Candidate S171 `33aa5261d23656fd452826f82cfef4eda377eca4`
  menutup gap privasi admin: nomor customer dimasking pada payload dashboard
  dan hanya dibuka melalui aksi berizin, tenant/cabang-scoped, no-store, serta
  audit tanpa nomor lengkap atau empat digit terakhir. Production belum
  berubah.
- Repository source `main`, manifest production, dan embedded release commit
  menunjuk exact SHA S170 yang sama.
- S170 mempromosikan S168 dan S169: deploy production hanya melalui dispatch
  manual dengan backup/restore evidence wajib, dan dialog tambah/edit
  Background Admin sekarang terpusat, lebar, scroll-internal, serta aman pada
  viewport mobile sampai desktop tanpa mengubah API atau schema.
- Quality Gate `31321196676`, fresh encrypted backup/restore, workflow deploy
  `31321655190`, DB audit 100, service/journal, rollback, dan public smoke
  lulus. Tidak ada provider canary atau aktivasi subscription.
- S131-S156 aktif kumulatif. Gate fresh backend 993/993, browser auth,
  tenant/cabang, Add-on, Resource, storefront/slot, race 5/5, build/design,
  dependency audit, backup/restore exact-SHA, manifest, DB audit 100, service,
  dan public smoke lulus.
- Browser production 390x844 dan 1440x900 mempertahankan satu canvas mobile
  390/460 piksel terpusat, tanpa overflow, serta satu watermark non-fixed.
- Code `PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`; `BUSINESS_READY` masih
  `NEEDS CONFIRMATION` karena dua tenant belum lolos setup pilot. Aktivasi
  subscription tidak diubah.
- Label candidate pada histori menunjukkan status saat bukti dibuat. Source
  S98-S156 yang menjadi ancestor release aktif sudah production kumulatif;
  grounding intent-switch/reset greeting Support Hub aktif, tetapi promosi
  corpus/index/model AI yang lebih luas tetap terpisah; S94/S108 yang
  memperlebar storefront tetap deprecated dan tidak aktif.

- Support Hub production sekarang memprioritaskan intent eksplisit baru,
  mereset konteks saat greeting, tidak menganggap kata `caranya` sebagai
  follow-up mandiri, dan menolak citation yang tidak mendukung intent. Gate
  release mencakup 996/996 backend, 47/47 focused support, build, audit
  dependency, backup/restore, public smoke, service health, dan rollback.
  Model, prompt, provider, dan KB tidak diubah oleh release ini.

### Candidate S175-S171, release S170, dan histori terkait
- S175 `27ea36a2` membuktikan repeated activation pada Bayar tidak melewati
  guard mutation. Gate Playwright 4/4, backend 12/12 (162 assertion), race
  5/5, build/design, dan audit dependency lulus.
- S174 `73f0ec20` memberi recovery aktual ketika respons submit booking hilang:
  alert mempertahankan pilihan dan aksi keyboard 44 px mengulang request yang
  sama. Backend me-replay hasil authoritative, menolak payload berbeda, dan
  menjaga tenant isolation serta side effect exactly-once. Gate 12/12 (162
  assertion), race multi-proses 5/5, Playwright recovery/regresi 3/3 pada
  390x844, 768x1024, 1440x900, build/design 26/0, dan audit dependency lulus.
  Status `SECURITY_VALIDATED / DATA_INTEGRITY_VALIDATED / UIUX_VALIDATED /
  LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; production tetap S170.
- S173 `e70b2389` mengganti indikator lima label yang menggabungkan tiga
  langkah menjadi perjalanan sembilan langkah kanonik. Header memakai bentuk
  ringkas `Langkah X/9`, progressbar menyatakan nilai serta nama langkah, dan
  daftar semantik membedakan state tanpa warna saja. Focused 5/5, regresi
  visual seluruh layar dan template accessibility pada 390x844, 768x1024,
  1440x900, build/typecheck/design 26/0, backend 12/12 (136 assertion), serta
  npm/Composer audit lulus. Status `SECURITY_VALIDATED / UIUX_VALIDATED /
  LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; production tetap S170.
- S171 `33aa5261` mengubah Dashboard, Booking list, dan Booking Detail menjadi
  secure-by-default untuk nomor WhatsApp customer. Tampilkan, Salin, dan CTA
  WhatsApp memakai endpoint akses eksplisit; respons tidak dicache, reveal
  hanya hidup sementara di browser, dan pergantian booking mereset masking.
  Owner/operator tetap dibatasi capability, tenant, dan cabang. Activity log
  hanya mencatat tindakan dan role. Backend/contract/tenant/role 15/15 dengan
  233 assertion, Playwright 6/6 pada 390x844, 768x1024, dan 1440x900,
  keyboard/focus, target 44 px, forced-colors, reduced-motion, no-overflow,
  build, typecheck, design audit 26/0, Pint, serta audit dependency lulus.
  Status `SECURITY_VALIDATED / UIUX_VALIDATED / LOCAL_VALIDATED /
  IMPLEMENTED_NOT_DEPLOYED`; production tetap S170 dan belum `BUSINESS_READY`.
- S170 `f69170a7` mempertahankan tiga parent provenance S166, S168, dan S169.
  Release `20260809153848-f69170a` aktif dengan rollback langsung
  `20260809083131-5c76735`. Status `PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`; authenticated Owner UAT dan dua gap pilot tetap
  menahan `BUSINESS_READY`.
- S169 `28fccc91` mengganti drawer kanan editor Background Admin dengan dialog
  terpusat yang dipakai bersama oleh aksi tambah dan edit. Dialog mempertahankan
  draft protection dan seluruh mutation existing, membatasi tinggi terhadap
  viewport, memakai scroll internal, serta menyediakan target tutup minimum
  44 piksel. Playwright membuktikan centered/no-overflow pada 390x844,
  768x1024, dan 1440x900; fokus/Escape mobile/desktop serta CRUD
  tambah-edit-persist-hapus juga lulus. Build, design audit 26/0, npm audit nol,
  dan Quality Gate `31319295683` hijau. Status `UIUX_VALIDATED /
  LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; tidak ada perubahan database
  production, API, auth, tenant, permission, provider, atau subscription.
- S168 `abda8f6a` menghapus trigger `workflow_run` dan fallback evidence dari
  variables sehingga Quality Gate tidak dapat memulai deploy production.
  Operator tetap harus memberi dua evidence wajib melalui dispatch manual;
  checkout dan validasi tetap terkunci pada exact SHA. Focused contract 14/14
  (118 assertion), build, dependency audit, MySQL 8.4, Laravel,
  visual/browser, dan booking smoke hijau. Status `LOCAL_VALIDATED /
  IMPLEMENTED_NOT_DEPLOYED`; database dan runtime production tidak berubah.
- S166 `5c767353` menambahkan observability fail-closed antara batas
  body reverse proxy dan guard webhook aplikasi. Inspector hanya mengeluarkan
  metadata public-safe, memilih batas efektif paling konservatif termasuk
  nested override, dan kontrak deploy menjalankan pembanding sebelum migration
  serta sesudah activation. Missing, invalid, unbounded, dan batas di bawah
  aplikasi ditolak. Full backend 1.014/1.014 (11.511 assertion), focused 5/5,
  DB audit disposable 100, browser Payment Monitor mobile/desktop, build/design,
  format/syntax/diff, npm/Composer/OSV, dan read-only live inspection hijau.
  Workflow `31303720382`, exact manifest, backup/restore, body-limit readiness,
  services, dan public smoke lulus. Status `PRODUCTION_DEPLOYED /
  PRODUCTION_ACTIVATED`; belum `BUSINESS_READY`.
- Candidate S165 `33c10710` menambah optimistic stale-version pada rekonsiliasi
  Payment Monitor di atas lock S164. Tab yang membawa versi lama mendapat 409
  sebelum provider/audit, memuat ulang state server, dan menampilkan status
  provider serta recovery screen-reader tanpa false success. Dua tab berurutan
  membuktikan satu provider check; permission-negative dan tenant-negative
  tetap fail-closed. Payment 49/49, full backend 1.010/1.010, DB audit 100 dan
  integrity ok, browser 16/16, build/design, format/diff, npm/Composer/OSV
  hijau. Status `LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; production tetap
  S161.
- Candidate S164 `ea023fff` menambah lock database tenant+payment-session pada
  rekonsiliasi admin. Request paralel untuk sesi sama sekarang mendapat 409
  public-safe sebelum provider dipanggil, tanpa perubahan booking, payment
  session, atau activity log; lock selalu dilepas setelah proses selesai.
  Full backend 1.008/1.008 (11.467 assertion), focused payment/security 80/80,
  DB audit disposable 100, Payment Monitor 10/10, cache compile, build/design,
  format/diff, npm/Composer/OSV hijau. Status `LOCAL_VALIDATED /
  IMPLEMENTED_NOT_DEPLOYED`; production tetap S161.
- Candidate S163 `fc898bf8` menambah batas ukuran fail-closed pada dua route
  webhook pembayaran. Header ukuran yang melampaui batas ditolak sebelum body
  dibaca oleh proses bisnis; ukuran body aktual tetap diverifikasi untuk
  menangkal deklarasi palsu. Response 413 public-safe membawa request ID dan
  rejection tidak menambah payment event atau audit database. Gate 116/116
  (777 assertion), DB audit disposable 100, cache compile, build/design,
  format/diff, npm/Composer/OSV hijau. Status `LOCAL_VALIDATED /
  IMPLEMENTED_NOT_DEPLOYED`; production tetap S161.
- Candidate S160 `71eb45ba` menutup state transition untuk callback provider
  yang hanya memberi reference transaksi fallback. Pending/expired dapat maju
  ke paid melalui ID transisi deterministik tenant-scoped; retry paid tidak
  menggandakan payment event, audit, settlement, atau accounting, sedangkan
  nominal/identitas kritis yang berubah ditolak 409. Tokopay signed, recovery
  expiry, dan booking-status read-after-write lulus. Payment 61/61, backend
  1.001/1.001, browser 10/10, build/design, format/diff, serta audit dependency
  hijau. Candidate ini `LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`;
  production tidak berubah.
- Candidate S159 `2b101b87` menutup replay conflict untuk callback dengan
  `event_id` eksplisit. Payload identik, termasuk urutan field berbeda dan
  signature retry baru, me-replay event pertama tanpa write/audit sukses ganda
  serta mengembalikan penanda idempoten. Payload bisnis berbeda dengan ID sama
  ditolak 409, dicatat sebagai rejection public-safe, dan status customer tetap
  memakai booking pertama yang sudah confirmed/paid. Focused 5/5, payment
  regression 50/50, full backend 999/999, browser Payment Monitor 10/10,
  build/design, format/diff, serta audit dependency lulus. Candidate ini
  `LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; production tidak berubah.
- Candidate combined exit S7-S8 `c8138517` menyatukan lineage production
  `c7f13487` dan retry booking manual dalam satu runner fail-fast. Konflik slot,
  expiry lintas tab, race dua proses, serta retry/read-after-write operator
  lulus bersama: focused 265/265, race 5/5, browser 6/6, full backend 998/998,
  Support Hub 4/4, build/design, dan dependency audit nol advisory. S7-S8
  `EXIT_GATE_ACCEPTED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`;
  production tidak berubah.
- Candidate manual-booking retry `fe329a0b` menambahkan kunci idempotensi
  tenant-scoped, replay response asli, penolakan payload conflict, optimistic
  calendar update, refresh recovery, dan double-submit guard. Backend 995/995,
  Playwright terfokus 2/2, UI mobile/desktop, build/design, serta audit
  dependency hijau. Candidate ini `LOCAL_VALIDATED /
  IMPLEMENTED_NOT_DEPLOYED`; production tetap `c7f13487`.
- Candidate S156 `04c9b641` membuktikan race slot melalui dua proses PHP
  independen yang berbagi database disposable. Hasil 5/5 selalu satu winner
  dan satu 409 `slot_conflict`; persistensi akhir tepat satu booking, hold,
  slot lock, dan audit, tanpa SQL atau kode booking pada response. Transaction
  retry serta fallback concurrency yang disanitasi local-validated dan belum
  production.
- Candidate S155 `f04e4a9c` menyinkronkan expiry payment hold pada tab QRIS dan
  transfer dari deadline backend. Request status sah mengakhiri booking/hold/
  sesi secara atomik, melepas slot, dan menampilkan recovery yang sama; token
  salah tidak memicu mutasi. Candidate ini local-validated dan belum production.
- Candidate S154 `1d9d774f` memulihkan konflik slot pada batas Bayar -> Jadwal:
  satu request mutation, 409 `slot_conflict` public-safe, availability refetch,
  pilihan slot stale dibersihkan, dan sessionStorage baru ditulis setelah API
  menerima booking. Candidate ini local-validated dan belum production.

## Overview produk

`CONFIRMED`: SaaS booking dan operating system self-photo studio untuk workflow
sebelum sesi.

## Masalah yang diselesaikan

Booking via chat, bentrok slot, status pembayaran yang tersebar, follow-up
manual, serta kurangnya audit dan reconciliation.

## Target pengguna

Owner studio, manager/admin/cashier/operator, customer booking, dan SagaDev
super admin.

## Persona pengguna

- Owner: membutuhkan occupancy, revenue visibility, policy, dan kontrol staff.
- Operator: membutuhkan calendar, task, check-in, dan recovery yang jelas.
- Customer: membutuhkan slot, checkout, status, dan perubahan booking.
- `NEEDS CONFIRMATION`: volume, ukuran studio, dan buyer persona prioritas.

## Value proposition

> SagaBook mengatur sebelum sesi.

Satu alur dari availability sampai session handoff, dengan tenant/permission
dan status pembayaran yang server-authoritative.

## Use case

Booking publik, reschedule/cancel/refund request, check-in, task/reminder,
reconciliation, reporting, tenant onboarding, dan subscription.

## Fitur utama

Storefront, availability/capacity, checkout/payment, Customer Booking Center,
calendar, Task Center, check-in, report, staff permission, audit, dan
Activation Center, serta Support & Recovery Center.

## Fitur MVP

`CONFIRMED`: booking, slot, payment status, customer secure link, request
workflow, calendar, check-in, operator task, serta limit paket pada
[PRODUCT](PRODUCT.md) termasuk core scope.

## Roadmap

1. `TODO`: Founding Studio Pilot minimal tiga studio.
2. `TODO`: booking/payment/notification acceptance end-to-end dengan provider.
3. `TODO`: observasi kualitas support dan recovery pada cohort studio nyata.
4. `NEEDS CONFIRMATION`: integrasi SagaView setelah kedua produk siap satuan.

## User journey

Discover studio → pilih paket/slot → checkout → konfirmasi → reminder →
check-in → session handoff → perubahan/refund bila perlu.

## User flow

Customer dan operator flow rinci berada di [PRODUCT](PRODUCT.md). Mutation uang
dan booking kritis harus request/permission/idempotency aware.

## Business model

Subscription SaaS bulanan per produk/tenant. Setup, transaction fee, dan add-on
belum dikunci.

## Pricing

`DEPRECATED` untuk penawaran dan perpanjangan baru. Tarif sebelum 1 Desember 2026: Basic Rp500.000, Growth Rp950.000, Pro Rp1.500.000 per bulan.
Basic mencakup 1 cabang/3 staff; Growth 3 cabang/10 staff; Pro maksimal 10
cabang/30 staff self-service; kebutuhan di atasnya menggunakan Custom.
Booking dipasarkan unlimited dengan fair-use.

`CONFIRMED` — kontrak ini aktif di production pada release
`20260731172605-39fb2d3`, source
`39fb2d3ff01c3b7368ed623fbf551b349fe4b56c`.

## Kompetitor

`NEEDS CONFIRMATION`: daftar kompetitor dan evidence perbandingan. Kategori
pembanding yang relevan: generic booking, appointment scheduling, studio
management, dan workflow berbasis chat/spreadsheet.

## Diferensiasi produk

`PROPOSAL`: tekankan alur studio end-to-end, tenant operations, customer
secure center, dan session handoff—bukan booking calendar generik.

## Brand positioning

Operating system sebelum sesi untuk self-photo studio Indonesia.

## Messaging

- “Booking, pembayaran, perubahan jadwal, dan operasional studio dalam satu
  alur.”
- “Customer melihat status; operator melihat next action.”
- Klaim outcome kuantitatif: `NEEDS CONFIRMATION`.

## FAQ

**Apakah SagaBook termasuk SagaView?** Tidak. Produk dijual satuan.
**Apakah trial otomatis menagih?** Tidak. Trial aktif 7 hari tidak auto-charge;
setelahnya tersedia grace read-only 7 hari sebelum suspend.
**Apakah provider pasti mengirim reminder?** Hanya bila delivery nyata
terverifikasi; fallback manual harus tetap terlihat.

## Technical overview

Candidate S162 source `e294fb4791f168772ab7c101443efbf45f9147a8`
menambah limiter webhook pembayaran berlapis dengan cache key ter-fingerprint.
Boundary agregat dan per-event mencegah request berlebih mencapai controller;
tes membuktikan response 429 tidak menambah payment event maupun audit. Gate
relevan/unit, database disposable, build, dan dependency security hijau. Status
`IMPLEMENTED_NOT_DEPLOYED`; production dan provider runtime tidak berubah.

Multi-tenant web application dengan storefront, admin, super-admin, background
jobs, billing, audit, dan immutable release process.

Kontrak storefront terbaru melalui `DEC-031` adalah mobile-only pada semua
viewport: canvas maksimum 460 piksel dan terpusat ketika dibuka dari desktop.
Storefront tidak memiliki rail, workspace dua kolom, canvas lebar, atau layout
landing page. Arah S94/S108 yang memperlebar storefront menjadi 1040/1280
piksel berstatus `DEPRECATED`; responsivitas desktop penuh hanya untuk
dashboard/admin SagaBook serta aplikasi/dashboard SagaView.

Editor Template Booking S122 pada source
`1b8c91fc182d1bd8e552cafa16785e5b90bbab01` aktif sebagai release
`20260806040004-1b8c91f` dengan rollback `20260805052322-20ff682`. Layout
mobile tidak lagi overflow, tab dan tombol aksi minimum 44 piksel, panel preset
dapat discroll, dan preview mobile berada sebagai kolom ketiga stabil pada
viewport >=1400 piksel. Storefront di dalam preview tetap maksimum 460 piksel.
Full backend 960/960, Playwright 42/42, booking E2E 1/1, build/design/audit,
backup/restore, DB audit 100, service, dan public smoke lulus. Tidak ada API,
database, migration, booking, payment, availability, entitlement, atau
subscription activation yang berubah. Screening integrasi berikutnya mengikuti
[Feature Coverage Ledger](FEATURE_COVERAGE_LEDGER.md) dan `DEC-041`.

Auth/session S123 pada source
`a9125228f8bda3d919a55b1a6ed154355e1bf9da` aktif sebagai release
`20260806043833-a912522` dengan rollback `20260806040004-1b8c91f`. Frontend
login memakai timeout 15 detik, cancellation, in-flight guard, password
clear/refocus, pesan network yang dapat dicoba ulang, dan `aria-busy`. Tombol
logout mobile kini memiliki nama aksesibel. Alur UI -> frontend -> API ->
auth/session service -> staff/activity log/session store -> response UI,
termasuk invalid credential, protected 401, capability 403, cross-tenant 403,
dan logout lulus dengan data demo public-safe. S123 tidak mengaktifkan
subscription dan tidak menonaktifkan website booking yang sudah aktif.

Candidate Sprint 2 terbaru pada source
`bf1766ae84c352cf3687383ca31947a3e619f575` mempertahankan idle expiry per tab
dan menambahkan kontrol `Keluarkan perangkat lain` bagi staff terautentikasi.
Password step-up, idempotency, transaksi dengan row lock, kenaikan
`staff.session_version`, current-context renewal, 401 `session_revoked`, dan
audit tersanitasi tervalidasi end-to-end. Current device tetap aktif, sedangkan
context lama dicabut. Full backend 969/969 (11.133), browser revocation
mobile/desktop 2/2, build, design audit, npm audit, Pint, dan diff-check lulus.
Combined browser gate menjalankan auth/session, rate-limit, idle-session, dan
revocation pada runtime disposable dengan cache/limit/timeout eksplisit; hasil
13 pass dan 1 intentional skip. Karena endpoint advisory Packagist timeout,
fallback fail-closed mengaudit 114 nama/versi public dari `composer.lock`
melalui OSV resmi untuk ekosistem Packagist; hasil nol advisory dan unit audit
3/3. Full backend 969/969, node 13/13, build, design, npm audit, Pint, diff, dan
cleanup juga lulus. Sprint 2 berstatus `LOCAL_VALIDATED /
EXIT_GATE_ACCEPTED / IMPLEMENTED_NOT_DEPLOYED`.

Candidate Sprint 3 tenant/cabang pada source
`82a6f376998d8eb5778c6ccaac117a21a1ab8efd` mencabut sesi stale saat owner
mengubah batas akses staff. `StaffAccountService` membandingkan role, status,
email, username, password, serta kumpulan cabang yang sudah dinormalisasi;
perubahan keamanan menaikkan `staff.session_version` tepat sekali di dalam
transaksi dan menyimpan audit public-safe. Request lama kemudian menerima 401
`session_revoked`; login ulang mengambil scope cabang aktual dari API. Browser
UI -> API -> service -> SQLite disposable -> response UI lulus 2/2 pada
390x844 dan 1440x900. Full backend 970/970, AI SagaBook 44/44, build, design,
Pint, npm audit, dan OSV Composer 114 paket/0 advisory lulus. Status irisan
`UIUX_VALIDATED / INTEGRATION_VALIDATED / LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`; production tetap pada release sebelumnya.

Candidate Sprint 3 berikutnya pada source
`70a6aad76f3f86589473986c0e9fa3b26c5022c2` menyinkronkan perubahan cabang
antar-tab tanpa membawa tenant, user, booking, atau data operasional dalam
sinyal invalidasi. Tab pengamat langsung mengambil ulang response API
terautentikasi; response yang lebih lama diabaikan, focus/visibility memulihkan
state, dan kegagalan offline menampilkan retry tanpa sukses palsu. Browser UI
owner -> mutation API -> backend/database disposable -> invalidasi -> refetch
API -> response UI lulus pada 390x844 dan 1440x900, termasuk race response,
offline/retry, keyboard/focus, target 44 piksel, forced-colors, reduced-motion,
satu watermark, dan tanpa overflow. Full backend 970/970 dengan 11.145
assertion, AI SagaBook 44/44, regresi cabang existing, build, design audit,
dependency audit, Pint dirty, dan diff-check lulus. Status irisan
`UIUX_VALIDATED / INTEGRATION_VALIDATED / LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`; production tetap pada release
`20260806152606-0894df0`. Residual tenant/cabang adalah delete
dependency/recovery dan filter cabang pada route lain.

Candidate Sprint 3 source `4606c5c594b29a4d3075617d01ffed5014d785d1`
menutup delete dependency/recovery pada `/admin/branches`. UI merender response
409 aktual sebagai daftar hitungan public-safe dan tautan pemulihan, menangani
offline/retry, mencegah double-submit sinkron, serta mengembalikan fokus ke aksi
aman. Backend mengunci record tenant di dalam transaksi sebelum memeriksa
dependensi; foreign-tenant/missing ID 404 tanpa leak/audit, staff 403, dan
penghapusan cabang bebas menghasilkan satu audit serta read-after-reload yang
konsisten. Browser 4/4 mobile/desktop, regresi CRUD 8/8, backend 20/20, typecheck,
build, dan npm audit lulus. Composer cache tidak menemukan advisory, tetapi
fresh OSV timeout dua kali; status `LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`.
Residual tenant/cabang kini filter cabang route lain dan audit OSV terbaru.

Candidate Sprint 3 terbaru source
`22013fc0acb12b9c235454048154ed1e1206f732` menyelaraskan `/admin/staff`
dengan selector cabang global. Sebelumnya owner dapat berada pada Cabang Dago
namun daftar masih memakai Semua Cabang; sekarang filter, reset, jumlah, dan
status konteks memakai satu state kanonik. Browser memakai response dashboard
aktual, revokasi delegasi tetap memaksa rehidrasi scope, dan staff/branch-admin
mutation negative tetap ditolak. Visual/context/revocation 10/10, hardening
6/6, backend 41/41, AI 44/44, build/typecheck/design, serta npm/Composer/OSV
nol advisory. Status `UIUX_VALIDATED / INTEGRATION_VALIDATED /
LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; residual berikutnya adalah
combined exit gate S3-S4 sebelum katalog S5-S6.

Combined exit gate S3-S4 diterima lokal pada source
`4ee167ecbc95892a113c9036faada5de85994bb8`. Runner mengisolasi tujuh profil
untuk branch write/retry, report context, staff revocation, live refetch,
delete recovery, staff context, dan shared hardening. Runner 7/7, harness 7/7,
full backend 973/973 dengan 11.171 assertion, AI 44/44, build/typecheck/design,
cleanup 0/0, serta npm/Composer/OSV nol advisory. Bukti viewport/zoom dan
failure/security berasal dari slice yang dijalankan ulang terhadap API aktual
dan database disposable. Status `LOCAL_VALIDATED / EXIT_GATE_ACCEPTED /
IMPLEMENTED_NOT_DEPLOYED`; production tetap `20260806152606-0894df0`, dan
vertical slice READY berikutnya berasal dari S5-S6 katalog.

Vertical slice pertama S5 ditutup lokal pada source
`0874c098440850d104868d891c2f61214cdba36b`. Konflik stale-write paket 409
tidak lagi membuat editor buntu: operator dapat memuat versi server dari
`GET /api/admin/getDashboardData`, baseline/draft diperbarui, lalu save
berikutnya berjalan satu kali melalui optimistic lock existing. Playwright,
permission/tenant-negative, full backend, build/design, dan audit dependency
hijau. Status `UIUX_VALIDATED / INTEGRATION_VALIDATED / LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`; production tetap `20260806152606-0894df0`.
Publish/deactivate paket, dependency integrity, background, dan exit gate S5
belum selesai.

Vertical slice S5 berikutnya ditutup lokal pada source
`4b71e3473d8713848158cfbed7a0923d4433bf46`. Sebelum perbaikan, paket aktif
dapat dijadikan Draft meski background aktif masih bergantung padanya dan klik
ganda dapat menghasilkan respons 200 lalu 409. Setelah perbaikan, controller
mengunci paket, pivot, dan background aktif secara transactional; satu respons
409 `package_deactivation_blocked` mempertahankan kedua entitas tetap aktif dan
tidak menulis audit sukses palsu. UI menyediakan state pending/error serta aksi
`Atur background`, dengan target 44 piksel dan tanpa layout-shift pada klik
ganda. Status `UIUX_VALIDATED / INTEGRATION_VALIDATED / LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`; production tetap `20260806152606-0894df0`. Delete
dependency/recovery paket, coverage background, dan exit gate S5 belum selesai.

Vertical slice S5 selanjutnya ditutup lokal pada source
`be02a4e7cc092096c0fdc686c41d4144e93329f0`. Penghapusan paket yang masih
dipakai booking atau terhubung ke background kini menghasilkan satu respons
409 `package_delete_blocked` dengan hitungan dependensi public-safe dan petunjuk
recovery. Controller mengunci paket di dalam transaksi, memeriksa tabel booking
serta pivot background, mempertahankan paket, dan tidak menulis audit sukses.
UI menampilkan `Paket belum dihapus`, daftar dependensi, dan aksi 44 piksel
`Atur background`; pending ref mencegah double-submit dan response API aktual
tetap menjadi sumber state. Focused/full backend, package serta CRUD/hardening
browser regression, AI SagaBook, build/typecheck/design, dependency audit, dan
cleanup lulus. Status `UIUX_VALIDATED / INTEGRATION_VALIDATED /
LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; production tetap
`20260806152606-0894df0`. Coverage Background dan exit gate S5 belum selesai;
S6 belum dimulai.

Vertical slice Background pertama S5 ditutup lokal pada source
`b9aeb7c9f2bf5205f3a740551530362447d5e9ed`. Delete Background yang masih
terhubung paket atau riwayat booking sekarang gagal aman dengan 409
`background_delete_blocked`, dua jenis hitungan dependensi public-safe, dan
petunjuk recovery ke menu Paket. Transaksi memakai tenant-scoped row lock;
record, pivot, dan riwayat tetap utuh serta audit sukses tidak dibuat pada
failure. UI merender response aktual, memberi target 44 piksel `Atur paket`,
label screen-reader, fokus keyboard, forced-colors/reduced-motion, retry, dan
double-submit guard. Full backend 974/974, browser focused/regression serta
CRUD/hardening, AI SagaBook, build/design, Pint/diff, dan audit dependency
lulus. Status `UIUX_VALIDATED / INTEGRATION_VALIDATED / LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`; production tetap `20260806152606-0894df0`.
Coverage Background dan exit gate S5 belum selesai; S6 belum dimulai.

Vertical slice Background berikutnya S5 ditutup lokal pada source
`c560119745959fe67f3234a6e278c926db595858`. Konflik edit lintas tab sekarang
ditolak 409 tanpa menimpa `lock_version`, nama, atau relasi paket versi server;
UI menyediakan `Muat data terbaru`, mengganti baseline dengan response API
aktual, serta mengulang GET recovery ketika jaringan gagal tanpa mengirim
mutation stale. Ref sinkron mencegah double-submit. State loading, success,
error, offline, retry, target 44 piksel, keyboard/focus,
forced-colors/reduced-motion, no-overflow, dan satu watermark lulus. Full backend
975/975, S141-S145 browser 13 pass/3 intentional skip, CRUD/hardening 16/16,
AI 44/44, build/typecheck/design, targeted Pint/diff/cleanup, dan audit
dependency lulus. Status `UIUX_VALIDATED / INTEGRATION_VALIDATED /
LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; production tetap
`20260806152606-0894df0`. Publish/deactivation integrity Background dan exit
gate S5 belum selesai; S6 belum dimulai. Health read-only hijau, tetapi
rollback/previous symlink wajib dipulihkan sebelum S21.

Vertical slice Background penutup S5 ditutup lokal pada source
`ce537667f314e80b8b94479f0defb9d60524f4f0`. Status numeric API `0/1` sekarang
dinormalisasi menjadi boolean aksesibel; switch dikunci segera, mutation failure
mempertahankan status terkonfirmasi server, dan success baru dirender setelah
response aktual. Recovery membedakan jaringan/retry, konflik 409 dengan
`Muat data terbaru`, serta validation 422 dengan `Atur background`. Feedback
saving ditunda 150 ms agar kartu tidak bergeser saat double-click; request awal
tetap tepat satu. Staff mutation 403 dan tenant-negative 404 tidak mengubah
record. Screenshot before/after 390x844 dan 1440x900, matriks desktop sampai
2560x1440, zoom 100-200 persen, forced-colors, reduced-motion, full backend
977/977, S141-S146 browser 17 pass/5 intentional skip, CRUD/hardening 16/16,
AI 44/44, build/typecheck/design, targeted Pint/diff, dan audit dependency
lulus. Status irisan `UIUX_VALIDATED / INTEGRATION_VALIDATED /
LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; combined S5
`EXIT_GATE_ACCEPTED / LOCAL_VALIDATED`. S6 add-on/resource menjadi READY
berikutnya. Production tetap `20260806152606-0894df0`; rollback/previous
symlink wajib dipulihkan sebelum S21.

Vertical slice pertama S6 ditutup lokal pada source
`0d962430177569eaa6e53b053eedacd6cee01ec7`. Konflik stale-write editor Add-on
sekarang menampilkan recovery `Muat data terbaru`; GET dashboard aktual
mengganti draft/baseline dengan versi server, sedangkan kegagalan jaringan
menampilkan `Coba muat lagi` dan tidak mengulang POST stale. Ref sinkron
mencegah save/reload ganda. Focused backend 3/3 (16), full backend 979/979
(11.227), S141-S147 browser 20 pass/6 intentional skip, CRUD/hardening 16/16,
AI 44/44 (3.440), build/typecheck/design 26/0, targeted Pint/diff, npm audit
nol, dan Composer audit nol advisory lulus. OSV eksternal tidak menghasilkan
bukti karena koneksi ke `api.osv.dev` timeout dua kali; ini dicatat sebagai gap
audit sebelum release. Status irisan `UIUX_VALIDATED / INTEGRATION_VALIDATED /
LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; S6 tetap `IN_PROGRESS` dan
production tetap `20260806152606-0894df0`.

Vertical slice kedua S6 ditutup lokal pada source
`2a3fe4c93955d1a588b663808c7c9464ded5ff01`. Delete Add-on yang masih
direferensikan `booking_addons` kini menghasilkan 409 `addon_delete_blocked`,
hitungan `Riwayat booking`, dan action hint ke daftar Booking. UI merender
response aktual, menjaga klik ganda menjadi satu request, menyediakan retry
aman serta link recovery 44 px, dan lulus keyboard/focus, forced-colors,
reduced-motion, viewport 390x844 sampai 2560x1440, serta zoom 100-200 persen.
Add-on, riwayat, dan audit tetap konsisten; Staff 403 dan tenant lain 404 tidak
membocorkan dependensi. Backend katalog 29/29 (159), browser 2/2, build,
diff/syntax, npm audit, dan OSV Composer nol advisory lulus. Composer Packagist
timeout dicatat sebagai error provider audit, bukan advisory. Status
`UIUX_VALIDATED / INTEGRATION_VALIDATED / LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`; S6 tetap `IN_PROGRESS`, production tetap
`20260806152606-0894df0`, dan combined Add-on exit/resource masih residual.

Combined exit Add-on diterima lokal pada source
`239b193c70f30676702da492ece287a3ff1e8c9a`. Runner repeatable menjalankan
empat profil terisolasi: create/edit/delete, stale recovery, delete dependency,
dan permission boundary. Semua profil lulus dengan response API aktual serta
SQLite disposable; backend katalog 29/29 (159), full backend 982/982 (11.245),
build, design audit 26/0, npm audit, Composer, dan OSV juga hijau. Dependency
transitif berisiko yang ditemukan saat gate ditutup sudah dinaikkan ke versi
aman sebelum verifikasi final. Perubahan S149 hanya test harness/provenance dan
tidak mengubah UI, sehingga bukti before/after tetap memakai visual S147/S148
pada 390x844 dan 1440x900 beserta matriks desktop/zoom yang telah diterima.
Komponen Add-on S6 berstatus `EXIT_GATE_ACCEPTED / UIUX_VALIDATED /
INTEGRATION_VALIDATED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; S6 secara
keseluruhan tetap `IN_PROGRESS` sampai resource selesai. Production tetap
`20260806152606-0894df0`.

Status/persistensi resource ditutup lokal pada source
`ff3b2babe419337c9e29b4bac8b7f9d531c97659`. Before: tabel mobile memotong
kolom status/action, tombol hanya 28 piksel, error mutation hanya toast, klik
ganda dapat mengirim dua request, dan backend menerima status arbitrer. After:
kartu mobile menjaga seluruh data/aksi dalam satu alur, target minimum 44
piksel serta label/focus aksesibel, response 503 memiliki retry inline, 409
memuat dashboard terbaru, 422 membuka editor, dan ref sinkron menjaga satu
mutation. Controller kini hanya menerima draft/published/unpublished/archived;
transaksi, tenant-scoped row lock, optimistic `lock_version`, read-after-write,
audit, Staff 403, dan tenant-negative lulus di SQLite disposable. Controller
32/32 (176), payload/role/error 19/19 (286), browser mobile+desktop 6/6,
extended desktop/zoom/a11y 4/4, build, npm/Composer audit, serta AI SagaBook
44/44 (3.440) hijau. Status `UIUX_VALIDATED / INTEGRATION_VALIDATED /
LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; production tetap
`20260806152606-0894df0`, sedangkan dependency/delete recovery, stale-write
resource, dan combined exit S6 masih residual.

Delete/dependency recovery resource ditutup lokal pada source
`ac11487f046c8acae328cba89975035b888d00de`. Backend sekarang menghitung
dependensi paket, booking, block time, dan resource tertaut dalam tenant yang
sama, lalu memberi 409 `resource_delete_blocked` dengan detail public-safe.
UI merender response aktual dan jalur recovery ke Paket, Booking, Kalender,
atau Resource; klik ganda satu request dan retry kedua tetap gagal aman tanpa
sukses palsu. Resource bebas tetap terhapus dan audit hanya dibuat pada sukses;
Staff 403 dan target tenant lain 404 tidak membocorkan dependensi. Focused
katalog 37/37 (214), kontrak/role/error 56/56 (500), full backend 990/990
(11.300), browser 9 pass/1 intentional skip, build/typecheck/design 26/0,
npm/Composer/OSV nol advisory, serta AI 44/44 (3.440) hijau. Status
`UIUX_VALIDATED / INTEGRATION_VALIDATED / LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`; production tetap `20260806152606-0894df0`,
sedangkan stale-write resource dan combined exit S6 masih residual.

Stale-write recovery resource ditutup lokal pada source
`872fb8d2f406f2c9ee0712992f1e25874b2259e0`. Before: backend sudah
menolak expected lock version lama, tetapi editor hanya merender error teknis.
After: 409 menjelaskan konflik dan memberi aksi `Muat data terbaru`; recovery
memakai GET aktual, menjaga draft pada offline/error, mengganti baseline hanya
setelah response sukses, serta memblok POST stale dan double-submit. Remote
capacity, buffer, mode, linked resource, dan lock version tidak tertimpa dan
tidak menghasilkan audit sukses palsu. Focused backend 1/1 (9),
kontrak/role/error 57/57 (509), full backend 991/991 (11.309), browser
regression 12 pass/2 intentional skip, build/typecheck/design 26/0,
npm/Composer/OSV nol advisory, serta AI 44/44 (3.440) hijau. Status
`UIUX_VALIDATED / INTEGRATION_VALIDATED / LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`; production tetap `20260806152606-0894df0` dan S6
hanya menunggu combined exit gate.

Combined exit S6 Resource ditutup lokal pada source
`57310ddd1958dc5fc9f585196b8757ffeb051c41`. Runner repeatable menjalankan
lima profil terisolasi: CRUD, status/retry/double-submit, stale recovery,
delete dependency recovery, dan Staff 403 spesifik Resource. Fresh runner 5/5,
focused backend 41/41 (344), full backend 991/991 (11.309), build/typecheck,
design 26/0, audit dependency, AI 44/44 (3.440), dan corpus 1.000/1.000 hijau.
Tidak ada mutasi UI/production. S6 `EXIT_GATE_ACCEPTED / UIUX_VALIDATED /
INTEGRATION_VALIDATED / LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`; S7-S8
availability/slot concurrency menjadi sprint berikutnya.

Tenant/cabang S124 pada source
`f6988cb945c5ca224015d7fecbc94e81c535fc60` aktif sebagai release
`20260806053037-f6988cb`; rollback `20260806043833-a912522`. Switch status
cabang memiliki in-flight guard sinkron, state pending/error/retry yang
aksesibel, target aksi 44 piksel, dan hanya mengubah UI setelah response API
aktual. Backend menolak ID tenant lain dengan 404 generik, menjaga optimistic
lock, menghasilkan audit `catalog_branch_saved`, serta menolak staff tanpa
capability. Full backend 962/962 dengan 11.038 assertion, focused browser,
viewport/zoom, storefront mobile-only S109 12/12, dependency audit nol,
backup/checksum/disposable restore, DB audit, service, manifest, dan public
smoke lulus. Subscription tidak diaktifkan dan website booking aktif tidak
dinonaktifkan.

Report branch context S125 pada source
`cb8ef55a33ad1399c9383d027343a412752fc9ff` aktif sebagai release
`20260806063717-cb8ef55`; rollback `20260806053037-f6988cb`. Selector
`/admin/reports` kini memfilter booking, transaksi, paket, total, analitik,
tabel, dan closing state menurut cabang. Add-on, expense, dan closing
menyertakan `branchId`, menolak konteks all-branch untuk write, menjaga
double-submit, dan merender response/refetch backend aktual. Focused browser 4
pass/2 intentional skip, backend 962/962 dengan 11.038 assertion, matriks
viewport/zoom, forced-colors/reduced-motion, storefront S109 12/12, build,
audit, backup/restore, service, dan public smoke 4/4 lulus. Payment Monitor,
pagination/export, stale multi-tab, dan reconciliation provider belum ditutup.

Candidate customer request terbaru adalah source kumulatif
`b2b638cece4e9b18720a5367c05dcda3bb86ecf6` pada
`codex/s118-sagabook-request-recovery`, berstatus `LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`. Disclosure eksklusif, focus restoration, target 44
piksel, dan density S117 dipertahankan. Error refund, perubahan, atau
pembatalan kini muncul di form yang bersangkutan dengan `role=alert`,
`aria-describedby`, copy retry, dan visual destructive yang tetap terbaca pada
forced-colors. Isian tidak hilang dan submit dapat dicoba lagi. Receipt sukses
memakai `role=status` dan tidak diubah menjadi error bila refresh status setelah
POST yang sudah diterima gagal.

Red recovery lokal 2/2 dan red success-receipt 1/1 ditutup; focused S118 lulus
6/6 pada profil mobile, tablet, dan desktop. Test merotasi 390x844, reflow
efektif 200 persen, 1280x720, 1440x900, 1512x982, dan 2560x1440; canvas
storefront tetap maksimum 460 piksel, terpusat, tanpa overflow, serta memakai
tepat satu watermark non-fixed. Backend 960/960 dengan 11.007 assertion, build,
design 26/0, npm/Composer audit nol, dan regresi S115 terisolasi 4/4 lulus.
Full Playwright melampaui 604 detik tanpa receipt final, sehingga full
acceptance belum hijau dan candidate tidak `STAGING_READY`. API, mutation,
policy, migration, payment, availability, permission, tenant isolation, preset,
invoice, receipt, foto, export, serta SagaView tidak berubah. Production tetap
`d70fc1e0` / `20260803194351-d70fc1e`, rollback
`20260803132556-cfb2af8`.

Flow sekunder Detail Booking dan Reschedule pada source
`5788d6bb5860353c03edac51b968ce05a5d936f7`, branch
`codex/s115-sagabook-secondary-watermark`, berstatus `LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`. Sebelumnya kedua route sudah mobile-only tetapi
tidak memiliki product signature dan target Kembali/Bantuan hanya sekitar 32
piksel. Kini masing-masing tetap memakai satu canvas maksimum 460 piksel,
memiliki tepat satu `Powered by SagaBook` non-fixed, target 44 piksel, dan
focus ring keyboard. Focused S115 2/2 lulus pada 390x844, reflow efektif 200
persen, Windows compact, desktop anchor, MacBook, Full HD, QHD, dan 4K;
backend 960/960 dengan 11.007 assertion, build, design 26/0, serta audit npm
dan Composer nol. Drift baseline visual Detail Payment ditutup oleh source
kumulatif `77a25c7c5ed7fe31d89b35ceee91b01859b9afca` pada
`codex/s116-sagabook-visual-baseline`: baseline mobile sekarang sesuai fixture
tanggal 2099 dan alamat demo deterministik. Red 1/1 menjadi green
mobile/desktop 2/2; full storefront efektif 133 pass/11 expected skip setelah
dua retry S115 desktop lulus. Candidate kini `LOCAL_VALIDATED / STAGING_READY /
IMPLEMENTED_NOT_DEPLOYED`. Production tetap `d70fc1e0` /
`20260803194351-d70fc1e`, rollback `20260803132556-cfb2af8`; receipt exact
S116, approval, workflow bisnis, dan SagaView tidak berubah.

Implementasi kumulatif source `1de6a935d8694e9c5231a429d4ff41d7d1bc3d9c`
pada `codex/s113-sagabook-mobile-payment` berstatus `LOCAL_VALIDATED /
STAGING_READY / IMPLEMENTED_NOT_DEPLOYED`. Baseline S109 tetap mengunci
storefront umum maksimum 460 piksel; S113 menutup route QRIS dan transfer yang
sebelumnya masih memakai container 5xl dan grid desktop dua kolom. Keduanya
sekarang satu alur mobile terpusat, kontrol Salin/Ganti/Hapus minimum 44 piksel,
dan tepat satu `Powered by SagaBook` non-fixed.

Red proof payment 2/2 berubah menjadi focused 2/2; visual payment 6/6,
regresi kontrak 20/20, dan acceptance storefront gabungan 129 pass/11 expected
skip lulus. Backend 960/960 dengan 11.007 assertion, build, design 26/0,
npm/Composer audit nol, no-overflow, keyboard focus, forced-colors,
reduced-motion, dan target 44 piksel lulus. Coverage payment exact meliputi
390x844, 1280x720, 1440x900, 1512x982, 2560x1440, dan reflow efektif 200
persen; coverage baseline S109 tetap sampai 3840x2160 pada lima preset existing.
API, migration, dependency, nominal, upload bukti, status pembayaran,
availability, permission, tenant isolation, invoice, receipt, dan SagaView
tidak berubah. Production tetap source `d70fc1e0`, release
`20260803194351-d70fc1e`, rollback `20260803132556-cfb2af8`; kandidat menunggu
receipt backup terenkripsi, checksum, disposable restore, migration preflight
exact S113, dan approval.

Recovery semantik form Detail storefront pada source kumulatif
`2b3e544bb334299d443f67d77a43ac5614214d04` berstatus
`LOCAL_VALIDATED / STAGING_READY / IMPLEMENTED_NOT_DEPLOYED`. Before: empat
label terlihat tetapi belum menjadi accessible name bagi input; helper/error
WhatsApp tidak ditautkan ke field. After: `id`/`htmlFor`, nama field, dan
autocomplete diterapkan; WhatsApp memiliki `aria-describedby` dan panel error
berikon dengan live status sopan. Red 1 pass/1 fail menjadi focused 2/2.
Perubahan `type=email` yang sempat menggeser custom caret tertangkap oleh full
matrix, dikoreksi tanpa mengurangi input mode/autocomplete, lalu targeted caret
1/1 dan final 124 test storefront terjadwal exit 0. Backend 960/960 dengan
11.007 assertion, build, design 26/0, npm/Composer audit nol, no-overflow,
target 44 piksel, visual exact 390x844 dan 1440x900, serta satu
`Powered by SagaBook` lulus pada lima preset existing. Workflow/API, migration,
dependency, data preset, payment, availability, permission, tenant isolation,
invoice, receipt, dan SagaView tidak berubah. Production tetap source
`d70fc1e0`, release `20260803194351-d70fc1e`, rollback
`20260803132556-cfb2af8`; kandidat menunggu receipt backup terenkripsi,
checksum, disposable restore, migration preflight exact S107, dan approval.

State pilihan storefront pada source kumulatif
`18f2b3c15d63dff8f5e97cd7883e48cb56610c8e` berstatus
`LOCAL_VALIDATED / STAGING_READY / IMPLEMENTED_NOT_DEPLOYED`. Before: perubahan
visual tidak diikuti state programatik pada pilihan Lokasi, filter/Paket,
tanggal/slot, Background, dan Bayar; filter Paket pada sebagian preset berukuran
34-38 piksel. After: seluruh single-select mengumumkan `aria-pressed=true/false`
secara konsisten dan filter Paket minimal 44x44 piksel pada Elegant Cream Brown,
Retro Fun, Streetwear Studio, Family Bright, serta Mono Gallery. Red semantic
1 pass/1 fail dan red touch 2 pass/1 fail ditutup menjadi focused 3/3; seluruh
storefront 120 test terjadwal exit 0 pada mobile/desktop, backend 960/960 dengan
11.007 assertion, build, design audit 26/0, npm/Composer audit nol, no-overflow,
dan satu `Powered by SagaBook` lulus. Perubahan tidak menyentuh workflow/API,
migration, dependency, data preset, payment, availability, permission, tenant
isolation, invoice, receipt, atau SagaView. Production tetap source `d70fc1e0`,
release `20260803194351-d70fc1e`; kandidat menunggu receipt backup terenkripsi,
checksum, disposable restore exact S106, dan approval.

Koreksi Review storefront pada source kumulatif
`621a74a006316b9e4cd2135a4b4d34a824c0604f` berstatus
`LOCAL_VALIDATED / IMPLEMENTED_NOT_DEPLOYED`. Before: setelah memilih `Ubah`,
customer harus mengulang langkah berikutnya satu per satu dan tidak mendapat
focus recovery. After: customer dapat menyimpan lalu kembali langsung ke
Review, atau memakai tombol header `Kembali ke Review`; fokus dan scroll
dipulihkan. Pada koreksi Jadwal, CTA tetap terkunci sampai availability selesai
dan slot pilihan terverifikasi. Focused Playwright 2/2 dan suite storefront 114
test terjadwal exit hijau pada 390x844 serta 1440x900; build, design audit 26/0,
npm audit nol vulnerability, no-overflow, target 44 piksel, dan satu watermark
non-fixed lulus. Backend kini 960/960 dengan 11.007 assertion setelah dua
fixture sesi absolut yang melewati retensi 30 hari diganti tanggal relatif;
expiry production tetap fail-closed. Re-verifikasi segar 4 Agustus pukul 21.00
WIB meluluskan Composer online dengan nol advisory, backend 960/960, focused
Playwright 2/2, accessibility 16/16, build, design 26/0, npm audit nol
vulnerability, dan empat public smoke 200. Preflight strict lokal memverifikasi
provenance exact commit, worktree/scope bersih, baseline, dan payment, tetapi
tidak menggantikan bukti runtime production. Kandidat belum `STAGING_READY`;
release-safety receipt yang mengikat backup terenkripsi, checksum, dan
disposable restore ke exact source serta approval belum ada. Production tetap
source `d70fc1e0`, release
`20260803194351-d70fc1e`; booking/payment/provider, tenant isolation, preset,
invoice, receipt, dan SagaView tidak berubah.

Recovery clipboard langkah `Selesai` pada source
`2bcacb240c2a89e751a0c1df1ed687f122918988` berstatus
`LOCAL_VALIDATED / STAGING_READY / IMPLEMENTED_NOT_DEPLOYED`. Before: pesan
bantuan mengumumkan sukses tanpa menunggu Clipboard API; salin kode hanya
selebar 28 piksel tanpa feedback atau fallback. After: kedua write ditunggu;
reject/unavailable menampilkan alert, input/textarea readonly yang otomatis
fokus/terseleksi, satu retry dominan minimal 44 piksel, dan status screen reader
baru mengumumkan sukses setelah write selesai. Focus, forced-colors,
reduced-motion, no-overflow, 390x844, 1440x900, serta satu watermark non-fixed
lulus. Focused 1/1, storefront 106 pass/6 expected skip, backend 960/960 dengan
11.007 assertion, build, design audit, npm audit nol vulnerability, serta
Composer nol advisory/abandoned lulus. Production tetap source `d70fc1e0`,
release `20260803194351-d70fc1e`, karena belum ada release-safety receipt dan
approval exact S101. Booking/payment/provider, availability, tenant isolation,
preset, invoice, dan receipt tidak berubah.

Recovery clipboard header storefront aktif pada source
`9d9c5ede9f1438d799861547ec27f0cd95b55edc` berstatus
`LOCAL_VALIDATED / STAGING_READY / IMPLEMENTED_NOT_DEPLOYED`. Before: ikon
header menampilkan sukses tanpa menunggu Clipboard API. After: write ditunggu;
reject/unavailable menghasilkan alert, textarea readonly yang otomatis
fokus/terseleksi, dan satu retry dominan minimal 44 piksel di workspace; sukses
baru diumumkan melalui status screen reader setelah write selesai. Putaran
koreksi memastikan rail konteks desktop tidak menutup tombol. Focus,
forced-colors, reduced-motion, no-overflow, 390x844, 1440x900, dan satu
watermark non-fixed lulus. Focused 1/1, storefront 105 pass/5 expected skip,
backend 960/960 dengan 11.007 assertion, build, design audit, npm audit nol
vulnerability, serta Composer nol advisory/abandoned lulus. Production tetap
source `d70fc1e0`, release `20260803194351-d70fc1e`, karena belum ada
release-safety receipt dan approval exact S100. Booking/payment/provider,
availability, tenant isolation, preset, invoice, dan receipt tidak berubah.

Recovery clipboard storefront pada source
`07dda6424f0e935484b25a378f343a7cbfa94f3b` berstatus
`LOCAL_VALIDATED / STAGING_READY / IMPLEMENTED_NOT_DEPLOYED`. Before: CTA
unpublished mengubah label menjadi sukses tanpa menunggu Clipboard API dan
tanpa fallback ketika browser menolak; ikon header memberi jalur duplikat.
After: write ditunggu, error memakai alert, template public-safe tersedia di
textarea readonly yang otomatis fokus/terseleksi, retry minimal 44 piksel
mengulang write, sukses diumumkan melalui status screen reader, dan state
unpublished hanya memiliki satu jalur bantuan dominan. Focus, forced-colors,
reduced-motion, no-overflow, 390x844, 1440x900, serta tepat satu watermark
non-fixed lulus. Focused 1/1, storefront 104 pass/4 expected skip, backend
960/960 dengan 11.007 assertion, build, design audit, dan npm/Composer audit
nol vulnerability lulus. Booking/payment/provider, availability, tenant
isolation, preset, invoice, dan receipt tidak berubah. Production tetap source
`d70fc1e0`, release `20260803194351-d70fc1e`, karena belum ada
backup/restore, approval, dan rollback package exact S99.

Recovery jadwal storefront pada source
`0f2f7bca255aba5c0ab220e542308ff343b3dfe7` berstatus
`LOCAL_VALIDATED / STAGING_READY / IMPLEMENTED_NOT_DEPLOYED`. Before: HTTP 503
availability menghasilkan copy `Slot tidak tersedia` yang dapat disalahartikan
sebagai tanggal penuh dan tidak memiliki retry. After: loading memakai status
polite, kegagalan memakai alert `Jadwal belum bisa dimuat`, tanggal tetap
tersimpan, dan tombol `Coba lagi` minimal 44 piksel mengulang request yang sama
sampai slot tersedia tampil. Focus keyboard, forced-colors, reduced-motion,
no-overflow, 390x844, 1440x900, serta tepat satu watermark non-fixed lulus.
Focused recovery 2/2, storefront lintas perangkat 147 pass/6 expected skip,
backend 960/960 dengan 11.007 assertion, build, design audit, serta npm/Composer
audit nol vulnerability lulus. API/payment/provider, availability rules,
booking mutation, tenant isolation, invoice, dan receipt tidak berubah.
Production tetap source `d70fc1e0`, release `20260803194351-d70fc1e`, karena
belum ada backup/restore, approval, dan rollback package exact S98.

Candidate UI/UX S260 pada exact source
`54188003be44bb993add3a7daf2cf99e63fd1c45` berstatus `PUSHED /
UIUX_VALIDATED / QA_VALIDATED / LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`. Rail desktop/tablet kini hanya mempunyai lima modul
bisnis dan panel konteks hanya merender grup aktif. Operasional memuat Hari Ini,
Task Center, Kalender, dan Booking; duplikasi item yang sebelumnya juga hadir
sebagai ikon rail dihapus. Drawer mobile tetap memuat seluruh grup dan module
visibility mengikuti item capability-aware yang tersedia. Build 5.132 modul,
design audit 26/0, focused navigation 4/4 dengan 2 expected skip, visual
regression 48/48, baseline dashboard 3/3, serta full UI contract 26/26 lulus.
API, auth, permission, database, booking flow, dan production tidak berubah.

Candidate UI/UX S254 pada exact source
`02c4fff8a404fb9d9fcd57d657709ef442566f90` berstatus `PUSHED /
UIUX_VALIDATED / QA_VALIDATED / LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`. Dashboard/admin memakai shell dua tingkat
SleekFlow-inspired dengan rail modul navy, menu konteks terang, canvas
biru-abu, active state biru, panel datar, dan Plus Jakarta Sans. Capability
filtering dan taxonomy operasional tetap dipertahankan. Build, design audit
26/0, focused role/visual 6/6, visual desktop-tablet-mobile 3/3, dan full admin
UI contract 26/26 lulus. API, auth, permission, database, booking flow, dan
production tidak berubah; tidak ada aset proprietary SleekFlow yang disalin.

UI/UX operasional pada source
`8edd762154ec231b7e00c4a38db9c94dd0ee322c` berstatus
`PRODUCTION_DEPLOYED` sebagai release `20260801213514-8edd762`. Dashboard/admin,
staff action, storefront booking
tenant, responsive hierarchy, accessibility states, dan signature
`Powered by SagaBook` telah diintegrasikan tanpa mengubah kontrak booking,
payment, tenant isolation, invoice, atau artefak bisnis. Visual matrix
mobile/tablet/desktop lulus 400 skenario; exact-source focused release safety
lulus 19 test/131 assertions, build dan dependency audit hijau, serta backup
terenkripsi dan disposable restore exact-SHA lulus. Manifest, public smoke,
database audit, service health, dan rollback production juga lulus.

Hardening auth dan fallback surface berikutnya pada source
`d9bbbac3d5960013c6df267ff9ae2534b883710d` berstatus
`PRODUCTION_DEPLOYED` sebagai release `20260802002923-d9bbbac`. Login, signup,
dan password recovery sekarang
memiliki tepat satu `Powered by SagaBook`, target sentuh kritis minimal 44
piksel, preview dekoratif inert, metode pemulihan dan CTA fallback minimal 44
piksel, serta dukungan forced-colors dan reduced-motion. Focused visual
regression 6/6, full backend 957/957 dengan 10.989 assertions, typecheck, build,
dependency audit, encrypted backup, dan disposable restore exact-SHA lulus.
Matriks browser desktop+mobile lulus 296/296 melalui empat shard deterministik;
production auth smoke 6/6, manifest, database audit 100, public HTTP smoke,
service health, dan rollback gate juga lulus.

Perbaikan Maps storefront dan Booking Center pada source
`76defd19eb7dad9fe12fa0f52609ec6dda6e62e2` berstatus
`PRODUCTION_DEPLOYED` sebagai release `20260802013852-76defd1`. Bila cabang
memiliki alamat tetapi belum memiliki URL Maps khusus, customer tetap mendapat
link pencarian Google Maps berbasis nama dan alamat; URL eksplisit dibatasi ke
host Google HTTPS. Kontrol Maps dan salin kode minimal 44 piksel. Full backend
957/957, browser desktop+mobile 298/298, backup/restore exact-SHA, manifest,
database audit, service health, public smoke, dan pemeriksaan production mobile
serta desktop lulus. URL Maps presisi dari data owner tetap opsional.

Refinement CTA cabang berikutnya pada source
`b74ebb56099849dc17d759f4a9f0c8f1a04788e4` berstatus
`PRODUCTION_DEPLOYED` sebagai release `20260802024941-b74ebb5`, dengan rollback
`20260802013852-76defd1`. Before: langkah Lokasi menampilkan CTA fixed disabled
sebelum pilihan dibuat sehingga katalog cabang dapat tertutup pada mobile.
After: CTA tidak dirender sebelum cabang dipilih; setelah pilihan valid, tepat
satu CTA aktif 48 piksel muncul dan membawa customer ke langkah Paket. Tidak
ada perubahan pada booking, payment, tenant isolation, preset, Maps/WhatsApp,
atau artifact bisnis. Full backend 957/957, matriks browser desktop+mobile
298/298, typecheck, build, audit dependency 0, backup terenkripsi, disposable
restore exact-SHA, database audit, service health, public smoke, dan production
visual mobile/desktop lulus.

Admin Booking pada source `500065c81cbc07e29b3370f8b22a8fcc521f7d7d`
berstatus `PRODUCTION_DEPLOYED` sebagai release `20260802101645-500065c`.
Before: mobile memadatkan tabel desktop
dan detail selalu mengisi panel samping. After: mobile memakai kartu triage,
desktop tetap memakai tabel, detail dibuka satu per satu dalam drawer, filter,
pagination, tab, close, dan action memenuhi target minimal 44 piksel, serta
aksi batal/no-show/refund menutup drawer dan mengembalikan fokus ke daftar.
Payment reconciliation juga tidak lagi memberi false positive pada booking
paid yang sah setelah memasuki `checked_in` atau `in_session`; webhook invalid,
unpaid, duplikat, atau ledger belum verified tetap diblokir. Full backend
959/959, focused UI tiga viewport 6/6, encrypted backup, disposable restore,
migration, readiness 100, service/journal, dan public smoke lulus. SagaView
tidak berubah.

Public commercial/legal branding safety pada source
`a6bb8afbfe2353597ea55329c50829a220bc5d3e` berstatus
`PRODUCTION_DEPLOYED` sebagai release `20260802104018-a6bb8af`. Before:
Pricing, Terms, dan Privacy tidak memiliki signature produk, dan response wire
memuat dua nilai identik `X-Frame-Options`. After: ketiga route memiliki tepat
satu `Powered by SagaBook` yang responsif dan aksesibel; edge mengirim satu
`X-Frame-Options`, sementara CSP `frame-ancestors` tetap enforced. Browser
production mobile/desktop 8/8, full backend 960/960, build/design/dependency
gate, backup/restore, readiness 100, tujuh service, header, journal, dan smoke
lulus. Tidak ada perubahan workflow booking/payment, provider, preset, atau
runtime SagaView; rollback `20260802101645-500065c` dipertahankan.

Calendar operasional pada source
`596b8a48a2dc6f1e3810b4dcd5a41be37183fdf1` berstatus
`PRODUCTION_DEPLOYED` sebagai release `20260802160930-596b8a4`, dengan rollback
`20260802104018-a6bb8af`. Before: tab mobile Harian, Mingguan, dan Bulanan
menampilkan daftar hari yang sama; kontrol tanggal 40 piksel; beberapa kontrol
terlihat interaktif tanpa action; dan empty-state mempunyai callback tanggal
yang tidak valid. After: Harian mempertahankan agenda hari, Mingguan menyusun
tujuh hari nyata, Bulanan menampilkan hari aktif, baris hari dapat dibuka lewat
keyboard, kontrol kritis minimal 44 piksel, serta desktop mempertahankan grid.
Manual Booking menyelaraskan tanggal Calendar saat dialog dibuka dan parser
WhatsApp mengenali nama bulan Indonesia. Full visual matrix lulus 430 skenario
dengan 44 controlled skip; full backend 960/960 dengan 11.007 assertions;
build, design audit, npm/Composer audit 0, encrypted backup, disposable restore,
readiness 100, manifest exact-source, service health, dan public smoke lulus.
Tidak ada perubahan payment/provider, tenant isolation, storefront/preset milik
studio, landing page, watermark, atau SagaView. Authenticated production visual
Calendar tidak dijalankan tanpa credential; exact-source authenticated browser
regression lulus. `/up` belum mengirim HSTS walau route aplikasi/login yang
diaudit mengirim HSTS dan XFO tepat satu. Error journal pascarilis berasal dari
`saga-platform-staging-monitor.service` di level host, bukan service SagaBook.

Admin Staff pada source
`35c82192234eb84e03b2237029540e299c70e12f` berstatus
`PRODUCTION_DEPLOYED` sebagai release `20260802183533-35c8219`, dengan rollback
`20260802160930-596b8a4`. Before: mobile memaksa tabel desktop selebar 920
piksel, target sentuh penting 32-40 piksel, filtered-empty tidak memiliki reset,
dan editor tidak memulihkan fokus. After: mobile memakai kartu operasional,
desktop mempertahankan tabel, kontrol kritis minimal 44 piksel, reset filter
tersedia, editor berlabel mengembalikan fokus, dan tab memiliki state semantik.
Forced-colors, reduced-motion, no-overflow, CRUD/permission, tenant isolation,
serta satu `Powered by SagaBook` tetap utuh. Backend 960/960 dengan 11.007
assertions, visual matrix 442 passed dengan 41 controlled skip, build, design
audit, npm/Composer audit 0, encrypted backup, disposable restore, database
audit 100, service health, journal, dan public browser smoke lulus. Visual live
Staff terautentikasi tidak dijalankan tanpa credential; exact-source regression
tiga viewport lulus. `/up` belum mengirim HSTS. Sampel login mengirim HSTS dan
CSP satu kali tanpa `X-Frame-Options`; CSP `frame-ancestors` tetap aktif dan
kontrak header perlu dinormalisasi.

Storefront booking desktop pada source
`994de01cf3586adb4da8813a9c4b931085457510` berstatus
`PRODUCTION_DEPLOYED` sebagai release `20260802221221-994de01`; rollback
`20260802183533-35c8219` dipertahankan. Mulai viewport 1120 piksel, renderer menggunakan
shell dua kolom hingga 1040 piksel: panel kiri memberi orientasi langkah dan
ringkasan pilihan, sedangkan panel kanan mempertahankan transaksi. Mobile
390x844 tetap identik dan tablet 1024x768 tetap memakai layout ringkas tanpa
overflow. Seluruh langkah dan preset existing, Maps, WhatsApp, paket, slot,
checkout, confirmation, tenant brand, serta satu `Powered by SagaBook` tetap
tercakup tanpa perubahan payment/provider, availability, session, permission,
atau tenant isolation. Backend 960/960, visual desktop 45/45 dengan satu
mobile-only skip, mobile manual-transfer E2E 1/1, build, design audit,
npm/Composer audit 0, encrypted backup, disposable restore exact-SHA,
migration preflight, database audit 100, service, scoped journal, public smoke,
dan visual production dua viewport lulus. Endpoint `/up` masih tanpa HSTS/CSP;
route login dan booking yang diaudit mengirim HSTS, CSP, dan XFO SAMEORIGIN.
Arah layout desktop ini berstatus `DEPRECATED` melalui `DEC-031`, tetapi fakta
runtime tetap dicatat karena production belum dipromosikan ke candidate S109.

Refinement Review storefront pada source
`fa228d89bc5bea32fb19bf424a4b0e48db1bc506` berstatus
`PRODUCTION_DEPLOYED` sebagai release `20260803022430-fa228d8`. Enam jalur edit Review sekarang memakai tombol
semantik minimal 72x44 piksel, label screen reader, focus keyboard,
forced-colors, dan reduced-motion. Verifikasi lima preset pada mobile, tablet,
dan desktop menunjukkan no-overflow serta tepat satu `Powered by SagaBook`.
Backend 960/960, focused Review 9/9, accessibility 24/24, scoped E2E, build,
serta npm/Composer audit 0 lulus. Full matrix fresh lulus 142/142 dengan 2
expected skips. S39 backup/restore exact-SHA, manifest, migration preflight,
DB audit 100, service/public smoke, rollback, dan DOM live mobile+desktop
lulus. Runtime menunjukkan watermark tepat satu, overflow false, serta enam
tombol 72x44; rollback `20260802221221-994de01` tersedia. Kontrak booking,
payment/provider, availability, permission, session, dan tenant isolation tidak
berubah.

Success screen WhatsApp support pada source
`51a916537b51e8a503c6c88d3b130d2396558589` berstatus
`PRODUCTION_DEPLOYED` sebagai release `20260803080450-51a9165`; rollback
`20260803022430-fa228d8` tersedia. Customer diarahkan ke detail/status booking
sebelum CTA WhatsApp cabang yang dipilih; nomor tidak valid memperoleh fallback
salin pesan. Full matrix fresh lulus 448 skenario dengan 50 controlled skips
dan 0 failure pada mobile, tablet, serta desktop. Backend 960/960, build,
design audit, audit dependency 0, backup/restore exact-SHA, manifest, smoke,
service health, endpoint publik, dan visual browser produksi dua viewport
lulus. Demo SnapStudio masih belum dipublish; activation tenant nyata dan
business readiness tetap memerlukan UAT terkontrol.

Admin Booking compact triage pada source
`d70fc1e0d922eed86fe4ea4998688aad32c68c43` berstatus
`PRODUCTION_DEPLOYED` dan `PRODUCTION_ACTIVATED` sebagai release
`20260803194351-d70fc1e`; rollback `20260803132556-cfb2af8` tersedia. Pada
viewport 1024 piksel, tabel 930 piksel yang membuat identitas, jadwal, paket,
dan status terpecah telah diganti kartu ringkas. Breakpoint di bawah 1280
memakai kartu, sedangkan desktop 1440 tetap memakai tabel. Regression
memverifikasi detail booking via keyboard, target sentuh 44 piksel,
forced-colors, reduced-motion, no-overflow, dan satu `Powered by SagaBook`.
Gate final lulus: 960 backend test dengan 11.007 assertion, 449 visual pass
dengan 52 controlled skip dalam 18 chunk mobile/tablet/desktop, focused
Playwright viewport 1024, build, audit dependency 0, backup/restore exact-SHA,
manifest, database audit 100, service, empat endpoint 200, dan visual produksi
public-safe 390x844 serta 1440x900. Tidak ada perubahan pada mutasi booking,
payment/provider, availability, permission, session, tenant isolation,
storefront, atau SagaView. UAT operator studio nyata tetap diperlukan untuk
klaim business readiness.

Landscape tablet storefront candidate pada source
`1f4b7bafb2f171a689826bcd5c34216924721d18` berstatus
`DEPRECATED / IMPLEMENTED_NOT_DEPLOYED` melalui `DEC-031`. Pada 1024x768, shell
yang sebelumnya sekitar 460
pixel kini memakai canvas dua kolom sekitar 992 pixel dengan dua kartu lokasi
sejajar. Mobile 390 dan desktop mulai 1120 pixel tetap stabil. Kelima preset
existing, CTA Maps/WhatsApp minimum 44 pixel, forced-colors, reduced-motion,
keyboard focus, no-overflow, serta satu `Powered by SagaBook` lulus. Full
storefront 120 pass/6 expected skip, focused a11y 16/16, backend 960/960,
contract tenant/security/backend 36/36, build, design audit, dan dependency
audit lulus. Fresh S39 exact-SHA run `20260804T001149Z` lulus; candidate ini
tidak lagi menunggu promosi karena digantikan S109. Runtime tetap release
`20260803194351-d70fc1e` dan tidak ada migration atau activation.

Admin Changelog navigation dari source asal
`95621347050450a06dd8e5c95eedbd112aa2ff0e` aktif secara kumulatif melalui
source `e20c0ba3480e6143159108e313525d7576312146`, release
`20260806072249-e20c0ba`. Sebelum
perubahan, 18 rilis dan 64 detail terbuka bersamaan tanpa pencarian atau jalur
recovery. Kandidat menambahkan pencarian lintas versi/area/perubahan, lima
filter jenis, accordion satu-detail, empty/reset state, dan CTA 48 pixel
kembali ke Hari Ini. Focus keyboard, kontrol 44 pixel, forced-colors,
reduced-motion, no-overflow, serta satu `Powered by SagaBook` non-fixed lulus
pada 390x844 dan 1440x900. Focused E2E 2/2, snapshot 3/3, kontrak admin 52/52,
backend regression terbaru 962/962 dengan 11.038 assertion, build, design
audit, dan audit dependency 0 lulus. Backup terenkripsi/checksum/disposable
restore `20260806T072131Z`, manifest, service, DB audit, public smoke, dan
rollback `20260806063717-cb8ef55` lulus. Data rilis, booking, payment,
availability, permission, tenant isolation, storefront, dan SagaView tidak
berubah; authenticated owner UAT tetap residual sebelum `BUSINESS_READY`.

Critical recovery dan adaptive navigation S119 pada source
`20ff6829f96cebec22d34844291b3d522b91774a` berstatus
`PRODUCTION_DEPLOYED / PRODUCTION_ACTIVATED`. Before: kegagalan pembuatan sesi
QRIS hanya mengosongkan QR, upload bukti transfer gagal tanpa feedback yang
tetap berada di form aktif, pembayaran tambahan reschedule belum mempunyai
status semantik, dan menu dashboard hilang pada rentang 768-1023 piksel.
After: ketiga alur mempertahankan data serta menyediakan alert/retry yang
jelas; tombol navigasi/drawer minimum 44 piksel dan fokus kembali ke trigger
setelah drawer ditutup. Storefront tetap mobile-only maksimum 460 piksel dan
terpusat sampai 4K, tanpa desktop landing/layout/frame.

Acceptance final: Playwright mobile 163 pass/32 controlled skip, desktop 191
pass/4 controlled skip, dan tablet 159 pass/36 controlled skip; total 513 pass
dan 0 failure. Focused recovery 1/1, dashboard SagaBook 1/1, serta matriks
SagaView 5/5 lulus pada anchor 390x844 dan 1440x900, kelas zoom efektif
125-200 persen, Windows compact, MacBook, Full HD, QHD, dan 4K. Backend
960/960 dengan 11.007 assertion, design audit 26/0, build, full SagaView check
dan bundle budget, npm audit, Composer validate/audit, no-overflow, keyboard,
forced-colors, reduced-motion, serta watermark tunggal lulus. Production tidak
langsung dipromosikan sampai tenant trial melewati pre-publish readiness 100.
Setelah approval owner, website booking tenant diaktifkan tanpa menonaktifkan
tenant lain; post-activation setup/pilot readiness dan HTTP publik lulus.

Release immutable `20260805052322-20ff682` memakai backup run
`20260805T051929Z`; enkripsi, checksum, offsite round-trip, disposable restore,
private-key boundary, migration preflight, manifest, DB audit 100, service,
empat endpoint 200, dan smoke lulus. Browser production menunjukkan canvas 390
piksel pada mobile dan tepat 460 piksel terpusat pada desktop 1440, CTA 48
piksel, Maps/WhatsApp, tanpa overflow/desktop rail, dan satu watermark
non-fixed. Rollback `20260803194351-d70fc1e` tersedia. Business readiness masih
menunggu copy alamat final menggantikan placeholder dan satu booking nyata
terkontrol.

## Integrasi

Payment dan notification provider, serta future SagaView handoff.
Provider/credential spesifik tidak didokumentasikan di repository publik.
Routing Fonnte tenant-scoped aktif di production: SagaDev-managed menjadi
default, owner dapat membawa koneksi Fonnte studio sendiri, dan manual-only
tersedia. Token tenant terenkripsi, tidak dikembalikan ke browser, dan setiap
delivery menyimpan snapshot route untuk menjaga retry serta audit tetap
konsisten. Release aktif: `20260731181921-378bcdf` dari source
`378bcdf4dac6c54d0bf421b5ef188103d82c6b40`.
Support Hub pusat diakses melalui adapter bertanda tangan; percakapan owner
tetap product-, tenant-, account-, dan conversation-scoped.
Platform Support menambahkan antrean operator berbasis ownership dan SLA waktu
kerja Asia/Jakarta. Aksi triage memakai idempotency key, optimistic lock, dan
receipt audit tersanitasi agar retry serta konflik antaroperator tidak
menggandakan atau menimpa tindakan.

Candidate AI S127 pada source
`73de3f5541006dbe9eeed0abc00a39fbe5989998` menambahkan klasifikasi
out-of-scope deterministik sebelum retrieval. Topik luar SagaDev mendapat
fallback natural tanpa OpenAI call atau tiket knowledge-gap; unknown yang masih
terkait produk tetap dicatat. OpenAI tetap opsional sebagai composer grounded,
`store=false`, dan tidak menerima pertanyaan unknown/injection. Corpus 18
kategori, Support Hub 38/38, backend 964/964 composite, build, npm audit,
privacy/injection, dan tenant-negative lulus. Status tetap
`AI_EVAL_VALIDATED / AI_KNOWLEDGE_NOT_PROMOTED`; production S126 tidak berubah
karena advisory feed Composer fresh timeout dan backup/restore/rehearsal S127
belum dijalankan.

Candidate finalisasi grounding berikutnya sudah dipindahkan ke source
current-baseline `dedef195` di atas S143 `8fac4f68`; source awal
`dad3f5fb1b4af7a0b45aed99ead3f164d9b70b1d` tetap menjadi histori bukti yang
menutup regresi konteks yang
pernah menjawab pertanyaan voucher dengan artikel cabang. Semantic score kini
dipisahkan dari bonus surface, intent eksplisit baru mengalahkan previous
intent, `caranya` bukan penanda follow-up mandiri, dan greeting menghasilkan
direct response tanpa citation lalu mereset konteks. Sequence cabang -> voucher
-> greeting -> voucher lulus pada service, API, dan browser 390x844 serta
1440x900. Focused 45/45 dengan 3.413 assertion, full backend 964/964 dengan
11.022 assertion, corpus 1.000/1.000, build, lint, Pint, diff, dan Composer
advisory nol lulus; port current-baseline juga lulus combined 41/41 dengan
3.394 assertion. Status `AI_EVAL_VALIDATED / LOCAL_VALIDATED /
IMPLEMENTED_NOT_DEPLOYED`; model/prompt/KB tidak diubah, latency/cost belum
diukur, dan production belum dipromosikan.

## Data yang digunakan

Organization, tenant, branch, staff membership, catalog/package, resource,
availability, booking, payment state, request, task, audit, dan report.

## Privacy, retention, dan offboarding

`CONFIRMED` sebagai keputusan founder: seluruh keputusan P01-P18 pada draft
SagaBook telah disetujui untuk implementasi dan review legal. Kontrak target
mencakup pemisahan Controller/Processor, consent terpisah dan berversi,
retention per kategori, export/deletion, incident handling, disclosure
subprocessor, serta offboarding trial dan subscription.

Consent versioning, customer privacy request, owner triage, incident register,
offboarding timeline, dan retention preview berstatus
`IMPLEMENTED_NOT_DEPLOYED` pada source commit
`d4c96276b6b79e9a969975cfa5b4943d0c275e4b`. Retention apply sengaja ditolak;
tidak ada penghapusan otomatis. Public status tetap `NOT ACTIVE - NOT
PUBLISHED`. Klaim unrestricted public SaaS launch masih `BLOCKED` oleh review
legal, identitas/kontak resmi, destructive-retention acceptance, release, dan
publication gate.

Provenance public-safe: owner decision pada source docs commit
`295ec863ff6cfc2e79ac98183651f19c15a3b368`; implementasi source pada
`d4c96276b6b79e9a969975cfa5b4943d0c275e4b`.

## Risiko dan asumsi

- Provider delivery dan payment tidak boleh disimpulkan dari queue/log.
- `ASSUMPTION`: self-photo studio adalah ICP awal utama.
- Policy refund/cancel default sudah `CONFIRMED`; tenant dapat mengubah policy
  secara eksplisit dan refund tetap operator-approved.

## KPI dan success metrics

`CONFIRMED` untuk exit pilot: minimal 3 studio, onboarding rata-rata maksimal
60 menit, activation maksimal 1 hari, 50 booking nyata total, minimal 95% core
journey tanpa engineer, notification receipt minimal 98%, SLA minimal 90%, dan
minimal 2 studio lanjut berbayar. Baseline aktual masih `NEEDS CONFIRMATION`.

## Ide konten pemasaran

Booking via chat vs Customer Booking Center; double-booking prevention; alur
cancel berbayar; operator Task Center.

## Contoh caption

`PROPOSAL`: “Booking ramai bukan berarti operasional harus berantakan.
SagaBook menyatukan slot, status pembayaran, perubahan jadwal, dan tugas
operator dalam satu alur.”

## Ide campaign

`PROPOSAL`: “First Booking in One Session” untuk cohort studio, hanya
setelah onboarding/support siap.

## Sales talking points

Mulai dari workflow studio saat ini, tunjukkan activation center dan secure
customer link, Support & Recovery Center, lalu jelaskan plan, trial, fallback,
dan batas provider.

## Objection handling

- “Kami sudah pakai WhatsApp”: WhatsApp dapat tetap menjadi channel, SagaBook
  menjadi source of truth workflow.
- “Takut migrasi”: mulai dari cabang/paket terbatas dan acceptance checklist.
- “Butuh SagaView juga”: keduanya dijual satuan; integrasi bukan syarat memakai
  SagaBook.

## Keputusan dan gap

Lihat [GAPS](../../GAPS.md#sagabook).
