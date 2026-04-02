# 07 — Sistem Subscription & Billing Platform

## Definisi Paket

### Basic
**Target:** Klinik kecil, praktek dokter mandiri

| Fitur | Nilai |
|-------|-------|
| Jumlah Klinik | 1 |
| Jumlah User | Max 10 |
| Pendaftaran & Antrian | ✅ |
| Rekam Medis Elektronik | ✅ |
| Farmasi / Apotek | ❌ |
| Gudang / Inventaris | ❌ |
| Billing & Pembayaran | ✅ (sederhana) |
| Akuntansi | ❌ (jurnal tetap tercatat di background) |
| Laporan | Dasar (pasien & pendapatan) |
| Import/Export Excel | ✅ |
| Cetak PDF | ✅ |
| Support | Email (24-48 jam) |

### Professional
**Target:** Klinik menengah dengan apotek

| Fitur | Nilai |
|-------|-------|
| Jumlah Klinik | Max 3 |
| Jumlah User | Max 30 |
| Pendaftaran & Antrian | ✅ |
| Rekam Medis Elektronik | ✅ |
| Farmasi / Apotek | ✅ |
| Gudang / Inventaris | ✅ |
| Billing & Pembayaran | ✅ (lengkap) |
| Akuntansi | ❌ (jurnal tetap tercatat di background) |
| Laporan | Menengah (pasien, medis, farmasi, pendapatan) |
| Import/Export Excel | ✅ |
| Cetak PDF | ✅ |
| Support | Email (12-24 jam) + WhatsApp |

### Premium
**Target:** Klinik besar, jaringan klinik

| Fitur | Nilai |
|-------|-------|
| Jumlah Klinik | Unlimited |
| Jumlah User | Unlimited |
| Pendaftaran & Antrian | ✅ |
| Rekam Medis Elektronik | ✅ |
| Farmasi / Apotek | ✅ |
| Gudang / Inventaris | ✅ |
| Billing & Pembayaran | ✅ (lengkap + multi-payment) |
| Akuntansi | ✅ (lengkap) |
| Laporan | Semua laporan |
| Import/Export Excel | ✅ |
| Cetak PDF | ✅ |
| Support | Prioritas (1-6 jam) + WhatsApp + Remote |

---

## Struktur Harga

### Tabel `packages`
```json
[
  {
    "name": "Basic",
    "slug": "basic",
    "features": {
      "max_clinics": 1,
      "max_users": 10,
      "modules": ["auth", "dashboard", "clinic", "user", "master", "registration", "emr", "billing-simple", "report-basic"],
      "pharmacy": false,
      "inventory": false,
      "accounting": false,
      "import_export": true,
      "pdf_print": true
    }
  },
  {
    "name": "Professional",
    "slug": "professional",
    "features": {
      "max_clinics": 3,
      "max_users": 30,
      "modules": ["auth", "dashboard", "clinic", "user", "master", "registration", "emr", "pharmacy", "inventory", "billing", "report-medium"],
      "pharmacy": true,
      "inventory": true,
      "accounting": false,
      "import_export": true,
      "pdf_print": true
    }
  },
  {
    "name": "Premium",
    "slug": "premium",
    "features": {
      "max_clinics": -1,
      "max_users": -1,
      "modules": ["all"],
      "pharmacy": true,
      "inventory": true,
      "accounting": true,
      "import_export": true,
      "pdf_print": true
    }
  }
]
```

### Tabel `package_prices`
```
| Package      | 1 Bulan     | 3 Bulan (5%)  | 6 Bulan (10%)  | 12 Bulan (20%) |
|-------------|-------------|---------------|----------------|----------------|
| Basic       | Rp 299.000  | Rp 852.150    | Rp 1.614.600   | Rp 2.870.400   |
| Professional| Rp 599.000  | Rp 1.707.150  | Rp 3.234.600   | Rp 5.750.400   |
| Premium     | Rp 999.000  | Rp 2.847.150  | Rp 5.394.600   | Rp 9.590.400   |
```

> Harga bisa diubah oleh Super Admin dari panel admin

---

## Alur Subscription

### Registrasi Baru → Subscribe

