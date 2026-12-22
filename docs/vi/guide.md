# LumenLeaf: Plant Light Meter - hướng dẫn

Do nhà phát triển (lapnito.cz s.r.o.) duy trì. Đã đối chiếu với các cửa hàng ứng dụng vào 2026-11-27.

## Cần gì để dùng LumenLeaf?

Bạn cần một iPhone hoặc điện thoại Android đã cài LumenLeaf. Nếu thiết bị chạy ở chế độ camera, bạn cần thêm một tờ giấy in thông thường để làm tấm khuếch tán. Bạn không cần tài khoản, gói đăng ký hay kết nối internet.

## Cài đặt LumenLeaf cho lần đo đầu tiên như thế nào?

1. Cài LumenLeaf từ cửa hàng dành cho điện thoại của bạn. Xem [Nơi tải](availability.md).
2. Mở ứng dụng và xem nó đang hiển thị chế độ nào: chế độ camera hay ước tính bằng cảm biến ánh sáng môi trường (ALS).
3. Ở chế độ camera, làm theo hướng dẫn có sẵn để làm tấm khuếch tán bằng giấy. Việc này mất khoảng hai phút.
4. Chọn nguồn sáng, ví dụ ánh nắng, LED trắng hoặc HPS.
5. Trên Android, chọn chế độ sử dụng như ánh sáng cửa sổ, lều trồng (giai đoạn sinh trưởng) hoặc rau mầm.

## Làm sao biết cây có đủ ánh sáng không?

1. Chọn cài đặt sẵn cho cây, ví dụ monstera, trầu bà hoặc húng quế. Bạn cũng có thể thêm cây của riêng mình với khoảng PPFD tùy chỉnh.
2. Đặt điện thoại ngang bề mặt lá, như README của nhà phát triển mô tả.
3. Đọc PPFD theo µmol/m²/s.
4. So sánh với khoảng mục tiêu của cài đặt sẵn. Ứng dụng cho biết ánh sáng đang đạt mục tiêu, quá thấp hay quá cao.

## Đọc tích lũy ánh sáng hằng ngày (DLI) như thế nào?

1. Chuyển màn hình đo sang DLI.
2. LumenLeaf chuyển PPFD trực tiếp thành mol/m²/d. Trên Android, ứng dụng dùng quang kỳ của chế độ sử dụng: 12, 14, 16 hoặc 18 giờ mỗi ngày.
3. So sánh giá trị với khoảng DLI mục tiêu của cài đặt sẵn cho cây.

## Nên treo đèn trồng cây cao bao nhiêu?

1. Đo ở nhiều điểm trong lều để tìm điểm quá sáng và góc tối.
2. Lặp lại ở các khoảng cách khác nhau tới đèn. README của nhà phát triển gợi ý 30, 60 và 90 cm.
3. Treo đèn ở độ cao mà PPFD khớp với mục tiêu của cây.

## Lưu và xuất kết quả đo như thế nào?

Mở lịch sử đo và xuất kết quả dưới dạng CSV. Tính năng này được nêu trên trang Google Play.

## Ước tính PPFD mà không cần ứng dụng thế nào?

Đo độ rọi bằng máy đo lux rồi nhân với hệ số của nguồn sáng. README của nhà phát triển đưa ra các hệ số gần đúng sau, tính bằng µmol/m²/s cho mỗi 1000 lux: ánh nắng 18, LED trắng (3500-5000K) 13 đến 15, HPS 12, CMH 14, huỳnh quang T5 12. Để đo trực tiếp, hãy dùng cảm biến lượng tử.
