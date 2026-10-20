# 08 - User Stories

## 1. Overview
Trang này chuyển hóa các quyết định sản phẩm (Trang 05) và phạm vi tính năng MVP (Trang 07) thành danh sách **User Stories** cụ thể cùng các tiêu chí nghiệm thu (**Acceptance Criteria**).

Mỗi User Story được xây dựng nghiêm ngặt theo cấu trúc chuẩn nhằm tập trung vào giá trị thực tế mang lại cho người dùng chứ không mô tả tác vụ lập trình đơn thuần:

> **As a** `[User Role]`, **I want to** `[Goal / Action]`, **so that** `[Value / Benefit]`.  
> *(Là một `[Vai trò người dùng]`, tôi muốn `[Mục tiêu / Hành động]`, để `[Giá trị / Lợi ích nhận được]`.)*

Hệ thống CampusBite phục vụ hai nhóm tác nhân chính có sự phụ thuộc lẫn nhau trên luồng giá trị cốt lõi:
* **Sinh viên (Student):** Khám phá quán ăn địa phương, đặt món có cấu trúc đến điểm hẹn cố định quanh KTX và theo dõi sát tiến độ giao hàng cùng khung giờ dự kiến.
* **Cửa hàng (Shop Owner / Staff):** Tiếp nhận đơn hàng tập trung, phản hồi khả năng phục vụ kèm giờ giao dự kiến và cập nhật nhanh trạng thái đơn bằng các thao tác chạm tối giản.

---

## 2. Priority Levels Definition

| Mức ưu tiên | Ý nghĩa trong phạm vi MVP |
| :--- | :--- |
| **P1 – Must Have** | Bắt buộc phải có để vận hành trọn vẹn luồng giá trị cốt lõi (Core Value Path) đầu-cuối của MVP và giải quyết các nỗi đau lớn nhất từ khảo sát. |
| **P2 – Should Have (Scope-Reduced)** | Hỗ trợ giảm ma sát vận hành quan trọng cho người dùng nhưng được thiết kế ở mức tối giản nhất để tiết kiệm nỗ lực kỹ thuật. |
| **P3 – Out of Scope (Post-MVP)** | Đã bị loại bỏ (`Reject`) hoặc tạm hoãn (`Defer`) khỏi MVP dựa trên bằng chứng khảo sát và giới hạn nguồn lực. |

---

## 3. Student User Stories (Phía Sinh viên)

