# 02 - Critical Assumptions & Evidence Plan

## 1. Purpose
Trang này xác định những giả định quan trọng có thể ảnh hưởng đến tính khả thi của CampusBite và mô tả kế hoạch kiểm chứng chúng trước khi quyết định phạm vi MVP.

Nhóm không xem các giả định dưới đây là sự thật đã được xác nhận. Các phương pháp và tiêu chí trong trang này là kế hoạch định hướng để thu thập và đánh giá bằng chứng thực tế ở giai đoạn nghiên cứu người dùng.

---

## 2. Critical Assumptions

### 2.1. Assumption A1 - Shop Willingness to Pay
* **Giả định:** Các quán ăn quanh Làng Đại học sẵn sàng trả mức phí dự kiến **1.000 VNĐ cho mỗi đơn hàng hoàn tất** để sử dụng CampusBite, nếu ứng dụng giúp họ gom đơn tập trung, giảm sót đơn và đối soát thanh toán thuận tiện hơn so với nhận đơn thủ công qua Zalo/Facebook.
* **Why It Matters:** Mô hình thu phí 1.000 VNĐ/đơn hoàn tất là nguồn doanh thu cốt lõi dự kiến của CampusBite. Nếu các quán ăn bình dân (vốn có biên lợi nhuận mỏng) từ chối mức phí này, nhóm buộc phải thay đổi mô hình doanh thu hoặc điều chỉnh lại giá trị cốt lõi cung cấp cho quán.
* **What We Need to Learn:**
  * Các quán đang tiếp nhận, ghi chép và quản lý đơn hàng qua Zalo/Facebook như thế nào vào giờ cao điểm?
  * Tần suất xảy ra các vấn đề như trôi tin nhắn, sót đơn, nhầm món hoặc mất thời gian kiểm tra biên lai chuyển khoản là bao nhiêu?
  * Các quán từng sử dụng các ứng dụng giao đồ ăn lớn (GrabFood, ShopeeFood) chưa và thái độ của họ đối với việc trả phí hoa hồng như thế nào?
  * Mức phí cố định 1.000 VNĐ/đơn hoàn tất có được chủ quán chấp nhận không, và đi kèm điều kiện gì?
* **Decision if the Assumption Is Not Supported:** Nhóm sẽ xem xét miễn phí giai đoạn đầu để xây dựng thói quen sử dụng, chuyển sang thu phí theo gói cố định hàng tháng khi đạt lượng đơn nhất định, hoặc điều chỉnh lại mô hình kinh doanh. Nhóm không mặc định chuyển khoản phí này sang sinh viên nếu chưa có bằng chứng ủng hộ.

### 2.2. Assumption A2 - Student Acceptance of Fixed Pickup Points
* **Giả định:** Sinh viên chấp nhận nhận đồ ăn tại **các điểm giao nhận cố định** (cổng KTX, sảnh tòa nhà) và theo dõi tiến độ qua **các mốc trạng thái đơn hàng cơ bản**, ngay cả khi ứng dụng không có bản đồ GPS theo dõi vị trí người giao hàng theo thời gian thực, miễn là chi phí hợp lý và biết được thời gian nhận đồ dự kiến.
* **Why It Matters:** Việc xây dựng tính năng định vị GPS thời gian thực (real-time tracking) đòi hỏi nỗ lực kỹ thuật lớn, tiêu tốn pin và buộc người giao hàng của quán phải bật định vị liên tục. Nếu sinh viên chấp nhận điểm hẹn cố định kèm trạng thái đơn theo mốc, nhóm có thể giữ cho MVP gọn nhẹ, khả thi và phù hợp với quy định cấm xe lạ vào sâu trong KTX.
* **What We Need to Learn:**
  * Hiện tại sinh viên đang nhận đồ ăn ở đâu và gặp bất tiện gì khi chờ người giao hàng gọi điện ở cổng KTX?
  * Những địa điểm cố định nào quanh KTX/nhà trọ là thuận tiện và quen thuộc nhất để nhận đồ ăn?
  * Sinh viên thực sự cần thông tin gì trong lúc chờ đợi để chủ động đi từ phòng xuống cổng nhận đồ mà không phải đứng đợi lâu?
  * Việc không có bản đồ theo dõi di chuyển trực tiếp của người giao hàng có phải là rào cản khiến họ từ bỏ đặt món không?
