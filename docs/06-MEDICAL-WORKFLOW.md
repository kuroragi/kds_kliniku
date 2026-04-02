# 06 — Alur Medis (Medical Workflow)

## Overview

Alur medis mengikuti standar **SOAP** (Subjective, Objective, Assessment, Plan) yang merupakan standar internasional pencatatan rekam medis. Ditambah tahapan triase di awal dan dispensing obat di akhir.

---

## Tahapan Lengkap Pemeriksaan

```
┌─────────────────────────────────────────────────────────────────────┐
│                    ALUR PEMERIKSAAN MEDIS KLINIK                    │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐     │
│  │   1.     │    │   2.     │    │   3.     │    │   4.     │     │
│  │ REGISTRASI│───▶│  TRIASE  │───▶│ANAMNESA  │───▶│ PEMERIK- │     │
│  │          │    │  (Vital  │    │(Subjective│    │ SAAN     │     │
│  │ [FO]     │    │  Signs)  │    │          │    │ FISIK    │     │
│  │          │    │ [Perawat]│    │ [Dokter] │    │(Objective)│     │
│  └──────────┘    └──────────┘    └──────────┘    │ [Dokter] │     │
│                                                   └────┬─────┘     │
│                                                        │           │
│                                                        ▼           │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐     │
│  │   8.     │    │   7.     │    │   6.     │    │   5.     │     │
│  │ EDUKASI  │◀───│  RESEP   │◀───│TREATMENT │◀───│DIAGNOSA  │     │
│  │ PASIEN   │    │(Prescrip-│    │(Tindakan)│    │(Assessment│     │
│  │          │    │  tion)   │    │          │    │          │     │
│  │ [Dokter] │    │ [Dokter] │    │ [Dokter] │    │ [Dokter] │     │
│  └────┬─────┘    └──────────┘    └──────────┘    └──────────┘     │
│       │                                                            │
│       ▼                                    ┌─────────┐             │
│  ┌──────────┐    ┌──────────┐    ┌────────┐│         │             │
│  │   9.     │    │  10.     │    │  11.   ││  12.    │             │
│  │ RESUME   │───▶│ APOTEK   │───▶│BILLING ││PEMBAYAR-│             │
│  │ MEDIS    │    │(Dispens- │    │(Invoice)││  AN     │             │
│  │          │    │  ing)    │    │        ││         │             │
│  │ [Dokter] │    │[Apoteker]│    │[Kasir] ││ [Kasir] │             │
│  └──────────┘    └──────────┘    └────────┘└─────────┘             │
│                                                                     │
│  * Tahap 5 (Pemeriksaan Penunjang) opsional, dilakukan antara      │
│    tahap 4 dan 6 jika diperlukan                                    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Detail Setiap Tahapan

### Tahap 1: Registrasi (Front Office)

**PIC:** Front Office / Resepsionis
**Status Visit:** `registered`

| Field | Tipe | Keterangan |
|-------|------|------------|
| Pasien | Select/Search | Cari pasien existing atau tambah baru |
| Tanggal Kunjungan | Date | Default: hari ini |
| Poli | Select | Dari master `departments` |
| Dokter | Select | Dari `doctor_schedules` yang aktif hari ini |
| Ruangan | Auto | Dari jadwal dokter |
| Kategori Pasien | Select | Umum, BPJS, Asuransi |
| Penjamin | Select | Jika asuransi/BPJS |
| No. Antrian | Auto-generate | Format per poli per hari |

**Output:** Visit record + nomor antrian

---

### Tahap 2: Triase & Vital Sign (Perawat)

**PIC:** Perawat
**Status Visit:** `waiting_triage` → `in_triage`
**Tabel:** `vital_signs`

| Field | Satuan | Normal Range |
|-------|--------|-------------|
| Tekanan Darah Sistol | mmHg | 90 - 120 |
| Tekanan Darah Diastol | mmHg | 60 - 80 |
| Suhu Tubuh | °C | 36.1 - 37.2 |
| Nadi | x/menit | 60 - 100 |
| Pernapasan | x/menit | 12 - 20 |
| SpO2 | % | 95 - 100 |
| Berat Badan | kg | — |
| Tinggi Badan | cm | — |
| BMI | auto | <18.5 / 18.5-24.9 / 25-29.9 / ≥30 |
| Skala Nyeri | 0-10 | 0 = tidak nyeri |
| Level Triase | select | Emergency / Urgent / Normal |
| Catatan Perawat | text | Keluhan singkat |

**Fitur:**
- Highlight otomatis jika nilai di luar normal range (warna merah)
- BMI auto-calculate dari BB & TB
- Riwayat vital sign kunjungan sebelumnya sebagai rujukan

---

### Tahap 3: Anamnesa — Subjective (Dokter)

**PIC:** Dokter
**Status Visit:** `waiting_doctor` → `in_examination`
**Tabel:** `anamneses`

| Field | Keterangan |
|-------|------------|
| Keluhan Utama | Keluhan yang membawa pasien datang |
| Riwayat Penyakit Sekarang | Onset, lokasi, durasi, karakter, faktor pemberat/peringanan, gejala penyerta |
| Riwayat Penyakit Dahulu | Penyakit sebelumnya yang relevan |
| Riwayat Penyakit Keluarga | Penyakit herediter/keturunan |
| Riwayat Alergi | Alergi obat, makanan, lingkungan (auto-load dari profil pasien) |
| Riwayat Pengobatan | Obat yang sedang dikonsumsi |
| Riwayat Sosial | Merokok, alkohol, olahraga, pekerjaan |
| Review of Systems | Check per sistem organ (JSON) |

**Review of Systems (RoS):**
```json
{
  "general": "baik / tidak ada keluhan",
  "head": "",
  "eyes": "",
  "ears_nose_throat": "",
  "cardiovascular": "",
  "respiratory": "",
  "gastrointestinal": "",
  "genitourinary": "",
  "musculoskeletal": "",
  "neurological": "",
  "skin": "",
  "psychiatric": "",
  "endocrine": "",
  "hematologic": ""
}
```

**Fitur:**
- Quick-template untuk keluhan umum (ISPA, diare, demam, dll)
- Auto-load riwayat alergi dari profil pasien
- Lihat riwayat anamnesa kunjungan sebelumnya

---

### Tahap 4: Pemeriksaan Fisik — Objective (Dokter)

**PIC:** Dokter
**Tabel:** `physical_examinations`

| Field | Keterangan |
|-------|------------|
| Keadaan Umum | Baik / Tampak sakit ringan / sedang / berat |
| Kesadaran | Composmentis, Somnolen, Sopor, Koma |
| GCS (E/V/M) | Eye 1-4 / Verbal 1-5 / Motor 1-6 |
| Kepala | Normocephali, deformitas, dll |
| Mata | Konjungtiva, sklera, pupil, visus |
| THT | Telinga, hidung, tenggorokan, tonsil |
| Leher | KGB, tiroid, JVP |
| Dada/Thorax | Inspeksi, palpasi, perkusi, auskultasi (jantung & paru) |
| Abdomen | Inspeksi, auskultasi, palpasi, perkusi |
| Ekstremitas Atas | Edema, sianosis, akral, CRT |
| Ekstremitas Bawah | Edema, sianosis, akral, CRT |
| Kulit | Lesi, ruam, turgor |
| Neurologis | Refleks, sensorik, motorik |
| Temuan Lainnya | Free text |

**Fitur:**
- Template pemeriksaan cepat "Dalam Batas Normal" (satu klik isi semua normal)
- Per-field bisa diisi atau skip (nullable)

---

### Tahap 4.5: Pemeriksaan Penunjang — Optional (Dokter)

**PIC:** Dokter + Petugas Lab
**Tabel:** `supporting_examinations`

| Jenis Pemeriksaan | Contoh |
|-------------------|--------|
| Laboratorium Darah | Darah lengkap, GDS, kolesterol, dll |
| Laboratorium Urine | Urinalisis |
| Radiologi | Rontgen, CT Scan |
| USG | USG Abdomen, USG Obstetri |
| EKG | Elektrokardiogram |
| Lainnya | Spirometri, audiometri, dll |

**Fitur:**
- Pilih jenis pemeriksaan dari template
- Input hasil manual atau upload file
- Tampilkan nilai normal sebagai referensi
- Dokter bisa menulis interpretasi
- Tindakan ini juga dikenakan biaya → masuk billing

---

### Tahap 5: Diagnosa — Assessment (Dokter)

**PIC:** Dokter
**Tabel:** `visit_diagnoses`

| Field | Keterangan |
|-------|------------|
| Diagnosa Utama (Primary) | Wajib, pilih dari ICD-10 (searchable) |
| Diagnosa Sekunder | Opsional, bisa multiple |
| Diagnosa Keperawatan | Opsional |
| Catatan Diagnosa | Free text |

**Fitur:**
- Search ICD-10 by kode atau nama (live search)
- Quick-pick dari diagnosa yang sering digunakan (favorit dokter)
- Riwayat diagnosa pasien sebelumnya
- Multiple diagnosa sekunder

---

### Tahap 6: Treatment / Tindakan — Plan (Dokter)

**PIC:** Dokter
**Tabel:** `visit_treatments`, `visit_treatment_items`

| Field | Keterangan |
|-------|------------|
| Tindakan | Pilih dari master `treatments` (searchable, multiple) |
| Jumlah | Per tindakan |
| Harga | Auto-fill dari master, bisa di-override |
| BHP yang Digunakan | Pilih dari master `medicines` (type=bhp) |
| Jumlah BHP | Per item |
| Catatan Tindakan | Free text |
| Dokter Pelaksana | Auto (login user) |
| Perawat Pendamping | Select (opsional) |

**Fitur:**
- Harga otomatis dari master tarif
- BHP otomatis mengurangi stok saat disimpan
- Subtotal auto-calculate
- Riwayat tindakan pasien sebelumnya

---

### Tahap 7: Resep / Prescription (Dokter)

**PIC:** Dokter
**Tabel:** `prescriptions`, `prescription_items`, `prescription_compound_items`

#### Resep Regular (Obat Jadi)
| Field | Keterangan |
|-------|------------|
| Obat | Pilih dari formularium klinik (searchable) |
| Dosis | Misal: 500mg |
| Frekuensi | Misal: 3x1 (pilih dari template) |
| Durasi | Jumlah hari |
| Aturan Pakai | Sebelum makan / Sesudah makan / Saat makan |
| Jumlah | Auto-calc: frekuensi × durasi (bisa override) |
| Catatan | Khusus untuk apoteker |

#### Resep Racikan (Compound)
| Field | Keterangan |
|-------|------------|
| Nama Racikan | Free text |
| Komposisi | Multiple obat + jumlah masing-masing |
| Frekuensi | Misal: 3x1 |
| Durasi | Jumlah hari |
| Jumlah Bungkus | Auto-calc atau manual |
| Aturan Pakai | Free text |

**Fitur:**
- Cek stok real-time (highlight merah jika stok tidak cukup)
- Alert alergi pasien (dari profil)
- Basic drug interaction check (warning)
- Template resep untuk penyakit umum
- Copy resep dari kunjungan sebelumnya
- Tombol "Kirim ke Apotek" → mengubah status resep

---

### Tahap 8: Edukasi Pasien (Dokter)

**PIC:** Dokter
**Tabel:** `patient_educations`

| Field | Keterangan |
|-------|------------|
| Isi Edukasi | Penjelasan tentang penyakit, pengobatan |
| Instruksi Pulang | Apa yang harus dilakukan pasien di rumah |
| Catatan Diet | Pantangan dan anjuran makanan |
| Catatan Aktivitas | Aktivitas yang boleh dan tidak boleh |
| Jadwal Kontrol | Date picker untuk tanggal kontrol berikutnya |

---

### Tahap 9: Resume Medis (Dokter)

**PIC:** Dokter
**Sumber:** Gabungan dari semua tahapan sebelumnya

**Output Resume SOAP:**
```
═══════════════════════════════════════════
RESUME MEDIS KUNJUNGAN
Tanggal: 2 April 2026
No. RM: RM-202604-001
Pasien: Ahmad Sudirman (L/45th)
Dokter: dr. Ratna Sari, Sp.PD
═══════════════════════════════════════════

