# DriveDeck

Launcher cho màn hình Android trên ô tô: tốc độ, chỉ đường, nhạc và ứng dụng trên cùng một dashboard. Cần Android 8.0 trở lên.

**Tải bản mới nhất: [daudinhhero2022.github.io/drive-deck-releases](https://daudinhhero2022.github.io/drive-deck-releases)**

![Dashboard ban ngày: tốc độ, đồng hồ, thời tiết, điều khiển nhanh và trình phát nhạc](images/home-day.png)

## Giao diện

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
Tìm ứng dụng không cần gõ dấu. Có 5 phong cách màu và hình nền tùy chọn.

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

*Ảnh dựng từ giao diện thật của ứng dụng với dữ liệu và biểu tượng mẫu. Riêng ảnh hai ứng dụng song song chụp trên emulator Android 11.*

## Hai chế độ

| Tính năng | Standard | Root |
|---|---|---|
| Dashboard, theme, khóa PIN, cấu hình từ xa | Có | Có |
| Tốc độ GPS, thời tiết, nhạc, YouTube/Web, chỉ đường | Có | Có |
| Nhúng widget của app khác (tối đa 3) | Có | Có |
| Hai ứng dụng song song | Không | Android 10 trở lên |
| Wi-Fi, Bluetooth | Mở cài đặt của máy | Bật tắt trực tiếp |
| Cập nhật | Android hỏi xác nhận | Cài thẳng |

## Cài đặt

1. Mở link tải ở trên bằng trình duyệt trên màn hình xe, tải APK rồi cài.
2. Mở DriveDeck, chọn **Đặt làm màn hình chính**.
3. Cấp quyền tại **Cài đặt → Quyền**.

Các bản sau: vào **Cài đặt → Cập nhật**.

## Lưu ý

- Mới chạy thử trên emulator Android 11, chưa thử trên màn hình ô tô thật.
- YouTube có thể dừng khi mở app khác toàn màn hình.
- DriveDeck không liên kết với Google, YouTube hay các ứng dụng được nhắc đến.

`update.json` là file để ứng dụng nhận biết bản mới.
