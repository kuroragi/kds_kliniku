# 03 — Spesifikasi Modul

## Daftar Modul

| No | Modul | Kode | Paket |
|----|-------|------|-------|
| 1 | Landing Page (Public) | `LAND` | — |
| 2 | Autentikasi | `AUTH` | Semua |
| 3 | Super Admin Panel | `SA` | Platform |
| 4 | Dashboard | `DASH` | Semua |
| 5 | Profil & Pengaturan Klinik | `CLIN` | Semua |
| 6 | User Management | `USER` | Semua |
| 7 | Master Data | `MSTR` | Semua |
| 8 | Pendaftaran & Antrian | `REG` | Semua |
| 9 | Rekam Medis Elektronik | `EMR` | Semua |
| 10 | Farmasi / Apotek | `PHAR` | Professional+ |
| 11 | Billing & Pembayaran | `BILL` | Semua |
| 12 | Akuntansi | `ACC` | Premium |
| 13 | Laporan | `RPT` | Semua (berjenjang) |
| 14 | Subscription & Billing Platform | `SUB` | — |
| 15 | Pengaturan Sistem | `SET` | Semua |
| 16 | Gudang & Inventaris | `INV` | Professional+ |

---

## Detail Modul

### 1. LAND — Landing Page (Public)

**Deskripsi:** Halaman publik yang menampilkan informasi tentang KDS Kliniku sebagai platform, daftar paket, fitur, testimoni, FAQ, dan halaman statis lainnya.

**Halaman:**
- Home (hero, fitur unggulan, statistik platform)
- Paket & Harga (perbandingan fitur per paket)
- Fitur (detail fitur aplikasi)
- Tentang Kami
- FAQ
- Kontak
- Blog / Artikel (opsional)
- Kebijakan Privasi
- Syarat & Ketentuan

**Catatan:** Dibuat statis terlebih dahulu, data paket hardcoded di blade.

---

### 2. AUTH — Autentikasi

**Deskripsi:** Sistem login, register, verifikasi email, reset password, dan manajemen session.

**Fitur:**
- Register (nama, email, username, no HP, password)
- Login (email atau username + password)
- Lupa Password (kirim link reset via email)
- Reset Password
- Verifikasi Email
- Logout
- Remember Me
- Session management (force logout dari device lain)

**Login Logic:**
```
Input "identity":
  - Jika mengandung @: cari di kolom email
  - Jika tidak: cari di kolom username
  - Case-insensitive untuk email
  - Case-sensitive untuk username
```

**Validasi Register:**
```
name: required, string, max:255
email: required, email, unique:users
username: required, string, min:4, max:30, unique:users, regex:/^[a-zA-Z0-9_]+$/
phone: required, string, max:20
password: required, min:8, confirmed
```

---

### 3. SA — Super Admin Panel

**Deskripsi:** Panel kendali untuk pengelola platform. Mengelola klinik, langganan, template, paket, dan monitoring.

**Sub-modul:**

#### SA.1 Dashboard Super Admin
- Total klinik aktif/non-aktif
- Total user terdaftar
- Revenue bulan ini / tahun ini
- Subscription yang akan expired (30 hari ke depan)
- Grafik pertumbuhan klinik
- Grafik revenue per bulan
- Aktivitas terkini (kuroragi activity log reader)

#### SA.2 Manajemen Klinik
- List semua klinik (search, filter, sort)
- Detail klinik (profil, subscription, users, statistics)
- Suspend / Activate klinik
- Hapus klinik (soft delete, dengan konfirmasi berlapis)

#### SA.3 Manajemen User
- List semua user platform
- Detail user (klinik terkait, role, aktivitas)
- Ban / Unban user
- Reset password user

#### SA.4 Manajemen Paket
- CRUD paket langganan (Basic, Professional, Premium)
- Atur fitur per paket (toggle feature flags)
- Atur harga per durasi
- Atur diskon

#### SA.5 Manajemen Template
- Template Chart of Accounts (CoA)
- Template kategori tindakan
- Template kategori obat
- Template satuan
- Template jenis pembayaran
- Template tarif dasar

#### SA.6 Verifikasi Pembayaran
- List pembayaran pending
- Detail pembayaran (bukti transfer, data pemesan)
- Approve / Reject pembayaran
- Catatan / alasan reject

#### SA.7 Activity Log
- Tampilkan activity log dari kuroragi
- Filter: klinik, user, kategori, tanggal
- Export log ke PDF

#### SA.8 Pengaturan Platform
- Pengaturan umum (nama platform, logo, kontak)
- Pengaturan email notification
- Pengaturan payment gateway (future)
- Maintenance mode

