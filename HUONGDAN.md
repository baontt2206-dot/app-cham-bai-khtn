# HƯỚNG DẪN SỬ DỤNG WEB APP CHẤM BÀI KHTN 9 (OMR)
*(Hỗ trợ cả Kiểm tra Giữa kỳ & Kiểm tra Cuối kỳ có rọc phách — Chạy trực tiếp trên trình duyệt điện thoại / máy tính)*

---

## 1. ĐƯỜNG LINK TRUY CẬP HỆ THỐNG

- **Ứng dụng chấm bài chính:** https://baontt2206-dot.github.io/app-cham-bai-khtn/
- **Mẫu Phiếu bài làm Giữa kỳ (A4 - 2 mặt):** https://baontt2206-dot.github.io/app-cham-bai-khtn/phieu-bai-lam-khtn9.html
- **Mẫu Phiếu bài làm Cuối kỳ (A4 - 2 mặt):** https://baontt2206-dot.github.io/app-cham-bai-khtn/phieu-bai-lam-cuoiky.html

> **Lưu ý quan trọng trước khi dùng:**
> - Mở bằng trình duyệt **Chrome** (Android / Windows) hoặc **Safari** (iPhone / iPad).
> - **Không dùng chế độ Ẩn danh** khi chấm bài thật, vì dữ liệu (đáp án, danh sách HS, bài đã chấm) được lưu trực tiếp trên trình duyệt máy đang dùng (`localStorage`). Nếu đóng tab Ẩn danh khi chưa xuất Excel, dữ liệu sẽ bị mất.
> - Khi mới mở trang, đợi vài giây để góc trên phải hiện trạng thái màu xanh **`✅ OpenCV Sẵn sàng`** và nút **`▶ Bật Camera Quét Liên Tục`** sáng lên là bắt đầu dùng được.

---

## 2. CẤU TRÚC PHIẾU BÀI LÀM & LƯU Ý IN ẤN

### 2.1. Cấu trúc phiếu A4 (2 mặt, có đường cắt rọc phách tại `y = 58mm`)
- **Mặt 1:**
  - *Phía trên đường cắt rọc phách:* Thông tin thí sinh, lớp, chữ ký CBCT 1 & 2.
  - *Phía dưới đường cắt:* Có **4 ô vuông đen định vị (`7x7mm`) ở 4 góc** dùng cho camera nhận diện và nắn phẳng. Bên trong gồm:
    1. **Số báo danh:** 5 chữ số (`0–9`, có thể tô đủ 5 số hoặc bỏ trống cột đầu và tô 4 số cuối).
    2. **Mã đề:** 2 chữ số (`00–99`, ví dụ `01`).
    3. **Phần I – Trắc nghiệm:** 16 câu (`A, B, C, D`), `0.25đ/câu` = **4.0 điểm**.
    4. **Phần II – Đúng/Sai:** 1 câu gồm 4 ý (`a, b, c, d`), chấm độc lập `0.25đ/ý` = **1.0 điểm**.
    5. **Phần III – Nối câu:** 4 ý (`1, 2, 3, 4`), mỗi ý chọn `A/B/C/D/E`, chấm độc lập `0.25đ/ý` = **1.0 điểm**.
    6. **Khung Giám khảo tô điểm bài làm Mặt sau** (mỗi dòng gồm 5 mốc `0 | 0.25 | 0.5 | 0.75 | 1.0`):
       - **Phần IV (Điền từ):** 1 dòng = **1.0 điểm**.
       - **Phần V (Tự luận):** 4 dòng (Câu 20, 21, 22, 23 — cấu hình trên App chọn tính 3 câu = 3.0 điểm hoặc 4 câu).
- **Mặt 2:** Phần trên đường cắt để trống bảo vệ phách; phần dưới là giấy kẻ dòng để học sinh làm Phần IV (Điền từ) và Phần V (Tự luận).

### 2.2. Lưu ý khi in và photocopy phiếu
1. Mở link mẫu phiếu trên Chrome → nhấn **Ctrl + P**.
2. Chọn khổ giấy **A4**, tỷ lệ (**Scale**) để **100% / Mặc định (Default)** — tuyệt đối không thu nhỏ.
3. **Bỏ tick** mục *"Headers and footers"* để không in chữ thừa sát mép giấy.
4. Khi đi photocopy hàng loạt, kiểm tra 1 tờ mẫu xem **4 ô vuông đen ở 4 góc** có rõ nét và không bị mất góc do căn lề máy photo không.

---

## 3. BƯỚC CHUẨN BỊ CHUNG (TAB 2: ĐÁP ÁN & CẤU HÌNH)

Trước khi chấm (cả Giữa kỳ và Cuối kỳ), vào tab **`2. Đáp án & Cấu hình`**:

