# 04 - Existing Solutions & Alternatives

## 1. Overview

CampusBite hướng đến việc kết nối sinh viên với các cửa hàng đồ ăn quanh Làng Đại học, đồng thời hỗ trợ cửa hàng tiếp nhận và quản lý đơn hàng thuận tiện hơn.

Để xác định cơ hội phát triển sản phẩm, nhóm phân tích những giải pháp sinh viên có thể sử dụng để đặt món và những cách cửa hàng có thể tiếp nhận đơn hiện nay. Mục tiêu không phải chứng minh CampusBite tốt hơn mọi giải pháp khác, mà là tìm hiểu:

- Những nhu cầu nào đã được các giải pháp hiện có đáp ứng tốt.
- Những bất tiện nào vẫn có thể xuất hiện trong quá trình đặt và xử lý đơn.
- Những nhóm người dùng hoặc tình huống nào chưa được phục vụ phù hợp.
- CampusBite có thể tạo ra giá trị khác biệt nào trong phạm vi một sản phẩm MVP.

Phân tích bao gồm sáu phương án: nền tảng giao đồ ăn trực tuyến, Facebook, Zalo, gọi điện trực tiếp, mua hàng tại cửa hàng và CampusBite.

**Phạm vi bằng chứng:** Khảo sát sinh viên của nhóm đã cung cấp thông tin ban đầu về kênh đặt đồ ăn và những khó khăn được người tham gia tự báo cáo. Tuy nhiên, nhóm chưa có dữ liệu phỏng vấn trực tiếp từ cửa hàng để xác nhận quy trình quản lý đơn, mức độ xảy ra sai sót hoặc khả năng chấp nhận một ứng dụng mới. Vì vậy, các nhận định chưa được kiểm chứng được trình bày dưới dạng vấn đề cần tiếp tục nghiên cứu, không phải kết luận chắc chắn.

## 2. Current Solution Landscape

### 2.1. Online Food Delivery Platforms

**Ví dụ:** GrabFood, ShopeeFood.

**Cách giải pháp hoạt động**

Người dùng tìm kiếm cửa hàng, xem thực đơn, đặt món và theo dõi quá trình xử lý hoặc giao hàng trong ứng dụng. Tùy nền tảng, đơn hàng và thanh toán có thể được quản lý trong cùng một hệ thống.

**Điểm mạnh**

- Tập trung nhiều cửa hàng và món ăn, giúp người dùng dễ khám phá lựa chọn.
- Cung cấp quy trình đặt hàng tương đối rõ ràng.
- Có thể hỗ trợ theo dõi trạng thái giao hàng, đánh giá cửa hàng và khuyến mãi.
- Giảm nhu cầu trao đổi thủ công giữa người mua và cửa hàng đối với những thao tác đã được hệ thống hóa.

**Hạn chế hoặc vấn đề cần xác minh**

- Tổng số tiền phải trả có thể thay đổi theo phí giao hàng, phí dịch vụ, khuyến mãi và điều kiện đơn hàng.
- Không phải mọi cửa hàng địa phương đều có mặt trên các nền tảng.
- Chi phí và điều kiện tham gia có thể ảnh hưởng đến quyết định của cửa hàng.
- Quy trình giao hàng tiêu chuẩn chưa chắc phù hợp với mọi điểm nhận trong khuôn viên trường hoặc khu ký túc xá.

Các nhận định trên là đặc điểm cần xem xét của nhóm giải pháp này, không phải kết quả so sánh chi phí trực tiếp giữa các nền tảng và CampusBite.

**Nhu cầu đã được đáp ứng**

Những nền tảng này đã giải quyết khá nhiều nhu cầu về tìm kiếm món ăn, đặt hàng có cấu trúc và cập nhật thông tin giao hàng. Vì vậy, CampusBite không nên cố gắng sao chép toàn bộ hệ thống chức năng của một nền tảng giao đồ ăn lớn.

**Cơ hội cho CampusBite**

