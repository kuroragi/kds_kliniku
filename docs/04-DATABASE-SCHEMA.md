# 04 — Database Schema

## Konvensi
- Semua tabel menggunakan `timestamps()` (created_at, updated_at)
- Semua tabel menggunakan `softDeletes()` (deleted_at)
- Semua tabel transaksional menggunakan `blameable()` dari kuroragi (created_by, updated_by, deleted_by)
- Semua tabel transaksional memiliki `clinic_id` sebagai tenant identifier
- Primary key: auto-increment `id` (bigint unsigned)
- Foreign key: `{table_name_singular}_id`

---

## A. Tabel Sistem (Platform-Level)

### A.1 users
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
name                VARCHAR(255)
username            VARCHAR(30) UNIQUE
email               VARCHAR(255) UNIQUE
email_verified_at   TIMESTAMP NULLABLE
phone               VARCHAR(20) NULLABLE
password            VARCHAR(255)
avatar              VARCHAR(255) NULLABLE
is_active           BOOLEAN DEFAULT true
last_login_at       TIMESTAMP NULLABLE
last_login_ip       VARCHAR(45) NULLABLE
remember_token      VARCHAR(100) NULLABLE
timestamps
softDeletes
```

### A.2 packages (Paket Langganan)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
name                VARCHAR(100)            -- Basic, Professional, Premium
slug                VARCHAR(100) UNIQUE
description         TEXT NULLABLE
features            JSON                    -- {"max_clinics": 1, "pharmacy": false, ...}
is_active           BOOLEAN DEFAULT true
sort_order          INT DEFAULT 0
timestamps
softDeletes
blameable
```

### A.3 package_prices
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
package_id          FK -> packages
duration_months     INT                     -- 1, 3, 6, 12
price               DECIMAL(15,2)
discount_percent    DECIMAL(5,2) DEFAULT 0
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable
```

### A.4 subscriptions
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
user_id             FK -> users             -- owner
package_id          FK -> packages
package_price_id    FK -> package_prices
status              ENUM('pending','active','expired','cancelled','suspended')
started_at          TIMESTAMP NULLABLE
expired_at          TIMESTAMP NULLABLE
grace_period_until  TIMESTAMP NULLABLE
cancelled_at        TIMESTAMP NULLABLE
timestamps
softDeletes
blameable
```

### A.5 payments (Pembayaran Langganan)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
subscription_id     FK -> subscriptions
user_id             FK -> users
amount              DECIMAL(15,2)
payment_method      VARCHAR(50)             -- bank_transfer, ewallet, va
payment_channel     VARCHAR(50) NULLABLE    -- bca, mandiri, gopay, etc
reference_number    VARCHAR(100) NULLABLE
proof_file          VARCHAR(255) NULLABLE   -- upload bukti transfer
status              ENUM('pending','verified','rejected','expired')
verified_at         TIMESTAMP NULLABLE
verified_by         FK -> users NULLABLE
rejection_reason    TEXT NULLABLE
notes               TEXT NULLABLE
timestamps
softDeletes
blameable
```

### A.6 platform_settings
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
key                 VARCHAR(100) UNIQUE
value               TEXT NULLABLE
type                VARCHAR(20)             -- string, integer, boolean, json
description         VARCHAR(255) NULLABLE
timestamps
blameable
```

---

## B. Tabel Klinik

### B.1 clinics
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
owner_id            FK -> users
code                VARCHAR(20) UNIQUE      -- auto-generate, misal: CLN-0001
name                VARCHAR(255)
slug                VARCHAR(255) UNIQUE
address             TEXT NULLABLE
rt                  VARCHAR(5) NULLABLE
rw                  VARCHAR(5) NULLABLE
village             VARCHAR(100) NULLABLE   -- kelurahan
district            VARCHAR(100) NULLABLE   -- kecamatan
city                VARCHAR(100) NULLABLE
province            VARCHAR(100) NULLABLE
postal_code         VARCHAR(10) NULLABLE
phone               VARCHAR(20) NULLABLE
email               VARCHAR(255) NULLABLE
website             VARCHAR(255) NULLABLE
npwp                VARCHAR(30) NULLABLE
practice_license_no VARCHAR(50) NULLABLE    -- nomor izin praktek
license_date        DATE NULLABLE
license_expiry      DATE NULLABLE
responsible_person  VARCHAR(255) NULLABLE   -- penanggung jawab
logo                VARCHAR(255) NULLABLE
letterhead          TEXT NULLABLE           -- HTML kop surat
footer_text         TEXT NULLABLE
is_active           BOOLEAN DEFAULT true
is_template         BOOLEAN DEFAULT false   -- true = template sistem
settings            JSON NULLABLE           -- pengaturan per klinik
timezone            VARCHAR(50) DEFAULT 'Asia/Jakarta'
timestamps
softDeletes
blameable
```

### B.2 clinic_user (Pivot: User ↔ Klinik)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
user_id             FK -> users
is_active           BOOLEAN DEFAULT true
joined_at           TIMESTAMP
timestamps

UNIQUE(clinic_id, user_id)
```

