# KKTC TÜFE Tahmin Raporu (veri kesimi: 2026-11)

**Seçilen model:** `BIRLESIM_mean_3` · aile: ensemble · eğitim penceresi: üye modellerin kendi pencereleri · dönüşüm: log
**Geliştirme seçim skoru S = 7.8509 yüzde puan** (S = 0.6·MAE_yılsonu + 0.3·MAE_6ay + 0.1·MAE_12ay)
**Seçim kuralı:** En iyi skora göre göreli farkı %2'den küçük adaylar berabere sayıldı; ardından basitlik, sonra hesaplama maliyeti.
**Donduruldu:** 2026-12-06T07:03:59.348799+00:00 (nihai holdout açılmadan önce)

## ⚠ Eksik zorunlu bileşen

TimesFM 3 çalıştırılamadı: TimesFM 3 kodu içe aktarılamadı: ModuleNotFoundError: No module named 'timesfm3'. Kurulum: pip install 'timesfm[torch]' veya pip install 'git+https://github.com/google-research/timesfm.git'
Bu nedenle karşılaştırma **tamamlanmış sayılmaz**.

## Dönem tahminleri

| olcu                                           | tanim                                                         |   deger_pct | donem             |
|:-----------------------------------------------|:--------------------------------------------------------------|------------:|:------------------|
| 2026 yılsonu enflasyonu (Ara 2026/Ara 2025)    | Gerçekleşmiş YTD (%29.8946, 2026-11) + 1 aylık tahmin         |     32.367  | 2026-01 → 2026-12 |
| Gelecek 6 ayın BİLEŞİK enflasyonu              | Başlangıç sonrası 6 ayın bileşiği (yıllık enflasyon DEĞİLDİR) |     17.0729 | 2026-12 → 2027-05 |
| Gelecek 12 ayın BİLEŞİK enflasyonu             | Başlangıç sonrası 12 ayın bileşiği                            |     38.0545 | 2026-12 → 2027-11 |
| Temmuz–Aralık 2026 bileşik değişimi (2. dönem) | 5 ay gerçekleşme + 1 ay tahmin                                |     13.1798 | 2026-07 → 2026-12 |
| Ocak–Haziran 2027 bileşik değişimi (1. dönem)  | Tamamı tahmin (takvim yarıyılı)                               |     18.1013 | 2027-01 → 2027-06 |
| 2027-02 YILLIK enflasyonu                      | 12 aylık geriye dönük değişim (6 aylık bileşik DEĞİLDİR)      |     33.0926 | 2026-03 → 2027-02 |

## Aylık tahminler

| tarih   |   aylik_pct |   yillik_pct |   ytd_pct | ytd_kaynak         |   kumulatif_2026-11_sonrasi_pct | model           | veri_kesimi   |   aylik_lo80 |   aylik_hi80 |   aylik_lo95 |   aylik_hi95 | aralik_olcusu                                        |
|:--------|------------:|-------------:|----------:|:-------------------|--------------------------------:|:----------------|:--------------|-------------:|-------------:|-------------:|-------------:|:-----------------------------------------------------|
| 2026-12 |     1.90335 |      32.3631 |  32.367   | resmî YTD + tahmin |                         1.90335 | BIRLESIM_mean_3 | 2026-11       |   -0.450593  |      4.2573  |     -5.82766 |      9.63437 | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |
| 2027-01 |     2.60855 |      33.1857 |   2.60855 | tahmin             |                         4.56156 | BIRLESIM_mean_3 | 2026-11       |   -0.0502104 |      5.26732 |     -5.25193 |     10.469   | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |
| 2027-02 |     2.68613 |      33.0926 |   5.36475 | tahmin             |                         7.37022 | BIRLESIM_mean_3 | 2026-11       |   -0.102538  |      5.4748  |     -5.37394 |     10.7462  | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |
| 2027-03 |     2.79227 |      33.8906 |   8.30682 | tahmin             |                        10.3683  | BIRLESIM_mean_3 | 2026-11       |   -0.0439087 |      5.62844 |     -5.34361 |     10.9281  | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |
| 2027-04 |     3.01622 |      31.8327 |  11.5736  | tahmin             |                        13.6972  | BIRLESIM_mean_3 | 2026-11       |    0.231692  |      5.80075 |     -5.38829 |     11.4207  | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |
| 2027-05 |     2.96901 |      33.0013 |  14.8862  | tahmin             |                        17.0729  | BIRLESIM_mean_3 | 2026-11       |   -0.137076  |      6.0751  |     -5.03207 |     10.9701  | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |
| 2027-06 |     2.79851 |      33.6668 |  18.1013  | tahmin             |                        20.3492  | BIRLESIM_mean_3 | 2026-11       |   -0.231621  |      5.82865 |     -5.3497  |     10.9467  | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |
| 2027-07 |     2.67578 |      33.3755 |  21.2615  | tahmin             |                        23.5695  | BIRLESIM_mean_3 | 2026-11       |   -0.684879  |      6.03643 |     -5.4224  |     10.7739  | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |
| 2027-08 |     3.12552 |      33.4807 |  25.0515  | tahmin             |                        27.4317  | BIRLESIM_mean_3 | 2026-11       |   -0.345634  |      6.59668 |     -5.01722 |     11.2683  | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |
| 2027-09 |     2.82659 |      32.8219 |  28.5862  | tahmin             |                        31.0337  | BIRLESIM_mean_3 | 2026-11       |   -0.686773  |      6.33995 |     -5.24325 |     10.8964  | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |
| 2027-10 |     2.66083 |      34.9095 |  32.0077  | tahmin             |                        34.5202  | BIRLESIM_mean_3 | 2026-11       |   -0.93149   |      6.25314 |     -5.5302  |     10.8519  | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |
| 2027-11 |     2.62734 |      38.0545 |  35.476   | tahmin             |                        38.0545  | BIRLESIM_mean_3 | 2026-11       |   -1.06209   |      6.31677 |     -5.58275 |     10.8374  | AYLIK yüzde değişim (bileşik dönem aralığı değildir) |

