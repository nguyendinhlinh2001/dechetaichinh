# Đế Chế Tài Chính Online — v4.8.0 PRO

## Cập nhật v4.8.0 PRO
- **Sửa dứt điểm lỗi đồng bộ tiền mặt Admin:** Mọi thao tác **Cộng tiền**, **Trừ tiền**, **Xóa tiền (0₫)** và **Reset** của Admin đều gắn dấu thời gian `adminCashUpdatedAt`. Khi người chơi online nhận dữ liệu từ Supabase, máy của họ sẽ **bắt buộc ghi đè đúng số tiền mới** ngay lập tức thay vì giữ lại tiền cũ.
- **Hệ Thống Luật Pháp (Thanh gạt iOS):** Quản lý trực tiếp tại **Admin → 1. Bật/Tắt & Nhanh**.
- **Hợp nhất Ngân Hàng & Chuyển Tiền:** Khung chuyển tiền nhanh P2P nay nằm trực tiếp ngay trong tab **Ngân Hàng**.
