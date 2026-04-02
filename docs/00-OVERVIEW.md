# KDS Kliniku — ERP Klinik

## Ringkasan Proyek

**KDS Kliniku** adalah sistem ERP (Enterprise Resource Planning) berbasis web untuk manajemen klinik yang komprehensif. Sistem ini dirancang sebagai platform SaaS multi-tenant yang memungkinkan pemilik klinik mendaftar, memilih paket langganan, dan langsung mengelola operasional klinik mereka secara terintegrasi — mulai dari pendaftaran pasien, rekam medis elektronik, apotek, keuangan, hingga laporan akuntansi.

---

## Tech Stack

| Layer | Teknologi |
|-------|-----------|
| Framework | Laravel 12.x |
| Frontend Reactivity | Livewire 4.x |
| CSS | Tailwind CSS 4.x via Vite |
| Role & Permission | spatie/laravel-permission 7.x |
| PDF Report | barryvdh/laravel-dompdf 3.x |
| Excel Import/Export | maatwebsite/excel 3.x |
| Helper & Activity Log | kuroragi/general-helper 1.2.x |
| Database | MySQL 8.x / MariaDB 10.6+ |
| PHP | 8.2+ |

---

## Arsitektur Multi-Tenant

Sistem menggunakan **single database, shared schema** dengan `clinic_id` sebagai tenant identifier pada semua tabel transaksional. Alasan pemilihan:

1. **Efisiensi** — Satu database, mudah di-maintain
2. **Template System** — Klinik baru menduplikasi master data dari template sistem
3. **Scalable** — Index pada `clinic_id` memastikan performa tetap baik
4. **Cross-tenant reporting** — Super admin bisa melihat seluruh data

---

## Struktur Dokumen Perencanaan

| No | File | Keterangan |
|----|------|------------|
| 00 | `00-OVERVIEW.md` | Dokumen ini — ringkasan proyek |
| 01 | `01-USER-ROLES.md` | Definisi role, permission, dan akses matrix |
| 02 | `02-USER-FLOWS.md` | Alur pengguna dari registrasi sampai operasional |
| 03 | `03-MODULES.md` | Spesifikasi modul-modul aplikasi |
| 04 | `04-DATABASE-SCHEMA.md` | Desain database lengkap |
| 05 | `05-ACCOUNTING-SYSTEM.md` | Sistem akuntansi dan jurnal otomatis |
| 06 | `06-MEDICAL-WORKFLOW.md` | Alur medis: anamnesa → diagnosa → treatment → resep |
| 07 | `07-SUBSCRIPTION-BILLING.md` | Sistem paket, langganan, dan pembayaran |
| 08 | `08-ROUTES-API.md` | Perencanaan route dan controller |
| 09 | `09-FRONTEND-PAGES.md` | Halaman-halaman UI dan wireframe description |
| 10 | `10-IMPLEMENTATION-PHASES.md` | Tahapan pengembangan |

---

## Prinsip Desain

1. **User-Centric** — UI mudah dipahami semua level pengguna
2. **Convention over Configuration** — Ikuti standar Laravel
3. **Blameable Everything** — Semua data tercatat siapa yang buat/ubah/hapus (kuroragi/general-helper)
4. **Activity Logged** — Semua transaksi penting dicatat di activity log
5. **Permission-Gated** — Setiap aksi dikontrol oleh permission via Spatie
6. **Accountable** — Setiap transaksi bisnis otomatis menghasilkan jurnal akuntansi
7. **Template-Based** — Klinik baru langsung dapat master data lengkap dari template
8. **Package-Driven Feature** — Fitur dibatasi berdasarkan paket langganan

---

## Konvensi Kode

### Naming Convention
- **Model**: PascalCase singular (`Patient`, `MedicalRecord`)
- **Table**: snake_case plural (`patients`, `medical_records`)
- **Controller**: PascalCase + Controller (`PatientController`)
- **Livewire Component**: PascalCase (`PatientRegistration`)
- **Migration**: timestamp + deskripsi snake_case
- **Route**: kebab-case (`/master/patient-categories`)
- **Permission**: `module.action` format (`patient.create`, `pharmacy.dispense`)

### Folder Structure (Target)
```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Auth/
│   │   ├── Landing/
│   │   ├── SuperAdmin/
│   │   └── Clinic/
│   └── Middleware/
├── Livewire/
│   ├── Auth/
│   ├── SuperAdmin/
│   └── Clinic/
│       ├── Dashboard/
│       ├── Master/
│       ├── Registration/
│       ├── MedicalRecord/
│       ├── Pharmacy/
│       ├── Billing/
│       ├── Accounting/
│       └── Report/
├── Models/
│   ├── Auth/
│   ├── Master/
│   ├── Clinic/
│   ├── Medical/
│   ├── Pharmacy/
│   ├── Billing/
│   └── Accounting/
├── Services/
│   ├── AccountingService.php
│   ├── BillingService.php
│   ├── MedicalRecordService.php
│   └── SubscriptionService.php
├── Enums/
├── Traits/
└── Exports/
```

### Database Conventions
- Semua tabel transaksional memiliki `clinic_id`
- Semua tabel menggunakan `$table->blameable()` dari kuroragi
- Semua tabel menggunakan `$table->softDeletes()`
- Semua tabel menggunakan `$table->timestamps()`
- Foreign key selalu didefinisikan
- Index pada kolom yang sering di-query
