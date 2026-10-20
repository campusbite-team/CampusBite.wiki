# 07 - Impact–Effort Matrix & MVP Scope

## 1. Overview
Trang này xác định phạm vi Sản phẩm Khả thi Tối thiểu (Minimum Viable Product – MVP) của CampusBite và giải thích cơ sở ưu tiên các tính năng dựa trên bằng chứng từ giai đoạn khám phá (Trang 03, 04) cùng các quyết định sản phẩm đã chốt (Trang 05).

MVP của CampusBite không hướng tới việc sao chép toàn bộ tính năng của một siêu ứng dụng giao đồ ăn, mà tập trung giải quyết trọn vẹn một luồng giá trị cốt lõi: **giúp sinh viên đặt món từ các quán ăn bình dân quanh Làng Đại học với thông tin trạng thái và thời gian giao hàng minh bạch tại điểm hẹn cố định, đồng thời giúp cửa hàng tiếp nhận và cập nhật tiến độ đơn hàng tập trung chỉ bằng các thao tác chạm tối giản**.

Phạm vi MVP được thiết kế đủ nhỏ gọn để nhóm có thể hoàn thiện thiết kế giao diện, lập trình hoạt động đầu-cuối (end-to-end), kiểm thử và thu thập phản hồi thực tế trong thời lượng của môn học.

---

## 2. Primary User Goals & Core Value Path

### 2.1. Primary User Goals
* **Đối với Sinh viên (Student Goal):** Tìm kiếm món ăn từ các quán quen quanh Làng Đại học với mức giá rõ ràng, đặt đơn nhanh đến điểm hẹn cố định tại KTX/nhà trọ, và **biết chính xác tiến độ đơn cũng như thời điểm đồ ăn tới điểm hẹn** để chủ động xuống nhận mà không phải chờ đợi mù mờ.
* **Đối với Cửa hàng (Shop Goal):** Tiếp nhận các đơn đặt hàng từ sinh viên trên một danh sách tập trung có cấu trúc (thay vì đọc từng tin nhắn rời rạc trên Zalo/Facebook), xác nhận khả năng phục vụ kèm khung giờ giao dự kiến, và cập nhật trạng thái đơn nhanh chóng trong giờ cao điểm.

> **Sự phụ thuộc hai chiều (Two-sided Dependency):** Giá trị cốt lõi mà sinh viên mong đợi nhất (75,0% muốn theo dõi đơn thuận tiện, 66,7% muốn biết rõ trạng thái đơn) chỉ có thể thành hiện thực nếu giao diện phía cửa hàng đủ đơn giản để người bán duy trì việc bấm cập nhật trạng thái đơn.

### 2.2. Core Value Path (Luồng giá trị cốt lõi)
MVP bắt buộc phải vận hành trơn tru luồng tương tác khép kín sau giữa hai phía:

$$\text{Xem quán \& Thực đơn} \longrightarrow \text{Chọn món \& Điểm hẹn cố định} \longrightarrow \text{Gửi đơn \& Xem QR thanh toán} \longrightarrow \text{Quán nhận đơn \& Báo giờ giao dự kiến (ETA)} \longrightarrow \text{Quán cập nhật trạng thái (Preparing} \rightarrow \text{Delivering} \rightarrow \text{Arrived)} \longrightarrow \text{Sinh viên nhận thông báo \& Xuống điểm hẹn lấy đồ} \longrightarrow \text{Hoàn tất đơn (Completed)}$$

Nếu thiếu bất kỳ mắt xích nào trong chuỗi này (ví dụ: chỉ làm giao diện cho sinh viên đặt hàng mà không có màn hình cho quán duyệt và đẩy trạng thái), sản phẩm sẽ không thể kiểm chứng được giả thuyết cốt lõi của dự án.

---

## 3. Feature Prioritization via Impact–Effort Matrix

