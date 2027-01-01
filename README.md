# DriveDeck

Launcher cho màn hình Android trên ô tô: tốc độ, chỉ đường, nhạc và ứng dụng trên cùng một dashboard. Cần Android 8.0 trở lên.

**Tải bản mới nhất: [daudinhhero2022.github.io/drive-deck-releases](https://daudinhhero2022.github.io/drive-deck-releases)**

![Theme Neon: YouTube, xe và tốc độ, đồng hồ, âm lịch, chuyến đi và thanh nhạc](images/neon.png)

## Giao diện

### Theme Neon, tự chọn nội dung từng ô
Ô chính có chiếc xe chạy theo tốc độ thật và hướng rẽ tiếp theo. Có tốc độ trong vòng cung neon, giờ lớn, ngày âm lịch, quãng đường và thời gian chuyến đi. Chọn vòng xanh cam tại **Cài đặt → Giao diện**.

Theme tự đổi bản ngày và đêm theo giờ, hoặc chọn cố định tại **Cài đặt → Giao diện → Ngày và đêm**. Bản ngày dùng nền xanh dịu, chữ trắng, không chói.

![Theme Neon ban ngày](images/neon-day.png)

Nhấn **Sửa ô** để chọn 1 trong 5 kiểu chia ô, rồi đặt app hoặc widget bạn muốn vào từng ô.

| Sửa ô | Kiểu sáu ô (Standard) |
|---|---|
| ![Chế độ sửa ô](images/neon-edit.png) | ![Sáu ô gồm app, đồng hồ, tốc độ, điều khiển và chuyến đi](images/neon-grid.png) |

Widget của app khác, ví dụ Vietmap Live, đặt thẳng vào một ô: **Sửa ô → Đổi nội dung → Widget app khác**.

Ở chế độ Root, app chạy ngay trong ô, tối đa 3 app cùng lúc. Ở chế độ Standard, ô hiện biểu tượng và chỉ đường của app, chạm để mở.

![Hai ứng dụng chạy trong ô của theme Neon, chụp trên emulator](images/neon-apps.png)

### Theme Silver
Tông bạc dịu, không chói. Một ô lớn, ba ô nhỏ gồm chỉ đường, nhạc và chuyến đi; giờ và sóng nằm trên dock. Nội dung từng ô đổi được như theme Neon. Chọn vòng bạc tại **Cài đặt → Giao diện**.

| Ban ngày | Ban đêm |
|---|---|
| ![Theme Silver ban ngày](images/silver-day.png) | ![Theme Silver ban đêm](images/silver-night.png) |

### Dashboard ban ngày

![Dashboard ban ngày: tốc độ, đồng hồ, thời tiết, điều khiển nhanh và trình phát nhạc](images/home-day.png)

### Dashboard ban đêm
Tự đổi ngày và đêm theo giờ. Dock đặt bên trái, bên dưới hoặc bên phải. Widget YouTube/Web nằm ngay trên dashboard.

![Dashboard ban đêm với dock bên trái](images/home-night.png)

### Chỉ đường
Khi Google Maps hoặc app dẫn đường khác đang chạy, hướng rẽ tiếp theo thay vào chỗ của thời tiết.

![Hướng rẽ tiếp theo hiện trên dashboard](images/navigation.png)

### Hai ứng dụng song song (Root)
Chạy hai ứng dụng thật cạnh nhau trong dashboard, thao tác riêng từng ô. Cần quyền root và Android 10 trở lên.

![Hai ứng dụng chạy song song, chụp trên emulator](images/two-apps.png)

### Ứng dụng và phong cách
Tìm ứng dụng không cần gõ dấu. Có 7 phong cách và hình nền tùy chọn.

| Danh sách ứng dụng | Phong cách |
|---|---|
| ![Danh sách ứng dụng](images/apps.png) | ![Chọn phong cách màu](images/themes.png) |

### Chế độ và cập nhật
Chọn Standard hoặc Root. Bản mới được kiểm tra, tải và cài ngay trong ứng dụng.

| Standard / Root | Cập nhật |
|---|---|
| ![Chọn chế độ](images/modes.png) | ![Đang tải bản cập nhật](images/update.png) |

### Màn hình dọc

<img src="images/portrait.png" alt="Dashboard trên màn hình dọc" width="360">

*Ảnh dựng từ giao diện thật của ứng dụng với dữ liệu và biểu tượng mẫu. Riêng các ảnh hai ứng dụng chạy song song chụp trên emulator Android 11, từ các bản trước 0.4.1.*

## Hai chế độ

| Tính năng | Standard | Root |
|---|---|---|
| Dashboard, theme, khóa PIN, cấu hình từ xa | Có | Có |
| Tốc độ GPS, thời tiết, nhạc, YouTube/Web, chỉ đường | Có | Có |
| Nhúng widget của app khác (tối đa 3) | Có | Có |
| Chạy app thật trong dashboard | Không | Android 10 trở lên; 2 app, theme Neon và Silver 3 app |
| Wi-Fi, Bluetooth | Mở cài đặt của máy | Bật tắt trực tiếp |
| Cập nhật | Android hỏi xác nhận | Cài thẳng |

## Cài đặt

1. Mở link tải ở trên bằng trình duyệt trên màn hình xe, tải APK rồi cài.
2. Mở DriveDeck, chọn **Đặt làm màn hình chính**.
3. Cấp quyền tại **Cài đặt → Quyền**.

Các bản sau: vào **Cài đặt → Cập nhật**.

## Lưu ý

- Mới chạy thử trên emulator Android 11, chưa thử trên màn hình ô tô thật.
- Quãng đường có dấu ≈ khi một phần chặng đi trong lúc app khác mở toàn màn hình; số này thường thấp hơn thực tế.
- YouTube có thể dừng khi mở app khác toàn màn hình.
- DriveDeck không liên kết với Google, YouTube hay các ứng dụng được nhắc đến.

`update.json` là file để ứng dụng nhận biết bản mới.
