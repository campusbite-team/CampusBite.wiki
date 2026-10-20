# 05 - Evidence Evaluation & Product Decisions

## 1. Purpose
Trang này trình bày cách nhóm CampusBite đánh giá các bằng chứng thu thập được từ giai đoạn nghiên cứu người dùng (Trang 03) và phân tích giải pháp thay thế (Trang 04), từ đó chuyển hóa thành các quyết định sản phẩm cụ thể cho giai đoạn thiết kế MVP.

Mục tiêu của quá trình đánh giá này không phải là cố gắng bảo vệ mọi ý tưởng ban đầu, mà là trả lời một cách trung thực dựa trên dữ liệu:
* Giả định nào đã có đủ tín hiệu ủng hộ để **Giữ lại (Keep)**?
* Giả định nào đúng một phần nhưng cần **Điều chỉnh cách tiếp cận (Revise)** để giải quyết triệt để nỗi đau của người dùng?
* Tính năng hoặc hướng đi nào cần **Loại bỏ khỏi MVP (Reject)** vì không mang lại giá trị tương xứng với nỗ lực?
* Vấn đề nào còn thiếu bằng chứng sơ cấp và cần **Tiếp tục kiểm chứng (Investigate Further)**?

---

## 2. Evidence Sources & Evaluation Principles

Nhóm thiết lập nguyên tắc phân biệt rạch ròi giữa 3 khái niệm trong suốt quá trình ra quyết định:
* **Evidence (Bằng chứng):** Dữ liệu thực tế thu được từ khảo sát sinh viên mục tiêu ($n = 12$) và quan sát thực địa không can thiệp tại các quán ăn bình dân quanh khu vực KTX.
* **Assumption (Giả định):** Những nhận định nhóm tin là có lý nhưng chưa có dữ liệu xác thực trực tiếp (ví dụ: cam kết trả phí của chủ quán).
* **Product Decision (Quyết định sản phẩm):** Hành động cụ thể đối với phạm vi tính năng và mô hình vận hành của MVP dựa trên bằng chứng và giới hạn nguồn lực.

| Nguồn bằng chứng | Trạng thái dữ liệu | Khả năng hỗ trợ kết luận | Giới hạn & Rủi ro thiên lệch (Limitations & Bias) |
| :--- | :--- | :--- | :--- |
| **Khảo sát sinh viên mục tiêu ($n = 12$)** | Đã hoàn thành & phân tích | Xác định kênh đặt hàng hiện tại, các điểm nghẽn lớn nhất khi chờ nhận đồ và mức độ ưu tiên tính năng. | Quy mô mẫu nhỏ ($n = 12$); dữ liệu tự báo cáo (self-reported) phản ánh nhận thức và ý định hơn là hành vi thực tế dài hạn. |
| **Quan sát bối cảnh & Rà soát kênh Zalo/FB của quán ăn** | Đã ghi nhận quan sát ban đầu | Nhận diện cách quán đăng thực đơn, gom đơn giao theo đợt ra cổng KTX và sự bận rộn tại quầy giờ trưa. | Quan sát từ bên ngoài; chưa có dữ liệu phỏng vấn sâu (in-depth interview) trực tiếp với chủ quán về tài chính và thao tác phần mềm. |
| **Phân tích 5 giải pháp thay thế** | Đã hoàn thành | Chỉ ra khoảng trống giữa nhóm siêu ứng dụng (chi phí cao) và nhóm công cụ chat thủ công (mù thông tin trạng thái). | Chưa có số liệu đo lường trực tiếp về chênh lệch thời gian thao tác trên thực tế. |

---

## 3. Evaluation of Critical Assumptions & Emerging Hypotheses

