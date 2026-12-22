# Đế Chế Tài Chính Online — v3.6 PRO

## Danh sách tệp trong gói
- `index.html`: Mã nguồn hoàn chỉnh của game (chạy độc lập 100%, tích hợp Supabase Online, VietQR chuẩn NAPAS 247, Lãi ngày/tháng & Ví kèm nhật ký 7 ngày, Chuỗi điểm danh 7 ngày, 4 Nhiệm vụ CEO, Hệ thống Cấp bậc CEO, Phân bổ tài sản và tối ưu mượt trên iPhone).
- `manifest.json`: Cấu hình PWA giúp người chơi trên iPhone/Android bấm **Chia sẻ → Thêm vào màn hình chính** để chơi toàn màn hình như ứng dụng thật.

## Hướng dẫn cập nhật lên GitHub Pages ngay trên iPhone
1. Giải nén tệp `dechetaichinh-v3.6.zip` trong ứng dụng **Tệp (Files)** trên iPhone (hoặc dùng thẳng tệp `index.html` xuất riêng).
2. Mở Safari vào kho GitHub `dechetaichinh` của bạn.
3. Bấm **Add file → Upload files**, chọn `index.html` (và `manifest.json` để kích hoạt chế độ PWA).
4. Bấm **Commit changes** và chờ 1–2 phút để GitHub Pages cập nhật.
5. Mở lại trang game và tải lại (`↻`), xác nhận góc trên hiển thị **`🟢 v3.6`**.

## Lưu ý Supabase
- Nếu cột `data` trong bảng `game_world` trên Supabase vẫn còn mảng `"auctions"` chứa tên mẫu cũ, sửa thành `"auctions": [],` rồi lưu lại.
- Bước bảo mật tiếp theo nên làm là bật Row Level Security (RLS) trên 3 bảng `game_users`, `game_world`, `topup_orders`.
