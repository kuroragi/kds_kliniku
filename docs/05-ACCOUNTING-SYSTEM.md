# 05 — Sistem Akuntansi

## Prinsip Dasar

Sistem akuntansi KDS Kliniku menggunakan metode **Double-Entry Bookkeeping** (pembukuan berpasangan). Setiap transaksi bisnis WAJIB memiliki sisi **Debit** dan **Kredit** yang seimbang.

Sistem ini secara otomatis mencatat jurnal dari setiap kegiatan bisnis, sehingga pemilik klinik tidak perlu memahami akuntansi secara mendalam — cukup menjalankan operasional, dan sistem akan mencatat seluruh aktivitas keuangan secara otomatis.

---

## Ketersediaan Berdasarkan Paket

| Fitur | Basic | Professional | Premium |
|-------|:-----:|:------------:|:-------:|
| Invoice & Pembayaran | ✅ | ✅ | ✅ |
| Laporan Pendapatan Sederhana | ✅ | ✅ | ✅ |
| Jurnal Otomatis | — | — | ✅ |
| Chart of Accounts | — | — | ✅ |
| Buku Besar | — | — | ✅ |
| Neraca Saldo | — | — | ✅ |
| Jurnal Penyesuaian | — | — | ✅ |
| Laporan Laba Rugi | — | — | ✅ |
| Laporan Neraca | — | — | ✅ |
| Laporan Arus Kas | — | — | ✅ |
| Tutup Periode | — | — | ✅ |

> Untuk paket Basic & Professional, jurnal tetap dibuat di background (hidden), sehingga jika user upgrade ke Premium, data historis sudah lengkap.

---

## Chart of Accounts (CoA) — Template Default

Struktur CoA mengikuti standar akuntansi Indonesia dengan penyesuaian untuk klinik.

### Kode Akun

| Level 1 | Tipe | Kode Range |
|---------|------|------------|
| 1 - Aset | Asset | 1-0000 s/d 1-9999 |
| 2 - Kewajiban | Liability | 2-0000 s/d 2-9999 |
| 3 - Modal/Ekuitas | Equity | 3-0000 s/d 3-9999 |
| 4 - Pendapatan | Revenue | 4-0000 s/d 4-9999 |
| 5 - Beban | Expense | 5-0000 s/d 5-9999 |

### Detail CoA Template