Tập trung vào các cửa hàng địa phương quanh Làng Đại học và một quy trình đặt món phù hợp với bối cảnh sinh viên. Nhóm cần kiểm chứng liệu việc tập trung vào khu vực hẹp và quy trình đơn giản hơn có đem lại giá trị đủ lớn để người dùng cân nhắc sử dụng một ứng dụng mới hay không.

### 2.2. Facebook: Fanpages, Posts and Community Groups

**Cách giải pháp hoạt động**

Sinh viên tìm cửa hàng thông qua Fanpage, bài đăng hoặc nhóm cộng đồng; sau đó xem thông tin món ăn và trao đổi với người bán qua tin nhắn hoặc bình luận.

**Điểm mạnh**

- Người dùng và cửa hàng có thể đã quen thuộc với nền tảng.
- Cửa hàng có thể đăng hình ảnh, thực đơn, giá bán và chương trình khuyến mãi.
- Người mua và người bán có thể trao đổi trực tiếp để làm rõ yêu cầu.
- Cửa hàng có thể tiếp cận khách hàng mà không cần xây dựng ứng dụng đặt món riêng.

**Hạn chế hoặc vấn đề cần xác minh**

- Thực đơn và giá bán có thể nằm trong nhiều bài đăng khác nhau.
- Thông tin đặt hàng có thể phải được tổng hợp thủ công từ các cuộc hội thoại.
- Khi số lượng tin nhắn tăng, việc tìm lại thông tin của một đơn hàng có thể mất thời gian.
- Khách hàng có thể cần chủ động nhắn tin để hỏi về tình trạng đơn nếu cửa hàng không có quy trình cập nhật rõ ràng.

Các hạn chế trên có thể phụ thuộc vào cách từng cửa hàng tổ chức hoạt động bán hàng; không nên mặc định rằng mọi cửa hàng sử dụng Facebook đều gặp các vấn đề này.

**Bằng chứng từ khảo sát sinh viên**

Trong 12 phản hồi thuộc nhóm sinh viên mục tiêu của khảo sát CampusBite, có 6 người chọn Facebook là một trong những kênh đặt đồ ăn hiện sử dụng. Đây là câu hỏi có thể chọn nhiều đáp án, nên số lượt chọn giữa các kênh không loại trừ lẫn nhau.

Kết quả này cho thấy Facebook là một phương án có liên quan đến hành vi của nhóm người tham gia khảo sát. Tuy nhiên, dữ liệu chưa cho biết có bao nhiêu cửa hàng sử dụng Facebook làm kênh nhận đơn chính hoặc bao nhiêu đơn bị bỏ sót do cách quản lý tin nhắn.

**Nhu cầu đã được đáp ứng**

Facebook hỗ trợ việc khám phá cửa hàng, xem nội dung bán hàng và trao đổi trực tiếp. Đây là những chức năng CampusBite cần cân nhắc trước khi đề xuất một quy trình thay thế.

**Cơ hội cho CampusBite**

Tổ chức thực đơn, thông tin đơn hàng và trạng thái xử lý trong một quy trình thống nhất. Giá trị cần kiểm chứng không phải là “có thêm một nơi để xem món ăn”, mà là liệu việc quản lý đơn tập trung có giảm được thao tác thủ công và giúp khách hàng nắm bắt tình trạng đơn tốt hơn hay không.

### 2.3. Zalo: Direct Messaging and Shop Communication

**Cách giải pháp hoạt động**

Người mua liên hệ với cửa hàng qua tin nhắn cá nhân, nhóm hoặc công cụ dành cho cửa hàng nếu được sử dụng. Hai bên có thể trao đổi về món ăn, số lượng, địa chỉ và thời gian nhận hàng.

**Điểm mạnh**

- Hỗ trợ trao đổi trực tiếp và làm rõ yêu cầu đặt món.
- Có thể gửi hình ảnh, thông tin món ăn và địa điểm nhận hàng.
- Người dùng có thể tiếp tục sử dụng một công cụ liên lạc quen thuộc.
- Không nhất thiết phải cài đặt thêm một ứng dụng đặt đồ ăn riêng.

**Hạn chế hoặc vấn đề cần xác minh**