* **Decision if the Assumption Is Not Supported:** Nhóm sẽ bổ sung cơ chế hiển thị khung giờ giao dự kiến (Estimated Time of Arrival - ETA), thêm trạng thái thông báo nhắc nhở trước khi đồ ăn tới cổng 3–5 phút, hoặc chuẩn hóa lại danh sách điểm hẹn rõ ràng hơn thay vì lập tức phức tạp hóa MVP bằng bản đồ GPS.

### 2.3. Assumption A3 - Adoption of a Dedicated App
* **Giả định:** Sinh viên và các quán ăn địa phương có đủ động lực để cài đặt và sử dụng ứng dụng CampusBite thay thế (hoặc dùng song song) với thói quen nhắn tin qua Facebook và Zalo hiện tại.
* **Why It Matters:** Đây là giả định nền tảng nhất. Dù quy trình đặt hàng hay mô hình phí có hợp lý đến đâu, sản phẩm vẫn sẽ thất bại nếu cả hai phía (sinh viên và chủ quán) cảm thấy quy trình chat Zalo/Facebook cũ đã "đủ dùng" và ngại cài thêm một ứng dụng mới hoặc ngại thao tác cập nhật trạng thái đơn.
* **What We Need to Learn:**
  * Những điểm bất tiện lớn nhất (pain points) mà sinh viên và chủ quán vừa trải qua trong những lần đặt/nhận đơn gần đây qua Zalo/Facebook là gì?
  * Những bất tiện đó có xảy ra thường xuyên đến mức tạo ra nhu cầu cần một công cụ chuyên biệt không?
  * Rào cản lớn nhất khiến chủ quán ngại bấm xác nhận/cập nhật đơn trên ứng dụng trong giờ cao điểm (11h00–13h00) là gì?
  * Lợi ích tối thiểu nào (về giá cả, tốc độ xác nhận, sự rõ ràng của thực đơn) sẽ thuyết phục sinh viên tải và mở ứng dụng?
* **Decision if the Assumption Is Not Supported:** Nhóm sẽ phân tích sâu nguyên nhân gây cản trở ở từng phía để tối giản hóa tối đa thao tác trên ứng dụng (ví dụ: giảm số bước bấm cho chủ quán), hoặc thu hẹp phạm vi giải quyết vào đúng nhóm quán có lượng đơn giao KTX lớn nhất thay vì làm một nền tảng dàn trải.

---

## 3. Prioritization of Assumptions

Nhóm đánh giá và sắp xếp thứ tự ưu tiên kiểm chứng các giả định dựa trên hai tiêu chí:
* **Importance:** Mức độ ảnh hưởng đến sự sống còn và hướng đi của sản phẩm nếu giả định bị sai.
* **Uncertainty:** Mức độ thiếu hụt bằng chứng thực tế ở thời điểm hiện tại.

| Assumption | Importance | Uncertainty | Priority |
| :--- | :--- | :--- | :--- |
| **A1 - Shop Willingness to Pay** | Cao | Cao | **Cao (Số 2)** |
| **A2 - Fixed Pickup Acceptance** | Cao | Trung bình – Cao | **Cao (Số 3)** |
| **A3 - Dedicated App Adoption** | Rất cao | Rất cao | **Rất cao (Số 1 - Ưu tiên nhất)** |