> Role user di klinik ditangani oleh spatie/laravel-permission.
> User mendapatkan role secara global, dan akses klinik melalui pivot ini.

### B.3 clinic_settings
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
key                 VARCHAR(100)
value               TEXT NULLABLE
type                VARCHAR(20)
timestamps
blameable

UNIQUE(clinic_id, key)
```

---

## C. Tabel Master Data

### C.1 departments (Poli / Departemen)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
code                VARCHAR(20)
name                VARCHAR(100)
description         TEXT NULLABLE
is_active           BOOLEAN DEFAULT true
sort_order          INT DEFAULT 0
timestamps
softDeletes
blameable
```

### C.2 treatment_categories (Kategori Tindakan)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
code                VARCHAR(20)
name                VARCHAR(100)
description         TEXT NULLABLE
is_active           BOOLEAN DEFAULT true
sort_order          INT DEFAULT 0
timestamps
softDeletes
blameable
```

### C.3 treatments (Daftar Tindakan)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
treatment_category_id FK -> treatment_categories
code                VARCHAR(20)
name                VARCHAR(255)
description         TEXT NULLABLE
price               DECIMAL(15,2) DEFAULT 0
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable
```

### C.4 diagnosis_categories
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
code                VARCHAR(20)
name                VARCHAR(100)
description         TEXT NULLABLE
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable
```

### C.5 diagnoses (ICD-10)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
diagnosis_category_id FK -> diagnosis_categories NULLABLE
icd_code            VARCHAR(20)             -- A00.0
name                VARCHAR(255)            -- Cholera due to Vibrio cholerae 01, biovar cholerae
description         TEXT NULLABLE
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable
```

### C.6 medicine_categories (Kategori Obat)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
code                VARCHAR(20)
name                VARCHAR(100)
description         TEXT NULLABLE
is_active           BOOLEAN DEFAULT true
sort_order          INT DEFAULT 0
timestamps
softDeletes
blameable
```

### C.7 units (Satuan)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
name                VARCHAR(50)             -- Tablet, Kapsul, ml, pcs
abbreviation        VARCHAR(10) NULLABLE    -- tab, kap, ml, pcs
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable
```

### C.8 medicines (Obat & BHP)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
medicine_category_id FK -> medicine_categories
code                VARCHAR(30)
name                VARCHAR(255)
generic_name        VARCHAR(255) NULLABLE
unit_id             FK -> units
type                ENUM('medicine','bhp','alkes')  -- obat, bahan habis pakai, alat kesehatan
purchase_price      DECIMAL(15,2) DEFAULT 0
selling_price       DECIMAL(15,2) DEFAULT 0
min_stock           INT DEFAULT 0          -- threshold alert
max_stock           INT DEFAULT 0
is_formulary        BOOLEAN DEFAULT true   -- termasuk formularium klinik
is_active           BOOLEAN DEFAULT true
description         TEXT NULLABLE
side_effects        TEXT NULLABLE
contraindications   TEXT NULLABLE
timestamps
softDeletes
blameable
```

### C.9 patient_categories
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
code                VARCHAR(20)
name                VARCHAR(100)            -- Umum, BPJS, Asuransi
description         TEXT NULLABLE
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable
```

### C.10 insurances (Asuransi / Penjamin)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
code                VARCHAR(20)
name                VARCHAR(255)
contact_person      VARCHAR(255) NULLABLE
phone               VARCHAR(20) NULLABLE
email               VARCHAR(255) NULLABLE
address             TEXT NULLABLE
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable
```

### C.11 suppliers
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
code                VARCHAR(20)
name                VARCHAR(255)
contact_person      VARCHAR(255) NULLABLE
phone               VARCHAR(20) NULLABLE
email               VARCHAR(255) NULLABLE
address             TEXT NULLABLE
npwp                VARCHAR(30) NULLABLE
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable
```