- Thông tin đơn hàng có thể phân tán trong nhiều cuộc hội thoại.
- Việc theo dõi và tổng hợp đơn có thể cần thao tác thủ công nếu cửa hàng chưa có công cụ quản lý phù hợp.
- Khách hàng có thể khó xem lại lịch sử hoặc trạng thái từng đơn nếu thông tin chưa được tổ chức rõ ràng.
- Trải nghiệm phụ thuộc vào cách mỗi cửa hàng sử dụng và quản lý Zalo.

**Bằng chứng từ khảo sát sinh viên**

Có 2/12 sinh viên thuộc nhóm mục tiêu chọn Zalo là một kênh đặt đồ ăn hiện sử dụng. Ngoài ra, 3/12 người chọn nhắn tin trực tiếp cho cửa hàng; hai lựa chọn này được khảo sát như những phương án riêng biệt nên không thể cộng lại để suy ra số người dùng duy nhất nếu chưa đối chiếu từng phản hồi.

Kết quả cho thấy hình thức trao đổi trực tiếp qua tin nhắn vẫn có mặt trong hành vi của người tham gia. Tuy nhiên, khảo sát sinh viên không đủ để xác định Zalo phổ biến đến mức nào ở phía cửa hàng hoặc liệu công cụ này có gây khó khăn trong quản lý đơn.

**Nhu cầu đã được đáp ứng**

Zalo hỗ trợ liên lạc trực tiếp và giải quyết những tình huống cần xác nhận hoặc điều chỉnh yêu cầu đặt món.

**Cơ hội cho CampusBite**

Cung cấp một quy trình tiếp nhận và cập nhật đơn có cấu trúc, đồng thời cân nhắc duy trì kênh liên hệ bổ sung khi cần. Nhóm cần tìm hiểu liệu cửa hàng có thấy giá trị của việc quản lý đơn trong ứng dụng đủ lớn để thay đổi hoặc bổ sung quy trình hiện tại hay không.

### 2.4. Direct Phone Calls

**Cách giải pháp hoạt động**

Sinh viên gọi điện cho cửa hàng để hỏi món, xác nhận giá, đặt hàng và thỏa thuận cách nhận món.

**Điểm mạnh**

- Có thể trao đổi nhanh đối với đơn hàng đơn giản.
- Người mua có thể hỏi ngay về tình trạng món, thời gian chuẩn bị hoặc các yêu cầu đặc biệt.
- Không cần tạo tài khoản trên một nền tảng mới.
- Phù hợp khi hai bên cần làm rõ thông tin mà tin nhắn khó diễn đạt.

**Hạn chế hoặc vấn đề cần xác minh**

- Người mua và người bán có thể phải trao đổi lại nếu thông tin chưa rõ.
- Nội dung cuộc gọi không tự động trở thành bản ghi đơn hàng có cấu trúc.
- Cửa hàng có thể gặp khó khăn khi phải xử lý nhiều cuộc gọi trong thời gian bận.
- Người mua không có giao diện trực quan để xem lại toàn bộ thực đơn và các lựa chọn của đơn hàng, trừ khi cửa hàng cung cấp thêm phương tiện khác.

**Bằng chứng từ khảo sát sinh viên**

Có 1/12 sinh viên thuộc nhóm mục tiêu chọn gọi điện trực tiếp cho cửa hàng là một kênh đặt đồ ăn hiện sử dụng. Mẫu khảo sát còn nhỏ, do đó không thể kết luận rằng hình thức gọi điện ít phổ biến trong toàn bộ sinh viên tại Làng Đại học.

**Nhu cầu đã được đáp ứng**

Gọi điện phù hợp với trao đổi nhanh và xử lý những yêu cầu cần làm rõ trực tiếp.

**Cơ hội cho CampusBite**

Hỗ trợ xem thực đơn, gửi thông tin đơn hàng và theo dõi trạng thái mà không cần gọi điện để hỏi từng bước. Tuy vậy, gọi điện vẫn có thể được giữ lại như một phương án liên hệ bổ sung thay vì bị loại bỏ hoàn toàn.

