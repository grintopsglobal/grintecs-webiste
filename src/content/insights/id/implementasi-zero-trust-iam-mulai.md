---
title: "Implementasi Zero Trust dan IAM: Mulai dari Mana?"
slug: implementasi-zero-trust-iam-mulai
date: 2026-12-20T09:34:33.271+07:00
author: Tim Grintec
category: security
tags:
  - Zero Trust
  - IAM
  - keamanan identitas
  - UU PDP
  - transformasi digital
excerpt: "Urutan kerja yang masuk akal untuk Zero Trust dan IAM: mulai dari inventaris identitas, lanjut ke fondasi SSO dan MFA, lalu pilot di satu aplikasi sebelum diperluas. Termasuk durasi realistis, biaya yang sering terlewat, dan tanda perusahaan belum siap."
draft: true
---
Mulai dari inventaris identitas dan aset, bukan dari membeli alat baru. Implementasi Zero Trust dan IAM yang berhasil dimulai dengan daftar lengkap siapa yang punya akun, sistem apa saja yang mereka akses, dan data apa yang tersimpan di dalamnya; kebijakan akses baru disusun setelah daftar itu ada. Tanpa daftar tersebut, proyek biasanya berhenti di tahap pembelian lisensi karena tidak ada yang tahu kebijakan mana yang harus diubah lebih dulu.

Zero Trust adalah model keamanan yang tidak memberi kepercayaan otomatis kepada siapa pun yang sudah berada di dalam jaringan kantor. Setiap permintaan akses diperiksa ulang berdasarkan identitas, perangkat, dan konteks permintaannya. IAM (Identity and Access Management) adalah kumpulan proses dan sistem yang mengatur identitas pengguna, hak aksesnya, serta bukti bahwa akses tersebut sah. Zero Trust tanpa IAM tidak punya dasar untuk memutuskan; IAM tanpa Zero Trust hanya menghasilkan akun yang rapi tetapi tetap terlalu longgar.

Sisa artikel ini menjelaskan urutan kerja, siapa yang perlu terlibat, hasil yang bisa diukur di tahap awal, dan kapan sebaiknya sebuah perusahaan menunda proyek ini.

## Urutan implementasi Zero Trust dan IAM dalam lima fase

Lima fase berikut dikerjakan berurutan. Melewati satu fase membuat fase berikutnya harus diulang.

1. **Inventaris.** Kumpulkan seluruh akun manusia dan non-manusia (akun layanan, kunci API, akun integrasi ERP), sistem yang mereka akses, dan pemilik tiap sistem. Hasilnya satu daftar yang disepakati tim IT dan pemilik proses bisnis.
2. **Fondasi identitas.** Satukan sumber identitas ke satu direktori (Active Directory, Entra ID, atau LDAP), aktifkan single sign-on, dan wajibkan MFA untuk akun yang menyentuh data pelanggan atau data keuangan.
3. **Kebijakan akses.** Terjemahkan peran pekerjaan menjadi kumpulan izin. Cabut akses yang tidak dipakai dan beri masa berlaku untuk akses istimewa.
4. **Pilot dan pemantauan.** Terapkan kebijakan di satu aplikasi, catat setiap penolakan akses, dan ukur gangguannya terhadap pekerjaan harian.
5. **Perluasan dan tata kelola.** Tambah aplikasi satu per satu, jalankan tinjauan akses berkala, dan sambungkan dengan segmentasi jaringan serta log terpusat.

Fase satu dan dua biasanya berjalan bersamaan sebagian: sambil mengumpulkan daftar akun, tim sudah bisa menyiapkan direktori dan kebijakan MFA. Fase tiga ke atas baru bisa dimulai setelah daftar akun disepakati, karena tanpa itu setiap kebijakan akan menghadapi kasus pengecualian yang tidak tercatat.

## Kenapa inventaris identitas dan aset dikerjakan lebih dulu

Kebijakan akses hanya bisa seketat data yang mendasarinya. Kalau perusahaan belum tahu bahwa masih ada tiga akun administrator di server gudang yang dibuat mantan staf, kebijakan apa pun tetap membiarkan pintu itu terbuka.