**Giả định trọng tâm cần ưu tiên kiểm chứng trước nhất: A3 - Adoption of a Dedicated App.**
* **Lý do lựa chọn:** A3 là giả định "sống còn" (make-or-break) của toàn bộ dự án. Nếu sinh viên và quán ăn không nhận thấy nỗi đau đủ lớn ở quy trình nhắn tin Zalo/Facebook hiện tại và không có động lực chuyển sang sử dụng một ứng dụng riêng, thì cả cơ chế chọn điểm nhận hàng cố định (A2) lẫn mô hình thu phí 1.000 VNĐ/đơn (A1) đều không còn ý nghĩa. Do đó, nhóm đặt A3 làm trọng tâm xuyên suốt trong quá trình khảo sát và phỏng vấn, đồng thời kết hợp thu thập dữ liệu để kiểm chứng A1 và A2 trong cùng đợt nghiên cứu thực địa.

---

## 4. Evidence Plan

### 4.1. Evidence Plan for A3 - Dedicated App Adoption (Primary Focus)
* **Exact Claim Investigated:** Sinh viên và quán ăn tại Làng Đại học gặp bất tiện đủ lớn khi đặt/nhận đơn qua Zalo, Facebook và sẵn sàng chuyển sang sử dụng ứng dụng chuyên biệt CampusBite.
* **Why It Matters:** Quyết định trực tiếp việc có nên xây dựng luồng tương tác hai chiều (Student App – Shop App) hay phải thay đổi hoàn toàn cách tiếp cận bài toán.
* **Existing Evidence:** Quan sát ban đầu cho thấy nhiều sinh viên đặt cơm qua tin nhắn Zalo/Facebook và các hội nhóm KTX, nhưng nhóm chưa có số liệu cụ thể về mức độ hài lòng hay tần suất gặp sự cố của họ.
* **What Remains Uncertain:** Chưa rõ tần suất xảy ra lỗi (trôi tin nhắn, hết món, chờ đợi lâu) có đủ lớn để vượt qua sự ngại thay đổi thói quen của cả sinh viên và chủ quán hay không.
* **Research Question:** Những bất tiện thực tế nào trong quy trình đặt/nhận đơn qua mạng xã hội đang gây khó khăn cho sinh viên và chủ quán, và điều kiện nào khiến họ chấp nhận sử dụng CampusBite?
* **Selected Research Method:** Kết hợp **Khảo sát trực tuyến (Survey)** với sinh viên để đo lường tần suất hành vi/vấn đề trên diện rộng, và **Phỏng vấn bán cấu trúc kết hợp quan sát thực tế (Contextual Interview & Observation)** tại các quán ăn quanh Làng Đại học để hiểu sâu quy trình vận hành giờ cao điểm.
* **Participants / Sources:**
  * Sinh viên đang sinh sống tại KTX ĐHQG (Khu A, Khu B) hoặc nhà trọ lân cận, có đặt đồ ăn giao tận nơi.
  * Chủ quán hoặc người trực tiếp quản lý đơn hàng tại các quán cơm, quán ăn bình dân quanh khu vực Làng Đại học đang nhận đơn qua Zalo/Facebook.
* **Evaluation Criteria:**
  * **What evidence would support the assumption (Ủng hộ):** Đa số sinh viên khảo sát (từ 60% trở lên) và phần lớn chủ quán phỏng vấn xác nhận thường xuyên gặp bất tiện với cách nhắn tin thủ công (chờ phản hồi lâu, menu không cập nhật, sót đơn, rối loạn lúc đối soát) VÀ bày tỏ sự sẵn sàng sử dụng ứng dụng chuẩn hóa nếu giữ nguyên mức giá bán tại quán.
  * **What evidence would challenge the assumption (Bác bỏ):** Phần lớn sinh viên và chủ quán cho biết việc nhắn tin qua Zalo/Facebook hiện tại hoàn toàn trơn tru, không có nhu cầu tách riêng kênh đặt đồ ăn, hoặc chủ quán khẳng định không thể thao tác trên ứng dụng trong giờ bán hàng.
  * **What result would leave the question unresolved (Chưa thể kết luận):** Sinh viên rất hào hứng muốn dùng ứng dụng để tìm quán và đặt món, nhưng phía chủ quán lại ngần ngại không muốn thay đổi cách nhận đơn (hoặc ngược lại), dẫn đến lệch pha giữa hai nhóm người dùng trên nền tảng.

