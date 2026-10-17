# 08 - User Stories

## 1. Overview

Trang này xác định các User Stories quan trọng cho MVP của CampusBite, dựa trên phạm vi đề xuất tại trang `07 - Impact-Effort Matrix & MVP Scope`.

User Stories mô tả mục tiêu và giá trị mà người dùng mong muốn đạt được, theo cấu trúc:

> As a [user], I want to [goal], so that [value].

CampusBite có hai nhóm người dùng chính:

- **Sinh viên:** tìm cửa hàng, xem thực đơn, đặt món và theo dõi trạng thái đơn hàng.
- **Chủ hoặc quản lý cửa hàng:** tiếp nhận đơn, kiểm tra thông tin và cập nhật tiến trình xử lý đơn hàng.

Các User Stories được đề xuất dựa trên bằng chứng khảo sát hiện có, định hướng sản phẩm và những giả thuyết cần kiểm chứng. Mức ưu tiên có thể thay đổi sau khi nhóm phỏng vấn cửa hàng, thử nghiệm prototype và đánh giá tính khả thi kỹ thuật.

## 2. User Story Prioritization

| Priority | Ý nghĩa |
|---|---|
| P1 – Must Have | Cần thiết để hoàn thành luồng giá trị cốt lõi của MVP. |
| P2 – Should Have | Có ích nhưng có thể giới hạn hoặc hoãn mà không làm mất luồng cốt lõi. |
| P3 – Could Have / Out of Scope | Chưa triển khai trong MVP ban đầu. |

Mức ưu tiên thể hiện quyết định phạm vi hiện tại, không phải mức độ quan trọng tuyệt đối đối với mọi người dùng.

## 3. Student User Stories

| ID | User Story | Priority | Acceptance Criteria |
|---|---|---|---|
| US-ST01 | Là sinh viên, tôi muốn xem các cửa hàng đang tham gia CampusBite để tìm nơi phù hợp với nhu cầu đặt món của mình. | P1 | Danh sách hiển thị các cửa hàng đang được cung cấp trên hệ thống cùng thông tin cơ bản cần thiết để lựa chọn. |
| US-ST02 | Là sinh viên, tôi muốn xem thực đơn và giá món ăn để lựa chọn món phù hợp trước khi đặt. | P1 | Sinh viên xem được tên món, giá và thông tin tình trạng món nếu dữ liệu này được cung cấp. |
| US-ST03 | Là sinh viên, tôi muốn chọn món và số lượng rồi xác nhận đơn hàng để đặt món mà không phải trao đổi từng thông tin qua nhiều tin nhắn. | P1 | Sinh viên chọn được món, số lượng, xem lại chi tiết và tổng tiền trước khi gửi đơn. Hệ thống thông báo khi tạo đơn thành công hoặc thất bại. |
| US-ST04 | Là sinh viên, tôi muốn cung cấp thông tin nhận món khi đặt hàng để biết đơn sẽ được bàn giao ở đâu hoặc theo cách nào. | P1 – cần xác minh quy trình | Đơn hàng lưu thông tin nhận món đã chọn hoặc cung cấp. Thông tin này được hiển thị cho cả sinh viên và cửa hàng. |
| US-ST05 | Là sinh viên, tôi muốn biết đơn hàng đang ở trạng thái nào để chủ động theo dõi việc xử lý đơn. | P1 | Sinh viên xem được trạng thái hiện tại tương ứng với trạng thái do cửa hàng cập nhật. |
| US-ST06 | Là sinh viên, tôi muốn xem lại chi tiết đơn đã đặt để kiểm tra món, số lượng, giá và thông tin nhận món. | P1 | Chi tiết đơn phản ánh đúng nội dung đã được ghi nhận khi đặt hàng; các thông tin quan trọng không bị thay đổi ngoài quy tắc đã thiết kế. |

**Cơ sở ưu tiên:** Khảo sát 12 sinh viên thuộc nhóm mục tiêu cho thấy 8/12 không biết trạng thái đơn, 6/12 gặp khó khăn khi theo dõi đơn và 9/12 không biết chính xác thời gian món đến. Đây là bằng chứng ban đầu hỗ trợ ưu tiên trạng thái đơn và thông tin đơn hàng, nhưng chưa xác nhận rằng các chức năng đề xuất đã giải quyết triệt để những vấn đề này.

