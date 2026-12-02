# bangjun-digital-hub-A26-CS167

# Modul Data Science — Bangjun Digital Hub (Tim A26-CS167)

## 1. Masalah Bisnis & Peran Data
Kedai Bangjun membuang nota transaksi harian sehingga tidak memiliki riwayat penjualan. Modul Data Science bertugas mengolah data transaksi menjadi laporan laba otomatis dan prediksi kebutuhan stok bahan baku (ayam & beras) harian.

## 2. Pertanyaan Bisnis Utama
1. Menu apa saja yang paling laris dan menyumbang omzet terbesar?
2. Bagaimana perbedaan kebutuhan ayam dan beras antara hari ramai (Senin–Kamis) dan akhir pekan (Jumat–Minggu)?
3. Berapa kg ayam dan beras yang harus dibeli untuk stok esok hari agar tidak kehabisan atau sisa berlebih?

## 3. Kesepakatan Format Data Lintas Tim
Kolom data disepakati bersama tim Full-Stack dan Gen AI: `tanggal`, `hari`, `nama_menu`, `kategori`, `jumlah_terjual`, `harga_satuan`, `total_omzet`, `estimasi_modal`, `ayam_terpakai_kg`, dan `beras_terpakai_kg`.

## 4. Perbandingan Performa Model *Forecasting*
Evaluasi dilakukan menggunakan 20% data uji terakhir (*out-of-sample*) dengan metrik MAE (*Mean Absolute Error*) dan RMSE (*Root Mean Squared Error*):

| Target Bahan Baku | Model 1: Linear Regression | Model 2: Random Forest | Model Terpilih |
| :--- | :--- | :--- | :--- |
| **Daging Ayam (Kg)** | MAE: 0,674 kg \| RMSE: 0,799 kg | MAE: 0,704 kg \| RMSE: 0,864 kg | **Linear Regression** |
| **Beras (Kg)** | MAE: 1,539 kg \| RMSE: 1,776 kg | MAE: 1,458 kg \| RMSE: 1,686 kg | **Random Forest** |

**Keterbatasan Model:** Model dilatih menggunakan dataset sintetis 180 hari sehingga belum menangkap faktor eksternal mendadak seperti cuaca ekstrem atau acara kampus skala besar.

