# The Emotional Useless Box
 
[English](README.md) | **Tiếng Việt**
 
Một chiếc Useless Box có tính cách. Bạn bật công tắc, hộp sẽ tắt lại, nhưng bạn chọc càng nhiều thì nó càng nổi cáu.
 
![Demo](Useless-Box\Doc\Demo.gif)
 
Mình làm nó hồi năm nhất đại học, với Arduino Nano, hai servo nhỏ và vỏ hộp cắt từ Formex 3 mm. Nắp hộp có servo riêng nên có thể đóng sầm hoặc hé ra nhìn bạn, và một bảng con trỏ hàm chứa các "tính cách" khác nhau của nó.
 
## Tính năng
 
- Tám hành vi, bốn bình tĩnh và bốn cáu kỉnh, lưu trong mảng con trỏ hàm.
- Mức căng thẳng tăng khi bạn bật công tắc liên tục và giảm khi để yên.
- LED RGB báo tâm trạng: xanh lá khi ngủ, vàng khi bình tĩnh, đỏ khi tức giận.
- Nắp có servo riêng nên có thể đóng sầm, lơ lửng hoặc mở từ từ.
- Chạy bằng pin sạc 18650.
 
## Các hành vi
 
| Hàm | Làm gì |
| --- | --- |
| `Normal0` | Nắp mở, dừng ngắn, ngón tay gạt công tắc. |
| `Normal1` | Giống trên nhưng chờ đúng một giây. |
| `Normal2` | Nắp mở chậm, rồi ngón tay thò ra chậm. |
| `Normal3` | Nắp mở, chờ 2 giây, ngón tay lơ lửng gần công tắc rồi mới gạt. |
| `Angry0` | Chờ một giây, đóng sầm nắp 3–6 lần, rồi mở ra và ngón tay gạt công tắc. |
| `Angry1` | Gạt công tắc, rồi ngón tay giật giật tức giận 3–5 lần. |
| `Angry2` | Mở chậm, chuyển đỏ, rồi gạt công tắc. |
| `Angry3` | Đóng sầm, gạt, quay về ngủ, một giây sau quay lại gạt lần nữa rồi giật giật ngón tay. |
| `Watch_Out_For_Me` | Sau khi hộp đã quay về ngủ: nắp hé ra một chút, nằm đó 2 giây để nhìn bạn chằm chằm, rồi đóng lại từ từ. |
 
## Phần cứng
 
| Linh kiện | Vai trò |
| --- | --- |
| Arduino Nano | Vi điều khiển |
| 2× Micro Servo SG90 | Ngón tay (D9) và nắp (D10) |
| 2x Tụ hoá 470 µF | Nối dây nguồn của 2 servor, chống sụt dòng làm reset arduino |
| Công tắc gạt MTS 2 chiều | Công tắc để gạt (D2, `INPUT_PULLUP`) |
| LED RGB | Báo tâm trạng (R / G / B nối D3 / D5 / D6) |
| Pin 18650 + mạch TP4056 | Pin và sạc |
| Mạch boost mini | Nâng điện áp pin lên 5 V |
| Formex 3 mm | Vỏ hộp |
 
### Vỏ hộp
 
![Bản vẽ vỏ hộp](Doc/Formex_layout.png)
 
## Cách hoạt động
 
```mermaid
flowchart LR
    SW[Công tắc được bật] --> S[updateStress]
    S --> P[Chọn hành vi theo mức căng thẳng]
    P --> A[Chạy hành vi]
    A --> Z[sleep: ngón tay và nắp về chỗ, LED xanh lá]
    Z -- "căng thẳng 5+, 1/3 cơ hội" --> D[Watch_Out_For_Me]
    D --> SW
    Z --> SW
```
 
### Căng thẳng
 
- Nếu công tắc bị bật lại trong vòng 5 giây sau khi hộp làm xong hành vi trước, mức căng thẳng tăng: 1 hoặc 2 nếu dưới 3 giây, còn lại tăng 1.
- Sau một quãng nghỉ dài hơn, mức này giảm 1 cho mỗi 2 giây nghỉ. Giá trị được tính ở lần bật tiếp theo.
- Mức căng thẳng nằm trong khoảng 0 đến 10.
 
### Chọn hành vi
 
Mảng hành vi được xếp từ bình tĩnh đến cáu kỉnh. Ở mỗi mức căng thẳng, hộp chọn ngẫu nhiên trong một "cửa sổ" của mảng, và cửa sổ này trượt dần về phía cáu kỉnh khi căng thẳng tăng:
 