```
┌────────────────────────────────────────┐
│ 1. User melakukan registrasi akun      │
│    - Mengisi form registrasi           │
│    - Email verifikasi terkirim         │
│    - User verifikasi email             │
└──────────────┬─────────────────────────┘
               │
               ▼
┌────────────────────────────────────────┐
│ 2. User login → Redirect ke pilih     │
│    paket (jika belum ada subscription) │
│    - Halaman perbandingan paket        │
│    - User pilih paket                  │
└──────────────┬─────────────────────────┘
               │
               ▼
┌────────────────────────────────────────┐
│ 3. Pilih durasi langganan              │
│    - 1 / 3 / 6 / 12 bulan             │
│    - Tampilkan total + diskon          │
└──────────────┬─────────────────────────┘
               │
               ▼
┌────────────────────────────────────────┐
│ 4. Pilih metode pembayaran             │
│    - Transfer Bank (manual)            │
│    - (Future: Payment Gateway)         │
└──────────────┬─────────────────────────┘
               │
               ▼
┌────────────────────────────────────────┐
│ 5. Halaman instruksi pembayaran        │
│    - Nomor rekening tujuan             │
│    - Jumlah yang harus dibayar         │
│    - Batas waktu pembayaran (24 jam)   │
│    - Upload bukti transfer             │
└──────────────┬─────────────────────────┘
               │
               ▼
┌────────────────────────────────────────┐
│ 6. Super Admin verifikasi (manual)     │
│    - Cek bukti transfer                │
│    - Approve → subscription aktif      │
│    - Reject → kirim notif + alasan     │
└──────────────┬─────────────────────────┘
               │
               ▼ (setelah approved)
┌────────────────────────────────────────┐
│ 7. Subscription aktif                  │
│    - Status: active                    │
│    - started_at: now                   │
│    - expired_at: now + durasi          │
│    - User bisa setup klinik            │
└────────────────────────────────────────┘
```

### Perpanjangan (Renewal)

```
┌─────────────────────────────────────────┐
│ Notifikasi Reminder:                     │
│  - H-30: Email "Langganan hampir habis" │
│  - H-14: Email + banner dashboard       │
│  - H-7:  Email + banner + popup         │
│  - H-3:  Email harian                   │
│  - H-1:  Email urgent                   │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│ Owner klik "Perpanjang" di dashboard     │
│  - Pilih paket (bisa ganti)             │
│  - Pilih durasi                         │
│  - Bayar                                │
│  - Verifikasi → expired_at diperpanjang │
└─────────────────────────────────────────┘
```

### Expired → Grace Period → Suspend

```
┌─────────────────────────────────────────┐
│ Subscription Expired                     │
│  - Status: expired                       │
│  - Grace period: 7 hari                 │
│  - Selama grace period:                 │
│    • Dashboard menampilkan banner merah  │
│    • Bisa view data (read-only)         │
│    • Tidak bisa input transaksi baru    │
│    • Tombol "Perpanjang Sekarang"       │
└──────────────┬──────────────────────────┘
               │ (setelah 7 hari)
               ▼
┌─────────────────────────────────────────┐
│ Subscription Suspended                   │
│  - Status: suspended                     │
│  - Akses ditutup total                  │
│  - Halaman: "Langganan Anda telah       │
│    berakhir. Hubungi kami atau           │
│    perpanjang untuk mengakses data."     │
│  - Data tetap tersimpan 90 hari         │
└──────────────┬──────────────────────────┘
               │ (setelah 90 hari tanpa renewal)
               ▼
┌─────────────────────────────────────────┐
│ Data Archived                            │
│  - Data di-export otomatis (backup)     │
│  - Data dihapus dari active database    │
│  - File backup tersedia 30 hari         │
│  - Setelah 30 hari: data dihapus permanen│
└─────────────────────────────────────────┘
```

### Upgrade / Downgrade

