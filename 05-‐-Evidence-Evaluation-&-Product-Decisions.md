# 05 - Evidence Evaluation & Product Decisions

## 1. Purpose

Trang này trình bày cách nhóm CampusBite đánh giá bằng chứng thu thập được từ khảo sát sinh viên, phỏng vấn cửa hàng và thử nghiệm prototype để đưa ra quyết định về sản phẩm.

Mục tiêu là bảo đảm các quyết định phát triển CampusBite có cơ sở rõ ràng, phù hợp với nhu cầu người dùng và có thể điều chỉnh khi xuất hiện bằng chứng mới.

Vì hoạt động khảo sát và nghiên cứu người dùng chưa hoàn tất, các đánh giá trong trang này hiện là khung đánh giá dự kiến. Nhóm sẽ cập nhật kết quả thực tế sau khi thu thập và phân tích dữ liệu.

## 2. Evidence Sources

Nhóm dự kiến sử dụng các nguồn bằng chứng sau:

| Nguồn bằng chứng | Thông tin cần thu thập | Mục đích |
|---|---|---|
| Khảo sát sinh viên | Kênh đặt đồ ăn, khó khăn hiện tại, nhu cầu và mức độ chấp nhận giải pháp | Xác định nhu cầu của người dùng mục tiêu |
| Phỏng vấn cửa hàng | Cách tiếp nhận đơn, quản lý đơn, vấn đề thường gặp và mức độ sẵn sàng sử dụng ứng dụng | Hiểu quy trình thực tế của cửa hàng |
| Thử nghiệm prototype | Khả năng hoàn thành tác vụ, lỗi gặp phải và phản hồi của người dùng | Đánh giá tính dễ sử dụng của giải pháp |
| Quan sát quy trình hiện tại | Các bước đặt món, xác nhận đơn, chuẩn bị và giao hoặc nhận món | Xác định điểm bất tiện trong quy trình |
| Dữ liệu thử nghiệm thực tế | Số đơn được tạo, số đơn được xử lý và mức độ quay lại sử dụng | Đánh giá khả năng vận hành của mô hình |

Nhóm cần phân biệt dữ liệu thu thập trực tiếp với nhận định hoặc giả thuyết của thành viên. Mỗi kết luận quan trọng nên có nguồn bằng chứng cụ thể.

## 3. Critical Assumptions to Evaluate

### A1. Shop Willingness to Pay

**Giả định:** Các cửa hàng mục tiêu sẵn sàng cân nhắc mức phí dự kiến 1.000 VNĐ cho mỗi đơn hoàn thành để sử dụng CampusBite.

**Bằng chứng cần có:**
- Phản hồi từ chủ cửa hàng hoặc người có quyền quyết định.
- Mức độ sẵn sàng thử nghiệm mô hình phí.
- Các điều kiện mà cửa hàng yêu cầu trước khi đồng ý.
- Kết quả sử dụng thực tế nếu nhóm triển khai thử nghiệm.

**Tiêu chí đánh giá dự kiến:**
- Tích cực: Ít nhất 2/3 cửa hàng được phỏng vấn đồng ý thử nghiệm ở mức phí dự kiến và không có trở ngại lớn về quy trình.
- Cần điều chỉnh: Cửa hàng quan tâm đến giải pháp nhưng chưa chấp nhận mức phí hoặc cần thay đổi cách vận hành.
- Chưa đủ bằng chứng: Số cửa hàng tham gia quá ít hoặc câu trả lời chưa thể hiện sự sẵn sàng thực tế.

Lưu ý: Đây là tiêu chí dự kiến của nhóm, không phải kết quả đã đạt được. Việc đồng ý trong phỏng vấn cũng chưa bảo đảm cửa hàng sẽ trả phí khi sử dụng thật.

### A2. Student Acceptance of Fixed Pickup Points

**Giả định:** Sinh viên có thể chấp nhận nhận món tại các điểm hẹn cố định nếu vị trí thuận tiện và trạng thái đơn hàng được cập nhật rõ ràng.

**Bằng chứng cần có:**
- Phản hồi về mức độ thuận tiện của điểm nhận cố định.
- Vị trí nhận món mà sinh viên ưu tiên.
- Khả năng hoàn thành tác vụ đặt món và chọn điểm nhận trên prototype.
- Các trường hợp sinh viên không thể hoặc không muốn đến điểm nhận.

**Tiêu chí đánh giá dự kiến:**
- Tích cực: Ít nhất 7/10 sinh viên thử nghiệm có thể hoàn thành tác vụ đặt món trên prototype và cho biết trạng thái đơn cùng điểm nhận là đủ đáp ứng nhu cầu trong tình huống thử nghiệm.
- Cần điều chỉnh: Sinh viên hiểu quy trình nhưng gặp khó khăn với vị trí nhận, thời gian chờ hoặc cách cập nhật trạng thái.
- Chưa đủ bằng chứng: Chưa có đủ người tham gia hoặc prototype chưa mô phỏng được quy trình cần đánh giá.