### C.12 payment_methods (Jenis Pembayaran)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
code                VARCHAR(20)
name                VARCHAR(100)            -- Cash, Debit BCA, Transfer Mandiri
type                ENUM('cash','debit','credit','transfer','ewallet','qris')
is_active           BOOLEAN DEFAULT true
sort_order          INT DEFAULT 0
timestamps
softDeletes
blameable
```

### C.13 rooms (Ruangan)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
department_id       FK -> departments NULLABLE
code                VARCHAR(20)
name                VARCHAR(100)
description         TEXT NULLABLE
capacity            INT DEFAULT 1
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable
```

### C.14 doctor_schedules (Jadwal Dokter)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
user_id             FK -> users             -- dokter
department_id       FK -> departments
room_id             FK -> rooms NULLABLE
day_of_week         TINYINT                 -- 0=Minggu, 1=Senin, ..., 6=Sabtu
start_time          TIME
end_time            TIME
slot_duration       INT DEFAULT 15          -- menit per slot
max_patients        INT DEFAULT 30
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable
```

### C.15 medical_letter_templates (Template Surat Medis)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
type                VARCHAR(50)             -- sick_leave, referral, health_cert, medical_cert
name                VARCHAR(255)
body_template       TEXT                    -- HTML template dengan placeholder
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable
```

---

## D. Tabel Pasien & Kunjungan

### D.1 patients
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
medical_record_no   VARCHAR(30)             -- auto-generate
nik                 VARCHAR(20) NULLABLE
name                VARCHAR(255)
gender              ENUM('male','female')
birth_place         VARCHAR(100) NULLABLE
birth_date          DATE NULLABLE
blood_type          ENUM('A','B','AB','O','unknown') NULLABLE
address             TEXT NULLABLE
rt                  VARCHAR(5) NULLABLE
rw                  VARCHAR(5) NULLABLE
village             VARCHAR(100) NULLABLE
district            VARCHAR(100) NULLABLE
city                VARCHAR(100) NULLABLE
province            VARCHAR(100) NULLABLE
postal_code         VARCHAR(10) NULLABLE
phone               VARCHAR(20) NULLABLE
email               VARCHAR(255) NULLABLE
occupation          VARCHAR(100) NULLABLE
education           VARCHAR(50) NULLABLE
marital_status      ENUM('single','married','divorced','widowed') NULLABLE
religion            VARCHAR(50) NULLABLE
guardian_name       VARCHAR(255) NULLABLE
guardian_relation   VARCHAR(50) NULLABLE
guardian_phone      VARCHAR(20) NULLABLE
photo               VARCHAR(255) NULLABLE
bpjs_no             VARCHAR(20) NULLABLE
insurance_no        VARCHAR(30) NULLABLE
insurance_id        FK -> insurances NULLABLE
allergy_notes       TEXT NULLABLE
medical_history     TEXT NULLABLE
is_active           BOOLEAN DEFAULT true
timestamps
softDeletes
blameable

UNIQUE(clinic_id, medical_record_no)
INDEX(clinic_id, nik)
INDEX(clinic_id, name)
INDEX(clinic_id, bpjs_no)
```

### D.2 visits (Kunjungan)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
patient_id          FK -> patients
visit_number        VARCHAR(30)             -- auto-generate per klinik
visit_date          DATE
department_id       FK -> departments
doctor_id           FK -> users             -- dokter yang dituju
room_id             FK -> rooms NULLABLE
patient_category_id FK -> patient_categories
insurance_id        FK -> insurances NULLABLE
insurance_no        VARCHAR(30) NULLABLE
queue_number        VARCHAR(20)             -- nomor antrian
status              ENUM(
                      'registered',          -- terdaftar
                      'waiting_triage',      -- menunggu triase
                      'in_triage',           -- sedang triase
                      'waiting_doctor',      -- menunggu dokter
                      'in_examination',      -- sedang diperiksa
                      'waiting_pharmacy',    -- menunggu apotek
                      'in_pharmacy',         -- di apotek
                      'waiting_payment',     -- menunggu bayar
                      'completed',           -- selesai
                      'cancelled'            -- batal
                    )
called_at           TIMESTAMP NULLABLE      -- waktu dipanggil
started_at          TIMESTAMP NULLABLE      -- waktu mulai periksa
finished_at         TIMESTAMP NULLABLE      -- waktu selesai
notes               TEXT NULLABLE
timestamps
softDeletes
blameable

INDEX(clinic_id, visit_date)
INDEX(clinic_id, status)
INDEX(clinic_id, doctor_id, visit_date)
```

