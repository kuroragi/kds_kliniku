# 01 — User Roles & Permission Matrix

## Hierarki Role

```
Super Admin (Platform Owner)
│
├── Owner (Pemilik Klinik)
│   │
│   ├── Admin Klinik
│   │   
│   ├── Dokter
│   │
│   ├── Perawat
│   │
│   ├── Bidan
│   │
│   ├── Front Office / Resepsionis
│   │
│   ├── Apoteker
│   │
│   ├── Asisten Apoteker
│   │
│   ├── Kasir
│   │
│   ├── Akuntan
│   │
│   └── Staff Gudang / Logistik
│
└── Pasien (Akses Portal Pasien — optional future)
```

---

## Definisi Role

### 1. Super Admin
Pengelola platform KDS Kliniku. Mengelola seluruh klinik, paket langganan, template master data, dan monitoring sistem.

### 2. Owner (Pemilik Klinik)
Pemilik atau penanggung jawab klinik. Memiliki akses penuh ke seluruh fitur kliniknya. Bisa memiliki lebih dari satu klinik (tergantung paket). Bisa menambahkan staff dan mengatur role.

### 3. Admin Klinik
Pengelola administrasi klinik yang ditunjuk owner. Mengelola master data, konfigurasi klinik, dan user management (tidak bisa mengubah owner).

### 4. Dokter
Tenaga medis utama. Melakukan pemeriksaan, anamnesa, diagnosa, treatment, menulis resep, dan membuat surat medis.

### 5. Perawat
Tenaga medis pendukung. Melakukan triase, pengukuran vital sign, asistensi dokter, dan tindakan keperawatan.

### 6. Bidan
Tenaga medis khusus kebidanan. Melakukan pemeriksaan kehamilan, persalinan normal, dan pelayanan KB.

### 7. Front Office / Resepsionis
Petugas pendaftaran. Mendaftarkan pasien baru, membuat antrian, dan menjadwalkan kunjungan.

### 8. Apoteker
Penanggung jawab farmasi. Memverifikasi resep, melakukan dispensing obat, manajemen stok, dan konsultasi obat.

### 9. Asisten Apoteker
Pendukung apoteker. Menyiapkan obat, pencatatan stok, dan pengemasan.

### 10. Kasir
Petugas pembayaran. Mengelola tagihan pasien, menerima pembayaran, dan mencetak kwitansi.

### 11. Akuntan
Petugas keuangan. Mengelola jurnal, buku besar, laporan keuangan, dan rekonsiliasi.

### 12. Staff Gudang / Logistik
Petugas inventaris. Mengelola penerimaan barang, stok gudang, dan distribusi ke unit.

---

## Permission Matrix

### Format Permission: `module.action`

### Modul & Permission

#### A. Dashboard
| Permission | Super Admin | Owner | Admin | Dokter | Perawat | Bidan | Front Office | Apoteker | Asisten Apoteker | Kasir | Akuntan | Gudang |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `dashboard.super-admin` | ✅ | — | — | — | — | — | — | — | — | — | — | — |
| `dashboard.owner` | — | ✅ | — | — | — | — | — | — | — | — | — | — |
| `dashboard.clinic` | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### B. Manajemen Klinik
| Permission | Super Admin | Owner | Admin | Dokter | Perawat | Bidan | FO | Apoteker | Kasir | Akuntan | Gudang |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `clinic.view` | ✅ | ✅ | ✅ | — | — | — | — | — | — | — | — |
| `clinic.update` | ✅ | ✅ | — | — | — | — | — | — | — | — | — |
| `clinic.manage-users` | ✅ | ✅ | ✅ | — | — | — | — | — | — | — | — |
| `clinic.manage-roles` | ✅ | ✅ | — | — | — | — | — | — | — | — | — |
| `clinic.settings` | ✅ | ✅ | ✅ | — | — | — | — | — | — | — | — |

#### C. Master Data
| Permission | Super Admin | Owner | Admin | Dokter | Perawat | Bidan | FO | Apoteker | Kasir | Akuntan | Gudang |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `master.view` | ✅ | ✅ | ✅ | R | R | R | R | R | — | — | R |
| `master.create` | ✅ | ✅ | ✅ | — | — | — | — | — | — | — | — |
| `master.update` | ✅ | ✅ | ✅ | — | — | — | — | — | — | — | — |
| `master.delete` | ✅ | ✅ | ✅ | — | — | — | — | — | — | — | — |
| `master.import` | ✅ | ✅ | ✅ | — | — | — | — | — | — | — | — |
| `master.export` | ✅ | ✅ | ✅ | — | — | — | — | — | — | — | — |

> R = Read-only (hanya bisa melihat, tidak bisa mengubah)

#### D. Pendaftaran Pasien
| Permission | Super Admin | Owner | Admin | Dokter | Perawat | Bidan | FO | Apoteker | Kasir | Akuntan | Gudang |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `patient.view` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — |
| `patient.create` | — | ✅ | ✅ | — | — | — | ✅ | — | — | — | — |
| `patient.update` | — | ✅ | ✅ | — | — | — | ✅ | — | — | — | — |
| `patient.delete` | — | ✅ | ✅ | — | — | — | — | — | — | — | — |
| `registration.create` | — | — | — | — | — | — | ✅ | — | — | — | — |
| `registration.queue` | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | — | — | — |

#### E. Rekam Medis & Pemeriksaan
| Permission | Super Admin | Owner | Admin | Dokter | Perawat | Bidan | FO | Apoteker | Kasir | Akuntan | Gudang |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `medical-record.view` | — | ✅ | — | ✅ | ✅ | ✅ | — | — | — | — | — |
| `vital-sign.create` | — | — | — | ✅ | ✅ | ✅ | — | — | — | — | — |
| `anamnesis.create` | — | — | — | ✅ | — | — | — | — | — | — | — |
| `diagnosis.create` | — | — | — | ✅ | — | — | — | — | — | — | — |
| `treatment.create` | — | — | — | ✅ | — | ✅* | — | — | — | — | — |
| `prescription.create` | — | — | — | ✅ | — | — | — | — | — | — | — |
| `medical-letter.create` | — | — | — | ✅ | — | — | — | — | — | — | — |
| `nursing-note.create` | — | — | — | — | ✅ | ✅ | — | — | — | — | — |

> ✅* = Bidan hanya untuk tindakan kebidanan

#### F. Farmasi / Apotek
| Permission | Super Admin | Owner | Admin | Dokter | Perawat | Bidan | FO | Apoteker | Asisten | Kasir | Akuntan | Gudang |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `pharmacy.view-queue` | — | ✅ | — | — | — | — | — | ✅ | ✅ | — | — | — |
| `pharmacy.dispense` | — | — | — | — | — | — | — | ✅ | — | — | — | — |
| `pharmacy.prepare` | — | — | — | — | — | — | — | ✅ | ✅ | — | — | — |
| `pharmacy.stock-manage` | — | ✅ | ✅ | — | — | — | — | ✅ | — | — | — | ✅ |
| `pharmacy.stock-opname` | — | ✅ | — | — | — | — | — | ✅ | — | — | — | ✅ |

#### G. Billing & Kasir
| Permission | Super Admin | Owner | Admin | Dokter | Perawat | Bidan | FO | Apoteker | Kasir | Akuntan | Gudang |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `billing.view` | — | ✅ | ✅ | R | — | — | R | — | ✅ | ✅ | — |
| `billing.create-invoice` | — | — | — | — | — | — | — | — | ✅ | — | — |
| `billing.payment` | — | — | — | — | — | — | — | — | ✅ | — | — |
| `billing.void` | — | ✅ | — | — | — | — | — | — | — | — | — |
| `billing.discount` | — | ✅ | — | — | — | — | — | — | ✅* | — | — |
| `billing.refund` | — | ✅ | — | — | — | — | — | — | — | — | — |

> ✅* = Kasir dibatasi persentase diskon maksimal (configurable)

#### H. Akuntansi & Keuangan
| Permission | Super Admin | Owner | Admin | Dokter | Perawat | Bidan | FO | Apoteker | Kasir | Akuntan | Gudang |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `accounting.journal` | — | ✅ | — | — | — | — | — | — | — | ✅ | — |
| `accounting.ledger` | — | ✅ | — | — | — | — | — | — | — | ✅ | — |
| `accounting.trial-balance` | — | ✅ | — | — | — | — | — | — | — | ✅ | — |
| `accounting.adjustment` | — | ✅ | — | — | — | — | — | — | — | ✅ | — |
| `accounting.financial-report` | — | ✅ | — | — | — | — | — | — | — | ✅ | — |
| `accounting.coa-manage` | — | ✅ | — | — | — | — | — | — | — | ✅ | — |
| `accounting.period-close` | — | ✅ | — | — | — | — | — | — | — | — | — |

#### I. Laporan
| Permission | Super Admin | Owner | Admin | Dokter | Perawat | Bidan | FO | Apoteker | Kasir | Akuntan | Gudang |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `report.patient` | — | ✅ | ✅ | ✅ | — | — | ✅ | — | — | — | — |
| `report.medical` | — | ✅ | — | ✅ | — | — | — | — | — | — | — |
| `report.pharmacy` | — | ✅ | ✅ | — | — | — | — | ✅ | — | — | ✅ |
| `report.financial` | — | ✅ | — | — | — | — | — | — | — | ✅ | — |
| `report.revenue` | — | ✅ | ✅ | — | — | — | — | — | ✅ | ✅ | — |

---

## Spatie Permission Implementation

### Guard
```php
// Menggunakan single guard: 'web'
// Semua role dan permission terdaftar di guard 'web'
```

### Role Seeder Strategy
```php
// Level 1: Sistem
'super-admin'           // Mengelola seluruh platform

// Level 2: Klinik Management
'owner'                 // Pemilik klinik
'admin-klinik'          // Admin pengelola klinik

// Level 3: Medis
'dokter'                // Tenaga medis - dokter
'perawat'               // Tenaga medis - perawat
'bidan'                 // Tenaga medis - bidan

// Level 4: Support
'front-office'          // Pendaftaran & antrian
'apoteker'              // Farmasi - penanggung jawab
'asisten-apoteker'      // Farmasi - asisten

// Level 5: Keuangan
'kasir'                 // Pembayaran
'akuntan'               // Akuntansi & keuangan

// Level 6: Logistik
'staff-gudang'          // Inventaris & logistik
```

### Multiple Role Support
Satu user bisa memiliki lebih dari satu role. Contoh:
- Owner bisa sekaligus menjadi Dokter di kliniknya
- Admin Klinik bisa sekaligus menjadi Kasir

### Clinic-Scoped Permission
Karena user bisa terkait dengan lebih dari satu klinik, perlu **pivot table** `clinic_user` yang menyimpan relasi user ↔ klinik beserta role di klinik tersebut.

```
clinic_user
├── id
├── clinic_id
├── user_id
├── role (dari spatie, tapi difilter per klinik)
├── is_active
├── joined_at
└── timestamps
```

Middleware akan memastikan user hanya bisa mengakses data klinik yang sedang aktif (selected clinic).