### 2.5. Buying Food In Person

**Cách giải pháp hoạt động**

Sinh viên đến cửa hàng, xem món, đặt mua và nhận thức ăn trực tiếp.

**Điểm mạnh**

- Người mua có thể quan sát món ăn được trưng bày và hỏi trực tiếp người bán.
- Không cần dùng nền tảng trung gian để đặt hàng.
- Có thể thuận tiện khi cửa hàng ở gần và người mua chủ động về thời gian.
- Phù hợp với nhu cầu mua món ngay tại cửa hàng.

**Hạn chế hoặc vấn đề cần xác minh**

- Người mua cần dành thời gian di chuyển đến cửa hàng.
- Có thể phải chờ khi cửa hàng đông khách hoặc món chưa sẵn sàng.
- Việc đến mua trực tiếp có thể kém thuận tiện khi lịch học sát nhau.
- Người mua không thể chủ động đặt món trước nếu cửa hàng không hỗ trợ hình thức này.

**Bằng chứng hiện có**

Khảo sát hiện tại tập trung vào thói quen đặt đồ ăn và các kênh đặt hàng. Chưa có đủ dữ liệu để xác định tần suất sinh viên chọn đến mua trực tiếp, thời gian họ dành cho việc này hoặc mức độ bất tiện trong từng tình huống.

**Nhu cầu đã được đáp ứng**

Mua trực tiếp phù hợp khi người mua ở gần cửa hàng và muốn nhận món tại chỗ.

**Cơ hội cho CampusBite**

Nghiên cứu khả năng đặt món trước và nhận tại điểm hẹn phù hợp. Đây mới là hướng giải pháp dự kiến; nhóm cần kiểm chứng xem sinh viên có thực sự cần đặt trước hay không, đồng thời xác định liệu điểm nhận cố định có thuận tiện cho cả sinh viên và cửa hàng.

## 3. Evidence from the Student Survey

Khảo sát sinh viên hiện cung cấp bằng chứng ban đầu về những vấn đề mà CampusBite có thể cần giải quyết. Trong 14 phản hồi tổng cộng, nhóm xác định 12 phản hồi thuộc bối cảnh sinh viên mục tiêu; một trong 12 người này cho biết chưa từng đặt đồ ăn giao tận nơi.

### 3.1. Current Ordering Channels

| Kênh đặt đồ ăn | Số người chọn trong nhóm mục tiêu (n=12) |
|---|---:|
| Facebook | 6 |
| GrabFood/ShopeeFood hoặc ứng dụng tương tự | 5 |
| Nhắn tin trực tiếp cho cửa hàng | 3 |
| Zalo | 2 |
| Gọi điện trực tiếp | 1 |
| Chưa từng đặt đồ ăn giao tận nơi | 1 |

*Lưu ý: Đây là câu hỏi chọn nhiều đáp án; tổng số lượt chọn có thể lớn hơn số người trả lời.*

**Nhận xét:** Người tham gia sử dụng cả nền tảng giao đồ ăn và các kênh liên hệ trực tiếp. Vì vậy, CampusBite sẽ phải cạnh tranh không chỉ với các ứng dụng đặt món mà còn với những cách thức sẵn có, quen thuộc và có thể không yêu cầu người dùng cài thêm ứng dụng.

### 3.2. Reported Difficulties

| Khó khăn được chọn | Số người chọn (n=12) |
|---|---:|
| Không biết chính xác khi nào món ăn đến | 9 |
| Không biết trạng thái đơn hàng | 8 |
| Khó theo dõi đơn hàng | 6 |
| Phải chờ cửa hàng phản hồi | 5 |
| Khó tìm thực đơn hoặc giá món | 2 |
| Không gặp vấn đề đáng kể | 2 |
| Phải nhắn tin nhiều lần để xác nhận | 1 |

**Nhận xét:** Trong mẫu khảo sát, các khó khăn được chọn nhiều nhất liên quan đến thời gian nhận món và khả năng nắm bắt trạng thái đơn hàng. Điều này gợi ý rằng việc hiển thị trạng thái rõ ràng đáng được xem xét trong MVP.

