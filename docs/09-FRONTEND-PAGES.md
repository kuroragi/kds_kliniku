# 09 — Frontend Pages & UI Description

## Layout System

### A. Layout: Guest (Public)
**File:** `resources/views/layouts/guest.blade.php`
**Digunakan oleh:** Landing page, login, register, reset password

```
┌─────────────────────────────────────────────────────────────────┐
│  NAVBAR                                                         │
│  [Logo KDS Kliniku]  Fitur  Paket  Tentang  FAQ  [Login] [Daftar]│
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                        {{ $slot }}                              │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  FOOTER                                                         │
│  Tentang | Kontak | Kebijakan Privasi | Syarat & Ketentuan      │
│  © 2026 KDS Kliniku. All rights reserved.                       │
└─────────────────────────────────────────────────────────────────┘
```

### B. Layout: App (Dashboard)
**File:** `resources/views/layouts/app.blade.php`
**Digunakan oleh:** Semua halaman setelah login

```
┌─────────────────────────────────────────────────────────────────┐
│  TOP BAR                                                        │
│  [☰ Toggle] [Logo] [Klinik: Klinik Sehat ▼] ... [🔔] [Avatar ▼]│
├──────────┬──────────────────────────────────────────────────────┤
│          │                                                      │
│ SIDEBAR  │   CONTENT AREA                                       │
│          │                                                      │
│ Dashboard│   ┌────────────────────────────────────────────┐     │
│ Pendaftar│   │  BREADCRUMB: Dashboard > Pendaftaran       │     │
│ Rekam Med│   │  PAGE TITLE: Daftar Kunjungan              │     │
│ Apotek   │   │  [+ Kunjungan Baru]  [Filter] [Export]      │     │
│ Billing  │   │                                             │     │
│ Akuntansi│   │  ┌─────────────────────────────────────┐    │     │
│ Laporan  │   │  │        TABLE / CONTENT              │    │     │
│ Master   │   │  │                                     │    │     │
│ Pengatur │   │  │                                     │    │     │
│          │   │  └─────────────────────────────────────┘    │     │
│          │   │  [Pagination]                               │     │
│          │   └────────────────────────────────────────────┘     │
│          │                                                      │
└──────────┴──────────────────────────────────────────────────────┘
```

### C. Layout: Super Admin
Sama seperti Layout App, tapi sidebar berbeda (menu super admin).

---

## Halaman Detail

### 1. Landing Page — Home

```
┌─────────────────────────────────────────┐
│              HERO SECTION               │
│                                         │
│   "Kelola Klinik Anda dengan Mudah"     │
│   Subtitle deskripsi singkat            │
│                                         │
│   [Mulai Gratis 14 Hari]  [Lihat Demo] │
│                                         │
│   Ilustrasi dashboard mockup            │
├─────────────────────────────────────────┤
│           TRUSTED BY SECTION            │
│   Logo klinik 1 | Logo 2 | Logo 3      │
├─────────────────────────────────────────┤
│           FEATURE HIGHLIGHTS            │
│                                         │
│  ┌──────┐  ┌──────┐  ┌──────┐         │
│  │🏥    │  │📋    │  │💊    │         │
│  │Rekam │  │Antrian│  │Apotek│         │
│  │Medis │  │Online │  │Terintegrasi│   │
│  │      │  │      │  │      │         │
│  └──────┘  └──────┘  └──────┘         │
│  ┌──────┐  ┌──────┐  ┌──────┐         │
│  │💰    │  │📊    │  │🔒    │         │
│  │Billing│  │Laporan│  │Aman &│         │
│  │Otomatis│ │Lengkap│  │Terenkripsi│   │
│  └──────┘  └──────┘  └──────┘         │
├─────────────────────────────────────────┤
│        HOW IT WORKS (3 STEPS)           │
│                                         │
│  1. Daftar & Pilih Paket               │
│  2. Setup Klinik Anda                  │
│  3. Mulai Kelola Operasional           │
├─────────────────────────────────────────┤
│            PRICING SECTION              │
│                                         │
│  ┌──────┐  ┌──────┐  ┌──────┐         │
│  │Basic │  │Profes-│  │Premium│         │
│  │299rb │  │sional │  │999rb  │         │
│  │/bulan│  │599rb  │  │/bulan │         │
│  │      │  │/bulan │  │       │         │
│  │[Pilih]│ │[Pilih]│  │[Pilih]│         │
│  └──────┘  └──────┘  └──────┘         │
├─────────────────────────────────────────┤
│          TESTIMONIAL SECTION            │
│                                         │
│  "Quote dari dr. Andi..." ★★★★★        │
│  "Quote dari Klinik Sehat..." ★★★★★    │
├─────────────────────────────────────────┤
│              FAQ SECTION                │
│  (Accordion)                            │
│  ▸ Apa itu KDS Kliniku?               │
│  ▸ Bagaimana cara berlangganan?        │
│  ▸ Apakah data saya aman?             │
│  ▸ Bisa import data dari sistem lama?  │
├─────────────────────────────────────────┤
│              CTA SECTION                │
│  "Siap Mengelola Klinik Lebih Baik?"   │
│  [Daftar Sekarang — Gratis 14 Hari]    │
└─────────────────────────────────────────┘
```