### 3.1. Assumption A3 - Adoption of a Dedicated Application (Trọng tâm số 1)
* **Giả định ban đầu:** Sinh viên và quán ăn sẵn sàng cài đặt và sử dụng CampusBite thay thế (hoặc dùng song song) với Facebook và Zalo.
* **Bằng chứng thu thập được (Evidence):**
  * Khảo sát sinh viên cho thấy hành vi đặt món đang phân tán mạnh: 50,0% (6/12) dùng Facebook, 41,7% (5/12) dùng GrabFood/ShopeeFood, 25,0% (3/12) nhắn tin trực tiếp và 16,7% (2/12) dùng Zalo.
  * Những lý do lớn nhất thúc đẩy sinh viên chuyển sang dùng ứng dụng mới là: **Dễ theo dõi đơn hàng (75,0% - 9/12)**, **Biết rõ trạng thái đơn hàng (66,7% - 8/12)**, tiếp theo là **Đặt món nhanh hơn (41,7%)**, **Thực đơn/giá rõ ràng (41,7%)** và **Xem lại lịch sử đặt hàng (41,7%)**.
  * Ngược lại, ở phía quán ăn, nhóm mới chỉ có quan sát bề mặt về sự quá tải tin nhắn giờ cao điểm, chưa có xác nhận trực tiếp từ chủ quán về việc họ sẵn sàng mở ứng dụng mới để xử lý đơn.
* **Đánh giá (Evaluation):** Nhu cầu từ phía sinh viên đối với một công cụ đặt món có theo dõi trạng thái là rất rõ ràng. Tuy nhiên, vì thói quen dùng Zalo/Facebook đã bám rễ sâu và phía chủ quán chưa được kiểm chứng trực tiếp, nhóm không thể giả định người dùng sẽ lập tức từ bỏ hoàn toàn các kênh cũ nếu quy trình trên CampusBite phức tạp.
* **Quyết định: `REVISE` (Điều chỉnh cách tiếp cận)**
* **Những gì thay đổi trong sản phẩm (What Changed):**
  1. Không định vị CampusBite là một siêu ứng dụng nhiều tính năng phụ; thu hẹp trọng tâm vào **luồng đặt món nhanh – xác nhận 1 chạm – cập nhật trạng thái minh bạch**.
  2. Bổ sung tính năng **Lưu lịch sử đơn hàng & Đặt lại nhanh (Re-order)** vào MVP (do 41,7% sinh viên yêu cầu) để phục vụ thói quen ăn cơm lặp lại hàng ngày tại một số quán quen.
  3. Giữ lại tính năng **Deep-link gọi điện trực tiếp** như một cầu nối dự phòng quen thuộc giữa sinh viên và quán.

---

### 3.2. Assumption A2 - Student Acceptance of Fixed Pickup Points without Live GPS
* **Giả định ban đầu:** Sinh viên chấp nhận nhận đồ ăn tại điểm hẹn cố định và chỉ cần xem 3 trạng thái đơn cơ bản (`Preparing → Delivering → Completed`) mà không cần bản đồ GPS theo dõi tài xế theo thời gian thực.
* **Bằng chứng thu thập được (Evidence):**
  * Khi hỏi về phương án ứng dụng không có bản đồ GPS và chỉ có 3 trạng thái cơ bản, có **58,4% (7/12)** sinh viên phản hồi tích cực (2 chắc chắn dùng, 5 có thể dùng), nhưng có tới **41,6% (5/12)** còn phân vân hoặc từ chối (3 chưa chắc chắn, 1 có lẽ không, 1 chắc chắn không).
  * Đối chiếu với câu hỏi về khó khăn hiện tại: **75,0% (9/12)** sinh viên chọn **"Không biết chính xác khi nào đồ ăn đến"** là nỗi đau lớn nhất, và **66,7% (8/12)** chọn **"Không biết trạng thái đơn hàng"**.
