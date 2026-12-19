# İkinci El Araç Fiyat Analizi ve Piyasa Değeri Karşılaştırması

🇬🇧 [English](README.md) | 🇹🇷 Türkçe

Veri Madenciliği dersi ödevi. İkinci el araç açık artırma verisi üzerinde veri temizleme, keşifsel analiz, **regresyon**, **sınıflandırma** ve **kümeleme** uygulanmıştır. Ders kaynağı: *Python ile Veri Madenciliği* (Caner Erden).

## Veri Seti

- **Kaynak:** Kaggle - *Used Car Auction Prices* (Bojan Tunguz)
- **Orijinal boyut:** 558.811 satır, 16 sütun (yaklaşık 89 MB)
- **Bu repoda:** `data/car_prices_ornek.csv` - rastgele **50.000 satırlık örneklem** (`random_state=42`, VIN sütunu çıkarıldı)
- **Kapsam:** ABD açık artırma satışları, dolar cinsinden, Ocak 2014 - Temmuz 2015. Türkiye piyasasını yansıtmaz.

## Yöntem ve Bulgular

| Adım | Yöntem | Kısa sonuç |
|---|---|---|
| Temizlik | küçük harfe çevirme, mantıksız km/fiyat eleme, eksik değer yönetimi | 50.000 satırdan 47.394'ü kaldı (%5,2 elendi) |
| Fiyat tahmini | Doğrusal Regresyon, Karar Ağacı | R² ≈ 0,62 (iki model de çok yakın) |
| Sınıflandırma | Lojistik Regresyon | "Piyasa değerinin üstünde mi satıldı?" doğruluk **%64,4** (temel model %52,8) |
| Kümeleme | K-Means (k=4) | 4 anlamlı araç segmenti |

**Regresyon (piyasa değeri `mmr` özellik olarak kullanılmadı):**

| Model | R² (test) | R² (5-kat CV) | MAE ($) |
|---|---|---|---|
| Doğrusal Regresyon | 0,617 | 0,615 | 3.817 |
| Karar Ağacı (derinlik=8) | 0,612 | 0,596 | 3.702 |

`mmr` bilerek dışarıda bırakıldı, çünkü satış fiyatıyla neredeyse aynı şeyi ölçer ve tahmini anlamsızlaştırır. Karar ağacında derinlik 8'den sonra eğitim başarısı artarken test başarısı düşüyor (aşırı öğrenme).

**Sınıflandırma:** Hedef, `satış fiyatı > mmr` olup olmadığıdır (veride yaklaşık %47 oranında piyasa üstü satış var). Model temel yönteme göre anlamlı biçimde iyi, ancak 0,64 civarı bir doğruluk "güçlü tahmin" sayılmaz; fiyat farkı büyük ölçüde açık artırmadaki rastgele etkenlere bağlı.

**Kümeleme (k=4):**

| Segment | Araç sayısı | Ort. fiyat ($) | Ort. yaş | Ort. km |
|---|---|---|---|---|
| Yeni ve pahalı | 6.908 | 31.046 | 2,1 | 28.396 |
| Yeni, ana akım | 22.735 | 14.487 | 2,3 | 35.882 |
| Orta yaşlı | 10.891 | 8.932 | 6,7 | 92.895 |
| Eski ve ucuz | 6.860 | 3.430 | 11,1 | 152.839 |

Grafikler `grafikler/`, sayısal sonuç tabloları `sonuclar/` klasöründedir.

## Sınırlılıklar

- Veri ABD'ye ve 2014-2015 dönemine aittir.
- Model/versiyon, donanım ve hasar bilgisi kullanılmadığı için fiyat tahmini sınırlıdır (R² ≈ 0,62).
- Ağaç derinliği test setindeki sonuca bakılarak seçildi; daha doğrusu çapraz doğrulamalı arama (`GridSearchCV`) olurdu.
- Örneklem 50.000 satırdır; tam veriyle sonuçlar bir miktar değişebilir.

## Çalıştırma

```bash
git clone <repo-adresi>
cd <repo-klasoru>
pip install -r requirements.txt
jupyter notebook ikinci_el_arac_analizi.ipynb
```

Tam veriyle denemek isterseniz CSV'yi Kaggle'dan indirip `data/car_prices.csv` olarak kaydedin ve notebook'taki `pd.read_csv("data/car_prices_ornek.csv")` satırında dosya yolunu değiştirin. Tam dosya `.gitignore` ile repodan hariç tutulur.

## Klasör Yapısı

```
├── ikinci_el_arac_analizi.ipynb   # tüm analiz (çalıştırılmış çıktılarla)
├── data/car_prices_ornek.csv      # 50.000 satırlık örneklem
├── grafikler/                     # üretilen grafikler (PNG)
├── sonuclar/                      # model karşılaştırma ve küme tabloları (CSV)
├── requirements.txt
├── README.md                      # English
└── README.tr.md                   # Türkçe
```
