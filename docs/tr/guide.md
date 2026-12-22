# LumenLeaf: Plant Light Meter - kılavuz

Uygulamanın geliştiricisi (lapnito.cz s.r.o.) tarafından güncel tutulur. Mağazalarla 2026-11-27 tarihinde doğrulandı.

## LumenLeaf'i kullanmak için neye ihtiyacım var?

LumenLeaf yüklü bir iPhone veya Android telefona ihtiyacınız var. Cihazınız kamera modunda çalışıyorsa difüzör için bir sayfa sıradan yazıcı kâğıdına da ihtiyacınız olur. Hesaba, aboneliğe veya internet bağlantısına gerek yoktur.

## İlk ölçüm için LumenLeaf'i nasıl ayarlarım?

1. LumenLeaf'i telefonunuzun mağazasından yükleyin. Bkz. [Erişilebilirlik](availability.md).
2. Uygulamayı açın ve hangi modu gösterdiğine bakın: kamera modu mu, yoksa ortam ışığı sensörü (ALS) tahmini mi.
3. Kamera modundaysanız yerleşik kılavuzu izleyin ve kâğıt difüzörü hazırlayın. Bu yaklaşık iki dakika sürer.
4. Işık kaynağını seçin, örneğin güneş ışığı, beyaz LED veya HPS.
5. Android'de bir kullanım modu seçin, örneğin pencere ışığı, yetiştirme çadırı (vejetatif) veya mikro filiz.

## Bitkimin yeterince ışık alıp almadığını nasıl anlarım?

1. Bitki profilini seçin, örneğin monstera, pothos veya fesleğen. Kendi PPFD aralığınızla kendi bitkinizi de ekleyebilirsiniz.
2. Geliştiricinin README dosyasında anlatıldığı gibi telefonu yaprak yüzeyi hizasında tutun.
3. PPFD değerini µmol/m²/s cinsinden okuyun.
4. Değeri profilin hedef aralığıyla karşılaştırın. Uygulama ışığın hedefte mi, çok düşük mü yoksa çok yüksek mi olduğunu gösterir.

## Günlük ışık toplamını (DLI) nasıl okurum?

1. Göstergeyi DLI'ya geçirin.
2. LumenLeaf anlık PPFD değerini mol/m²/d cinsine çevirir. Android'de kullanım modunuzun fotoperiyodunu kullanır: günde 12, 14, 16 veya 18 saat.
3. Değeri bitki profilinin hedef DLI aralığıyla karşılaştırın.

## Bitki yetiştirme lambası ne kadar yükseğe asılmalı?

1. Aşırı parlak noktaları ve karanlık köşeleri bulmak için çadırın birkaç noktasında ölçüm yapın.
2. Ölçümü lambadan farklı mesafelerde tekrarlayın. Geliştiricinin README dosyası 30, 60 ve 90 cm önerir.
3. Asma yüksekliğini PPFD değerinin bitkinizin hedefiyle eşleştiği yere ayarlayın.

## Ölçümleri nasıl kaydedip dışa aktarırım?

Ölçüm geçmişini açın ve değerleri CSV olarak dışa aktarın. Bu özellik Google Play sayfasında belirtilir.

## Uygulama olmadan PPFD nasıl tahmin edilir?

Aydınlık düzeyini bir lüksmetreyle ölçün ve ışık kaynağına ait bir katsayıyla çarpın. Geliştiricinin README dosyası 1000 lux başına µmol/m²/s cinsinden şu yaklaşık katsayıları verir: güneş ışığı 18, beyaz LED (3500-5000K) 13 ile 15 arası, HPS 12, CMH 14, floresan T5 12. Doğrudan ölçüm için bir kuantum sensör kullanın.
