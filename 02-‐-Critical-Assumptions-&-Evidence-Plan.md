# 02 - Critical Assumptions & Evidence Plan

## 1. Purpose

Trang này xác định những giả định quan trọng có thể ảnh hưởng đến tính khả thi của CampusBite và mô tả cách nhóm dự kiến kiểm chứng chúng trước khi quyết định phạm vi MVP.

Nhóm không xem các giả định dưới đây là sự thật đã được xác nhận. Các tiêu chí trong kế hoạch là tiêu chí dự kiến để đánh giá kết quả nghiên cứu, không phải kết quả nghiên cứu thực tế.

## 2. Critical Assumptions

### 2.1. Assumption A1 - Shop Willingness to Pay

**Giả định:**

Các quán ăn quanh Làng Đại học sẵn sàng trả mức phí dự kiến 1.000 VNĐ cho mỗi đơn hàng hoàn tất để sử dụng CampusBite, nếu ứng dụng giúp họ quản lý đơn hàng thuận tiện và giảm những bất tiện trong quy trình nhận đơn hiện tại.

**Why It Matters:**

Mô hình thu phí trên mỗi đơn hàng có thể trở thành nguồn doanh thu của CampusBite. Nếu các quán không chấp nhận mức phí này, nhóm cần xem xét lại mô hình kinh doanh hoặc giá trị mà ứng dụng cung cấp.

**What We Need to Learn:**

* Các quán đang tiếp nhận và quản lý đơn hàng như thế nào?
* Những vấn đề nào xuất hiện trong quy trình hiện tại?
* Các quán có sẵn sàng thử một ứng dụng mới không?
* Mức phí 1.000 VNĐ/đơn có được chấp nhận không?
* Những điều kiện nào khiến các quán đồng ý hoặc từ chối trả phí?

**Decision if the Assumption Is Not Supported:**

Nhóm sẽ xem xét điều chỉnh mức phí, thử nghiệm giai đoạn đầu miễn phí để tạo thói quen sử dụng, hoặc đánh giá lại mô hình doanh thu. Nhóm không mặc định rằng việc chuyển phí sang sinh viên sẽ phù hợp nếu chưa có bằng chứng.

### 2.2. Assumption A2 - Student Acceptance of Fixed Pickup Points

**Giả định:**

Sinh viên chấp nhận nhận đồ ăn tại các điểm giao nhận cố định và theo dõi trạng thái đơn hàng cơ bản, ngay cả khi ứng dụng chưa có bản đồ theo dõi người giao hàng theo thời gian thực, nếu trải nghiệm đặt đồ ăn vẫn thuận tiện và tổng chi phí phù hợp.

**Why It Matters:**

Theo dõi vị trí theo thời gian thực có thể làm tăng độ phức tạp của MVP. Nếu sinh viên chấp nhận điểm nhận cố định và trạng thái đơn cơ bản, nhóm có thể tập trung nguồn lực vào quy trình đặt hàng và xử lý đơn cốt lõi.

**What We Need to Learn:**

* Sinh viên có chấp nhận các điểm nhận đồ ăn cố định không?
* Những địa điểm nào thuận tiện và an toàn cho việc nhận đồ?
* Sinh viên cần biết những thông tin nào trong quá trình giao hàng?
* Trạng thái đơn hàng có đủ để họ chủ động nhận đồ không?
* Việc thiếu bản đồ theo dõi trực tiếp có khiến họ từ bỏ đơn hàng không?

**Decision if the Assumption Is Not Supported:**

Nhóm sẽ xem xét bổ sung thông tin về thời gian nhận dự kiến, thông báo trạng thái chi tiết hơn hoặc điều chỉnh cách tổ chức điểm nhận. Chỉ cân nhắc theo dõi vị trí theo thời gian thực nếu nghiên cứu cho thấy đây là nhu cầu quan trọng và nhóm có đủ nguồn lực triển khai.

### 2.3. Assumption A3 - Adoption of a Dedicated App

**Giả định:**

Sinh viên và quán ăn sẵn sàng sử dụng CampusBite thay cho hoặc song song với Facebook và Zalo nếu ứng dụng giúp tìm quán, đặt món và quản lý đơn hàng thuận tiện hơn.

**Why It Matters:**

Ngay cả khi ứng dụng có các tính năng hữu ích, CampusBite vẫn khó phát triển nếu người dùng không muốn thay đổi thói quen hiện tại. Việc thu hút cả sinh viên và quán ăn là điều cần thiết để hình thành quy trình đặt hàng có người sử dụng ở cả hai phía.

