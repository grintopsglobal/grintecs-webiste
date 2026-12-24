---
title: "Asesmen Kesiapan UU PDP: Bukti yang Harus Ada"
slug: asesmen-kesiapan-uu-pdp-bukti
date: 2026-12-24T21:42:03.072+07:00
author: Tim Grintec
category: security
tags:
  - UU PDP
  - kepatuhan data pribadi
  - asesmen keamanan
  - tata kelola data
  - audit
excerpt: Asesmen kesiapan UU PDP bukan soal niat baik, tapi soal artefak yang bisa dibuka di layar. Ini daftar bukti tata kelola, teknis, vendor, dan insiden yang biasanya diminta lebih dulu, plus cara menyimpannya agar tidak kacau saat diminta.
draft: true
---
Asesmen kesiapan UU PDP adalah pemeriksaan berbasis bukti: untuk setiap kewajiban dalam UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi, perusahaan harus bisa menunjukkan dokumen, konfigurasi, atau catatan yang membuktikan kewajiban itu dipenuhi hari ini. Jawaban "sudah kami jalankan" tanpa artefak yang bisa dibuka di layar dianggap belum ada. Masa transisi aturan ini sudah lewat, jadi pertanyaannya bukan lagi apakah perlu bersiap, tetapi bukti apa yang akan diminta lebih dulu.

## Asesmen kesiapan UU PDP memeriksa bukti, bukan niat

Penilai tidak menilai niat baik. Untuk setiap kewajiban mereka menanyakan tiga hal: siapa pemiliknya, di mana kontrolnya berjalan, dan bagaimana perusahaan tahu kontrol itu masih bekerja bulan ini. Bukti yang gugur paling cepat adalah tangkapan layar tanpa tanggal, SOP yang tidak pernah ditandatangani, dan jawaban lisan dari satu orang yang kebetulan ada di ruang rapat.

| Kewajiban | Bukti lemah | Bukti yang bertahan |
|---|---|---|
| Kebijakan privasi | Halaman di situs, tanpa versi | Dokumen berversi, tanggal berlaku, riwayat perubahan |
| Kontrol akses | Screenshot menu admin | Ekspor konfigurasi role dan hasil tinjauan akses triwulanan |
| Pelatihan karyawan | Daftar hadir | Rekaman LMS, skor, dan daftar yang belum lulus |
| Vendor | Kontrak kerja sama | DPA bertanda tangan dan bukti evaluasi vendor |

Satu berkas boleh menjawab beberapa pasal sekaligus. Yang tidak boleh: ada pasal yang tidak punya pemilik jelas.

## Peta kewajiban: data apa, peran apa, pasal mana

Sebelum mengumpulkan apa pun, petakan data pribadi yang benar-benar diproses. Telusuri sistem yang menyimpan nama, kontak, nomor identitas, data kesehatan, biometrik, atau data keuangan: ERP, CRM, HRIS, toko online, aplikasi internal, bahkan spreadsheet tim penjualan. Untuk tiap sistem, catat jenis data, dasar pemrosesan, masa simpan, dan siapa yang bisa melihatnya.

Langkah kedua adalah menetapkan peran. Pengendali data menentukan tujuan pemrosesan dan menanggung kewajiban utama; prosesor memproses atas instruksi pengendali. Banyak perusahaan keliru menganggap penyedia layanan cloud sebagai pengendali, padahal posisinya prosesor, sehingga tanggung jawabnya harus ditulis di kontrak. Peta ini menjadi kerangka asesmen: setiap baris di dalamnya harus punya bukti, dan setiap bukti harus bisa ditelusuri ke baris tersebut.

Perhatikan juga data pribadi spesifik seperti data kesehatan dan biometrik. Kewajibannya lebih berat, termasuk penilaian dampak sebelum pemrosesan dimulai.

## Bukti tata kelola: kebijakan, catatan pemrosesan, dan DPO

Kelompok bukti pertama bersifat dokumenter dan paling sering diminta lebih dulu.

- **Kebijakan pelindungan data pribadi** yang disahkan manajemen, bertanggal, dan diberi nomor versi. Kebijakan yang hanya berbentuk draf di folder bersama belum dihitung.
- **Catatan aktivitas pemrosesan** (record of processing activities): daftar kegiatan pemrosesan, tujuan, kategori data, penerima, masa retensi, dan langkah keamanan.
- **Penunjukan DPO** beserta surat tugas, uraian kewenangan, dan kontak resmi. Penunjukan ini hanya wajib pada kondisi tertentu, tetapi bila perusahaan memilih menunjuk, buktinya harus lengkap.
- **Prosedur permintaan subjek data**: alur penerimaan, verifikasi identitas, tenggat, dan contoh tiket yang sudah selesai.
- **Kebijakan retensi dan pemusnahan**, termasuk bukti bahwa data lama benar-benar dihapus, bukan sekadar dipindahkan ke arsip.

