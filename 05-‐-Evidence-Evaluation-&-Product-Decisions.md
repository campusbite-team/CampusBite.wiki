# 05 - Evidence Evaluation & Product Decisions

## 1. Purpose

Trang này trình bày cách nhóm CampusBite đánh giá bằng chứng nghiên cứu và chuyển những phát hiện đó thành quyết định sản phẩm.

Mục tiêu không phải chứng minh tất cả giả định ban đầu đều đúng, mà là xác định hướng phát triển nào đang được hỗ trợ, hướng nào cần điều chỉnh và hướng nào chưa có đủ bằng chứng để kết luận.

Các quyết định trong trang này được xây dựng từ những nguồn bằng chứng hiện có:

- Khảo sát sinh viên đã thu thập.
- Phỏng vấn cửa hàng: chưa có dữ liệu được tổng hợp.
- Thử nghiệm prototype: chưa có kết quả.
- Quan sát quy trình nhận và xử lý đơn tại cửa hàng: chưa có dữ liệu được tổng hợp.

Do đó, các kết luận hiện tại chủ yếu phản ánh nhu cầu được sinh viên tự báo cáo. Nhóm chưa thể dùng chúng để khẳng định mức độ sẵn sàng của cửa hàng, hiệu quả vận hành thực tế hoặc khả năng duy trì sử dụng CampusBite.

## 2. Evidence Sources and Current Status

| Nguồn bằng chứng | Trạng thái hiện tại | Có thể hỗ trợ kết luận về | Giới hạn chính |
|---|---|---|---|
| Khảo sát sinh viên | Đã có dữ liệu | Kênh đặt đồ ăn, khó khăn được báo cáo, ý định sử dụng và các yếu tố người dùng quan tâm | Mẫu nhỏ; câu trả lời tự báo cáo |
| Phỏng vấn cửa hàng | Chưa có dữ liệu được tổng hợp | Quy trình nhận đơn, khó khăn của cửa hàng và mức độ quan tâm đến CampusBite | Chưa thể kết luận về phía cửa hàng |
| Thử nghiệm prototype | Chưa có kết quả | Khả năng hoàn thành tác vụ, lỗi sử dụng và mức độ dễ hiểu của luồng | Chưa có dữ liệu hành vi thử nghiệm |
| Quan sát quy trình hiện tại | Chưa có dữ liệu được tổng hợp | Các bước xử lý đơn và những điểm có thể gây bất tiện | Chưa xác minh quy trình thực tế |
| Thử nghiệm vận hành | Chưa triển khai hoặc chưa có dữ liệu được tổng hợp | Số đơn được xử lý, khả năng phối hợp và mức độ quay lại sử dụng | Chưa thể kết luận về hành vi sử dụng thực tế |

Nhóm phân biệt ba loại thông tin trong quá trình đánh giá:

- **Evidence:** dữ liệu thực tế đã thu thập, chẳng hạn số người chọn một đáp án trong khảo sát.
- **Assumption:** điều nhóm đang cho là có thể đúng nhưng chưa được xác minh, chẳng hạn cửa hàng sẵn sàng trả phí cho mỗi đơn hoàn thành.
- **Decision:** lựa chọn phát triển dựa trên bằng chứng hiện có, mức độ rủi ro và giới hạn nguồn lực.

Một kết quả khảo sát có thể hỗ trợ nhu cầu cần nghiên cứu thêm, nhưng không tự động chứng minh giải pháp dự kiến sẽ thành công.

## 3. Evaluation of Critical Assumptions

### A1. Shop Willingness to Pay

**Giả định:** Các cửa hàng mục tiêu sẵn sàng cân nhắc mức phí 1.000 VNĐ cho mỗi đơn hoàn thành để sử dụng CampusBite.

**Bằng chứng hiện có**

Nhóm chưa có dữ liệu phỏng vấn chủ cửa hàng hoặc nhân viên có quyền quyết định về việc sử dụng ứng dụng và mức phí. Khảo sát sinh viên không thể thay thế bằng chứng từ phía cửa hàng cho giả định này.

**Đánh giá**

Hiện chưa thể xác định cửa hàng có sẵn sàng trả phí hay không. Mức 1.000 VNĐ/đơn vẫn là một giả thuyết kinh doanh, không phải mức phí đã được thị trường chấp nhận.

