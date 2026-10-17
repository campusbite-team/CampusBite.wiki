# 08 - User Stories

## 1. Overview

Trang này xác định các User Stories cho CampusBite dựa trên phạm vi MVP được đề xuất tại trang `07 - Impact-Effort Matrix & MVP Scope`.

User Stories mô tả nhu cầu của từng nhóm người dùng theo cấu trúc:

> As a [user], I want [functionality], so that [benefit].

Các User Stories giúp nhóm chuyển định hướng sản phẩm thành những yêu cầu cụ thể, có thể ưu tiên, triển khai và kiểm thử.

CampusBite có hai nhóm người dùng chính:
- **Sinh viên:** tìm quán, xem thực đơn, đặt món và theo dõi trạng thái đơn hàng.
- **Chủ/quản lý quán ăn:** quản lý thực đơn, tiếp nhận đơn và cập nhật quá trình xử lý đơn hàng.

Các User Stories trong trang này là đề xuất ban đầu. Thứ tự ưu tiên và phạm vi triển khai có thể được điều chỉnh sau khi nhóm thu thập bằng chứng từ người dùng.

---

## 2. User Story Prioritization

| Priority | Ý nghĩa |
|---|---|
| P1 - Must Have | Chức năng cốt lõi cần có để MVP thực hiện được quy trình đặt và xử lý đơn hàng. |
| P2 - Should Have | Chức năng cải thiện trải nghiệm nhưng có thể cân nhắc sau khi luồng cốt lõi hoạt động. |
| P3 - Could Have / Out of Scope | Chức năng mở rộng, chưa ưu tiên trong phạm vi MVP hiện tại. |

---

## 3. Student User Stories

| ID | User Story | Priority | Acceptance Criteria |
|---|---|---|---|
| US-ST01 | Là sinh viên, tôi muốn xem danh sách quán ăn đang tham gia CampusBite để tìm quán phù hợp với nhu cầu của mình. | P1 | Danh sách hiển thị các quán đã được đưa lên hệ thống và thông tin cơ bản của từng quán. |
| US-ST02 | Là sinh viên, tôi muốn xem thực đơn, giá và tình trạng món ăn để lựa chọn món trước khi đặt. | P1 | Sinh viên xem được tên món, giá và thông tin sẵn có về tình trạng món ăn. |
| US-ST03 | Là sinh viên, tôi muốn chọn món và số lượng để tạo đơn hàng mà không cần trao đổi thủ công qua nhiều tin nhắn. | P1 | Sinh viên chọn được món, số lượng và xem lại thông tin đơn trước khi xác nhận đặt hàng. |
| US-ST04 | Là sinh viên, tôi muốn chọn điểm nhận món phù hợp để biết mình cần đến đâu để nhận đơn. | P1 - cần kiểm chứng | Đơn hàng lưu được điểm nhận đã chọn và thông tin này được hiển thị cho sinh viên và quán. |
| US-ST05 | Là sinh viên, tôi muốn xem trạng thái đơn hàng để biết quán đã tiếp nhận và đang xử lý đơn đến đâu. | P1 - cần kiểm chứng | Sinh viên xem được trạng thái hiện tại của đơn hàng sau khi quán cập nhật. |
| US-ST06 | Là sinh viên, tôi muốn xem lại thông tin đơn hàng đã đặt để kiểm tra món, số lượng và tổng tiền. | P1 | Chi tiết đơn hiển thị đúng các món, số lượng, giá và tổng tiền theo đơn đã xác nhận. |
| US-ST07 | Là sinh viên, tôi muốn tìm kiếm hoặc lọc quán ăn để rút ngắn thời gian tìm món phù hợp. | P2 | Sinh viên có thể tìm hoặc lọc danh sách theo các tiêu chí được triển khai. |

---

## 4. Shop Owner / Manager User Stories

