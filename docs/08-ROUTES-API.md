# 08 — Routes & Controller Planning

## Route Groups

Semua route menggunakan Livewire full-page component. Controller digunakan minimal, hanya untuk redirect/logic yang tidak fit di Livewire.

---

## A. Public Routes (No Auth)

```php
// Landing Page (Statis)
Route::get('/', LandingPage::class)->name('home');
Route::get('/fitur', Features::class)->name('features');
Route::get('/paket', Pricing::class)->name('pricing');
Route::get('/tentang', About::class)->name('about');
Route::get('/faq', Faq::class)->name('faq');
Route::get('/kontak', Contact::class)->name('contact');
Route::get('/kebijakan-privasi', PrivacyPolicy::class)->name('privacy');
Route::get('/syarat-ketentuan', Terms::class)->name('terms');

// Auth
Route::get('/login', Login::class)->name('login');
Route::get('/register', Register::class)->name('register');
Route::get('/lupa-password', ForgotPassword::class)->name('password.request');
Route::get('/reset-password/{token}', ResetPassword::class)->name('password.reset');
Route::get('/verifikasi-email', EmailVerification::class)->name('verification.notice');
Route::get('/verifikasi-email/{id}/{hash}', [EmailVerificationController::class, 'verify'])
    ->name('verification.verify');
Route::post('/logout', [AuthController::class, 'logout'])->name('logout');
```

---

## B. Subscription Routes (Auth, No Active Subscription Required)

```php
Route::middleware(['auth', 'verified'])->prefix('subscription')->name('subscription.')->group(function () {
    Route::get('/pilih-paket', ChoosePackage::class)->name('choose');
    Route::get('/checkout/{package}', Checkout::class)->name('checkout');
    Route::get('/pembayaran/{subscription}', PaymentInstruction::class)->name('payment');
    Route::post('/upload-bukti/{subscription}', [PaymentController::class, 'uploadProof'])->name('upload-proof');
    Route::get('/status/{subscription}', PaymentStatus::class)->name('status');
    Route::get('/expired', SubscriptionExpired::class)->name('expired');
});
```

---

## C. Clinic Selection (Auth + Subscription)

```php
Route::middleware(['auth', 'verified', 'check.subscription'])->group(function () {
    Route::get('/pilih-klinik', SelectClinic::class)->name('select-clinic');
    Route::post('/set-klinik/{clinic}', [ClinicController::class, 'setActive'])->name('set-clinic');
});
```

---

## D. Super Admin Routes

```php
Route::middleware(['auth', 'role:super-admin'])
    ->prefix('super-admin')
    ->name('super-admin.')
    ->group(function () {

    // Dashboard
    Route::get('/dashboard', SA\Dashboard::class)->name('dashboard');

    // Manajemen Klinik
    Route::get('/klinik', SA\Clinic\Index::class)->name('clinics.index');
    Route::get('/klinik/{clinic}', SA\Clinic\Show::class)->name('clinics.show');

    // Manajemen User
    Route::get('/users', SA\User\Index::class)->name('users.index');
    Route::get('/users/{user}', SA\User\Show::class)->name('users.show');

    // Manajemen Paket
    Route::get('/paket', SA\Package\Index::class)->name('packages.index');
    Route::get('/paket/buat', SA\Package\Create::class)->name('packages.create');
    Route::get('/paket/{package}/edit', SA\Package\Edit::class)->name('packages.edit');

    // Verifikasi Pembayaran
    Route::get('/pembayaran', SA\Payment\Index::class)->name('payments.index');
    Route::get('/pembayaran/{payment}', SA\Payment\Show::class)->name('payments.show');

    // Template Master Data
    Route::get('/template', SA\Template\Index::class)->name('templates.index');
    Route::get('/template/{type}', SA\Template\Manage::class)->name('templates.manage');

    // Activity Log
    Route::get('/activity-log', SA\ActivityLog::class)->name('activity-log');

    // Pengaturan Platform
    Route::get('/pengaturan', SA\Settings::class)->name('settings');

    // Laporan Platform
    Route::get('/laporan', SA\Report\Index::class)->name('reports.index');
});
```