---

### 2. Login Page

```
┌─────────────────────────────────────────┐
│            CENTERED CARD                │
│                                         │
│           [Logo KDS Kliniku]            │
│           "Masuk ke akun Anda"          │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │ Email atau Username             │    │
│  │ [________________________]      │    │
│  │                                 │    │
│  │ Password                        │    │
│  │ [________________________] 👁   │    │
│  │                                 │    │
│  │ ☐ Ingat Saya    Lupa Password? │    │
│  │                                 │    │
│  │ [        MASUK          ]       │    │
│  │                                 │    │
│  │ ─── atau ───                    │    │
│  │                                 │    │
│  │ Belum punya akun? Daftar       │    │
│  └─────────────────────────────────┘    │
│                                         │
└─────────────────────────────────────────┘
```

---

### 3. Dashboard Owner

```
┌──────────────────────────────────────────────────────────────┐
│  SUBSCRIPTION BANNER (jika hampir habis)                     │
│  ⚠️ Langganan Anda berakhir dalam 7 hari. [Perpanjang]       │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  STAT CARDS (4 kolom)                                        │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │
│  │ 👥 45   │ │ 📋 12   │ │ 💰 15jt │ │ 👨‍⚕️ 5   │          │
│  │ Pasien  │ │ Kunjung │ │ Revenue │ │ Dokter  │          │
│  │ Hari ini│ │ Hari ini│ │ Hari ini│ │ Bertugas│          │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘          │
│                                                              │
│  CHARTS ROW                                                  │
│  ┌──────────────────────┐ ┌──────────────────────┐          │
│  │ 📈 Tren Kunjungan    │ │ 📊 Revenue Bulanan   │          │
│  │ (Line chart 30 hari) │ │ (Bar chart 12 bulan) │          │
│  │                      │ │                      │          │
│  └──────────────────────┘ └──────────────────────┘          │
│                                                              │
│  INFO PANELS                                                 │
│  ┌──────────────────────┐ ┌──────────────────────┐          │
│  │ 🏆 Top 5 Diagnosa    │ │ 💊 Stok Obat Menipis │          │
│  │ 1. ISPA (25)         │ │ ⚠️ Amoxicillin (5)   │          │
│  │ 2. Gastritis (18)    │ │ ⚠️ Paracetamol (8)   │          │
│  │ 3. Hipertensi (15)   │ │ 🔴 Omeprazole (2)    │          │
│  │ 4. Diabetes (12)     │ │ ⚠️ Cetirizine (9)    │          │
│  │ 5. Dermatitis (10)   │ │                      │          │
│  └──────────────────────┘ └──────────────────────┘          │
│                                                              │
│  ┌──────────────────────┐ ┌──────────────────────┐          │
│  │ 🥧 Sumber Pendapatan │ │ 📅 Aktivitas Terkini │          │
│  │ (Pie chart)          │ │ • 14:30 Pembayaran   │          │
│  │  Konsultasi 25%      │ │   INV-001 Rp 350.000 │          │
│  │  Tindakan 35%        │ │ • 14:15 Resep #045   │          │
│  │  Obat 30%            │ │   dispensed           │          │
│  │  Lainnya 10%         │ │ • 14:00 Pasien baru  │          │
│  └──────────────────────┘ └──────────────────────┘          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

### 4. Dashboard Dokter (Sederhana)

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  STAT CARDS                                                  │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐        │
│  │ 📋 8 Pasien  │ │ ⏳ 3 Menunggu│ │ ✅ 5 Selesai │        │
│  │ Hari ini     │ │              │ │              │        │
│  └──────────────┘ └──────────────┘ └──────────────┘        │
│                                                              │
│  ANTRIAN PASIEN SAYA                                         │
│  ┌──────────────────────────────────────────────────┐       │
│  │ No │ Antrian│ Nama Pasien    │ Status   │ Aksi  │       │
│  ├────┼────────┼────────────────┼──────────┼───────┤       │
│  │ 1  │ A-005  │ Ahmad Sudirman │ ⏳Tunggu │[Periksa]│     │
│  │ 2  │ A-006  │ Siti Rahayu    │ ⏳Tunggu │[Periksa]│     │
│  │ 3  │ A-007  │ Budi Santoso   │ ⏳Tunggu │[Periksa]│     │
│  └──────────────────────────────────────────────────┘       │
│                                                              │
│  PASIEN SEDANG DIPERIKSA                                     │
│  ┌──────────────────────────────────────────────────┐       │
│  │ A-004 | Rina Wati | Mulai: 14:15                │       │
│  │ [Lanjutkan Pemeriksaan]                          │       │
│  └──────────────────────────────────────────────────┘       │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

### 5. Halaman Pemeriksaan (EMR) — Tabbed

```
┌──────────────────────────────────────────────────────────────┐
│  PATIENT INFO BAR                                            │
│  RM: RM-202604-001 | Ahmad Sudirman | L/45th | Umum          │
│  Alergi: Penisilin ⚠️                                        │
├──────────────────────────────────────────────────────────────┤
│  TABS                                                        │
│  [Vital Sign][Anamnesa][Pem.Fisik][Penunjang][Diagnosa]     │
│  [Treatment][Resep][Edukasi][Resume]                         │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  (Konten tab aktif)                                          │
│                                                              │
│  Contoh: Tab Vital Sign                                      │
│  ┌────────────────────┬────────────────────┐                │
│  │ Tekanan Darah      │ [120]/[80] mmHg    │                │
│  │ Suhu               │ [36.5] °C          │                │
│  │ Nadi               │ [80] x/menit       │                │
│  │ Pernapasan         │ [18] x/menit       │                │
│  │ SpO2               │ [98] %             │                │
│  │ Berat Badan        │ [65] kg            │                │
│  │ Tinggi Badan       │ [170] cm           │                │
│  │ BMI                │ 22.5 (Normal) ✅   │                │
│  │ Skala Nyeri        │ [3] /10            │                │
│  │ Level Triase       │ [Normal ▼]         │                │
│  │ Catatan Perawat    │ [_________________]│                │
│  └────────────────────┴────────────────────┘                │
│                                                              │
│  [Simpan & Lanjut ke Tab Berikutnya →]                       │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│  SIDEBAR KANAN (Collapsible): Riwayat Kunjungan Sebelumnya  │
│  • 15 Mar 2026: ISPA - dr. Ratna                            │
│  • 02 Feb 2026: Gastritis - dr. Ratna                       │
└──────────────────────────────────────────────────────────────┘
```

---

### 6. Halaman Apotek — Antrian Resep

```
┌──────────────────────────────────────────────────────────────┐
│  STAT CARDS                                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │ 📩 5     │ │ ⏳ 3     │ │ ✅ 12    │ │ ⚠️ 2     │      │
│  │ Resep    │ │ Sedang   │ │ Selesai  │ │ Stok     │      │
│  │ Baru     │ │ Disiapkan│ │ Hari ini │ │ Menipis  │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
│                                                              │
│  FILTER: [Semua ▼] [Hari ini ▼]                             │
│                                                              │
│  KANBAN VIEW (or Table View toggle)                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │  BARU    │ │ DISIAPKAN│ │TERVERIFI-│ │ DISERAH- │      │
│  │          │ │          │ │  KASI    │ │   KAN    │      │
│  │ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │      │
│  │ │Rx-045│ │ │ │Rx-043│ │ │ │Rx-042│ │ │ │Rx-041│ │      │
│  │ │Ahmad │ │ │ │Siti  │ │ │ │Budi  │ │ │ │Rina  │ │      │
│  │ │3 item│ │ │ │2 item│ │ │ │5 item│ │ │ │1 item│ │      │
│  │ └──────┘ │ │ └──────┘ │ │ └──────┘ │ │ └──────┘ │      │
│  │ ┌──────┐ │ │ ┌──────┐ │ │          │ │ ┌──────┐ │      │
│  │ │Rx-046│ │ │ │Rx-044│ │ │          │ │ │Rx-040│ │      │
│  │ │Dewi  │ │ │ │Rudi  │ │ │          │ │ │Yuni  │ │      │
│  │ │4 item│ │ │ │1 item│ │ │          │ │ │2 item│ │      │
│  │ └──────┘ │ │ └──────┘ │ │          │ │ └──────┘ │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

