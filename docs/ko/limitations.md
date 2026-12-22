# LumenLeaf: Plant Light Meter - 한계

개발자(lapnito.cz s.r.o.)가 관리합니다. 2026-11-27에 스토어 정보와 대조해 확인했습니다.

LumenLeaf은 휴대폰 센서로 식물이 받는 빛을 추정합니다. 보정된 연구용 장비가 아닙니다.

## LumenLeaf은 얼마나 정확한가요?

LumenLeaf의 정확도는 기기의 측정 모드에 따라 달라집니다. 대부분의 Android 휴대폰에서 앱은 주변광 센서(ALS)를 읽고 그 값을 추정치로 표시합니다. Google Play 등록 정보에는 "An ALS estimate is not a lab-grade reading and we will not pretend otherwise."(주변광 센서 추정치는 실험실 수준의 측정값이 아니며, 그런 척하지 않겠습니다)라고 적혀 있습니다. 스토어 등록 정보에는 정확도 수치(퍼센트)가 나와 있지 않습니다.

## 카메라 모드는 어떤 휴대폰에서 되나요?

카메라급(camera-grade) 모드는 개발자가 보정한 기기에서만 켜집니다. Google Play 등록 정보는 이를 "a short list today"(현재는 몇 안 되는 목록)라고 표현합니다. 등록 정보에는 기기 이름이 나와 있지 않습니다. 앱은 지금 어떤 모드인지 항상 보여 줍니다.

## LumenLeaf을 연구나 상업용으로 써도 되나요?

아니요. 개발자의 README에 있는 면책 문구는 다음과 같습니다: "LumenLeaf provides PPFD estimates suitable for hobbyist plant care decisions. It is not a calibrated research instrument. For scientific or commercial applications, use a certified quantum sensor (Apogee, LI-COR). Cultivation laws vary by jurisdiction - comply with local regulations."(LumenLeaf은 취미로 식물을 돌볼 때 판단에 쓸 만한 PPFD 추정치를 제공합니다. 보정된 연구용 장비가 아닙니다. 과학적 또는 상업적 용도에는 인증된 광양자 센서(Apogee, LI-COR)를 사용하세요. 재배 관련 법은 지역마다 다르므로 현지 규정을 지키세요.)

README에는 LumenLeaf으로는 부족한 세 가지 경우가 나와 있습니다: 과학 논문 발표, 상업용 대마 규정 준수 보고, 원예 조명 설계를 1~2퍼센트 수준까지 조정하는 일.

## LumenLeaf으로 물속 빛을 잴 수 있나요?

아니요. 개발자의 README에 따르면 측정은 공기 중에서만 유효하며, 물속 PAR을 재려면 수중 센서가 필요한데 어떤 휴대폰도 이를 대신할 수 없습니다.

## LumenLeaf으로 자외선이나 적외선을 잴 수 있나요?

아니요. 개발자의 README에 따르면 휴대폰 카메라는 자외선을 보지 못하고, 적외선도 가시광선 경계 근처에서 차단합니다. PAR은 400~700 nm로 정의되며, 이는 가시광선입니다.

## 종이 디퓨저를 쓰지 않으면 어떻게 되나요?

카메라 모드에서는 측정값이 한 방향에 치우칩니다. 개발자의 README는 렌즈를 그대로 쓰면 한 방향만 향해 옆에서 오는 빛을 무시한다고 설명합니다.

## 두 스토어가 설명하는 기능은 같나요?

세부적으로 모두 같지는 않습니다. Google Play 등록 정보에는 33개 식물 프리셋, 12~18시간 광주기, 더 긴 광원 목록이 나옵니다. App Store 설명에는 6가지 광원 옵션과 "photoperiod input"(광주기 입력)이 나옵니다.

## 다른 장비가 더 나은 경우는 언제인가요?

과학적 또는 상업적 용도라면 인증된 광양자 센서를, 물속 PAR이라면 수중 센서를 선택하세요.
