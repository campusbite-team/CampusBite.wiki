# 01 - Project Direction & Mobile Rationale

## 1. Project Direction

### 1.1. Problem Statement

CampusBite hướng đến việc giải quyết khó khăn trong quá trình đặt và quản lý đơn hàng đồ ăn giữa sinh viên và các quán ăn tại Làng Đại học.

Theo định hướng ban đầu, sinh viên có thể đặt đồ ăn qua Facebook, Zalo hoặc liên hệ trực tiếp với quán. Các quán ăn phải tiếp nhận và xử lý đơn hàng thủ công, có thể dẫn đến tình trạng bỏ sót đơn, nhầm lẫn thông tin và mất thời gian đối soát thanh toán.

Đây là những vấn đề cần được xác minh thông qua nghiên cứu người dùng.

**Problem Statement:**

> "Sinh viên nội trú tại KTX ĐHQG (Khu A, Khu B) muốn đặt đồ ăn từ các quán bình dân lân cận với chi phí thấp, nhưng việc đặt qua tin nhắn (Zalo/Facebook) khiến thông tin đơn hàng bị phân mảnh, sinh viên không biết khi nào đồ ăn tới cổng KTX, còn chủ quán vào giờ cao điểm (11h00–13h00) dễ bị trôi tin nhắn, sót đơn và mất thời gian đối soát tiền chuyển khoản.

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
1. **Tìm quán ăn:** Tìm qua các hội nhóm Facebook Làng Đại học, Zalo hoặc lời giới thiệu từ bạn bè.
2. **Xem thực đơn:** Thực đơn trên Zalo/Facebook thường là ảnh chụp tờ giấy bị mờ, dùng ảnh minh họa AI không sát thực tế, bị trôi sâu trong các bài đăng cũ, hoặc món đã hết nhưng quán không cập nhật kịp.
3. **Gửi tin nhắn đặt món:** Phải gõ tay thủ công toàn bộ thông tin (tên món, ghi chú khẩu vị, số lượng, tòa/cổng nhận hàng, thời gian giao).
4. **Chờ quán xác nhận:** Vào giờ cao điểm, chủ quán đang bận chế biến không rảnh tay trả lời tin nhắn ngay. Sinh viên rơi vào trạng thái bị động: không biết quán đã đọc tin nhắn chưa, đơn đã được nhận hay nên hủy để tìm quán khác.
5. **Thanh toán theo phương thức được hỗ trợ:** Chuyển khoản qua số tài khoản/ảnh QR gửi trong khung chat (dễ trôi tin nhắn) hoặc chuẩn bị tiền mặt.
6. **Nhận đồ ăn tại địa điểm đã thống nhất:** Không biết chính xác khi nào đồ ăn xuất phát để chủ động đi từ phòng KTX xuống cổng, phải phụ thuộc hoàn toàn vào cuộc gọi điện thoại của người giao hàng khi họ đã đứng đợi ở cổng.

### 3.2. Shop Order Flow
1. **Tiếp nhận tin nhắn đặt món:** Nhận tin nhắn rời rạc từ nhiều tài khoản Zalo/Facebook khác nhau cùng lúc.
2. **Kiểm tra thông tin đơn hàng:** Đọc từng dòng tin nhắn một cách thủ công, tự đối chiếu trí nhớ hoặc kiểm tra thực tế xem món khách đặt còn đủ số lượng trong bếp hay không.
3. **Xác nhận hoặc trao đổi lại với khách:** Tốn thời gian nhắn tin hỏi lại khi hết món hoặc thiếu thông tin. Nếu sinh viên đang trong giờ học hoặc bận không trả lời ngay, quán bị kẹt trong việc quyết định nên đợi khách phản hồi hay ưu tiên làm đơn cho khách khác trước.
4. **Chuẩn bị đồ ăn:** Ghi nhớ hoặc chép tay ra giấy để bếp chế biến, dễ nhầm lẫn ghi chú (ví dụ: không hành, thêm cơm) khi đơn dồn.
5. **Tổ chức giao hàng và cập nhật trạng thái:** Gom các đơn cùng tòa/cổng KTX để đi giao một lượt; việc báo cho khách biết đồ ăn đang giao hoàn toàn phải nhắn tin hoặc gọi điện thủ công.
6. **Kiểm tra, đối soát thanh toán:** Khách thanh toán lộn xộn giữa tiền mặt và chuyển khoản (gửi ảnh chụp màn hình biên lai vào khung chat), dẫn đến mất nhiều thời gian kiểm tra thủ công và dễ thất thoát vào giờ cao điểm.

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
* **Mobility & Physical Context (Tính di động & Ngữ cảnh vật lý):**
  * **Đối với sinh viên:** Sinh viên liên tục di chuyển giữa giảng đường, thư viện và ký túc xá. Khi nhận đồ ăn tại cổng KTX hoặc sân tòa nhà (môi trường ngoài trời, không có Wi-Fi cố định, đang đứng chờ giữa đám đông), điện thoại thông minh kết nối 4G/5G là thiết bị duy nhất luôn ở trên tay để kiểm tra mã đơn, gọi nhanh cho người giao hàng hoặc quét mã thanh toán trong vài giây.
  * **Đối với chủ quán và người giao hàng:** Các quán ăn bình dân quanh Làng Đại học thường có không gian bếp nhỏ, nóng, nhiều dầu mỡ và không có quầy thu ngân cố định để đặt máy tính (PC/Laptop). Chủ quán cần một thiết bị nhỏ gọn đặt ngay cạnh khu vực chế biến để liếc nhìn đơn và thao tác chạm một ngón tay (single-tap) xác nhận đơn. Người giao hàng cũng bắt buộc cần thiết bị di động khi đang chạy xe ngoài đường để xem danh sách điểm giao và liên hệ sinh viên.