### 7. Halaman Kasir — Billing

```
┌──────────────────────────────────────────────────────────────┐
│  ANTRIAN PEMBAYARAN                                          │
│                                                              │
│  ┌──────────────────────────────────────────────────┐       │
│  │ No │ Invoice  │ Pasien        │ Total     │ Aksi │       │
│  ├────┼──────────┼───────────────┼───────────┼──────┤       │
│  │ 1  │ INV-0045 │ Ahmad Sudirman│ Rp 385.000│[Bayar]│      │
│  │ 2  │ INV-0046 │ Siti Rahayu   │ Rp 250.000│[Bayar]│      │
│  └──────────────────────────────────────────────────┘       │
│                                                              │
│  DETAIL INVOICE (saat klik Bayar)                            │
│  ┌──────────────────────────────────────────────────┐       │
│  │ Invoice: INV-0045                                │       │
│  │ Pasien: Ahmad Sudirman                           │       │
│  │ Dokter: dr. Ratna Sari                           │       │
│  ├──────────────────────────────────────────────────┤       │
│  │ Rincian:                                         │       │
│  │  Biaya Administrasi         Rp    25.000         │       │
│  │  Konsultasi Dokter Spesialis Rp   150.000        │       │
│  │  Nebulisasi NaCl            Rp    50.000         │       │
│  │  BHP: Masker nebulizer      Rp    15.000         │       │
│  │  Amoxicillin 500mg (15 tab) Rp    45.000         │       │
│  │  Paracetamol 500mg (9 tab)  Rp    18.000         │       │
│  │  Ambroxol 30mg (15 tab)     Rp    30.000         │       │
│  │  Loratadine 10mg (5 tab)    Rp    25.000         │       │
│  │ ─────────────────────────────────────            │       │
│  │  Subtotal                   Rp   358.000         │       │
│  │  Diskon                     Rp         0         │       │
│  │  PPN (0%)                   Rp         0         │       │
│  │ ═════════════════════════════════════            │       │
│  │  TOTAL                      Rp   358.000         │       │
│  ├──────────────────────────────────────────────────┤       │
│  │ Metode Pembayaran: [Cash ▼]                      │       │
│  │ Jumlah Bayar:      [400.000]                     │       │
│  │ Kembalian:          Rp 42.000                    │       │
│  │                                                  │       │
│  │ [Proses Pembayaran]  [Cetak Invoice]             │       │
│  └──────────────────────────────────────────────────┘       │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

### 8. Monitor Antrian (Display Mode)

Halaman full-screen untuk TV/monitor di ruang tunggu:

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│               KLINIK SEHAT SEJAHTERA                         │
│         Jl. Merdeka No. 123, Jakarta Selatan                 │
│                                                              │
│  ┌──────────── SEDANG DILAYANI ─────────────┐               │
│  │                                           │               │
│  │    POLI UMUM         │    POLI GIGI       │               │
│  │                      │                    │               │
│  │    A - 004            │    B - 002         │               │
│  │    (Ruang 1)         │    (Ruang 3)       │               │
│  │                      │                    │               │
│  └──────────────────────┴────────────────────┘               │
│                                                              │
│  ┌──────── ANTRIAN SELANJUTNYA ────────┐                    │
│  │                                      │                    │
│  │  Poli Umum:  A-005, A-006, A-007   │                    │
│  │  Poli Gigi:  B-003, B-004          │                    │
│  │                                      │                    │
│  └──────────────────────────────────────┘                    │
│                                                              │
│  🕐 14:35:22  |  Rabu, 2 April 2026                         │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

### 9. Sidebar Menu Structure

#### Owner / Admin View:
```
📊 Dashboard
📋 Pendaftaran
├── Data Pasien
├── Kunjungan Baru  
└── Monitor Antrian
🏥 Rekam Medis
├── Daftar Kunjungan
└── Riwayat Pasien
💊 Apotek *
├── Antrian Resep
├── Stok Obat
├── Purchase Order
├── Penerimaan Barang
├── Stok Opname
└── Retur Supplier
💰 Billing
├── Daftar Invoice
├── Pembayaran
└── Piutang
📒 Akuntansi *
├── Chart of Accounts
├── Jurnal Umum
├── Buku Besar
├── Neraca Saldo
├── Jurnal Penyesuaian
├── Laporan Laba Rugi
├── Neraca
├── Arus Kas
└── Periode Akuntansi
📈 Laporan
├── Laporan Pasien
├── Laporan Medis
├── Laporan Farmasi *
├── Laporan Keuangan
└── Laporan Pendapatan
📁 Master Data
├── Poli / Departemen
├── Tindakan
├── Diagnosa (ICD-10)
├── Obat & BHP
├── Satuan
├── Kategori Pasien
├── Asuransi
├── Supplier *
├── Metode Pembayaran
├── Ruangan
├── Jadwal Dokter
└── Template Surat
⚙️ Pengaturan
├── Profil Klinik
├── User Management
├── Pengaturan Umum
├── Nomor Otomatis
├── Pengaturan Tarif
└── Pengaturan Cetak
👤 Profil Saya

