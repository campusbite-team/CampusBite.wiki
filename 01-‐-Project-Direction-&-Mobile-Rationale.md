# 01 - Project Direction & Mobile Rationale

## 1. Project Direction

### 1.1. Problem Statement

CampusBite hướng đến việc giải quyết khó khăn trong quá trình đặt và quản lý đơn hàng đồ ăn giữa sinh viên và các quán ăn tại Làng Đại học.

Theo định hướng ban đầu, sinh viên có thể đặt đồ ăn qua Facebook, Zalo hoặc liên hệ trực tiếp với quán. Các quán ăn phải tiếp nhận và xử lý đơn hàng thủ công, có thể dẫn đến tình trạng bỏ sót đơn, nhầm lẫn thông tin và mất thời gian đối soát thanh toán.

Đây là những vấn đề cần được xác minh thông qua nghiên cứu người dùng.

**Problem Statement:**

> CampusBite là nền tảng đặt và giao đồ ăn cục bộ kết nối trực tiếp sinh viên và quán ăn tại Làng Đại học, hướng đến việc giảm sự phụ thuộc vào các nền tảng trung gian có thu phí hoa hồng và chuẩn hóa quy trình xử lý đơn hàng thủ công qua mạng xã hội.

## 2. Target Users

### 2.1. Students

- Sinh viên học tập tại khu vực Làng Đại học.
- Sinh viên sống trong ký túc xá hoặc nhà trọ lân cận.
- Có nhu cầu đặt đồ ăn thuận tiện với mức giá phù hợp.
- Có thể đặt món cá nhân hoặc đặt chung với bạn cùng phòng.
- Cần biết trạng thái đơn hàng và địa điểm nhận đồ ăn.

### 2.2. Local Food Shops

- Các quán ăn quanh Làng Đại học.
- Có khả năng tự giao đồ ăn hoặc bố trí người giao hàng.
- Có thể tiếp nhận đơn qua Facebook, Zalo hoặc các kênh trực tuyến khác.
- Cần quản lý thực đơn, đơn hàng, trạng thái giao hàng và thanh toán.

Các mô tả trên là chân dung người dùng ban đầu, chưa phải kết quả nghiên cứu đã được xác nhận.

## 3. Current User Behavior

### 3.1. Student Order Flow

1. Tìm quán ăn.
2. Xem thực đơn.
3. Gửi tin nhắn đặt món.
4. Chờ quán xác nhận.
5. Thanh toán theo phương thức được hỗ trợ.
6. Nhận đồ ăn tại địa điểm đã thống nhất.

### 3.2. Shop Order Flow

1. Tiếp nhận tin nhắn đặt món.
2. Kiểm tra thông tin đơn hàng.
3. Xác nhận hoặc trao đổi lại với khách.
4. Chuẩn bị đồ ăn.
5. Tổ chức giao hàng và cập nhật trạng thái.
6. Kiểm tra, đối soát thanh toán.

**Các vấn đề cần kiểm chứng:**

- Sinh viên có gặp khó khăn khi tìm quán và theo dõi đơn hàng không?
- Quán ăn có thường xuyên bỏ sót đơn hoặc nhầm thông tin không?
- Người dùng có sẵn sàng chuyển sang một ứng dụng mới không?

## 4. Proposed Solution

CampusBite được đề xuất là ứng dụng di động giúp sinh viên tìm quán, đặt đồ ăn và theo dõi trạng thái đơn hàng; đồng thời giúp quán tiếp nhận và xử lý đơn tập trung.

Các tính năng đang được cân nhắc:

- Xem danh sách quán và thực đơn.
- Chọn món và tạo đơn hàng.
- Chọn điểm nhận đồ ăn cố định.
- Hiển thị mã QR phục vụ chuyển khoản ngân hàng.
- Nhận và xác nhận đơn hàng.
- Cập nhật trạng thái: Preparing → Delivering → Completed.

Đây là định hướng ban đầu. Phạm vi MVP sẽ được điều chỉnh theo kết quả nghiên cứu và khả năng triển khai.

## 5. Mobile Product Rationale

### 5.1. Why Mobile?

**Mobility:** Sinh viên thường di chuyển giữa giảng đường, ký túc xá và khu vực ăn uống. Chủ quán cũng cần xử lý đơn trong khi chuẩn bị món.

**Context of Use:** Người dùng cần thực hiện các thao tác ngắn như đặt món, xác nhận đơn và kiểm tra trạng thái mà không phải liên tục trao đổi qua tin nhắn.

**Mobile Capabilities:**