---

## E. Clinic Routes (Auth + Subscription + Active Clinic)

```php
Route::middleware(['auth', 'verified', 'check.subscription', 'check.clinic'])
    ->prefix('app')
    ->name('app.')
    ->group(function () {

    // ─── Dashboard ───
    Route::get('/dashboard', Dashboard::class)->name('dashboard');

    // ─── Profil Klinik ───
    Route::get('/klinik/profil', Clinic\Profile::class)
        ->name('clinic.profile')
        ->middleware('permission:clinic.view');
    Route::get('/klinik/pengaturan', Clinic\Settings::class)
        ->name('clinic.settings')
        ->middleware('permission:clinic.settings');

    // ─── User Management ───
    Route::get('/users', User\Index::class)
        ->name('users.index')
        ->middleware('permission:clinic.manage-users');
    Route::get('/users/buat', User\Create::class)
        ->name('users.create')
        ->middleware('permission:clinic.manage-users');
    Route::get('/users/{user}/edit', User\Edit::class)
        ->name('users.edit')
        ->middleware('permission:clinic.manage-users');

    // ─── Master Data ───
    Route::prefix('master')->name('master.')->middleware('permission:master.view')->group(function () {
        Route::get('/poli', Master\Department\Index::class)->name('departments.index');
        Route::get('/kategori-tindakan', Master\TreatmentCategory\Index::class)->name('treatment-categories.index');
        Route::get('/tindakan', Master\Treatment\Index::class)->name('treatments.index');
        Route::get('/kategori-diagnosa', Master\DiagnosisCategory\Index::class)->name('diagnosis-categories.index');
        Route::get('/diagnosa', Master\Diagnosis\Index::class)->name('diagnoses.index');
        Route::get('/kategori-obat', Master\MedicineCategory\Index::class)->name('medicine-categories.index');
        Route::get('/obat', Master\Medicine\Index::class)->name('medicines.index');
        Route::get('/satuan', Master\Unit\Index::class)->name('units.index');
        Route::get('/kategori-pasien', Master\PatientCategory\Index::class)->name('patient-categories.index');
        Route::get('/asuransi', Master\Insurance\Index::class)->name('insurances.index');
        Route::get('/supplier', Master\Supplier\Index::class)->name('suppliers.index');
        Route::get('/metode-pembayaran', Master\PaymentMethod\Index::class)->name('payment-methods.index');
        Route::get('/ruangan', Master\Room\Index::class)->name('rooms.index');
        Route::get('/jadwal-dokter', Master\DoctorSchedule\Index::class)->name('doctor-schedules.index');
        Route::get('/template-surat', Master\MedicalLetterTemplate\Index::class)->name('letter-templates.index');
    });

    // ─── Pendaftaran & Antrian ───
    Route::prefix('pendaftaran')->name('registration.')->group(function () {
        Route::get('/pasien', Registration\Patient\Index::class)
            ->name('patients.index')
            ->middleware('permission:patient.view');
        Route::get('/pasien/baru', Registration\Patient\Create::class)
            ->name('patients.create')
            ->middleware('permission:patient.create');
        Route::get('/pasien/{patient}', Registration\Patient\Show::class)
            ->name('patients.show')
            ->middleware('permission:patient.view');
        Route::get('/pasien/{patient}/edit', Registration\Patient\Edit::class)
            ->name('patients.edit')
            ->middleware('permission:patient.update');

        Route::get('/kunjungan', Registration\Visit\Index::class)
            ->name('visits.index')
            ->middleware('permission:registration.create');
        Route::get('/kunjungan/baru', Registration\Visit\Create::class)
            ->name('visits.create')
            ->middleware('permission:registration.create');

        Route::get('/antrian', Registration\Queue\Monitor::class)
            ->name('queue.monitor')
            ->middleware('permission:registration.queue');
        Route::get('/antrian/display', Registration\Queue\Display::class)
            ->name('queue.display'); // public display, no permission needed
    });

    // ─── Rekam Medis ───
    Route::prefix('rekam-medis')->name('emr.')->middleware('permission:medical-record.view')->group(function () {
        Route::get('/', Emr\Index::class)->name('index');
        Route::get('/kunjungan/{visit}', Emr\Examination::class)->name('examination');
        // Examination page berisi semua tahapan dalam satu halaman (tabbed):
        // - Vital Sign
        // - Anamnesa
        // - Pemeriksaan Fisik
        // - Pemeriksaan Penunjang
        // - Diagnosa
        // - Treatment
        // - Resep
        // - Edukasi
        // - Resume & Surat Medis

        Route::get('/riwayat/{patient}', Emr\PatientHistory::class)->name('patient-history');
    });

    // ─── Farmasi / Apotek ───
    Route::prefix('apotek')->name('pharmacy.')->middleware('check.feature:pharmacy')->group(function () {
        Route::get('/antrian-resep', Pharmacy\PrescriptionQueue::class)
            ->name('queue')
            ->middleware('permission:pharmacy.view-queue');
        Route::get('/dispensing/{prescription}', Pharmacy\Dispensing::class)
            ->name('dispensing')
            ->middleware('permission:pharmacy.dispense');
        Route::get('/stok', Pharmacy\Stock\Index::class)
            ->name('stock.index')
            ->middleware('permission:pharmacy.stock-manage');
        Route::get('/penerimaan', Pharmacy\GoodsReceipt\Index::class)
            ->name('goods-receipts.index')
            ->middleware('permission:pharmacy.stock-manage');
        Route::get('/penerimaan/baru', Pharmacy\GoodsReceipt\Create::class)
            ->name('goods-receipts.create')
            ->middleware('permission:pharmacy.stock-manage');
        Route::get('/purchase-order', Pharmacy\PurchaseOrder\Index::class)
            ->name('purchase-orders.index')
            ->middleware('permission:pharmacy.stock-manage');
        Route::get('/purchase-order/baru', Pharmacy\PurchaseOrder\Create::class)
            ->name('purchase-orders.create')
            ->middleware('permission:pharmacy.stock-manage');
        Route::get('/stok-opname', Pharmacy\StockOpname\Index::class)
            ->name('stock-opnames.index')
            ->middleware('permission:pharmacy.stock-opname');
        Route::get('/stok-opname/baru', Pharmacy\StockOpname\Create::class)
            ->name('stock-opnames.create')
            ->middleware('permission:pharmacy.stock-opname');
        Route::get('/retur', Pharmacy\SupplierReturn\Index::class)
            ->name('returns.index')
            ->middleware('permission:pharmacy.stock-manage');
    });

    // ─── Billing & Kasir ───
    Route::prefix('billing')->name('billing.')->group(function () {
        Route::get('/', Billing\Index::class)
            ->name('index')
            ->middleware('permission:billing.view');
        Route::get('/invoice/{visit}', Billing\Invoice::class)
            ->name('invoice')
            ->middleware('permission:billing.create-invoice');
        Route::get('/pembayaran/{invoice}', Billing\Payment::class)
            ->name('payment')
            ->middleware('permission:billing.payment');
        Route::get('/piutang', Billing\Receivable::class)
            ->name('receivables')
            ->middleware('permission:billing.view');
        Route::get('/cetak/{invoice}', [BillingController::class, 'printInvoice'])
            ->name('print')
            ->middleware('permission:billing.view');
    });

    // ─── Akuntansi ───
    Route::prefix('akuntansi')->name('accounting.')->middleware('check.feature:accounting')->group(function () {
        Route::get('/coa', Accounting\ChartOfAccount\Index::class)
            ->name('coa.index')
            ->middleware('permission:accounting.coa-manage');
        Route::get('/jurnal', Accounting\Journal\Index::class)
            ->name('journals.index')
            ->middleware('permission:accounting.journal');
        Route::get('/jurnal/baru', Accounting\Journal\Create::class)
            ->name('journals.create')
            ->middleware('permission:accounting.journal');
        Route::get('/jurnal/{journal}', Accounting\Journal\Show::class)
            ->name('journals.show')
            ->middleware('permission:accounting.journal');
        Route::get('/buku-besar', Accounting\Ledger::class)
            ->name('ledger')
            ->middleware('permission:accounting.ledger');
        Route::get('/neraca-saldo', Accounting\TrialBalance::class)
            ->name('trial-balance')
            ->middleware('permission:accounting.trial-balance');
        Route::get('/jurnal-penyesuaian', Accounting\AdjustmentJournal::class)
            ->name('adjustments')
            ->middleware('permission:accounting.adjustment');
        Route::get('/laporan-laba-rugi', Accounting\IncomeStatement::class)
            ->name('income-statement')
            ->middleware('permission:accounting.financial-report');
        Route::get('/neraca', Accounting\BalanceSheet::class)
            ->name('balance-sheet')
            ->middleware('permission:accounting.financial-report');
        Route::get('/arus-kas', Accounting\CashFlow::class)
            ->name('cash-flow')
            ->middleware('permission:accounting.financial-report');
        Route::get('/periode', Accounting\Period\Index::class)
            ->name('periods.index')
            ->middleware('permission:accounting.period-close');
    });

    // ─── Laporan ───
    Route::prefix('laporan')->name('report.')->group(function () {
        Route::get('/pasien', Report\Patient::class)
            ->name('patient')
            ->middleware('permission:report.patient');
        Route::get('/medis', Report\Medical::class)
            ->name('medical')
            ->middleware('permission:report.medical');
        Route::get('/farmasi', Report\Pharmacy::class)
            ->name('pharmacy')
            ->middleware('permission:report.pharmacy');
        Route::get('/keuangan', Report\Financial::class)
            ->name('financial')
            ->middleware('permission:report.financial');
        Route::get('/pendapatan', Report\Revenue::class)
            ->name('revenue')
            ->middleware('permission:report.revenue');
    });

    // ─── Pengaturan ───
    Route::prefix('pengaturan')->name('settings.')->middleware('permission:clinic.settings')->group(function () {
        Route::get('/umum', Settings\General::class)->name('general');
        Route::get('/nomor-otomatis', Settings\AutoNumber::class)->name('auto-number');
        Route::get('/notifikasi', Settings\Notification::class)->name('notification');
        Route::get('/tarif', Settings\Tariff::class)->name('tariff');
        Route::get('/cetak', Settings\Print_::class)->name('print');
    });

    // ─── Profil User ───
    Route::get('/profil', Profile::class)->name('profile');
});
```

