# RNN ve Embedding Karşılaştırması

Bu proje, Hepsiburada yorumlarını sınıflandırmak için üç RNN mimarisini dört embedding yaklaşımıyla karşılaştırır. Amaç, aynı veri bölmesi ve eğitim ayarlarıyla en iyi sonucu veren kombinasyonu incelemektir.

## Model kombinasyonları

| Mimari | Vanilla embedding | C-BOW | Skip-gram | FastText |
|---|---|---|---|---|
| GRU | [Notebook](<variants/GRU/with Vanilla Embedding.ipynb>) | [Notebook](<variants/GRU/with C-BOW Embedding.ipynb>) | [Notebook](<variants/GRU/wtih Skip-gram Embedding.ipynb>) | [Notebook](<variants/GRU/with FastText Embedding.ipynb>) |
| LSTM | [Notebook](<variants/LSTM/with Vanila Embedding.ipynb>) | [Notebook](<variants/LSTM/with C-BOW Embedding.ipynb>) | [Notebook](<variants/LSTM/wtih Skip-gram Embedding.ipynb>) | [Notebook](<variants/LSTM/with FastText Embedding.ipynb>) |
| VanillaRNN (SimpleRNN) | [Notebook](<variants/VanillaRNN/with Vanilla Embedding.ipynb>) | [Notebook](<variants/VanillaRNN/with C-BOW Embedding.ipynb>) | [Notebook](<variants/VanillaRNN/wtih Skip-gram Embedding.ipynb>) | [Notebook](<variants/VanillaRNN/with FastText Embedding.ipynb>) |

## Veri kümesi

Veri dosyası [dataset/hepsiburada.csv](dataset/hepsiburada.csv) konumundadır ve `Rating` ile `Review` sütunlarını içerir. `Rating` değerleri ikili sınıflandırma etiketleri olan `0` ve `1` değerleridir.

Notebook'lar önce çalışma dizininin üst klasörlerinde `dataset/hepsiburada.csv` dosyasını arar. Dosya bulunamazsa Colab Drive'ı `/content/drive` konumuna bağlar ve Drive'ım klasörünü `/content/drive/MyDrive` olarak kullanır; bilinen kök konumları kontrol eder ve gerekirse Drive içinde `hepsiburada.csv` dosyasını alt klasörlerde arar. Dosya tekil olmayan sayıda bulunursa yanlış veriyle devam etmek yerine hata verir.

## Ortak eğitim ayarları

- Eğitim/test bölmesi: %80 / %20; sabit tohum (`42`) ile karıştırılır.
- Doğrulama: eğitim verisinin %10'u.
- Epoch: `10`
- Batch size: `64`
- Sözlük üst sınırı: `10.000` kelime
- Embedding boyutu: `50`
- RNN katmanları: sırasıyla `16`, `8` ve `4` birim.
- Çıkış: sigmoid aktivasyonlu tek Dense birimi.
- Kayıp: binary cross-entropy; optimizer: Adam (`learning_rate=1e-3`).
- Değerlendirme: test kaybı, doğruluk ve karışıklık matrisi.

Vanilla embedding rastgele başlatılır ve sınıflandırma göreviyle birlikte öğrenilir. C-BOW ve Skip-gram vektörleri Gensim Word2Vec ile; FastText vektörleri Gensim FastText ile yalnızca eğitim yorumlarından öğrenilir. Bu üç ön-eğitilmiş embedding modelde sabit tutulur. FastText ayrıca 3-6 karakterlik alt-kelime vektörlerinden yararlanır.

Veri kümesindeki sınıflar dengesiz olduğundan doğruluğu tek başına yorumlamayın; karışıklık matrisini de inceleyin.

## Çalıştırma

1. TensorFlow, NumPy ve Pandas'ın kurulu olduğu bir Python veya Colab ortamı açın. C-BOW, Skip-gram ve FastText notebook'ları Gensim kullanır; bu notebook'larda kurulum hücresi bulunur.
2. İlgili notebook'u açıp hücreleri yukarıdan aşağıya sırayla çalıştırın.
3. Son değerlendirme hücresi test kaybını, doğruluğu ve karışıklık matrisini gösterir; sonuçları Drive'da `/content/drive/MyDrive/results/<mimari>/<embedding>.csv` yoluna ekler. Her çalıştırma yeni satır olarak kaydedilir; önceki denemeler korunur.

