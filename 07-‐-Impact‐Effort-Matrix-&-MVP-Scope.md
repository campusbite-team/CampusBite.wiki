# 07 - Impact-Effort Matrix & MVP Scope

## 1. Overview

Trang này xác định phạm vi MVP (Minimum Viable Product) của CampusBite và giải thích cơ sở ưu tiên các chức năng trước khi chuyển sang giai đoạn thiết kế, phát triển và thử nghiệm.

MVP của CampusBite tập trung vào một giá trị cốt lõi: **giúp sinh viên đặt món từ các quán ăn quanh Làng Đại học và giúp cửa hàng tiếp nhận, xử lý đơn trên một quy trình tập trung**.

Nhóm không đặt mục tiêu triển khai đầy đủ mọi tính năng của một ứng dụng giao đồ ăn. Thay vào đó, MVP cần đủ nhỏ để nhóm có thể thiết kế, triển khai, thử nghiệm và thu thập phản hồi trong phạm vi học phần.

Các quyết định ưu tiên trong trang này là đánh giá ban đầu dựa trên định hướng sản phẩm, khảo sát sinh viên và nguồn lực dự kiến của nhóm. Những giả thuyết chưa có bằng chứng trực tiếp, đặc biệt liên quan đến quy trình của cửa hàng, cần được kiểm chứng trước khi mở rộng phạm vi.

## 2. Primary User Goals and Core Value Path

### 2.1. Primary User Goals

- **Sinh viên:** Tìm món phù hợp, xem giá, đặt món và biết đơn hàng đang ở trạng thái nào.
- **Cửa hàng:** Nhận thông tin đơn tập trung, xác nhận khả năng phục vụ và cập nhật trạng thái xử lý đơn.

Hai mục tiêu này có quan hệ phụ thuộc: sinh viên chỉ nhận được giá trị từ việc theo dõi đơn khi cửa hàng có thể tiếp nhận và cập nhật đơn một cách nhất quán.

### 2.2. Core Value Path

MVP cần hỗ trợ được luồng giá trị xuyên suốt sau:

**Xem cửa hàng và thực đơn → Tạo đơn → Cửa hàng tiếp nhận → Cửa hàng cập nhật trạng thái → Sinh viên xem trạng thái → Hoàn thành hoặc bàn giao đơn.**

Đây là luồng cốt lõi để kiểm tra liệu CampusBite có thể hỗ trợ cả việc đặt món của sinh viên lẫn việc xử lý đơn của cửa hàng hay không.

Nếu chỉ xây dựng danh sách món và giao diện đặt hàng mà chưa có quy trình tiếp nhận, xử lý đơn ở phía cửa hàng, nhóm chưa kiểm chứng được đầy đủ giá trị chính của sản phẩm.

## 3. Prioritization Criteria

Nhóm sử dụng Impact–Effort Matrix để hỗ trợ lựa chọn chức năng, không xem ma trận là quy tắc quyết định tự động.

- **Impact:** Mức độ đóng góp dự kiến của chức năng đối với mục tiêu cốt lõi của sinh viên hoặc cửa hàng.
- **Effort:** Công sức dự kiến để phân tích, thiết kế, phát triển, tích hợp và kiểm thử chức năng.

Mức đánh giá được hiểu như sau:

| Mức | Impact | Effort |
|---|---|---|
| High | Trực tiếp hỗ trợ luồng giá trị cốt lõi hoặc kiểm chứng giả thuyết quan trọng | Cần công sức đáng kể để triển khai và kiểm thử |
| Medium | Hỗ trợ quy trình hoặc cải thiện trải nghiệm nhưng có thể giới hạn phạm vi | Cần công sức vừa phải |
| Low | Có thể trì hoãn mà chưa làm mất giá trị cốt lõi | Tương đối đơn giản để triển khai |

Mức Impact và Effort trong ma trận dưới đây là **ước lượng sơ bộ của nhóm**, không phải kết quả đo lường thực tế. Nhóm sẽ điều chỉnh sau khi làm rõ yêu cầu kỹ thuật, thiết kế luồng sử dụng và kiểm thử các chức năng cốt lõi.