| Căng thẳng | Hành vi có thể chọn |
| --- | --- |
| 0–1 | `Normal0` – `Normal3` |
| 2 | `Normal1` – `Normal3` |
| 3 | `Normal1` – `Angry0` |
| 4 | `Normal2` – `Angry0` |
| 5 | `Normal2` – `Angry1` |
| 6–7 | `Normal3` – `Angry1` |
| 8–9 | `Angry0` – `Angry2` |
| 10 | `Angry1` – `Angry3` |
 
- **The Velvet Glove:** từ mức căng thẳng 9 trở lên, có 10 % cơ hội hộp chọn một hành vi nhẹ nhàng (`Normal0` – `Normal2`), để nó luôn khó đoán.
- **The Death Stare:** từ mức 5 trở lên, sau khi hộp đã gạt công tắc và quay về ngủ, có một phần ba cơ hội nó hé nắp ra nhìn chằm chằm vào bạn (`Watch_Out_For_Me`).
 
### Servo chuyển động mượt
 
`finger(val, speed)` và `cover(val, speed)` không nhảy thẳng tới góc đích. Chúng đọc góc hiện tại rồi dịch từng bước trong vòng lặp, nên `speed` quyết định servo chạy nhanh hay chậm.
 
### Cấu trúc mã
 
Chương trình chia thành ba tab để tách chi tiết phần cứng khỏi mã hành vi:
 
| File | Vai trò |
| --- | --- |
| `UselessBox.ino` | `setup()` và `loop()`, biến toàn cục, mảng con trỏ hàm. |
| `HardWare.ino` | Hàm điều khiển LED và servo: `setRGB`, `finger`, `cover`, `sleep` và các chuyển động giận dữ. |
| `Action.ino` | Các hành vi cảm xúc và `Watch_Out_For_Me`. |
 
Muốn thêm một tâm trạng mới, mình chỉ viết một hàm trong `Action.ino` rồi thêm vào mảng.
 
## Cài đặt
 
1. Clone repo về máy.
2. Mở thư mục chương trình bằng Arduino IDE (`UselessBox.ino`, `HardWare.ino` và `Action.ino` sẽ mở cùng nhau).
3. Chọn board *Arduino Nano*. Nếu nạp báo lỗi `not in sync: resp=0x00`, chọn `Tools > Processor > ATmega328P (Old Bootloader)`.
4. Nạp chương trình. `Servo.h` có sẵn trong IDE.
 
### Code kiểm tra phần cứng
 
[`Hardware_Test.ino`](Hardware_Test/Hardware_Test.ino) là toàn bộ chương trình gói trong một file. Hàm `loop()` chỉ chạy `Normal3`, phần tính căng thẳng đã được comment lại. Mình dùng nó để kiểm tra dây nối và góc servo trước khi thêm các tâm trạng. Đây là bản cũ hơn, nên một số giá trị (ví dụ góc `Touch` của ngón tay) khác với chương trình chính.
 
Logic công tắc bị đảo do cách nối dây: gạt **lên** = hở mạch = `HIGH` = hộp hoạt động, gạt **xuống** = đóng mạch = `LOW` = hộp ngủ.
 
## Những vấn đề mình gặp
 
**Đế hộp quá yếu.** Đế 120×100 mm làm bằng Formex 3 mm dễ cong, mặt trước, mặt sau và nắp cũng vậy. Mình dán thêm một lớp để dày 6 mm, và nới rộng thiết kế để các tấm bên che đường cắt ở đế.
 
**Công tắc cứ xoay.** Formex mềm nên chỉ siết đai ốc là không đủ. Mình xếp vòng đệm theo thứ tự: đệm răng, rồi đệm có chốt với răng hướng lên. Khi siết đai ốc, răng cắm vào Formex và giữ công tắc không xoay.
 
**Bong mất một chân đồng trên TP4056.** Do thiếu kinh nghiệm hàn, chân `OUT−` bị bong ra. Mình cạo lớp sơn xanh trên đường mạch dẫn tới nó, hàn dây vào chỗ đồng lộ ra, rồi phủ keo UHU lên mối hàn để kéo dây cũng không làm rách mạch.
 
**Nạp code báo `not in sync: resp=0x00`.** Nano của mình dùng bootloader cũ. Chọn `ATmega328P (Old Bootloader)` là hết.
 
**Hàn dây công tắc nhầm cực.** Logic bị đảo, nên thay vì gỡ hàn lại, mình dùng `INPUT_PULLUP` và đảo logic trong code: hở mạch = `HIGH` = hoạt động, đóng mạch = `LOW` = ngủ.
 
## Hạn chế và hướng phát triển
 
- Các hành vi dùng `delay()` nên công tắc không được đọc trong lúc hành vi đang chạy. Viết lại thành máy trạng thái dùng `millis()` sẽ giúp hộp phản ứng ngay giữa chừng.
- Có thể tạo thêm nhiều hành vi mới khi có ý tưởng
 