```
┌─────────────────────────────────────────┐
│ UPGRADE (misal Basic → Professional)     │
│                                          │
│ Kalkulasi:                               │
│  - Sisa hari subscription saat ini      │
│  - Hitung nilai sisa (pro-rata)         │
│  - Harga paket baru per hari            │
│  - Selisih = harga baru - nilai sisa    │
│  - User bayar selisih                   │
│  - expired_at tetap sama                │
│  - Fitur langsung aktif setelah bayar   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ DOWNGRADE (misal Premium → Professional) │
│                                          │
│ Kebijakan:                               │
│  - Berlaku di periode berikutnya        │
│  - Tidak ada refund untuk periode aktif │
│  - Warning: fitur yang akan hilang      │
│  - Jika klinik > max_clinics:           │
│    → harus pilih klinik yang aktif      │
│    → klinik lain di-nonaktifkan         │
│  - Jika user > max_users:              │
│    → harus kurangi user                 │
└─────────────────────────────────────────┘
```

---

## Feature Gate Implementation

### Middleware: `CheckSubscription`

```php
class CheckSubscription
{
    public function handle($request, Closure $next)
    {
        $user = auth()->user();
        $subscription = $user->activeSubscription();

        if (!$subscription) {
            return redirect()->route('subscription.choose');
        }

        if ($subscription->isExpired()) {
            if ($subscription->inGracePeriod()) {
                // Allow read-only
                if ($request->isMethod('POST') || $request->isMethod('PUT') || $request->isMethod('DELETE')) {
                    abort(403, 'Langganan Anda telah berakhir. Perpanjang untuk melanjutkan.');
                }
            } else {
                return redirect()->route('subscription.expired');
            }
        }

        return $next($request);
    }
}
```

### Middleware: `CheckFeature`

```php
class CheckFeature
{
    public function handle($request, Closure $next, string $feature)
    {
        $subscription = auth()->user()->activeSubscription();
        $features = $subscription->package->features;

        if (!($features[$feature] ?? false)) {
            abort(403, 'Fitur ini tidak tersedia dalam paket Anda.');
        }

        return $next($request);
    }
}

// Penggunaan di route:
Route::middleware(['check.feature:pharmacy'])->group(function () {
    // Pharmacy routes
});
```

### Blade Directive

```php
// AppServiceProvider
Blade::if('feature', function (string $feature) {
    $sub = auth()->user()?->activeSubscription();
    return $sub && ($sub->package->features[$feature] ?? false);
});

// Di blade:
@feature('pharmacy')
    <a href="/pharmacy">Apotek</a>
@endfeature

@feature('accounting')
    <a href="/accounting">Akuntansi</a>
@endfeature
```

---

## Template Klinik/Duplication System

Saat owner membuat klinik baru, sistem menduplikasi dari **klinik template** (`clinics.is_template = true`).

### Data yang Diduplikasi:

1. **departments** — Poli/departemen default
2. **treatment_categories** — Kategori tindakan default
3. **treatments** — Daftar tindakan default + tarif
4. **diagnosis_categories** — Kategori diagnosa
5. **diagnoses** — Daftar ICD-10 (subset yang umum)
6. **medicine_categories** — Kategori obat default
7. **units** — Satuan default
8. **patient_categories** — Kategori pasien (Umum, BPJS, Asuransi)
9. **payment_methods** — Metode pembayaran default
10. **chart_of_accounts** — CoA template (from `05-ACCOUNTING-SYSTEM.md`)
11. **medical_letter_templates** — Template surat medis
12. **clinic_settings** — Pengaturan default

### Implementasi:

```php
class ClinicTemplateService
{
    public function duplicateFromTemplate(Clinic $newClinic): void
    {
        $template = Clinic::where('is_template', true)->first();

        $tables = [
            'departments',
            'treatment_categories',
            'treatments',
            'diagnosis_categories',
            'diagnoses',
            'medicine_categories',
            'units',
            'patient_categories',
            'payment_methods',
            'chart_of_accounts',
            'medical_letter_templates',
        ];

        DB::transaction(function () use ($template, $newClinic, $tables) {
            foreach ($tables as $table) {
                $this->duplicateTable($template->id, $newClinic->id, $table);
            }

            $this->duplicateSettings($template->id, $newClinic->id);
        });

        // Log activity
        app('kuroragi.activity')->log([
            'level' => 'info',
            'category' => 'clinic',
            'message' => "Klinik '{$newClinic->name}' dibuat dari template",
            'meta' => ['clinic_id' => $newClinic->id],
        ]);
    }
}
```
