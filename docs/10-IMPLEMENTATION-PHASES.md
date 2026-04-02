# 10 — Tahapan Implementasi (Implementation Phases)

## Overview

Pengembangan dibagi dalam **6 fase** yang bersifat incremental. Setiap fase menghasilkan fitur yang bisa digunakan, sehingga bisa di-test dan di-review secara bertahap.

---

## Fase 1: Fondasi & Autentikasi

**Fokus:** Setup project, database, autentikasi, landing page statis

### Task List:

#### 1.1 Project Setup
- [x] Install Laravel 12
- [x] Install dependencies (livewire, spatie, dompdf, maatwebsite, kuroragi)
- [x] Setup vite + tailwind
- [ ] Setup `.env` (database, mail, app settings)
- [ ] Setup `config/app.php` (timezone Asia/Jakarta, locale id)

#### 1.2 Database Foundation
- [ ] Migration: update `users` table (tambah username, phone, is_active, last_login_at, last_login_ip)
- [ ] Migration: `packages`, `package_prices`
- [ ] Migration: `subscriptions`, `payments` (platform billing)
- [ ] Migration: `clinics`, `clinic_user`, `clinic_settings`
- [ ] Migration: `platform_settings`
- [ ] Seeder: roles & permissions (spatie)
- [ ] Seeder: packages & prices
- [ ] Seeder: super admin user
- [ ] Seeder: template clinic + template master data (basic)

#### 1.3 Model Foundation
- [ ] Model: User (update — tambah HasRoles, Blameable, relasi)
- [ ] Model: Package, PackagePrice
- [ ] Model: Subscription, Payment (platform)
- [ ] Model: Clinic, ClinicUser, ClinicSetting
- [ ] Model: PlatformSetting

#### 1.4 Auth System
- [ ] Livewire: Register (nama, email, username, phone, password)
- [ ] Livewire: Login (email/username + password)
- [ ] Livewire: ForgotPassword
- [ ] Livewire: ResetPassword
- [ ] Email verification flow
- [ ] Login logic: detect email vs username
- [ ] Middleware: RedirectIfAuthenticated (custom by role)

#### 1.5 Landing Page (Statis)
- [ ] Layout: guest (navbar, footer)
- [ ] Livewire: LandingPage (home)
- [ ] Livewire: Features
- [ ] Livewire: Pricing
- [ ] Livewire: About
- [ ] Livewire: Faq
- [ ] Livewire: Contact
- [ ] Livewire: PrivacyPolicy, Terms

#### 1.6 Subscription Flow
- [ ] Livewire: ChoosePackage
- [ ] Livewire: Checkout
- [ ] Livewire: PaymentInstruction
- [ ] Upload bukti transfer
- [ ] Livewire: PaymentStatus
- [ ] Middleware: CheckSubscription
- [ ] Middleware: CheckFeature

**Deliverables Fase 1:**
- Landing page publik berfungsi
- User bisa register, login (email/username), verify email
- User bisa pilih paket, checkout, upload bukti bayar
- Super admin bisa verifikasi pembayaran
- Subscription aktif setelah verified

---

## Fase 2: Clinic Setup & Master Data

**Fokus:** Setup klinik, template system, master data CRUD

### Task List:

#### 2.1 Clinic Management
- [ ] Layout: app (sidebar, topbar, breadcrumb)
- [ ] Livewire: SelectClinic (multi-klinik)
- [ ] Livewire: Clinic\Profile (view/edit profil klinik)
- [ ] Livewire: Clinic\Settings
- [ ] Middleware: CheckClinic (active clinic in session)
- [ ] Service: ClinicTemplateService (duplikasi template)
- [ ] Wizard: Setup klinik pertama (post-subscription)

#### 2.2 User Management
- [ ] Livewire: User\Index (list user klinik)
- [ ] Livewire: User\Create (tambah user + assign role)
- [ ] Livewire: User\Edit (edit user + role management)
- [ ] Livewire: Profile (user profil sendiri)

#### 2.3 Master Data — Migration
- [ ] Migration: `departments`
- [ ] Migration: `treatment_categories`, `treatments`
- [ ] Migration: `diagnosis_categories`, `diagnoses`
- [ ] Migration: `medicine_categories`, `medicines`
- [ ] Migration: `units`
- [ ] Migration: `patient_categories`
- [ ] Migration: `insurances`
- [ ] Migration: `suppliers`
- [ ] Migration: `payment_methods`
- [ ] Migration: `rooms`
- [ ] Migration: `doctor_schedules`
- [ ] Migration: `medical_letter_templates`

