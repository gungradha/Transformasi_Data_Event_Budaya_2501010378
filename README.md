# Transformasi Data Event Budaya Bali

Tugas **Pertemuan 9 — Transformasi Data: Kategori, Tanggal, Teks, dan Fitur Turunan**
Mata kuliah **BIFP-243 Akuisisi dan Manajemen Data** · Program Studi Informatika INSTIKI
Dosen: Dr. I Gede Totok Suryawan, S.Kom., M.T.
Sub-CPMK: SubCPMK-243-06-17-03

| | |
|---|---|
| **Nama** | `Anak Agung Radha Noviyanti` |
| **NIM** | 2501010378 |
| **Kelas** | `E` |

---

## Ringkasan

Repositori ini berisi notebook yang mentransformasi data penjualan tiket event budaya Bali (`event_budaya_bersih.csv`, 150 baris, 10 kolom) dari data yang sudah bersih menjadi data yang siap dianalisis. Notebook memuat transformasi kategori, parsing tanggal, normalisasi teks, fitur turunan, perubahan format wide/long, scaling, dan pemeriksaan risiko re-identifikasi. Setiap transformasi didokumentasikan agar bisa diulang.

> Data yang dipakai adalah **data latihan fiktif** dan tidak memuat data pribadi.

## Masalah pada data awal

| Kolom | Masalah | Cara penanganan |
|---|---|---|
| `jenis_tiket` | 8 ejaan untuk 3 jenis tiket (`VIP`, `vip `, `REGULER`, `Student`, `Pelajar`, ...) | mapping eksplisit |
| `asal_pengunjung` | 6 ejaan untuk 2 kelompok (`WNA`, `Turis Asing`, `lokal`, `domestik `, ...) | mapping eksplisit |
| `tanggal_event` | dua format tercampur: `2026-08-01` (101 baris) dan `05/03/2026` (49 baris) | parsing per format dengan regex |
| `komentar` | huruf kapital, tanda baca, emotikon, spasi berlebih | normalisasi teks + label sentimen |

## Isi notebook

Notebook utama: [`Tugas_Transformasi_Data_2501010378.ipynb`](Tugas_Transformasi_Data_2501010378.ipynb). Setiap cell kode didahului penjelasan singkat.

| Langkah | Isi |
|---|---|
| 1 | Persiapan pustaka dan struktur folder, membaca CSV, diagnosis awal |
| 2 | Normalisasi kategori dengan mapping eksplisit, audit, simpan ke JSON |
| 3 | Parsing tanggal berformat campuran, komponen waktu, `high_season`, `hari_libur` |
| 4 | Normalisasi teks komentar, stopword, label sentimen berbasis kamus kata |
| 5 | Fitur turunan (12 fitur) dan visualisasi tren |
| 6 | Reshape wide ↔ long beserta bukti integritas |
| 7 | Scaling min-max vs z-score |
| 8 | Cek risiko re-identifikasi (k-anonymity) |
| 9 | Menyimpan hasil, catatan transformasi, dan pemeriksaan akhir |

### Mapping kategori

| Kolom | Nilai mentah | Menjadi |
|---|---|---|
| `jenis_tiket` | `VIP`, `vip` | VIP |
| | `Reguler`, `REGULER`, `reguler` | Reguler |
| | `Pelajar`, `pelajar`, `Student` | Pelajar |
| `asal_pengunjung` | `Domestik`, `domestik`, `lokal` | Domestik |
| | `Mancanegara`, `WNA`, `Turis Asing` | Mancanegara |

Nilai yang tidak ada di mapping diberi label `Tidak Diketahui` (bukan dibuang), sehingga data baru dengan ejaan asing tetap terlihat. Mapping lengkap tersimpan di `docs/mapping_kategori.json`.

### Fitur turunan

| Kelompok | Fitur |
|---|---|
| Nilai transaksi | `total_pendapatan`, `pendapatan_per_menit`, `tiket_per_jam` |
| Binning | `segmen_pembelian`, `kategori_harga`, `kategori_durasi` |
| Waktu dan konteks Bali | `akhir_pekan`, `high_season`, `hari_libur` |
| Teks | `sentimen` |
| Deret waktu harian | `tiket_harian_ma7` (rata-rata 7 hari), `delta_tiket_harian` |

Alasan tiap fitur ada di `docs/alasan_fitur.csv`. Karena data berupa transaksi dengan tanggal yang tidak merata, tiket dijumlahkan per hari lebih dulu dan kalender dilengkapi (hari tanpa tiket = 0) sebelum menghitung rata-rata bergerak dan selisih.

## Hasil utama