## 4. Impact–Effort Matrix

| Nhóm | Chức năng | Impact | Effort | Quyết định |
|---|---|---|---|---|
| High Impact – Low/Medium Effort | Xem danh sách cửa hàng | High | Low | Giữ trong MVP |
| High Impact – Low/Medium Effort | Xem thực đơn và giá món | High | Low | Giữ trong MVP |
| High Impact – Medium Effort | Tạo đơn hàng | High | Medium | Giữ trong MVP |
| High Impact – Medium Effort | Cửa hàng xem và xác nhận đơn | High | Medium | Giữ trong MVP |
| High Impact – Medium Effort | Cửa hàng cập nhật trạng thái đơn | High | Medium | Giữ trong MVP |
| High Impact – Low/Medium Effort | Sinh viên xem trạng thái đơn | High | Low–Medium | Giữ trong MVP |
| High Impact – Medium Effort | Lưu trữ đơn và đồng bộ trạng thái giữa hai phía | High | Medium | Giữ trong MVP |
| High Impact – Medium Effort | Xác thực và phân biệt quyền sinh viên/cửa hàng | High | Medium | Giữ ở mức tối thiểu |
| Medium Impact – Medium Effort | Chọn điểm nhận món | Medium–High | Medium | Giới hạn phạm vi, cần kiểm chứng |
| Medium Impact – Medium Effort | Cửa hàng tự quản lý thực đơn | Medium–High | Medium | Có thể dùng dữ liệu khởi tạo sẵn trong bản thử nghiệm đầu |
| Medium Impact – Medium Effort | Thông báo khi trạng thái thay đổi | Medium | Medium | Hoãn nếu cập nhật trạng thái trong ứng dụng đã đủ |
| Low–Medium Impact – Low/Medium Effort | Tìm kiếm và lọc nâng cao | Medium | Low–Medium | Hoãn |
| Low–Medium Impact – Medium Effort | Đánh giá và xếp hạng cửa hàng | Low–Medium | Medium | Hoãn |
| Medium Impact – High Effort | Theo dõi vị trí tài xế theo thời gian thực | Medium | High | Loại khỏi MVP ban đầu |
| Medium Impact – High Effort | Tích hợp thanh toán trực tuyến | Medium | High | Loại khỏi MVP ban đầu |
| Low–Medium Impact – Medium/High Effort | Khuyến mãi và tích điểm | Low–Medium | Medium–High | Loại khỏi MVP ban đầu |
| Low Impact – High Effort | Tối ưu tuyến đường giao hàng | Low | High | Loại khỏi MVP ban đầu |

### 4.1. Interpretation of the Matrix

Ma trận cho thấy nhóm cần ưu tiên các chức năng trực tiếp hoàn thành luồng đặt và xử lý đơn, thay vì triển khai nhiều tính năng độc lập.

Một số quyết định cần giải thích cụ thể:

- **Trạng thái đơn được giữ trong MVP:** Khảo sát sinh viên cho thấy 8/12 người thuộc nhóm mục tiêu không biết trạng thái đơn và 6/12 gặp khó khăn khi theo dõi đơn. Đây là bằng chứng ban đầu hỗ trợ việc ưu tiên trạng thái đơn, nhưng chưa chứng minh giải pháp đã đáp ứng nhu cầu.
- **Quy trình phía cửa hàng được giữ trong MVP:** Đây là phần thiết yếu để kiểm tra định hướng số hóa xử lý đơn. Tuy nhiên, các vấn đề thực tế của cửa hàng vẫn cần được xác minh bằng phỏng vấn hoặc thử nghiệm.
- **Điểm nhận món được giới hạn:** Nhóm chỉ nên triển khai cách cung cấp thông tin nhận món đơn giản trong bản đầu. Mô hình điểm nhận cố định cần được kiểm chứng với sinh viên và cửa hàng trước khi mở rộng.
- **Thanh toán trực tuyến và tracking tài xế bị hoãn:** Hai chức năng này làm tăng công sức triển khai và không bắt buộc để kiểm tra luồng tạo đơn, xử lý đơn và cập nhật trạng thái. Việc hoãn không có nghĩa các chức năng này không có giá trị đối với người dùng.
- **Quản lý thực đơn được giới hạn:** Nhóm có thể khởi tạo dữ liệu cửa hàng và thực đơn trước khi thử nghiệm. Chỉ cần bổ sung giao diện tự quản lý nếu việc cập nhật dữ liệu thực sự cần thiết cho thử nghiệm MVP.

