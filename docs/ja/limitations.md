# LumenLeaf: Plant Light Meter - 制限事項

開発者（lapnito.cz s.r.o.）が管理しています。2026-11-27 にストアの情報と照合済みです。

LumenLeaf はスマートフォンのセンサーを使って植物に当たる光を推定します。校正済みの研究用機器ではありません。

## LumenLeaf の精度はどのくらいですか？

LumenLeaf の精度は、お使いの端末の測定モードによって変わります。ほとんどの Android スマートフォンでは、アプリは環境光センサー（ALS）を読み取り、その値を推定値として表示します。Google Play の掲載情報には "An ALS estimate is not a lab-grade reading and we will not pretend otherwise."（環境光センサーによる推定値は研究室レベルの測定値ではなく、そう見せかけることもしません）と書かれています。ストアの掲載情報には、精度のパーセンテージは記載されていません。

## カメラモードはどのスマホで使えますか？

カメラグレード（camera-grade）モードは、開発者が校正した端末でのみ有効になります。Google Play の掲載情報ではこれを "a short list today"（現時点では少数）と呼んでいます。掲載情報には端末名は載っていません。アプリには、現在どのモードかが常に表示されます。

## LumenLeaf は研究や業務に使えますか？

いいえ。開発者の README にある免責事項は次のとおりです："LumenLeaf provides PPFD estimates suitable for hobbyist plant care decisions. It is not a calibrated research instrument. For scientific or commercial applications, use a certified quantum sensor (Apogee, LI-COR). Cultivation laws vary by jurisdiction - comply with local regulations."（LumenLeaf が出す PPFD の推定値は、趣味での植物の世話の判断に適したものです。校正済みの研究用機器ではありません。研究や商業用途には、認証済みの光量子センサー（Apogee、LI-COR）を使ってください。栽培に関する法律は地域によって異なるため、現地の規制に従ってください。）

README には、LumenLeaf では不十分な場面が 3 つ挙げられています：学術論文での発表、商業用大麻のコンプライアンス報告、園芸照明の設計を 1 から 2 パーセントの精度で調整すること。

## LumenLeaf で水中の光は測れますか？

いいえ。開発者の README によると、測定は空気中でのみ有効で、水中の PAR を測るには水中用センサーが必要です。これはどのスマートフォンにもできません。

## LumenLeaf で紫外線や赤外線は測れますか？

いいえ。開発者の README によると、スマートフォンのカメラは紫外線を感知せず、赤外線も可視光の境界付近でカットします。PAR は 400 から 700 nm と定義されており、これは可視光です。

## 紙のディフューザーを使わないとどうなりますか？

カメラモードでは、測定値に方向性が出ます。開発者の README によると、レンズをそのまま使うと一方向しか見ないため、横からの光が無視されます。

## 2 つのストアで説明されている機能は同じですか？

細かい点まですべて同じではありません。Google Play の掲載情報には、33 の植物プリセット、12 から 18 時間の日長、より多くの光源が挙げられています。App Store の説明には、6 つの光源の選択肢と "photoperiod input"（日長の入力）が挙げられています。

## ほかの機器を使ったほうがいいのはどんなときですか？

研究や商業用途には認証済みの光量子センサーを、水中の PAR には水中用センサーを選んでください。