**What We Need to Learn:**

* Người dùng đang hài lòng và chưa hài lòng với quy trình hiện tại ở điểm nào?
* Những bất tiện nào đủ quan trọng để họ thử một ứng dụng mới?
* Các quán có sẵn sàng mở ứng dụng và cập nhật trạng thái đơn thường xuyên không?
* Sinh viên có thể hoàn thành quy trình đặt món mà không cần hỗ trợ trực tiếp không?
* Điều gì khiến người dùng quay lại hoặc ngừng sử dụng sau lần đầu?

**Decision if the Assumption Is Not Supported:**

Nhóm sẽ tìm hiểu nguyên nhân không sử dụng, điều chỉnh giá trị cốt lõi hoặc thu hẹp phạm vi người dùng và tính năng. Nhóm sẽ tránh mở rộng thành một nền tảng marketplace nhiều chức năng khi chưa chứng minh được nhu cầu đối với quy trình đặt hàng cốt lõi.

## 3. Prioritization of Assumptions

Nhóm ưu tiên các giả định dựa trên hai tiêu chí:

* **Importance:** Mức độ ảnh hưởng đến tính khả thi của sản phẩm nếu giả định sai.
* **Uncertainty:** Mức độ chưa chắc chắn do thiếu bằng chứng thực tế.

| Assumption                   | Importance | Uncertainty   | Priority |
| ---------------------------- | ---------- | ------------- | -------- |
| A1 - Shop Willingness to Pay | Cao        | Chưa xác định | Cao      |
| A2 - Fixed Pickup Acceptance | Cao        | Chưa xác định | Cao      |
| A3 - Dedicated App Adoption  | Rất cao    | Chưa xác định | Rất cao  |

Bảng này thể hiện đánh giá ban đầu của nhóm, không phải kết quả đo lường thực nghiệm.

**Giả định cần ưu tiên kiểm chứng:** A3 - Adoption of a Dedicated App.

Lý do: nếu sinh viên và quán ăn không có động lực sử dụng một ứng dụng riêng, các tính năng và mô hình thu phí khác sẽ khó tạo ra giá trị thực tế. Nhóm cần xác định liệu CampusBite có giải quyết một vấn đề đủ quan trọng để người dùng thay đổi hoặc bổ sung thói quen hiện tại hay không.

A1 và A2 vẫn cần được kiểm chứng song song trong các hoạt động nghiên cứu phù hợp.

## 4. Evidence Plan

### 4.1. Evidence Plan for A1 - Shop Willingness to Pay

**Research Question:**

Các quán ăn quanh Làng Đại học có sẵn sàng sử dụng CampusBite và trả 1.000 VNĐ cho mỗi đơn hàng hoàn tất hay không?

**Existing Evidence:**

Hiện tại, nhóm có hiểu biết ban đầu rằng một số quán tiếp nhận đơn qua Facebook và Zalo. Tuy nhiên, nhóm chưa có đủ bằng chứng để kết luận các quán gặp vấn đề nghiêm trọng hoặc sẵn sàng trả phí cho giải pháp mới.

**Evidence Gap:**

Chưa xác định được mức độ bất tiện của quy trình hiện tại, giá trị mà quán kỳ vọng và mức phí mà quán chấp nhận trong điều kiện sử dụng thực tế.

**Method:**

* Phỏng vấn bán cấu trúc với chủ quán hoặc người quản lý.
* Cho người tham gia trải nghiệm nguyên mẫu nhận đơn.
* Yêu cầu họ thực hiện các thao tác nhận đơn, xác nhận và cập nhật trạng thái.
* Trao đổi về mức phí 1.000 VNĐ/đơn và các điều kiện ảnh hưởng đến quyết định sử dụng.

**Participants:**

Các quán ăn quanh Làng Đại học có hoạt động kinh doanh thực tế, có khả năng tự giao hàng hoặc bố trí người giao hàng, và hiện tiếp nhận đơn qua Facebook, Zalo hoặc các kênh tương tự.

**Recruitment:**

* Đến trực tiếp các quán để xin phỏng vấn.
* Liên hệ qua trang Facebook hoặc Zalo của quán.
* Tiếp cận qua nhóm cộng đồng kinh doanh địa phương và giới thiệu từ người quen.

**Planned Evaluation Criteria:**

