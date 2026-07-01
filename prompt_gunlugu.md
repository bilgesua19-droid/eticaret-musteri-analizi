# Prompt Gunlugu - E-Ticaret Analizi

## ASAMA 1: Planlama
**Prompt 1** - Tema secimi
> "Veri bilimi donem projesi icin hangi temayı ve veri setini secmeliyim?"
Sonuc: E-ticaret + UCI Online Retail II secildi.

**Prompt 2** - Arastirma sorulari
> "Online Retail II veri setinden 3 somut arastirma sorusu oner."
Sonuc: 3 arastirma sorusu belirlendi.

## ASAMA 2: Veri Yukleme
**Prompt 3** - CSV yukleme
> "pandas ile CSV yukleyip InvoiceDate sutununu datetime'a ceviren kod yaz."
Sonuc: pd.read_csv(parse_dates) kullanimi ogreniildi.

**Prompt 4** - Veri kesfetme
> "df.info() ciktisini nasil okurum? Veri tiplerini acikla."
Sonuc: object, float64, int64, datetime64 farkliliklari anlasildi.

## ASAMA 3: Veri Temizleme
**Prompt 5** - Eksik deger
> "Her sutundaki eksik deger sayisini ve yuzdesini gosteren tablo olustur."
Sonuc: df.isnull().sum() ile eksik deger ozeti yapildi.

**Prompt 6** - Iade filtresi
> "'C' ile baslayan faturalar iade. Boolean mask ile nasil filtrelerim?"
Sonuc: str.startswith('C') ve ~ operatoru ogreniildi.

**Prompt 7** - Aykiri deger
> "IQR yontemi nedir? Fiyat ve miktarda aykiri degerleri nasil tespit ederim?"
Sonuc: Q1, Q3, IQR hesabi ve ust sinir formulu anlasildi.

## ASAMA 4: Gorselleştirme
**Prompt 8** - Cubuk grafik
> "Ulke bazinda ciro icin etiketli cubuk grafik ciz, viridis paleti kullan."
Sonuc: ax.bar() + ax.text() kombinasyonu ogreniildi.

**Prompt 9** - Cizgi grafik
> "Aylik satis trendini fill_between efektiyle ciz."
Sonuc: ax.fill_between() ile dolgu efekti ogreniildi.

**Prompt 10** - Isi haritasi
> "Gun ve saate gore siparis yogunlugunu isi haritasi olarak goster."
Sonuc: groupby + unstack + sns.heatmap zinciri anlasildi.

**Prompt 11** - Kutu grafigi
> "Box plot ne gosterir? Ulke bazinda sepet tutari icin kutu grafigi ciz."
Sonuc: Medyan, IQR, biyik kavrami anlasildi.

## ASAMA 5: Modelleme
**Prompt 12** - RFM
> "RFM analizi nedir? pandas ile her musteri icin hesaplayan kod yaz."
Sonuc: Recency, Frequency, Monetary metrikleri ogreniildi.

**Prompt 13** - Olceklendirme
> "K-Means'te neden StandardScaler kullanmaliyim?"
Sonuc: Ozellik olceklendirmesinin onemi anlasildi.

**Prompt 14** - Elbow yontemi
> "Elbow yontemi nedir? WCSS nedir? K=2'den 8'e grafik ciz."
Sonuc: Optimal K secimi icin Elbow yontemi anlasildi.

**Prompt 15** - Silhouette skoru
> "Silhouette skoru ne anlama gelir? 0.495 iyi mi?"
Sonuc: Kumeleme kalitesi degerlendirmesi anlasildi.

**Prompt 16** - Segment isimlendirme
> "K-Means 0,1,2 etiketleri verdi. Bunlari is diline nasil ceviririm?"
Sonuc: VIP Sadik, Gelisme Potansiyeli, Kaybolma Riski segmentleri olusturuldu.