Ngay cả khi cửa hàng đồng ý thử nghiệm trong một cuộc phỏng vấn, nhóm vẫn cần phân biệt giữa sự quan tâm ban đầu và hành vi chấp nhận trả phí khi vận hành thực tế.

**Quyết định hiện tại: Investigate further**

Nhóm chưa đủ bằng chứng để giữ hoặc loại bỏ mô hình thu phí này.

**Hành động tiếp theo**

- Phỏng vấn chủ cửa hàng hoặc người trực tiếp quyết định chi phí.
- Tìm hiểu cách cửa hàng đang tiếp nhận đơn và những chi phí liên quan đến quy trình hiện tại.
- Hỏi điều kiện cụ thể để cửa hàng sẵn sàng thử nghiệm mức phí dự kiến.
- Nếu có thử nghiệm thực tế, ghi nhận số cửa hàng tham gia, số đơn được xử lý và phản hồi sau khi trải nghiệm.

**Ảnh hưởng đến sản phẩm:** Chưa xem mức phí 1.000 VNĐ/đơn là mô hình doanh thu đã được xác nhận. Nhóm chỉ sử dụng mức này làm giả định để nghiên cứu và chưa đưa ra kết luận về tính khả thi kinh doanh.

### A2. Student Acceptance of Fixed Pickup Points

**Giả định:** Sinh viên có thể chấp nhận nhận món tại các điểm hẹn cố định nếu vị trí thuận tiện và trạng thái đơn hàng được cập nhật rõ ràng.

**Bằng chứng hiện có**

Khảo sát sinh viên cho thấy các vấn đề liên quan đến thời gian nhận món và trạng thái đơn hàng đáng được quan tâm. Tuy nhiên, khảo sát hiện tại chưa cung cấp đủ bằng chứng trực tiếp để kết luận rằng sinh viên chấp nhận nhận món tại điểm hẹn cố định.

Trong câu hỏi về một ứng dụng không có bản đồ tài xế theo thời gian thực, chỉ hiển thị ba trạng thái đơn hàng và không bán món với giá cao hơn giá mua trực tiếp, phản hồi của 12 sinh viên mục tiêu như sau:

- 2 người chọn chắc chắn có.
- 5 người chọn có thể.
- 3 người chọn chưa chắc chắn.
- 1 người chọn có lẽ không.
- 1 người chọn chắc chắn không.

Kết quả cho thấy mức độ chấp nhận đối với phương án ứng dụng đơn giản chưa đồng nhất. Tuy nhiên, câu hỏi này kết hợp nhiều điều kiện nên không thể dùng riêng nó để kết luận về mức độ chấp nhận điểm nhận cố định.

**Đánh giá**

Nhóm có cơ sở để tiếp tục nghiên cứu việc đơn giản hóa quy trình giao nhận, nhưng chưa đủ bằng chứng để mặc định rằng điểm nhận cố định phù hợp với sinh viên.

**Quyết định hiện tại: Investigate further**

**Hành động tiếp theo**

- Hỏi sinh viên về vị trí nhận món, khoảng cách có thể chấp nhận và thời gian chờ.
- Xây dựng prototype cho phép chọn hoặc xác nhận điểm nhận.
- Kiểm tra các tình huống sinh viên không thể đến điểm nhận hoặc không biết món đã sẵn sàng.
- Đánh giá cả sự thuận tiện của sinh viên và khả năng thực hiện của cửa hàng.

**Ảnh hưởng đến sản phẩm:** Điểm nhận cố định chưa được xác định là phương án giao nhận cuối cùng. Nhóm cần kiểm chứng trước khi chốt luồng nhận món trong MVP.

### A3. Adoption of a Dedicated Application

**Giả định:** Sinh viên và cửa hàng sẵn sàng sử dụng CampusBite bên cạnh hoặc thay cho các kênh hiện có như Facebook, Zalo và nền tảng giao đồ ăn.

**Bằng chứng hiện có**

Trong 12 phản hồi thuộc nhóm sinh viên mục tiêu:

- 6 người chọn Facebook là một kênh đặt đồ ăn hiện sử dụng.
- 5 người chọn các nền tảng giao đồ ăn như GrabFood hoặc ShopeeFood.
- 3 người chọn nhắn tin trực tiếp cho cửa hàng.
- 2 người chọn Zalo.

Đây là câu hỏi chọn nhiều đáp án nên các nhóm có thể trùng lặp.