Giả định được xem là có tín hiệu hỗ trợ ban đầu nếu ít nhất 2/3 quán được phỏng vấn đồng ý thử nghiệm ứng dụng với mức phí dự kiến 1.000 VNĐ/đơn hoàn tất và không phát hiện trở ngại lớn trong quy trình xử lý đơn.

**Limitations:**

* Mẫu phỏng vấn nhỏ, không đại diện cho toàn bộ các quán.
* Ý định đồng ý trả phí không đảm bảo hành vi sử dụng thực tế.
* Nguyên mẫu chưa phản ánh đầy đủ điều kiện vận hành của ứng dụng hoàn chỉnh.

**Next Step if Unresolved:**

Phỏng vấn thêm quán, kiểm tra các điều kiện sử dụng và cân nhắc thử nghiệm các mức phí khác nhau.

### 4.2. Evidence Plan for A2 - Fixed Pickup Acceptance

**Research Question:**

Sinh viên có thể hoàn thành quy trình đặt món và chấp nhận nhận đồ ăn tại điểm cố định mà không cần theo dõi người giao hàng theo thời gian thực hay không?

**Existing Evidence:**

Nhóm đã xác định rằng điều kiện giao nhận trong khu vực ký túc xá có thể hạn chế việc giao hàng đến tận vị trí của sinh viên. Tuy nhiên, mức độ chấp nhận điểm nhận cố định và nhu cầu theo dõi trực tiếp chưa được xác nhận.

**Evidence Gap:**

Chưa biết sinh viên cần thông tin gì để cảm thấy đủ yên tâm về đơn hàng và việc nhận đồ ăn.

**Method:**

* Thử nghiệm khả năng sử dụng nguyên mẫu với sinh viên.
* Yêu cầu người tham gia tìm quán, chọn món, tạo đơn và chọn điểm nhận.
* Cho người tham gia theo dõi các trạng thái `Preparing → Delivering → Delivered`.
* Phỏng vấn sau thử nghiệm về mức độ dễ hiểu, thông tin còn thiếu và mức độ chấp nhận việc không có bản đồ theo dõi trực tiếp.

**Participants:**

Sinh viên học tập tại khu vực Làng Đại học, sống trong ký túc xá hoặc nhà trọ lân cận và có kinh nghiệm đặt đồ ăn giao tận nơi.

**Recruitment:**

* Tiếp cận sinh viên qua bạn bè và người quen.
* Đăng lời mời tham gia trong các nhóm sinh viên hoặc nhóm ký túc xá phù hợp.
* Nhờ người tham gia giới thiệu thêm người có đặc điểm phù hợp.

**Planned Evaluation Criteria:**

Giả định được xem là có tín hiệu hỗ trợ ban đầu nếu ít nhất 7/10 sinh viên hoàn thành quy trình đặt món trong thử nghiệm và cho biết trạng thái đơn hàng cùng điểm nhận cố định cung cấp đủ thông tin cho họ.

**Limitations:**

* Số lượng người tham gia nhỏ.
* Thử nghiệm nguyên mẫu không phản ánh đầy đủ trải nghiệm giao hàng thật.
* Kết quả có thể bị ảnh hưởng bởi bối cảnh thử nghiệm và cách hướng dẫn.

**Next Step if Unresolved:**

Bổ sung thông tin trạng thái hoặc thời gian nhận dự kiến, điều chỉnh cách trình bày điểm nhận và thử nghiệm lại.

### 4.3. Evidence Plan for A3 - Dedicated App Adoption

**Research Question:**

Sinh viên và quán ăn có sẵn sàng sử dụng CampusBite thay cho hoặc song song với Facebook và Zalo trong các đơn hàng thực tế hay không?

**Existing Evidence:**

Nhóm có định hướng rằng Facebook và Zalo đang được sử dụng để liên hệ và đặt món. Tuy nhiên, nhóm chưa có đủ dữ liệu để xác định mức độ không hài lòng với các kênh hiện tại hoặc mức độ sẵn sàng chuyển sang ứng dụng mới.

**Evidence Gap:**

Chưa xác định được động lực sử dụng, rào cản chuyển đổi và khả năng duy trì thói quen sử dụng CampusBite của cả sinh viên lẫn quán ăn.

**Method:**

* Phỏng vấn sinh viên và chủ quán về hành vi hiện tại.
* Cho sinh viên thử tìm quán và tạo đơn trên nguyên mẫu.
* Cho quán thử nhận và xử lý đơn trên nguyên mẫu.
* Nếu điều kiện cho phép, thực hiện thử nghiệm nhỏ với đơn hàng thực tế.
* Ghi nhận người dùng có hoàn thành tác vụ, gặp khó khăn ở bước nào và có quay lại sử dụng hay không.

