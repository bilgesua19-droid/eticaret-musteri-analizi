# E-Ticaret Musteri Davranisi Analizi

## Proje Ekibi
| Ogrenci No | Ad Soyad | E-posta |
|-----------|----------|---------|
| 1306240057 | Bilge Aygun | bilgeaygun@ogr.iuc.edu.tr |

## Proje Ozeti
Online Retail II veri seti kullanilarak e-ticaret musteri davranislari analiz edilmistir.
Veri temizleme, EDA, gorselleştirme ve K-Means kumeleme (RFM segmentasyonu) uygulanmistir.

## Arastirma Sorulari
1. En cok gelir getiren ulkeler ve urunler hangileridir?
2. Satislar ay ve haftanin gunlerine gore nasil dagilmaktadir?
3. Musteriler RFM analizine gore hangi segmentlere ayrilmaktadir?

## Veri Kaynagi
- Ad: UCI Online Retail II Dataset
- URL: https://archive.ics.uci.edu/dataset/502/online+retail+ii
- Lisans: CC BY 4.0

## Projeyi Calistirma
1. Gereksinimleri kur:
pip3 install pandas numpy matplotlib seaborn scikit-learn openpyxl

2. Notebook'u calistir:
jupyter nbconvert --to notebook --execute ecommerce_analysis_sonuc.ipynb --output sonuc.ipynb

## Kullanilan Kutuphaneler
| Kutuphane | Amac |
|-----------|------|
| pandas | Veri yukleme, temizleme, gruplama |
| numpy | Sayisal hesaplamalar |
| matplotlib | Grafik cizimi |
| seaborn | Gelismis gorselleştirme |
| scikit-learn | StandardScaler, KMeans, silhouette_score |
| openpyxl | Excel dosyasi okuma |
