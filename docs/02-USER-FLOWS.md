# 02 — User Flows

## A. Alur Registrasi Pemilik Klinik (Owner)

```
[Landing Page]
    │
    ▼
[Klik "Daftar"]
    │
    ▼
[Form Registrasi]
  - Nama lengkap
  - Email
  - Username
  - No. HP
  - Password & konfirmasi
    │
    ▼
[Email Verifikasi Terkirim]
    │
    ▼
[Klik Link Verifikasi → Email Terverifikasi]
    │
    ▼
[Redirect ke Landing Page → Login]
    │
    ▼
[Halaman Pilih Paket]
  - Basic / Professional / Premium
  - Lihat fitur per paket
    │
    ▼
[Pilih Durasi Langganan]
  - 1 bulan / 3 bulan / 6 bulan / 12 bulan
  - Tampilkan total biaya + diskon (jika ada)
    │
    ▼
[Pilih Metode Pembayaran]
  - Transfer Bank (manual confirm)
  - E-Wallet (future)
  - Virtual Account (future)
    │
    ▼
[Konfirmasi Pembayaran]
  - Upload bukti transfer (jika manual)
  - Atau auto-confirm (jika payment gateway)
    │
    ▼
[Super Admin Verifikasi Pembayaran] (jika manual)
    │
    ▼
[Subscription Aktif]
    │
    ▼
[Redirect ke Dashboard Owner]
    │
    ▼
[Wizard: Tambah Klinik Pertama]
  - Nama klinik
  - Alamat lengkap
  - No. Telepon
  - Email klinik
  - NPWP
  - Nomor izin praktek
  - Nama pemilik / penanggung jawab
  - Logo klinik (opsional)
    │
    ▼
[Sistem Menduplikasi Template Master Data → Klinik Baru]
  - CoA (Chart of Accounts)
  - Kategori tindakan
  - Kategori obat
  - Satuan
  - Jenis pembayaran
  - Template tarif
  - dll.
    │
    ▼
[Dashboard Owner — Klinik Siap Digunakan]
```

---

## B. Alur Login

```
[Halaman Login]
  - Input: Email ATAU Username
  - Input: Password
  - Checkbox: Remember Me
  - Link: Lupa Password
    │
    ├─── [Autentikasi Gagal] → Tampilkan error, kembali ke form
    │
    ▼
[Autentikasi Berhasil]
    │
    ├─── [Super Admin] → Redirect ke /super-admin/dashboard
    │
    ├─── [Owner dengan 1 klinik] → Set active clinic → /dashboard
    │
    ├─── [Owner dengan >1 klinik] → /select-clinic → Pilih klinik → /dashboard
    │
    └─── [Staff Klinik] → Set active clinic → /dashboard
```

### Login Logic
```
1. Terima input field "identity" (bisa email/username)
2. Cek apakah identity mengandung @ → query by email
   Jika tidak → query by username
3. Attempt login dengan password
4. Jika berhasil:
   a. Cek email_verified_at (harus terverifikasi)
   b. Cek is_active (harus aktif)
   c. Cek subscription status (untuk owner)
   d. Set session: active_clinic_id
5. Redirect berdasarkan role
```

---

## C. Alur Pasien Datang (Kunjungan Rawat Jalan)

Ini adalah alur utama operasional klinik:

```
FRONT OFFICE                PERAWAT              DOKTER                APOTEK               KASIR
──────────────────────────────────────────────────────────────────────────────────────────────────────

[1. Pendaftaran]
  - Pasien baru: isi form      
  - Pasien lama: cari data    
  - Pilih poli/dokter          
  - Pilih tipe pasien          
    (umum/asuransi/BPJS)       
  - Buat nomor antrian         
        │                      
        ▼                      
[2. Antrian Terdaftar]         
  - Status: MENUNGGU           
        │                      
        ▼                      
                         [3. Triase/Vital Sign]
                           - Tekanan darah
                           - Suhu tubuh
                           - Nadi
                           - Pernapasan
                           - Berat badan
                           - Tinggi badan
                           - Keluhan awal
                           - Status: TRIASE SELESAI
                                │
                                ▼
                                          [4. Anamnesa]
                                            - Keluhan utama
                                            - Riwayat penyakit sekarang
                                            - Riwayat penyakit dahulu
                                            - Riwayat penyakit keluarga
                                            - Riwayat alergi
                                            - Riwayat pengobatan
                                            - Riwayat sosial
                                            - Status: ANAMNESA SELESAI
                                                │
                                                ▼
                                          [5. Pemeriksaan Fisik]
                                            - Head to toe examination
                                            - Pemeriksaan per-sistem
                                            - Status: PEMERIKSAAN SELESAI
                                                │
                                                ▼
                                          [6. Pemeriksaan Penunjang]
                                            (opsional)
                                            - Lab darah
                                            - Rontgen
                                            - USG
                                            - EKG
                                            - dll
                                            - Status: PENUNJANG SELESAI
                                                │
                                                ▼
                                          [7. Diagnosa]
                                            - Diagnosa utama (ICD-10)
                                            - Diagnosa sekunder (ICD-10)
                                            - Diagnosa keperawatan
                                            - Status: DIAGNOSA SELESAI
                                                │
                                                ▼
                                          [8. Treatment / Tindakan]
                                            - Pilih tindakan medis
                                            - Pilih BHP (Bahan Habis Pakai)
                                            - Catatan tindakan
                                            - Harga otomatis terisi
                                            - Status: TREATMENT SELESAI
                                                │
                                                ▼
                                          [9. Resep / Prescription]
                                            - Pilih obat dari formularium
                                            - Dosis, frekuensi, durasi
                                            - Aturan pakai
                                            - Racikan (jika perlu)
                                            - Status: RESEP DITULIS
                                                │
                                                ▼
                                          [10. Edukasi Pasien]
                                            - Catatan edukasi
                                            - Instruksi pulang
                                            - Jadwal kontrol
                                                │
                                                ▼
                                          [11. Resume Medis]
                                            - Ringkasan kunjungan
                                            - Surat medis (opsional):
                                              • Surat sakit
                                              • Surat rujukan
                                              • Surat keterangan sehat
                                            - Status: SELESAI PEMERIKSAAN
                                                │
                                                ▼
                                                                   [12. Antrian Apotek]
                                                                     - Verifikasi resep
                                                                     - Cek interaksi obat
                                                                     - Cek stok
                                                                     - Siapkan obat
                                                                     - Label & kemasan
                                                                     - Penyerahan obat
                                                                     - KIE (Komunikasi,
                                                                       Informasi, Edukasi)
                                                                     - Status: OBAT DISERAHKAN
                                                                          │
                                                                          ▼
                                                                                          [13. Billing]
                                                                                            AUTO-GENERATE:
                                                                                            - Biaya konsultasi
                                                                                            - Biaya tindakan
                                                                                            - Biaya BHP
                                                                                            - Biaya obat
                                                                                            - Biaya lab (jika ada)
                                                                                            - Biaya admin
                                                                                            ─────────────
                                                                                            TOTAL TAGIHAN
                                                                                                │
                                                                                                ▼
                                                                                          [14. Pembayaran]
                                                                                            - Cash / Debit / Transfer
                                                                                            - Diskon (jika approve)
                                                                                            - Cetak kwitansi
                                                                                            - Status: LUNAS
                                                                                                │
                                                                                                ▼
                                                                                          [15. Jurnal Otomatis]
                                                                                            AUTO-RECORD:
                                                                                            - Debit: Kas/Bank
                                                                                            - Kredit: Pendapatan Jasa
                                                                                            - Kredit: Pendapatan Obat
                                                                                            - dll
                                                                                                │
                                                                                                ▼
                                                                                          [SELESAI]
```