## Geliştirme sıralaması

| model                    |   MAE_yearend |   n_yearend |   MAE_c6 |   n_c6 |   MAE_c12 |   n_c12 |        S | uygun   |   sira |
|:-------------------------|--------------:|------------:|---------:|-------:|----------:|--------:|---------:|:--------|-------:|
| BIRLESIM_mean_3          |       6.23393 |          27 |  7.72318 |    110 |   17.9356 |     104 |  7.85087 | True    |      1 |
| BIRLESIM_median_3        |       6.23367 |          27 |  7.85773 |    110 |   18.046  |     104 |  7.90212 | True    |      2 |
| LightGBM_wtum            |       6.07274 |          27 |  8.21614 |    110 |   19.0379 |     104 |  8.01228 | True    |      3 |
| Ridge_wtum               |       6.74733 |          27 |  8.03681 |    110 |   17.3034 |     104 |  8.18978 | True    |      4 |
| ElasticNet_wtum          |       6.87136 |          27 |  8.03718 |    110 |   17.3205 |     104 |  8.26602 | True    |      5 |
| SARIMA_w60               |       6.82137 |          27 |  8.47584 |    110 |   21.1383 |     104 |  8.74941 | True    |      6 |
| Ridge_sepet_wtum         |       6.79461 |          27 |  8.83901 |    110 |   21.4031 |     104 |  8.86877 | True    |      7 |
| SARIMA_wtum              |       7.54749 |          27 |  8.37023 |    110 |   18.6103 |     104 |  8.90059 | True    |      8 |
| Ridge_w120               |       7.34396 |          27 |  9.33359 |    110 |   22.3695 |     104 |  9.44341 | True    |      9 |
| ETS_damped_seasonal_wtum |       8.31622 |          27 |  8.71236 |    110 |   19.9181 |     104 |  9.59525 | True    |     10 |
| AutoTheta_wtum           |       8.55944 |          27 |  8.93819 |    110 |   20.8346 |     104 |  9.90058 | True    |     11 |
| ortalama_12ay            |       8.60654 |          27 |  8.9732  |    110 |   20.619  |     104 |  9.91779 | True    |     12 |
| UCM_llt_seasonal_wtum    |       8.73583 |          27 |  8.92779 |    110 |   20.8834 |     104 | 10.0082  | True    |     13 |
| SARIMA_w120              |       8.10054 |          27 |  9.72765 |    110 |   23.2532 |     104 | 10.1039  | True    |     14 |
| LightGBM_sepet_wtum      |       7.74693 |          27 | 10.8942  |    110 |   24.933  |     104 | 10.4097  | True    |     15 |
| LightGBM_w120            |       8.12867 |          27 | 10.7403  |    110 |   25.2383 |     104 | 10.6231  | True    |     16 |
| naive_mevsimsel_12       |       8.8343  |          27 | 10.9362  |    110 |   20.619  |     104 | 10.6434  | True    |     17 |
| ortalama_6ay             |       9.56069 |          27 | 10.2723  |    110 |   24.1906 |     104 | 11.2372  | True    |     18 |
| AutoTheta_w120           |      10.3295  |          27 |  9.94679 |    110 |   28.1168 |     104 | 11.9934  | True    |     19 |
| ortalama_3ay             |      10.0853  |          27 | 10.6266  |    110 |   29.2403 |     104 | 12.1632  | True    |     20 |
| ETS_damped_seasonal_w120 |      10.3733  |          27 | 10.2389  |    110 |   30.1947 |     104 | 12.3151  | True    |     21 |
| UCM_llt_seasonal_w120    |      10.3583  |          27 | 10.4285  |    110 |   31.2467 |     104 | 12.4682  | True    |     22 |
| AutoTheta_w60            |      10.4139  |          27 | 10.6328  |    110 |   30.4387 |     104 | 12.4821  | True    |     23 |
| ETS_damped_seasonal_w60  |      10.2745  |          27 | 10.9857  |    110 |   32.299  |     104 | 12.6903  | True    |     24 |
| naive_son_ay             |      12.5325  |          27 | 11.888   |    110 |   34.228  |     104 | 14.5087  | True    |     25 |

## Nihai test (yalnızca denetim)

