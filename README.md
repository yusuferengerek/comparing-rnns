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

12 model/embedding koşumunun ayrıntılı karşılaştırması, karışıklık matrisleri ve metrik açıklamaları için [deney sonuçları raporuna](RESULTS.md) bakın.

Öne çıkan sonuçlar:

- En yüksek doğruluk ve makro-F1: **LSTM + Skip-gram** — %96,76 doğruluk, 0,8316 makro-F1.
- En düşük test kaybı: **GRU + Skip-gram** — 0,0912.
- Her birleşim için tek koşum bulunduğundan, küçük farklar istatistiksel olarak kesin kabul edilmemelidir.
