# TPZabook v0.7.3 🚀

Ứng dụng PC hợp nhất **Facebook • Messenger (fMess) • Zalo** viết bằng **Rust**, giao diện **Liquid Glass** giọt nước cầu vồng, nhẹ RAM và không dùng PowerShell.

## ✨ Điểm nổi bật
- **3 trong 1**: Facebook giữ nguyên UI gốc (đã ẩn nút Messenger thừa), Messenger tách tab `fMess` riêng, Zalo chạy native Rust siêu nhẹ.
- **Thông báo & cuộc gọi góc dưới phải (0 PowerShell)**:
  - Popup native Win32 có logo TPzabook, hỗ trợ cả **Zalo, Messenger và Facebook**.
  - Thẻ cuộc gọi đến kiểu Zalo có nút **Trả lời / Từ chối** ngay trên popup.
- **Tối ưu RAM tối đa**:
  - Chuyển qua lại FB ↔ fMess ↔ Zalo đóng băng tức thì `0 ms` (không reset trang).
  - Đo RAM chuẩn theo Task Manager (`Private Working Set`).
  - Tự dọn bộ nhớ khi thu nhỏ / rảnh > 60s.
- **Zalo gửi file ổn định**: tự động nén `.zip` khi Zalo chặn định dạng (`.exe`, `.msi`, ...).
- **Ẩn xuống khay hệ thống & Khởi động cùng Windows**: mặc định bấm `X` ẩn khay để nhận tin nhắn & cuộc gọi nền.

## 📥 Cài đặt
1. Tải **`TPzabook-Setup.exe`** ở mục **Releases**.
2. Chạy file cài đặt (không cần quyền Admin/UAC).
3. Mở **TPzabook** từ Start Menu / Desktop và tự đăng nhập tài khoản của bạn.

> 🔒 File cài đặt hoàn toàn sạch, **không chứa dữ liệu hay tài khoản cá nhân** — toàn bộ cookie/phiên đăng nhập được lưu riêng trong `%LOCALAPPDATA%` trên máy mỗi người.