Cara tercepat menyusunnya adalah menarik data dari direktori, sistem HR, dan log autentikasi aplikasi, lalu membandingkannya. Selisih antar sumber itulah yang biasanya berisi akun paling berisiko.

Inventaris juga menentukan ruang lingkup proyek. Dari daftar tersebut, tim bisa memisahkan sistem yang menyimpan data pribadi, sistem yang terbuka ke internet, dan sistem internal berisiko rendah. Pemisahan inilah yang membuat anggaran dan jadwal masuk akal, bukan jumlah aplikasi yang dimiliki perusahaan.

Untuk perusahaan yang memproses data pribadi, daftar ini sekaligus menjadi bahan awal [asesmen kesiapan UU PDP](https://grintecs.com/id/services/cyber-security-implementation/pdp-gdpr-readiness/), karena UU PDP menuntut perusahaan mengetahui data apa yang disimpan, di mana, dan siapa yang bisa mengaksesnya.

## Menyusun kebijakan akses dari peran pekerjaan

Kebijakan yang ditulis berdasarkan jabatan cepat usang. Staf yang pindah bagian membawa akses lamanya, lalu izin baru ditambahkan tanpa yang lama dicabut.

Cara yang lebih tahan lama: buat daftar peran pekerjaan seperti staf gudang, supervisor produksi, atau analis keuangan, lalu tentukan aplikasi dan tingkat akses yang dibutuhkan tiap peran. Ketika seseorang berganti peran, yang berubah hanya keanggotaannya, bukan daftar izin satu per satu. Satu matriks peran-izin cukup untuk memulai, dan matriks itu menjadi acuan saat aplikasi baru ditambahkan.

Tiga aturan yang paling berpengaruh dalam praktik: akses istimewa diberikan untuk jangka waktu terbatas, akses administrator memerlukan persetujuan orang kedua, dan akun layanan memakai kredensial yang dirotasi otomatis alih-alih kata sandi yang dipegang manusia. Ketiganya murah diterapkan di awal dan mahal diperbaiki setelah ratusan integrasi berjalan.

## Pilot di satu aplikasi: contoh kerja dan hasil terukur

Pilih aplikasi yang dipakai banyak orang dan menyimpan data sensitif, tetapi gangguannya masih bisa ditangani. Portal HR atau portal pemasok biasanya lebih aman dipilih daripada sistem produksi.

Contoh kerja di sebuah perusahaan distribusi: minggu pertama dipakai mencocokkan daftar pengguna portal pemasok dengan data HR. Minggu kedua, SSO dan MFA diaktifkan. Minggu ketiga, izin dikelompokkan menjadi empat peran. Minggu keempat, akses dari luar negeri dan dari perangkat tanpa manajemen diblokir, dengan jalur persetujuan manual untuk kasus mendesak. Pilot seperti ini butuh satu pemilik aplikasi yang berani mengambil keputusan, bukan komite yang menunggu rapat bulanan.

Yang dicatat bukan sekadar berhasil atau tidak, melainkan angka: jumlah akun tidak aktif yang dicabut, jumlah permintaan akses yang ditolak per minggu, waktu rata-rata pemberian akses untuk karyawan baru, dan jumlah tiket bantuan akibat perubahan. Angka inilah yang dipakai meyakinkan manajemen sebelum memperluas ke aplikasi berikutnya.

## Kesalahan yang paling sering terjadi

Pola kegagalan berikut muncul berulang di proyek implementasi Zero Trust dan IAM yang berhenti di tengah jalan.

- **Memulai dari alat, bukan dari keputusan.** Lisensi dibeli lebih dulu, tetapi belum ada keputusan siapa boleh mengakses apa, sehingga konfigurasi berhenti di setelan bawaan.
- **Menganggap Zero Trust sebagai produk.** Zero Trust adalah cara memutuskan akses; produk hanya alat bantunya.
- **Melewatkan akun non-manusia.** Akun integrasi dan skrip otomatis sering tidak masuk inventaris, padahal akun inilah yang paling sering menjadi jalan masuk.
- **Tidak menyiapkan jalur pengecualian.** Saat akses diblokir pada jam sibuk dan tidak ada cara cepat mendapat persetujuan, tim operasional akan mematikan kebijakannya sendiri.
- **Menunda pengujian keamanan sampai sistem selesai.** Pengujian setelah sistem berjalan menuntut perbaikan yang lebih besar daripada pengujian saat rancangan masih bisa diubah.

Satu kebiasaan yang menutup sebagian besar masalah di atas: setiap perubahan kebijakan akses dicatat beserta alasannya, sehingga saat terjadi insiden tim bisa merekonstruksi apa yang terjadi.

## Perkiraan waktu, biaya, dan tanda kesiapan

Durasi realistis: inventaris dan fondasi identitas biasanya memakan beberapa minggu sampai beberapa bulan, bergantung jumlah aplikasi dan kualitas data karyawan. Pilot satu aplikasi sekitar empat sampai delapan minggu. Perluasan ke seluruh sistem berjalan dalam hitungan kuartal, bukan minggu.

Biaya terbesar bukan lisensi, melainkan waktu orang internal. Pemilik aplikasi harus memutuskan peran dan izin, dan keputusan itu tidak bisa didelegasikan ke vendor. Anggaran untuk menyesuaikan aplikasi lama sering lebih besar dari perkiraan awal karena aplikasi tersebut tidak mendukung protokol identitas modern. Sisakan juga waktu untuk pelatihan pengguna; sebagian besar tiket bantuan di bulan pertama berasal dari kebiasaan lama, bukan dari kesalahan konfigurasi.

Tanda perusahaan sebaiknya menunda: belum ada satu sumber data karyawan yang dipercaya, manajemen belum bersedia mencabut akses yang tidak dipakai, dan belum ada satu orang yang bertanggung jawab atas identitas. Ketiganya lebih murah dibereskan sebelum proyek dimulai.

## Langkah berikutnya

Ambil satu aplikasi, buat daftar penggunanya, dan tandai akun yang tidak dipakai selama 90 hari. Itu pekerjaan yang bisa dimulai minggu ini tanpa anggaran baru.

Kalau butuh kerangka lengkap, [layanan Zero Trust dan IAM](https://grintecs.com/id/services/cyber-security-implementation/zero-trust-iam/) dari Grintecs mencakup inventaris, fondasi identitas, sampai kebijakan akses berjalan di produksi. Untuk organisasi yang perlu membuktikan kontrolnya kepada auditor, [pendampingan sertifikasi ISO 27001](https://grintecs.com/id/services/cyber-security-implementation/iso-27001-certification/) menyediakan dokumentasi dan bukti yang dibutuhkan.

## FAQ

### Apakah Zero Trust dan IAM bisa diterapkan tanpa mengganti aplikasi yang sudah ada?

Bisa. Kebijakan dipasang di lapisan identitas dan gateway, sehingga aplikasi lama tetap berjalan; yang berubah adalah cara pengguna masuk dan cara izin diberikan. Aplikasi yang tidak mendukung protokol identitas modern biasanya disambungkan lewat proksi atau SSO berbasis formulir.

### Berapa lama sampai hasilnya terasa?

Perubahan paling terasa di tahap fondasi: MFA dan SSO mengurangi penyalahgunaan akun dalam hitungan minggu. Perluasan ke seluruh sistem berjalan lebih lama karena bergantung pada kesiapan tiap aplikasi.

### Apakah perusahaan kecil perlu IAM?

Perlu, kalau ada lebih dari satu sistem yang menyimpan data pelanggan atau keuangan. Skalanya lebih kecil: satu direktori, MFA wajib, dan tinjauan akses tiap kuartal sudah menutup sebagian besar risiko.

### Apa bedanya Zero Trust dengan VPN?

VPN memberi akses ke seluruh jaringan setelah pengguna terhubung. Zero Trust memeriksa tiap permintaan ke aplikasi tertentu, sehingga satu akun yang bocor tidak otomatis membuka seluruh sistem.