**Participants:**

* Sinh viên tại khu vực Làng Đại học, sống trong ký túc xá hoặc nhà trọ lân cận và đã từng đặt đồ ăn qua Facebook hoặc Zalo.
* Các quán ăn trong khu vực có khả năng tự giao hàng và đang tiếp nhận đơn qua những kênh trực tuyến tương tự.

**Recruitment:**

* Mạng lưới sinh viên, bạn bè và người quen.
* Nhóm sinh viên và cộng đồng ký túc xá.
* Tiếp cận trực tiếp quán ăn hoặc qua kênh liên hệ của quán.
* Giới thiệu từ những người đã tham gia nghiên cứu.

**Planned Evaluation Criteria:**

Giả định được xem là có tín hiệu hỗ trợ ban đầu nếu thử nghiệm đạt các tiêu chí dự kiến sau:

* Có ít nhất 20 sinh viên tham gia thử nghiệm.
* Ít nhất 12/20 sinh viên thực hiện được ít nhất một đơn hàng thực tế.
* Ít nhất 2/3 số quán tham gia thực sự nhận và xử lý đơn trên CampusBite.
* Có dấu hiệu sinh viên quay lại sử dụng sau lần đầu.

Các tiêu chí trên là ngưỡng đánh giá dự kiến, không phải kết quả đã đạt được.

**Limitations:**

* Quy mô và thời gian thử nghiệm nhỏ.
* Kết quả có thể chịu ảnh hưởng bởi sự mới lạ của sản phẩm hoặc sự hỗ trợ từ nhóm phát triển.
* Một thử nghiệm ngắn chưa đủ để kết luận về khả năng duy trì người dùng lâu dài.

**Next Step if Unresolved:**

Phỏng vấn người không sử dụng hoặc bỏ dở, xác định nguyên nhân và điều chỉnh giá trị cốt lõi, quy trình hoặc phạm vi MVP trước khi thử nghiệm lại.

## 5. Research Ethics and Data Handling

Trong quá trình nghiên cứu, nhóm dự kiến:

* Giải thích mục đích nghiên cứu trước khi phỏng vấn hoặc thử nghiệm.
* Chỉ thu thập thông tin cần thiết cho mục tiêu nghiên cứu.
* Xin phép trước khi ghi âm, chụp ảnh hoặc lưu lại nội dung trao đổi.
* Không công khai thông tin cá nhân hoặc thông tin kinh doanh nhạy cảm nếu chưa được đồng ý.
* Phân biệt rõ ý kiến người tham gia, quan sát thực tế và nhận định của nhóm.
* Không trình bày các giả định hoặc tiêu chí dự kiến như kết quả nghiên cứu đã được xác nhận.

## 6. Decision Rules

Sau mỗi hoạt động nghiên cứu, nhóm sẽ đánh giá từng giả định theo bốn hướng:

| Decision            | Meaning                                                                 |
| ------------------- | ----------------------------------------------------------------------- |
| Keep                | Bằng chứng hiện có ủng hộ giả định và chưa phát hiện trở ngại lớn       |
| Revise              | Giả định có cơ sở nhưng cần điều chỉnh nội dung hoặc phạm vi            |
| Reject              | Bằng chứng cho thấy giả định không phù hợp trong bối cảnh đã nghiên cứu |
| Investigate Further | Bằng chứng chưa đủ, mâu thuẫn hoặc chưa phản ánh hành vi thực tế        |

Nhóm sẽ ghi lại bằng chứng, giới hạn của nghiên cứu và lý do ra quyết định để bảo đảm các thay đổi về sản phẩm có thể truy vết.

## 7. Current Status

**Trạng thái:** Đã xác định các giả định quan trọng và xây dựng kế hoạch kiểm chứng ban đầu.

* A1: Chưa xác nhận mức phí mà các quán chấp nhận.
* A2: Chưa xác nhận mức độ chấp nhận điểm nhận cố định và trạng thái đơn cơ bản.
* A3: Chưa xác nhận mức độ sẵn sàng sử dụng ứng dụng riêng.
* Các phương pháp nghiên cứu và tiêu chí đánh giá hiện là kế hoạch dự kiến.
* Kết quả nghiên cứu thực tế sẽ được cập nhật trong trang `03 - User & Market Research`.
* Quyết định thay đổi sản phẩm sẽ được ghi nhận trong trang `05 - Evidence Evaluation & Product Decisions`.
