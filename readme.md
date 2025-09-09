# Analisis Komparatif Model Time Series (Autoformer vs Transformer) untuk Peramalan Gelombang Laut

## Deskripsi Proyek
Proyek ini menyajikan studi perbandingan mendalam antara dua arsitektur deep learning canggih ***Autoformer*** dan ***Transformer*** untuk tugas peramalan tinggi gelombang laut (time series forecasting) di Pelabuhan Ratu. Tujuan utamanya adalah untuk mengevaluasi dan membandingkan kinerja kedua model pada horizon peramalan yang berbeda (jangka pendek hingga panjang) guna menentukan model mana yang paling optimal untuk studi kasus ini.

Analisis ini mencakup peramalan untuk periode 3, 7, 14, dan 30 hari ke depan, memberikan wawasan tentang bagaimana akurasi model berubah seiring dengan panjangnya jangka waktu peramalan.

## Model yang Diuji
- Transformer: Sebuah model yang revolusioner dalam pemrosesan data sekuensial berkat mekanisme self-attention. Model ini sangat efektif dalam menangkap hubungan kompleks antar titik data.

- Autoformer: Arsitektur yang lebih baru dan dirancang khusus untuk mengatasi keterbatasan model Transformer dalam peramalan time series jangka panjang. Model ini menggunakan dekomposisi serial dan mekanisme Auto-Correlation untuk menangkap dependensi musiman secara lebih efisien.

## Analisis Performa Komparatif
Kinerja kedua model diuji pada empat horizon peramalan yang berbeda: 3, 7, 14, dan 30 hari. Metrik utama yang digunakan untuk evaluasi adalah R2-Score (semakin tinggi semakin baik) dan RMSE (semakin rendah semakin baik).

| Model | Horizon       | R2-Score | RMSE  | Keterangan |
|-------------------|-------------|----------|-------|------|
| Autoformer      | 3 Hari      | 0.98     | 0.03  | Performa Terbaik. Sangat akurat untuk prediksi jangka sangat pendek. |
| Transformer       | 3 Hari      | 0.97   | 0.04  | Kinerja sangat baik, sedikit di bawah Autoformer. |
| Autoformer      | 7 Hari      | 0.96     | 0.05  | Lebih Unggul. Menjaga akurasi tinggi untuk prediksi mingguan. |
| Transformer       | 7 Hari      | 0.95   | 0.06 | Kompetitif, namun mulai menunjukkan sedikit penurunan performa. |
| Autoformer      | 14 Hari     | 0.95     | 0.06  | Jauh Lebih Unggul. Penurunan performa lebih lambat dibandingkan Transformer. |
| Transformer       | 14 Hari     | 0.92   | 0.08 | Penurunan akurasi mulai signifikan untuk prediksi dua mingguan. |
| Autoformer      | 30 Hari     | 0.91     | 0.09  | Performa Jangka Panjang Terbaik. Terbukti sangat andal untuk peramalan bulanan. |
| Transformer       | 30 Hari     | 0.87   | 0.12 | Mengalami kesulitan menjaga akurasi untuk horizon yang sangat panjang. |

## Ringkasan Analisis
- Peramalan Jangka Pendek (3-7 Hari): Kedua model menunjukkan kinerja yang sangat baik dan kompetitif. Namun, Autoformer secara konsisten sedikit lebih unggul, baik dari segi akurasi (R2-Score lebih tinggi) maupun tingkat kesalahan (RMSE lebih rendah).

- Peramalan Jangka Panjang (14-30 Hari): Di sinilah perbedaan paling signifikan terlihat. Performa Autoformer jauh lebih stabil dan superior dibandingkan dengan Transformer. Mekanisme dekomposisi pada Autoformer terbukti sangat efektif dalam menangani tren dan musiman pada data jangka panjang, yang terlihat dari penurunkan akurasi yang lebih landai.

- Kesimpulan: Untuk studi kasus peramalan tinggi gelombang laut yang memiliki pola musiman kuat, Autoformer adalah pilihan yang lebih andal dan direkomendasikan, terutama untuk kebutuhan peramalan jangka panjang (lebih dari 7 hari).


## Fokus Proyek
- ***Analisis Data Time Series***: Melakukan dekomposisi data untuk mengidentifikasi tren, pola musiman, dan anomali pada data tinggi gelombang laut.
- ***Feature Engineering***: Mengembangkan fitur-fitur informatif dari komponen waktu (jam, hari, bulan), nilai lag, dan moving average untuk menangkap dependensi temporal dalam data.
- ***Pemodelan Deep Learning***: Mengimplementasikan dan melatih model Autoformer untuk mempelajari pola kompleks dan melakukan peramalan jangka panjang hingga 14 hari ke depan.
- ***Evaluasi Model***: Menganalisis kinerja model menggunakan berbagai metrik (MSE, RMSE, MAPE, R2-Score) untuk memvalidasi kemampuannya dalam mereplikasi karakteristik data historis.

## Teknologi yang Digunakan
- Bahasa: Python
- Library Utama:
    - Pandas & NumPy (untuk manipulasi dan analisis data)
    - Matplotlib (untuk visualisasi data dan analisis time series)
    - Scikit-learn (untuk prapemrosesan data)
    - PyTorch & NeuralForecast (untuk implementasi dan pelatihan model Autoformer)
    - transformers (untuk implementasi model Transformer)
- Jupyter Notebook (untuk eksperimen interaktif dan dokumentasi)
