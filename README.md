# IKIGAI Vocabulary 2.0

## Chức năng
- Bản học sinh chạy trên iPhone, Android và máy tính.
- PWA: có thể thêm vào màn hình chính như ứng dụng.
- Đăng nhập đơn giản bằng họ tên; tiến độ lưu trên chính thiết bị.
- Câu làm sai được ưu tiên xuất hiện lại.
- Trang giáo viên nhập Excel, xem trước và xuất `game-data.js`.
- Tạo mã QR của bản học sinh.
- Có sẵn 141 câu thuộc Bài 1–3 từ phiên bản cũ.

## Đưa lên GitHub Pages
1. Tạo repository mới trên GitHub, ví dụ `ikigai-vocabulary`.
2. Giải nén gói này và tải toàn bộ file/thư mục lên nhánh `main`.
3. Vào **Settings → Pages**.
4. Tại **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn nhánh `main`, thư mục `/(root)`, rồi Save.
6. Link thường có dạng: `https://TEN-TAI-KHOAN.github.io/ikigai-vocabulary/`

## Cập nhật câu hỏi
1. Mở `teacher.html` từ đường link GitHub Pages.
2. Import Excel.
3. Bấm **Xuất game-data.js**.
4. Trên GitHub mở thư mục `data`.
5. Chọn **Add file → Upload files**, tải file mới lên và ghi đè `game-data.js`.
6. Commit changes. Website sẽ cập nhật sau khoảng vài phút.

## Mẫu cột Excel
`Bài | Câu hỏi | Đáp án A | Đáp án B | Đáp án C | Đáp án D | Đáp án đúng | Giải thích`

`Đáp án đúng` có thể là A, B, C hoặc D.

## Giới hạn hiện tại
- Thống kê được lưu cục bộ trên từng điện thoại, chưa tập trung về máy giáo viên.
- Tự động ghi dữ liệu trực tiếp lên GitHub cần GitHub OAuth/token hoặc một backend riêng. Bản này không nhúng token vào website để tránh lộ quyền tài khoản.
