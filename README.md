# Đế Chế Tài Chính Online — v5.1.1 PRO (Bản Vá Reset Tài Khoản)

## Sửa lỗi quan trọng ở v5.1.1 PRO
1. **Sửa lỗi Admin Reset trắng không xóa đất đai, nhà cửa, ngân hàng & cổ phiếu:**
   - Sửa xung đột đồng bộ giữa `adminCashUpdatedAt` và `adminUpdatedAt` trong `index.html`: khi máy người chơi nhận tín hiệu `resetAt` hoặc `adminUpdatedAt` mới hơn từ Supabase sẽ **thay thế toàn bộ hồ sơ tài khoản ngay lập tức** và hủy hàng đợi lưu ngược.
   - Bổ sung đồng bộ tức thì giữa 2 tab (`admin.html` ↔ `index.html`) trên cùng thiết bị qua sự kiện `storage`.
2. **Reset sạch 100% mọi hạng mục trong `admin.html`:**
   - Xóa sạch toàn bộ: Tiền mặt (về 500tr ₫), Nhà ở, Biệt thự đang xây, Đất nền, Chung cư, M&A, Ngân hàng (số dư/tiết kiệm/nợ), Cổ phiếu/Crypto, Garage/Đồ hiệu, Tủ lạnh, Học vấn/Bằng cấp, Nghề nghiệp, Hộ chiếu, Khách sạn, Thuế, Tù tội, Công ty sở hữu, Cổ phần góp & Tin đăng P2P.
   - Thay `window.confirm()` bằng cửa sổ xác nhận trực tiếp trong trang để bấm mượt 100% trên iPhone PWA.