- Kategori `jenis_tiket` turun dari 8 ejaan menjadi **3** (Reguler 60, Pelajar 50, VIP 40). `asal_pengunjung` turun dari 6 ejaan menjadi **2** (Mancanegara 83, Domestik 67).
- Semua 150 tanggal berhasil diparse (**0 `NaT`**). Format garis miring terbukti DD/MM/YYYY: 0 gagal jika dibaca DD/MM, 31 gagal jika dibaca MM/DD. Rentang data 1 Maret – 26 Agustus 2026.
- Total **643 tiket** dengan pendapatan **Rp81.775.000**. Pengunjung Mancanegara menyumbang Rp44.175.000 (sekitar 54%). Event dengan pendapatan tertinggi: Festival Layang-Layang (Rp21.975.000).
- Sentimen komentar: 66 Negatif, 58 Positif, 26 Campuran.
- Reshape wide ↔ long konsisten: total tiket sama pada data asli, wide, dan long (dibuktikan dengan `assert`).
- Scaling `total_pendapatan`: min-max menghasilkan rentang 0–1, z-score memiliki rata-rata 0 dan simpangan baku 1. Nilai z maksimum 3,155 menandakan ada transaksi bernilai sangat tinggi (Rp2.000.000 dibanding rata-rata sekitar Rp545.000).
- k-anonymity bernilai 1 pada kombinasi tanggal/minggu + event + asal pengunjung, jadi data ini belum aman dibagikan bila berisi data pribadi sungguhan.
- Kolom bertambah dari 10 menjadi 36.

### Min-max vs z-score

| | Min-max | Z-score |
|---|---|---|
| Rumus | (x − min) / (max − min) | (x − mean) / std |
| Hasil | rentang 0–1 | rata-rata 0, std 1 |
| Outlier | peka | lebih tahan |
| Cocok untuk | KNN, jaringan saraf, visualisasi | regresi, SVM, PCA |

Parameter scaling disimpan di `docs/scaler_params.json` agar dapat dipakai ulang pada data baru tanpa menghitung dari data baru (mencegah *data leakage*).

## Struktur repositori

```
.
├── Tugas_Transformasi_Data_2501010378.ipynb   <- notebook utama
├── data/
│   ├── interim/
│   │   └── event_budaya_bersih.csv            <- masukan
│   └── processed/
│       ├── event_budaya_transformed.csv       <- data lengkap hasil transformasi
│       ├── event_budaya_transformed.parquet
│       ├── event_budaya_long.csv
│       └── event_budaya_wide.csv
├── docs/
│   ├── mapping_kategori.json
│   ├── alasan_fitur.csv
│   ├── scaler_params.json
│   └── catatan_transformasi.json
└── reports/
    └── figures/
        ├── tren_tiket_ma7.png
        └── perbandingan_scaling.png
```

## Cara menjalankan

**Google Colab**
1. Buka notebook di Colab (File → Upload notebook).
2. Jalankan cell dari atas ke bawah (*Runtime → Run all*).
3. Saat cell unggah muncul, pilih `event_budaya_bersih.csv`. Berkas otomatis disimpan ke `data/interim/`.

**Lokal**
```bash
pip install pandas numpy matplotlib pyarrow jupyter
jupyter notebook Tugas_Transformasi_Data_2501010378.ipynb
```
Letakkan `event_budaya_bersih.csv` di `data/interim/` sebelum menjalankan notebook. Cell unggah dan cell ZIP di bagian akhir khusus Google Colab dan dapat dilewati di komputer lokal.

## Catatan kualitas dan keterbatasan

- `lokal` diasumsikan **Domestik**. Jika maksudnya penduduk Bali saja, ubah satu entri pada mapping.
- 18 dari 49 tanggal berformat garis miring bersifat ambigu (kedua angka ≤ 12). Keputusan DD/MM didasarkan pada bukti dari tanggal lain dan konsistensi format.
- Harga satuan tidak ditentukan oleh jenis tiket (tiap jenis memiliki 4 harga berbeda, Rp50.000–Rp250.000). Karena itu `kategori_harga` dibuat dari `harga_satuan`, bukan dari `jenis_tiket`.
- Daftar hari libur yang dipakai: Nyepi (19 Mar), Hari Buruh (1 Mei), Galungan (17 Jun), Kuningan (27 Jun), dan Hari Kemerdekaan (17 Agu) 2026. Hanya 2 tiket yang jatuh pada tanggal-tanggal tersebut, sehingga fitur `hari_libur` belum cukup kuat untuk perbandingan.
- Sentimen dihitung dengan kamus kata sederhana, bukan model pembelajaran mesin. Emotikon dan kata kontras seperti "tapi" ikut hilang saat pembersihan teks.

## Pemenuhan ketentuan tugas

| Ketentuan | Lokasi |
|---|---|
| Seluruh transformasi dan minimal 6 derived feature beserta alasan | Langkah 3–5, `docs/alasan_fitur.csv` |
| Mapping eksplisit minimal 2 kolom, disimpan JSON, penanganan nilai tak dikenal | Langkah 2, `docs/mapping_kategori.json` |
| Format wide dan long beserta skenario penggunaan | Langkah 6 |
| Perbandingan min-max dan z-score beserta kapan dipakai | Langkah 7, `docs/scaler_params.json` |
| Notebook dijalankan penuh, `data/raw` tidak ditimpa, tanpa API key | seluruh notebook |

## Lisensi dan penggunaan

Dibuat untuk keperluan perkuliahan. Data bersifat fiktif dan hanya untuk latihan.