```
1-0000  ASET
├── 1-1000  Aset Lancar
│   ├── 1-1100  Kas
│   │   ├── 1-1101  Kas Kecil
│   │   └── 1-1102  Kas Besar
│   ├── 1-1200  Bank
│   │   ├── 1-1201  Bank BCA
│   │   ├── 1-1202  Bank Mandiri
│   │   ├── 1-1203  Bank BNI
│   │   └── 1-1299  Bank Lainnya
│   ├── 1-1300  Piutang Usaha
│   │   ├── 1-1301  Piutang Pasien
│   │   ├── 1-1302  Piutang BPJS
│   │   └── 1-1303  Piutang Asuransi
│   ├── 1-1400  Persediaan
│   │   ├── 1-1401  Persediaan Obat
│   │   ├── 1-1402  Persediaan BHP
│   │   └── 1-1403  Persediaan Alat Kesehatan
│   ├── 1-1500  Biaya Dibayar di Muka
│   │   ├── 1-1501  Sewa Dibayar di Muka
│   │   └── 1-1502  Asuransi Dibayar di Muka
│   └── 1-1900  Aset Lancar Lainnya
├── 1-2000  Aset Tetap
│   ├── 1-2100  Tanah
│   ├── 1-2200  Bangunan
│   ├── 1-2201  Akumulasi Penyusutan Bangunan (contra)
│   ├── 1-2300  Peralatan Medis
│   ├── 1-2301  Akumulasi Penyusutan Peralatan Medis (contra)
│   ├── 1-2400  Peralatan Kantor
│   ├── 1-2401  Akumulasi Penyusutan Peralatan Kantor (contra)
│   ├── 1-2500  Kendaraan
│   ├── 1-2501  Akumulasi Penyusutan Kendaraan (contra)
│   └── 1-2900  Aset Tetap Lainnya
└── 1-3000  Aset Lainnya

2-0000  KEWAJIBAN
├── 2-1000  Kewajiban Lancar
│   ├── 2-1100  Utang Usaha / Utang Supplier
│   ├── 2-1200  Utang Pajak
│   │   ├── 2-1201  Utang PPN
│   │   ├── 2-1202  Utang PPh 21
│   │   └── 2-1203  Utang PPh 23
│   ├── 2-1300  Utang Gaji
│   ├── 2-1400  Pendapatan Diterima di Muka
│   └── 2-1900  Kewajiban Lancar Lainnya
└── 2-2000  Kewajiban Jangka Panjang
    ├── 2-2100  Utang Bank
    └── 2-2900  Kewajiban Jangka Panjang Lainnya

3-0000  MODAL / EKUITAS
├── 3-1000  Modal Pemilik
├── 3-2000  Modal Disetor Lainnya
├── 3-3000  Laba Ditahan
└── 3-4000  Laba/Rugi Berjalan

4-0000  PENDAPATAN
├── 4-1000  Pendapatan Usaha
│   ├── 4-1100  Pendapatan Jasa Konsultasi
│   ├── 4-1200  Pendapatan Jasa Tindakan Medis
│   ├── 4-1300  Pendapatan Penjualan Obat
│   ├── 4-1400  Pendapatan BHP
│   ├── 4-1500  Pendapatan Pemeriksaan Lab
│   ├── 4-1600  Pendapatan Administrasi
│   └── 4-1900  Pendapatan Usaha Lainnya
├── 4-2000  Potongan Pendapatan
│   ├── 4-2100  Diskon Penjualan
│   └── 4-2200  Retur Penjualan
└── 4-9000  Pendapatan Non-Operasional
    ├── 4-9100  Pendapatan Bunga
    └── 4-9900  Pendapatan Lain-lain

5-0000  BEBAN
├── 5-1000  Beban Pokok
│   ├── 5-1100  HPP Obat
│   ├── 5-1200  HPP BHP
│   └── 5-1300  HPP Alat Kesehatan
├── 5-2000  Beban Operasional
│   ├── 5-2100  Beban Gaji & Tunjangan
│   ├── 5-2200  Beban Sewa
│   ├── 5-2300  Beban Listrik, Air & Telepon
│   ├── 5-2400  Beban Perlengkapan Kantor
│   ├── 5-2500  Beban Pemeliharaan
│   ├── 5-2600  Beban Penyusutan
│   ├── 5-2700  Beban Asuransi
│   ├── 5-2800  Beban Transportasi
│   └── 5-2900  Beban Operasional Lainnya
├── 5-3000  Beban Administrasi
│   ├── 5-3100  Beban Pajak
│   ├── 5-3200  Beban Administrasi Bank
│   └── 5-3900  Beban Administrasi Lainnya
└── 5-9000  Beban Non-Operasional
    ├── 5-9100  Beban Bunga
    ├── 5-9200  Beban Kerugian Piutang
    ├── 5-9300  Beban Pemusnahan Obat
    └── 5-9900  Beban Lain-lain
```

---

## Jurnal Otomatis

Setiap transaksi bisnis secara otomatis membuat jurnal akuntansi. Berikut mapping transaksi → jurnal:

### 1. Pembayaran Pasien (Cash/Debit/Transfer)

**Trigger:** `InvoicePayment` created, metode = cash/debit/transfer

```
Debit:  1-1100 Kas / 1-1200 Bank     Rp XXX (total bayar)
Credit: 4-1100 Pendapatan Konsultasi  Rp XXX (komponen konsultasi)
Credit: 4-1200 Pendapatan Tindakan    Rp XXX (komponen tindakan)
Credit: 4-1300 Pendapatan Obat        Rp XXX (komponen obat)
Credit: 4-1400 Pendapatan BHP         Rp XXX (komponen BHP)
Credit: 4-1500 Pendapatan Lab         Rp XXX (komponen lab)
Credit: 4-1600 Pendapatan Admin       Rp XXX (komponen admin)
```