| model                    | hedef   |   n |      MAE |     RMSE |         ME |     MAPE |   en_kotu_hata | en_kotu_donem   |     MASE |   MASE_payda_n |
|:-------------------------|:--------|----:|---------:|---------:|-----------:|---------:|---------------:|:----------------|---------:|---------------:|
| LightGBM_sepet_wtum      | c12     |  16 |  1.98397 |  2.32616 | -1.33308   |  5.20464 |        4.58944 | 2026-02         | 0.096083 |            104 |
| SARIMA_w120              | c12     |  16 |  3.41673 |  4.5668  | -1.61973   |  9.05559 |        9.43641 | 2026-09         | 0.165455 |            104 |
| LightGBM_w120            | c12     |  16 |  6.21471 |  6.69803 |  6.21471   | 16.9574  |       10.5169  | 2026-11         | 0.300504 |            104 |
| SARIMA_wtum              | c12     |  16 |  6.28246 |  8.37895 |  4.91146   | 17.0962  |       21.3155  | 2025-08         | 0.304225 |            104 |
| Ridge_sepet_wtum         | c12     |  16 |  6.55059 |  8.94111 |  4.83978   | 17.7477  |       20.5772  | 2025-10         | 0.317324 |            104 |
| Ridge_w120               | c12     |  16 |  6.79145 |  8.06673 |  6.79145   | 18.5911  |       16.8069  | 2025-08         | 0.328661 |            104 |
| ElasticNet_wtum          | c12     |  16 |  7.441   |  9.50992 |  7.43305   | 20.241   |       21.2788  | 2025-08         | 0.36045  |            104 |
| AutoTheta_wtum           | c12     |  16 |  7.79658 | 11.1592  |  6.58193   | 21.1773  |       29.4909  | 2025-08         | 0.377733 |            104 |
| UCM_llt_seasonal_wtum    | c12     |  16 |  8.34551 | 12.2724  |  7.77833   | 22.7959  |       31.9624  | 2025-08         | 0.404248 |            104 |
| ortalama_6ay             | c12     |  16 |  9.21076 | 12.5817  |  3.83374   | 24.7848  |       35.9428  | 2025-08         | 0.446228 |            104 |
| ETS_damped_seasonal_wtum | c12     |  16 |  9.81352 | 13.3096  |  9.54618   | 26.6609  |       33.1641  | 2025-08         | 0.475419 |            104 |
| ETS_damped_seasonal_w120 | c12     |  16 | 10.1535  | 12.2624  |  2.32308   | 27.2816  |       27.2002  | 2026-09         | 0.491651 |            104 |
| naive_mevsimsel_12       | c12     |  16 | 10.3303  | 14.4198  |  9.36555   | 27.7317  |       29.3362  | 2025-08         | 0.500801 |            104 |
| ortalama_12ay            | c12     |  16 | 10.3303  | 14.4198  |  9.36555   | 27.7317  |       29.3362  | 2025-08         | 0.500801 |            104 |
| Ridge_wtum               | c12     |  16 | 10.447   | 12.6782  | 10.4194    | 28.3839  |       26.5945  | 2025-08         | 0.506048 |            104 |
| ortalama_3ay             | c12     |  16 | 10.694   | 13.3253  |  1.804     | 28.6515  |       24.3939  | 2026-09         | 0.517829 |            104 |
| AutoTheta_w120           | c12     |  16 | 10.943   | 12.9291  |  3.33287   | 29.5326  |       30.4617  | 2026-09         | 0.529689 |            104 |
| UCM_llt_seasonal_w120    | c12     |  16 | 10.9818  | 12.9837  |  3.74405   | 29.6098  |       28.7396  | 2026-09         | 0.53171  |            104 |
| AutoTheta_w60            | c12     |  16 | 11.3734  | 13.489   |  3.72767   | 30.7023  |       27.1167  | 2026-09         | 0.550645 |            104 |
| LightGBM_wtum            | c12     |  16 | 13.1995  | 15.4158  | 12.8958    | 35.8869  |       28.5006  | 2025-08         | 0.639119 |            104 |
| BIRLESIM_median_3        | c12     |  16 | 13.5812  | 14.9284  | 13.5812    | 36.8983  |       22.2158  | 2025-08         | 0.657433 |            104 |
| BIRLESIM_mean_3          | c12     |  16 | 14.2109  | 15.3281  | 14.2109    | 38.5487  |       24.6415  | 2025-08         | 0.687947 |            104 |
| ETS_damped_seasonal_w60  | c12     |  16 | 14.683   | 18.09    |  4.42735   | 39.6482  |       38.938   | 2026-09         | 0.710571 |            104 |
| naive_son_ay             | c12     |  16 | 18.0604  | 21.748   | -0.0579455 | 49.0922  |       52.6834  | 2026-09         | 0.873485 |            104 |
| SARIMA_w60               | c12     |  16 | 19.6275  | 20.2123  | 19.6275    | 53.0356  |       30.9082  | 2026-09         | 0.949727 |            104 |
| LightGBM_sepet_wtum      | c6      |  22 |  2.04009 |  2.49273 | -0.69309   | 12.1404  |        5.53682 | 2025-09         | 0.186556 |            115 |
| Ridge_sepet_wtum         | c6      |  22 |  2.61774 |  3.31118 |  1.04089   | 16.8829  |        6.97656 | 2025-02         | 0.23913  |            115 |
| Ridge_w120               | c6      |  22 |  2.69338 |  3.60242 |  2.38288   | 18.0529  |        8.58534 | 2025-02         | 0.246596 |            115 |
| LightGBM_w120            | c6      |  22 |  3.05078 |  3.61209 |  2.65829   | 19.8109  |        7.52638 | 2026-03         | 0.27877  |            115 |
| SARIMA_w120              | c6      |  22 |  3.20357 |  3.84717 | -0.12023   | 19.8559  |        9.84407 | 2026-03         | 0.292604 |            115 |
| ElasticNet_wtum          | c6      |  22 |  3.27534 |  4.5552  |  2.76204   | 22.0052  |       12.1211  | 2025-02         | 0.299266 |            115 |
| SARIMA_wtum              | c6      |  22 |  3.63564 |  4.89998 |  1.76744   | 23.9159  |       13.6152  | 2025-02         | 0.33218  |            115 |
| UCM_llt_seasonal_wtum    | c6      |  22 |  3.78579 |  5.64353 |  2.53217   | 25.3332  |       16.3277  | 2025-02         | 0.345844 |            115 |
| ortalama_12ay            | c6      |  22 |  3.88276 |  6.10069 |  3.11425   | 25.763   |       15.9864  | 2025-02         | 0.355077 |            115 |
| ETS_damped_seasonal_w120 | c6      |  22 |  4.21674 |  5.02523 |  1.00686   | 26.4837  |       11.8102  | 2026-03         | 0.384051 |            115 |
| Ridge_wtum               | c6      |  22 |  4.22006 |  5.52919 |  3.75966   | 27.9184  |       13.5443  | 2025-02         | 0.385167 |            115 |
| AutoTheta_wtum           | c6      |  22 |  4.311   |  5.69937 |  2.11798   | 28.0545  |       16.1484  | 2025-02         | 0.393891 |            115 |
| ETS_damped_seasonal_wtum | c6      |  22 |  4.47005 |  6.20138 |  3.11548   | 29.5511  |       17.4862  | 2025-02         | 0.408276 |            115 |
| UCM_llt_seasonal_w120    | c6      |  22 |  4.47205 |  5.24411 |  1.40829   | 28.1077  |       12.2357  | 2026-03         | 0.407493 |            115 |
| ortalama_6ay             | c6      |  22 |  4.68862 |  6.32468 |  1.11744   | 29.984   |       18.5346  | 2025-02         | 0.428238 |            115 |
| AutoTheta_w120           | c6      |  22 |  4.8153  |  5.81805 |  0.622497  | 30.0014  |       15.4071  | 2026-03         | 0.439463 |            115 |
| LightGBM_wtum            | c6      |  22 |  4.98945 |  6.53004 |  4.55094   | 32.9516  |       15.5608  | 2025-02         | 0.455371 |            115 |
| BIRLESIM_median_3        | c6      |  22 |  5.0824  |  6.1867  |  4.98139   | 33.1109  |       12.4497  | 2025-02         | 0.463675 |            115 |
| AutoTheta_w60            | c6      |  22 |  5.25768 |  6.35122 |  0.69139   | 33.2684  |       14.4882  | 2026-03         | 0.479895 |            115 |
| BIRLESIM_mean_3          | c6      |  22 |  5.44425 |  6.56113 |  5.4061    | 35.5619  |       13.5289  | 2025-02         | 0.496914 |            115 |
| ortalama_3ay             | c6      |  22 |  5.52258 |  6.52901 |  0.302667  | 34.4299  |       13.4435  | 2026-03         | 0.504357 |            115 |
| ETS_damped_seasonal_w60  | c6      |  22 |  6.21756 |  7.85238 |  1.64906   | 38.7539  |       18.0559  | 2026-03         | 0.56495  |            115 |
| naive_mevsimsel_12       | c6      |  22 |  6.45612 |  8.92723 |  5.28924   | 39.5462  |       20.187   | 2025-04         | 0.589495 |            115 |
| naive_son_ay             | c6      |  22 |  7.70571 |  9.38499 |  0.219178  | 47.1179  |       24.1893  | 2026-03         | 0.702078 |            115 |
| SARIMA_w60               | c6      |  22 |  7.98895 |  8.76335 |  7.98895   | 50.3246  |       16.7315  | 2026-03         | 0.729817 |            115 |
| LightGBM_sepet_wtum      | yearend |   5 |  2.62041 |  3.06834 |  1.39019   |  5.48672 |        4.8902  | 2024-12         | 0.294321 |             29 |
| Ridge_w120               | yearend |   5 |  3.39574 |  4.62619 |  3.05641   |  6.72873 |        7.95322 | 2024-12         | 0.382942 |             29 |
| SARIMA_w120              | yearend |   5 |  3.55875 |  4.17263 |  1.51451   |  7.52326 |        6.00236 | 2024-12         | 0.399425 |             29 |
| LightGBM_w120            | yearend |   5 |  3.72279 |  4.2036  |  3.72279   |  7.83936 |        6.07346 | 2024-12         | 0.41796  |             29 |
| Ridge_sepet_wtum         | yearend |   5 |  3.72311 |  4.50868 |  2.60569   |  7.66229 |        6.74514 | 2024-12         | 0.418712 |             29 |
| ElasticNet_wtum          | yearend |   5 |  4.07641 |  5.93654 |  4.07641   |  7.91099 |       10.8806  | 2024-12         | 0.460373 |             29 |
| Ridge_wtum               | yearend |   5 |  4.17837 |  5.87635 |  4.01804   |  8.2666  |       11.0565  | 2024-12         | 0.471253 |             29 |
| AutoTheta_wtum           | yearend |   5 |  4.33913 |  6.59516 |  3.6033    |  8.40535 |       13.1326  | 2024-12         | 0.490106 |             29 |
| ortalama_3ay             | yearend |   5 |  4.43024 |  6.0508  |  3.97573   |  8.88501 |       11.4627  | 2024-12         | 0.499176 |             29 |
| ETS_damped_seasonal_wtum | yearend |   5 |  4.46025 |  7.16646 |  4.31266   |  8.46805 |       14.2665  | 2024-12         | 0.504479 |             29 |
| AutoTheta_w120           | yearend |   5 |  4.51099 |  5.10769 |  3.01579   |  9.50663 |        7.78028 | 2024-12         | 0.506422 |             29 |
| SARIMA_wtum              | yearend |   5 |  5.1257  |  6.88534 |  4.63723   | 10.2454  |       12.802   | 2024-12         | 0.577675 |             29 |
| BIRLESIM_median_3        | yearend |   5 |  5.32211 |  6.47081 |  5.32211   | 10.9447  |       11.1569  | 2024-12         | 0.598574 |             29 |
| UCM_llt_seasonal_wtum    | yearend |   5 |  5.4444  |  7.92917 |  5.11618   | 10.6267  |       15.2095  | 2024-12         | 0.614623 |             29 |
| AutoTheta_w60            | yearend |   5 |  5.45211 |  6.76879 |  3.8854    | 11.2294  |       12.4331  | 2024-12         | 0.613125 |             29 |
| BIRLESIM_mean_3          | yearend |   5 |  5.58328 |  6.85919 |  5.58328   | 11.4831  |       12.2359  | 2024-12         | 0.627943 |             29 |
| UCM_llt_seasonal_w120    | yearend |   5 |  5.74686 |  6.30405 |  1.09027   | 12.6097  |        8.57482 | 2025-12         | 0.643156 |             29 |
| ETS_damped_seasonal_w120 | yearend |   5 |  5.80468 |  6.40347 |  0.92359   | 12.7786  |        9.09541 | 2025-12         | 0.649457 |             29 |
| ortalama_12ay            | yearend |   5 |  5.82413 |  8.10108 |  4.74169   | 11.4737  |       14.6175  | 2024-12         | 0.657064 |             29 |
| ortalama_6ay             | yearend |   5 |  5.99673 |  8.41092 |  5.71429   | 11.981   |       16.8325  | 2024-12         | 0.675863 |             29 |
| LightGBM_wtum            | yearend |   5 |  6.1038  |  8.16965 |  6.1038    | 12.2324  |       15.2558  | 2024-12         | 0.687779 |             29 |
| naive_son_ay             | yearend |   5 |  6.65547 |  7.34825 |  1.05211   | 14.8332  |       11.2899  | 2025-12         | 0.743917 |             29 |
| SARIMA_w60               | yearend |   5 |  6.66655 |  7.19402 |  6.66655   | 14.4472  |       10.4366  | 2024-12         | 0.74681  |             29 |
| naive_mevsimsel_12       | yearend |   5 |  6.9301  |  8.04444 |  2.59653   | 14.4297  |       12.358   | 2024-12         | 0.778706 |             29 |
| ETS_damped_seasonal_w60  | yearend |   5 |  8.4496  |  9.75677 |  0.567235  | 19.1339  |       15.8684  | 2025-12         | 0.943239 |             29 |