## 5. Proposed MVP Scope

### 5.1. Student-side Features

MVP dành cho sinh viên bao gồm:

1. Xem danh sách cửa hàng tham gia thử nghiệm.
2. Xem thực đơn và giá món ăn.
3. Chọn món và tạo đơn hàng.
4. Cung cấp thông tin cần thiết để cửa hàng chuẩn bị và bàn giao đơn.
5. Xem trạng thái đơn hàng sau khi đặt.
6. Xem thông tin cơ bản của đơn đã tạo.

Các chức năng này cho phép sinh viên hoàn thành luồng từ tìm món đến tạo đơn và theo dõi tiến trình xử lý.

### 5.2. Shop-side Features

MVP dành cho cửa hàng bao gồm:

1. Truy cập khu vực chức năng dành cho cửa hàng.
2. Xem danh sách đơn hàng mới.
3. Xem chi tiết đơn để chuẩn bị món.
4. Xác nhận hoặc từ chối đơn.
5. Cập nhật trạng thái xử lý đơn.
6. Xem thông tin cần thiết để bàn giao hoặc hoàn thành đơn.

Đây là nhóm chức năng cốt lõi vì CampusBite hướng đến việc hỗ trợ cửa hàng tiếp nhận và xử lý đơn, không chỉ tạo thêm một kênh để sinh viên gửi yêu cầu đặt món.

### 5.3. Minimum System Requirements

Để luồng cốt lõi hoạt động nhất quán, MVP cần có:

- Cơ chế xác thực và phân quyền cơ bản giữa sinh viên và cửa hàng.
- Cơ sở dữ liệu lưu trữ cửa hàng, thực đơn và đơn hàng.
- Quy tắc chuyển trạng thái đơn rõ ràng, tránh cập nhật trạng thái không hợp lệ.
- Kiểm tra dữ liệu cần thiết trước khi tạo hoặc xử lý đơn.
- Xử lý các trường hợp lỗi cơ bản, chẳng hạn tạo đơn thất bại hoặc không tìm thấy đơn.
- Cơ chế để sinh viên xem được trạng thái mới nhất sau khi cửa hàng cập nhật.

Các yêu cầu này không nhất thiết phải trở thành những chức năng giao diện riêng biệt, nhưng cần được tính đến khi thiết kế và ước lượng công sức.

### 5.4. Scope Reduction for the Initial Prototype

Để giảm rủi ro vượt quá nguồn lực, nhóm có thể giới hạn bản thử nghiệm đầu tiên như sau:

- Chỉ đưa vào một số cửa hàng và thực đơn được chuẩn bị sẵn.
- Chưa cần giao diện quản trị thực đơn đầy đủ nếu nhóm có thể khởi tạo dữ liệu trước khi thử nghiệm.
- Chỉ triển khai các trạng thái đơn cần thiết để hoàn thành luồng cốt lõi.
- Chưa tích hợp thanh toán trực tuyến; phương thức thanh toán hoặc thanh toán khi nhận món sẽ được quy định rõ trong thử nghiệm.
- Chưa triển khai bản đồ tài xế trực tiếp, tối ưu tuyến đường hoặc hệ thống khuyến mãi.
- Chỉ triển khai một phương án cung cấp thông tin nhận món trong giai đoạn đầu, sau khi nhóm xác định được phương án khả thi để thử nghiệm.

Những giới hạn này giúp nhóm tập trung vào việc kiểm tra luồng giá trị chính thay vì xây dựng một hệ thống giao đồ ăn đầy đủ ngay từ đầu.

## 6. Features Intentionally Excluded from the MVP

