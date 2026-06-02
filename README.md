# İstanbul Kira Tahmin Modeli

İstanbul kiralık daire ilanlarından oluşan 25.000 satırlık veri setiyle kira fiyatı tahmin eden makine öğrenmesi projesi. Lineer Regresyon'dan Gradient Boosting'e 8 farklı model karşılaştırılmıştır.

## Veri Seti

**Kaynak:** Hepsiemlak — İstanbul Kiralık Daire İlanları (2021–2026)  
**Boyut:** 25.000 satır, 29 özellik  
**Hedef:** Aylık kira (TL)

| Özellik | Açıklama |
|---------|----------|
| `gross_area_m2` | Brüt alan (m²) |
| `bedrooms` | Yatak odası sayısı |
| `district` | İlçe (66 unique) |
| `floor / total_floors` | Kat bilgisi |
| `earthquake_grade` | Bina yaşı sınıfı (pre-1999 / 1999-2018 / post-2018) |
| `heating` | Isınma tipi |
| `furnishing` | Eşya durumu |
| `parking` | Otopark |
| `view` | Manzara (boğaz, deniz, şehir…) |
| `transit_distance_min` | En yakın metro durağına yürüme süresi |
| `to_levent_km` | Levent iş merkezine mesafe (km) |
| `inflation_yoy_at_listing` | İlan tarihindeki yıllık enflasyon oranı |
| `tier` | Piyasa segmenti (affordable / mid / premium / luxury) |

## Proje Yapısı

```
.
├── data/
│   ├── raw/
│   │   └── rentals.csv              # Ham veri (değiştirme)
│   └── processed/
│       ├── best_model.pkl           # En iyi model (Gradient Boosting)
│       ├── model_results.csv        # Tüm model metrikleri
│       └── feature_importance.csv   # Feature önem sıralaması
├── notebooks/
│   ├── 01_eda.ipynb                 # Keşifsel veri analizi
│   └── 02_modelleme.ipynb           # Temizleme, FE ve modelleme
├── requirements.txt
└── README.md
```

## Kurulum

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux / Mac
source .venv/bin/activate

pip install -r requirements.txt
```

Notebook'ları çalıştırmak için:

```bash
jupyter notebook
```

`01_eda.ipynb` → `02_modelleme.ipynb` sırasıyla açın.

## Sonuçlar

| Model | Test R² | CV R² | MAE (TL) | MAPE |
|-------|---------|-------|----------|------|
| **Gradient Boosting** | **0.976** | **0.976** | **3.629** | **%14.3** |
| LightGBM | 0.975 | 0.974 | 3.704 | %14.6 |
| XGBoost | 0.975 | 0.974 | 3.718 | %14.7 |
| Random Forest | 0.957 | 0.955 | 4.724 | %19.0 |
| Decision Tree | 0.938 | 0.936 | 5.426 | %22.6 |
| Lineer Regresyon | 0.937 | 0.936 | 5.514 | %23.0 |
| Ridge | 0.937 | 0.936 | 5.513 | %23.0 |
| Lasso | 0.934 | 0.933 | 5.627 | %23.6 |

> Tüm modeller aynı 80/20 train-test split ve 5-katlı çapraz doğrulama ile değerlendirilmiştir.

## En Önemli Özellikler (Gradient Boosting)

1. `inflation_yoy_at_listing` — İlan yılındaki enflasyon (fiyat seviyesinin en güçlü belirleyicisi)
2. `gross_area_m2` — Brüt alan
3. `to_levent_km` — İş merkezine mesafe
4. `district` — İlçe
5. `tier` — Piyasa segmenti
6. `transit_distance_min` — Metro erişimi
7. `area_per_room` — Oda başına m²