---

## F. PDF Export Routes

```php
Route::middleware(['auth', 'verified', 'check.subscription', 'check.clinic'])
    ->prefix('export/pdf')
    ->name('export.pdf.')
    ->group(function () {

    // Invoice / Kwitansi
    Route::get('/invoice/{invoice}', [PdfController::class, 'invoice'])->name('invoice');
    Route::get('/kwitansi/{invoicePayment}', [PdfController::class, 'receipt'])->name('receipt');

    // Surat Medis
    Route::get('/surat-medis/{medicalLetter}', [PdfController::class, 'medicalLetter'])->name('medical-letter');

    // Resume Medis
    Route::get('/resume/{visit}', [PdfController::class, 'medicalResume'])->name('medical-resume');

    // Kartu Antrian
    Route::get('/antrian/{visit}', [PdfController::class, 'queueCard'])->name('queue-card');

    // Label Obat
    Route::get('/label-obat/{prescriptionItem}', [PdfController::class, 'medicineLabel'])->name('medicine-label');

    // Laporan
    Route::get('/laporan/{type}', [PdfController::class, 'report'])->name('report');

    // Laporan Keuangan
    Route::get('/akuntansi/{type}', [PdfController::class, 'accountingReport'])->name('accounting');
});
```

---

## G. Excel Import/Export Routes