| Chức năng bị loại hoặc hoãn | Lý do |
|---|---|
| Theo dõi vị trí tài xế theo thời gian thực | Tăng độ phức tạp kỹ thuật; khảo sát hiện tại chưa xác nhận rằng có thể bỏ nhu cầu này ở mọi nhóm người dùng |
| Tích hợp thanh toán trực tuyến | Không bắt buộc để kiểm tra luồng đặt và xử lý đơn trong bản thử nghiệm đầu |
| Khuyến mãi và tích điểm | Không trực tiếp kiểm chứng giả thuyết về quy trình xử lý đơn |
| Đánh giá và xếp hạng nâng cao | Cần dữ liệu và người dùng thực tế; chưa phải điều kiện để hoàn thành luồng cốt lõi |
| Tối ưu tuyến đường giao hàng | Vượt quá phạm vi kiểm chứng ban đầu |
| Phân tích kinh doanh chuyên sâu cho cửa hàng | Có thể xem xét sau khi đã có dữ liệu vận hành |
| Tìm kiếm và lọc nâng cao | Có thể trì hoãn khi số cửa hàng trong bản thử nghiệm còn giới hạn |

Nhóm sẽ xem xét lại các chức năng này khi có bằng chứng cho thấy chúng là điều kiện quan trọng để người dùng hoàn thành tác vụ hoặc tiếp tục sử dụng sản phẩm.

## 7. Evidence and Unresolved Assumptions

Phạm vi MVP hiện dựa trên một số bằng chứng ban đầu và vẫn còn những giả thuyết chưa được xác minh.

| Nội dung | Bằng chứng hoặc tình trạng hiện tại | Hệ quả đối với MVP |
|---|---|---|
| Sinh viên cần biết trạng thái đơn | 8/12 sinh viên thuộc nhóm mục tiêu cho biết họ không biết trạng thái đơn | Ưu tiên cập nhật và hiển thị trạng thái |
| Sinh viên gặp khó khăn khi biết thời gian món đến | 9/12 cho biết họ không biết chính xác thời gian món đến | Cần đánh giá liệu trạng thái đơn có đủ hữu ích; chưa nên cam kết ETA chính xác nếu chưa có cơ chế hỗ trợ |
| Sinh viên có chấp nhận ứng dụng không có tracking tài xế không | 2/12 chắc chắn đồng ý; 5/12 có thể cân nhắc; 3/12 chưa chắc chắn; 2/12 không đồng ý theo các mức độ khác nhau | Chưa thể kết luận việc bỏ tracking là phù hợp với tất cả người dùng; cần thử nghiệm và giới hạn tuyên bố |
| Cửa hàng có gặp vấn đề khi nhận đơn qua nhiều kênh không | Chưa có dữ liệu trực tiếp từ cửa hàng | Cần phỏng vấn hoặc quan sát quy trình thực tế |
| Cửa hàng có chấp nhận trả 1.000đ/đơn không | Chưa được kiểm chứng với cửa hàng | Không xem mức phí là mô hình doanh thu đã được xác nhận |
| Sinh viên và cửa hàng có thể hoàn thành quy trình trên cùng một nền tảng không | Chưa có kết quả thử nghiệm MVP được báo cáo | Cần kiểm thử luồng đầu-cuối với người tham gia thực tế |

Các số liệu khảo sát phản ánh câu trả lời tự báo cáo từ một mẫu nhỏ, không đại diện cho toàn bộ sinh viên tại Làng Đại học. Vì vậy, chúng được sử dụng để định hướng ưu tiên ban đầu, không phải bằng chứng xác nhận chắc chắn nhu cầu thị trường.

## 8. MVP Success Criteria

Nhóm sẽ đánh giá MVP dựa trên khả năng hoàn thành luồng cốt lõi và mức độ hữu ích đối với người dùng, thay vì chỉ đếm số chức năng đã triển khai.

Các ngưỡng dưới đây là **mục tiêu thử nghiệm đề xuất**, chưa phải kết quả đã đạt được. Nhóm cần điều chỉnh chúng phù hợp với số người tham gia và thời gian thực tế.

