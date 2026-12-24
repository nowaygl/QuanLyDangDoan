# Hệ thống Quản lý Công tác Đảng & Đoàn (OFFLINE 5.5)
**Tác giả: Phạm Tiến Đạt - Tiểu đoàn 1 - Lữ đoàn 96**

## Cách build file `.exe` Windows tự động trên GitHub
1. Tạo một repository mới trên GitHub (Public hoặc Private đều được).
2. Giải nén gói zip này và tải toàn bộ thư mục/file lên repository (bao gồm thư mục `.github/workflows/build.yml`).
3. Vào tab **Actions** → chọn workflow **Build Windows EXE (QuanLy Dang Doan Lu96)** (tự động chạy khi push, hoặc bấm **Run workflow**).
4. Sau khoảng 2–3 phút, vào mục **Releases** bên phải trang chủ repository để tải 2 file:
   - `QuanLy_DangDoan_Lu96_Portable.exe` (chạy thẳng không cần cài đặt)
   - `Setup_QuanLy_DangDoan_Lu96_v5.5.0.exe` (bộ cài đặt có shortcut Desktop)

## Cấu trúc gói mã nguồn
- `web/index.html`: Toàn bộ ứng dụng HTML5 chạy 100% offline.
- `main.js` & `package.json`: Cấu hình đóng gói Electron Windows 64-bit.
- `assets/icon.ico` & `assets/icon.png`: Biểu tượng ứng dụng 256×256 chuẩn Windows.
- `.github/workflows/build.yml`: Quy trình build tự động và phát hành lên GitHub Releases.
