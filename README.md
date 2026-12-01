# Analisis Tren Harga & Aktivitas Perdagangan Saham Blue-Chip Indonesia (2020–2025)

**Author:** Roji Ihsan Azmi  
**Tech Stack:** Python · pandas · NumPy · Matplotlib · Seaborn · yfinance

Proyek analisis dan visualisasi data *time series* terhadap lima saham *blue-chip* Bursa Efek Indonesia (**BBCA, BBRI, BMRI, TLKM, dan ASII**) pada periode **2 Januari 2020 – 30 Desember 2025**. Fokus utama proyek ini adalah membedah dinamika harga, likuiditas volume perdagangan, kinerja relatif lintas sektor, indikasi musiman, serta pemodelan tren jangka panjang dengan prinsip visualisasi yang informatif, bersih, dan ramah buta warna.

---

## Ringkasan Eksekutif (Key Insights)

- **Kinerja antar-saham berbeda signifikan:** Dengan normalisasi indeks awal `= 100` (2 Jan 2020), **BMRI** mencatat pertumbuhan tertinggi (**+82,1%**, CAGR **10,5%**) sedangkan **TLKM** terendah (**+21,5%**, CAGR **3,3%**) — selisih **60,7 poin indeks**.
- **Risiko penurunan saham fokus (BBCA):** Meskipun naik **+39,6%** selama periode pengamatan (Rp5.501 → Rp7.682) dan menyentuh puncak **Rp9.990** (23 Sep 2024), BBCA mengalami *maximum drawdown* **35,6%** pada awal pandemi (17 Jan – 23 Mar 2020) dengan volatilitas tahunan **26,3%**.
- **Dinamika volume perdagangan:** Bulan teramai terjadi pada **Oktober 2025** (**18,5 miliar lembar**). Kontribusi volume terbesar berasal dari **BBRI (33,9%)**, dan total volume tahun 2025 (**162,1 miliar lembar**) mencapai sekitar **1,6×** volume tahun 2023 (**103,1 miliar lembar**).
- **Pembacaan musiman yang kritis:** Rata-rata return bulanan portofolio sama-bobot tertinggi pada **Agustus (+4,81%)** dan terendah pada **September (−2,22%)**. Namun karena sampel hanya mencakup 5–6 tahun per bulan dengan sebaran lebar (**8,0 poin persentase** pada Agustus), pola ini belum cukup membuktikan *seasonality* yang stabil secara statistik.
- **Pemodelan tren & *smoothing* BBCA:** Pada *moving average*, **MA30** memberi kompromi terbaik antara peredaman *noise* (std perubahan harian turun dari **Rp110,0** menjadi **Rp16,0**) dan keterlambatan (*lag*) dengan hanya **29 observasi NaN awal**. Pada *curve fitting*, model linear mencatat slope **+741 Rp/tahun**, model eksponensial **+11,7%/tahun**, dan **Polinomial Derajat 3** menghasilkan galat *in-sample* terkecil (**R² = 0,9240**, **RMSE = Rp403**).
- **Keserempakan gerak antar-saham:** Rata-rata korelasi return harian antar-pasangan saham adalah **0,46**, dengan pasangan paling searah **BBRI–BMRI (0,68)**.

---

## Ruang Lingkup & Dataset