| Tiêu chí | Cách đánh giá | Mục tiêu thử nghiệm đề xuất |
|---|---|---|
| Sinh viên tạo được đơn | Quan sát người tham gia chọn món và gửi đơn | Ít nhất 8/10 người hoàn thành tác vụ mà không cần trợ giúp trực tiếp |
| Cửa hàng xử lý được đơn | Quan sát cửa hàng xem, xác nhận và cập nhật trạng thái đơn thử nghiệm | Ít nhất 2 cửa hàng tham gia thử nghiệm hoàn thành quy trình nếu nhóm tuyển được đủ đối tác |
| Trạng thái nhất quán | Đối chiếu trạng thái hiển thị ở hai phía sau khi cập nhật | Không có sai lệch trạng thái trong các trường hợp thử nghiệm đã xác định |
| Hoàn thành luồng đầu-cuối | Thực hiện một đơn thử nghiệm từ lúc tạo đến lúc bàn giao hoặc hoàn thành | Có thể thực hiện và ghi nhận kết quả của toàn bộ luồng |
| Khả năng sử dụng | Ghi nhận lỗi, điểm gây nhầm lẫn và nhu cầu trợ giúp | Xác định được các trở ngại chính cần sửa trước lần thử nghiệm tiếp theo |
| Mức độ chấp nhận | Thu thập phản hồi sau khi người tham gia thực hiện tác vụ | Ghi nhận rõ lý do muốn tiếp tục sử dụng hoặc từ chối sử dụng |

Nếu số lượng cửa hàng tham gia không đủ, nhóm cần ghi rõ giới hạn này và không kết luận rằng quy trình phía cửa hàng đã được xác thực.

## 9. Dependencies and Constraints

Các chức năng cốt lõi có quan hệ phụ thuộc như sau:

- Xem thực đơn và tạo đơn phụ thuộc vào dữ liệu cửa hàng, món ăn và giá.
- Cửa hàng xem và xác nhận đơn phụ thuộc vào việc đơn được lưu trữ và truy xuất chính xác.
- Sinh viên theo dõi trạng thái phụ thuộc vào cơ chế cập nhật trạng thái từ cửa hàng.
- Phân quyền phụ thuộc vào cơ chế xác thực và xác định vai trò người dùng.
- Bàn giao hoặc hoàn thành đơn phụ thuộc vào việc nhóm xác định trạng thái kết thúc và quy trình nhận món phù hợp.
- Thử nghiệm quy trình đầu-cuối phụ thuộc vào khả năng huy động người tham gia ở cả hai phía.

Thời gian học phần, năng lực kỹ thuật và khả năng tiếp cận cửa hàng là các ràng buộc chính. Vì vậy, nhóm cần chia MVP thành những User Stories có thể triển khai và kiểm thử độc lập, đồng thời bảo đảm chúng kết nối được thành luồng giá trị hoàn chỉnh.

## 10. Final Scope Decision

Trong giai đoạn hiện tại, nhóm đề xuất **giữ phạm vi MVP ở luồng đặt món và xử lý đơn cơ bản cho cả sinh viên lẫn cửa hàng**.

Các chức năng bắt buộc gồm xem cửa hàng và thực đơn, tạo đơn, tiếp nhận hoặc từ chối đơn, cập nhật trạng thái, xem trạng thái và lưu trữ dữ liệu nhất quán. Phân quyền và xử lý lỗi cơ bản là điều kiện kỹ thuật cần thiết để luồng này hoạt động.

Các chức năng như quản lý thực đơn đầy đủ, thông báo nâng cao, tìm kiếm nâng cao, đánh giá, khuyến mãi, thanh toán trực tuyến và tracking tài xế được giới hạn hoặc hoãn để bảo đảm tính khả thi.

Phạm vi này sẽ được điều chỉnh nếu phỏng vấn cửa hàng, thử nghiệm prototype hoặc kiểm thử MVP cho thấy một giả thuyết quan trọng không đúng. Mục tiêu không phải hoàn thành nhiều tính năng nhất, mà là tạo ra một sản phẩm đủ nhỏ để kiểm chứng được giá trị cốt lõi của CampusBite.