* **Đánh giá (Evaluation):** Bằng chứng chỉ ra một mâu thuẫn rất giá trị: Sinh viên sẵn sàng nhận đồ ở cổng/sảnh KTX cố định và không bắt buộc phải nhìn thấy chiếc xe di chuyển trên bản đồ từng giây, **NHƯNG** nếu chỉ cung cấp 3 trạng thái chữ đơn điệu thì hoàn toàn không giải quyết được nỗi sợ lớn nhất của 75% sinh viên là *"không biết chính xác mấy giờ đồ ăn tới cổng để từ trên phòng đi xuống"*.
* **Quyết định: `REVISE` (Giữ điểm nhận cố định, nhưng nâng cấp cơ chế trạng thái & thời gian)**
* **Những gì thay đổi trong sản phẩm (What Changed):**
  1. **Giữ quyết định không làm bản đồ Live GPS** để đảm bảo tính khả thi kỹ thuật trong môn học, và **giữ mô hình chọn Điểm nhận cố định (Fixed Pickup Points)** phù hợp với nội quy KTX.
  2. **Thay đổi luồng trạng thái đơn hàng:** Nâng cấp từ 3 trạng thái mơ hồ lên **5 mốc trạng thái tường minh gắn với hành động của sinh viên**: `Pending (Chờ quán xác nhận)` $\rightarrow$ `Preparing (Quán đang chuẩn bị)` $\rightarrow$ `Delivering (Đang giao ra điểm hẹn)` $\rightarrow$ `Arrived at Pickup Point (Đã tới điểm hẹn - Sinh viên xuống nhận)` $\rightarrow$ `Completed (Hoàn tất)`.
  3. **Bắt buộc bổ sung Khung giờ giao dự kiến (Estimated Delivery Time / ETA Window):** Khi quán xác nhận đơn hoặc chọn đợt giao, hệ thống phải hiển thị khung giờ dự kiến có mặt tại cổng KTX (ví dụ: *Dự kiến giao tới Cổng B2 lúc 11:45 – 11:55*) kèm thông báo đẩy (Push Notification) ngay khi đơn chuyển sang trạng thái `Delivering` và `Arrived`.

---

### 3.3. Assumption A1 - Shop Willingness to Pay 1,000 VND per Completed Order
* **Giả định ban đầu:** Các quán ăn quanh Làng Đại học sẵn sàng trả mức phí 1.000 VNĐ cho mỗi đơn hàng hoàn tất qua CampusBite.
* **Bằng chứng thu thập được (Evidence):**
  * Phân tích thị trường cho thấy mức phí 1.000 VNĐ/đơn (~3% – 4% giá trị hộp cơm 25.000 – 30.000 VNĐ) thấp hơn rất nhiều so với mức chiết khấu 20% – 30% của GrabFood/ShopeeFood.
  * Tuy nhiên, nhóm **chưa có dữ liệu phỏng vấn trực tiếp từ các chủ quán** để xác nhận mức độ chấp nhận thực tế. Bên cạnh đó, từ khảo sát sinh viên, chỉ có **33,3% (4/12)** xem "Giá không cao hơn mua trực tiếp" là lý do chính để dùng app, cho thấy quán không thể dễ dàng đẩy phần phí tăng thêm sang cho sinh viên.
* **Đánh giá (Evaluation):** Do thiếu bằng chứng sơ cấp từ phía người trả tiền (chủ quán), mọi kết luận rằng quán đồng ý hay từ chối mức phí 1.000 VNĐ/đơn ở thời điểm này đều là suy diễn chủ quan.
* **Quyết định: `INVESTIGATE FURTHER` (Tiếp tục kiểm chứng & Tạm hoãn thu phí tự động trong MVP)**
* **Những gì thay đổi trong sản phẩm (What Changed):**
  1. Trong Business Canvas, mức phí 1.000 VNĐ/đơn được gắn nhãn rõ ràng là **Giả định doanh thu chưa kiểm chứng (Unvalidated Revenue Assumption)**.
  2. Trong phạm vi kỹ thuật của MVP, nhóm **không xây dựng cổng thu phí tự động hay ví nạp tiền bắt buộc đối với chủ quán** (tránh tạo rào cản gia nhập ngay từ đầu và tránh lãng phí công sức lập trình). Thay vào đó, hệ thống chỉ ghi nhận số lượng đơn hoàn tất (`Completed Orders Counter`) để làm cơ sở dữ liệu phục vụ các buổi phỏng vấn và thử nghiệm với chủ quán ở giai đoạn tiếp theo.

---

### 3.4. Supporting Hypotheses on Feature Value (Kiểm chứng giá trị các tính năng thành phần)
Bên cạnh 3 giả định lớn, dữ liệu khảo sát cung cấp bằng chứng trực tiếp để nhóm quyết định số phận của các nhóm tính năng cụ thể:

