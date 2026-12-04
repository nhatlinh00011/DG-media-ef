# DG Musify Web (Beta)

Bản web thử nghiệm chạy trực tiếp trên trình duyệt, không cần cài đặt.

## Chạy
- Mở `web/index.html` bằng trình duyệt hiện đại hoặc bật GitHub Pages từ thư mục `/web`.
- Import media bằng nút Import Media.
- Import Effect Pack ZIP để giải nén video, ảnh, audio và preset JSON vào Media Library.
- Chọn media và thêm vào timeline. Lưu project tạo JSON (media gốc cần import lại khi mở project).

## Có trong bản beta
- Media Library và preview media đơn.
- Import ZIP bằng JSZip CDN.
- 3 track cơ bản: Video, Audio, FX.
- Di chuyển clip bằng kéo thả, chỉnh Start/Duration, split/delete.
- 10 preset mẫu và lưu project JSON.

## Giới hạn hiện tại
- Chưa có backend; tài nguyên ở trong trình duyệt và không đồng bộ nhiều thiết bị.
- Chưa render/composite timeline nhiều track ra MP4. Cần backend FFmpeg hoặc WebCodecs pipeline ở phiên bản tiếp theo.
- Import ZIP cần kết nối internet để tải JSZip từ CDN.
- Đây là web companion độc lập, không thay thế app desktop Python/PySide6.

## GitHub Pages
Settings → Pages → Deploy from a branch → main → /(root) nếu đặt file ở root, hoặc chọn /web nếu cấu hình hỗ trợ thư mục đó. URL dự kiến: https://nhatlinh00011.github.io/DG-media-ef/