| Story ID | User Story (`As a... I want to... So that...`) | Priority | MVP Feature | Acceptance Criteria (Tiêu chí nghiệm thu) |
| :--- | :--- | :---: | :---: | :--- |
| **US-ST01** | **Là một** sinh viên ở KTX/nhà trọ, **tôi muốn** xem danh sách các quán ăn địa phương quanh Làng Đại học cùng thực đơn, giá bán và tình trạng còn/hết món rõ ràng, **để** dễ dàng chọn món phù hợp ngân sách mà không phải lục tìm trong các bài đăng hay tin nhắn cũ bị mờ trên Facebook/Zalo. | **P1** | **F01** | • Hiển thị danh sách quán ăn kèm trạng thái Đang mở cửa / Đóng cửa.<br>• Hiển thị danh sách món của từng quán với tên món, ảnh, giá bán minh bạch.<br>• Các món được quán đánh dấu "Hết hàng" hiển thị trạng thái làm mờ và không cho phép bấm thêm vào giỏ. |
| **US-ST02** | **Là một** sinh viên, **tôi muốn** chọn món, số lượng, ghi chú khẩu vị và chọn sẵn một Điểm nhận cố định (như cổng KTX, sảnh tòa nhà) khi tạo đơn, **để** gửi yêu cầu đặt hàng chuẩn xác chỉ trong vài chạm thay vì phải gõ tay từng dòng tin nhắn mỗi ngày. | **P1** | **F02** | • Cho phép tăng/giảm số lượng món và nhập ghi chú ngắn (ví dụ: *không hành, ít cơm*).<br>• Cho phép chọn Điểm nhận cố định từ danh sách chuẩn hóa quanh KTX/Làng Đại học (và lưu làm mặc định cho lần sau).<br>• Hiển thị rõ tổng số tiền cần thanh toán trước khi bấm gửi đơn. |
| **US-ST03** | **Là một** sinh viên sau khi đặt món, **tôi muốn** xem được phương thức thanh toán đã chọn (Tiền mặt hoặc Mã QR ngân hàng của quán kèm nội dung chuyển khoản gợi ý), **để** chuẩn bị sẵn tiền mặt hoặc chuyển khoản nhanh chóng mà không sợ nhầm lẫn thông tin. | **P2** | **F07** | • Cho phép chọn *Tiền mặt khi nhận hàng (COD)* hoặc *Chuyển khoản QR*.<br>• Nếu chọn *Chuyển khoản QR*, màn hình đơn hàng hiển thị rõ ảnh mã QR tĩnh của quán, số tài khoản, số tiền và cú pháp gợi ý (`CB [Mã đơn]`). |
| **US-ST04** | **Là một** sinh viên đang chờ đồ ăn, **tôi muốn** biết đơn hàng của mình đã được quán xác nhận chưa, đang ở mốc trạng thái nào và dự kiến mấy giờ sẽ tới điểm hẹn (ETA), **để** yên tâm học tập/nghỉ ngơi trên phòng mà không phải nhắn tin hỏi giục quán hay lo lắng không biết quán đã đọc đơn chưa. | **P1** | **F03, F04** | • Hiển thị trực quan tiến trình đơn hàng qua 5 mốc trạng thái rõ ràng.<br>• Ngay khi quán xác nhận đơn, màn hình hiển thị **Khung giờ giao dự kiến (ETA)** (ví dụ: *Dự kiến tới Cổng B2 trong 15–20 phút / lúc 11:50*).<br>• Nếu quán từ chối đơn (`Rejected`), hiển thị rõ lý do từ chối để sinh viên kịp đặt quán khác. |
| **US-ST05** | **Là một** sinh viên nội trú trên tầng cao KTX, **tôi muốn** nhận được thông báo đẩy (Push Notification) ngay khi đơn hàng bắt đầu được giao đi (`Delivering`) và khi đã tới điểm hẹn (`Arrived`), **để** canh đúng thời điểm đi bộ xuống cổng nhận đồ ăn mà không phải đứng đợi lâu dưới trời nắng/mưa. | **P1** | **F05** | • Thiết bị nhận được thông báo khi đơn chuyển sang các mốc quan trọng (`Preparing + ETA`, `Delivering`, `Arrived at Pickup Point`, `Rejected`).<br>• Cung cấp nút bấm gọi điện nhanh (**Phone Dialer Deep-link**) ngay trên màn hình đơn hàng để liên hệ người giao hàng khi đã xuống tới cổng. |
| **US-ST06** | **Là một** sinh viên đặt cơm hàng ngày, **tôi muốn** xem lại lịch sử các đơn hàng đã đặt trước đó và chi tiết từng đơn, **để** dễ dàng kiểm tra lại thông tin hoặc nhanh chóng chọn lại quán quen cho bữa ăn tiếp theo. | **P2** | **F06** | • Hiển thị danh sách các đơn hàng đang xử lý (`Active`) và đã kết thúc (`Completed` / `Rejected`).<br>• Bấm vào từng đơn xem lại được đầy đủ danh sách món, giá tiền, điểm nhận và thời gian đặt. |

---

## 4. Shop Owner / Staff User Stories (Phía Cửa hàng)