* **H4 - Hiển thị và cập nhật trạng thái đơn hàng rõ ràng (`KEEP`):**
  * *Evidence:* 8/12 (66,7%) sinh viên gặp khó khăn vì không biết trạng thái đơn; 9/12 (75,0%) chọn dễ theo dõi đơn là lý do số 1 để dùng ứng dụng.
  * *Decision:* **Keep** — Đặt luồng theo dõi và thông báo trạng thái đơn làm trục xương sống (Core Value Path) của MVP.
* **H5 - Hệ thống Đánh giá, Bình luận & Xếp hạng quán ăn (`REJECT` cho MVP):**
  * *Evidence:* Trong khảo sát sinh viên, tính năng *"Có đánh giá (review) từ người dùng khác"* xếp vị trí thấp nhất, chỉ có **1/12 (8,3%)** người tham gia lựa chọn. Sinh viên Làng Đại học thường đã biết tiếng các quán cơm quen quanh KTX hoặc nghe truyền miệng từ bạn cùng phòng.
  * *Decision:* **Reject** — Loại bỏ hoàn toàn tính năng viết bài đánh giá, chấm sao (Rating/Review) và bình luận khỏi MVP để tập trung 100% nguồn lực vào luồng đặt món và theo dõi đơn.
* **H6 - Quy trình xử lý đơn tối giản cho Cửa hàng (`INVESTIGATE FURTHER`):**
  * *Evidence:* Quan sát thực địa cho thấy chủ quán rất bận tay vào khung giờ 11h00 – 13h00, nhưng chưa có thử nghiệm tương tác trực tiếp trên giao diện với chủ quán.
  * *Decision:* **Investigate Further** — Thiết kế màn hình quản lý đơn của quán theo hướng tối giản tối đa (chỉ dùng các nút bấm chuyển trạng thái kích thước lớn, không bắt nhập liệu bàn phím) và đưa vào kế hoạch kiểm thử khả năng sử dụng (Usability Testing) ở Assignment 2.

---

## 4. Summary of Product Decisions Log

Bảng tổng hợp dưới đây kết nối trực tiếp từ Giả định $\rightarrow$ Bằng chứng $\rightarrow$ Quyết định ($\text{Keep / Revise / Reject / Investigate Further}$) $\rightarrow$ Tác động cụ thể lên phạm vi sản phẩm:

| Mã | Giả định / Tính năng được đánh giá | Bằng chứng thực tế (Evidence) | Quyết định | Thay đổi cụ thể đối với Sản phẩm & MVP |
| :--- | :--- | :--- | :---: | :--- |
| **D1** | **Hiển thị & Theo dõi trạng thái đơn hàng** | 75% (9/12) muốn theo dõi đơn thuận tiện; 66,7% (8/12) gặp khó vì không biết trạng thái đơn hiện tại. | **KEEP** | Giữ làm giá trị cốt lõi số 1 của MVP. Xây dựng luồng đồng bộ trạng thái thời gian thực giữa Quán và Sinh viên kèm Push Notification. |
| **D2** | **Nhận hàng tại điểm cố định & Không dùng bản đồ Live GPS (A2)** | 58,4% (7/12) chấp nhận không có GPS map, nhưng 41,6% còn phân vân vì 75% sợ nhất việc *"không biết chính xác khi nào đồ ăn đến"*. | **REVISE** | Giữ điểm nhận cố định và không làm bản đồ GPS, nhưng **nâng cấp lên 5 mốc trạng thái** (thêm mốc *Đã tới điểm hẹn*) và **bắt buộc hiển thị Khung giờ giao dự kiến (ETA)**. |
| **D3** | **Chuyển đổi sang sử dụng ứng dụng chuyên biệt (A3)** | Sinh viên dùng song song FB (50%), Grab/ShopeeFood (41,7%), Chat/Zalo (25%–16,7%). 41,7% muốn đặt món nhanh, xem menu rõ và có lịch sử đơn. | **REVISE** | Không ép người dùng bỏ công cụ cũ bằng tính năng rườm rà; bổ sung **Lịch sử đơn hàng (Order History)** để đặt lại nhanh và **Deep-link gọi điện** dự phòng. |
| **D4** | **Hệ thống Đánh giá & Bình luận quán ăn (Reviews & Ratings)** | Chỉ có **8,3% (1/12)** sinh viên khảo sát quan tâm đến đánh giá từ người dùng khác khi quyết định dùng ứng dụng. | **REJECT** | **Cắt bỏ hoàn toàn** tính năng chấm sao, viết review và lọc quán theo đánh giá ra khỏi phạm vi MVP để giảm độ phức tạp không cần thiết. |
| **D5** | **Mô hình thu phí quán ăn 1.000 VNĐ/đơn hoàn tất (A1)** | Chưa có dữ liệu phỏng vấn sâu với chủ quán; chỉ có 33,3% sinh viên đặt nặng yếu tố giá rẻ hơn. | **INVESTIGATE FURTHER** | Giữ ở mức giả định kinh doanh. **Không code tính năng thu phí/khấu trừ tiền của quán trong MVP**; chỉ đếm số đơn hoàn tất để làm cơ sở phỏng vấn chủ quán sau. |
| **D6** | **Luồng nhận và duyệt đơn 1 chạm phía Cửa hàng** | Quan sát thấy quán rất bận giờ cao điểm (11h–13h) và hay gom đơn giao theo đợt, nhưng chưa test giao diện trực tiếp với chủ quán. | **INVESTIGATE FURTHER** | Thiết kế giao diện phía Quán ưu tiên thao tác 1 chạm (Single-tap) và tiến hành kiểm thử trực tiếp với chủ quán khi có Prototype ở giai đoạn thiết kế. |

---

## 5. End-to-End Traceability Preview (Chuỗi truy vết từ Bằng chứng đến Sản phẩm)

Để đảm bảo mọi tính năng trong MVP đều bắt nguồn từ bằng chứng thực tế chứ không phải ý thích chủ quan của nhóm phát triển, CampusBite thiết lập chuỗi truy vết xuyên suốt từ trang này sang các trang tài liệu tiếp theo:

$$\text{Evidence} \longrightarrow \text{User Need} \longrightarrow \text{Product Requirement} \longrightarrow \text{User Story} \longrightarrow \text{MVP Feature} \longrightarrow \text{User Flow}$$

**Ví dụ minh họa điển hình từ Quyết định D1 & D2:**
1. **Evidence (Trang 03):** 9/12 (75%) sinh viên gặp khó khăn vì không biết khi nào đồ ăn tới; 8/12 (66,7%) không biết trạng thái đơn khi đặt qua Facebook/Zalo; 5/12 ngần ngại nếu ứng dụng không có bản đồ mà thông tin trạng thái lại quá sơ sài.
2. **User Need:** Sinh viên nội trú KTX cần biết đơn hàng của mình đã được quán tiếp nhận làm hay chưa và chính xác khoảng mấy giờ đồ ăn sẽ có mặt tại cổng KTX để chủ động đi từ phòng xuống nhận mà không phải đứng phơi nắng chờ đợi.
3. **Product Requirement:** Hệ thống phải cung cấp các mốc trạng thái đơn hàng chi tiết, hiển thị khung giờ giao dự kiến (ETA) tại điểm hẹn cố định và gửi thông báo đẩy khi đơn hàng chuyển trạng thái.
4. **User Story (Trang 08):** *"As a student living in the dormitory, I want to receive real-time status updates and an estimated arrival time at my selected pickup point, so that I know exactly when to walk down to collect my food without waiting outside."*
5. **MVP Feature (Trang 07):** Order Tracking with Step-by-Step Status, ETA Display & Pickup Arrival Alert.
6. **Critical User Flow (Trang 09):** Luồng cập nhật trạng thái đơn hàng từ phía Quán (`Confirm + Set ETA → Preparing → Delivering → Arrived → Completed`) đồng bộ sang màn hình Theo dõi đơn của Sinh viên.