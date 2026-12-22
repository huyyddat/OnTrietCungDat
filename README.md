# Website trắc nghiệm Triết học

Website tĩnh, chạy trực tiếp bằng VS Code Live Server hoặc triển khai trên GitHub Pages. Không cần Python, Node.js hay cơ sở dữ liệu.

## Chạy bằng VS Code
1. Giải nén project và mở thư mục này bằng VS Code.
2. Cài extension **Live Server**.
3. Mở `index.html`, chọn **Go Live**.

## Đưa lên GitHub Pages
1. Tạo repository GitHub và tải toàn bộ nội dung thư mục này lên nhánh `main`.
2. Mở **Settings → Pages**.
3. Chọn **Deploy from a branch**, branch `main`, folder `/ (root)`, rồi Save.

## Chức năng
- Ngân hàng câu hỏi được trích xuất theo thứ tự xuất hiện trong PDF.
- Mỗi lượt chọn ngẫu nhiên 50 câu; sau khi chọn, câu hỏi được hiển thị theo thứ tự gốc.
- Đáp án luôn giữ thứ tự A, B, C, D; không xáo trộn lựa chọn.
- Hỗ trợ câu một đáp án và nhiều đáp án.
- Nộp bài để xem số câu đúng trên 50 và đối chiếu đáp án.

## Lưu ý về số lượng
Bản PDF hiện được trích xuất thành **581 mục câu hỏi** (không loại bỏ các mục trùng lặp). Con số này cao hơn 578 mục đã ước tính trước đó; website giữ toàn bộ mục nhận diện được từ PDF.
# OnTrietCungDat