Khi được hỏi về một ứng dụng có các điều kiện đơn giản hơn, phản hồi phân bố từ đồng ý đến chưa chắc chắn và không đồng ý. Ngoài ra, có 9 người chọn dễ theo dõi đơn hàng và 8 người chọn biết trạng thái đơn hàng là những lý do có thể khuyến khích họ sử dụng ứng dụng.

**Đánh giá**

Khảo sát cho thấy có những nhu cầu mà CampusBite có thể tiếp tục giải quyết, nhưng chưa chứng minh sinh viên sẽ thực sự cài đặt hoặc sử dụng ứng dụng. Những kênh hiện tại vẫn có lợi thế về sự quen thuộc và khả năng tiếp cận.

Phía cửa hàng chưa có dữ liệu tương ứng, nên nhóm chưa thể kết luận rằng cả hai phía đều sẵn sàng sử dụng một nền tảng riêng.

**Quyết định hiện tại: Revise**

Nhóm giữ định hướng xây dựng một giải pháp đặt món chuyên biệt cho khu vực mục tiêu, nhưng điều chỉnh cách tiếp cận: không giả định rằng người dùng sẽ chuyển hẳn khỏi Facebook, Zalo hoặc các nền tảng hiện có. CampusBite cần chứng minh giá trị của quy trình đặt và xử lý đơn trước khi kỳ vọng người dùng thay đổi thói quen.

**Hành động tiếp theo**

- Ưu tiên luồng đặt món cốt lõi thay vì xây dựng quá nhiều tính năng.
- Kiểm tra prototype với sinh viên và cửa hàng.
- Nếu triển khai thử nghiệm, ghi nhận số người được mời, số người thực sự đặt đơn và số người quay lại sử dụng.
- Phỏng vấn cửa hàng để xác định liệu họ có muốn sử dụng thêm một công cụ quản lý đơn hay không.

**Ảnh hưởng đến sản phẩm:** CampusBite tiếp tục hướng đến nhóm người dùng địa phương, nhưng việc chấp nhận ứng dụng riêng được xem là vấn đề cần xác minh qua hành vi sử dụng chứ không chỉ qua ý định trả lời khảo sát.

### A4. Order Status Visibility

**Giả định:** Việc hiển thị trạng thái đơn hàng rõ ràng có thể giải quyết một nhu cầu đáng kể của sinh viên.

**Bằng chứng hiện có**

Trong 12 phản hồi thuộc nhóm sinh viên mục tiêu:

- 8 người chọn không biết trạng thái đơn hàng là một khó khăn.
- 6 người chọn khó theo dõi đơn hàng.
- 9 người chọn dễ theo dõi đơn hàng là lý do có thể khuyến khích họ sử dụng ứng dụng.
- 8 người chọn biết trạng thái đơn hàng là một lý do có thể khuyến khích họ sử dụng ứng dụng.

**Đánh giá**

Nhiều phản hồi trong mẫu khảo sát cho thấy nhu cầu được cập nhật tình trạng đơn hàng. Đây là bằng chứng ban đầu hỗ trợ việc xem xét trạng thái đơn hàng trong MVP.

Tuy nhiên, dữ liệu chưa chứng minh rằng chỉ cần ba trạng thái là đủ, rằng trạng thái đơn hàng sẽ cải thiện trải nghiệm trong mọi tình huống hoặc rằng cửa hàng có thể cập nhật trạng thái thường xuyên.

**Quyết định hiện tại: Keep**

Nhóm giữ hướng đưa thông tin trạng thái đơn hàng vào phạm vi MVP ở mức cơ bản. Quyết định này áp dụng cho nhu cầu hiển thị trạng thái, không có nghĩa là toàn bộ thiết kế trạng thái đã được xác nhận.

**Hành động tiếp theo**

- Xác định những trạng thái tối thiểu mà sinh viên và cửa hàng có thể hiểu thống nhất.
- Kiểm tra luồng cập nhật trạng thái từ phía cửa hàng.
- Thử nghiệm prototype để xem sinh viên có hiểu trạng thái và biết bước tiếp theo hay không.
- Điều chỉnh số lượng hoặc cách diễn đạt trạng thái nếu thử nghiệm cho thấy người dùng hiểu sai hoặc cửa hàng khó cập nhật.

**Ảnh hưởng đến sản phẩm:** Trạng thái đơn hàng được giữ lại như một tính năng cốt lõi dự kiến của MVP. Chi tiết thiết kế và mức độ cần thiết của từng trạng thái vẫn phải được kiểm chứng.