```php
Route::middleware(['auth', 'verified', 'check.subscription', 'check.clinic'])
    ->prefix('export/excel')
    ->name('export.excel.')
    ->group(function () {

    // Master Data Export
    Route::get('/master/{type}', [ExcelController::class, 'exportMaster'])->name('master');

    // Laporan Export
    Route::get('/laporan/{type}', [ExcelController::class, 'exportReport'])->name('report');
});

Route::middleware(['auth', 'verified', 'check.subscription', 'check.clinic'])
    ->prefix('import/excel')
    ->name('import.excel.')
    ->group(function () {

    // Master Data Import
    Route::post('/master/{type}', [ExcelController::class, 'importMaster'])->name('master');
});
```

---

## Middleware Summary

| Middleware | Keterangan |
|-----------|-----------|
| `auth` | Harus login |
| `verified` | Email harus terverifikasi |
| `check.subscription` | Harus punya subscription aktif (atau grace period) |
| `check.clinic` | Harus ada active clinic di session |
| `check.feature:{feature}` | Paket harus memiliki fitur tertentu |
| `role:{role}` | Spatie role check |
| `permission:{permission}` | Spatie permission check |

---

## Livewire Component Namespace Mapping

```
app/Livewire/
├── Landing/
│   ├── LandingPage.php
│   ├── Features.php
│   ├── Pricing.php
│   ├── About.php
│   ├── Faq.php
│   ├── Contact.php
│   ├── PrivacyPolicy.php
│   └── Terms.php
├── Auth/
│   ├── Login.php
│   ├── Register.php
│   ├── ForgotPassword.php
│   ├── ResetPassword.php
│   └── EmailVerification.php
├── Subscription/
│   ├── ChoosePackage.php
│   ├── Checkout.php
│   ├── PaymentInstruction.php
│   ├── PaymentStatus.php
│   └── SubscriptionExpired.php
├── SelectClinic.php
├── SuperAdmin/  (SA\)
│   ├── Dashboard.php
│   ├── Clinic/
│   ├── User/
│   ├── Package/
│   ├── Payment/
│   ├── Template/
│   ├── ActivityLog.php
│   ├── Settings.php
│   └── Report/
├── Dashboard.php
├── Profile.php
├── Clinic/
│   ├── Profile.php
│   └── Settings.php
├── User/
│   ├── Index.php
│   ├── Create.php
│   └── Edit.php
├── Master/
│   ├── Department/
│   ├── TreatmentCategory/
│   ├── Treatment/
│   ├── ... (per master data)
├── Registration/
│   ├── Patient/
│   ├── Visit/
│   └── Queue/
├── Emr/
│   ├── Index.php
│   ├── Examination.php
│   └── PatientHistory.php
├── Pharmacy/
│   ├── PrescriptionQueue.php
│   ├── Dispensing.php
│   ├── Stock/
│   ├── GoodsReceipt/
│   ├── PurchaseOrder/
│   ├── StockOpname/
│   └── SupplierReturn/
├── Billing/
│   ├── Index.php
│   ├── Invoice.php
│   ├── Payment.php
│   └── Receivable.php
├── Accounting/
│   ├── ChartOfAccount/
│   ├── Journal/
│   ├── Ledger.php
│   ├── TrialBalance.php
│   ├── AdjustmentJournal.php
│   ├── IncomeStatement.php
│   ├── BalanceSheet.php
│   ├── CashFlow.php
│   └── Period/
├── Report/
│   ├── Patient.php
│   ├── Medical.php
│   ├── Pharmacy.php
│   ├── Financial.php
│   └── Revenue.php
└── Settings/
    ├── General.php
    ├── AutoNumber.php
    ├── Notification.php
    ├── Tariff.php
    └── Print_.php
```
