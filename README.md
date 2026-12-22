# Dự án: Hybrid Web App Chấm Bài KHTN 9 (OMR)

## 1. Thông tin triển khai (GitHub Pages)
- Repo: `baontt2206-dot/app-cham-bai-khtn`
- Link Web App (`index.html`): https://baontt2206-dot.github.io/app-cham-bai-khtn/
- Link Phiếu bài làm A4 (`phieu-bai-lam-khtn9.html`): https://baontt2206-dot.github.io/app-cham-bai-khtn/phieu-bai-lam-khtn9.html
- Thư viện: `opencv.js` (đặt cùng thư mục repo) + `SheetJS (xlsx)` chạy độc lập trên trình duyệt, không cần server.

## 2. Cấu trúc Phiếu bài làm (Khổ A4 - 2 mặt - Có rọc phách)
- Đường cắt rọc phách tại `y = 58mm`.
- Mặt 1:
  + Trên đường cắt (`y = 8..55mm`): Thông tin thí sinh, lớp, chữ ký CBCT 1 & 2.
  + Dưới đường cắt (`y = 66..282mm`): 4 dấu định vị vuông đen `7x7mm` ở tâm `(15,66)`, `(195,66)`, `(15,282)`, `(195,282)` (tương ứng khung chuẩn OpenCV `1000 x 1200 px`).
  + Các vùng tô OMR:
    1. Số báo danh: 5 chữ số (`0-9`).
    2. Mã đề: 2 chữ số (`0-9`).
    3. Phần I - Trắc nghiệm: 16 câu (A, B, C, D) - 0.25đ/câu = 4.0đ.
    4. Phần II - Đúng/Sai: 1 câu gồm 4 ý (a,b,c,d), chấm độc lập 0.25đ/ý = 1.0đ.
    5. Phần III - Nối câu: 4 ý (1,2,3,4), mỗi ý chọn A/B/C/D/E, độc lập 0.25đ/ý = 1.0đ.
    6. Khung Giám khảo tô điểm bài làm Mặt sau (mỗi dòng 5 mốc `0 | 0.25 | 0.5 | 0.75 | 1.0`):
       - Phần IV Điền từ (1 dòng = 1.0đ).
       - Phần V Tự luận: 4 dòng (Câu 20, 21, 22, 23 - cấu hình App chọn tính 3 hoặc 4 câu = 3.0đ).
- Mặt 2: Vùng trên đường cắt để trống bảo vệ phách; bên dưới là giấy kẻ dòng làm Phần IV (Điền từ) & Phần V (Tự luận).

## 3. Tính năng hiện có của Web App (`index.html`)
- Quét tự động liên tục cho điện thoại đặt trên giá đỡ (bắt 4 góc, kiểm tra đứng yên 0.3s, tiếng bíp báo, khóa chống quét đúp).
- Nhập danh sách HS từ Excel (`.xlsx`) để tự điền Họ tên, Lớp theo SBD.
- Nhập/lưu đáp án theo Mã đề, sửa tay kết quả nếu cần, xuất Excel 2 sheet (`Bang_Diem_KHTN9` và `Chi_Tiet_Bai_Lam`).

## 4. Các việc đang làm & Kế hoạch tiếp theo
1. Hoàn tất kiểm thử thực tế trên điện thoại (kiểm tra file `opencv.js`, đổi tên file `phieu-bai-lam-khtn9 (2).html` -> `phieu-bai-lam-khtn9.html`, test với giấy photo và ánh sáng thực tế).
2. Nâng cấp thêm Chế độ Kiểm tra Cuối kỳ (chấm kín theo STT bài thi + Mật mã phách do BGH đánh) và tính năng Ghép Phách tự động trên Web App từ 2 file Excel (`Ket_Qua_Theo_Phach.xlsx` + `Bang_Khoa_Phach.xlsx`).