[S] SUBJECTIVE
Keluhan Utama: Demam 3 hari, batuk berdahak
RPS: Demam naik turun, batuk dengan dahak 
     kuning kental, pilek, nyeri tenggorokan.

[O] OBJECTIVE
Vital Sign: TD 120/80, N 88, S 38.2°C, RR 20
            BB 65kg, TB 170cm, BMI 22.5
Pem. Fisik: Tonsil hiperemis T2/T2
            Rhonki +/+ basal paru

[A] ASSESSMENT
Dx Utama: J06.9 - Acute URTI, unspecified
Dx Sekunder: J20.9 - Acute bronchitis

[P] PLAN
Tindakan: Nebulisasi NaCl 0.9%
Resep:
  1. Amoxicillin 500mg    3x1  5 hari  (ac)
  2. Paracetamol 500mg    3x1  3 hari  (pc)
  3. Ambroxol 30mg        3x1  5 hari  (pc)
  4. Loratadine 10mg      1x1  5 hari  (malam)
Edukasi: Istirahat cukup, banyak minum air
Kontrol: 7 April 2026
═══════════════════════════════════════════
```

**Surat Medis (opsional):**
- Generate surat sakit, rujukan, dll dari template
- Auto-fill data dari kunjungan
- Cetak PDF (dompdf)

---

### Tahap 10: Dispensing Apotek (Apoteker)

**PIC:** Apoteker + Asisten Apoteker
**Tabel:** Update `prescriptions` status

**Workflow Apotek:**

```
[Resep Masuk]                    Status: 'sent'
     │
     ▼