### A5. Simplified Shop Workflow

**Giả định:** Một quy trình tiếp nhận, xác nhận và cập nhật đơn hàng đơn giản sẽ phù hợp với cách cửa hàng vận hành.

**Bằng chứng hiện có**

Chưa có kết quả phỏng vấn hoặc thử nghiệm trực tiếp với cửa hàng. Khảo sát sinh viên chỉ phản ánh trải nghiệm phía người mua, không chứng minh quy trình đề xuất phù hợp với người bán.

**Đánh giá**

Quy trình cửa hàng là một phần quan trọng của CampusBite vì ứng dụng cần có người tiếp nhận và xử lý đơn. Tuy nhiên, nếu quy trình mới làm tăng thao tác hoặc khó sử dụng trong giờ cao điểm, cửa hàng có thể không duy trì việc sử dụng.

**Quyết định hiện tại: Investigate further**

Nhóm tiếp tục thiết kế theo hướng đơn giản, nhưng chưa khẳng định quy trình đã phù hợp với cửa hàng.

**Hành động tiếp theo**

- Ghi nhận quy trình tiếp nhận đơn hiện tại tại một số cửa hàng mục tiêu.
- Kiểm tra cách cửa hàng xác nhận đơn, báo tình trạng món và xử lý khi hết món hoặc không thể nhận đơn.
- Cho người trực tiếp xử lý đơn thử nghiệm prototype.
- Ghi nhận lỗi, thao tác khó hiểu và những bước không phù hợp với hoạt động thực tế.

**Ảnh hưởng đến sản phẩm:** Quy trình cửa hàng cần được xem là một phần cốt lõi cần xác minh, không phải chức năng có thể hoàn thiện chỉ dựa trên góc nhìn của sinh viên.

## 4. Evidence Evaluation Framework

Nhóm sử dụng các tiêu chí sau khi xem xét từng nguồn bằng chứng:

| Tiêu chí | Câu hỏi đánh giá |
|---|---|
| Relevance | Bằng chứng có trực tiếp trả lời giả định đang kiểm tra không? |
| Reliability | Dữ liệu có được ghi chép rõ ràng và thu thập theo cách phù hợp không? |
| Sample Coverage | Số người tham gia có đủ để hỗ trợ kết luận trong phạm vi nghiên cứu không? |
| Consistency | Các nguồn bằng chứng có nhất quán hay có kết quả trái chiều? |
| Practical Impact | Kết quả ảnh hưởng thế nào đến nhu cầu người dùng, khả năng vận hành hoặc phạm vi MVP? |
| Limitations | Có thiếu dữ liệu, thiên lệch mẫu hoặc điều kiện thử nghiệm nào cần nêu rõ không? |

Nhóm không xem số lượng người chọn một đáp án là bằng chứng duy nhất để quyết định. Kết quả cần được diễn giải cùng bối cảnh câu hỏi, đặc điểm người tham gia và giới hạn phương pháp.

Khi có bằng chứng trái chiều, nhóm sẽ ghi nhận cả hai phía. Khi chưa có đủ dữ liệu, nhóm có thể chọn **Investigate further** thay vì cố gắng đưa ra kết luận chắc chắn.

## 5. Evidence Evaluation Log

Bảng dưới đây ghi nhận kết quả đánh giá hiện tại. Những mục chưa có dữ liệu trực tiếp vẫn được giữ ở trạng thái cần nghiên cứu thêm.

| ID | Giả định hoặc câu hỏi | Nguồn bằng chứng | Kết quả hiện tại | Đánh giá | Hành động tiếp theo |
|---|---|---|---|---|---|
| E1 | Cửa hàng chấp nhận mức phí dự kiến | Phỏng vấn cửa hàng | Chưa có dữ liệu trực tiếp từ cửa hàng | Investigate further | Phỏng vấn và ghi nhận điều kiện chấp nhận |
| E2 | Sinh viên chấp nhận điểm nhận cố định | Khảo sát sinh viên; cần thử nghiệm bổ sung | Khảo sát hiện tại chưa xác minh trực tiếp mức độ chấp nhận điểm nhận cố định | Investigate further | Hỏi về vị trí nhận và thử nghiệm prototype |
| E3 | Người dùng sẵn sàng sử dụng ứng dụng riêng | Khảo sát sinh viên; cần thử nghiệm thực tế | Có nhu cầu được báo cáo, nhưng mức độ sẵn sàng sử dụng còn chưa rõ | Revise | Kiểm tra hành vi sử dụng và rào cản chuyển đổi |
| E4 | Trạng thái đơn hàng giải quyết một nhu cầu đáng kể | Khảo sát sinh viên | Nhiều người báo cáo khó biết trạng thái và muốn theo dõi đơn | Keep, ở mức nhu cầu | Kiểm tra thiết kế và luồng cập nhật trạng thái |
| E5 | Quy trình tiếp nhận đơn đơn giản phù hợp với cửa hàng | Phỏng vấn và thử nghiệm với cửa hàng | Chưa có dữ liệu trực tiếp | Investigate further | Quan sát quy trình và thử nghiệm với người xử lý đơn |

