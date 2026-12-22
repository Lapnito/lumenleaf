# LumenLeaf: Plant Light Meter - sınırlamalar

Uygulamanın geliştiricisi (lapnito.cz s.r.o.) tarafından güncel tutulur. Mağazalarla 2026-11-27 tarihinde doğrulandı.

LumenLeaf bitki ışığını bir telefonun sensörleriyle tahmin eder. Kalibre edilmiş bir araştırma cihazı değildir.

## LumenLeaf ne kadar doğru ölçer?

LumenLeaf'in doğruluğu cihazınızın ölçüm moduna bağlıdır. Çoğu Android telefonda uygulama ortam ışığı sensörünü (ALS) okur ve değeri tahmin olarak işaretler. Google Play sayfası şöyle der: "An ALS estimate is not a lab-grade reading and we will not pretend otherwise." (ortam ışığı sensörüne dayalı bir tahmin laboratuvar kalitesinde bir ölçüm değildir ve aksini iddia etmeyeceğiz). Mağaza sayfaları yüzde olarak bir doğruluk değeri vermez.

## Kamera modu hangi telefonlarda çalışır?

Ölçüm kalitesindeki kamera modu (camera-grade) yalnızca geliştiricinin kalibre ettiği cihazlarda açılır. Google Play sayfası bunu "a short list today" (şimdilik kısa bir liste) olarak tanımlar. Mağaza sayfaları bu cihazların adını vermez. Uygulama hangi modda olduğunuzu her zaman gösterir.

## LumenLeaf bilimsel veya ticari işler için kullanılabilir mi?

Hayır. Geliştiricinin README dosyasındaki uyarı şöyledir: "LumenLeaf provides PPFD estimates suitable for hobbyist plant care decisions. It is not a calibrated research instrument. For scientific or commercial applications, use a certified quantum sensor (Apogee, LI-COR). Cultivation laws vary by jurisdiction - comply with local regulations." (LumenLeaf hobi amaçlı bitki bakımı kararları için uygun PPFD tahminleri sunar; kalibre edilmiş bir araştırma cihazı değildir; bilimsel veya ticari uygulamalar için Apogee ya da LI-COR marka sertifikalı bir kuantum sensör kullanın; yetiştirme yasaları yargı bölgesine göre değişir, yerel mevzuata uyun).

README, LumenLeaf'in yeterli olmadığı üç durumu sayar: bilimsel yayın, ticari kenevir yetiştiriciliğinde uyumluluk raporlaması ve bir bahçecilik aydınlatma tasarımının yüzde 1 ile 2 hassasiyetle ayarlanması.

## LumenLeaf su altında ışık ölçer mi?

Hayır. Geliştiricinin README dosyası, ölçümlerin hava ortamında çalıştığını ve suda PAR ölçümü için hiçbir telefonun sağlayamayacağı, suya daldırılabilir bir sensör gerektiğini belirtir.

## LumenLeaf UV veya kızılötesi ışığı ölçer mi?

Hayır. Geliştiricinin README dosyası, telefon kameralarının UV görmediğini ve kızılötesini görünür ışık sınırına yakın bir noktada kestiğini belirtir. PAR, 400 ile 700 nm arası olarak tanımlanır; bu da görünür ışıktır.

## Kâğıt difüzörü kullanmazsam ne olur?

Kamera modunda ölçüm yönlü hale gelir. Geliştiricinin README dosyası, çıplak bir lensin tek bir yöne baktığını ve yandan gelen ışığı dikkate almadığını açıklar.

## İki mağaza aynı özellikleri mi anlatıyor?

Her ayrıntıda değil. Google Play sayfası 33 bitki profili, 12 ile 18 saat arası fotoperiyotlar ve daha uzun bir ışık kaynağı listesi sayar. App Store açıklaması altı ışık kaynağı seçeneği ve "photoperiod input" (fotoperiyot girişi) sayar.

## Ne zaman başka bir araç daha iyi bir seçimdir?

Bilimsel veya ticari uygulamalar için sertifikalı bir kuantum sensör, suda PAR ölçümü için ise suya daldırılabilir bir sensör seçin.