Untuk perusahaan yang ingin menyatukan semua ini dengan kerangka kerja yang lebih luas, [pendampingan sertifikasi ISO 27001](https://grintecs.com/id/services/cyber-security-implementation/iso-27001-certification/) membantu karena banyak dokumennya tumpang tindih: inventaris aset, manajemen risiko, dan tinjauan manajemen bisa dipakai untuk keduanya.

## Bukti teknis: kontrol akses, enkripsi, dan jejak log

Bagian ini yang paling sering menggagalkan asesmen, karena kebijakan tertulis biasanya lebih rapi daripada praktiknya. Bukti yang diminta antara lain: daftar akun dengan hak istimewa beserta alasannya, penerapan autentikasi multifaktor pada akses administratif, enkripsi data saat disimpan dan saat dikirim, pengelolaan kunci enkripsi, serta pemisahan akses antara lingkungan produksi dan pengujian.

Jejak log menjadi bukti utama bahwa kontrol berjalan. Perusahaan perlu menunjukkan log akses ke data pribadi, siapa yang membukanya, kapan, dan berapa lama log disimpan. Tanpa retensi yang disepakati, log hanya berguna sehari. Data di lingkungan pengujian juga harus disamarkan, karena salinan database produksi yang dipakai untuk uji coba adalah temuan yang berulang di banyak audit.

Pendekatan yang lebih tahan lama adalah [implementasi Zero Trust dan IAM](https://grintecs.com/id/services/cyber-security-implementation/zero-trust-iam/): hak akses diberikan per peran, ditinjau berkala, dan dicabut otomatis saat karyawan keluar. Dengan begitu, bukti tidak perlu dikumpulkan manual setiap kali ada pemeriksaan, cukup diekspor dari sistem.

## Bukti dari pihak ketiga dan rantai pasok

Data pribadi hampir selalu melewati vendor: penyedia cloud, jasa pengiriman, call center, agensi pemasaran, integrator ERP. Untuk setiap vendor yang menyentuh data pribadi, siapkan daftar yang memuat nama, jenis data, dasar kerja sama, dan pemilik hubungan. Setiap vendor membutuhkan perjanjian pemrosesan data yang memuat kewajiban kerahasiaan, batas penggunaan data, kewajiban pemberitahuan insiden, dan hak audit.

Bukti evaluasi vendor tahunan juga diperiksa, bukan hanya kontraknya. Perusahaan perlu bisa menunjukkan bahwa vendor dinilai sebelum dipilih dan dinilai ulang secara berkala. Untuk integrasi yang dibangun sendiri, seperti koneksi toko online ke ERP atau API ke mitra logistik, sertakan diagram alur data dan catatan pengujian keamanan pada titik serah terima data.

## Bukti saat insiden: rencana, uji, dan laporan

Kesiapan tidak berhenti pada pencegahan. Penilai akan meminta rencana respons insiden yang menyebutkan siapa yang memutuskan, siapa yang menghubungi pihak luar, dan bagaimana pemberitahuan kepada subjek data serta lembaga disusun. Kewajiban pemberitahuan punya tenggat hitungan jam, sehingga format surat dan jalur kontaknya harus disiapkan sebelum insiden terjadi.

Bukti terkuat di bagian ini adalah catatan uji. Latihan simulasi (tabletop) yang mendokumentasikan skenario, peserta, keputusan, dan perbaikan yang dijanjikan menunjukkan bahwa rencana pernah dipakai, bukan hanya disimpan. Setelah insiden nyata, sertakan laporan pasca-insiden yang menjelaskan penyebab, dampak, dan tindakan perbaikan beserta status penyelesaiannya.

## Menyusun indeks bukti yang bisa ditunjukkan dalam hitungan menit

Bukti yang tersebar di banyak folder sama saja dengan tidak punya bukti. Susun satu indeks yang memetakan setiap kewajiban ke berkasnya, lengkap dengan pemilik, tanggal berlaku, dan tanggal tinjauan berikutnya. Beri nama berkas dengan pola yang konsisten, misalnya nomor pasal, jenis bukti, dan periode. Tandai bukti yang sudah kedaluwarsa agar tidak ikut terkirim.

Sebagai langkah awal, [layanan kesiapan UU PDP dan GDPR](https://grintecs.com/id/services/cyber-security-implementation/pdp-gdpr-readiness/) biasanya dimulai dengan menilai peta data dan mengumpulkan bukti yang sudah ada, lalu menunjukkan mana yang kurang. Kalau perusahaan belum pernah menunjuk pemilik data, mulai dari situ: satu orang atau satu komite yang bertanggung jawab atas indeks bukti dan menjadwalkan tinjauan setiap kuartal. Asesmen berikutnya akan jauh lebih singkat karena pekerjaannya tinggal memperbarui, bukan menyusun dari nol.

## FAQ

### Berapa lama asesmen kesiapan UU PDP biasanya berjalan?

Untuk perusahaan menengah dengan beberapa sistem inti, pengumpulan bukti dan penilaian awal umumnya memakan empat sampai enam minggu. Durasi paling banyak dipengaruhi oleh seberapa rapi dokumen dan konfigurasi yang sudah ada, bukan oleh jumlah pasal yang diperiksa.

### Apakah asesmen harus dilakukan pihak ketiga?

Tidak wajib. Perusahaan bisa melakukan penilaian internal, tetapi penilai independen membantu karena biasanya lebih berani menyatakan bagian yang belum siap dan lebih tahu bentuk bukti yang biasa diminta.

### Apa yang terjadi kalau perusahaan belum siap saat diperiksa?

UU PDP menyediakan sanksi administratif, termasuk denda yang besarnya dihitung dari pendapatan tahunan, serta kemungkinan penghentian pemrosesan data. Karena itu, lebih murah menyiapkan indeks bukti lebih awal daripada menambal setelah ada temuan.

### Apakah perusahaan kecil juga perlu menyusun catatan aktivitas pemrosesan?

Ya, selama memproses data pribadi milik orang lain. Skalanya bisa lebih sederhana, misalnya satu spreadsheet yang mencatat sistem, tujuan, dan masa simpan, asalkan diperbarui saat ada sistem atau proses baru.