#### 2.4 Master Data — Model & Livewire
- [ ] Model untuk semua master data (dengan Blameable trait)
- [ ] Livewire CRUD untuk setiap master data:
  - Departments (Poli)
  - Treatment Categories & Treatments
  - Diagnosis Categories & Diagnoses (ICD-10)
  - Medicine Categories & Medicines
  - Units
  - Patient Categories
  - Insurances
  - Suppliers
  - Payment Methods
  - Rooms
  - Doctor Schedules
  - Medical Letter Templates
- [ ] Fitur search, filter, sort, pagination di setiap list
- [ ] Import Excel untuk master data (maatwebsite)
- [ ] Export Excel untuk master data (maatwebsite)
- [ ] Export PDF untuk master data (dompdf)

#### 2.5 Template Master Data Seeder
- [ ] Seeder: template departments (Poli Umum, Poli Gigi, Poli Anak, dll)
- [ ] Seeder: template treatment categories + treatments
- [ ] Seeder: template diagnoses (ICD-10 subset umum)
- [ ] Seeder: template medicine categories
- [ ] Seeder: template units
- [ ] Seeder: template patient categories
- [ ] Seeder: template payment methods
- [ ] Seeder: template CoA (Chart of Accounts)

**Deliverables Fase 2:**
- Owner bisa membuat klinik baru (dengan template auto-duplikasi)
- Owner bisa switch antar klinik
- Owner bisa edit profil klinik lengkap
- Master data CRUD semua berfungsi
- Import/export excel berfungsi
- User management berfungsi
- Role-based sidebar menu

---

## Fase 3: Pendaftaran, Rekam Medis & Pemeriksaan

**Fokus:** Core medical workflow dari registrasi sampai resume medis

### Task List:

#### 3.1 Pasien & Pendaftaran
- [ ] Migration: `patients`, `visits`, `queue_numbers`
- [ ] Model: Patient, Visit, QueueNumber
- [ ] Livewire: Registration\Patient\Index (list pasien)
- [ ] Livewire: Registration\Patient\Create (form lengkap)
- [ ] Livewire: Registration\Patient\Show (detail + riwayat)
- [ ] Livewire: Registration\Patient\Edit
- [ ] Livewire: Registration\Visit\Index (list kunjungan)
- [ ] Livewire: Registration\Visit\Create (form pendaftaran kunjungan)
- [ ] Auto-generate: nomor rekam medis
- [ ] Auto-generate: nomor antrian per poli per hari
- [ ] Cetak kartu antrian (PDF)

#### 3.2 Monitor Antrian
- [ ] Livewire: Registration\Queue\Monitor (staff view)
- [ ] Livewire: Registration\Queue\Display (TV/full-screen view)
- [ ] Real-time update via Livewire polling (atau events)
- [ ] Status transition buttons

#### 3.3 Rekam Medis & Pemeriksaan
- [ ] Migration: `vital_signs`, `anamneses`, `physical_examinations`
- [ ] Migration: `supporting_examinations`
- [ ] Migration: `visit_diagnoses`, `visit_treatments`, `visit_treatment_items`
- [ ] Migration: `prescriptions`, `prescription_items`, `prescription_compound_items`
- [ ] Migration: `patient_educations`, `medical_letters`
- [ ] Model untuk semua tabel di atas (dengan Blameable)
- [ ] Livewire: Emr\Index (list kunjungan untuk pemeriksaan)
- [ ] Livewire: Emr\Examination — MAIN PAGE (tabbed):
  - Tab 1: Vital Sign (perawat mengisi)
  - Tab 2: Anamnesa (dokter mengisi)
  - Tab 3: Pemeriksaan Fisik (dokter mengisi)
  - Tab 4: Pemeriksaan Penunjang (dokter, opsional)
  - Tab 5: Diagnosa (dokter, ICD-10 search)
  - Tab 6: Treatment (dokter, pilih tindakan + BHP)
  - Tab 7: Resep (dokter, resep jadi + racikan)
  - Tab 8: Edukasi (dokter)
  - Tab 9: Resume & Surat Medis (dokter)
- [ ] Livewire: Emr\PatientHistory (riwayat semua kunjungan)
- [ ] PDF: Resume medis (dompdf)
- [ ] PDF: Surat medis dari template (dompdf)
- [ ] Visit status transition logic

#### 3.4 Dashboard Role-Based
- [ ] Livewire: Dashboard (dispatch ke sub-component by role)
- [ ] Dashboard: Owner
- [ ] Dashboard: Dokter
- [ ] Dashboard: Perawat
- [ ] Dashboard: Front Office

**Deliverables Fase 3:**
- FO bisa mendaftarkan pasien & buat kunjungan
- Antrian real-time berfungsi (staff view + display view)
- Perawat bisa isi vital sign
- Dokter bisa menyelesaikan seluruh pemeriksaan (SOAP)
- Dokter bisa menulis resep (jadi & racikan)
- Dokter bisa cetak resume & surat medis (PDF)
- Dashboard per role berfungsi