| ID | User Story | Priority | Acceptance Criteria |
|---|---|---|---|
| US-SH01 | Là chủ hoặc quản lý quán, tôi muốn quản lý thực đơn và giá món để thông tin trên ứng dụng phản ánh đúng hoạt động kinh doanh của quán. | P1 | Người có quyền quản lý có thể thêm, sửa hoặc cập nhật thông tin món ăn. |
| US-SH02 | Là chủ hoặc quản lý quán, tôi muốn xem các đơn hàng mới để tiếp nhận yêu cầu đặt món từ sinh viên. | P1 | Đơn hàng mới hiển thị các thông tin cần thiết như món, số lượng, thời điểm đặt và điểm nhận đã chọn. |
| US-SH03 | Là chủ hoặc quản lý quán, tôi muốn xác nhận hoặc từ chối đơn hàng để chủ động kiểm soát khả năng phục vụ. | P1 | Quán có thể cập nhật kết quả tiếp nhận và hệ thống lưu trạng thái tương ứng. |
| US-SH04 | Là chủ hoặc quản lý quán, tôi muốn cập nhật trạng thái xử lý đơn hàng để sinh viên biết tiến độ chuẩn bị món. | P1 | Quán có thể chuyển trạng thái theo quy trình được quy định và sinh viên xem được trạng thái mới. |
| US-SH05 | Là chủ hoặc quản lý quán, tôi muốn xem chi tiết từng đơn để hạn chế nhầm lẫn món, số lượng và thông tin nhận hàng. | P1 | Chi tiết đơn hàng được trình bày rõ ràng và nhất quán giữa lúc tiếp nhận và xử lý. |
| US-SH06 | Là chủ hoặc quản lý quán, tôi muốn sử dụng quy trình nhận và cập nhật đơn đơn giản để không mất quá nhiều thời gian làm quen với ứng dụng. | P1 | Người dùng thử có thể hoàn thành các thao tác chính theo hướng dẫn; thời gian và lỗi thao tác được ghi nhận trong quá trình kiểm thử. |

---

## 5. System and Access Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| US-SYS01 | Là hệ thống, tôi cần lưu thông tin đơn hàng nhất quán để sinh viên và quán cùng xem được nội dung đơn đã xác nhận. | P1 | Thông tin đơn hàng không bị thay đổi sai lệch giữa giao diện sinh viên và giao diện quán. |
| US-SYS02 | Là hệ thống, tôi cần phân biệt quyền của sinh viên và quán để mỗi nhóm chỉ thực hiện các thao tác phù hợp. | P1 - cần xác định thiết kế | Các thao tác quản lý quán không được cung cấp cho tài khoản sinh viên thông thường. |
| US-SYS03 | Là hệ thống, tôi cần lưu trạng thái đơn hàng theo quy trình thống nhất để tránh trạng thái mâu thuẫn. | P1 | Mỗi trạng thái được xác định rõ và các thao tác cập nhật tuân theo quy tắc đã thiết kế. |

Lưu ý: Cơ chế đăng nhập, phân quyền và cách lưu trữ dữ liệu sẽ được nhóm xác định trong quá trình thiết kế hệ thống. Bảng này mô tả yêu cầu mong muốn, không khẳng định rằng giải pháp kỹ thuật đã được quyết định.

---

## 6. Proposed Order Status Workflow

Quy trình trạng thái dự kiến cho MVP:

1. **Pending:** Đơn hàng đã được tạo và đang chờ quán phản hồi.
2. **Accepted:** Quán đã xác nhận đơn hàng.
3. **Preparing:** Quán đang chuẩn bị món.
4. **Ready for Pickup:** Món đã sẵn sàng để nhận.
5. **Completed:** Đơn hàng đã hoàn tất.
6. **Rejected:** Quán từ chối đơn hàng.

Các trạng thái trên là đề xuất ban đầu. Nhóm cần thống nhất quy tắc chuyển trạng thái, đặc biệt đối với trường hợp quán từ chối đơn và xác nhận đơn đã hoàn tất.