## 4. Shop Owner / Manager User Stories

| ID | User Story | Priority | Acceptance Criteria |
|---|---|---|---|
| US-SH01 | Là chủ hoặc quản lý cửa hàng, tôi muốn xem các đơn hàng mới tại một nơi để tiếp nhận yêu cầu đặt món mà không phải tìm kiếm thông tin qua nhiều kênh. | P1 | Cửa hàng xem được danh sách đơn mới thuộc phạm vi quản lý, cùng các thông tin cần thiết để xử lý. |
| US-SH02 | Là chủ hoặc quản lý cửa hàng, tôi muốn xem chi tiết từng đơn để chuẩn bị đúng món, số lượng và thông tin bàn giao. | P1 | Chi tiết đơn hiển thị nhất quán các món, số lượng và thông tin nhận món cần thiết. |
| US-SH03 | Là chủ hoặc quản lý cửa hàng, tôi muốn xác nhận hoặc từ chối đơn để phản hồi yêu cầu đặt món phù hợp với khả năng phục vụ của quán. | P1 | Cửa hàng có thể xác nhận hoặc từ chối đơn đang chờ xử lý; kết quả được lưu và phản ánh đúng trên phía sinh viên. |
| US-SH04 | Là chủ hoặc quản lý cửa hàng, tôi muốn cập nhật trạng thái xử lý đơn để sinh viên biết tiến trình chuẩn bị và bàn giao món. | P1 | Cửa hàng chỉ thực hiện được các chuyển trạng thái hợp lệ; trạng thái mới được lưu và hiển thị cho sinh viên. |
| US-SH05 | Là chủ hoặc quản lý cửa hàng, tôi muốn sử dụng quy trình xử lý đơn đơn giản để tiếp nhận và cập nhật đơn mà không mất quá nhiều thời gian làm quen. | P1 – giả thuyết cần kiểm chứng | Người tham gia thử nghiệm có thể thực hiện các thao tác chính theo kịch bản; nhóm ghi nhận lỗi, điểm gây nhầm lẫn và nhu cầu trợ giúp. |

**Cơ sở ưu tiên:** Các chức năng phía cửa hàng là điều kiện để kiểm chứng định hướng số hóa quy trình xử lý đơn của CampusBite. Tuy nhiên, nhóm chưa có dữ liệu trực tiếp từ chủ hoặc quản lý cửa hàng, nên nhu cầu thực tế và mức độ dễ sử dụng vẫn là các giả thuyết cần kiểm chứng.

## 5. System Requirements Supporting the User Stories

Các yêu cầu dưới đây hỗ trợ thực hiện User Stories. Chúng không thay thế User Stories và không được xem là giá trị độc lập mà người dùng trực tiếp tìm kiếm.

| ID | System Requirement | Stories liên quan | Acceptance Criteria |
|---|---|---|---|
| SYS01 | Lưu trữ và truy xuất dữ liệu đơn hàng nhất quán. | US-ST03, US-ST06, US-SH01, US-SH02 | Nội dung đơn được hiển thị nhất quán trên hai phía trong các trường hợp kiểm thử đã xác định. |
| SYS02 | Phân biệt quyền truy cập của sinh viên và cửa hàng. | US-ST03, US-SH01, US-SH03, US-SH04 | Tài khoản sinh viên không thể thực hiện các thao tác chỉ dành cho cửa hàng. |
| SYS03 | Quy định các trạng thái và chuyển trạng thái hợp lệ. | US-ST05, US-SH03, US-SH04 | Hệ thống từ chối các chuyển trạng thái không hợp lệ theo quy tắc đã thiết kế. |
| SYS04 | Kiểm tra dữ liệu bắt buộc và xử lý lỗi cơ bản. | US-ST03, US-SH03 | Hệ thống không tạo đơn khi thiếu thông tin bắt buộc và cung cấp phản hồi phù hợp khi thao tác thất bại. |