---

### 4. DASH — Dashboard

**Deskripsi:** Dashboard yang menyesuaikan berdasarkan role pengguna.

#### Dashboard Owner
- Ringkasan semua klinik (jika multi-klinik)
- Revenue harian/mingguan/bulanan
- Pasien hari ini
- Dokter bertugas hari ini
- Stok obat menipis
- Subscription info
- Grafik kunjungan pasien (trend)
- Grafik revenue (trend)
- Top 5 diagnosa bulan ini
- Top 5 tindakan bulan ini
- Pie chart sumber pendapatan

#### Dashboard Dokter
- Antrian pasien hari ini
- Pasien yang sedang ditangani
- Total pasien hari ini / minggu ini
- Jadwal praktek
- Quick access ke rekam medis

#### Dashboard Perawat
- Antrian triase hari ini
- Pasien menunggu triase
- Pasien yang sudah triase
- Reminder: pasien belum tertangani

#### Dashboard Front Office
- Antrian hari ini (per poli)
- Form pendaftaran cepat
- Status antrian real-time
- Jumlah pasien: terdaftar, menunggu, selesai

#### Dashboard Apoteker
- Antrian resep masuk
- Resep sedang disiapkan
- Stok obat menipis (alert)
- Obat mendekati expired (alert)
- Statistik dispensing hari ini

#### Dashboard Kasir
- Antrian pembayaran
- Total revenue hari ini
- Transaksi: lunas / belum lunas
- Ringkasan metode pembayaran

#### Dashboard Akuntan
- Saldo kas & bank hari ini
- Jurnal belum diposting
- Piutang jatuh tempo
- Utang jatuh tempo
- Ringkasan keuangan bulan berjalan

---

### 5. CLIN — Profil & Pengaturan Klinik

**Deskripsi:** Manajemen profil klinik dan pengaturan operasional.

**Data Profil Klinik:**
- Nama klinik
- Alamat lengkap (jalan, RT/RW, kelurahan, kecamatan, kota, provinsi, kode pos)
- No. Telepon
- Email klinik
- Website (opsional)
- NPWP
- Nomor izin praktek
- Tanggal izin
- Masa berlaku izin
- Nama pemilik / penanggung jawab
- Logo klinik
- Kop surat (untuk PDF)

**Pengaturan Operasional:**
- Jam operasional per hari
- Slot jadwal dokter
- Durasi default per kunjungan
- Nomor antrian (format & reset harian/manual)
- Kode rekam medis (format & auto-increment)
- Prefix nomor invoice
- Mata uang (default IDR)
- Zona waktu
- Bahasa (ID/EN)

---

### 6. USER — User Management

**Deskripsi:** Mengelola user dalam konteks klinik.

**Fitur:**
- List user klinik (dengan role, status, terakhir login)
- Tambah user baru (undang via email atau buat langsung)
- Edit user (nama, email, role)
- Nonaktifkan / aktifkan user
- Reset password user
- Assign / revoke role
- Log aktivitas per user

---

### 7. MSTR — Master Data

**Deskripsi:** Data referensi yang digunakan di seluruh sistem. Saat klinik baru dibuat, data ini diduplikasi dari template sistem.

**Sub-modul:**

| Kode | Master Data | Keterangan |
|------|-------------|------------|
| MSTR.01 | Poli / Departemen | Poli Umum, Poli Gigi, Poli Anak, dll |
| MSTR.02 | Kategori Tindakan | Konsultasi, Bedah Minor, Injeksi, dll |
| MSTR.03 | Daftar Tindakan | Detail tindakan + tarif |
| MSTR.04 | Kategori Diagnosa | Grouping ICD-10 |
| MSTR.05 | Daftar Diagnosa (ICD-10) | Kode ICD-10 + deskripsi |
| MSTR.06 | Kategori Obat | Analgesik, Antibiotik, Vitamin, dll |
| MSTR.07 | Daftar Obat / BHP | Obat + BHP + alkes |
| MSTR.08 | Satuan | Tablet, Kapsul, ml, pcs, dll |
| MSTR.09 | Kategori Pasien | Umum, BPJS, Asuransi, Perusahaan |
| MSTR.10 | Asuransi / Penjamin | Daftar asuransi / perusahaan penjamin |
| MSTR.11 | Supplier | Daftar supplier obat & alkes |
| MSTR.12 | Jenis Pembayaran | Cash, Debit, Transfer, QRIS |
| MSTR.13 | Chart of Accounts | Kode akun akuntansi |
| MSTR.14 | Tarif | Daftar tarif per tindakan/obat |
| MSTR.15 | Ruangan | Daftar ruangan di klinik |
| MSTR.16 | Jadwal Dokter | Jadwal praktek per dokter per hari |
| MSTR.17 | Template Surat Medis | Template surat sakit, rujukan, dll |
| MSTR.18 | Formularium | Daftar obat yang tersedia di klinik |