---

### 4.2. Evidence Plan for A1 - Shop Willingness to Pay
* **Exact Claim Investigated:** Các quán ăn địa phương quanh Làng Đại học sẵn sàng trả mức phí cố định 1.000 VNĐ cho mỗi đơn hàng hoàn tất qua CampusBite.
* **Why It Matters:** Kiểm chứng tính khả thi của mô hình doanh thu (Revenue Stream) và định vị lợi thế chi phí thấp so với mức chiết khấu 20–30% của các nền tảng giao đồ ăn lớn.
* **Existing Evidence:** Nhiều quán ăn nhỏ quanh Làng Đại học không xuất hiện trên các ứng dụng lớn hoặc bán giá trên ứng dụng cao hơn giá tại quán do gánh nặng chiết khấu.
* **What Remains Uncertain:** Chưa biết biên lợi nhuận mỗi phần ăn sinh viên (25.000 – 35.000 VNĐ) có cho phép chủ quán chi trả 1.000 VNĐ/đơn hay không, và họ đặt ra điều kiện gì trước khi đồng ý trả phí.
* **Research Question:** Chủ quán đánh giá như thế nào về mức phí 1.000 VNĐ/đơn hoàn tất so với giá trị quản lý đơn mà CampusBite mang lại, và những rào cản nào khiến họ từ chối trả phí?
* **Selected Research Method:** **Phỏng vấn sâu bán cấu trúc (Semi-structured Interview)** trực tiếp với chủ quán ngoài khung giờ cao điểm, tập trung hỏi về chi phí/hành vi hiện tại và phản ứng trước kịch bản thu phí của CampusBite.
* **Participants / Sources:** Chủ các quán ăn quanh Làng Đại học có tự tổ chức giao hàng cho sinh viên.
* **Evaluation Criteria:**
  * **What evidence would support the assumption (Ủng hộ):** Ít nhất 2/3 số quán được phỏng vấn đánh giá mức phí 1.000 VNĐ/đơn hoàn tất là hợp lý, không làm ảnh hưởng đến giá bán cho sinh viên và sẵn sàng chi trả khi có đơn hàng thực tế từ hệ thống.
  * **What evidence would challenge the assumption (Bác bỏ):** Đa số các quán từ chối trả bất kỳ khoản phí nào trên mỗi đơn hàng (chỉ chấp nhận dùng miễn phí hoàn toàn) hoặc cho biết sẽ cộng thẳng khoản phí đó vào giá món ăn của sinh viên.
  * **What result would leave the question unresolved (Chưa thể kết luận):** Chủ quán cho rằng mức phí 1.000 VNĐ/đơn là rẻ và có thể chấp nhận được về mặt con số, nhưng yêu cầu phải được dùng thử miễn phí trong một khoảng thời gian để kiểm chứng lượng đơn hàng thật trước khi cam kết trả tiền.

---