- Push notifications: thông báo đơn hàng và cập nhật trạng thái.
- QR code: hỗ trợ tạo thông tin chuyển khoản.
- Phone dialer deep link: mở ứng dụng gọi điện để liên hệ nhanh.
- Lock-screen notifications: hiển thị thông tin cập nhật nếu thiết bị hỗ trợ.

### 5.2. Why Not Web/Desktop Only?

Website hoặc máy tính có thể phù hợp với các tác vụ quản lý thực đơn và xem báo cáo. Tuy nhiên, ứng dụng di động phù hợp với định hướng hỗ trợ các thao tác nhanh của sinh viên và chủ quán trong quá trình đặt, xác nhận và giao nhận đồ ăn.

Nhóm có thể cân nhắc nền tảng web bổ trợ trong tương lai nếu nghiên cứu cho thấy nhu cầu thực tế. Hiện tại, phát triển một nền tảng di động trước có thể giúp nhóm tập trung nguồn lực vào quy trình cốt lõi.

### 5.3. Mobile Limitations and Constraints

- Thông báo có thể bị tắt hoặc không đến ngay khi thiết bị mất kết nối.
- Khả năng tương thích khác nhau giữa các thiết bị và hệ điều hành.
- QR chuyển khoản không tự động đồng nghĩa với xác nhận thanh toán; cần đánh giá cơ chế kiểm tra giao dịch.
- Theo dõi vị trí theo thời gian thực có thể làm tăng độ phức tạp.
- Một số khu vực ký túc xá có thể hạn chế xe giao hàng đi sâu vào bên trong.

Vì vậy, nhóm dự kiến ưu tiên các điểm nhận đồ ăn cố định thay vì phụ thuộc hoàn toàn vào định vị và theo dõi người giao hàng trực tiếp.

## 6. Product Scope Direction

### 6.1. Core Features Under Consideration

| Nhóm tính năng | Mục đích |
|---|---|
| Khám phá quán | Giúp sinh viên tìm quán và xem thực đơn |
| Đặt hàng | Chuẩn hóa thông tin món và đơn hàng |
| Quản lý đơn | Giúp quán xử lý đơn tập trung |
| Theo dõi đơn | Hiển thị tiến trình xử lý đơn hàng |
| Thanh toán | Hỗ trợ cung cấp thông tin chuyển khoản |

### 6.2. Potential Extensions

- Group Order: hỗ trợ đặt món theo nhóm.
- Shop Map: hiển thị vị trí và thông tin quán.
- Shop Reports: thống kê đơn hàng và doanh thu.
- Enhanced Notifications: bổ sung thông tin thời gian nhận dự kiến.

Các tính năng mở rộng chưa được xác định là một phần của MVP.

## 7. Key Risks and Open Questions

1. Các quán có sẵn sàng sử dụng thêm một ứng dụng không?
2. Các quán có chấp nhận mức phí dự kiến 1.000 VNĐ cho mỗi đơn hoàn tất không?
3. Sinh viên có chấp nhận nhận đồ ăn tại điểm cố định mà không cần theo dõi người giao hàng theo thời gian thực không?
4. Người dùng có tiếp tục sử dụng ứng dụng sau lần trải nghiệm đầu tiên không?
5. Nhóm có thể xác minh thanh toán đủ tin cậy bằng phương thức đã chọn không?

Những câu hỏi này sẽ được nghiên cứu trước khi chốt phạm vi MVP.

## 8. Development Approach

Nhóm định hướng áp dụng Lean MVP kết hợp quy trình Agile:

1. Xác định vấn đề và giả định quan trọng.
2. Phỏng vấn người dùng và nghiên cứu giải pháp hiện có.
3. Xây dựng nguyên mẫu cho quy trình cốt lõi.
4. Kiểm tra khả năng sử dụng và mức độ chấp nhận.
5. Điều chỉnh MVP theo bằng chứng.
6. Triển khai thử nghiệm trong phạm vi phù hợp với nguồn lực nhóm.

Nhóm sẽ điều chỉnh định hướng nếu kết quả nghiên cứu không ủng hộ các giả định ban đầu.

## 9. Current Status

**Trạng thái:** Đang xác định định hướng sản phẩm và chuẩn bị kiểm chứng giả định.

- Đã xác định hai nhóm người dùng mục tiêu ban đầu.
- Đã đề xuất vấn đề và hướng giải pháp.
- Đã xác định lý do ưu tiên thiết bị di động.
- Đã xác định một số câu hỏi cần nghiên cứu.
- Chưa xác nhận các giả định bằng kết quả nghiên cứu.
- Chưa chốt toàn bộ tính năng MVP.