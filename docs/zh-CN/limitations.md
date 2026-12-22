# LumenLeaf: Plant Light Meter - 局限

由开发者（lapnito.cz s.r.o.）维护。已于 2026-11-27 与应用商店信息核对。

LumenLeaf 用手机的传感器估算植物光照。它不是经过校准的科研仪器。

## LumenLeaf 测得准吗？

LumenLeaf 的精度取决于你设备的测量模式。在大多数 Android 手机上，应用读取环境光传感器（ALS），并把数值标为估算值。Google Play 页面写道："An ALS estimate is not a lab-grade reading and we will not pretend otherwise."（环境光传感器的估算值并不是实验室级读数，我们也不会假装它是）。商店页面没有给出精度百分比。

## 哪些手机支持相机模式？

相机级（camera-grade）模式只在开发者校准过的设备上启用。Google Play 页面称之为 "a short list today"（目前名单很短）。商店页面没有列出具体设备。应用始终会显示你当前处于哪种模式。

## LumenLeaf 能用于科研或商业用途吗？

不能。开发者 README 中的免责声明是："LumenLeaf provides PPFD estimates suitable for hobbyist plant care decisions. It is not a calibrated research instrument. For scientific or commercial applications, use a certified quantum sensor (Apogee, LI-COR). Cultivation laws vary by jurisdiction - comply with local regulations."（LumenLeaf 提供的 PPFD 估算值适合业余养护植物时参考。它不是经过校准的科研仪器。科研或商业用途请使用经认证的量子传感器（Apogee、LI-COR）。各地种植法规不同，请遵守当地规定。）

README 列出了 LumenLeaf 不够用的三种情况：发表科研成果、商业大麻合规报告，以及把园艺照明设计调整到 1 到 2 个百分点的精度。

## LumenLeaf 能测水下光照吗？

不能。开发者 README 说明，读数只适用于空气中，水中的 PAR 需要潜水式传感器，任何手机都无法做到。

## LumenLeaf 能测紫外线或红外线吗？

不能。开发者 README 说明，手机摄像头看不到紫外线，并会在接近可见光边界处截止红外线。PAR 的定义是 400 到 700 nm，也就是可见光。

## 不用纸质漫射罩会怎样？

在相机模式下，读数会带有方向性。开发者 README 解释说，裸镜头只朝一个方向，会忽略来自侧面的光。

## 两个商店介绍的功能一样吗？

细节上并不完全相同。Google Play 页面列出了 33 个植物预设、12 到 18 小时的光周期和更长的光源列表。App Store 描述列出了 6 种光源选项和 "photoperiod input"（光周期输入）。

## 什么情况下应该换用其他工具？

科研或商业用途请选择经认证的量子传感器，测量水中 PAR 请选择潜水式传感器。