* **Short and Frequent Interactions (Tương tác ngắn và liên tục):** Quy trình đặt món và xử lý đơn gồm nhiều tương tác cực ngắn diễn ra nối tiếp nhau (chọn món 30 giây, bấm duyệt đơn 2 giây, bấm báo "Đang giao" 2 giây). Ứng dụng di động tối ưu hóa cho các thao tác chạm nhanh này tốt hơn việc phải mở cuộc hội thoại và gõ phím trao đổi qua lại.
* **Relevant Mobile Capabilities (Khả năng phần cứng & hệ thống của thiết bị di động):**
  * **System-level Push Notifications & Sound Alerts:** Đổ chuông báo đơn hàng mới cho chủ quán hoặc báo trạng thái "Đồ ăn sắp tới cổng" cho sinh viên ngay cả khi màn hình điện thoại đang khóa (Lock-screen) hoặc đang để trong túi quần.
  * **Deep Linking (Phone Dialer & Banking Apps):** Chạm một lần để mở thẳng trình gọi điện thoại (khi shipper tới cổng KTX ồn ào) hoặc chuyển hướng/lưu mã QR sang ứng dụng ngân hàng trên cùng thiết bị để thanh toán nhanh.

### 5.2. Why Not Web/Desktop Only (or Mobile Web)?
* **Tại sao không dùng Desktop/Web trên máy tính?** Máy tính chỉ phù hợp cho các tác vụ quản trị tĩnh (như nhập danh sách thực đơn ban đầu hoặc xem thống kê cuối ngày). Trong giờ cao điểm bán hàng (11h00–13h00) và trong lúc đi giao hàng tại cổng KTX, cả chủ quán lẫn sinh viên đều không ngồi trước máy tính.
* **Tại sao chọn Native/Cross-platform Mobile App thay vì chỉ làm Mobile Web (Web chạy trên trình duyệt điện thoại)?**
  * **Độ tin cậy của thông báo nền (Background Notifications):** Trình duyệt web trên di động (đặc biệt trên iOS hoặc các dòng máy Android có cơ chế tiết kiệm pin) thường chặn hoặc làm trễ thông báo đẩy khi người dùng đóng tab trình duyệt hoặc tắt màn hình. Với bài toán giao đồ ăn theo thời gian thực, việc trễ thông báo 5–10 phút sẽ dẫn đến sót đơn của quán hoặc sinh viên không biết để xuống cổng lấy đồ.
  * **Trải nghiệm thao tác lặp lại hàng ngày:** Ăn uống là nhu cầu diễn ra 1–2 lần mỗi ngày. Một ứng dụng cài đặt sẵn trên màn hình chính (Home screen), lưu sẵn phiên đăng nhập, tòa nhà KTX mặc định và phản hồi giao diện tức thì sẽ giảm thiểu ma sát (friction) tốt hơn nhiều so với việc phải mở trình duyệt và tải lại trang web mỗi ngày.
  * *Định hướng kết hợp:* Nhóm ưu tiên xây dựng Mobile App cho luồng vận hành cốt lõi theo thời gian thực, và có thể cân nhắc giao diện Web bổ trợ trong tương lai cho các tác vụ quản lý ít thường xuyên hơn.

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

Những câu hỏi rủi ro này là cơ sở để nhóm xác định các giả định cốt lõi và lập kế hoạch kiểm chứng ở giai đoạn tiếp theo.

## 8. Development Approach

Nhóm định hướng áp dụng Lean MVP kết hợp quy trình Agile:

1. Xác định vấn đề và giả định quan trọng.
2. Phỏng vấn người dùng và nghiên cứu giải pháp hiện có.
3. Xây dựng nguyên mẫu cho quy trình cốt lõi.
4. Kiểm tra khả năng sử dụng và mức độ chấp nhận.
5. Điều chỉnh MVP theo bằng chứng.
6. Triển khai thử nghiệm trong phạm vi phù hợp với nguồn lực nhóm.

Nhóm sẽ điều chỉnh định hướng nếu kết quả nghiên cứu không ủng hộ các giả định ban đầu.