Tuy nhiên, khảo sát chưa chứng minh những khó khăn trên xuất phát từ một kênh cụ thể. Nhóm cũng chưa quan sát trực tiếp quy trình giao hàng để xác định nguyên nhân và mức độ ảnh hưởng.

### 3.3. Acceptance of a Simpler Ordering App

Khảo sát đưa ra tình huống một ứng dụng không có bản đồ theo dõi vị trí tài xế theo thời gian thực, chỉ hiển thị ba trạng thái đơn hàng và không bán món với giá cao hơn giá mua trực tiếp.

| Phản hồi | Số người chọn (n=12) |
|---|---:|
| Chắc chắn có | 2 |
| Có thể | 5 |
| Chưa chắc chắn | 3 |
| Có lẽ không | 1 |
| Chắc chắn không | 1 |

**Nhận xét:** Có người thể hiện sự sẵn sàng, nhưng mức độ chấp nhận chưa đồng nhất. Vì vậy, nhóm chưa thể kết luận rằng sinh viên sẵn sàng bỏ qua bản đồ tài xế hoặc chỉ cần ba trạng thái đơn hàng.

Câu trả lời trong bảng hỏi thể hiện ý định tự báo cáo, không tương đương với hành vi sử dụng ứng dụng thực tế. Nhóm cần kiểm chứng thêm bằng phỏng vấn hoặc thử nghiệm prototype với các tình huống đặt món cụ thể.

### 3.4. What Would Encourage Students to Use an App?

| Lý do được chọn | Số người chọn (n=12) |
|---|---:|
| Dễ theo dõi đơn hàng | 9 |
| Biết trạng thái đơn hàng | 8 |
| Đặt món nhanh hơn | 5 |
| Thực đơn và giá rõ ràng | 5 |
| Xem lại lịch sử đặt hàng | 5 |
| Giá không cao hơn mua trực tiếp | 4 |
| Không cần chờ phản hồi qua tin nhắn | 3 |
| Có đánh giá của người dùng | 1 |
| Không có lý do muốn chuyển sang ứng dụng | 1 |

**Nhận xét:** Những lý do liên quan đến theo dõi và trạng thái đơn hàng được chọn nhiều nhất. Đây là tín hiệu để nhóm ưu tiên nghiên cứu luồng đặt hàng và cập nhật trạng thái trước khi cân nhắc các tính năng mở rộng.

Dù vậy, bảng hỏi chưa chứng minh người dùng sẽ cài đặt hoặc tiếp tục sử dụng CampusBite. Việc chuyển từ các kênh hiện tại sang ứng dụng mới còn phụ thuộc vào độ tin cậy, số lượng cửa hàng, chất lượng phục vụ và mức độ thuận tiện thực tế.

## 4. Comparison Matrix

Bảng dưới đây tổng hợp đặc điểm chung của các phương án. Đây không phải kết quả kiểm thử trực tiếp và không hàm ý rằng mọi dịch vụ trong cùng một nhóm đều có chức năng giống nhau.

| Giải pháp | Tìm món/thực đơn | Quy trình đặt hàng | Theo dõi trạng thái | Điểm mạnh chính | Khoảng trống CampusBite cần kiểm chứng |
|---|---|---|---|---|---|
| Nền tảng giao đồ ăn | Có | Có cấu trúc | Thường có, tùy dịch vụ | Khám phá món, đặt hàng, giao hàng | Mức độ phù hợp với cửa hàng và điểm nhận trong khu vực mục tiêu |
| Facebook | Qua bài đăng, Fanpage, nhóm | Thường qua trao đổi hoặc công cụ khác | Phụ thuộc quy trình của cửa hàng | Tiếp cận khách hàng, trao đổi trực tiếp | Khả năng quản lý đơn tập trung và cập nhật trạng thái |
| Zalo | Qua nội dung cửa hàng gửi | Thường qua tin nhắn hoặc công cụ khác | Phụ thuộc quy trình của cửa hàng | Liên lạc trực tiếp, công cụ quen thuộc | Khả năng theo dõi từng đơn có cấu trúc |
| Gọi điện trực tiếp | Chủ yếu hỏi trực tiếp | Qua cuộc gọi | Thường cần liên hệ lại nếu không có quy trình khác | Trao đổi nhanh | Khả năng lưu thông tin và tra cứu trạng thái |
| Mua trực tiếp | Tại cửa hàng | Tại cửa hàng | Trao đổi trực tiếp | Phù hợp khi ở gần, nhận món tại chỗ | Đặt món trước và chủ động thời gian nhận |
| CampusBite (đề xuất) | Dự kiến có thực đơn tập trung | Dự kiến theo luồng trong ứng dụng | Dự kiến có các trạng thái đơn | Tập trung vào bối cảnh địa phương và quy trình đặt hàng | Cần kiểm chứng tính hữu ích, khả năng hợp tác của cửa hàng và mức độ sử dụng thực tế |