### 3.1. Tiêu chí đánh giá (Prioritization Criteria)
Nhóm sử dụng **Ma trận Tác động – Nỗ lực (Impact–Effort Matrix)** kết hợp trực tiếp với dữ liệu khảo sát sinh viên ($n = 12$) và quyết định sản phẩm (Product Decisions D1 – D6 ở Trang 05) để phân loại tính năng:
* **Impact (Mức độ tác động):** Mức độ giải quyết trực tiếp nỗi đau đã được chứng minh của người dùng (đặc biệt là nỗi đau mù thông tin trạng thái đơn của 66,7%–75,0% sinh viên) hoặc mức độ bắt buộc phải có để hoàn thành Core Value Path.
* **Effort (Nỗ lực thực hiện):** Khối lượng công việc ước tính để thiết kế UI/UX, xây dựng cơ sở dữ liệu, lập trình logic phía mobile/backend và kiểm thử trong phạm vi học phần.

### 3.2. Impact–Effort Matrix

| Phân nhóm chiến lược | Tính năng / Hạng mục (Feature) | Cơ sở bằng chứng & Quyết định (Traceability) | Impact | Effort | Quyết định cho MVP |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **1. Must-Haves & Quick Wins**<br>*(High Impact, Low–Medium Effort)* | **F01.** Xem danh sách quán ăn & Thực đơn kèm giá rõ ràng | 41,7% (5/12) muốn thực đơn và giá rõ ràng; giải quyết lỗi menu ảnh mờ/trôi bài trên FB/Zalo. | High | Low | **Đưa vào MVP** |
| | **F02.** Giỏ hàng, Chọn điểm nhận cố định (Fixed Pickup Point) & Tạo đơn | Hỗ trợ Quyết định **D2 (Revise)**: Chuẩn hóa điểm giao tại các cổng/sảnh KTX thay vì gõ chữ thủ công. | High | Medium | **Đưa vào MVP** |
| | **F03.** Cửa hàng tiếp nhận, Xác nhận/Từ chối đơn & Chọn khung giờ giao dự kiến (ETA) | Giải quyết trực tiếp nỗi đau số 1: 75,0% (9/12) không biết khi nào đồ ăn đến; 41,7% phải chờ quán phản hồi lâu (**D1, D2**). | High | Medium | **Đưa vào MVP** |
| | **F04.** Cập nhật & Đồng bộ 5 mốc trạng thái đơn hàng theo thời gian thực | 66,7% (8/12) không biết trạng thái đơn; 75,0% muốn theo dõi đơn thuận tiện (**D1 - Keep**, **D2 - Revise**). | High | Medium | **Đưa vào MVP** |
| | **F05.** Thông báo đẩy (Push Notifications / In-app Alerts) khi đơn đổi trạng thái hoặc tới điểm hẹn | Lý do cốt lõi sử dụng nền tảng Mobile (Trang 01); giúp sinh viên biết lúc nào cần từ phòng KTX đi xuống cổng. | High | Medium | **Đưa vào MVP** |
| | **F06.** Lịch sử đơn hàng & Xem lại thông tin đơn đã đặt | 41,7% (5/12) sinh viên khảo sát chọn lịch sử đơn hàng là động lực sử dụng ứng dụng (**D3 - Revise**). | High | Low | **Đưa vào MVP** |
| | **F07.** Hiển thị mã QR chuyển khoản tĩnh của quán & Deep-link gọi điện nhanh | Giữ lại ưu điểm liên lạc/thanh toán nhanh của Zalo và Gọi điện truyền thống (Trang 04) với nỗ lực lập trình thấp. | Medium–High | Low | **Đưa vào MVP** |
| | **F08.** Xác thực cơ bản & Phân quyền vai trò (Sinh viên / Cửa hàng) | Yêu cầu kỹ thuật bắt buộc để phân tách luồng đặt hàng và luồng xử lý đơn trên cùng hệ thống. | High | Low–Medium | **Đưa vào MVP (Mức tối thiểu)** |
| **2. Scope-Reduced Features**<br>*(Medium–High Impact, Medium Effort)* | **F09.** Công cụ bật/tắt nhanh trạng thái "Còn hàng / Hết món" cho Cửa hàng | Tránh việc sinh viên đặt phải món đã hết vào giờ trưa; thay thế cho hệ thống CRUD thực đơn phức tạp. | Medium–High | Low–Medium | **Giới hạn phạm vi** *(Chỉ làm nút gạt Còn/Hết; dữ liệu món được khởi tạo sẵn)* |
| **3. Fill-ins / Later Iterations**<br>*(Low–Medium Impact, Low–Medium Effort)* | **F10.** Tìm kiếm từ khóa & Bộ lọc nâng cao theo danh mục/giá | Trong giai đoạn MVP số lượng quán thử nghiệm quanh Làng Đại học còn ít, sinh viên có thể lướt xem trực tiếp. | Low–Medium | Low–Medium | **Hoãn (Post-MVP)** |
| | **F11.** Đặt món theo nhóm (Group Order) chia tiền tự động | Có ích cho phòng KTX nhưng làm phức tạp luồng tạo đơn và thanh toán cốt lõi. | Medium | High | **Hoãn (Post-MVP)** |
| **4. Excluded / Rejected**<br>*(Low–Medium Impact hoặc High Effort)* | **F12.** Hệ thống Đánh giá, Bình luận & Chấm sao quán ăn (Reviews & Ratings) | Quyết định **D4 (Reject)**: Chỉ có **8,3% (1/12)** sinh viên khảo sát quan tâm đến đánh giá từ người dùng khác. | Low | Medium | **Loại bỏ khỏi MVP (Exclude)** |
| | **F13.** Bản đồ theo dõi vị trí tài xế trực tiếp (Live GPS Tracking Map) | Quyết định **D2 (Revise)**: 58,4% sinh viên chấp nhận không có bản đồ nếu có trạng thái + ETA rõ; chi phí kỹ thuật quá cao. | Medium | Very High | **Loại bỏ khỏi MVP (Exclude)** |
| | **F14.** Tích hợp cổng thanh toán trung gian tự động & Ví điện tử | Đòi hỏi pháp lý, đối soát tài chính phức tạp; hiển thị QR ngân hàng tĩnh của quán đã giải quyết được nhu cầu chuyển khoản. | Medium | High | **Loại bỏ khỏi MVP (Exclude)** |
| | **F15.** Hệ thống thu phí/khấu trừ 1.000 VNĐ/đơn tự động từ Cửa hàng | Quyết định **D5 (Investigate Further)**: Giả định A1 chưa được kiểm chứng với chủ quán; chưa xây dựng cơ chế thu tiền tự động. | Low (ở giai đoạn đầu) | High | **Loại bỏ khỏi MVP (Exclude)** |
| | **F16.** Quản lý khuyến mãi, Voucher & Tích điểm | Không phục vụ mục tiêu kiểm chứng luồng xử lý đơn cốt lõi. | Low | Medium–High | **Loại bỏ khỏi MVP (Exclude)** |

