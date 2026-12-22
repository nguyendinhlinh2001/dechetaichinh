# Đế Chế Tài Chính Online — v4.6.4 PRO

## Cập nhật v4.6.4 PRO
- **Biểu đồ chứng khoán thời gian thực đồng bộ 100% giữa mọi tài khoản:** Sử dụng động cơ **Shared-Epoch Deterministic Market Engine** kết hợp hiệu chỉnh đồng hồ HTTP `Date` từ Supabase — mọi tài khoản, mọi máy đều hiển thị giống hệt từng đồng giá, từng cây nến OHLC, khối lượng `KL`, đường MA5/MA10, Heatmap và Tin Vĩ Mô ở mọi khung giờ (`1P / 5P / 15P / 1H / 1D`).
- **Tự động niêm yết Công ty của người chơi lên sàn chứng khoán:** Tất cả Công ty Lớn & Công ty Con trong `DB.companies` tự động có mã cổ phiếu riêng trên **Bảng Điện → 🏢 CP Người Chơi**, **Biểu Đồ**, **Heatmap**, **Watchlist** và **Mini Game Đoán Nến 15s**; giá gốc được định giá tự động theo Vốn điều lệ, Cấp độ, R&D và số Công ty Con.
- **Đồng bộ Admin toàn server:** Lệnh bơm/xả giá cổ phiếu (`marketAdjust`) và Tin Vĩ Mô ghim bởi Admin được lưu lên Supabase `game_world` và đồng bộ tức thì cho mọi tài khoản.