### D.3 vital_signs
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
visit_id            FK -> visits
systolic            INT NULLABLE            -- mmHg
diastolic           INT NULLABLE            -- mmHg
temperature         DECIMAL(4,1) NULLABLE   -- °C
pulse               INT NULLABLE            -- x/menit
respiration         INT NULLABLE            -- x/menit
spo2                DECIMAL(4,1) NULLABLE   -- %
weight              DECIMAL(5,1) NULLABLE   -- kg
height              DECIMAL(5,1) NULLABLE   -- cm
bmi                 DECIMAL(4,1) NULLABLE   -- auto-calc
pain_scale          TINYINT NULLABLE        -- 0-10
triage_level        ENUM('emergency','urgent','normal') DEFAULT 'normal'
nurse_notes         TEXT NULLABLE
recorded_by         FK -> users             -- perawat
timestamps
blameable
```

### D.4 anamneses
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
visit_id            FK -> visits
chief_complaint     TEXT                    -- keluhan utama
present_illness     TEXT NULLABLE           -- riwayat penyakit sekarang
past_illness        TEXT NULLABLE           -- riwayat penyakit dahulu
family_history      TEXT NULLABLE           -- riwayat keluarga
allergy_history     TEXT NULLABLE           -- riwayat alergi
medication_history  TEXT NULLABLE           -- riwayat pengobatan
social_history      TEXT NULLABLE           -- riwayat sosial
review_of_systems   JSON NULLABLE           -- review per sistem organ
recorded_by         FK -> users             -- dokter
timestamps
blameable
```

### D.5 physical_examinations
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
visit_id            FK -> visits
general_condition   VARCHAR(100) NULLABLE   -- baik, sedang, buruk
consciousness       VARCHAR(50) NULLABLE    -- composmentis, somnolen, etc
gcs_eye             TINYINT NULLABLE
gcs_verbal          TINYINT NULLABLE
gcs_motor           TINYINT NULLABLE
head                TEXT NULLABLE
eyes                TEXT NULLABLE
ent                 TEXT NULLABLE           -- THT
neck                TEXT NULLABLE
chest               TEXT NULLABLE
abdomen             TEXT NULLABLE
upper_extremities   TEXT NULLABLE
lower_extremities   TEXT NULLABLE
skin                TEXT NULLABLE
neurological        TEXT NULLABLE
other_findings      TEXT NULLABLE
recorded_by         FK -> users
timestamps
blameable
```

### D.6 supporting_examinations (Pemeriksaan Penunjang)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
visit_id            FK -> visits
type                VARCHAR(50)             -- lab, radiology, usg, ekg, etc
name                VARCHAR(255)            -- nama pemeriksaan
result              TEXT NULLABLE
normal_value        TEXT NULLABLE
interpretation      TEXT NULLABLE
file_path           VARCHAR(255) NULLABLE   -- upload hasil
examined_at         TIMESTAMP NULLABLE
recorded_by         FK -> users
timestamps
blameable
```

### D.7 visit_diagnoses
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
visit_id            FK -> visits
diagnosis_id        FK -> diagnoses
type                ENUM('primary','secondary','nursing')
notes               TEXT NULLABLE
diagnosed_by        FK -> users
timestamps
blameable
```

### D.8 visit_treatments
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
visit_id            FK -> visits
treatment_id        FK -> treatments
quantity            INT DEFAULT 1
price               DECIMAL(15,2)           -- harga saat treatment
discount            DECIMAL(15,2) DEFAULT 0
subtotal            DECIMAL(15,2)           -- (qty * price) - discount
notes               TEXT NULLABLE
performed_by        FK -> users             -- dokter
assisted_by         FK -> users NULLABLE    -- perawat
timestamps
blameable
```