**Fitur Umum Semua Master Data:**
- List dengan search, filter, sort, pagination
- Create / Edit / Delete (soft delete)
- Import dari Excel (maatwebsite)
- Export ke Excel (maatwebsite)
- Export ke PDF (dompdf)
- Blameable (kuroragi) — tercatat siapa yang buat/ubah/hapus

---

### 8. REG — Pendaftaran & Antrian

**Deskripsi:** Modul pendaftaran pasien dan manajemen antrian.

**Sub-modul:**

#### REG.1 Data Pasien
- Form lengkap data pasien:
  - No. Rekam Medis (auto-generate)
  - NIK
  - Nama lengkap
  - Jenis kelamin
  - Tempat & tanggal lahir
  - Golongan darah
  - Alamat lengkap
  - No. HP
  - Email (opsional)
  - Pekerjaan
  - Pendidikan
  - Status perkawinan
  - Agama
  - Nama penanggung jawab / wali
  - Hubungan dengan pasien
  - No. HP penanggung jawab
  - Foto pasien (opsional)
  - No. BPJS (jika ada)
  - No. Asuransi (jika ada)
  - Riwayat alergi
  - Riwayat penyakit

#### REG.2 Pendaftaran Kunjungan
- Pilih pasien (search by nama/no RM/NIK)
- Pilih tanggal kunjungan
- Pilih poli / dokter
- Pilih tipe pasien (umum/BPJS/asuransi)
- Pilih penjamin (jika asuransi)
- Generate nomor antrian
- Cetak kartu antrian (PDF)

#### REG.3 Monitor Antrian
- Tampilan antrian real-time per poli
- Status: Menunggu → Triase → Pemeriksaan → Apotek → Kasir → Selesai
- Estimasi waktu tunggu
- Panggil antrian berikutnya
- Display antrian (untuk TV/monitor ruang tunggu) — halaman khusus full-screen

---

### 9. EMR — Rekam Medis Elektronik

**Deskripsi:** Pencatatan medis lengkap mengikuti standar rekam medis.

**Sub-modul (dalam satu halaman kunjungan):**

#### EMR.1 Triase & Vital Sign
- Tekanan darah (systolic/diastolic mmHg)
- Suhu tubuh (°C)
- Nadi (x/menit)
- Pernapasan (x/menit)
- SpO2 (%)
- Berat badan (kg)
- Tinggi badan (cm)
- BMI (auto-calculate)
- Skala nyeri (0-10)
- Level triase (emergency/urgent/normal)
- Catatan perawat

#### EMR.2 Anamnesa (Subjective)
- Keluhan utama
- Riwayat penyakit sekarang (onset, lokasi, durasi, karakter, aggravating/relieving factors)
- Riwayat penyakit dahulu
- Riwayat penyakit keluarga
- Riwayat alergi (obat, makanan, lainnya)
- Riwayat pengobatan saat ini
- Riwayat sosial (merokok, alkohol, aktivitas)
- Review of Systems (per-sistem organ)

#### EMR.3 Pemeriksaan Fisik (Objective)
- Keadaan umum
- Kesadaran (GCS)
- Head to toe:
  - Kepala
  - Mata
  - THT (Telinga, Hidung, Tenggorokan)
  - Leher
  - Thorax/Dada
  - Abdomen/Perut
  - Ekstremitas atas
  - Ekstremitas bawah
  - Kulit
  - Neurologis
- Catatan pemeriksaan fisik lainnya

#### EMR.4 Pemeriksaan Penunjang
- Pilih jenis pemeriksaan (lab, radiologi, dll)
- Input hasil pemeriksaan
- Upload file hasil (foto/PDF)
- Nilai normal sebagai referensi
- Interpretasi dokter

#### EMR.5 Diagnosa (Assessment)
- Diagnosa utama: pilih dari ICD-10 (searchable)
- Diagnosa sekunder: multiple entry
- Diagnosa keperawatan (opsional)
- Catatan diagnosa

#### EMR.6 Treatment / Tindakan (Plan)
- Pilih tindakan dari master data (multiple)
- Setiap tindakan: otomatis muncul tarif
- Pilih BHP yang digunakan (dari stok)
- Catatan tindakan
- Dokter pelaksana
- Perawat pendamping