[Verifikasi Resep]              Apoteker:
  - Cek kelengkapan resep         - Nama, dosis, jumlah benar?
  - Cek dosis aman?               - Ada interaksi obat?
  - Cek alergi pasien             - Stok tersedia?
  - Jika ada masalah → konfirmasi ke dokter
     │
     ▼
[Siapkan Obat]                  Status: 'preparing'
  - Asisten apoteker ambil obat   Asisten:
  - Hitung jumlah                 - Ambil dari rak
  - Untuk racikan: timbang,       - Hitung, kemas
    campur, kemas
     │
     ▼
[Verifikasi Akhir]              Status: 'verified'
  - Apoteker cek ulang            Apoteker:
  - Cocokkan dengan resep         - Double-check
  - Buat label/etiket
     │
     ▼
[Penyerahan Obat]               Status: 'dispensed'
  - Serahkan ke pasien            Apoteker/Asisten:
  - KIE (Komunikasi, Informasi,  - Jelaskan aturan pakai
    Edukasi)                      - Efek samping
  - Pasien tanda tangan            - Penyimpanan
     │
     ▼
[Stok Terkurangi Otomatis]
  - Update medicine_stocks
  - Insert stock_movements
  - Auto-jurnal HPP
```

---

### Tahap 11: Billing (Kasir)

**PIC:** Kasir
**Detail:** Lihat modul `BILL` di `03-MODULES.md`

Auto-generate invoice dari:
- Biaya registrasi (dari `clinic_settings`)
- Biaya konsultasi (dari `treatments` tipe konsultasi)
- Biaya tindakan (dari `visit_treatments`)
- Biaya BHP (dari `visit_treatment_items`)
- Biaya obat (dari `prescription_items`)
- Biaya lab (dari `supporting_examinations` jika ada tarif)

---

### Tahap 12: Pembayaran (Kasir)

**PIC:** Kasir
**Status Visit:** `waiting_payment` → `completed`

Setelah pembayaran:
- Invoice status → `paid`
- Visit status → `completed`
- Auto-journal created
- Kwitansi bisa dicetak (PDF)
- Activity log recorded

---

## Status Flow Visit

```
registered → waiting_triage → in_triage → waiting_doctor → in_examination
→ waiting_pharmacy → in_pharmacy → waiting_payment → completed

                    ↘ cancelled (bisa dari status manapun sebelum completed)
```

| Status | Keterangan | PIC |
|--------|-----------|-----|
| `registered` | Pasien sudah terdaftar, belum triase | FO |
| `waiting_triage` | Menunggu dipanggil triase | — |
| `in_triage` | Sedang triase/vital sign | Perawat |
| `waiting_doctor` | Menunggu dipanggil dokter | — |
| `in_examination` | Sedang diperiksa dokter (semua tahap dokter) | Dokter |
| `waiting_pharmacy` | Resep dikirim ke apotek | — |
| `in_pharmacy` | Obat sedang disiapkan | Apoteker |
| `waiting_payment` | Menunggu pembayaran | — |
| `completed` | Kunjungan selesai | Kasir |
| `cancelled` | Kunjungan dibatalkan | FO/Admin |
