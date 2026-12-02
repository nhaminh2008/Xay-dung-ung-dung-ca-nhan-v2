# NoteFlow — Personal Notes Manager

**Sinh viên:** Võ Nguyễn Nhật Minh  
**Mã sinh viên:** PK04900

Ứng dụng ghi chú cá nhân tĩnh, triển khai trên GitHub Pages.

## Chức năng
- Màn hình đăng nhập demo.
- Tạo, sửa, xóa ghi chú; phân loại theo loại, mức khẩn cấp, ngày hạn.
- Tìm kiếm, lọc, sắp xếp, yêu thích, ghim ưu tiên, mục quá hạn.
- Đính kèm nhiều ảnh (lưu Blob trong IndexedDB) và nhiều URL.
- Thư viện tài liệu: thêm tên tài liệu và đường dẫn file PDF/PowerPoint; đọc PDF trong website; mở file ở tab mới; gắn một tài liệu vào nhiều ghi chú.
- Xuất/nhập dữ liệu ghi chú JSON và thêm ghi chú mẫu.

## Cách thêm tài liệu bạn tự tải lên GitHub
1. Trong repository, tạo thư mục `documents`.
2. Upload tài liệu vào đó, ví dụ `documents/slide-1.pdf`.
3. Mở NoteFlow → **Thư viện tài liệu** → **Thêm tài liệu**.
4. Điền tên tài liệu và đường dẫn `./documents/slide-1.pdf` rồi lưu.
5. Mở hoặc tạo ghi chú, chọn tài liệu trong phần **Tài liệu trong thư viện**.

Bạn cũng có thể nhập URL HTTPS đầy đủ nếu file được host ở nơi khác. PDF thường hiển thị trong khung đọc; PowerPoint có thể tải xuống hoặc mở bằng trình duyệt tùy định dạng và máy người dùng.

## Triển khai GitHub Pages
1. Upload `index.html` và `README.md` vào thư mục gốc repository.
2. Tải các file bài học lên thư mục `documents/` (nếu dùng đường dẫn tương đối như ví dụ).
3. Vào **Settings → Pages**.
4. Chọn **Deploy from a branch**, branch `main`, thư mục `/ (root)`, rồi Save.

## Đăng nhập demo
- Username: `PK04900`
- Password: `11900314`

**Bảo mật:** thông tin đăng nhập phía client có thể đọc được trong mã nguồn. Chỉ là khóa demo, không bảo vệ dữ liệu nhạy cảm.

## Lưu trữ
Ghi chú, metadata tài liệu và liên kết giữa ghi chú/tài liệu được lưu trong IndexedDB của trình duyệt hiện tại. File bài học được phục vụ từ đường dẫn bạn đưa vào; website không tự tải file lên GitHub. Dữ liệu cục bộ không tự đồng bộ giữa người dùng/thiết bị. Nếu cần database dùng chung, xác thực thật hoặc đồng bộ, cần backend/dịch vụ lưu trữ như Supabase.