---

### 3.3. Giải thích các quyết định đánh đổi quan trọng (Rationale for Key Trade-offs)
1. **Tại sao loại bỏ Live GPS Map nhưng bắt buộc giữ Push Notifications + Khung giờ giao dự kiến (ETA)?**
   * Dữ liệu khảo sát cho thấy sinh viên không thực sự cần ngắm nhìn chiếc xe di chuyển trên bản đồ, mà họ cần câu trả lời cho câu hỏi: *"Đơn của mình đã được làm chưa và mấy giờ thì mình phải từ tầng 5 KTX đi bộ xuống cổng B2?"*. 
   * Bằng cách kết hợp **Điểm nhận cố định + Khung giờ ETA do quán xác nhận + Thông báo đẩy ở mốc `Delivering` và `Arrived`**, MVP giải quyết trúng nỗi đau của 75% sinh viên với nỗ lực kỹ thuật chỉ bằng 1/5 so với làm bản đồ GPS thời gian thực.
2. **Tại sao khởi tạo sẵn dữ liệu thực đơn (Seed Data) thay vì xây dựng hệ thống Quản trị thực đơn (Full Menu CMS) cho quán?**
   * Mục tiêu của MVP là kiểm chứng **luồng giao dịch đơn hàng hàng ngày** chứ không phải kiểm tra khả năng nhập liệu văn bản của chủ quán. Nhóm sẽ hỗ trợ nhập sẵn danh sách món và giá cho các quán tham gia thử nghiệm; trên ứng dụng của quán chỉ cần nút gạt đơn giản để đánh dấu món **"Hết hàng" (Out of stock)** trong ngày.
