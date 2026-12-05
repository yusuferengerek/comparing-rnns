# Hepsiburada Yorum Sınıflandırma Sonuçları

## Özet

12 model/embedding birleşimi aynı 48.700 örneklik test kümesinde değerlendirildi. En yüksek doğruluk ve makro-F1 **LSTM + Skip-gram** ile elde edildi. En düşük test kaybı ise **GRU + Skip-gram** kombinasyonundaydı.

| Öne çıkan ölçüt | En iyi birleşim | Sonuç |
|---|---|---:|
| Test doğruluğu | LSTM + Skip-gram | **%96,76** |
| Test kaybı | GRU + Skip-gram | **0,0912** |
| Makro-F1 | LSTM + Skip-gram | **0,8316** |
| Pozitif sınıf (1) F1 | LSTM + Skip-gram | **0,9830** |

> **Kısa yorum:** Doğruluklar yüksek görünse de veri kümesindeki sınıflar dengeli değildir. Bu nedenle modelleri yalnızca doğrulukla sıralamak yanıltıcı olabilir; azınlık sınıfı ölçütleri ve karışıklık matrisleri de dikkate alınmalıdır.

## Deney düzeni

- Test kümesi: **48.700 yorum**; tüm koşumlarda aynı veri bölmesi kullanıldı.
- Bölme ve eğitim ayarları: %80/%20 eğitim/test, `seed=42`, 10 epoch, `batch_size=64`.
- Maksimum sözlük boyutu: 10.000; embedding boyutu: 50.
- CSV kayıtlarındaki dizi uzunluğu: 59 token.
- Her model/embedding birleşimi için CSV’de bir koşum sonucu bulunuyor; tablolar tekrarlı koşumların ortalaması değildir.

Sonuçların kaynak dosyaları `results/<mimari>/<embedding>.csv` altındadır.

## Tüm modellerin karşılaştırması

| Mimari | Embedding | Test kaybı ↓ | Doğruluk ↑ | Sınıf 1 precision | Sınıf 1 recall | Sınıf 1 F1 | Sınıf 0 F1 | Makro-F1 ↑ |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| GRU | Vanilla | 0,1895 | %96,06 | 0,9773 | 0,9811 | 0,9792 | 0,6341 | 0,8066 |
| GRU | C-BOW | 0,0933 | **%96,72** | 0,9754 | 0,9902 | 0,9827 | 0,6613 | 0,8220 |
| GRU | Skip-gram | **0,0912** | %96,70 | **0,9783** | 0,9869 | 0,9826 | 0,6793 | 0,8309 |
| GRU | FastText | 0,1026 | %96,28 | 0,9764 | 0,9844 | 0,9804 | 0,6410 | 0,8107 |
| LSTM | Vanilla | 0,1852 | %96,17 | 0,9760 | 0,9836 | 0,9798 | 0,6315 | 0,8057 |
| LSTM | C-BOW | 0,0959 | %96,68 | 0,9775 | 0,9875 | 0,9825 | 0,6726 | 0,8275 |
| LSTM | Skip-gram | 0,0923 | **%96,76** | 0,9778 | 0,9882 | **0,9830** | **0,6803** | **0,8316** |
| LSTM | FastText | 0,0984 | %96,51 | 0,9754 | 0,9880 | 0,9817 | 0,6477 | 0,8147 |
| VanillaRNN | Vanilla | 0,2079 | **%95,79** | 0,9716 | 0,9842 | **0,9778** | **0,5743** | **0,7761** |
| VanillaRNN | C-BOW | 0,1290 | %95,31 | 0,9647 | **0,9864** | 0,9754 | 0,4788 | 0,7271 |
| VanillaRNN | Skip-gram | 0,1307 | %95,32 | 0,9654 | 0,9858 | 0,9755 | 0,4871 | 0,7313 |
| VanillaRNN | FastText | **0,1249** | %95,14 | **0,9728** | 0,9758 | 0,9743 | 0,5514 | 0,7629 |

`↑` yüksek değer, `↓` düşük değer tercih edilir. Precision, recall ve F1 sütunları belirtilen sınıfa göre hesaplanmıştır.

## Embedding türüne göre en iyi sonuç

Her embedding türü için en iyi mimari, öncelikle doğruluğa göre seçilmiştir.