## 5. Key Insights and Product Opportunities

Từ đặc điểm của các phương án hiện có và kết quả khảo sát sinh viên, nhóm rút ra các nhận định sau.

### 5.1. The Main Opportunity May Be Workflow Clarity, Not Feature Quantity

Các nền tảng giao đồ ăn đã có nhiều chức năng phục vụ tìm kiếm, đặt món và giao hàng. Nếu CampusBite cố gắng cạnh tranh bằng số lượng tính năng, nhóm sẽ phải đối mặt với phạm vi phát triển lớn trong khi chưa có bằng chứng cho thấy cần thiết.

Trong mẫu khảo sát, việc không biết thời gian nhận món và trạng thái đơn hàng là hai khó khăn được chọn nhiều nhất. Do đó, một hướng đáng ưu tiên kiểm chứng là tạo ra luồng đặt hàng rõ ràng, có thông tin trạng thái dễ hiểu và phù hợp với bối cảnh khu vực mục tiêu.

### 5.2. Familiar Channels Are Both Alternatives and Adoption Barriers

Facebook, Zalo và gọi điện có lợi thế là người dùng có thể đã quen thuộc. Cửa hàng cũng có thể đã xây dựng quy trình bán hàng dựa trên những công cụ này.

Điều đó có nghĩa CampusBite không chỉ cần giải quyết một vấn đề; ứng dụng còn phải đem lại đủ giá trị để người dùng cân nhắc thay đổi hoặc bổ sung cách làm hiện tại. Việc bắt buộc cửa hàng và sinh viên chuyển sang một quy trình mới có thể là rào cản đáng kể.

Nhóm cần phỏng vấn cửa hàng để hiểu họ đang nhận đơn như thế nào, công cụ hiện tại đáp ứng được những gì và vấn đề nào đủ nghiêm trọng để họ cân nhắc dùng thêm ứng dụng.

### 5.3. Student Needs Are Better Supported Than Shop-Side Assumptions So Far

Khảo sát hiện tại cung cấp một số bằng chứng ban đầu về hành vi và khó khăn của sinh viên. Tuy nhiên, nhóm chưa có dữ liệu tương đương từ chủ cửa hàng hoặc nhân viên trực tiếp xử lý đơn.

Vì CampusBite hướng đến cả người mua và cửa hàng, việc chỉ hiểu một phía sẽ không đủ để xác định giá trị của sản phẩm. Một quy trình có vẻ thuận tiện với sinh viên vẫn có thể tạo thêm thao tác cho người bán.

Trước khi khẳng định CampusBite giúp giảm bỏ sót đơn, giảm nhầm lẫn hoặc tiết kiệm thời gian, nhóm cần quan sát hoặc phỏng vấn cửa hàng để xác minh quy trình hiện tại và các vấn đề thực tế.

### 5.4. Lower Total Cost Is a Hypothesis, Not a Proven Advantage

Giá cả có thể là một yếu tố quan trọng khi sinh viên chọn cách đặt món. Tuy nhiên, khảo sát hiện tại chưa đủ để chứng minh tổng chi phí của CampusBite sẽ thấp hơn các giải pháp khác.