## Aralık kapsaması

| asama      | hedef   | seviye   |   kapsama |   n |   ortalama_genislik |   interval_score |   WIS_yaklasik | model           |
|:-----------|:--------|:---------|----------:|----:|--------------------:|-----------------:|---------------:|:----------------|
| geliştirme | c12     | %80      |  0.590361 |  83 |            30.1817  |        146.278   |      16.0097   | BIRLESIM_mean_3 |
| geliştirme | c12     | %95      |  0.643836 |  73 |            74.0292  |        463.339   |      16.0097   | BIRLESIM_mean_3 |
| geliştirme | c6      | %80      |  0.694737 |  95 |            17.4011  |         57.1508  |       5.75216  | BIRLESIM_mean_3 |
| geliştirme | c6      | %95      |  0.811765 |  85 |            49.3342  |        138.365   |       5.75216  | BIRLESIM_mean_3 |
| geliştirme | m1      | %80      |  0.790476 | 105 |             3.83237 |          7.83039 |       0.806579 | BIRLESIM_mean_3 |
| geliştirme | m1      | %95      |  0.915789 |  95 |             8.13613 |         17.0707  |       0.806579 | BIRLESIM_mean_3 |
| geliştirme | m10     | %80      |  0.678161 |  87 |             3.93982 |         11.8752  |       1.25769  | BIRLESIM_mean_3 |
| geliştirme | m10     | %95      |  0.805195 |  77 |             9.82137 |         32.4227  |       1.25769  | BIRLESIM_mean_3 |
| geliştirme | m11     | %80      |  0.682353 |  85 |             3.86011 |         12.2821  |       1.28282  | BIRLESIM_mean_3 |
| geliştirme | m11     | %95      |  0.813333 |  75 |            10.0534  |         33.0544  |       1.28282  | BIRLESIM_mean_3 |
| geliştirme | m12     | %80      |  0.662651 |  83 |             3.91577 |         12.7907  |       1.32027  | BIRLESIM_mean_3 |
| geliştirme | m12     | %95      |  0.808219 |  73 |            10.1195  |         33.9151  |       1.32027  | BIRLESIM_mean_3 |
| geliştirme | m2      | %80      |  0.776699 | 103 |             3.69304 |          8.97128 |       0.901665 | BIRLESIM_mean_3 |
| geliştirme | m2      | %95      |  0.913978 |  93 |             9.39543 |         19.0021  |       0.901665 | BIRLESIM_mean_3 |
| geliştirme | m3      | %80      |  0.772277 | 101 |             3.96556 |          9.47543 |       0.945681 | BIRLESIM_mean_3 |
| geliştirme | m3      | %95      |  0.901099 |  91 |             9.22586 |         19.7554  |       0.945681 | BIRLESIM_mean_3 |
| geliştirme | m4      | %80      |  0.767677 |  99 |             4.16181 |         10.1998  |       1.02251  | BIRLESIM_mean_3 |
| geliştirme | m4      | %95      |  0.853933 |  89 |             9.29776 |         22.9977  |       1.02251  | BIRLESIM_mean_3 |
| geliştirme | m5      | %80      |  0.762887 |  97 |             3.94348 |         10.3167  |       1.05939  | BIRLESIM_mean_3 |
| geliştirme | m5      | %95      |  0.850575 |  87 |             9.25979 |         25.0414  |       1.05939  | BIRLESIM_mean_3 |
| geliştirme | m6      | %80      |  0.736842 |  95 |             4.02527 |         10.6821  |       1.08994  | BIRLESIM_mean_3 |
| geliştirme | m6      | %95      |  0.835294 |  85 |             9.18978 |         25.8826  |       1.08994  | BIRLESIM_mean_3 |
| geliştirme | m7      | %80      |  0.731183 |  93 |             3.91117 |         11.0053  |       1.13837  | BIRLESIM_mean_3 |
| geliştirme | m7      | %95      |  0.831325 |  83 |             9.54996 |         28.7018  |       1.13837  | BIRLESIM_mean_3 |
| geliştirme | m8      | %80      |  0.725275 |  91 |             4.00161 |         11.4307  |       1.19972  | BIRLESIM_mean_3 |
| geliştirme | m8      | %95      |  0.839506 |  81 |             9.76424 |         30.8052  |       1.19972  | BIRLESIM_mean_3 |
| geliştirme | m9      | %80      |  0.696629 |  89 |             3.94319 |         11.5659  |       1.2301   | BIRLESIM_mean_3 |
| geliştirme | m9      | %95      |  0.810127 |  79 |             9.66136 |         32.2389  |       1.2301   | BIRLESIM_mean_3 |
| geliştirme | yearend | %80      |  0.666667 |  15 |            17.7482  |         53.8175  |       3.26477  | BIRLESIM_mean_3 |
| geliştirme | yearend | %95      |  1        |   6 |            50.5254  |         50.5254  |       3.26477  | BIRLESIM_mean_3 |
| geliştirme | yoy1    | %80      |  0.72381  | 105 |             4.73029 |         11.3968  |       1.17042  | BIRLESIM_mean_3 |
| geliştirme | yoy1    | %95      |  0.894737 |  95 |            10.9269  |         24.4404  |       1.17042  | BIRLESIM_mean_3 |
| geliştirme | yoy10   | %80      |  0.655172 |  87 |            27.3526  |        118.053   |      12.7589   | BIRLESIM_mean_3 |
| geliştirme | yoy10   | %95      |  0.701299 |  77 |            69.1227  |        362.048   |      12.7589   | BIRLESIM_mean_3 |
| geliştirme | yoy11   | %80      |  0.6      |  85 |            29.2849  |        130.73    |      14.217    | BIRLESIM_mean_3 |
| geliştirme | yoy11   | %95      |  0.653333 |  75 |            72.2411  |        406.358   |      14.217    | BIRLESIM_mean_3 |
| geliştirme | yoy12   | %80      |  0.590361 |  83 |            30.1817  |        146.278   |      16.0097   | BIRLESIM_mean_3 |
| geliştirme | yoy12   | %95      |  0.643836 |  73 |            74.0292  |        463.339   |      16.0097   | BIRLESIM_mean_3 |
| geliştirme | yoy2    | %80      |  0.728155 | 103 |             7.87507 |         22.7314  |       2.21822  | BIRLESIM_mean_3 |
| geliştirme | yoy2    | %95      |  0.870968 |  93 |            22.3976  |         45.0325  |       2.21822  | BIRLESIM_mean_3 |
| geliştirme | yoy3    | %80      |  0.732673 | 101 |            11.1174  |         33.2427  |       3.2593   | BIRLESIM_mean_3 |
| geliştirme | yoy3    | %95      |  0.868132 |  91 |            29.9275  |         66.7453  |       3.2593   | BIRLESIM_mean_3 |
| geliştirme | yoy4    | %80      |  0.737374 |  99 |            14.3713  |         45.614   |       4.49433  | BIRLESIM_mean_3 |
| geliştirme | yoy4    | %95      |  0.820225 |  89 |            37.9618  |         98.3311  |       4.49433  | BIRLESIM_mean_3 |
| geliştirme | yoy5    | %80      |  0.721649 |  97 |            16.7163  |         57.4088  |       5.7522   | BIRLESIM_mean_3 |
| geliştirme | yoy5    | %95      |  0.816092 |  87 |            46.4748  |        134.215   |       5.7522   | BIRLESIM_mean_3 |
| geliştirme | yoy6    | %80      |  0.663158 |  95 |            19.4434  |         69.2784  |       7.01663  | BIRLESIM_mean_3 |
| geliştirme | yoy6    | %95      |  0.811765 |  85 |            56.0071  |        171.916   |       7.01663  | BIRLESIM_mean_3 |
| geliştirme | yoy7    | %80      |  0.655914 |  93 |            20.736   |         81.7411  |       8.29128  | BIRLESIM_mean_3 |
| geliştirme | yoy7    | %95      |  0.807229 |  83 |            60.2888  |        205.65    |       8.29128  | BIRLESIM_mean_3 |
| geliştirme | yoy8    | %80      |  0.659341 |  91 |            22.5848  |         93.1775  |       9.62928  | BIRLESIM_mean_3 |
| geliştirme | yoy8    | %95      |  0.765432 |  81 |            65.3606  |        250.624   |       9.62928  | BIRLESIM_mean_3 |
| geliştirme | yoy9    | %80      |  0.674157 |  89 |            25.1697  |        104.753   |      11.1638   | BIRLESIM_mean_3 |
| geliştirme | yoy9    | %95      |  0.734177 |  79 |            68.323   |        306.48    |      11.1638   | BIRLESIM_mean_3 |
| nihai test | c12     | %80      |  1        |  16 |            89.962   |         89.962   |       8.34691  | BIRLESIM_mean_3 |
| nihai test | c12     | %95      |  1        |  16 |           190.625   |        190.625   |       8.34691  | BIRLESIM_mean_3 |
| nihai test | c6      | %80      |  1        |  22 |            42.2161  |         42.2161  |       3.77311  | BIRLESIM_mean_3 |
| nihai test | c6      | %95      |  1        |  22 |            99.5613  |         99.5613  |       3.77311  | BIRLESIM_mean_3 |
| nihai test | m1      | %80      |  0.925926 |  27 |             4.84367 |          5.19514 |       0.593559 | BIRLESIM_mean_3 |
| nihai test | m1      | %95      |  1        |  27 |            15.462   |         15.462   |       0.593559 | BIRLESIM_mean_3 |
| nihai test | m10     | %80      |  1        |  18 |             7.02672 |          7.02672 |       0.714883 | BIRLESIM_mean_3 |
| nihai test | m10     | %95      |  1        |  18 |            16.1397  |         16.1397  |       0.714883 | BIRLESIM_mean_3 |
| nihai test | m11     | %80      |  1        |  17 |             7.18463 |          7.18463 |       0.716304 | BIRLESIM_mean_3 |
| nihai test | m11     | %95      |  1        |  17 |            16.3821  |         16.3821  |       0.716304 | BIRLESIM_mean_3 |
| nihai test | m12     | %80      |  1        |  16 |             7.37886 |          7.37886 |       0.742178 | BIRLESIM_mean_3 |
| nihai test | m12     | %95      |  1        |  16 |            16.4202  |         16.4202  |       0.742178 | BIRLESIM_mean_3 |
| nihai test | m2      | %80      |  0.884615 |  26 |             5.0347  |          5.63579 |       0.631997 | BIRLESIM_mean_3 |
| nihai test | m2      | %95      |  1        |  26 |            15.721   |         15.721   |       0.631997 | BIRLESIM_mean_3 |
| nihai test | m3      | %80      |  0.88     |  25 |             5.38365 |          5.73231 |       0.669227 | BIRLESIM_mean_3 |
| nihai test | m3      | %95      |  1        |  25 |            16.1201  |         16.1201  |       0.669227 | BIRLESIM_mean_3 |
| nihai test | m4      | %80      |  0.916667 |  24 |             4.93895 |          5.35731 |       0.643859 | BIRLESIM_mean_3 |
| nihai test | m4      | %95      |  1        |  24 |            16.2718  |         16.2718  |       0.643859 | BIRLESIM_mean_3 |
| nihai test | m5      | %80      |  0.869565 |  23 |             4.74058 |          5.11401 |       0.621262 | BIRLESIM_mean_3 |
| nihai test | m5      | %95      |  1        |  23 |            16.809   |         16.809   |       0.621262 | BIRLESIM_mean_3 |
| nihai test | m6      | %80      |  0.954545 |  22 |             5.24877 |          5.40388 |       0.620484 | BIRLESIM_mean_3 |
| nihai test | m6      | %95      |  1        |  22 |            16.0022  |         16.0022  |       0.620484 | BIRLESIM_mean_3 |
| nihai test | m7      | %80      |  0.904762 |  21 |             4.98816 |          5.14711 |       0.612762 | BIRLESIM_mean_3 |
| nihai test | m7      | %95      |  1        |  21 |            16.2964  |         16.2964  |       0.612762 | BIRLESIM_mean_3 |
| nihai test | m8      | %80      |  1        |  20 |             6.72131 |          6.72131 |       0.70231  | BIRLESIM_mean_3 |
| nihai test | m8      | %95      |  1        |  20 |            16.1963  |         16.1963  |       0.70231  | BIRLESIM_mean_3 |
| nihai test | m9      | %80      |  1        |  19 |             6.94232 |          6.94232 |       0.727254 | BIRLESIM_mean_3 |
| nihai test | m9      | %95      |  1        |  19 |            16.2855  |         16.2855  |       0.727254 | BIRLESIM_mean_3 |
| nihai test | yearend | %80      |  1        |   5 |            25.3739  |         25.3739  |       2.63687  | BIRLESIM_mean_3 |
| nihai test | yearend | %95      |  1        |   5 |            50.5254  |         50.5254  |       2.63687  | BIRLESIM_mean_3 |
| nihai test | yoy1    | %80      |  0.962963 |  27 |             8.17928 |          8.29372 |       0.883207 | BIRLESIM_mean_3 |
| nihai test | yoy1    | %95      |  1        |  27 |            23.0303  |         23.0303  |       0.883207 | BIRLESIM_mean_3 |
| nihai test | yoy10   | %80      |  1        |  18 |            72.9604  |         72.9604  |       6.91454  | BIRLESIM_mean_3 |
| nihai test | yoy10   | %95      |  1        |  18 |           172.12    |        172.12    |       6.91454  | BIRLESIM_mean_3 |
| nihai test | yoy11   | %80      |  1        |  17 |            78.22    |         78.22    |       7.54003  | BIRLESIM_mean_3 |
| nihai test | yoy11   | %95      |  1        |  17 |           185.576   |        185.576   |       7.54003  | BIRLESIM_mean_3 |
| nihai test | yoy12   | %80      |  1        |  16 |            89.962   |         89.962   |       8.34691  | BIRLESIM_mean_3 |
| nihai test | yoy12   | %95      |  1        |  16 |           190.625   |        190.625   |       8.34691  | BIRLESIM_mean_3 |
| nihai test | yoy2    | %80      |  0.923077 |  26 |            14.9299  |         15.4045  |       1.54359  | BIRLESIM_mean_3 |
| nihai test | yoy2    | %95      |  1        |  26 |            41.6271  |         41.6271  |       1.54359  | BIRLESIM_mean_3 |
| nihai test | yoy3    | %80      |  0.96     |  25 |            21.7794  |         22.1818  |       2.18458  | BIRLESIM_mean_3 |
| nihai test | yoy3    | %95      |  1        |  25 |            53.0551  |         53.0551  |       2.18458  | BIRLESIM_mean_3 |
| nihai test | yoy4    | %80      |  0.958333 |  24 |            26.8219  |         27.146   |       2.68015  | BIRLESIM_mean_3 |
| nihai test | yoy4    | %95      |  1        |  24 |            68.4137  |         68.4137  |       2.68015  | BIRLESIM_mean_3 |
| nihai test | yoy5    | %80      |  1        |  23 |            35.1611  |         35.1611  |       3.39128  | BIRLESIM_mean_3 |
| nihai test | yoy5    | %95      |  1        |  23 |            88.0134  |         88.0134  |       3.39128  | BIRLESIM_mean_3 |
| nihai test | yoy6    | %80      |  1        |  22 |            51.4034  |         51.4034  |       4.51504  | BIRLESIM_mean_3 |
| nihai test | yoy6    | %95      |  1        |  22 |           114.669   |        114.669   |       4.51504  | BIRLESIM_mean_3 |
| nihai test | yoy7    | %80      |  1        |  21 |            59.9461  |         59.9461  |       5.24672  | BIRLESIM_mean_3 |
| nihai test | yoy7    | %95      |  1        |  21 |           126.929   |        126.929   |       5.24672  | BIRLESIM_mean_3 |
| nihai test | yoy8    | %80      |  1        |  20 |            61.4074  |         61.4074  |       5.69321  | BIRLESIM_mean_3 |
| nihai test | yoy8    | %95      |  1        |  20 |           145.91    |        145.91    |       5.69321  | BIRLESIM_mean_3 |
| nihai test | yoy9    | %80      |  1        |  19 |            64.3724  |         64.3724  |       6.27088  | BIRLESIM_mean_3 |
| nihai test | yoy9    | %95      |  1        |  19 |           164.179   |        164.179   |       6.27088  | BIRLESIM_mean_3 |

## Sınırlar

- Geçmiş veri sürümleri yoktur; değerlendirme *son veri sürümüyle geriye dönük test*tir.
- 24 aylık nihai testte yalnızca iki tamamlanmış yılsonu vardır.
- "En iyi model", bu veri ve bu protokolde en başarılı adaydır; gelecek performans garantisi değildir.
- TimesFM 3.0 ağırlıkları ticari/üretim kullanımına kapalıdır (`timesfm-non-commercial-license-v1.0`).
