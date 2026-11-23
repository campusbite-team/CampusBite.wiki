# 12 - Usability Testing & Design Iteration

## 1. Mục tiêu & Thiết lập kiểm thử (Testing Setup)

Hoạt động Usability Testing nhằm kiểm chứng trực tiếp khả năng sử dụng của bản **CampusBite Interactive Prototype** trước khi bước sang lập trình ở Assignment 3:

* **Đối tượng tham gia:** Tối thiểu **3 người dùng ngoài nhóm `L01_Bo4SiuuuDang`** (sinh viên đang học tập/sinh sống quanh ĐHQG-HCM hoặc người đóng vai chủ quán ăn). Dữ liệu được ẩn danh hoàn toàn dưới mã **`P1`, `P2`, `P3`** (không ghi tên thật hay thông tin nhạy cảm công khai).
* **Môi trường & Thiết bị:** **Figma Interactive Prototype** — trang **`02 · Interactive Prototype`**, khung màn hình **`390×844`** (chạy trên điện thoại bằng Figma Mobile App/trình duyệt di động hoặc màn hình trình chiếu Prototype trên máy tính).
* **Phương pháp thu thập:** Người tham gia **tự thao tác trực tiếp**, nghĩ thành tiếng (*Think-aloud*), người điều phối **không nhắc bài** khi chưa được hỏi, đồng thời ghi chép thời gian hoàn thành, điểm khựng/bấm nhầm, trích dẫn nguyên văn và phản hồi sau khi hoàn tất các tác vụ.

---

## 2. Hướng dẫn chia sẻ Prototype & Kịch bản kiểm thử (Test Script)

