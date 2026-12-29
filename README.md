# Smart Photo Library

Ứng dụng thư viện ảnh cá nhân cho Windows 10/11. Xây dựng bằng Tauri 2, React, TypeScript, Rust và SQLite.

## Nguyên tắc thiết kế
- Local-first: ảnh gốc không bị di chuyển, chỉnh sửa hay tải lên Internet.
- Người dùng chủ động chọn thư mục/ổ đĩa được phép quét.
- SQLite lưu chỉ mục; thumbnail được lưu trong thư mục dữ liệu ứng dụng.
- Phát hiện trùng hoàn toàn bằng SHA-256; chỉ đề xuất, không tự xóa.
- Có thể mở rộng bằng các mô hình AI chạy local ở các giai đoạn tiếp theo.

## Chức năng trong repository hiện tại
- Chọn và quản lý nhiều thư mục nguồn bằng hộp thoại Windows.
- Quét đệ quy định dạng ảnh phổ biến.
- Tạo thumbnail và lưu chỉ mục SQLite.
- Tìm kiếm theo tên tệp và đường dẫn.
- Hiển thị lưới ảnh, thông tin cơ bản và mở ảnh gốc.
- Phát hiện nhóm ảnh trùng byte-for-byte bằng SHA-256.
- Lưu tiến độ theo từng tệp; quét lại sẽ bỏ qua tệp không thay đổi.
- Không có mã tải ảnh lên Internet hoặc dịch vụ đám mây.

## Những phần chưa được bật trong bản nền tảng
Nhận diện khuôn mặt, tìm kiếm ngữ nghĩa tiếng Việt, OCR, bản đồ GPS, kỷ niệm tự động và phát hiện ảnh gần giống cần tích hợp mô hình local và kiểm thử riêng. Repository đã được tổ chức để bổ sung các mô-đun này; không tuyên bố các chức năng AI đó đã hoạt động trong bản hiện tại.

## Yêu cầu phát triển
- Windows 10/11 64-bit
- Node.js 20+
- Rust stable + target `x86_64-pc-windows-msvc`
- Microsoft C++ Build Tools / Visual Studio Build Tools
- WebView2 Runtime (thường có sẵn trên Windows 11)

## Chạy ở chế độ phát triển
```powershell
npm install
npm run tauri dev
```

## Tạo bộ cài Windows
```powershell
npm install
npm run tauri build
```
Artifact được tạo trong `src-tauri/target/release/bundle/` (MSI/NSIS tùy cấu hình Tauri).

## Dữ liệu ứng dụng
Cơ sở dữ liệu và thumbnail nằm trong thư mục AppData của ứng dụng (Tauri `app_data_dir`). Xóa ứng dụng không đồng nghĩa với xóa dữ liệu này. Nên sao lưu thư mục dữ liệu ứng dụng trước khi nâng cấp lớn.

## Đưa lên GitHub
1. Tạo repository mới tên `Smart-Photo-Library`.
2. Giải nén toàn bộ nội dung ZIP vào thư mục repository.
3. Chạy:
```powershell
git init
git add .
git commit -m "Initial Smart Photo Library desktop app"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/Smart-Photo-Library.git
git push -u origin main
```
4. GitHub Actions có workflow build Windows khi push tag dạng `v*` hoặc chạy thủ công.

## Bảo mật và quyền riêng tư
Ứng dụng không gửi ảnh ra ngoài. Tuy nhiên, việc cài dependency và tải mô hình AI (khi bổ sung) cần Internet. Sau khi cài đủ thành phần, thao tác quản lý thư viện ảnh được xử lý local. Chỉ thêm những thư mục bạn tin cậy; không chạy ứng dụng với quyền Administrator nếu không cần thiết.
