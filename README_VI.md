# HSK 3 Speaking Test — PWA (bản khởi tạo)

## Đã có trong bản này
- PWA cài được trên Android và iPhone qua trình duyệt HTTPS.
- Mã lớp cố định TM07; học sinh nhập họ tên.
- Ghi riêng 11 câu trả lời; gom vào một ZIP tải về thiết bị.
- Phần 2 dùng đúng ảnh 5 tranh được nhúng trong mã nguồn HTML trước đó.
- Câu hỏi Phần 3 giữ nguyên nội dung từ mã nguồn cũ:
  1. 你常用手机做什么？
  2. 请讲一讲你最难忘的一次旅游。
- Thời lượng: Phần 1 trả lời 10 giây/câu; Phần 2 chuẩn bị 10 giây + nói 60 giây; Phần 3 chuẩn bị 15 giây + nói 60 giây.

## Chưa thể tổ chức thi thật cho đến khi hoàn tất
Phần 1 cần 8 mốc thời gian chính xác (giây bắt đầu/kết thúc) từ audio gốc. Mã nguồn cũ có các mốc chưa xác minh nên bản PWA này cố ý để trống và khóa nút bắt đầu thi, không tự ý dùng mốc đoán.

Mở `index.html`, tìm `part1Segments` trong `CONFIG`, thay bằng tám cặp `[start,end]`, ví dụ `[110,118]` chỉ khi đã được xác nhận nghe đúng. Audio đang tham chiếu file Drive ID đã có trong mã nguồn cũ; file phải được chia sẻ quyền “Bất kỳ ai có đường liên kết — Người xem”.

## Đưa lên GitHub Pages
1. Giải nén ZIP.
2. Đưa toàn bộ file trong thư mục này lên repository `maihuyentrang224/hsk3-speaking-test`, nhánh `main`, thư mục gốc.
3. GitHub → Settings → Pages → Deploy from a branch → `main` / `/(root)` → Save.
4. Chờ GitHub Pages xuất bản. Mở link bằng Chrome trên Android hoặc Safari trên iPhone.
5. Android: menu Chrome → Add to Home screen / Install app. iPhone: Safari → Share → Add to Home Screen.

## Lưu ý
- PWA cần HTTPS để xin quyền micro; GitHub Pages cung cấp HTTPS.
- Ghi âm lưu tạm trong bộ nhớ trang cho đến khi tạo ZIP; không tự gửi lên máy chủ.
- Không đóng hoặc tải lại trang trước khi tải ZIP, nếu không các bản ghi trong bộ nhớ có thể mất.
- Kiểm tra thực tế trên một máy Android và một iPhone trước khi dùng thi chính thức; khả năng ghi âm/tải tệp phụ thuộc phiên bản hệ điều hành và trình duyệt.