Lưu ý: Kết quả prototype chỉ phản ánh hành vi trong tình huống thử nghiệm, chưa chứng minh chắc chắn hành vi sử dụng thực tế.

### A3. Adoption of a Dedicated Application

**Giả định:** Sinh viên và cửa hàng sẵn sàng sử dụng CampusBite bên cạnh hoặc thay cho các kênh hiện có như Facebook, Zalo và nền tảng giao đồ ăn.

**Bằng chứng cần có:**
- Kênh đặt món hiện tại của sinh viên.
- Lý do người dùng muốn tiếp tục dùng công cụ hiện tại hoặc chuyển sang ứng dụng mới.
- Phản hồi của cửa hàng về việc sử dụng thêm một hệ thống.
- Kết quả sử dụng trong đợt thử nghiệm thực tế.

**Tiêu chí đánh giá dự kiến:**
- Tích cực: Có người dùng và cửa hàng thực sự tham gia thử nghiệm, đồng thời thể hiện nhu cầu tiếp tục sử dụng.
- Cần điều chỉnh: Người dùng có nhu cầu nhưng không muốn cài ứng dụng mới hoặc cửa hàng thấy quy trình mới làm tăng khối lượng công việc.
- Chưa đủ bằng chứng: Chỉ có câu trả lời thể hiện sự quan tâm nhưng chưa có hành vi sử dụng thực tế.

Đối với thử nghiệm ban đầu, nhóm dự kiến mời ít nhất 20 sinh viên; mục tiêu tham khảo là ít nhất 12/20 sinh viên đặt một đơn thực tế, ít nhất 2/3 cửa hàng tham gia thực sự xử lý đơn và có sinh viên quay lại sử dụng.

Các con số này là mục tiêu thử nghiệm dự kiến, không phải kết quả nghiên cứu. Nhóm cần ghi rõ số người được mời, số người tham gia và số người hoàn thành từng bước.

## 4. Evidence Evaluation Framework

Nhóm sử dụng bảng sau để đánh giá từng giả định sau khi có dữ liệu.

| Tiêu chí | Câu hỏi đánh giá |
|---|---|
| Relevance | Bằng chứng có trực tiếp liên quan đến giả định đang kiểm tra không? |
| Reliability | Nguồn dữ liệu có đáng tin cậy và được ghi chép rõ ràng không? |
| Sample Coverage | Số người tham gia có đủ để hỗ trợ nhận định trong phạm vi thử nghiệm không? |
| Consistency | Nhiều nguồn bằng chứng có cho kết quả tương đồng không? |
| Practical Impact | Kết quả ảnh hưởng như thế nào đến người dùng, cửa hàng hoặc phạm vi MVP? |
| Limitations | Có thiên lệch, thiếu dữ liệu hoặc điều kiện thử nghiệm nào cần lưu ý không? |

Nhóm không nên dựa vào một ý kiến riêng lẻ để kết luận về toàn bộ sinh viên hoặc cửa hàng. Khi các nguồn dữ liệu mâu thuẫn, cần ghi nhận sự khác biệt và tìm hiểu nguyên nhân thay vì bỏ qua các kết quả không phù hợp với kỳ vọng ban đầu.

## 5. Evidence Evaluation Log

Bảng này sẽ được cập nhật sau mỗi đợt khảo sát, phỏng vấn hoặc thử nghiệm.

| ID | Giả định hoặc câu hỏi | Nguồn bằng chứng | Kết quả thực tế | Đánh giá | Hành động tiếp theo |
|---|---|---|---|---|---|
| E1 | Cửa hàng chấp nhận mức phí dự kiến | Phỏng vấn cửa hàng | Chưa thu thập | Pending | Phỏng vấn và ghi nhận điều kiện chấp nhận |
| E2 | Sinh viên chấp nhận điểm nhận cố định | Khảo sát và thử nghiệm prototype | Chưa thu thập | Pending | Khảo sát nhu cầu và kiểm tra luồng đặt món |
| E3 | Người dùng sẵn sàng sử dụng ứng dụng riêng | Khảo sát và thử nghiệm thực tế | Chưa thu thập | Pending | Kiểm tra mức độ sử dụng thực tế |
| E4 | Cập nhật trạng thái đơn hàng giải quyết được một nhu cầu đáng kể | Khảo sát và thử nghiệm prototype | Chưa thu thập | Pending | Kiểm tra nhu cầu và mức độ hữu ích |
| E5 | Quy trình tiếp nhận đơn của cửa hàng đủ đơn giản | Phỏng vấn và thử nghiệm với cửa hàng | Chưa thu thập | Pending | Kiểm tra khả năng tiếp nhận và cập nhật đơn |

Không điền kết quả giả định vào cột "Kết quả thực tế". Khi có dữ liệu, nhóm cần bổ sung số liệu, trích dẫn phản hồi đã ẩn danh hoặc liên kết đến tài liệu nghiên cứu tương ứng.

## 6. Decision Rules

Sau khi xem xét bằng chứng, nhóm phân loại quyết định thành bốn loại.

### Keep

Giữ giả định hoặc hướng giải pháp khi bằng chứng phù hợp với tiêu chí đã đặt ra và không xuất hiện vấn đề nghiêm trọng chưa được giải quyết.