| Komponen | Keterangan |
|---|---|
| **Emiten** | `BBCA.JK` (fokus), `BBRI.JK`, `BMRI.JK`, `TLKM.JK`, `ASII.JK` |
| **Periode Data** | 2 Januari 2020 – 30 Desember 2025 (hanya hari bursa yang seragam di kelima saham) |
| **Sumber Data** | [Yahoo Finance](https://finance.yahoo.com/) via `yfinance` (*auto-adjusted close* & *volume*) |
| **Reproducibility** | Otomatis mengunduh via `yfinance` dengan *fallback* ke *cache* CSV lokal di direktori [`data/`](data/) |

---

## Galeri Visualisasi & Temuan Utama

### 1. Pergerakan Harga Penutupan BBCA (*Line Plot*)
Menelusuri tren jangka panjang, titik puncak (*all-time high* periode amatan), titik terendah awal pandemi, serta dua fase koreksi besar di atas 30%.

![Line Plot Harga BBCA](assets/plots/fig1_line_bbca.png)

### 2. Akumulasi Volume Perdagangan Bulanan (*Stacked Area Plot*)
Menggambarkan total likuiditas pasar gabungan per bulan dan pangsa kontribusi lembar saham dari tiap emiten.

![Stacked Area Volume Perdagangan](assets/plots/fig2_area_volume.png)

### 3. Perbandingan Kinerja Relatif (*Multiple Time Series + Direct Labeling*)
Menormalisasi harga seluruh saham ke basis indeks `= 100` pada hari bursa pertama dan menerapkan *direct labeling* di ujung garis agar perbandingan tetap bersih tanpa *legend box* yang membingungkan.

![Multiple Time Series Normalisasi](assets/plots/fig3_multi_series.png)

### 4. Evaluasi Pola Musiman Return Bulanan (*Seasonal Plot*)
Memetakan return bulanan portofolio sama-bobot (*equal-weighted*) lintas tahun beserta garis rata-rata untuk menguji konsistensi pola musiman secara visual.

![Seasonal Plot Return Bulanan](assets/plots/fig4_seasonal.png)

### 5. Penghalusan Tren dengan *Moving Average* (`MA7`, `MA30`, `MA90`)
Memperlihatkan *trade-off* ukuran *window* terhadap kehalusan kurva, kehilangan observasi awal (`window - 1`), serta efek *lag* pada *zoom-in* 150 hari bursa terakhir.

![Moving Average BBCA](assets/plots/fig5_moving_average.png)

### 6. Pemodelan Tren Matematis (`numpy.polyfit`)
Membandingkan pendekatan **Linear**, **Polinomial (deg 2 & deg 3)**, dan **Eksponensial** secara deskriptif retrospektif (*in-sample*) lengkap dengan evaluasi $R^2$ dan RMSE.

![Polyfit Trend Fitting BBCA](assets/plots/fig6_polyfit.png)

---

## Pilihan Desain Visualisasi

- **Palet Ramah Buta Warna:** Menggunakan palet **Okabe-Ito** secara konsisten di seluruh grafik sehingga setiap ticker memiliki identitas warna yang tetap.
- **Anti-Clutter & *Direct Labeling*:** Menghilangkan *top/right spines* dan mengimplementasikan fungsi `spread_labels()` untuk mencegah teks label di ujung garis saling menumpuk.
- **Kehati-hatian Metodologis:** Memisahkan interpretasi deskriptif (*in-sample* trend fitting) dari klaim peramalan (*forecasting*), serta menggarisbawahi keterbatasan sampel pada analisis musiman.

---

## Struktur Direktori

```text
.
├── assets/
│   └── plots/                  # Ekspor gambar resolusi tinggi dari 6 visualisasi utama
├── data/                       # Cache CSV historis harian (BBCA, BBRI, BMRI, TLKM, ASII)
├── idx_bluechip_analysis.ipynb # Notebook utama (eksplorasi, visualisasi, analisis tren, kesimpulan)
└── README.md                   # Dokumentasi portofolio proyek
```

---

## Cara Menjalankan

1. **Clone repository**
   ```bash
   git clone <url-repository-anda>
   cd <nama-folder-repo>
   ```
2. **Install dependensi**
   ```bash
   pip install yfinance pandas numpy matplotlib seaborn jupyter
   ```
3. **Jalankan notebook**
   ```bash
   jupyter notebook idx_bluechip_analysis.ipynb
   ```
   > **Catatan:** Notebook akan mencoba mengambil data terbaru dari Yahoo Finance untuk rentang 2020–2025. Jika akses internet atau API Yahoo sedang terbatas, notebook otomatis membaca berkas CSV lokal di folder `data/`.

---

## Rencana Pengembangan Lanjutan

- Memperpanjang rentang data historis (15–20 tahun) dan menerapkan dekomposisi formal (**STL decomposition**) untuk memisahkan komponen tren, musiman, dan residual.
- Menambahkan **Calendar Heatmap** untuk memetakan kepadatan return dan anomali harian sepanjang tahun kalender.
- Memasukkan indeks acuan pasar (**IHSG / IDX30**) sebagai *benchmark* serta evaluasi model secara *out-of-sample*.