### D.9 visit_treatment_items (BHP yang digunakan)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
visit_treatment_id  FK -> visit_treatments
medicine_id         FK -> medicines         -- BHP/alkes
quantity            INT
price               DECIMAL(15,2)           -- harga saat pakai
subtotal            DECIMAL(15,2)
timestamps
blameable
```

### D.10 prescriptions (Resep)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
visit_id            FK -> visits
prescription_number VARCHAR(30)
type                ENUM('regular','compound') -- jadi / racikan
status              ENUM('written','sent','preparing','verified','dispensed','cancelled')
doctor_notes        TEXT NULLABLE
pharmacist_notes    TEXT NULLABLE
prescribed_by       FK -> users             -- dokter
dispensed_by        FK -> users NULLABLE    -- apoteker
dispensed_at        TIMESTAMP NULLABLE
timestamps
blameable
```

### D.11 prescription_items
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
prescription_id     FK -> prescriptions
medicine_id         FK -> medicines
dosage              VARCHAR(100)            -- misal: 500mg
frequency           VARCHAR(100)            -- misal: 3x1
duration_days       INT NULLABLE
instruction         VARCHAR(255) NULLABLE   -- sebelum/sesudah makan
quantity            INT                     -- jumlah yang diberikan
price               DECIMAL(15,2)           -- harga saat dispensing
subtotal            DECIMAL(15,2)
timestamps
blameable
```

### D.12 prescription_compound_items (Item Racikan)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
prescription_id     FK -> prescriptions
medicine_id         FK -> medicines
quantity            DECIMAL(10,2)           -- jumlah bahan
unit_id             FK -> units
timestamps
blameable
```

### D.13 patient_educations
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
visit_id            FK -> visits
content             TEXT                    -- isi edukasi
discharge_instructions TEXT NULLABLE        -- instruksi pulang
diet_notes          TEXT NULLABLE
activity_notes      TEXT NULLABLE
next_visit_date     DATE NULLABLE
educated_by         FK -> users
timestamps
blameable
```

### D.14 medical_letters (Surat Medis)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
visit_id            FK -> visits
patient_id          FK -> patients
template_id         FK -> medical_letter_templates NULLABLE
type                VARCHAR(50)
letter_number       VARCHAR(50) NULLABLE
content             TEXT
valid_from          DATE NULLABLE
valid_until         DATE NULLABLE
issued_by           FK -> users
timestamps
blameable
```

---

## E. Tabel Farmasi & Stok

### E.1 medicine_stocks (Stok per Batch)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
medicine_id         FK -> medicines
batch_number        VARCHAR(50) NULLABLE
expiry_date         DATE NULLABLE
quantity            INT DEFAULT 0           -- sisa stok batch ini
purchase_price      DECIMAL(15,2)
location            VARCHAR(100) NULLABLE   -- lokasi penyimpanan
received_at         DATE
timestamps
blameable
```

### E.2 purchase_orders (PO)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
po_number           VARCHAR(30)
supplier_id         FK -> suppliers
order_date          DATE
expected_date       DATE NULLABLE
status              ENUM('draft','sent','partial','received','cancelled')
total_amount        DECIMAL(15,2) DEFAULT 0
notes               TEXT NULLABLE
timestamps
softDeletes
blameable
```

### E.3 purchase_order_items
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
purchase_order_id   FK -> purchase_orders
medicine_id         FK -> medicines
quantity_ordered    INT
quantity_received   INT DEFAULT 0
unit_price          DECIMAL(15,2)
subtotal            DECIMAL(15,2)
timestamps
blameable
```

### E.4 goods_receipts (Penerimaan Barang)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
purchase_order_id   FK -> purchase_orders NULLABLE
supplier_id         FK -> suppliers
receipt_number      VARCHAR(30)
receipt_date        DATE
invoice_number      VARCHAR(50) NULLABLE    -- no faktur supplier
total_amount        DECIMAL(15,2) DEFAULT 0
notes               TEXT NULLABLE
timestamps
softDeletes
blameable
```

### E.5 goods_receipt_items
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
goods_receipt_id    FK -> goods_receipts
medicine_id         FK -> medicines
batch_number        VARCHAR(50) NULLABLE
expiry_date         DATE NULLABLE
quantity            INT
unit_price          DECIMAL(15,2)
subtotal            DECIMAL(15,2)
timestamps
blameable
```

### E.6 stock_opnames
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
opname_number       VARCHAR(30)
opname_date         DATE
status              ENUM('draft','in_progress','approved','cancelled')
notes               TEXT NULLABLE
approved_by         FK -> users NULLABLE
approved_at         TIMESTAMP NULLABLE
timestamps
softDeletes
blameable
```