### 2. Pembayaran Pasien (Piutang/BPJS/Asuransi)

**Trigger:** `Invoice` finalized, tipe = asuransi/bpjs

```
Debit:  1-1302 Piutang BPJS / 1-1303 Piutang Asuransi  Rp XXX
Credit: 4-1100 Pendapatan Konsultasi                     Rp XXX
Credit: 4-1200 Pendapatan Tindakan                       Rp XXX
... (breakdown per komponen)
```

### 3. Penerimaan Piutang

**Trigger:** `InvoicePayment` untuk invoice yang piutang

```
Debit:  1-1100 Kas / 1-1200 Bank              Rp XXX
Credit: 1-1302 Piutang BPJS / 1-1303 Piutang  Rp XXX
```

### 4. Penerimaan Barang (Beli Tunai)

**Trigger:** `GoodsReceipt` created, dibayar tunai

```
Debit:  1-1401 Persediaan Obat    Rp XXX
Credit: 1-1100 Kas / 1-1200 Bank  Rp XXX
```

### 5. Penerimaan Barang (Kredit/Utang)

**Trigger:** `GoodsReceipt` created, belum dibayar

```
Debit:  1-1401 Persediaan Obat   Rp XXX
Credit: 2-1100 Utang Supplier    Rp XXX
```

### 6. Pembayaran Utang Supplier

**Trigger:** Pembayaran ke supplier dicatat

```
Debit:  2-1100 Utang Supplier     Rp XXX
Credit: 1-1100 Kas / 1-1200 Bank  Rp XXX
```

### 7. Dispensing Obat (HPP)

**Trigger:** `Prescription` status = dispensed

```
Debit:  5-1100 HPP Obat           Rp XXX (harga beli × qty)
Credit: 1-1401 Persediaan Obat    Rp XXX
```

### 8. Pemakaian BHP

**Trigger:** `VisitTreatmentItem` created (BHP terpakai)

```
Debit:  5-1200 HPP BHP            Rp XXX
Credit: 1-1402 Persediaan BHP     Rp XXX
```

### 9. Stok Opname — Selisih Kurang

**Trigger:** `StockOpname` approved, qty fisik < qty sistem

```
Debit:  5-9900 Beban Lain-lain    Rp XXX (selisih × harga beli)
Credit: 1-1401 Persediaan Obat    Rp XXX
```

### 10. Stok Opname — Selisih Lebih

**Trigger:** `StockOpname` approved, qty fisik > qty sistem

```
Debit:  1-1401 Persediaan Obat    Rp XXX
Credit: 4-9900 Pendapatan Lain    Rp XXX
```

### 11. Retur ke Supplier (Belum Bayar)

**Trigger:** `SupplierReturn` completed, masih utang

```
Debit:  2-1100 Utang Supplier     Rp XXX
Credit: 1-1401 Persediaan Obat    Rp XXX
```

### 12. Retur ke Supplier (Sudah Bayar)

**Trigger:** `SupplierReturn` completed, sudah dibayar

```
Debit:  1-1300 Piutang Usaha      Rp XXX (atau kas jika langsung diganti)
Credit: 1-1401 Persediaan Obat    Rp XXX
```

### 13. Diskon Penjualan

**Trigger:** `Invoice` dengan discount_amount > 0

```
Debit:  4-2100 Diskon Penjualan   Rp XXX
Credit: 1-1100 Kas (pengurang)    Rp XXX
```
> Atau bisa dimasukkan sebagai pengurang saat jurnal pembayaran

### 14. Void Invoice

**Trigger:** `Invoice` status → void

```
(Reverse semua jurnal terkait invoice tersebut)
```

### 15. Refund

**Trigger:** `Refund` completed

```
Debit:  4-2200 Retur Penjualan    Rp XXX
Credit: 1-1100 Kas / 1-1200 Bank  Rp XXX
```

### 16. Pemusnahan Obat Expired

**Trigger:** Pencatatan pemusnahan obat