Cơ chế xác thực, phân quyền, lưu trữ dữ liệu và đồng bộ trạng thái sẽ được xác định trong giai đoạn thiết kế. Bảng này mô tả kết quả hệ thống cần bảo đảm, không khẳng định nhóm đã chọn một công nghệ hoặc kiến trúc cụ thể.

## 6. Proposed Order Status Workflow

Để hỗ trợ US-ST05 và US-SH03–US-SH04, nhóm đề xuất quy trình trạng thái đơn cơ bản:

1. **Pending:** Đơn đã được tạo và đang chờ cửa hàng phản hồi.
2. **Accepted:** Cửa hàng đã xác nhận đơn.
3. **Preparing:** Cửa hàng đang chuẩn bị món.
4. **Ready for Pickup / Handover:** Món đã sẵn sàng để bàn giao theo phương án nhận món đã thống nhất.
5. **Completed:** Đơn đã được xác nhận hoàn tất.
6. **Rejected:** Cửa hàng từ chối đơn khi đơn còn ở trạng thái chờ xử lý.

Các quy tắc cần thống nhất trước khi triển khai:

- Chỉ đơn ở trạng thái `Pending` mới được xác nhận hoặc từ chối.
- Đơn bị từ chối không tiếp tục chuyển sang các trạng thái chuẩn bị hoặc hoàn tất.
- Chỉ những trạng thái được cho phép mới có thể chuyển tiếp sang trạng thái tiếp theo.
- Cần xác định ai xác nhận đơn hoàn tất và xử lý trường hợp bàn giao không thành công.

Đây là quy trình đề xuất cho MVP. Nhóm cần kiểm tra tính phù hợp của nó với quy trình thực tế của cửa hàng và phương án giao/nhận món.

## 7. Out-of-Scope User Stories

Các User Stories sau chưa thuộc phạm vi MVP ban đầu:

| ID | User Story | Lý do chưa ưu tiên |
|---|---|---|
| US-OS01 | Là sinh viên, tôi muốn theo dõi vị trí tài xế theo thời gian thực để biết vị trí giao hàng. | Tăng độ phức tạp triển khai; khảo sát hiện tại chưa chứng minh rằng có thể bỏ qua nhu cầu này đối với mọi người dùng. |
| US-OS02 | Là sinh viên, tôi muốn thanh toán trực tuyến trong ứng dụng để hoàn tất thanh toán ngay khi đặt món. | Cần xác định phương thức thanh toán, yêu cầu tích hợp và quy trình xử lý giao dịch. |
| US-OS03 | Là sinh viên, tôi muốn sử dụng mã giảm giá hoặc tích điểm để tiết kiệm chi phí. | Chưa cần thiết để kiểm chứng luồng đặt và xử lý đơn cơ bản. |
| US-OS04 | Là sinh viên, tôi muốn đánh giá và nhận xét cửa hàng sau khi đặt món để hỗ trợ người dùng khác lựa chọn. | Có thể xem xét sau khi quy trình cốt lõi hoạt động và có đủ dữ liệu sử dụng. |
| US-OS05 | Là chủ cửa hàng, tôi muốn xem báo cáo doanh thu và phân tích kinh doanh nâng cao để đánh giá hoạt động bán hàng. | Không phải điều kiện bắt buộc để kiểm chứng quy trình tiếp nhận và xử lý đơn trong phạm vi hiện tại. |

Việc hoãn các User Stories này là quyết định giới hạn phạm vi, không phải kết luận rằng chúng không có giá trị đối với sản phẩm về lâu dài.

## 8. Traceability: Evidence → User Need → Requirement → User Story → MVP Feature

Các User Stories cần có cơ sở rõ ràng để tránh phát triển tính năng chỉ vì nhóm cho rằng tính năng đó hữu ích.