### Revise

Điều chỉnh giả định hoặc thiết kế khi nhu cầu có tồn tại nhưng cách giải quyết ban đầu chưa phù hợp.

Ví dụ: Sinh viên muốn đặt món trước nhưng một số điểm nhận dự kiến quá xa. Nhóm có thể nghiên cứu lại vị trí hoặc cách chọn điểm nhận.

### Reject

Loại bỏ giả định hoặc giải pháp khi bằng chứng đủ mạnh cho thấy nó không phù hợp với nhu cầu, khả năng vận hành hoặc nguồn lực của nhóm.

Việc loại bỏ cần có lý do và bằng chứng được ghi nhận.

### Investigate Further

Tiếp tục thu thập dữ liệu khi bằng chứng còn ít, không nhất quán hoặc chưa phản ánh hành vi thực tế.

Nhóm không bắt buộc phải đưa ra kết luận cuối cùng nếu dữ liệu chưa đủ.

## 7. Product Decision Log

Mọi quyết định quan trọng cần được ghi lại để theo dõi mối liên hệ giữa bằng chứng và sản phẩm.

| ID | Quyết định | Bằng chứng liên quan | Lý do | Trạng thái |
|---|---|---|---|---|
| D1 | Đưa trạng thái đơn hàng vào phạm vi MVP | E4 – Chưa có kết quả | Là hướng giải pháp dự kiến cần kiểm chứng | Tentative |
| D2 | Nghiên cứu điểm nhận cố định | E2 – Chưa có kết quả | Có thể phù hợp với bối cảnh di chuyển trong khu vực | Tentative |
| D3 | Thử nghiệm mức phí 1.000 VNĐ/đơn hoàn thành | E1 – Chưa có kết quả | Cần xác minh mức độ chấp nhận của cửa hàng | Tentative |
| D4 | Ưu tiên quy trình tiếp nhận và cập nhật đơn đơn giản | E5 – Chưa có kết quả | Cần hạn chế trở ngại khi cửa hàng sử dụng ứng dụng mới | Tentative |

Các mục trên là quyết định tạm thời phục vụ việc lập kế hoạch. Nhóm sẽ cập nhật trạng thái, lý do và bằng chứng khi nghiên cứu hoàn tất.

## 8. Traceability: Evidence to Product

CampusBite sử dụng chuỗi truy vết sau để giải thích lý do một tính năng được phát triển:

Evidence → User Need → Requirement → User Story → MVP Feature → User Flow → Development Task

Ví dụ minh họa:

- Evidence: Chờ kết quả nghiên cứu về khó khăn khi theo dõi đơn.
- User Need: Sinh viên cần biết đơn đang được xử lý đến đâu.
- Requirement: Hệ thống cần hiển thị trạng thái đơn hàng.
- User Story: As a student, I want to view my order status so that I know the progress of my order.
- MVP Feature: Order Status.
- User Flow: Đặt món → Cửa hàng xác nhận → Đang chuẩn bị → Đang giao hoặc chờ nhận → Hoàn thành.
- Development Task: Thiết kế và triển khai chức năng cập nhật trạng thái đơn hàng.

Đây chỉ là ví dụ về cách truy vết. Nhóm cần cập nhật bằng chứng thực tế và điều chỉnh các yêu cầu nếu nghiên cứu cho thấy nhu cầu khác với dự đoán ban đầu.

## 9. Limitations

Nhóm cần lưu ý các giới hạn khi diễn giải kết quả:

- Mẫu khảo sát nhỏ không đại diện cho toàn bộ sinh viên.
- Câu trả lời thể hiện ý định không đồng nghĩa với hành vi sử dụng thực tế.
- Kết quả từ prototype có thể khác với trải nghiệm khi triển khai thật.
- Ý kiến của một số cửa hàng không đại diện cho tất cả cửa hàng quanh Làng Đại học.
- Chi phí, thời gian giao nhận và mức độ hợp tác có thể thay đổi theo từng cửa hàng.
- Những thay đổi trong phạm vi sản phẩm cần được ghi nhận để bảo đảm tính nhất quán giữa các trang Wiki.

## 10. Current Status and Next Steps

**Trạng thái hiện tại:** Khung đánh giá và quy tắc ra quyết định đã được chuẩn bị; dữ liệu nghiên cứu chưa hoàn tất.

Các bước tiếp theo:

1. Hoàn thành khảo sát sinh viên.
2. Phỏng vấn các cửa hàng thuộc nhóm người dùng mục tiêu.
3. Tổng hợp dữ liệu, loại bỏ thông tin trùng lặp và ghi nhận các hạn chế.
4. Đối chiếu kết quả với các tiêu chí đã xác định.
5. Cập nhật Evidence Evaluation Log và Product Decision Log.
6. Điều chỉnh Business Canvas, MVP Scope, User Stories và User Flows nếu cần.

Nhóm sẽ chỉ đưa ra kết luận cuối cùng khi có đủ bằng chứng phù hợp với phạm vi nghiên cứu.