### E.7 stock_opname_items
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
stock_opname_id     FK -> stock_opnames
medicine_id         FK -> medicines
system_qty          INT                     -- qty di sistem
physical_qty        INT                     -- qty fisik
difference          INT                     -- selisih
notes               TEXT NULLABLE
timestamps
blameable
```

### E.8 stock_movements (Log Pergerakan Stok)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
medicine_id         FK -> medicines
type                ENUM('in','out','adjustment','return','disposal','transfer')
reference_type      VARCHAR(50)             -- goods_receipt, prescription, stock_opname, etc
reference_id        BIGINT UNSIGNED
quantity            INT                     -- positif = masuk, negatif = keluar
balance_after       INT                     -- saldo setelah movement
batch_number        VARCHAR(50) NULLABLE
notes               TEXT NULLABLE
timestamps
blameable
```

### E.9 supplier_returns (Retur ke Supplier)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
supplier_id         FK -> suppliers
return_number       VARCHAR(30)
return_date         DATE
goods_receipt_id    FK -> goods_receipts NULLABLE
status              ENUM('draft','sent','completed','cancelled')
total_amount        DECIMAL(15,2) DEFAULT 0
reason              TEXT
notes               TEXT NULLABLE
timestamps
softDeletes
blameable
```

### E.10 supplier_return_items
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
supplier_return_id  FK -> supplier_returns
medicine_id         FK -> medicines
quantity            INT
unit_price          DECIMAL(15,2)
subtotal            DECIMAL(15,2)
batch_number        VARCHAR(50) NULLABLE
reason              TEXT NULLABLE
timestamps
blameable
```

---

## F. Tabel Billing

### F.1 invoices
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
visit_id            FK -> visits
patient_id          FK -> patients
invoice_number      VARCHAR(30)
invoice_date        DATE
due_date            DATE NULLABLE
subtotal            DECIMAL(15,2) DEFAULT 0  -- total sebelum diskon & pajak
discount_amount     DECIMAL(15,2) DEFAULT 0
tax_rate            DECIMAL(5,2) DEFAULT 0   -- PPN %
tax_amount          DECIMAL(15,2) DEFAULT 0
grand_total         DECIMAL(15,2) DEFAULT 0
paid_amount         DECIMAL(15,2) DEFAULT 0
status              ENUM('draft','finalized','partial','paid','void','refunded')
voided_at           TIMESTAMP NULLABLE
voided_by           FK -> users NULLABLE
void_reason         TEXT NULLABLE
notes               TEXT NULLABLE
timestamps
softDeletes
blameable

INDEX(clinic_id, invoice_date)
INDEX(clinic_id, status)
INDEX(clinic_id, patient_id)
```

### F.2 invoice_items
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
invoice_id          FK -> invoices
item_type           VARCHAR(50)             -- registration, consultation, treatment, bhp, medicine, lab, admin
item_reference_type VARCHAR(50) NULLABLE    -- polymorphic
item_reference_id   BIGINT UNSIGNED NULLABLE
description         VARCHAR(255)
quantity            INT DEFAULT 1
unit_price          DECIMAL(15,2)
discount            DECIMAL(15,2) DEFAULT 0
subtotal            DECIMAL(15,2)
timestamps
blameable
```

### F.3 invoice_payments
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
invoice_id          FK -> invoices
payment_method_id   FK -> payment_methods
payment_date        DATETIME
amount              DECIMAL(15,2)
reference_number    VARCHAR(100) NULLABLE
notes               TEXT NULLABLE
received_by         FK -> users             -- kasir
timestamps
blameable
```

### F.4 refunds
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
invoice_id          FK -> invoices
refund_number       VARCHAR(30)
refund_date         DATE
amount              DECIMAL(15,2)
reason              TEXT
payment_method_id   FK -> payment_methods
status              ENUM('pending','approved','completed','rejected')
approved_by         FK -> users NULLABLE
approved_at         TIMESTAMP NULLABLE
timestamps
softDeletes
blameable
```

---

## G. Tabel Akuntansi

> Detail lengkap di `05-ACCOUNTING-SYSTEM.md`