#### EMR.7 Resep / Prescription
- Pilih obat dari formularium (searchable)
- Dosis
- Frekuensi (misal: 3x1)
- Durasi (hari)
- Aturan pakai (sebelum/sesudah makan)
- Jumlah (auto-calculate dari frekuensi × durasi)
- Tipe resep: obat jadi / racikan
- Untuk racikan: komposisi obat + takaran
- Catatan khusus untuk apoteker
- Tombol kirim ke apotek

#### EMR.8 Edukasi Pasien
- Isi edukasi yang diberikan
- Materi edukasi
- Instruksi pulang
- Diet / pantangan
- Aktivitas yang boleh/tidak boleh
- Jadwal kontrol berikutnya

#### EMR.9 Surat Medis
- Surat Keterangan Sakit
- Surat Keterangan Sehat
- Surat Rujukan
- Surat Keterangan Medis
- Template-based, auto-fill dari data kunjungan
- Generate PDF (dompdf)

#### EMR.10 Resume Medis
- Auto-generate dari semua data di atas
- Ringkasan SOAP (Subjective, Objective, Assessment, Plan)
- Cetak resume (PDF)

---

### 10. PHAR — Farmasi / Apotek

**Deskripsi:** Manajemen lengkap farmasi klinik.

**Sub-modul:**

#### PHAR.1 Antrian Resep
- List resep masuk dari dokter
- Status: Baru → Disiapkan → Diverifikasi → Diserahkan
- Detail resep + data pasien
- Alert interaksi obat (basic)
- Alert alergi pasien

#### PHAR.2 Dispensing
- Verifikasi resep (apoteker)
- Siapkan obat (asisten apoteker)
- Cek stok otomatis
- Kurangi stok saat dispensing
- Label obat (cetak)
- Penyerahan obat + KIE
- Tandatangan digital penerima

#### PHAR.3 Stok Obat
- Dashboard stok real-time
- Alert stok minimum (configurable threshold)
- Alert obat expired (30/60/90 hari)
- Kartu stok per item
- Stok per gudang / per lokasi penyimpanan

#### PHAR.4 Penerimaan Barang
- Buat Purchase Order (PO)
- Terima barang dari supplier
- Input: no faktur, tanggal, expiry date per batch
- Verifikasi qty & kualitas
- Update stok
- Auto-jurnal: Debit Persediaan, Kredit Utang/Kas

#### PHAR.5 Stok Opname
- Pilih periode & item
- Input qty fisik
- Sistem hitung selisih
- Approval adjustment
- Auto-jurnal penyesuaian

#### PHAR.6 Retur Supplier
- Pilih item retur dari penerimaan
- Alasan retur
- Update stok
- Auto-jurnal retur

#### PHAR.7 Mutasi Stok
- Transfer stok antar lokasi/gudang
- Pencatatan mutasi
- History mutasi

---

### 11. BILL — Billing & Pembayaran

**Deskripsi:** Pengelolaan tagihan dan pembayaran pasien.

**Sub-modul:**

#### BILL.1 Generate Invoice
- Auto-collect dari kunjungan:
  - Biaya registrasi/administrasi
  - Biaya konsultasi dokter
  - Biaya tindakan medis (dari treatment)
  - Biaya BHP (dari treatment)
  - Biaya obat (dari resep)
  - Biaya pemeriksaan penunjang (lab, dll)
- Tampilkan rincian per item
- Sub-total per kategori
- Diskon (per item atau total)
- PPN (configurable)
- Grand total
- Nomor invoice (auto-generate, prefix configurable)

#### BILL.2 Pembayaran
- Pilih metode pembayaran
- Input nominal dibayar
- Hitung kembalian (jika cash)
- Pembayaran parsial (jika diizinkan setting)
- Cetak kwitansi / invoice (PDF — dompdf)

#### BILL.3 Piutang
- List invoice belum lunas
- Aging report (jatuh tempo)
- Pembayaran cicilan
- History pembayaran per invoice

#### BILL.4 Void & Refund
- Void invoice (hanya owner)
- Refund sebagian/penuh (hanya owner)
- Alasan void/refund wajib diisi
- Auto-jurnal reversal

---

### 12. ACC — Akuntansi

**Deskripsi:** Sistem akuntansi terintegrasi. Detail lengkap di `05-ACCOUNTING-SYSTEM.md`.

**Sub-modul:**

