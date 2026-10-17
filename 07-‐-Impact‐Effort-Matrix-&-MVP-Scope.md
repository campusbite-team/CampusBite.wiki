# 07 - Impact-Effort Matrix & MVP Scope

## 1. Overview

Trang này xác định phạm vi MVP (Minimum Viable Product) của CampusBite thông qua việc đánh giá tác động dự kiến và công sức triển khai của từng chức năng.

Mục tiêu là tập trung nguồn lực vào những chức năng cốt lõi giúp sinh viên đặt món và giúp cửa hàng tiếp nhận, xử lý đơn hàng. Các chức năng mở rộng sẽ được cân nhắc dựa trên nhu cầu người dùng, mức độ phức tạp và nguồn lực của nhóm.

Các mức ưu tiên dưới đây là đánh giá ban đầu của nhóm, chưa phải kết quả kiểm chứng thực tế. Nhóm có thể điều chỉnh khi có thêm bằng chứng từ khảo sát, phỏng vấn và thử nghiệm prototype.

## 2. Prioritization Criteria

Nhóm sử dụng hai tiêu chí chính để đánh giá chức năng:

- **Impact:** Mức độ đóng góp dự kiến của chức năng đối với nhu cầu cốt lõi của sinh viên hoặc cửa hàng.
- **Effort:** Công sức dự kiến để phân tích, thiết kế, phát triển, kiểm thử và tích hợp chức năng.

Mỗi chức năng được xem xét dựa trên hai tiêu chí này. Những chức năng có tác động cao và công sức thấp được ưu tiên trước; những chức năng có tác động cao nhưng công sức lớn cần được cân nhắc kỹ về phạm vi và tính khả thi.

### Priority Groups

| Nhóm ưu tiên | Đặc điểm | Hướng xử lý |
|---|---|---|
| High Impact – Low Effort | Tác động cao, công sức thấp | Ưu tiên triển khai sớm |
| High Impact – High Effort | Tác động cao, công sức lớn | Xem xét kỹ và giới hạn phạm vi |
| Low Impact – Low Effort | Tác động thấp, công sức thấp | Thực hiện nếu còn nguồn lực |
| Low Impact – High Effort | Tác động thấp, công sức lớn | Hoãn hoặc loại khỏi MVP |

## 3. Impact-Effort Matrix

Bảng dưới đây là đánh giá sơ bộ các chức năng dự kiến của CampusBite. Mức tác động và công sức có thể thay đổi sau khi nhóm xác định chi tiết yêu cầu kỹ thuật và kết quả nghiên cứu người dùng.

| Chức năng | Impact | Effort | Ưu tiên ban đầu | Lý do |
|---|---|---|---|---|
| Xem danh sách cửa hàng | High | Low | P1 | Giúp sinh viên tìm cửa hàng để đặt món |
| Xem thực đơn và giá món | High | Low | P1 | Cung cấp thông tin cần thiết trước khi đặt |
| Tạo đơn hàng | High | Medium | P1 | Chức năng cốt lõi của nền tảng |
| Cửa hàng xem và tiếp nhận đơn | High | Medium | P1 | Giúp cửa hàng xử lý đơn trên nền tảng |
| Cửa hàng cập nhật trạng thái đơn | High | Medium | P1 | Hỗ trợ theo dõi tiến trình xử lý đơn |
| Sinh viên xem trạng thái đơn | High | Low–Medium | P1 | Giúp sinh viên biết tình trạng đơn hàng |
| Chọn điểm nhận món | Medium–High | Medium | P1 – cần xác minh | Hỗ trợ quy trình nhận món dự kiến |
| Quản lý cửa hàng và thực đơn | High | Medium | P1 | Cần có dữ liệu cửa hàng và món ăn để đặt hàng |
| Đăng nhập và phân quyền người dùng | High | Medium | P1 | Hỗ trợ phân biệt thao tác của sinh viên và cửa hàng |
| Thông báo khi trạng thái đơn thay đổi | Medium | Medium | P2 | Tăng tính thuận tiện nhưng có thể triển khai sau nếu chưa đủ nguồn lực |
| Tìm kiếm và lọc cửa hàng | Medium | Low–Medium | P2 | Cải thiện khả năng tìm món khi dữ liệu tăng |
| Đánh giá cửa hàng và món ăn | Low–Medium | Medium | P2 | Có ích về lâu dài nhưng chưa cần thiết để kiểm chứng quy trình đặt đơn |
| Theo dõi vị trí tài xế theo thời gian thực | Medium | High | P3 | Tăng độ phức tạp và chưa phải điều kiện bắt buộc của MVP |
| Thanh toán trực tuyến tích hợp | Medium | High | P3 | Có thể phát sinh yêu cầu tích hợp và xử lý giao dịch |
| Chương trình khuyến mãi và tích điểm | Low–Medium | Medium–High | P3 | Không trực tiếp giải quyết vấn đề quản lý đơn cốt lõi |

**Lưu ý:** P1 là nhóm cần ưu tiên cho MVP, P2 là nhóm có thể phát triển sau khi luồng cốt lõi hoạt động ổn định, và P3 là nhóm chưa ưu tiên. Đây là thứ tự dự kiến, không phải cam kết rằng mọi chức năng P1 đều chắc chắn được triển khai.