---

## Fase 4: Farmasi & Billing

**Fokus:** Apotek (dispensing, stok) dan billing/pembayaran

### Task List:

#### 4.1 Farmasi
- [ ] Migration: `medicine_stocks`, `stock_movements`
- [ ] Migration: `purchase_orders`, `purchase_order_items`
- [ ] Migration: `goods_receipts`, `goods_receipt_items`
- [ ] Migration: `stock_opnames`, `stock_opname_items`
- [ ] Migration: `supplier_returns`, `supplier_return_items`
- [ ] Model untuk semua tabel farmasi (dengan Blameable)
- [ ] Livewire: Pharmacy\PrescriptionQueue (antrian resep — kanban/table)
- [ ] Livewire: Pharmacy\Dispensing (detail resep + dispensing flow)
- [ ] Livewire: Pharmacy\Stock\Index (dashboard stok real-time)
- [ ] Livewire: Pharmacy\PurchaseOrder\Index, Create
- [ ] Livewire: Pharmacy\GoodsReceipt\Index, Create
- [ ] Livewire: Pharmacy\StockOpname\Index, Create
- [ ] Livewire: Pharmacy\SupplierReturn\Index
- [ ] Stock movement tracking (masuk/keluar/adjustment)
- [ ] Alert: stok minimum, obat expired
- [ ] Dashboard: Apoteker

#### 4.2 Billing
- [ ] Migration: `invoices`, `invoice_items`, `invoice_payments`, `refunds`
- [ ] Model: Invoice, InvoiceItem, InvoicePayment, Refund
- [ ] Service: BillingService (auto-generate invoice dari visit)
- [ ] Livewire: Billing\Index (list invoice)
- [ ] Livewire: Billing\Invoice (detail invoice + generate)
- [ ] Livewire: Billing\Payment (form pembayaran)
- [ ] Livewire: Billing\Receivable (piutang)
- [ ] Auto-generate invoice dari:
  - Biaya admin/registrasi
  - Konsultasi
  - Tindakan (visit_treatments)
  - BHP (visit_treatment_items)
  - Obat (prescription_items)
  - Lab (supporting_examinations)
- [ ] Proses pembayaran (cash, debit, transfer)
- [ ] Diskon (per item / total)
- [ ] PPN (configurable)
- [ ] Cetak invoice/kwitansi (PDF — dompdf)
- [ ] Void invoice
- [ ] Refund
- [ ] Dashboard: Kasir

**Deliverables Fase 4:**
- Apotek bisa menerima & memproses resep
- Stok obat ter-manage (masuk, keluar, opname)
- PO & penerimaan barang berfungsi
- Invoice auto-generate dari kunjungan
- Kasir bisa proses pembayaran
- Cetak invoice/kwitansi PDF
- Dashboard apoteker & kasir berfungsi

---

## Fase 5: Akuntansi & Laporan

**Fokus:** Sistem akuntansi lengkap dan semua laporan

### Task List:

#### 5.1 Akuntansi Foundation
- [ ] Migration: `chart_of_accounts`, `accounting_periods`
- [ ] Migration: `journals`, `journal_entries`, `opening_balances`
- [ ] Model: ChartOfAccount, AccountingPeriod, Journal, JournalEntry, OpeningBalance
- [ ] Service: AccountingService
- [ ] Seeder: Default CoA dari template

#### 5.2 Auto-Journal (Event-Driven)
- [ ] Event: InvoicePaymentCreated → Journal pembayaran
- [ ] Event: GoodsReceiptCreated → Journal pembelian
- [ ] Event: PrescriptionDispensed → Journal HPP obat
- [ ] Event: VisitTreatmentItemCreated → Journal HPP BHP
- [ ] Event: StockOpnameApproved → Journal adjustment
- [ ] Event: InvoiceVoided → Journal reversal
- [ ] Event: RefundCompleted → Journal refund
- [ ] Event: SupplierReturnCompleted → Journal retur
- [ ] Activity log integration (kuroragi) untuk setiap jurnal

#### 5.3 Akuntansi UI
- [ ] Livewire: Accounting\ChartOfAccount\Index (tree view + CRUD)
- [ ] Livewire: Accounting\Journal\Index (list jurnal)
- [ ] Livewire: Accounting\Journal\Create (jurnal manual)
- [ ] Livewire: Accounting\Journal\Show (detail jurnal)
- [ ] Livewire: Accounting\Ledger (buku besar per akun)
- [ ] Livewire: Accounting\TrialBalance
- [ ] Livewire: Accounting\AdjustmentJournal
- [ ] Livewire: Accounting\IncomeStatement (laba rugi)
- [ ] Livewire: Accounting\BalanceSheet (neraca)
- [ ] Livewire: Accounting\CashFlow (arus kas)
- [ ] Livewire: Accounting\Period\Index (kelola periode)
- [ ] Tutup periode logic (transfer income/expense to retained earnings)
- [ ] Dashboard: Akuntan