Nhóm cần so sánh các thành phần chi phí có liên quan trong những tình huống cụ thể, chẳng hạn giá món, phí giao hàng và các khoản phí dịch vụ nếu có. Mọi ví dụ tính phí hiện tại chỉ nên được xem là kịch bản giả định cho đến khi có dữ liệu thực tế.

### 5.5. Fixed Pickup Points Need Separate Validation

Điểm nhận cố định có thể giúp đơn giản hóa cách giao nhận trong khu vực mục tiêu, nhưng không tự động đồng nghĩa với trải nghiệm thuận tiện hơn. Sinh viên có thể phải đi bộ xa hơn, chờ tại điểm hẹn hoặc điều chỉnh lịch trình; cửa hàng cũng cần xác định cách giao món đến điểm đó.

Nhóm nên kiểm chứng vị trí, thời gian chờ, cách thông báo khi món đến và mức độ chấp nhận của sinh viên trước khi đưa ra kết luận về tính phù hợp của mô hình này.

## 6. Proposed Differentiation for CampusBite

Dựa trên các nhận định hiện tại, CampusBite sẽ tiếp tục kiểm chứng những hướng khác biệt sau:

1. **Local Shop Focus:** Tập trung vào các cửa hàng quanh Làng Đại học thay vì cố gắng phục vụ phạm vi rộng ngay từ đầu.
2. **Structured Ordering:** Chuẩn hóa thông tin món, số lượng và yêu cầu của đơn để giảm phụ thuộc vào việc trao đổi thủ công.
3. **Order Status Visibility:** Cho phép sinh viên biết đơn hàng đang ở giai đoạn nào, dựa trên trạng thái do cửa hàng cập nhật.
4. **Simplified Shop Workflow:** Hỗ trợ cửa hàng tiếp nhận, xác nhận và cập nhật đơn hàng trong một quy trình dễ hiểu.
5. **Context-Appropriate Pickup:** Nghiên cứu điểm nhận phù hợp với bối cảnh sinh viên, thay vì mặc định rằng giao hàng theo một cách duy nhất sẽ đáp ứng tất cả nhu cầu.
6. **Transparent Pricing:** Trình bày rõ giá món và các khoản phí liên quan; chỉ đưa ra tuyên bố về lợi thế chi phí khi có dữ liệu so sánh đủ tin cậy.

Đây là những **hướng khác biệt dự kiến**, không phải các lợi thế cạnh tranh đã được chứng minh. Giá trị thực tế sẽ phụ thuộc vào kết quả nghiên cứu cửa hàng, phản hồi của sinh viên và thử nghiệm quy trình MVP.

## 7. Limitations and Risks

Phân tích hiện tại có những giới hạn cần được ghi nhận:

- Mẫu khảo sát sinh viên còn nhỏ và không đại diện cho toàn bộ sinh viên tại Làng Đại học.
- Dữ liệu khảo sát chủ yếu phản ánh câu trả lời tự báo cáo, chưa phải quan sát hành vi sử dụng sản phẩm.
- Nhóm chưa có dữ liệu phỏng vấn cửa hàng để xác nhận vấn đề trong quy trình tiếp nhận và quản lý đơn.
- Các nhận định về ưu, nhược điểm của giải pháp hiện có chủ yếu dựa trên đặc điểm chung, chưa được kiểm chứng tại từng cửa hàng mục tiêu.
- Chưa có thử nghiệm trực tiếp để so sánh thời gian thao tác, tỷ lệ nhầm lẫn hoặc mức độ thuận tiện giữa CampusBite và các phương án hiện tại.
- Chưa có đủ dữ liệu để kết luận CampusBite có chi phí thấp hơn hoặc được cửa hàng chấp nhận rộng rãi.
- Một ứng dụng mới có thể gặp khó khăn trong việc thu hút người dùng khi các kênh hiện tại đã quen thuộc và có sẵn.

Các giới hạn này không làm mất giá trị của phân tích ban đầu, nhưng xác định rõ những điểm nhóm cần nghiên cứu tiếp trước khi ra quyết định sản phẩm.

## 8. Further Evidence Needed