### 4.3. Evidence Plan for A2 - Fixed Pickup Acceptance
* **Exact Claim Investigated:** Sinh viên chấp nhận nhận đồ ăn tại các điểm giao nhận cố định (cổng KTX/sảnh tòa nhà) và theo dõi đơn qua các mốc trạng thái cơ bản mà không cần bản đồ GPS theo dõi người giao hàng theo thời gian thực.
* **Why It Matters:** Giúp xác định phạm vi kỹ thuật của MVP, tránh việc đầu tư nguồn lực vào tính năng bản đồ định vị phức tạp nếu các mốc trạng thái đơn và điểm hẹn cố định đã giải quyết đúng nhu cầu thực tế.
* **Existing Evidence:** Nội quy KTX ĐHQG không cho phép người lạ và xe giao hàng chạy vào tận phòng; sinh viên vốn đã có thói quen xuống cổng hoặc chân tòa nhà để lấy đồ ăn/hàng hóa.
* **What Remains Uncertain:** Chưa rõ nếu thiếu bản đồ GPS trực tiếp, chỉ dựa vào trạng thái đơn (`Preparing → Delivering → Completed`), sinh viên có cảm thấy bị động hoặc lo lắng khi canh thời gian xuống cổng nhận đồ hay không.
* **Research Question:** Sinh viên cần những thông tin cụ thể nào trong quá trình chờ giao hàng để cảm thấy yên tâm nhận đồ tại điểm hẹn cố định mà không cần theo dõi vị trí GPS trực tiếp?
* **Selected Research Method:** **Khảo sát định lượng kết hợp câu hỏi tình huống (Survey & Scenario-based Questions)** với sinh viên về thói quen nhận hàng tại KTX và mức độ ưu tiên thông tin khi theo dõi đơn hàng.
* **Participants / Sources:** Sinh viên đang ở tại KTX (Khu A, Khu B) và khu trọ quanh Làng Đại học có thói quen đặt đồ ăn giao tới nơi ở.
* **Evaluation Criteria:**
  * **What evidence would support the assumption (Ủng hộ):** Từ 70% sinh viên trở lên đồng ý rằng việc chọn điểm nhận cố định là thuận tiện VÀ việc nhận thông báo theo mốc trạng thái đơn là đủ để họ chủ động xuống lấy đồ mà không bắt buộc phải có bản đồ GPS thời gian thực.
  * **What evidence would challenge the assumption (Bác bỏ):** Đa số sinh viên cho rằng việc không nhìn thấy vị trí di chuyển trực tiếp của shipper trên bản đồ khiến họ không thể canh giờ xuống cổng và sẽ không sử dụng ứng dụng.
  * **What result would leave the question unresolved (Chưa thể kết luận):** Sinh viên hoàn toàn đồng ý với điểm nhận cố định và không đòi hỏi phải có bản đồ GPS, nhưng phản hồi rằng các trạng thái cơ bản là chưa đủ rõ ràng — yêu cầu phải có thêm **thời gian giao dự kiến (ETA)** hoặc **thông báo báo trước vài phút khi shipper sắp tới cổng**.

---

## 5. Research Ethics and Data Handling
Trong quá trình thu thập dữ liệu, nhóm tuân thủ các nguyên tắc sau:
* Giải thích rõ mục đích học tập và nghiên cứu của môn học trước khi tiến hành khảo sát hoặc phỏng vấn.
* Chỉ thu thập những thông tin phục vụ trực tiếp cho việc tìm hiểu hành vi đặt/xử lý đơn hàng.
* Xin phép sự đồng ý của người tham gia trước khi ghi chép, chụp ảnh hiện trường hoặc lưu trữ thông tin.
* Bảo mật thông tin cá nhân của sinh viên và các số liệu kinh doanh nhạy cảm của quán ăn.
* Phân biệt minh bạch giữa: (1) hành vi người dùng đã làm trong quá khứ, (2) ý định họ nói sẽ làm trong tương lai, (3) quan sát trực tiếp của nhóm, và (4) nhận định chủ quan của nhóm phát triển.

---

## 6. Decision Rules
Sau khi thu thập bằng chứng ở giai đoạn nghiên cứu, nhóm sẽ đối chiếu kết quả thực tế với các tiêu chí trên để ra một trong bốn quyết định cho từng giả định:

| Decision | Meaning |
| :--- | :--- |
| **Keep** | Bằng chứng thực tế ủng hộ mạnh mẽ giả định; giữ nguyên định hướng để đưa vào thiết kế MVP. |
| **Revise** | Giả định có cơ sở đúng một phần nhưng phát sinh điều kiện mới hoặc điểm nghẽn phụ; giữ định hướng chung nhưng phải điều chỉnh lại tính năng, quy trình hoặc mô hình. |
| **Reject** | Bằng chứng thực tế bác bỏ giả định; loại bỏ tính năng hoặc thay đổi hướng tiếp cận. |
| **Investigate Further** | Bằng chứng thu được còn mâu thuẫn, mẫu chưa đủ đại diện hoặc chỉ mới dừng ở lời hứa tương lai; cần kiểm chứng thêm ở giai đoạn tiếp theo. |