**Lưu ý:** `Keep` đối với E4 chỉ có nghĩa là bằng chứng hiện tại đủ hỗ trợ việc tiếp tục đưa nhu cầu hiển thị trạng thái vào thiết kế MVP. Nó không chứng minh tính năng đã được triển khai thành công hoặc đã giải quyết triệt để vấn đề.

## 6. Product Decision Log

Nhật ký quyết định ghi nhận không chỉ quyết định của nhóm mà còn lý do, giới hạn bằng chứng và ảnh hưởng đến sản phẩm.

| ID | Quyết định hiện tại | Bằng chứng liên quan | Lý do và giới hạn | Ảnh hưởng đến sản phẩm |
|---|---|---|---|---|
| D1 | Giữ trạng thái đơn hàng cơ bản trong MVP | E4 | Nhiều sinh viên báo cáo khó biết trạng thái; chưa kiểm chứng thiết kế cụ thể | Ưu tiên luồng hiển thị và cập nhật trạng thái |
| D2 | Chưa chốt điểm nhận cố định | E2 | Chưa có bằng chứng trực tiếp về sự thuận tiện của điểm nhận | Tiếp tục nghiên cứu vị trí và cách nhận món |
| D3 | Chưa xác nhận mức phí 1.000 VNĐ/đơn | E1 | Chưa có phản hồi trực tiếp từ cửa hàng | Giữ đây là giả định kinh doanh cần kiểm chứng |
| D4 | Tiếp tục thiết kế quy trình cửa hàng theo hướng đơn giản | E5 | Cần thiết cho vận hành hai phía nhưng chưa được cửa hàng thử nghiệm | Thiết kế luồng nhận và cập nhật đơn để kiểm tra |
| D5 | Không giả định người dùng sẽ chuyển hoàn toàn khỏi kênh hiện tại | E3 | Khảo sát cho thấy nhiều kênh đang được sử dụng; ý định không đồng nghĩa với hành vi | Tập trung chứng minh giá trị của luồng đặt hàng cốt lõi |

Các quyết định trên là quyết định hiện tại dựa trên bằng chứng đã có, không phải kết luận cuối cùng của dự án. Nhóm sẽ cập nhật chúng khi xuất hiện dữ liệu mới.

## 7. Decision Rules

Nhóm sử dụng bốn loại quyết định theo yêu cầu của bài tập.

### Keep

Giữ hướng giải pháp khi bằng chứng hiện có đủ hỗ trợ việc tiếp tục phát triển ở giai đoạn tiếp theo và chưa có vấn đề nghiêm trọng làm mất tính phù hợp.

Ví dụ: Tiếp tục đưa nhu cầu hiển thị trạng thái đơn hàng vào thiết kế MVP vì nhiều sinh viên trong mẫu khảo sát báo cáo khó khăn liên quan đến trạng thái.

### Revise

Giữ mục tiêu tổng quát nhưng điều chỉnh cách giải quyết khi bằng chứng cho thấy hướng hiện tại chưa phù hợp hoàn toàn.

Ví dụ: Không giả định sinh viên sẽ chuyển hẳn khỏi các kênh hiện tại; thay vào đó, kiểm tra xem một luồng đặt món đơn giản có đủ giá trị để họ sử dụng CampusBite hay không.

### Reject

Loại bỏ giả định hoặc hướng giải pháp khi bằng chứng phù hợp cho thấy nó không đáp ứng nhu cầu, không khả thi hoặc không phù hợp với nguồn lực của nhóm.