```
Debit:  5-9300 Beban Pemusnahan   Rp XXX
Credit: 1-1401 Persediaan Obat    Rp XXX
```

---

## Implementasi Auto-Journal

### Service Class: `AccountingService`

```php
class AccountingService
{
    // Entry point untuk membuat jurnal otomatis
    public function createAutoJournal(
        int $clinicId,
        string $sourceType,
        int $sourceId,
        string $description,
        array $entries // [['account_code' => '1-1100', 'debit' => 100000, 'credit' => 0], ...]
    ): Journal

    // Mapping payment method → account
    public function getPaymentAccount(PaymentMethod $method): ChartOfAccount

    // Breakdown invoice items → revenue accounts
    public function getRevenueAccounts(Invoice $invoice): array

    // Reverse journal (untuk void/cancel)
    public function reverseJournal(Journal $journal, string $reason): Journal

    // Generate laporan
    public function getTrialBalance(int $clinicId, string $periodId): Collection
    public function getIncomeStatement(int $clinicId, string $periodId): array
    public function getBalanceSheet(int $clinicId, string $periodId): array
    public function getCashFlow(int $clinicId, string $periodId): array
}
```

### Event-Driven Approach

Menggunakan Laravel Events untuk trigger jurnal otomatis:

```php
// Events
InvoicePaymentCreated::class    → CreatePaymentJournal listener
GoodsReceiptCreated::class      → CreatePurchaseJournal listener
PrescriptionDispensed::class    → CreateHPPJournal listener
StockOpnameApproved::class      → CreateAdjustmentJournal listener
InvoiceVoided::class            → ReverseInvoiceJournal listener
RefundCompleted::class          → CreateRefundJournal listener
```

### Activity Log Integration

Setiap jurnal yang dibuat juga dicatat di activity log (kuroragi):

```php
$logger->transaction("Jurnal #{$journal->journal_number} dibuat otomatis", [
    'journal_id' => $journal->id,
    'source' => $sourceType,
    'total_debit' => $totalDebit,
    'total_credit' => $totalCredit,
]);
```

---

## Siklus Akuntansi

```
[1. Transaksi Bisnis Terjadi]
         │
         ▼
[2. Jurnal Otomatis / Manual]
    - Auto: dari trigger event
    - Manual: input oleh akuntan
         │
         ▼
[3. Posting ke Buku Besar]
    - Otomatis saat jurnal status = posted
    - Buku besar = kumpulan jurnal per akun
         │
         ▼
[4. Neraca Saldo]
    - Generate dari buku besar
    - Total Debit harus = Total Kredit
    - Jika tidak balance → cari kesalahan
         │
         ▼
[5. Jurnal Penyesuaian]
    - Penyusutan aset
    - Beban dibayar di muka yang sudah jadi beban
    - Pendapatan diterima di muka yang sudah terealisasi
    - Biaya yang masih harus dibayar
    - Input manual oleh akuntan
         │
         ▼
[6. Neraca Saldo Setelah Penyesuaian]
    - Neraca saldo + jurnal penyesuaian
         │
         ▼
[7. Laporan Keuangan]
    ├── Laporan Laba Rugi
    │     Pendapatan - Beban = Laba/Rugi
    │
    ├── Laporan Posisi Keuangan (Neraca)
    │     Aset = Kewajiban + Ekuitas
    │
    └── Laporan Arus Kas
          Arus kas operasional + investasi + pendanaan
         │
         ▼
[8. Tutup Periode]
    - Tutup akun pendapatan & beban ke Laba Ditahan
    - Saldo awal periode berikutnya = saldo akhir periode ini
    - Periode terkunci, tidak bisa diubah
```

---

## Laporan Keuangan (Output PDF — dompdf)