---

## 7. Out-of-Scope User Stories

Các chức năng sau chưa thuộc phạm vi MVP đề xuất:

| ID | User Story | Lý do chưa ưu tiên |
|---|---|---|
| US-OS01 | Là sinh viên, tôi muốn theo dõi vị trí shipper theo thời gian thực để biết chính xác vị trí giao hàng. | Tăng độ phức tạp của hệ thống và chưa phải yêu cầu cốt lõi đã được kiểm chứng. |
| US-OS02 | Là sinh viên, tôi muốn thanh toán trực tuyến ngay trong ứng dụng. | Cần xác định thêm phương thức thanh toán và độ phức tạp tích hợp. |
| US-OS03 | Là sinh viên, tôi muốn tích lũy điểm thưởng và sử dụng mã giảm giá. | Chưa cần thiết để kiểm chứng luồng đặt và xử lý đơn hàng cơ bản. |
| US-OS04 | Là sinh viên, tôi muốn đánh giá và nhận xét quán sau khi đặt món. | Có thể triển khai sau khi quy trình đặt hàng cốt lõi hoạt động ổn định. |

Việc đưa các chức năng này ra ngoài phạm vi MVP hiện tại không có nghĩa là CampusBite sẽ không phát triển chúng trong tương lai.

---

## 8. Traceability to Evidence and MVP

Các User Stories cần liên kết với những giả thuyết và quyết định sản phẩm liên quan để tránh phát triển tính năng chỉ dựa trên suy đoán.

| User Stories | Related Evidence | Product Decision |
|---|---|---|
| US-ST01, US-ST02 | E3 - Nhu cầu sử dụng ứng dụng để tìm và đặt món | Xác định trải nghiệm khám phá quán và thực đơn trong MVP. |
| US-ST03, US-SH02, US-SH03 | E5 - Quy trình tiếp nhận và xử lý đơn của quán | Ưu tiên luồng đặt và tiếp nhận đơn đơn giản. |
| US-ST04 | E2 - Mức độ chấp nhận điểm nhận món cố định | Tiếp tục kiểm chứng trước khi chốt phương án nhận món. |
| US-ST05, US-SH04 | E4 - Nhu cầu theo dõi trạng thái đơn hàng | Đưa chức năng trạng thái vào phạm vi dự kiến và kiểm chứng qua khảo sát hoặc thử nghiệm. |
| US-SH01, US-SH06 | E5 - Mức độ phù hợp và dễ sử dụng của quy trình dành cho quán | Ưu tiên khả năng quản lý thực đơn và thao tác xử lý đơn dễ hiểu. |
| US-SYS01, US-SYS03 | Yêu cầu nhất quán dữ liệu và quy trình xử lý đơn | Xác định quy tắc dữ liệu và trạng thái trong thiết kế hệ thống. |

**Lưu ý:** Các mã E1–E5 tham chiếu đến `05 - Evidence Evaluation & Product Decisions` và phải được cập nhật theo kết quả nghiên cứu thực tế. Khi chưa có dữ liệu, các liên kết trên thể hiện giả thuyết cần kiểm chứng, không phải bằng chứng đã xác nhận.

---

## 9. Validation Plan

Trước khi chốt User Stories cho MVP, nhóm dự kiến:

- Phỏng vấn chủ hoặc quản lý quán để kiểm tra các thao tác nhận, xác nhận và cập nhật đơn.
- Khảo sát sinh viên về nhu cầu xem trạng thái đơn và mức độ chấp nhận điểm nhận món cố định.
- Cho người dùng thử thực hiện các tác vụ chính trên prototype.
- Ghi nhận lỗi thao tác, điểm gây nhầm lẫn và phản hồi để điều chỉnh Acceptance Criteria.
- Cập nhật Priority khi có bằng chứng mới, thay vì giữ nguyên mọi yêu cầu ban đầu.
