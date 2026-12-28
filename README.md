# Ngoc Muse tool — Phiên bản mới nhất v0.9.12 (28/12/2026)

## Tải bản mới nhất

Chọn đúng loại máy:

| Máy của bạn | Tải xuống |
| --- | --- |
| **Windows 64-bit (v0.9.12 — Mới nhất)** | [Tải cho Windows](https://github.com/dinhngocbk-rgb/ngoc-muse-releases/releases/latest/download/Ngoc-Muse-tool-Windows-x64.zip) |
| Mac chip M — Apple Silicon (v0.9.10) | [Tải cho Mac chip M](https://github.com/dinhngocbk-rgb/ngoc-muse-releases/releases/download/muse-v0.9.10/Ngoc-Muse-tool-macOS-Apple-Silicon.zip) |
| Mac dùng chip Intel (v0.9.10) | [Tải cho Mac Intel](https://github.com/dinhngocbk-rgb/ngoc-muse-releases/releases/download/muse-v0.9.10/Ngoc-Muse-tool-macOS-Intel.zip) |

- Trang chi tiết bản phát hành mới nhất (`v0.9.12`): https://github.com/dinhngocbk-rgb/ngoc-muse-releases/releases/latest
- Xem loại chip Mac tại menu Apple > About This Mac (Giới thiệu về máy Mac này).

## Điểm mới trên v0.9.12 (28/12/2026)

- **Nghỉ 65 phút theo giới hạn giờ mới của Muse & tự xoay vòng 0 giây chờ:** Nhận diện chính xác thông báo giới hạn tạo video theo giờ (gồm cả thẻ *Scheduled task*), chỉ tạm nghỉ tài khoản đúng **65 phút** rồi tự bật lại xoay vòng thay vì khóa tới `0h Mỹ`, đồng thời chuyển ngay sang tài khoản khỏe khác trong `0s` không mất lượt retry.
- **Nút `⏳ Nghỉ 65 phút` trực tiếp trên bảng Tài khoản:** Cho phép chủ động đặt/mở nghỉ nhanh từng tài khoản hoặc theo lô.
- **Khóa tắt tiếng trình duyệt chạy ngầm 3 lớp (`--mute-audio` + khóa DOM):** Video hoàn tất trên web không tự phát tiếng gây giật mình; file MP4 tải về máy vẫn giữ nguyên **100% âm thanh gốc**.
- **Auto OTP (`@freesdm.com` & `TempMail.Plus`), kéo thả / `Ctrl+V` ảnh trực tiếp và Muse Video 2.0 (4–30 giây).**

## Cài đặt & Cập nhật tự động

- **Windows:** Giải nén toàn bộ tệp ZIP, mở `Ngoc Muse tool.exe` (giữ nguyên thư mục `_internal` đi kèm cạnh file EXE, không chạy trực tiếp bên trong cửa sổ nén ZIP) -> bấm **Bản quyền** góc phải trên -> dán mã `MUSE-...`.
- **Mac:** Giải nén ZIP, kéo `Ngoc Muse tool.app` vào `Applications` rồi mở. Nếu macOS hỏi lần đầu, vào **System Settings > Privacy & Security > Open Anyway**.
- **Cập nhật online:** Tool tự kiểm tra bản mới khi mở, xác minh chữ ký số & SHA-256 trước khi cập nhật, giữ nguyên toàn bộ tài khoản, proxy và danh sách công việc trên máy.
