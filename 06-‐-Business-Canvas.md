
# 06 - Business Canvas

## 1. Overview

Business Canvas được sử dụng để mô tả mô hình kinh doanh dự kiến của CampusBite, từ giá trị dành cho sinh viên và cửa hàng đến cách tiếp cận người dùng, cấu trúc chi phí và nguồn doanh thu.

Ở giai đoạn hiện tại, Canvas thể hiện **mô hình mà nhóm đề xuất và cần kiểm chứng**, không phải một mô hình đã được xác nhận bằng dữ liệu thực tế.

## 2. Business Canvas

![Business Canvas - CampusBite](https://github.com/user-attachments/assets/0109a7fd-a4c0-4c51-b47d-731a60a47a0b)

## 3. Business Model Logic

### 3.1. Mô hình hai phía: Cửa hàng và sinh viên

CampusBite cần tạo ra giá trị cho cả cửa hàng và sinh viên. Hai nhóm này có mối quan hệ phụ thuộc lẫn nhau:

- Cửa hàng cung cấp thực đơn, tiếp nhận đơn và xử lý việc giao hoặc nhận món.
- Sinh viên tạo ra nhu cầu đặt món và là nguồn đơn hàng cho các cửa hàng.
- CampusBite đóng vai trò kết nối hai nhóm thông qua một quy trình đặt món và quản lý trạng thái đơn hàng thống nhất.

Giá trị của nền tảng không chỉ nằm ở việc giúp sinh viên tìm và đặt món, mà còn ở khả năng hỗ trợ cửa hàng tổ chức quy trình nhận đơn. Đây là điểm quan trọng vì cửa hàng vừa là bên cung cấp dịch vụ, vừa là nhóm khách hàng dự kiến trả phí cho CampusBite.

Tuy nhiên, mô hình này có một thách thức: nếu chưa có đủ cửa hàng, sinh viên sẽ có ít lựa chọn; ngược lại, nếu chưa có đủ sinh viên đặt món, cửa hàng sẽ khó nhận thấy lợi ích khi sử dụng nền tảng.

Do đó, nhóm cần kiểm chứng nhu cầu của cả hai phía và xây dựng thử nghiệm trong một phạm vi địa lý nhỏ trước khi xem xét mở rộng.

### 3.2. Lý do lựa chọn mô hình siêu cục bộ

CampusBite định hướng phục vụ sinh viên và các cửa hàng quanh Làng Đại học thay vì cạnh tranh trực tiếp trên phạm vi rộng với những nền tảng giao đồ ăn hiện có.

Phạm vi tập trung này có thể mang lại một số lợi ích:

- Giúp nhóm tiếp cận trực tiếp các cửa hàng và sinh viên để nghiên cứu, thử nghiệm và nhận phản hồi.
- Giới hạn phạm vi vận hành, phù hợp với nguồn lực của một dự án học phần.
- Tạo điều kiện để thiết kế quy trình nhận món phù hợp với môi trường ký túc xá, nhà trọ và các địa điểm quen thuộc trong khu vực.

Việc sử dụng điểm nhận món cố định cũng có thể giúp đơn giản hóa quy trình giao nhận so với việc xây dựng ngay hệ thống theo dõi tài xế theo thời gian thực.

Tuy vậy, đây là một sự đánh đổi. Điểm nhận cố định có thể làm giảm độ phức tạp khi triển khai, nhưng không thuận tiện với mọi sinh viên hoặc mọi cửa hàng. Vì thế, nhóm cần xác minh tính phù hợp của mô hình này trước khi xem đây là một lợi thế thực sự.

## 4. Revenue and Cost Feasibility

### 4.1. Phân tích mức phí dự kiến

CampusBite đề xuất thu từ cửa hàng **1.000 VNĐ cho mỗi đơn hàng hoàn thành**.

Mức phí thấp có thể giúp giảm rào cản tham gia, đặc biệt khi cửa hàng đang sử dụng các kênh như Facebook và Zalo. Tuy nhiên, cửa hàng chỉ có động lực trả phí nếu lợi ích nhận được đủ rõ ràng, chẳng hạn giảm thao tác xử lý đơn hoặc hạn chế nhầm lẫn trong quá trình tiếp nhận đơn.

Nhóm cần kiểm chứng hai vấn đề khác nhau:

1. Cửa hàng có sẵn sàng chấp nhận mức phí 1.000 VNĐ/đơn hay không?
2. Khi sử dụng thực tế, lợi ích mà CampusBite mang lại có đủ để cửa hàng tiếp tục sử dụng và trả phí hay không?

Câu trả lời cho vấn đề thứ nhất chưa đủ để khẳng định mô hình có tính khả thi lâu dài, vì ý định sử dụng có thể khác với hành vi thực tế.

### 4.2. Quy mô doanh thu minh họa

Doanh thu gộp dự kiến được tính theo công thức:

**Doanh thu gộp = Số đơn hoàn thành × Phí trên mỗi đơn**

| Số đơn hoàn thành | Doanh thu gộp ở mức 1.000 VNĐ/đơn |
|---:|---:|
| 100 đơn | 100.000 VNĐ |
| 500 đơn | 500.000 VNĐ |
| 1.000 đơn | 1.000.000 VNĐ |

Các con số trên chỉ là ví dụ để minh họa cơ chế tính phí, không phải dự báo sản lượng đơn hàng hoặc doanh thu của dự án.

Từ đó, có thể thấy mức phí thấp phù hợp để nhóm thử nghiệm khả năng chấp nhận của cửa hàng, nhưng doanh thu chỉ tăng theo số lượng đơn hoàn thành. Khi sản lượng còn thấp, nguồn thu này có thể không đủ trang trải các chi phí vận hành nếu phát sinh.

### 4.3. Khả năng trang trải chi phí

Tính khả thi tài chính không thể được đánh giá chỉ dựa trên mức phí thu từ mỗi đơn. Nhóm cần xem xét thêm:

- Chi phí hạ tầng và các dịch vụ thực sự phải thanh toán.
- Chi phí duy trì, sửa lỗi và hỗ trợ người dùng nếu có.
- Số lượng đơn hoàn thành có thể đạt được trong phạm vi thử nghiệm.
- Các chi phí phát sinh khi số lượng cửa hàng và người dùng tăng lên.

Ở giai đoạn MVP, mục tiêu trước mắt là xác minh mô hình có thể vận hành với chi phí phù hợp hay không, thay vì mặc định rằng CampusBite đã có khả năng tự duy trì tài chính.

## 5. Marketplace Adoption Risk

Một rủi ro quan trọng của CampusBite là nền tảng cần thu hút đồng thời cửa hàng và sinh viên.

### Rủi ro từ phía cửa hàng

Cửa hàng có thể không muốn thay đổi thói quen nhận đơn hiện tại hoặc không muốn sử dụng thêm một công cụ quản lý. Nếu quy trình trên ứng dụng phức tạp hơn cách làm hiện tại, lợi ích dự kiến sẽ khó thuyết phục cửa hàng tham gia.

### Rủi ro từ phía sinh viên

Sinh viên có thể tiếp tục đặt món qua các kênh quen thuộc nếu CampusBite chưa có đủ cửa hàng, thực đơn hoặc thông tin cần thiết. Nếu ứng dụng không mang lại lợi ích rõ ràng so với quy trình hiện tại, người dùng có thể không quay lại sau lần thử đầu tiên.

### Hướng tiếp cận giảm rủi ro

Thay vì triển khai trên phạm vi rộng ngay từ đầu, nhóm nên thử nghiệm trong một khu vực nhỏ với một số cửa hàng sẵn sàng tham gia. Cách tiếp cận này giúp nhóm quan sát toàn bộ quy trình từ lúc sinh viên tạo đơn đến khi đơn được hoàn thành.

Thử nghiệm cần đánh giá cả khả năng sử dụng của ứng dụng lẫn mức độ sẵn sàng tiếp tục sử dụng của hai nhóm. Việc có người đăng ký hoặc hoàn thành một đơn thử nghiệm chưa đồng nghĩa với việc mô hình đã được xác nhận.

## 6. Strategic Trade-offs

CampusBite cần ưu tiên những quyết định phù hợp với mục tiêu và nguồn lực của dự án.

| Quyết định | Lợi ích kỳ vọng | Đánh đổi hoặc rủi ro |
|---|---|---|
| Tập trung vào Làng Đại học | Dễ tiếp cận người dùng và giới hạn phạm vi thử nghiệm | Quy mô người dùng ban đầu nhỏ |
| Sử dụng điểm nhận cố định | Đơn giản hóa quy trình giao nhận | Không phù hợp với mọi vị trí và nhu cầu |
| Ưu tiên quy trình đặt và quản lý đơn cơ bản | Giảm độ phức tạp phát triển | Chưa cung cấp đầy đủ tiện ích như các nền tảng lớn |
| Thu phí thấp trên mỗi đơn hoàn thành | Có thể giảm rào cản tham gia của cửa hàng | Doanh thu trên mỗi đơn thấp |
| Thử nghiệm với số lượng cửa hàng giới hạn | Dễ theo dõi vấn đề và điều chỉnh | Kết quả ban đầu chưa đại diện cho thị trường rộng hơn |

Những lựa chọn trên phản ánh định hướng phát triển một sản phẩm có phạm vi hẹp, có thể kiểm thử và phù hợp với nguồn lực của nhóm. Chúng không mặc nhiên chứng minh rằng CampusBite có lợi thế cạnh tranh; điều đó phụ thuộc vào kết quả kiểm chứng sau này.

## 7. Assumptions to Validate

Canvas hiện tại vẫn dựa trên một số giả định quan trọng.

| Giả định | Bằng chứng cần thu thập | Ảnh hưởng nếu không được xác nhận |
|---|---|---|
| Cửa hàng thấy đủ giá trị để sử dụng CampusBite | Phỏng vấn, thử nghiệm tiếp nhận đơn và phản hồi sau sử dụng | Cần đơn giản hóa quy trình hoặc xem xét lại giá trị dành cho cửa hàng |
| Cửa hàng chấp nhận phí 1.000 VNĐ/đơn hoàn thành | Trao đổi trực tiếp và thử nghiệm với mức phí được nêu rõ | Cần điều chỉnh mô hình thu phí hoặc giá trị cung cấp |
| Sinh viên chấp nhận điểm nhận món cố định | Khảo sát nhu cầu, thử nghiệm luồng đặt món và quan sát quá trình nhận món | Cần xem xét lại cách tổ chức giao nhận |
| Sinh viên có lý do để chọn CampusBite thay cho kênh quen thuộc | Phản hồi khi sử dụng thử, số đơn thực tế và tỷ lệ quay lại | Cần cải thiện giá trị sản phẩm hoặc kênh tiếp cận |
| Doanh thu có thể phù hợp với chi phí vận hành | Số liệu đơn hoàn thành và chi phí thực tế | Cần thu hẹp chi phí hoặc điều chỉnh mô hình |

Các nội dung trong bảng là những điểm cần nghiên cứu, không phải kết quả đã được xác nhận. Nhóm sẽ sử dụng bằng chứng thu được để cập nhật Canvas và ghi lại lý do của các thay đổi quan trọng.

