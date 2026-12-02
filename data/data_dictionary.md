# Kamus Data (Data Dictionary) — Kedai Bangjun

## 1. Dataset Transaksi Mentah (`dataset_bangjun_sintetis.csv`)

| Nama Kolom | Tipe Data | Satuan | Deskripsi |
| :--- | :--- | :--- | :--- |
| `tanggal` | Date | Hari | Tanggal terjadinya transaksi (`YYYY-MM-DD`). |
| `hari` | String | - | Nama hari (*Monday* – *Sunday*). |
| `nama_menu` | String | - | Varian menu sesuai daftar harga resmi Kedai Bangjun. |
| `kategori` | String | - | Kategori menu (*Makanan Utama*, *Nasi Goreng*, *Mie*, *Camilan*). |
| `jumlah_terjual` | Integer | Porsi | Jumlah porsi terjual per menu. |
| `harga_satuan` | Integer | Rupiah | Harga jual per porsi. |
| `total_omzet` | Integer | Rupiah | Pendapatan kotor (`jumlah_terjual` × `harga_satuan`). |
| `estimasi_modal` | Integer | Rupiah | Perkiraan modal bahan baku & operasional (55% dari omzet). |
| `ayam_terpakai_kg` | Float | Kg | Kebutuhan daging ayam (konversi 1 kg = 16 porsi). |
| `beras_terpakai_kg` | Float | Kg | Kebutuhan beras (konversi 1 kg = 8 porsi). |

## 2. Dataset Rekap Harian (`rekap_harian_bangjun.csv`)

| Nama Kolom | Tipe Data | Satuan | Deskripsi |
| :--- | :--- | :--- | :--- |
| `laba_bersih` | Integer | Rupiah | Selisih antara `total_omzet` dan `estimasi_modal` per hari. |