#### 5.4 Laporan
- [ ] Livewire: Report\Patient
- [ ] Livewire: Report\Medical
- [ ] Livewire: Report\Pharmacy
- [ ] Livewire: Report\Financial
- [ ] Livewire: Report\Revenue
- [ ] PDF export semua laporan (dompdf)
  - Gunakan `GeneralHelper::convertDateToIndo()` untuk tanggal
  - Gunakan `GeneralHelper::getTerbilang()` untuk angka
  - Gunakan `GeneralHelper::getIndoDate()` untuk kop surat
- [ ] Excel export semua laporan (maatwebsite)

**Deliverables Fase 5:**
- Jurnal otomatis tercatat dari semua transaksi
- Buku besar, neraca saldo, laporan keuangan berfungsi
- Tutup periode berfungsi
- Semua laporan bisa dilihat on-screen, export PDF & Excel
- Helper kuroragi digunakan di seluruh laporan

---

## Fase 6: Super Admin Panel & Polish

**Fokus:** Panel super admin lengkap, optimasi, testing

### Task List:

#### 6.1 Super Admin Panel
- [ ] Layout: Super Admin (sidebar khusus)
- [ ] Livewire: SA\Dashboard (overview platform)
- [ ] Livewire: SA\Clinic\Index, Show (kelola klinik)
- [ ] Livewire: SA\User\Index, Show (kelola user platform)
- [ ] Livewire: SA\Package\Index, Create, Edit (kelola paket)
- [ ] Livewire: SA\Payment\Index, Show (verifikasi pembayaran)
- [ ] Livewire: SA\Template\Index, Manage (kelola template master)
- [ ] Livewire: SA\ActivityLog (dari kuroragi reader)
- [ ] Livewire: SA\Settings (pengaturan platform)
- [ ] Livewire: SA\Report\Index (laporan platform)

#### 6.2 Subscription Management
- [ ] Auto-reminder email (30/14/7/3/1 hari sebelum expired)
- [ ] Grace period logic
- [ ] Suspend after grace period
- [ ] Upgrade/downgrade paket
- [ ] Pro-rata calculation

#### 6.3 Polish & Optimization
- [ ] Test semua alur end-to-end
- [ ] Performance optimization (eager loading, index, cache)
- [ ] Mobile responsiveness check
- [ ] Security audit (XSS, CSRF, SQL injection, mass assignment)
- [ ] Activity log coverage check (kuroragi)
- [ ] Blameable coverage check (kuroragi)
- [ ] Error handling & user-friendly error messages
- [ ] Loading states & skeleton loaders
- [ ] Empty states dengan ilustrasi

#### 6.4 Testing
- [ ] Feature tests: auth flows
- [ ] Feature tests: subscription flows
- [ ] Feature tests: medical workflow
- [ ] Feature tests: billing & accounting
- [ ] Unit tests: AccountingService (jurnal otomatis)
- [ ] Unit tests: BillingService
- [ ] Unit tests: ClinicTemplateService

**Deliverables Fase 6:**
- Super admin panel lengkap berfungsi
- Subscription lifecycle lengkap (dari daftar sampai expired)
- Aplikasi ter-test dan ter-optimasi
- Siap untuk deployment/demo

---

## Ringkasan Fase

| Fase | Fokus | Prioritas |
|------|-------|-----------|
| 1 | Foundation, Auth, Landing, Subscription | 🔴 Critical |
| 2 | Clinic Setup, Master Data | 🔴 Critical |
| 3 | Pendaftaran, Rekam Medis, Pemeriksaan | 🔴 Critical |
| 4 | Farmasi, Billing & Pembayaran | 🟡 High |
| 5 | Akuntansi & Laporan | 🟡 High |
| 6 | Super Admin Panel & Polish | 🟢 Medium |

---

## Teknologi Per Fase

| Teknologi | Fase Pertama Digunakan |
|-----------|----------------------|
| Laravel 12 | Fase 1 |
| Livewire 4 | Fase 1 |
| Tailwind CSS | Fase 1 |
| Spatie Permission | Fase 1 (seeder) |
| Kuroragi Blameable | Fase 2 (semua model) |
| Kuroragi Activity Log | Fase 3 (transaksi bisnis) |
| Kuroragi Helper | Fase 5 (laporan) |
| Maatwebsite Excel | Fase 2 (master data import/export) |
| DomPDF | Fase 3 (resume medis, surat) |
