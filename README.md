# TV Box IPTV (Android TV)

Ứng dụng xem tivi cho TV Box sử dụng nguồn từ `https://raw.githubusercontent.com/khanh71/All-In-One-IPTV/main/http-iptv.m3u` và lịch phát sóng EPG từ `https://epg.io.vn/epg.xml`.

## Điều khiển bằng Remote
- **Phím Trái (`◀`) lần 1:** Mở bảng **Nhóm kênh & Yêu thích** (kèm nút Giọng nói và Đặt làm mặc định).
- **Phím Trái (`◀`) lần 2:** Mở **Danh sách kênh** của nhóm đang chọn.
- **Giữ OK trên kênh:** Thêm / bỏ kênh khỏi **★ Yêu thích**.
- **Phím Phải (`▶`):** Mở **Lịch phát sóng (EPG)** của kênh đang xem.
- **Phím Lên / Xuống (`▲` / `▼`):** Chuyển kênh trực tiếp.
- **Phím OK (khi đang xem):** Mở tìm kiếm bằng **giọng nói** (nói tên kênh như "VTV1", "HTV7"...).
- **Phím Back:** Đóng bảng overlay đang mở.

## Cách Build APK tự động trên GitHub
1. Tạo một repository mới trên GitHub.
2. Tải toàn bộ thư mục/file trong file zip này lên nhánh `main`.
3. Vào tab **Actions** → chọn workflow **Build Android APK** → bấm **Run workflow** (hoặc tự chạy khi push).
4. Sau khi build xong (khoảng 2–4 phút), tải artifact **IPTVBox-TV-debug-apk** về và cài lên TV Box.