Nhóm chưa loại bỏ giả định cốt lõi nào chỉ dựa trên khảo sát hiện tại. Điều này không có nghĩa các giả định còn lại chắc chắn đúng; một quyết định Reject có thể được đưa ra sau khi có bằng chứng mới.

### Investigate Further

Tiếp tục thu thập dữ liệu khi bằng chứng còn thiếu, không nhất quán hoặc chưa phản ánh hành vi thực tế.

Ví dụ: Tiếp tục nghiên cứu mức phí cửa hàng và điểm nhận cố định vì khảo sát sinh viên hiện tại chưa trả lời trực tiếp được các câu hỏi đó.

## 8. Traceability: Evidence to Product

CampusBite sử dụng chuỗi truy vết sau để giải thích vì sao một yêu cầu được đưa vào sản phẩm:

**Evidence → User Need → Requirement → User Story → MVP Feature → User Flow → Development Task**

Ví dụ về trạng thái đơn hàng:

- **Evidence:** 8/12 sinh viên mục tiêu chọn việc không biết trạng thái đơn hàng là một khó khăn.
- **User Need:** Sinh viên muốn biết đơn hàng đang ở giai đoạn nào.
- **Requirement:** Hệ thống cần hiển thị trạng thái đơn hàng dễ hiểu.
- **User Story:** As a student, I want to view my order status so that I know the progress of my order.
- **MVP Feature:** Order Status.
- **User Flow:** Đặt món → Cửa hàng xác nhận → Đang chuẩn bị → Đang giao hoặc chờ nhận → Hoàn thành.
- **Development Task:** Thiết kế và triển khai chức năng hiển thị, cập nhật trạng thái đơn hàng.

Ví dụ này cho thấy bằng chứng khảo sát có thể hỗ trợ việc xác định nhu cầu, nhưng không tự động xác nhận toàn bộ luồng trạng thái. Các bước và cách diễn đạt trạng thái vẫn cần được kiểm tra với sinh viên và cửa hàng.

## 9. Limitations

Các kết luận hiện tại cần được hiểu trong những giới hạn sau:

- Mẫu khảo sát sinh viên nhỏ và không đại diện cho toàn bộ sinh viên tại Làng Đại học.
- Câu trả lời tự báo cáo phản ánh trải nghiệm hoặc ý định được người tham gia mô tả, không nhất thiết phản ánh hành vi thực tế.
- Câu hỏi kết hợp nhiều điều kiện có thể chưa tách biệt được tác động của từng tính năng.
- Chưa có dữ liệu trực tiếp từ cửa hàng về quy trình tiếp nhận đơn, mức phí hoặc khả năng sử dụng ứng dụng.
- Chưa có thử nghiệm prototype để đánh giá khả năng hoàn thành tác vụ và mức độ dễ sử dụng.
- Chưa có dữ liệu vận hành để xác định số đơn được xử lý thành công hoặc mức độ quay lại sử dụng.
- Các quyết định hiện tại có thể thay đổi khi nhóm thu thập được bằng chứng mới.

Nhóm sẽ ghi nhận những hạn chế này khi trình bày kết quả để tránh đưa ra kết luận vượt quá phạm vi dữ liệu.

## 10. Current Status and Next Steps

**Trạng thái hiện tại:** Đã có đánh giá ban đầu dựa trên khảo sát sinh viên; các giả định về cửa hàng và vận hành vẫn cần được kiểm chứng.

Các bước tiếp theo:

1. Bổ sung và kiểm tra đường dẫn đến dữ liệu khảo sát sinh viên.
2. Phỏng vấn cửa hàng để tìm hiểu quy trình nhận đơn, vấn đề thực tế và điều kiện chấp nhận giải pháp.
3. Thử nghiệm prototype với sinh viên và người xử lý đơn tại cửa hàng.
4. Đối chiếu kết quả với các giả định và tiêu chí đã xác định.
5. Cập nhật Evidence Evaluation Log và Product Decision Log, bao gồm cả những kết quả không ủng hộ hướng ban đầu.
6. Điều chỉnh Business Canvas, MVP Scope, User Stories và User Flows khi bằng chứng cho thấy cần thay đổi.

CampusBite sẽ tiếp tục phát triển dựa trên những gì nhóm thực sự quan sát và kiểm chứng được. Một kết quả chưa rõ ràng vẫn có giá trị nếu giúp nhóm xác định chính xác điều gì cần nghiên cứu thêm trước khi đầu tư nguồn lực phát triển.