| Câu hỏi cần trả lời | Đối tượng hoặc nguồn | Phương pháp | Mục đích |
|---|---|---|---|
| Sinh viên hiện sử dụng kênh nào và gặp khó khăn gì? | Sinh viên thuộc nhóm mục tiêu | Khảo sát đã thực hiện; có thể phỏng vấn bổ sung | Hiểu bối cảnh sử dụng và các nhu cầu nổi bật |
| Cửa hàng tiếp nhận và quản lý đơn bằng cách nào? | Chủ cửa hàng hoặc nhân viên | Phỏng vấn bán cấu trúc, quan sát khi được phép | Hiểu quy trình thực tế và các thao tác thủ công |
| Cửa hàng có gặp tình trạng bỏ sót hoặc nhầm đơn không? | Cửa hàng | Phỏng vấn và hỏi ví dụ cụ thể gần đây | Xác định vấn đề có thực sự tồn tại và mức độ ảnh hưởng |
| Cửa hàng có muốn sử dụng quy trình nhận đơn mới không? | Cửa hàng | Phỏng vấn, thử nghiệm luồng nhận đơn | Kiểm chứng tính phù hợp và mức độ sẵn sàng sử dụng |
| Sinh viên có chấp nhận điểm nhận cố định không? | Sinh viên | Phỏng vấn, prototype hoặc thử nghiệm tình huống | Đánh giá tính thuận tiện của phương án nhận món |
| Ba trạng thái đơn có đáp ứng đủ nhu cầu không? | Sinh viên và cửa hàng | Thử nghiệm prototype với các tình huống cụ thể | Xác định thông tin trạng thái cần thiết |
| Tổng chi phí của CampusBite có cạnh tranh không? | Sinh viên và cửa hàng; thông tin chi phí liên quan | So sánh các tình huống chi phí thực tế | Tránh đưa ra tuyên bố về giá khi chưa đủ bằng chứng |

## 9. References and Research Artifacts

Nhóm sẽ bổ sung các tài liệu để người đọc có thể kiểm tra cơ sở của phân tích.

| Tài liệu | Trạng thái | Ghi chú |
|---|---|---|
| Kết quả khảo sát sinh viên | Đã có dữ liệu khảo sát | Bổ sung đường dẫn biểu mẫu hoặc bản tổng hợp kết quả |
| Ghi chú phỏng vấn cửa hàng | Chưa có | Bổ sung sau khi phỏng vấn thực tế |
| Ghi chú quan sát quy trình nhận và xử lý đơn | Chưa có | Chỉ thu thập khi được phép |
| Kết quả thử nghiệm prototype | Chưa có | Bổ sung sau thử nghiệm |
| Nguồn thông tin chính thức về các nền tảng được phân tích | Cần bổ sung | Ghi rõ tên trang, URL và ngày truy cập khi nhóm thực sự tra cứu |
| Tài liệu so sánh giá hoặc phí | Chưa tổng hợp | Chỉ sử dụng dữ liệu có nguồn và điều kiện so sánh rõ ràng |

## 10. Current Status

**Trạng thái:** Phân tích ban đầu, đã bổ sung bằng chứng khảo sát sinh viên; cần tiếp tục xác minh phía cửa hàng và các nhận định về giải pháp hiện có.

**Kết luận hiện tại:** Các giải pháp hiện có đã đáp ứng nhiều nhu cầu như tìm kiếm món ăn, liên lạc với cửa hàng và đặt hàng. Cơ hội của CampusBite có thể nằm ở việc tổ chức quy trình đặt và xử lý đơn phù hợp hơn với bối cảnh địa phương. Tuy nhiên, nhóm chưa có đủ bằng chứng để khẳng định đây là phương án tốt hơn hoặc rẻ hơn các lựa chọn hiện tại.

Những phát hiện mới từ phỏng vấn cửa hàng, thử nghiệm prototype và so sánh chi phí sẽ được sử dụng để cập nhật phân tích và hỗ trợ các quyết định về MVP trong trang **05 - Evidence Evaluation & Product Decisions**.