| Embedding | En iyi mimari | Test kaybı | Doğruluk | Makro-F1 |
|---|---|---:|---:|---:|
| Vanilla | LSTM | 0,1852 | %96,17 | 0,8057 |
| C-BOW | GRU | 0,0933 | %96,72 | 0,8220 |
| Skip-gram | LSTM | 0,0923 | **%96,76** | **0,8316** |
| FastText | LSTM | 0,0984 | %96,51 | 0,8147 |

## Karışıklık matrisleri

Matris düzeni `[[TN, FP], [FN, TP]]` şeklindedir. Burada sınıf `0` negatif, sınıf `1` pozitif etikettir.

| Mimari | Embedding | Karışıklık matrisi |
|---|---|---|
| GRU | Vanilla | `[[1662, 1047], [871, 45120]]` |
| GRU | C-BOW | `[[1561, 1148], [451, 45540]]` |
| GRU | Skip-gram | `[[1703, 1006], [602, 45389]]` |
| GRU | FastText | `[[1616, 1093], [717, 45274]]` |
| LSTM | Vanilla | `[[1599, 1110], [756, 45235]]` |
| LSTM | C-BOW | `[[1663, 1046], [573, 45418]]` |
| LSTM | Skip-gram | `[[1677, 1032], [544, 45447]]` |
| LSTM | FastText | `[[1561, 1148], [550, 45441]]` |
| VanillaRNN | Vanilla | `[[1384, 1325], [727, 45264]]` |
| VanillaRNN | C-BOW | `[[1049, 1660], [624, 45367]]` |
| VanillaRNN | Skip-gram | `[[1082, 1627], [652, 45339]]` |
| VanillaRNN | FastText | `[[1455, 1254], [1113, 44878]]` |

## Bulgular

1. **LSTM + Skip-gram genel olarak en dengeli sonuçtur.** En yüksek doğruluğu ve makro-F1’i verdi; sınıf 0 F1’i de tüm birleşimler arasında en yüksektir.
2. **Skip-gram, GRU ve LSTM’de güçlüdür.** GRU + Skip-gram en düşük kayba sahipken, doğruluk ve makro-F1 bakımından LSTM + Skip-gram az farkla öne çıkar.
3. **C-BOW da rekabetçidir.** GRU + C-BOW, GRU sonuçları arasında en yüksek doğruluğu elde etti.
4. **VanillaRNN daha zayıf azınlık sınıfı performansı gösteriyor.** En iyi VanillaRNN makro-F1’i 0,7761’dir; diğer iki mimarinin en iyi sonuçlarının gerisindedir.
5. **Doğruluğu bağlamıyla değerlendirin.** Test kümesinde 2.709 sınıf 0 ve 45.991 sınıf 1 örneği bulunuyor. Her örneği çoğunluk sınıfı olan `1` diye tahmin etmek bile yaklaşık **%94,44** doğruluk verir. Bu yüzden özellikle sınıf 0 F1 ve makro-F1 karşılaştırmaları önemlidir.

## Metriklerin tanımı

- **Test kaybı:** Binary cross-entropy kaybı; daha düşük olması tercih edilir.
- **Doğruluk:** Doğru tahminlerin tüm örneklere oranı.
- **Precision (sınıf 1):** Pozitif tahminlerin ne kadarının gerçekten sınıf 1 olduğunu ölçer.
- **Recall (sınıf 1):** Gerçek sınıf 1 örneklerinin ne kadarının yakalandığını ölçer.
- **F1:** Precision ve recall’un harmonik ortalaması.
- **Makro-F1:** Sınıf 0 ve sınıf 1 F1 değerlerinin eşit ağırlıklı ortalaması; dengesiz sınıflarda genel doğruluk yanında daha açıklayıcıdır.

## Sınırlamalar

- Her birleşim için yalnızca bir koşum raporlanmıştır. Küçük farklar istatistiksel olarak anlamlı kabul edilmemelidir; güvenilir karşılaştırma için birden fazla eğitim tohumu ile tekrar ve ortalama/standart sapma raporlanmalıdır.
- Sonuçlar bu veri kümesi, ön işleme akışı ve eğitim ayarlarıyla sınırlıdır; farklı bölme veya veri dağılımında sıralama değişebilir.
