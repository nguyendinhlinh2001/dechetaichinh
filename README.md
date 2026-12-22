# Đế Chế Tài Chính Online — v3.8 PRO

## Hệ thống thông báo phiên bản mới (3 kênh tự động)
1. **Tự động qua `version.json`:** Mỗi lần ra bản mới, chỉ cần nâng số `"version"` và `"changelog"` trong `version.json` rồi tải lên cùng `index.html`. Game tự quét lúc mở trang, mỗi 60 giây và khi người chơi quay lại tab Safari/PWA.
2. **Đẩy tức thì qua Quản Trị Admin (Supabase Realtime):** Vào **Quản Trị Admin → 4. Thông Báo & Update**, nhập số phiên bản mới + ghi chú tính năng + chọn Bắt buộc/Khuyến nghị → bấm **Phát Thông Báo Update**. Tất cả người chơi đang mở game sẽ thấy thông báo trong vòng **8 giây**.
3. **Dự phòng qua `<meta name="app-version">` trong `index.html`:** Kể cả khi bạn chỉ tải lên `index.html` mới (có đổi số version) mà quên sửa `version.json` hay bấm ở Admin, game vẫn tự nhận ra bản mới và hiện thanh cập nhật.

## Quy trình ra bản cập nhật mới từ lần sau (trên iPhone)
1. Tải tệp `index.html` mới (và `version.json` mới) lên kho GitHub `dechetaichinh` → **Commit changes**.
2. Chờ 1–2 phút cho GitHub Pages xuất bản xong.
3. (Tùy chọn để báo ngay lập tức trong 8 giây) Mở game → **Quản Trị Admin → 4. Thông Báo & Update** → nhập số phiên bản mới + nội dung → bấm **🚀 Phát Thông Báo Update**.
4. Người chơi bấm **⚡ Cập Nhật Ngay** sẽ tự động xả cache Safari/PWA và tải đúng bản mới nhất, sau đó hiện 1 lần bảng **🎉 Đã Cập Nhật Thành Công** kèm danh sách tính năng mới.