### Laporan Laba Rugi (Income Statement)
```
╔══════════════════════════════════════════════════════╗
║           KLINIK SEHAT SEJAHTERA                     ║
║           LAPORAN LABA RUGI                          ║
║     Periode: 1 Januari 2026 - 31 Januari 2026       ║
╠══════════════════════════════════════════════════════╣
║                                                      ║
║  PENDAPATAN USAHA                                    ║
║    Pendapatan Jasa Konsultasi     Rp  15.000.000     ║
║    Pendapatan Jasa Tindakan       Rp  25.000.000     ║
║    Pendapatan Penjualan Obat      Rp  20.000.000     ║
║    Pendapatan BHP                 Rp   5.000.000     ║
║    Pendapatan Pemeriksaan Lab     Rp   8.000.000     ║
║    Pendapatan Administrasi        Rp   3.000.000     ║
║                                   ───────────────    ║
║  Total Pendapatan Usaha           Rp  76.000.000     ║
║                                                      ║
║  POTONGAN PENDAPATAN                                 ║
║    Diskon Penjualan               Rp  (1.500.000)    ║
║                                   ───────────────    ║
║  PENDAPATAN BERSIH                Rp  74.500.000     ║
║                                                      ║
║  BEBAN POKOK                                         ║
║    HPP Obat                       Rp  12.000.000     ║
║    HPP BHP                        Rp   2.500.000     ║
║                                   ───────────────    ║
║  Total Beban Pokok                Rp  14.500.000     ║
║                                                      ║
║  LABA KOTOR                       Rp  60.000.000     ║
║                                                      ║
║  BEBAN OPERASIONAL                                   ║
║    Beban Gaji & Tunjangan         Rp  25.000.000     ║
║    Beban Sewa                     Rp   5.000.000     ║
║    Beban Listrik, Air & Telepon   Rp   2.000.000     ║
║    Beban Penyusutan               Rp   1.500.000     ║
║    Beban Operasional Lainnya      Rp   1.000.000     ║
║                                   ───────────────    ║
║  Total Beban Operasional          Rp  34.500.000     ║
║                                                      ║
║  LABA OPERASIONAL                 Rp  25.500.000     ║
║                                                      ║
║  PENDAPATAN/BEBAN LAIN-LAIN                          ║
║    Pendapatan Bunga               Rp     200.000     ║
║    Beban Administrasi Bank        Rp    (150.000)    ║
║                                   ───────────────    ║
║  Total Lain-lain                  Rp      50.000     ║
║                                                      ║
║  ═══════════════════════════════════════════════      ║
║  LABA BERSIH                      Rp  25.550.000     ║
║  ═══════════════════════════════════════════════      ║
╚══════════════════════════════════════════════════════╝
```

### Format Terbilang
Menggunakan `GeneralHelper::getTerbilang()` untuk menampilkan angka dalam kata:
> "Dua puluh lima juta lima ratus lima puluh ribu rupiah"

### Format Tanggal
Menggunakan `GeneralHelper::convertDateToIndo()` untuk format tanggal Indonesia:
> "2 April 2026 00:00:00" atau `convertDateToIndoShort()` → "02 Apr 2026"

---

## Mapping Akun Otomatis (Configurable per Klinik)

Di `clinic_settings`, setiap klinik bisa mengkonfigurasi mapping akun default:

```json
{
  "accounting_mapping": {
    "cash_account": "1-1101",
    "bank_accounts": {
      "bca": "1-1201",
      "mandiri": "1-1202"
    },
    "receivable_patient": "1-1301",
    "receivable_bpjs": "1-1302",
    "receivable_insurance": "1-1303",
    "inventory_medicine": "1-1401",
    "inventory_bhp": "1-1402",
    "payable_supplier": "2-1100",
    "revenue_consultation": "4-1100",
    "revenue_treatment": "4-1200",
    "revenue_medicine": "4-1300",
    "revenue_bhp": "4-1400",
    "revenue_lab": "4-1500",
    "revenue_admin": "4-1600",
    "cogs_medicine": "5-1100",
    "cogs_bhp": "5-1200",
    "discount_sales": "4-2100",
    "expense_disposal": "5-9300",
    "expense_other": "5-9900",
    "income_other": "4-9900"
  }
}
```

Ini memungkinkan setiap klinik memiliki mapping yang berbeda tanpa mengubah kode program.