1. **Cấu hình chung:**
   - **Số câu Tự luận tính điểm (Mặt sau):** Chọn **3 câu (Câu 20, 21, 22 - chuẩn 3.0đ)** hoặc **4 câu**.
   - **Độ nhạy nhận diện ô tô:** Mặc định **`0.25`**.
     - Nếu học sinh tô bút chì nhạt bị bỏ sót: giảm nhẹ xuống `0.20 – 0.22`.
     - Nếu học sinh gạch xóa nhẹ nhưng máy vẫn nhận nhầm: tăng nhẹ lên `0.28 – 0.32`.
2. **Nhập đáp án theo Mã đề:**
   - Nhập **Mã đề** 2 chữ số (ví dụ `01`).
   - Có thể nhập nhanh chuỗi 16 ký tự trắc nghiệm vào ô **Nhập nhanh** (ví dụ `ABCDABCDABCDABCD`) rồi bấm **`Áp dụng`**.
   - Chọn tiếp đáp án **Phần II (Đ/S)** và **Phần III (Nối câu A–E)**.
   - Bấm **`💾 Lưu đáp án mã đề này`**.
   - Lặp lại tương tự cho các mã đề khác (`02`, `03`...).

---

## 4. QUY TRÌNH CHẤM KIỂM TRA GIỮA KỲ (QUÉT SBD & HIỆN TÊN HS)

### Bước 1: Nạp danh sách học sinh (Tab 3: `3. Danh sách HS`)
1. Vào tab **`3. Danh sách HS`** (có thể bấm **`⬇ Tải file Excel mẫu`** để xem cấu trúc chuẩn).
2. File Excel danh sách của trường cần có các cột: **`SBD`** (dạng `SBD_K9003` hoặc số), **`Họ đệm`** + **`Tên`** (hoặc **`Họ và tên`**), **`Lớp`**, **`Phòng`**.
3. Bấm **`📂 Chọn file Excel danh sách HS`** để nạp vào app.

### Bước 2: Quét chấm bài (Tab 1: `1. Quét Camera`)
1. Ở mục **Chế độ chấm**, chọn: **`📝 Giữa kỳ (Quét SBD 4-5 số trên phiếu & hiện tên HS)`**.
2. Tick chọn **`Tự động chụp khi đứng yên`** (khuyên dùng khi đặt điện thoại lên giá đỡ).
3. Bấm **`▶ Bật Camera Quét Liên Tục`** và cấp quyền Camera cho trình duyệt *(hoặc dùng nút **`🖼️ Quét từ Ảnh chụp`** nếu muốn chấm từ ảnh có sẵn)*.
4. Đặt tờ phiếu vào vùng camera:
   - Khi khung chuyển màu **xanh lá** (bắt đủ 4 ô vuông góc), giữ yên khoảng **0.3 giây**.
   - Máy tự động chụp, chấm điểm và phát tiếng **"Bíp"**:
     - **Bíp cao, ngắn:** Chấm hoàn hảo, đã lưu.
     - **Bíp trầm, dài (thanh trạng thái màu vàng):** Có cảnh báo (ví dụ: quên tô SBD/Mã đề, tô đúp 2 ô, thiếu điểm GK, chưa lưu đáp án mã đề...).
   - **Rút tờ bài ra** rồi mới đặt tờ tiếp theo vào (app tự khóa chống quét đúp khi chưa rút bài).
   - *Lưu ý:* Nếu quét lại một SBD đã chấm trước đó, kết quả mới sẽ tự động ghi đè lên kết quả cũ.

### Bước 3: Kiểm tra, sửa tay & Xuất bảng điểm (Tab 4: `4. Bảng điểm & Excel`)
1. Vào tab **`4. Bảng điểm & Excel`**.
2. Nếu bài nào bị cảnh báo (tô mờ, tô sai SBD, quên tô điểm tự luận...), bấm nút **`✏️`** ở cuối dòng đó để sửa nhanh SBD, Mã đề, điểm Điền từ, Câu 20–23 (nếu đổi Mã đề, app tự tính lại điểm Trắc nghiệm/Đ/S/Nối).
3. Bấm **`📊 Xuất Excel Giữa kỳ`** để tải file kết quả về máy (gồm 2 sheet: `Bang_Diem_Giua_Ky` và `Chi_Tiet_Bai_Lam`).

---

## 5. QUY TRÌNH CHẤM KIỂM TRA CUỐI KỲ (CHẤM KÍN & GHÉP PHÁCH)

Quy trình Cuối kỳ chia làm **2 giai đoạn độc lập** để bảo mật tuyệt đối danh tính thí sinh khi chấm:

### Giai đoạn 1: Giáo viên chấm kín theo Phách (Không hiện tên HS)
*(Phiếu bài làm đã được BGH cắt phần đầu phách và đánh **Mã phách** + **STT bài thi** trên từng túi bài).*

1. Vào tab **`1. Quét Camera`**, ở mục **Chế độ chấm**, chọn:
   **`🔒 Cuối kỳ (Chấm kín: Nhập Mã phách + STT, ẩn tên HS)`**.