Kombinasyonları adil karşılaştırmak için notebook'lardaki ortak veri bölmesini, eğitim ayarlarını ve değerlendirme ölçütlerini değiştirmeden kullanın.

## Deney sonuçları

Tüm modeller 48.700 test örneği üzerinde değerlendirilmiştir. Karışıklık matrisi biçimi `[[TN, FP], [FN, TP]]` şeklindedir.

### Mimari ve embedding karşılaştırması

| Mimari | Embedding | Test kaybı | Test doğruluğu | Pozitif sınıf F1 | Makro-F1 | Karışıklık matrisi |
|---|---|---:|---:|---:|---:|---|
| GRU | Vanilla | 0.1895 | %96.06 | 0.9792 | 0.8066 | `[[1662, 1047], [871, 45120]]` |
| GRU | C-BOW | 0.0933 | **%96.72** | **0.9827** | 0.8220 | `[[1561, 1148], [451, 45540]]` |
| GRU | Skip-gram | **0.0912** | %96.70 | 0.9826 | 0.8309 | `[[1703, 1006], [602, 45389]]` |
| GRU | FastText | 0.1026 | %96.28 | 0.9804 | 0.8107 | `[[1616, 1093], [717, 45274]]` |
| LSTM | Vanilla | 0.1852 | %96.17 | 0.9798 | 0.8057 | `[[1599, 1110], [756, 45235]]` |
| LSTM | C-BOW | 0.0959 | %96.68 | 0.9825 | 0.8275 | `[[1663, 1046], [573, 45418]]` |
| LSTM | Skip-gram | 0.0923 | **%96.76** | **0.9830** | **0.8316** | `[[1677, 1032], [544, 45447]]` |
| LSTM | FastText | 0.0984 | %96.51 | 0.9817 | 0.8147 | `[[1561, 1148], [550, 45441]]` |
| VanillaRNN | Vanilla | 0.2079 | %95.79 | 0.9778 | 0.7761 | `[[1384, 1325], [727, 45264]]` |
| VanillaRNN | C-BOW | 0.1290 | %95.31 | 0.9754 | 0.7271 | `[[1049, 1660], [624, 45367]]` |
| VanillaRNN | Skip-gram | 0.1307 | %95.32 | 0.9755 | 0.7313 | `[[1082, 1627], [652, 45339]]` |
| VanillaRNN | FastText | 0.1249 | %95.14 | 0.9743 | 0.7629 | `[[1455, 1254], [1113, 44878]]` |

### Embedding yaklaşımına göre en iyi sonuçlar

| Embedding | En iyi mimari | Test doğruluğu | Test kaybı | Makro-F1 |
|---|---|---:|---:|---:|
| Vanilla | LSTM | %96.17 | 0.1852 | 0.8057 |
| C-BOW | GRU | %96.72 | 0.0933 | 0.8220 |
| Skip-gram | LSTM | **%96.76** | **0.0923** | **0.8316** |
| FastText | LSTM | %96.51 | 0.0984 | 0.8147 |

### Temel değerlendirme

- En yüksek doğruluk **LSTM + Skip-gram** kombinasyonunda elde edildi: **%96.76**.
- En düşük test kaybı **GRU + Skip-gram** kombinasyonunda elde edildi: **0.0912**.
- Veri setinde pozitif sınıf baskın olduğundan doğruluk tek başına yeterli değildir. Makro-F1 karşılaştırmasında da **LSTM + Skip-gram** en iyi sonucu verdi: **0.8316**.
- Mimari bazında GRU ve LSTM sonuçları birbiriyle yakın; VanillaRNN diğer iki mimariye göre hem kayıp hem makro-F1 açısından geride kaldı.
- Vanilla embedding, veri kümesine göre rastgele başlatılan tek embedding yaklaşımıdır; üç ön-eğitimli modelden daha yüksek kayıp verdi.
- Bu sonuçlar tekli eğitim çalıştırmasına aittir. Sabit tohumlu tekrarlı denemeler yapılmadıysa küçük doğruluk farklarını istatistiksel olarak kesin kabul etmek gerekir.
