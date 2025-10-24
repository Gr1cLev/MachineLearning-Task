# Hands-On Machine Learning Projects

## Overview
Repositori ini berisi rangkaian eksperimen machine learning, mulai dari supervised learning klasik hingga analisis berbasis time series dan berbagai tipe data.

## Notebook Highlights
- **k-NN on Iris** — `Week1/M01_Iris_kNN.ipynb`: eksplorasi fitur, pembagian data 75/25, pelatihan k-NN, evaluasi akurasi, dan prediksi sampel baru.
- **Data Matrix Preprocessing** — `Week2/M02_Matrix_Data.ipynb`: penanganan missing value, encoding kategorikal (ordinal, label, one-hot), serta normalisasi/standardisasi.
- **Regression & Classification Analysis** — `Week3/M03_Regression_Analysis.ipynb`: regresi linear, basis polynomial dan Gaussian, regularisasi Ridge/Lasso, hingga logistic regression pada data pemasaran bank (mengandalkan `Week3/M03 dataset bank.csv`).
- **Decision Trees & Random Forests** — `Week4/M04_Decision_Tree.ipynb`: tuning pohon keputusan, visualisasi, feature importance, perbandingan dengan Random Forest, dan penggunaan dataset tambahan (`Week4/M04 dataset.csv`).
- **Bayesian Classification** — `Week5/M05_Bayes_Classification.ipynb`: Gaussian dan Multinomial Naive Bayes untuk data sintetis 2D serta teks (menggunakan `Week5/dataset bsyesian.csv` yang berukuran besar).

## Dataset-Type Experiments (`TypeOfDatasets/`)
- **Structured Data** — `DataMatrix/DataMatrix_RandomForest_Wine.ipynb`: RandomForest pada UCI Wine (`DataMatrix/wine.csv`).
- **Image Classification** — `Image/Image_SVM_Shapes.ipynb`: klasifikasi bentuk (lingkaran vs persegi) dengan SVM RBF memakai dataset sintetis `Image/shapes_dataset/`.
- **Text Analytics** — `Text/Text_CountV_NB.ipynb`: analisis sentimen dengan CountVectorizer dan Multinomial Naive Bayes pada `Text/text_sentiment_small.csv`.
- **Time Series Forecasting** — `TimeSeries/TimeSeries_ARIMA_Temp.ipynb`: forecasting temperatur harian sintetis memakai Fourier features dan SARIMAX (fallback OLS) dengan performa validasi MAE ~1.505 dan RMSE ~1.838 °C.