* = Hanya tampil jika paket mendukung
```

#### Dokter View:
```
📊 Dashboard
📋 Antrian Pasien
🏥 Rekam Medis
├── Daftar Kunjungan
└── Riwayat Pasien  
👤 Profil Saya
```

#### Front Office View:
```
📊 Dashboard
📋 Pendaftaran
├── Data Pasien
├── Kunjungan Baru
└── Monitor Antrian
👤 Profil Saya
```

#### Apoteker View:
```
📊 Dashboard
💊 Apotek
├── Antrian Resep
├── Stok Obat
├── Purchase Order
├── Penerimaan Barang
├── Stok Opname
└── Retur Supplier
📈 Laporan Farmasi
👤 Profil Saya
```

#### Kasir View:
```
📊 Dashboard
💰 Billing
├── Daftar Invoice
├── Pembayaran
└── Piutang
📈 Laporan Pendapatan
👤 Profil Saya
```

---

## UI/UX Guidelines

### Warna
- **Primary:** Blue (#3B82F6) — Profesional, trust
- **Secondary:** Teal (#14B8A6) — Kesehatan, medis
- **Success:** Green (#22C55E) — Selesai, lunas
- **Warning:** Amber (#F59E0B) — Alert, perhatian
- **Danger:** Red (#EF4444) — Error, kritis
- **Background:** Slate-50 (#F8FAFC) — Bersih
- **Sidebar:** White / Slate-800 (dark mode)

### Komponen UI
- **Table:** Striped, hover, responsive, sortable
- **Form:** Label di atas, inline validation, auto-save draft
- **Modal:** Untuk confirmasi hapus, detail cepat
- **Toast:** Untuk notifikasi sukses/error (3 detik auto-dismiss)
- **Loading:** Skeleton loader saat data loading
- **Empty state:** Ilustrasi + CTA saat data kosong

### Responsivitas
- Sidebar collapsible di mobile
- Table scroll horizontal di mobile
- Card layout di mobile (bukan table)
- Touch-friendly button size (min 44px)