### G.1 chart_of_accounts
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
code                VARCHAR(20)             -- misal: 1-1100
parent_id           FK -> chart_of_accounts NULLABLE
name                VARCHAR(255)
type                ENUM('asset','liability','equity','revenue','expense')
subtype             VARCHAR(50) NULLABLE    -- cash, bank, receivable, etc
normal_balance      ENUM('debit','credit')
is_active           BOOLEAN DEFAULT true
is_system           BOOLEAN DEFAULT false   -- true = tidak bisa dihapus
description         TEXT NULLABLE
level               INT DEFAULT 1
sort_order          INT DEFAULT 0
timestamps
softDeletes
blameable

UNIQUE(clinic_id, code)
```

### G.2 accounting_periods
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
name                VARCHAR(100)            -- misal: Januari 2026
start_date          DATE
end_date            DATE
status              ENUM('open','closed')
closed_at           TIMESTAMP NULLABLE
closed_by           FK -> users NULLABLE
timestamps
blameable
```

### G.3 journals (Jurnal Umum)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
period_id           FK -> accounting_periods
journal_number      VARCHAR(30)
journal_date        DATE
description         TEXT
source_type         VARCHAR(50) NULLABLE    -- invoice_payment, goods_receipt, etc (auto-journal)
source_id           BIGINT UNSIGNED NULLABLE
is_auto             BOOLEAN DEFAULT false   -- true = generated otomatis
is_adjustment       BOOLEAN DEFAULT false   -- true = jurnal penyesuaian
status              ENUM('draft','posted','void')
posted_at           TIMESTAMP NULLABLE
posted_by           FK -> users NULLABLE
total_debit         DECIMAL(15,2) DEFAULT 0
total_credit        DECIMAL(15,2) DEFAULT 0
timestamps
softDeletes
blameable

INDEX(clinic_id, journal_date)
INDEX(clinic_id, source_type, source_id)
```

### G.4 journal_entries (Detail Jurnal)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
journal_id          FK -> journals
account_id          FK -> chart_of_accounts
description         VARCHAR(255) NULLABLE
debit               DECIMAL(15,2) DEFAULT 0
credit              DECIMAL(15,2) DEFAULT 0
timestamps
blameable
```

### G.5 opening_balances (Saldo Awal)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
period_id           FK -> accounting_periods
account_id          FK -> chart_of_accounts
debit               DECIMAL(15,2) DEFAULT 0
credit              DECIMAL(15,2) DEFAULT 0
timestamps
blameable
```

---

## H. Tabel Notifikasi & Sistem

### H.1 notifications (Laravel Notifications Table)
```sql
id                  UUID PK
type                VARCHAR(255)
notifiable_type     VARCHAR(255)
notifiable_id       BIGINT UNSIGNED
data                TEXT
read_at             TIMESTAMP NULLABLE
timestamps
```

### H.2 queue_numbers (Antrian Harian)
```sql
id                  BIGINT UNSIGNED PK AUTO_INCREMENT
clinic_id           FK -> clinics
department_id       FK -> departments
date                DATE
last_number         INT DEFAULT 0
timestamps

UNIQUE(clinic_id, department_id, date)
```

---

## Ringkasan Jumlah Tabel

| Grup | Jumlah | Keterangan |
|------|--------|------------|
| A. Sistem | 6 | users, packages, package_prices, subscriptions, payments, platform_settings |
| B. Klinik | 3 | clinics, clinic_user, clinic_settings |
| C. Master | 15 | departments, treatments, diagnoses, medicines, dll |
| D. Pasien & Kunjungan | 14 | patients, visits, vital_signs, anamneses, dll |
| E. Farmasi & Stok | 10 | medicine_stocks, purchase_orders, stock_movements, dll |
| F. Billing | 4 | invoices, invoice_items, invoice_payments, refunds |
| G. Akuntansi | 5 | chart_of_accounts, journals, journal_entries, dll |
| H. Sistem | 2 | notifications, queue_numbers |
| **Total** | **~59** | |

---

## Index Strategy

Selain primary key dan foreign key, index ditambahkan pada:

1. **clinic_id** — semua tabel transaksional (tenant filtering)
2. **status** — tabel yang memiliki status workflow
3. **date fields** — tabel yang sering di-query by range tanggal
4. **composite index** — kombinasi yang sering digunakan bersama
5. **unique constraint** — untuk memastikan integritas data (code per clinic, dll)