2. Ở khung thông tin phách hiện ra ngay bên dưới:
   - Nhập **Mã phách (cả phòng)** của túi bài đang chấm (ví dụ: `9005`).
   - Kiểm tra ô **STT bài đang quét** đặt ở số **`1`**.
   - Giữ tick **`Tự nhảy STT (+1) sau khi quét`**. *(Nếu cần chỉnh lại STT, bấm nút **`−`** / **`+`** hoặc gõ số trực tiếp).*
3. Bật Camera và quét lần lượt từng tờ theo đúng thứ tự STT `1, 2, 3...`. Sau mỗi lần máy kêu bíp lưu bài, STT sẽ tự động tăng lên `+1` cho bài kế tiếp.
4. Sau khi chấm hết túi bài, vào tab **`4. Bảng điểm & Excel`** → bấm **`🔒 Xuất Excel Theo Phách (Cuối kỳ)`** để xuất file `Ket_Qua_Theo_Phach_....xlsx` gửi về Ban Giám Hiệu.

### Giai đoạn 2: Ban Giám Hiệu Ghép Phách tự động (Tab 5: `5. 🔗 Ghép Phách (Cuối kỳ)`)
1. **Bước 1 (Nạp dữ liệu điểm theo Phách):**
   - Bấm **`📂 Nạp file Excel Kết quả theo Phách (.xlsx)`** để nạp file từ tổ chuyên môn gửi lên *(có thể nạp hoặc nếu chấm và ghép trên cùng 1 máy thì bấm **`📥 Hoặc lấy thẳng bài Cuối kỳ đang có trên máy`**)*.
2. **Bước 2 (Nạp Danh sách phòng thi & Quy đổi Mã phách):**
   - Bấm **`📂 Nạp file Danh sách Phòng thi (.xlsx)`** (file cần có các cột: **`STT`** trong phòng, **`SBD`**, **`Họ đệm`** + **`Tên`** hoặc **`Họ và tên`**, **`Lớp`**, **`Phòng`**).
   - Nếu file đã có sẵn cột **`Mã phách`**, hệ thống tự dùng luôn.
   - Nếu file chưa có cột Mã phách: nhập số bắt đầu vào ô **`Phòng 1 bắt đầu từ Mã phách`** (ví dụ `9005`) rồi bấm **`⚡ Tự điền +1 cho các phòng`** (hoặc tự gõ tay Mã phách cho từng phòng).
3. **Bước 3 (Ghép Phách & Xuất Bảng Điểm Chính Thức):**
   - Bấm **`🔗 Tiến hành Ghép Phách`**.
   - Kiểm tra bảng xem trước:
     - `✅ Đã khớp`: Đã ghép thành công điểm vào đúng học sinh.
     - `⚠ Chưa có bài quét`: Học sinh có trong danh sách nhưng chưa có bài quét tương ứng (vắng thi hoặc quét sót).
     - `❌ Không tìm thấy HS tương ứng`: Bài quét bị dư hoặc sai Mã phách/STT so với danh sách.
   - Bấm **`📊 Xuất Bảng Điểm Chính Thức (.xlsx)`** để tải file `Bang_Diem_Cuoi_Ky_KHTN9_....xlsx`.

---

## 6. MẸO VẬN HÀNH & XỬ LÝ SỰ CỐ NHANH

| Tình huống | Nguyên nhân & Cách xử lý |
|---|---|
| **Không bấm được nút `▶ Bật Camera`** | OpenCV chưa tải xong (đợi badge góc trên phải chuyển sang `✅ OpenCV Sẵn sàng`), hoặc nhấn **Ctrl + Shift + R** tải lại trang. |
| **Không mở được Camera trên điện thoại** | Đảm bảo đang truy cập bằng link `https://...` và đã bấm **Cho phép (Allow)** quyền Camera cho trình duyệt. |
| **Máy không bắt được 4 góc phiếu** | Đặt phiếu phẳng trên nền bàn hơi tối/tương phản nhẹ; tránh bóng râm đậm che lên 4 ô vuông đen; đưa camera cao hơn chút để không bị cắt mất góc nào khỏi màn hình. |
| **Nhìn ảnh kết quả thấy vòng tròn chấm bị lệch** | Do in phiếu bị thu nhỏ ("Fit to page") hoặc chụp quá nghiêng. Đặt điện thoại song song với mặt bàn (trên giá đỡ) và kiểm tra lại tỷ lệ in `100%`. |
| **Cảnh báo `Chưa có đáp án mã đề ...`** | Vào Tab 2 kiểm tra lại đã lưu đáp án đúng mã đề 2 chữ số đó chưa, hoặc thí sinh tô nhầm/thiếu mã đề (dùng nút `✏️` ở Tab 4 để sửa lại mã đề cho bài đó). |
| **Sợ mất dữ liệu khi đang chấm dở** | Sau mỗi buổi/túi bài, nên vào **Tab 4** bấm xuất Excel lưu dự phòng ngay về máy. |