### 2.1. Link Prototype gửi cho người test
* Gửi **1 link duy nhất** tới chế độ **Present (Prototype)** của trang **`02 · Interactive Prototype`** (thiết lập quyền **`Anyone with the link can view`**):
  * Link file trang Prototype: [CampusBite · 02 Interactive Prototype](https://www.figma.com/design/2Y21l0UMCQif6ZENJBYrqA/Untitled?node-id=104-6597) *(khi gửi người dùng test, mở nút `Present ▶` tại trang `02 · Interactive Prototype` → bấm `Share prototype` → chọn `Copy link`)*.
* Trang này gom sẵn **4 Flow Starting Points** ở thanh bên trái (`Sidebar`) để người điều phối hoặc người test chuyển nhanh từng kịch bản mà không bị lạc sang bản nháp thiết kế gốc.

### 2.2. Kịch bản 3 Tác vụ chính (+ 1 Tác vụ tùy chọn)

| Tác vụ | Flow cần chọn ở Sidebar | Bối cảnh & Yêu cầu giao cho người dùng | Tiêu chí quan sát đạt (Pass Criteria) |
| :--- | :--- | :--- | :--- |
| **Task 1 · Đặt món COD** | `FLOW 1 · Đặt món COD` (`S01`) | *"Hãy chọn điểm nhận hàng **`Cổng B2 · KTX khu B`**, tìm quán **`Bún bò O Xuân`**, đặt **2 tô bún bò** kèm ghi chú **`Không hành, thêm cay`**, chọn thanh toán tiền mặt (COD) và theo dõi đơn hàng cho tới khi nhận xong món."* | Chọn đúng điểm hẹn, kiểm tra được tổng tiền `109.000đ`, đặt đơn mượt mà và hiểu các mốc tiến độ `S08 → S09 → S10 → S11 → S12`. |
| **Task 2 · Thanh toán QR** | `FLOW 2 · Thanh toán QR` (`S06Q`) | *"Hãy đặt đơn chọn **Chuyển khoản QR**, chờ quán xác nhận mở khóa mã QR rồi kiểm tra mã **`CB8842`** (`109.000đ`) và xác nhận bạn đã chuyển khoản."* | Hiểu lý do QR chỉ mở khóa sau khi quán xác nhận còn món (`S08 [QR] → S09Q → S07`), hoàn tất tới màn `S09P` mà không bị lúng túng. |
| **Task 3 · Quán ăn xử lý đơn** | `FLOW 3 · Quán ăn (Merchant)` (`H01`) | *"Hãy đóng vai **chủ quán Bún bò O Xuân** vào giờ trưa: mở đơn **`#8842`**, chọn thời gian chuẩn bị **`20 phút`**, cập nhật các bước tới khi giao xong cho khách; sau đó vào tab **Thực đơn** gạt tắt một món vừa hết hàng (và xem thử thẻ QR `#8843`)."* | Dễ dàng tìm thấy thẻ ghi chú màu vàng, bấm duyệt + chuyển trạng thái 1 chạm trơn tru (`H03 → H05 → H06 → H07 → H14`), tìm được công tắc ở `H08` và màn đối soát `H11`. |
| **Task 4 · Edge Cases *(Tùy chọn, ~30 giây)*** | `FLOW 4 · Edge Cases & Xử lý lỗi` (`S17`) | *"Hãy bấm qua nhanh 5 tình huống lỗi (giỏ hàng trống, không có kết quả, mất mạng, món vừa hết, quán từ chối đơn) và cho biết thông báo nào dễ hiểu / khó hiểu."* | Nhận diện được ngay nguyên nhân lỗi và nút hành động tiếp theo trên cả 5 màn `S17 → S18 → S21 → S22 → S13`. |

### 2.3. Câu hỏi phỏng vấn nhanh sau khi test (Post-Test Debrief)
1. Có bước nào bạn phải dừng lại suy nghĩ hơn 5 giây hoặc bấm nhầm vào chỗ không phải nút bấm không?
2. Bạn có hiểu tại sao khi chọn **Chuyển khoản QR** lại phải chờ quán xác nhận đơn xong mới hiện mã QR `CB8842` không?
3. Nếu đứng ở **Cổng B2 · KTX khu B** buổi trưa, các mốc trạng thái kèm thời gian dự kiến (`15 / 20 / 30 phút`) có đủ để bạn canh giờ xuống lấy đồ không?

---

## 3. Tổng hợp kết quả kiểm thử (`P1–P3`)

> **[!] Trạng thái:** *Khung mẫu đang chờ dữ liệu kiểm thử thực tế từ nhóm. **Tuyệt đối không tự điền hoặc bịa đặt số liệu, câu nói hay bằng chứng khi chưa test thật với `≥ 3` người ngoài nhóm.***

| Mã người dùng | Bối cảnh / Vai trò thử nghiệm | Task 1 (COD) | Task 2 (QR) | Task 3 (Quán ăn) | Điểm nghẽn thực tế & Trích dẫn nguyên văn *(Ghi chép thật)* |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **`P1`** | *[VD: SV năm 3 ở KTX khu B — Điền thực tế]* | *[Đạt / Khựng / Thời gian]* | *[Đạt / Khựng / Thời gian]* | *[Đạt / Khựng / Thời gian]* | *"[Chờ điền ghi nhận & câu nói thật của P1]"* |
| **`P2`** | *[VD: SV năm 2 ở nhà trọ Làng ĐH — Điền thực tế]* | *[Đạt / Khựng / Thời gian]* | *[Đạt / Khựng / Thời gian]* | *[Đạt / Khựng / Thời gian]* | *"[Chờ điền ghi nhận & câu nói thật của P2]"* |
| **`P3`** | *[VD: Người ngoài nhóm thử vai chủ quán/SV — Điền thực tế]* | *[Đạt / Khựng / Thời gian]* | *[Đạt / Khựng / Thời gian]* | *[Đạt / Khựng / Thời gian]* | *"[Chờ điền ghi nhận & câu nói thật của P3]"* |

### Tóm tắt các phát hiện chính (Findings Summary)
* **Điểm làm tốt (What worked well):** *[Chờ điền từ quan sát thật trên P1–P3]*
* **Vấn đề ưu tiên sửa (Top usability issues):** *[Chờ điền cụ thể thao tác khiến P1–P3 chững lại, bấm nhầm hoặc hiểu sai]*

---

## 4. Bằng chứng kiểm thử (Authentic Testing Evidence)

* *[Chờ gắn ảnh chụp màn hình buổi kiểm thử / ảnh thao tác Prototype (đã che mặt hoặc ẩn danh tên thật nếu cần), ghi chú quan sát thời gian thực, hoặc link form/sheet tổng hợp phản hồi từ `P1–P3`.]*

---

## 5. Nhật ký Cải tiến Thiết kế (`Before → After`)

Dựa trên phản hồi thực tế từ `P1–P3`, nhóm thực hiện ít nhất **01–02 cải tiến giao diện trực tiếp trên Figma** và đồng bộ lên **Behance Slide 08 (`08 · Slide 08 — Kiểm thử người dùng & Cải tiến`)**:

| Mã cải tiến | Vấn đề phát hiện từ `P1–P3` | Màn hình liên quan | Before (Trước khi sửa) | After (Sau khi sửa trên Figma) |
| :---: | :--- | :---: | :--- | :--- |
| **`IT-01`** | *[Chờ điền vấn đề thật từ Usability Testing]* | *[VD: S09Q / S07 / H03]* | *[Mô tả + ảnh chụp Before]* | *[Mô tả thay đổi UI cụ thể + ảnh chụp After]* |
| **`IT-02`** *(nếu có)* | *[Chờ điền nếu phát sinh thêm vấn đề thứ 2]* | *[...] * | *[...] * | *[...] * |
