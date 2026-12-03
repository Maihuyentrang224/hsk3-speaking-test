# HSK 3 Speaking Test — PWA (bản khởi tạo)

## Đã có trong bản này
- PWA cài được trên Android và iPhone qua trình duyệt HTTPS.
- Mã lớp cố định TM07; học sinh nhập họ tên.
- Ghi riêng 11 câu trả lời; gom vào một ZIP tải về thiết bị.
- Phần 1 phát audio cục bộ `exam-audio.mp3`, đếm ngược chuẩn bị 3 giây trước mỗi câu, dùng 8 mốc thời gian cũ và ghi âm 10 giây/câu.
- Phần 2 dùng đúng ảnh 5 tranh được nhúng trong mã nguồn HTML trước đó.
- Câu hỏi Phần 3 giữ nguyên nội dung từ mã nguồn cũ:
  1. 你常用手机做什么？
  2. 请讲一讲你最难忘的一次旅游。
- Thời lượng: Phần 1 trả lời 10 giây/câu; Phần 2 chuẩn bị 10 giây + nói 60 giây; Phần 3 chuẩn bị 15 giây + nói 60 giây.

## Mốc audio Phần 1
Ứng dụng dùng lại 8 mốc trong mã nguồn trước đó: `[110,118]`, `[129,136]`, `[147,154]`, `[165,173]`, `[184,192]`, `[201,208]`, `[219,227]`, `[237,245]` (đơn vị giây). Mốc này được giữ theo cấu hình cũ, chưa phải kết quả xác minh độc lập bằng nghe đối chiếu.

## Đưa lên GitHub Pages
1. Giải nén ZIP.
2. Đưa toàn bộ file trong thư mục này lên repository (bao gồm cả `exam-audio.mp3`) `maihuyentrang224/hsk3-speaking-test`, nhánh `main`, thư mục gốc.
3. GitHub → Settings → Pages → Deploy from a branch → `main` / `/(root)` → Save.
4. Chờ GitHub Pages xuất bản. Mở link bằng Chrome trên Android hoặc Safari trên iPhone.
5. Android: menu Chrome → Add to Home screen / Install app. iPhone: Safari → Share → Add to Home Screen.

## Lưu ý
- PWA cần HTTPS để xin quyền micro; GitHub Pages cung cấp HTTPS.
- Ghi âm lưu tạm trong bộ nhớ trang cho đến khi tạo ZIP; không tự gửi lên máy chủ.
- Không đóng hoặc tải lại trang trước khi tải ZIP, nếu không các bản ghi trong bộ nhớ có thể mất.
- Kiểm tra thực tế trên một máy Android và một iPhone trước khi dùng thi chính thức; khả năng ghi âm/tải tệp phụ thuộc phiên bản hệ điều hành và trình duyệt.