## 4. Proposed MVP Scope

### 4.1. Student-side Features

MVP dự kiến cung cấp cho sinh viên các chức năng:

- Xem danh sách cửa hàng đang tham gia.
- Xem thực đơn và giá món ăn.
- Chọn món và tạo đơn hàng.
- Cung cấp thông tin cần thiết cho việc nhận món.
- Theo dõi trạng thái đơn hàng.
- Xem thông tin đơn hàng đã đặt.

Các chức năng này tạo thành luồng cơ bản từ lúc tìm món đến lúc theo dõi và nhận đơn.

### 4.2. Shop-side Features

MVP dự kiến cung cấp cho cửa hàng các chức năng:

- Quản lý thông tin cửa hàng và thực đơn trong phạm vi được phân quyền.
- Xem danh sách đơn hàng mới.
- Tiếp nhận hoặc từ chối đơn.
- Cập nhật trạng thái xử lý đơn.
- Xem thông tin cần thiết để chuẩn bị và giao hoặc bàn giao món.

Các chức năng phía cửa hàng là thành phần thiết yếu của sản phẩm, vì CampusBite không chỉ phục vụ sinh viên đặt món mà còn hướng đến việc hỗ trợ cửa hàng tổ chức quy trình xử lý đơn.

### 4.3. Basic System Requirements

Ngoài các chức năng dành cho người dùng, MVP cần có những thành phần hệ thống tối thiểu:

- Phân biệt quyền truy cập và thao tác của sinh viên với cửa hàng.
- Lưu trữ thông tin cửa hàng, thực đơn và đơn hàng.
- Đảm bảo trạng thái đơn hàng được cập nhật nhất quán giữa các phía.
- Kiểm tra dữ liệu đầu vào cần thiết khi tạo và xử lý đơn.
- Hiển thị thông báo lỗi phù hợp khi thao tác thất bại.

Những yêu cầu này không nhất thiết là chức năng hiển thị độc lập, nhưng cần được tính đến khi xác định công sức triển khai MVP.

## 5. Out of Scope for the Initial MVP

Để giới hạn độ phức tạp, nhóm dự kiến chưa ưu tiên các chức năng sau trong phiên bản đầu tiên:

- Theo dõi vị trí tài xế theo thời gian thực.
- Thuật toán tối ưu tuyến đường giao hàng.
- Hệ thống khuyến mãi, tích điểm hoặc chương trình khách hàng thân thiết.
- Hệ thống đánh giá và xếp hạng nâng cao.
- Phân tích kinh doanh chuyên sâu cho cửa hàng.
- Tích hợp thanh toán trực tuyến phức tạp nếu không cần thiết cho thử nghiệm ban đầu.

Việc chưa đưa các chức năng này vào MVP không có nghĩa chúng không có giá trị. Nhóm tạm hoãn vì chúng không phải điều kiện cốt lõi để kiểm tra giả thuyết về đặt món và quản lý đơn trong phạm vi dự án hiện tại.

## 6. MVP Success Criteria

Nhóm cần đánh giá MVP dựa trên khả năng hoàn thành luồng sử dụng cốt lõi, không chỉ dựa trên số lượng chức năng đã phát triển.

Các tiêu chí dự kiến gồm:

| Tiêu chí | Cách đánh giá |
|---|---|
| Hoàn thành luồng đặt món | Sinh viên có thể chọn món và tạo đơn thành công |
| Cửa hàng xử lý được đơn | Cửa hàng có thể xem, tiếp nhận và cập nhật trạng thái đơn |
| Trạng thái nhất quán | Sinh viên nhìn thấy trạng thái tương ứng với dữ liệu đơn hàng |
| Khả năng sử dụng | Người tham gia thử nghiệm hoàn thành tác vụ mà không gặp trở ngại nghiêm trọng |
| Tính khả thi của quy trình | Nhóm có thể thực hiện một quy trình thử nghiệm từ tạo đơn đến hoàn thành đơn |
| Mức độ chấp nhận | Thu thập phản hồi của sinh viên và cửa hàng về việc tiếp tục sử dụng |

Nhóm cần xác định cách đo lường và ngưỡng đánh giá cụ thể trước khi tiến hành thử nghiệm. Không nên xem MVP thành công chỉ vì các chức năng đã chạy được về mặt kỹ thuật.

## 7. Dependencies and Constraints

Một số chức năng phụ thuộc vào các thành phần khác:

- Tạo đơn hàng phụ thuộc vào dữ liệu cửa hàng, thực đơn và giá món.
- Cửa hàng tiếp nhận đơn phụ thuộc vào khả năng lưu và truy xuất đơn hàng.
- Theo dõi trạng thái phụ thuộc vào cơ chế cập nhật trạng thái từ phía cửa hàng.
- Phân quyền phụ thuộc vào cơ chế xác thực người dùng và xác định vai trò.
- Chọn điểm nhận món phụ thuộc vào việc nhóm xác định cách tổ chức giao hoặc nhận món.

Nguồn lực của nhóm, thời gian thực hiện học phần và mức độ phức tạp kỹ thuật cũng ảnh hưởng đến phạm vi cuối cùng. Vì vậy, nhóm cần kiểm tra các phụ thuộc này khi chia chức năng thành User Stories và nhiệm vụ phát triển.