#### ACC.1 Chart of Accounts (CoA)
#### ACC.2 Jurnal Umum
#### ACC.3 Jurnal Otomatis
#### ACC.4 Buku Besar
#### ACC.5 Neraca Saldo
#### ACC.6 Jurnal Penyesuaian
#### ACC.7 Neraca Saldo Setelah Penyesuaian
#### ACC.8 Laporan Laba Rugi
#### ACC.9 Laporan Neraca (Posisi Keuangan)
#### ACC.10 Laporan Arus Kas
#### ACC.11 Tutup Periode

---

### 13. RPT — Laporan

**Deskripsi:** Modul laporan komprehensif dengan export PDF (dompdf) dan Excel (maatwebsite).

**Sub-modul:**

#### RPT.1 Laporan Pasien
- Daftar pasien baru per periode
- Daftar kunjungan per periode
- Kunjungan per poli / per dokter
- Statistik pasien (jenis kelamin, usia, kategori)

#### RPT.2 Laporan Medis
- 10 diagnosa terbanyak
- 10 tindakan terbanyak
- 10 obat terbanyak diresepkan
- Laporan morbiditas
- Laporan kunjungan per diagnosa

#### RPT.3 Laporan Farmasi
- Stok obat terkini
- Pergerakan stok per periode
- Obat mendekati expired
- Obat terlaris
- Laporan pembelian per supplier
- Laporan stok opname

#### RPT.4 Laporan Keuangan
- Laporan pendapatan harian/bulanan
- Laporan pendapatan per kategori layanan
- Laporan pendapatan per dokter
- Laporan piutang
- Laporan hutang
- Rekapitulasi pembayaran per metode
- Dan semua laporan akuntansi (lihat modul ACC)

#### RPT.5 Laporan Operasional
- Jumlah kunjungan per jam/hari
- Rata-rata waktu pelayanan
- Utilisasi dokter
- Utilisasi ruangan

**Format Export:**
- PDF (dompdf) — untuk cetak dan arsip
- Excel (maatwebsite) — untuk analisis lanjutan
- On-screen (livewire table) — untuk akses cepat

---

### 14. SUB — Subscription & Billing Platform

**Deskripsi:** Sistem langganan dan pembayaran platform. Detail di `07-SUBSCRIPTION-BILLING.md`.

---

### 15. SET — Pengaturan Sistem

**Deskripsi:** Konfigurasi aplikasi per klinik.

**Sub-modul:**

#### SET.1 Pengaturan Umum
- Info klinik (delegasi ke modul CLIN)
- Zona waktu
- Bahasa
- Format tanggal
- Mata uang

#### SET.2 Pengaturan Nomor Otomatis
- Format nomor rekam medis (misal: RM-{YYYY}{MM}-{auto})
- Format nomor invoice (misal: INV/{clinic_code}/{YYYY}/{auto})
- Format nomor antrian (misal: A-{auto} per poli)
- Format nomor PO

#### SET.3 Pengaturan Notifikasi
- Email reminder appointment
- Email reminder subscription
- Notifikasi stok minimum
- Notifikasi obat expired

#### SET.4 Pengaturan Fitur (Package-Based)
Config menu/fitur yang terlihat berdasarkan paket:
```php
// config/features.php per paket
'basic' => [
    'max_clinics' => 1,
    'pharmacy' => false,
    'accounting' => false,
    'inventory' => false,
    'max_users' => 10,
    'reports' => ['patient', 'basic-financial'],
],
'professional' => [
    'max_clinics' => 3,
    'pharmacy' => true,
    'accounting' => false,
    'inventory' => true,
    'max_users' => 30,
    'reports' => ['patient', 'medical', 'pharmacy', 'basic-financial'],
],
'premium' => [
    'max_clinics' => -1, // unlimited
    'pharmacy' => true,
    'accounting' => true,
    'inventory' => true,
    'max_users' => -1, // unlimited
    'reports' => ['all'],
],
```

#### SET.5 Pengaturan Tarif
- Biaya registrasi/admin default
- Markup obat (%)
- PPN (%)
- Diskon maksimal yang bisa diberikan kasir (%)

#### SET.6 Pengaturan Cetak
- Kop surat (header untuk PDF)
- Footer surat
- Logo pada cetakan
- Ukuran kertas default (A4/Letter/Thermal)

---

### 16. INV — Gudang & Inventaris

**Deskripsi:** Manajemen inventaris non-obat (alkes, supplies, aset).

**Sub-modul:**

#### INV.1 Kategori Barang
#### INV.2 Daftar Barang
#### INV.3 Penerimaan Barang
#### INV.4 Pengeluaran Barang
#### INV.5 Stok Opname
#### INV.6 Kartu Stok
#### INV.7 Laporan Inventaris