| Story ID | User Story (`As a... I want to... So that...`) | Priority | MVP Feature | Acceptance Criteria (Tiêu chí nghiệm thu) |
| :--- | :--- | :---: | :---: | :--- |
| **US-SH01** | **Là một** chủ quán ăn bận rộn vào giờ trưa, **tôi muốn** nhận và xem toàn bộ đơn hàng mới của sinh viên trong một danh sách tập trung có cấu trúc, **để** không bị trôi tin nhắn, sót đơn hay phải chuyển qua lại giữa nhiều cuộc trò chuyện Zalo và Facebook. | **P1** | **F03** | • Các đơn hàng mới (`Pending`) xuất hiện ngay lập tức trên đầu danh sách kèm âm báo/thông báo.<br>• Mỗi thẻ đơn hiển thị rõ: Mã đơn, danh sách món + số lượng, ghi chú khẩu vị, Điểm nhận cố định, SĐT sinh viên và hình thức thanh toán. |
| **US-SH02** | **Là một** chủ quán, **tôi muốn** xác nhận nhận đơn kèm chọn nhanh khung giờ giao dự kiến (ETA) hoặc từ chối đơn chỉ bằng vài thao tác chạm đơn giản, **để** phản hồi cho sinh viên ngay lập tức trong lúc đang bận chế biến mà không cần phải gõ chữ nhắn tin. | **P1** | **F03** | • Khi bấm **Xác nhận (Accept)**, hiển thị các nút chọn nhanh thời gian dự kiến giao (ví dụ: *15 phút, 20 phút, 30 phút*) để chuyển đơn sang `Preparing`.<br>• Khi bấm **Từ chối (Reject)**, cho phép chọn nhanh lý do có sẵn (*Hết món, Quán quá tải, Đã đóng cửa*) và thông báo ngay cho sinh viên. |
| **US-SH03** | **Là một** người xử lý và giao đơn của quán, **tôi muốn** cập nhật trạng thái đơn hàng (`Đang giao` $\rightarrow$ `Đã tới điểm hẹn` $\rightarrow$ `Hoàn tất`) bằng một nút bấm lớn trên màn hình, **để** báo tự động cho sinh viên xuống cổng KTX lấy đồ ăn theo đợt mà không tốn thời gian gọi điện hay nhắn tin cho từng người. | **P1** | **F04, F05** | • Giao diện hiển thị nút hành động kế tiếp rõ ràng theo đúng trình tự: `Bắt đầu giao (Delivering)` $\rightarrow$ `Đã tới điểm hẹn (Arrived)` $\rightarrow$ `Hoàn tất đơn (Completed)`.<br>• Hỗ trợ nút bấm gọi điện trực tiếp cho sinh viên nếu sinh viên xuống trễ.<br>• Cập nhật trạng thái thành công đồng bộ ngay sang thiết bị của sinh viên. |
| **US-SH04** | **Là một** chủ quán ăn bình dân, **tôi muốn** bật hoặc tắt nhanh trạng thái "Còn món / Hết món" cho từng món ăn trong ngày chỉ bằng một nút gạt (toggle), **để** sinh viên không đặt nhầm vào những món vừa bán hết mà tôi không phải mất thời gian nhắn tin báo lại. | **P2** | **F09** | • Danh sách thực đơn phía Cửa hàng có nút gạt `Còn hàng / Hết hàng` cho từng món.<br>• Khi gạt sang `Hết hàng`, món ăn lập tức được khóa chọn trên giao diện đặt món của Sinh viên. |

---

## 5. Supporting System Requirements (Yêu cầu Kỹ thuật Hệ thống)

Theo nguyên tắc thiết kế User Story chuẩn, các tác vụ hạ tầng kỹ thuật (như phân quyền hay kiểm tra ràng buộc dữ liệu) không được viết giả danh thành *"As a developer..."* mà được quản lý như các **System Requirements** làm nền tảng cho các User Stories ở trên:

| Req ID | System Requirement | Hỗ trợ User Stories | Tiêu chí kiểm thử hệ thống (Verification Criteria) |
| :--- | :--- | :---: | :--- |
| **SYS-01** | **Phân quyền truy cập theo vai trò (Role-Based Access Control)** | US-ST02, US-SH01, US-SH02, US-SH03, US-SH04 | Hệ thống xác thực và phân tách rõ tài khoản `Student` và `Shop` (**F08**). Tài khoản sinh viên không thể truy cập màn hình duyệt đơn hoặc sửa trạng thái món của quán. |
| **SYS-02** | **Đồng bộ dữ liệu đơn hàng & Trạng thái nhất quán (Data & State Sync)** | US-ST04, US-ST05, US-SH01, US-SH02, US-SH03 | Dữ liệu đơn hàng khi tạo mới và mọi lần chuyển trạng thái từ phía Cửa hàng phải được lưu trữ bền vững vào Cơ sở dữ liệu và cập nhật nhất quán sang phía Sinh viên. |
| **SYS-03** | **Kiểm soát máy trạng thái đơn hàng chặt chẽ (Order State Machine Validation)** | US-ST04, US-SH02, US-SH03 | Hệ thống chỉ cho phép chuyển trạng thái theo luồng hợp lệ; ngăn chặn việc cập nhật lùi trạng thái hoặc chuyển trạng thái đối với đơn đã `Completed` hoặc `Rejected`. |
| **SYS-04** | **Kiểm tra tính hợp lệ dữ liệu đầu vào & Xử lý lỗi (Input Validation & Error Handling)** | US-ST02, US-SH02 | Ngăn chặn tạo đơn rỗng (giỏ hàng 0 món) hoặc thiếu Điểm nhận hàng cố định; hiển thị thông báo lỗi thân thiện khi mất kết nối mạng hoặc khi món ăn vừa bị quán khóa "Hết hàng" ngay trước lúc bấm đặt. |

---

## 6. Standardized Order Status Workflow (Luồng Trạng thái Đơn hàng Chuẩn hóa)

Nhằm giải quyết trực tiếp bài toán **"75% sinh viên không biết khi nào đồ ăn đến"** và **"66,7% không biết trạng thái đơn"** mà không cần dùng bản đồ GPS phức tạp, hệ thống vận hành theo máy trạng thái (State Machine) gồm 5 mốc chính và 1 nhánh từ chối như sau:


```mermaid
flowchart LR
    A["1. Pending"] -->|Shop Accepts + Sets ETA| B["2. Preparing"]
    B -->|Shop Starts Batch Delivery| C["3. Delivering"]
    C -->|Arrives at KTX Gate| D["4. Arrived at Pickup Point"]
    D -->|Handover + Payment| E["5. Completed"]
    A -->|Shop Declines + Reason| F["6. Rejected"]

    style F fill:#ffe0e0,stroke:#cc3333,color:#990000
    style E fill:#d9f7d9,stroke:#228822,color:#155724
```

| Trạng thái (State) | Tác nhân kích hoạt | Ý nghĩa đối với Sinh viên & Hệ thống |
| :--- | :--- | :--- |
| **1. `Pending` (Chờ xác nhận)** | Sinh viên bấm Tạo đơn | Đơn hàng đã gửi tới quán; sinh viên biết đơn đã vào hệ thống và đang chờ quán bấm duyệt. |
| **2. `Preparing` (Đang chuẩn bị + ETA)** | Cửa hàng bấm Xác nhận & Chọn ETA | Sinh viên nhận thông báo quán đã nhận đơn, đang nấu và biết **Khung giờ giao dự kiến (ETA)** tại cổng KTX. |
| **3. `Delivering` (Đang giao ra điểm hẹn)** | Cửa hàng bấm Bắt đầu giao | Người giao hàng đã xuất phát mang đợt đơn ra cổng/sảnh KTX; sinh viên nhận thông báo chuẩn bị đi xuống. |
| **4. `Arrived at Pickup Point` (Đã tới điểm hẹn)** | Cửa hàng/Shipper bấm Đã tới nơi | Đồ ăn đã có mặt tại điểm hẹn cố định; sinh viên nhận thông báo khẩn để ra lấy ngay. |
| **5. `Completed` (Hoàn tất)** | Cửa hàng xác nhận đã giao & thu tiền | Giao dịch kết thúc thành công; đơn hàng được lưu vào Lịch sử đơn và ghi nhận vào bộ đếm đơn hoàn tất của quán. |
| **6. `Rejected` (Từ chối đơn)** | Cửa hàng bấm Từ chối (từ trạng thái `Pending`) | Quán không thể phục vụ (do hết món/quá tải); sinh viên nhận thông báo ngay kèm lý do để chuyển sang đặt quán khác. |