3. **Tại sao dùng Mã QR tĩnh gắn theo quán thay vì Cổng thanh toán tự động (Payment Gateway)?**
   * Tích hợp Payment Gateway hoặc VietQR động có webhook xác nhận tự động đòi hỏi đăng ký doanh nghiệp và thủ tục ngân hàng phức tạp. Trong MVP, việc hiển thị mã QR chuyển khoản của quán kèm cú pháp gợi ý (ví dụ: `CB [Mã đơn] [SĐT]`) và cho phép sinh viên chọn phương thức *Tiền mặt (COD)* hoặc *Chuyển khoản QR* là vừa đủ để chuẩn hóa thông tin thanh toán hơn hẳn việc gửi ảnh biên lai lộn xộn qua Zalo.

---

## 4. Defined MVP Scope (Phạm vi MVP Chính thức)

### 4.1. Student-Side Features (Phía Sinh viên)
1. **Đăng nhập & Thiết lập thông tin nhận hàng mặc định:** Đăng nhập nhanh và lưu sẵn Số điện thoại cùng Điểm nhận cố định quen thuộc (ví dụ: Cổng B2 KTX Khu B, Sảnh tòa BA4).
2. **Khám phá Quán & Xem Thực đơn:** Xem danh sách các quán ăn địa phương quanh Làng Đại học, trạng thái đóng/mở cửa, danh sách món ăn, hình ảnh thực tế, giá bán minh bạch và tình trạng còn/hết món.
3. **Tạo đơn hàng có cấu trúc (Structured Order Creation):** Chọn món, số lượng, ghi chú khẩu vị (không hành, ít cơm...), xác nhận Điểm nhận cố định và chọn hình thức thanh toán (Tiền mặt khi nhận hàng hoặc Chuyển khoản qua mã QR của quán).
4. **Theo dõi tiến độ đơn hàng & Khung giờ dự kiến (Order Status & ETA Tracking):** Xem tiến trình đơn hàng trực quan qua 5 mốc trạng thái (`Pending` $\rightarrow$ `Preparing` $\rightarrow$ `Delivering` $\rightarrow$ `Arrived at Pickup Point` $\rightarrow$ `Completed` / `Cancelled`) cùng khung giờ giao dự kiến do quán phản hồi.
5. **Nhận thông báo trạng thái & Liên hệ nhanh:** Nhận thông báo khi đơn được quán xác nhận, khi bắt đầu giao và khi đồ ăn đã tới điểm hẹn; hỗ trợ nút bấm mở nhanh trình gọi điện thoại (Phone Dialer Deep-link) để gọi cho quán/người giao hàng khi cần.
6. **Xem lịch sử đơn hàng (Order History):** Xem lại danh sách các đơn đã đặt và trạng thái chi tiết của từng đơn.