---

## D. Alur Manajemen Apotek

```
[Stok Management]
    │
    ├── [Penerimaan Barang]
    │     - Input PO (Purchase Order)
    │     - Terima barang dari supplier
    │     - Verifikasi qty & kualitas
    │     - Update stok
    │     - Jurnal otomatis: Debit Persediaan, Kredit Utang/Kas
    │
    ├── [Dispensing dari Resep]
    │     - Antrian dari dokter
    │     - Verifikasi resep
    │     - Siapkan obat
    │     - Kurangi stok
    │     - Serahkan ke pasien
    │
    ├── [Stok Opname]
    │     - Hitung fisik stok
    │     - Bandingkan dengan sistem
    │     - Adjustment (selisih)
    │     - Jurnal adjustment
    │
    ├── [Retur ke Supplier]
    │     - Pilih item retur
    │     - Alasan retur
    │     - Kurangi stok
    │     - Jurnal retur
    │
    └── [Expired Management]
          - Alert obat mendekati expired
          - Proses pemusnahan
          - Berita acara pemusnahan
          - Jurnal pemusnahan
```

---

## E. Alur Manajemen Langganan (Owner)

```
[Dashboard Owner]
    │
    ├── [Subscription Aktif]
    │     - Lihat paket saat ini
    │     - Lihat tanggal berakhir
    │     - Upgrade/downgrade paket
    │     - Perpanjang langganan
    │
    ├── [Subscription Hampir Habis]
    │     - Notifikasi 30/14/7/3/1 hari sebelum
    │     - Email reminder otomatis
    │     - Banner di dashboard
    │
    ├── [Subscription Expired]
    │     - Grace period 7 hari
    │     - Akses read-only selama grace period
    │     - Setelah grace period: akses ditutup
    │     - Data tetap tersimpan 90 hari
    │
    └── [Tambah Klinik Baru]
          - Hanya jika paket mengizinkan
          - Form data klinik
          - Duplikasi template master data
          - Klinik baru aktif
```

---

## F. Alur Switch Klinik (Owner Multi-Klinik)

```
[Header Navbar]
    │
    ▼
[Dropdown Pilih Klinik]
  - Klinik A ← (aktif)
  - Klinik B
  - + Tambah Klinik Baru
    │
    ▼
[Pilih Klinik B]
    │
    ▼
[Session: active_clinic_id = klinik_b_id]
    │
    ▼
[Refresh Dashboard → Data Klinik B]
```

---

## G. Alur Super Admin

```
[Super Admin Dashboard]
    │
    ├── [Kelola Klinik]
    │     - List semua klinik terdaftar
    │     - Detail klinik
    │     - Suspend / Activate klinik
    │
    ├── [Kelola Subscription]
    │     - Verifikasi pembayaran manual
    │     - Extend/terminate subscription
    │     - Lihat history pembayaran
    │
    ├── [Kelola Template]
    │     - Manage template master data
    │     - Template CoA
    │     - Template tindakan
    │     - Template obat
    │
    ├── [Kelola Paket]
    │     - CRUD paket langganan
    │     - Atur fitur per paket
    │     - Atur harga & durasi
    │
    ├── [Activity Log]
    │     - Monitor aktivitas seluruh sistem
    │     - Filter by klinik, user, tanggal
    │     - (menggunakan kuroragi activity logger)
    │
    └── [Laporan Platform]
          - Total klinik aktif
          - Revenue platform
          - User statistics
          - Growth metrics
```