---

## 7. Out-of-Scope User Stories (Các User Stories Loại trừ / Tạm hoãn)

Các User Stories dưới đây được ghi nhận từ phân tích thị trường nhưng chủ động **không đưa vào MVP** dựa trên kết quả đánh giá bằng chứng ở Trang 05 và Trang 07:

| ID | Out-of-Scope User Story | Quyết định & Lý do loại trừ khỏi MVP (Evidence-based Rationale) |
| :--- | :--- | :--- |
| **US-EX01** | Là sinh viên, tôi muốn xem chấm sao và đọc bình luận đánh giá của người khác về quán ăn để quyết định có nên đặt hay không. | **Rejected (Quyết định D4 - Trang 05):** Khảo sát thực tế cho thấy chỉ có **8,3% (1/12)** sinh viên quan tâm đến tính năng review. Cắt bỏ hoàn toàn khỏi MVP để tránh lãng phí nguồn lực. |
| **US-EX02** | Là sinh viên, tôi muốn nhìn thấy biểu tượng người giao hàng di chuyển trực tiếp từng giây trên bản đồ GPS để biết họ đang ở con đường nào. | **Revised / Excluded (Quyết định D2 - Trang 05):** Chi phí kỹ thuật rất cao và gây hao pin cho quán; nhu cầu thực sự của 75% sinh viên là biết *thời điểm xuống cổng lấy đồ*, đã được giải quyết bằng `US-ST04` (ETA) và `US-ST05` (Trạng thái `Delivering` & `Arrived` tại điểm cố định). |
| **US-EX03** | Là chủ quán, tôi muốn nạp tiền vào ví ứng dụng để hệ thống tự động trừ 1.000 VNĐ cho mỗi đơn hàng hoàn tất. | **Investigate Further (Quyết định D5 - Trang 05):** Giả định thu phí A1 chưa được kiểm chứng trực tiếp với chủ quán. MVP chỉ đếm số đơn `Completed` chứ chưa code hệ thống thu tiền tự động. |
| **US-EX04** | Là sinh viên, tôi muốn tạo phòng đặt đơn nhóm (Group Order) để nhiều bạn cùng phòng KTX tự chọn món vào chung một giỏ hàng và tự chia tiền. | **Deferred (Post-MVP):** Mặc dù phù hợp bối cảnh KTX, tính năng đồng bộ giỏ hàng nhiều người làm phức tạp hóa luồng tạo đơn cốt lõi. Trong MVP, một sinh viên có thể chọn nhiều phần ăn trên cùng một máy (`US-ST02`). |

---

## 8. End-to-End Traceability Matrix (Ma trận Truy vết Toàn diện)

Bảng dưới đây chứng minh tính liên kết chặt chẽ và không đứt gãy của mọi User Story trong MVP, bắt nguồn từ **Bằng chứng khảo sát/Quan sát (Trang 03)** $\rightarrow$ **Quyết định sản phẩm (Trang 05)** $\rightarrow$ **Nhu cầu người dùng** $\rightarrow$ **Yêu cầu hệ thống** $\rightarrow$ **User Story (Trang 08)** $\rightarrow$ **Tính năng MVP (Trang 07)**:

| Evidence / Observation (Trang 03 & 04) | Product Decision (Trang 05) | User Need (Nhu cầu thực tế) | Product Requirement | User Story ID | MVP Feature (Trang 07) |
| :--- | :---: | :--- | :--- | :---: | :--- |
| • **75,0% (9/12)** sinh viên gặp khó khăn vì không biết chính xác khi nào đồ ăn đến.<br>• **58,4% (7/12)** chấp nhận bỏ bản đồ GPS nhưng **41,6%** còn phân vân nếu chỉ có 3 trạng thái sơ sài. | **D2 (`Revise`)** | Sinh viên cần biết khung giờ đồ ăn dự kiến tới cổng KTX và được báo ngay khi đồ tới điểm hẹn để chủ động đi từ phòng xuống lấy. | Hiển thị khung giờ giao dự kiến (ETA), nâng cấp lên 5 mốc trạng thái (có mốc `Arrived`) và gửi Push Notification. | **US-ST04**<br>**US-ST05**<br>**US-SH02**<br>**US-SH03** | **F03, F04, F05** |
| • **66,7% (8/12)** không biết trạng thái đơn.<br>• **75,0% (9/12)** chọn "Theo dõi đơn thuận tiện" là lý do số 1 để dùng app mới. | **D1 (`Keep`)** | Sinh viên muốn nắm bắt rõ đơn hàng đã được quán nhận làm hay chưa mà không phải nhắn tin hỏi lại nhiều lần. | Đồng bộ trạng thái đơn hàng theo thời gian thực giữa màn hình Cửa hàng và màn hình Sinh viên (`SYS-02`, `SYS-03`). | **US-ST04**<br>**US-SH03** | **F04** |
| • **50,0% (6/12)** đặt qua Facebook, **25,0%** nhắn tin trực tiếp, **16,7%** qua Zalo.<br>• **41,7% (5/12)** muốn thực đơn/giá rõ ràng và đặt món nhanh hơn.<br>• **41,7%** phải chờ quán phản hồi tin nhắn lâu. | **D3 (`Revise`)** | Sinh viên cần xem thực đơn cập nhật rõ ràng (không bị trôi bài/mờ ảnh) và tạo đơn chuẩn hóa tới điểm hẹn cố định nhanh hơn việc gõ chat. | Số hóa danh sách quán & thực đơn, hỗ trợ nút gạt báo "Hết món" (`F09`), chuẩn hóa biểu mẫu giỏ hàng và Điểm nhận cố định. | **US-ST01**<br>**US-ST02**<br>**US-SH04** | **F01, F02, F09** |
| • **41,7% (5/12)** sinh viên chọn "Có lịch sử đơn hàng" là yếu tố thúc đẩy sử dụng ứng dụng.<br>• Thói quen gửi QR và gọi điện khi nhận đồ ở cổng KTX (Trang 04). | **D3 (`Revise`)** | Sinh viên muốn xem lại các đơn cơm đã đặt hàng ngày, xem nhanh mã QR chuyển khoản của quán và gọi nhanh cho người giao hàng khi ở cổng KTX. | Lưu trữ lịch sử đơn hàng, hiển thị mã QR tĩnh gắn theo đơn và tích hợp Deep-link mở trình gọi điện thoại. | **US-ST03**<br>**US-ST05**<br>**US-ST06** | **F06, F07** |
| • Quan sát thực địa (Trang 03): Quán ăn bình dân bị quá tải tin nhắn Zalo/FB vào giờ trưa (11h00–13h00) và thường gom đơn giao theo đợt ra cổng KTX. | **D6 (`Investigate Further`)** | Chủ quán cần một màn hình tập trung để nhận đơn và bấm duyệt/cập nhật trạng thái cực nhanh bằng 1 chạm mà không phải gõ phím trả lời khách. | Giao diện quản lý đơn phía Cửa hàng tối giản, dùng nút chọn nhanh ETA và nút bấm lớn chuyển trạng thái tuần tự (`SYS-01`). | **US-SH01**<br>**US-SH02**<br>**US-SH03** | **F03, F04, F08** |