### 4.2. Shop-Side Features (Phía Cửa hàng)
1. **Truy cập giao diện quản lý của Cửa hàng:** Đăng nhập vào tài khoản dành riêng cho quán ăn.
2. **Tiếp nhận & Duyệt đơn hàng mới (Order Intake & Confirmation):** Xem danh sách đơn mới (`Pending`) theo thời gian thực với đầy đủ thông tin (món ăn, số lượng, ghi chú, điểm hẹn nhận hàng, phương thức thanh toán). Hỗ trợ thao tác **Xác nhận đơn (kèm chọn nhanh khung giờ giao dự kiến, ví dụ: 15–20 phút)** hoặc **Từ chối đơn (kèm lý do chọn sẵn như: Hết món, Quá tải)**.
3. **Cập nhật trạng thái xử lý & Giao hàng bằng 1 chạm (Single-Tap Status Update):** Chuyển trạng thái đơn tuần tự từ `Preparing (Đang chuẩn bị)` $\rightarrow$ `Delivering (Đang đi giao)` $\rightarrow$ `Arrived (Đã tới điểm hẹn)` $\rightarrow$ `Completed (Đã giao & Thu tiền)` bằng các nút bấm lớn, rõ ràng.
4. **Quản lý nhanh tình trạng món ăn cơ bản:** Bật/tắt nhanh trạng thái "Còn món / Hết món" đối với các món trong thực đơn khởi tạo sẵn của quán.
5. **Xem tổng hợp đơn trong ngày:** Xem danh sách các đơn đang xử lý và các đơn đã hoàn tất trong ngày (đồng thời giúp nhóm đếm số đơn hoàn tất để phục vụ nghiên cứu giả định thu phí A1 sau này).

### 4.3. Minimum Technical & System Requirements
* **Đồng bộ dữ liệu thời gian thực (Real-time / Near-real-time Sync):** Khi cửa hàng bấm chuyển trạng thái đơn, màn hình của sinh viên và hệ thống thông báo phải phản ánh trạng thái mới một cách nhất quán.
* **Kiểm soát luồng trạng thái hợp lệ (State Machine Validation):** Đảm bảo đơn hàng chỉ chuyển tiếp theo đúng trình tự hợp lệ (ví dụ: không thể chuyển sang `Delivering` khi chưa `Confirm/Preparing`, hoặc không thể hủy đơn từ phía sinh viên khi quán đã chuyển sang `Delivering`).
* **Xử lý ngoại lệ cơ bản (Error & Edge-case Handling):** Xử lý rõ ràng trường hợp quán từ chối đơn (thông báo ngay cho sinh viên để chọn quán khác) hoặc trường hợp mất kết nối mạng tạm thời khi bấm nút.

---

## 5. Features Intentionally Excluded from MVP (Danh mục tính năng loại trừ có chủ đích)

Để bảo vệ tiến độ dự án và tuân thủ nguyên tắc *"Less is More"* của giai đoạn MVP, nhóm chính thức loại trừ các hạng mục sau và ghi rõ điều kiện để xem xét lại trong tương lai:

| Tính năng loại trừ | Lý do loại trừ khỏi MVP (Evidence & Feasibility) | Điều kiện xem xét lại ở giai đoạn sau |
| :--- | :--- | :--- |
| **Bản đồ GPS theo dõi tài xế trực tiếp** | Độ phức tạp kỹ thuật cao, gây hao pin thiết bị của người giao hàng; đã được thay thế bằng cơ chế Điểm hẹn cố định + Khung giờ ETA + Trạng thái 5 mốc (**Quyết định D2**). | Khi thử nghiệm thực tế cho thấy thông báo mốc trạng thái + ETA vẫn không giúp sinh viên canh giờ xuống cổng KTX hiệu quả. |
| **Đánh giá & Chấm sao quán ăn (Reviews/Ratings)** | Chỉ 1/12 (8,3%) sinh viên khảo sát quan tâm; không nằm trên luồng giá trị cốt lõi (**Quyết định D4**). | Khi số lượng quán ăn trên nền tảng mở rộng lớn khiến sinh viên gặp khó khăn trong việc kiểm chứng chất lượng quán lạ. |
| **Cổng thanh toán tự động & Ví điện tử** | Tốn nhiều công sức tích hợp và kiểm soát lỗi giao dịch; hiển thị mã QR tĩnh của quán và thanh toán khi nhận đồ đã đáp ứng đủ cho MVP. | Khi lượng đơn lớn khiến việc kiểm tra chuyển khoản QR bằng mắt tại điểm giao nhận gây ùn tắc. |
| **Thu phí tự động 1.000 VNĐ/đơn từ Quán ăn** | Giả định A1 chưa được kiểm chứng trực tiếp với chủ quán (**Quyết định D5**). | Sau khi phỏng vấn và chạy thử nghiệm thực tế chứng minh chủ quán đồng ý trả mức phí này. |
| **Chat trực tiếp trong ứng dụng (In-app Messaging)** | Xây dựng hệ thống chat tốn nhiều thời gian trong khi biểu mẫu đặt đơn chuẩn hóa + Ghi chú đơn + Deep-link gọi điện đã giải quyết được nhu cầu giao tiếp. | Khi phát sinh nhiều tình huống cần gửi ảnh hoặc trao đổi phức tạp trong lúc chế biến mà cuộc gọi nhanh không đáp ứng tốt. |

---

## 6. MVP Validation & Success Criteria (Tiêu chí đánh giá thành công của MVP)

Khi đưa nguyên mẫu thiết kế và bản cài đặt MVP vào kiểm thử (Usability & Pilot Testing) ở các giai đoạn tiếp theo của môn học, nhóm đánh giá sự thành công dựa trên các chỉ số hành vi cụ thể sau:

| Nhóm mục tiêu | Tiêu chí kiểm chứng | Phương pháp đo lường | Ngưỡng mục tiêu dự kiến (Target Threshold) |
| :--- | :--- | :--- | :--- |
| **Khả năng hoàn thành tác vụ của Sinh viên** | Sinh viên có thể tự tìm món, chọn điểm nhận cố định, tạo đơn và hiểu đúng trạng thái đơn hàng + ETA hay không. | Kiểm thử khả năng sử dụng (Usability Testing) theo kịch bản cho trước. | **$\ge 80\%$ (8/10) sinh viên** hoàn thành luồng đặt món trong dưới 2 phút mà không cần người hướng dẫn can thiệp. |
| **Khả năng thao tác của Cửa hàng** | Người bán có thể nhận đơn, chọn ETA và bấm chuyển trạng thái đơn một cách nhanh chóng mà không bị nhầm lẫn hay không. | Kiểm thử tác vụ trực tiếp với người xử lý đơn tại quán ăn. | Hoàn thành thao tác duyệt và chuyển trạng thái mỗi đơn trong **dưới 10 giây**; không xảy ra lỗi bấm nhầm trạng thái. |
| **Độ tin cậy của luồng đầu-cuối (End-to-End Flow)** | Sự đồng bộ trạng thái từ lúc Sinh viên đặt đơn đến khi Cửa hàng hoàn tất đơn. | Chạy kiểm thử kịch bản tích hợp giữa tài khoản Sinh viên và tài khoản Cửa hàng. | **100% các lần chuyển trạng thái** (bao gồm cả luồng chính và luồng Từ chối đơn) hiển thị nhất quán ở cả hai phía. |
| **Kiểm chứng Giả định còn bỏ ngỏ (A1 & A2)** | Mức độ hài lòng với cơ chế Điểm nhận cố định + ETA (thay cho GPS) và phản hồi của chủ quán về mức phí 1.000 VNĐ/đơn sau khi dùng thử luồng MVP. | Phỏng vấn ngắn sau khi người dùng trải nghiệm nguyên mẫu / MVP. | Thu thập được câu trả lời định tính rõ ràng từ ít nhất **3–5 chủ quán thực tế** để chốt quyết định cho Giả định A1. |