| Evidence / Hypothesis | User Need | Requirement | User Story | MVP Feature |
|---|---|---|---|---|
| 8/12 sinh viên thuộc nhóm mục tiêu cho biết họ không biết trạng thái đơn; 6/12 gặp khó khăn khi theo dõi đơn. | Sinh viên cần biết đơn đang được xử lý đến đâu. | Cửa hàng cập nhật trạng thái hợp lệ và sinh viên xem được trạng thái hiện tại. | US-ST05, US-SH04 | Cập nhật và xem trạng thái đơn. |
| 9/12 sinh viên không biết chính xác thời gian món đến. | Sinh viên cần thông tin rõ ràng hơn về tiến trình đơn, dù chưa chắc cần bản đồ tài xế trực tiếp. | Cung cấp trạng thái đơn dễ hiểu và xác định thông tin nhận món. | US-ST04, US-ST05 | Thông tin nhận món và trạng thái đơn; cần kiểm chứng thêm về mức độ đáp ứng nhu cầu. |
| 6/12 chọn Facebook là một trong các kênh đặt đồ ăn hiện tại; 5/12 cho biết gặp khó khăn khi chờ quán phản hồi. | Sinh viên cần một quy trình đặt món có thông tin rõ ràng và ít phụ thuộc vào trao đổi thủ công. | Hiển thị thực đơn, cho phép tạo đơn và lưu thông tin đơn tập trung. | US-ST01, US-ST02, US-ST03 | Danh sách cửa hàng, thực đơn và tạo đơn. |
| Giả thuyết: cửa hàng có thể gặp khó khăn khi tiếp nhận đơn từ nhiều kênh. Chưa có bằng chứng trực tiếp từ cửa hàng. | Cửa hàng có thể cần một nơi tập trung để xem và xử lý đơn. | Cửa hàng xem, xác nhận hoặc từ chối đơn và cập nhật trạng thái. | US-SH01, US-SH02, US-SH03, US-SH04 | Giao diện tiếp nhận và xử lý đơn; cần kiểm chứng bằng phỏng vấn hoặc thử nghiệm. |
| Giả thuyết: điểm nhận cố định có thể phù hợp với sinh viên và cửa hàng. Chưa được xác minh trực tiếp. | Hai phía cần thống nhất cách bàn giao món. | Đơn lưu và hiển thị thông tin nhận món. | US-ST04, US-SH02 | Cung cấp thông tin nhận món với phạm vi giới hạn. |
| Yêu cầu sản phẩm: dữ liệu đơn và trạng thái cần nhất quán giữa hai phía. | Sinh viên và cửa hàng cần làm việc trên cùng thông tin đơn. | Lưu trữ dữ liệu đơn, phân quyền và kiểm soát chuyển trạng thái. | US-ST03, US-ST05, US-SH01, US-SH04 | Các thành phần hệ thống hỗ trợ luồng đặt và xử lý đơn. |

Các kết quả trên dựa trên khảo sát sinh viên với mẫu nhỏ và các giả thuyết thiết kế. Chúng chưa chứng minh khả năng chấp nhận sản phẩm trong thực tế hoặc nhu cầu của cửa hàng.

Đối với giả thuyết về phí 1.000đ/đơn, nhóm chưa tạo User Story thu phí trong MVP vì chưa có bằng chứng từ cửa hàng xác nhận mức phí này. Đây là giả thuyết mô hình kinh doanh cần kiểm chứng riêng, không phải chức năng cốt lõi bắt buộc để hoàn thành luồng đặt và xử lý đơn.

## 9. Validation Plan

Trước khi chốt User Stories và Acceptance Criteria, nhóm dự kiến:

- **Phỏng vấn cửa hàng:** xác minh quy trình nhận đơn hiện tại, vấn đề thường gặp, cách xác nhận đơn và nhu cầu quản lý trạng thái.
- **Kiểm tra phương án nhận món:** xác minh liệu điểm nhận cố định có khả thi với sinh viên và cửa hàng hay cần một phương án khác.
- **Thử nghiệm prototype:** yêu cầu sinh viên tìm món, tạo đơn và xem trạng thái; yêu cầu cửa hàng tiếp nhận, xác nhận và cập nhật trạng thái đơn.
- **Ghi nhận kết quả:** quan sát tỷ lệ hoàn thành tác vụ, lỗi thao tác, nhu cầu trợ giúp và phản hồi sau thử nghiệm.
- **Điều chỉnh phạm vi:** cập nhật Priority và Acceptance Criteria dựa trên kết quả, thay vì mặc định tất cả User Stories ban đầu đều cần triển khai.

Các hoạt động này chưa được xem là đã hoàn thành cho đến khi nhóm có dữ liệu và ghi nhận kết quả thực tế.