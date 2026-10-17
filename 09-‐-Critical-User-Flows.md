# 09 - Critical User Flows

## 1. Overview

Trang này mô tả các luồng sử dụng quan trọng của MVP CampusBite thông qua sơ đồ User Flow. Mục tiêu là thể hiện cách người dùng tương tác với hệ thống, các quyết định quan trọng và kết quả mong đợi trong quá trình sử dụng sản phẩm.

CampusBite có hai nhóm người dùng chính: sinh viên đặt món và cửa hàng tiếp nhận, xử lý đơn. Vì vậy, hai luồng cốt lõi được lựa chọn là:

1. **Student Order Flow:** Sinh viên tìm món, tạo đơn và theo dõi trạng thái đơn hàng.
2. **Shop Order Processing Flow:** Cửa hàng tiếp nhận hoặc từ chối đơn, xử lý món và cập nhật trạng thái.

Hai luồng có quan hệ trực tiếp với nhau: thao tác tạo đơn của sinh viên khởi tạo quy trình xử lý phía cửa hàng; các cập nhật từ cửa hàng cung cấp thông tin trạng thái cho sinh viên.

Các sơ đồ dưới đây mô tả logic tương tác ở mức sản phẩm. Chúng chưa quy định bố cục màn hình, màu sắc, thành phần giao diện hoặc công nghệ triển khai.

## 2. Flow 1 — Student Order Flow

### 2.1. Goal

Giúp sinh viên tìm cửa hàng, lựa chọn món và tạo đơn hàng, sau đó theo dõi tiến trình xử lý để biết đơn đã được tiếp nhận hay chưa và khi nào có thể nhận món theo phương án đã thống nhất.

### 2.2. User Stories liên quan

- US-ST01: Xem danh sách cửa hàng.
- US-ST02: Xem thực đơn và giá món.
- US-ST03: Chọn món và tạo đơn.
- US-ST04: Cung cấp thông tin nhận món.
- US-ST05: Theo dõi trạng thái đơn.
- US-ST06: Xem lại thông tin đơn hàng.

### 2.3. User Flow Diagram

```mermaid
flowchart TD
    A([Bắt đầu: Sinh viên muốn đặt món])
    B[Xem danh sách cửa hàng]
    C{Có cửa hàng phù hợp?}
    D[Xem thực đơn và giá món]
    E{Có món phù hợp và còn bán?}
    F[Chọn món và số lượng]
    G[Kiểm tra chi tiết đơn và tổng tiền]
    H{Thông tin đơn chính xác?}
    I[Cung cấp thông tin nhận món]
    J[Xác nhận đặt hàng]
    K{Tạo đơn thành công?}
    L[Hiển thị lỗi và cho phép thử lại]
    M[Hệ thống ghi nhận đơn ở trạng thái Pending]
    N[Xem trạng thái đơn hàng]
    O{Cửa hàng xử lý đơn thế nào?}
    P[Thông báo đơn bị từ chối]
    Q[Hiển thị trạng thái xử lý mới nhất]
    R{Đơn đã sẵn sàng bàn giao?}
    S[Hiển thị thông tin nhận món]
    T([Kết thúc: Đơn hoàn tất])
    U[Quay lại danh sách cửa hàng]
    V[Điều chỉnh món hoặc số lượng]

    A --> B --> C
    C -- Không --> U
    U --> B
    C -- Có --> D --> E
    E -- Không --> D
    E -- Có --> F --> G --> H
    H -- Không --> V
    V --> F
    H -- Có --> I --> J --> K
    K -- Không --> L
    L --> J
    K -- Có --> M --> N --> O
    O -- Từ chối --> P --> T
    O -- Tiếp nhận --> Q --> R
    R -- Chưa --> N
    R -- Rồi --> S --> T
```

### 2.4. Flow Explanation

1. **Tìm cửa hàng:** Sinh viên xem danh sách cửa hàng đang tham gia. Nếu chưa tìm thấy cửa hàng phù hợp, sinh viên có thể quay lại danh sách để lựa chọn phương án khác.
2. **Chọn món:** Sinh viên xem thực đơn, giá và tình trạng món nếu có dữ liệu. Nếu món không phù hợp hoặc không còn bán, sinh viên tiếp tục xem thực đơn.
3. **Kiểm tra đơn:** Sinh viên chọn món, số lượng và kiểm tra lại chi tiết đơn cùng tổng tiền trước khi xác nhận.
4. **Cung cấp thông tin nhận món:** Sinh viên nhập hoặc lựa chọn thông tin cần thiết theo phương án giao/nhận mà nhóm thống nhất cho MVP.
5. **Tạo đơn:** Hệ thống kiểm tra dữ liệu và tạo đơn. Nếu thao tác thất bại, hệ thống hiển thị lỗi để sinh viên có thể thử lại.
6. **Theo dõi trạng thái:** Sau khi tạo đơn thành công, sinh viên có thể xem trạng thái đơn. Nếu cửa hàng từ chối, sinh viên được thông báo. Nếu cửa hàng tiếp nhận, sinh viên theo dõi các trạng thái tiếp theo.
7. **Nhận món:** Khi đơn sẵn sàng bàn giao, sinh viên xem thông tin nhận món và hoàn tất quy trình theo phương án đã thống nhất.

### 2.5. Expected Outcome

- Đơn hàng được tạo với thông tin món, số lượng, giá và thông tin nhận món cần thiết.
- Sinh viên biết đơn đã được ghi nhận hay chưa.
- Sinh viên xem được trạng thái hiện tại và biết cách nhận món khi đơn sẵn sàng.
- Các trường hợp tạo đơn thất bại hoặc bị cửa hàng từ chối có phản hồi rõ ràng.

**Lưu ý:** Sơ đồ chưa bao gồm thanh toán trực tuyến hoặc theo dõi vị trí tài xế theo thời gian thực vì hai chức năng này nằm ngoài phạm vi MVP ban đầu.

## 3. Flow 2 — Shop Order Processing Flow

### 3.1. Goal

Giúp cửa hàng xem các đơn hàng mới, quyết định có thể phục vụ hay không, cập nhật tiến trình xử lý và hoàn thành việc bàn giao đơn. Luồng này nhằm kiểm tra định hướng hỗ trợ cửa hàng xử lý đơn tập trung của CampusBite.

### 3.2. User Stories liên quan

- US-SH01: Xem các đơn hàng mới.
- US-SH02: Xem chi tiết đơn.
- US-SH03: Xác nhận hoặc từ chối đơn.
- US-SH04: Cập nhật trạng thái đơn.
- US-SH05: Sử dụng quy trình xử lý đơn đơn giản.

### 3.3. User Flow Diagram

```mermaid
flowchart TD
    A([Bắt đầu: Cửa hàng truy cập hệ thống])
    B[Truy cập khu vực dành cho cửa hàng]
    C{Có quyền truy cập hợp lệ?}
    D[Thông báo lỗi truy cập]
    E[Xem danh sách đơn hàng mới]
    F{Có đơn cần xử lý?}
    G[Chọn và xem chi tiết đơn]
    H{Có thể phục vụ đơn?}
    I[Từ chối đơn và ghi nhận lý do nếu cần]
    J[Cập nhật trạng thái Rejected]
    K[Hệ thống lưu trạng thái và thông báo kết quả cho sinh viên]
    L[Xác nhận tiếp nhận đơn]
    M[Cập nhật trạng thái Accepted]
    N[Chuẩn bị món]
    O[Cập nhật trạng thái Preparing]
    P{Món đã sẵn sàng?}
    Q[Tiếp tục chuẩn bị]
    R[Cập nhật trạng thái Ready for Pickup / Handover]
    S[Bàn giao món theo phương án đã thống nhất]
    T{Bàn giao hoàn tất?}
    U[Xác nhận trạng thái Completed]
    V[Giải quyết tình huống bàn giao chưa thành công]
    W([Kết thúc: Đơn đã hoàn tất])
    X([Kết thúc: Không có đơn cần xử lý])

    A --> B --> C
    C -- Không --> D
    C -- Có --> E --> F
    F -- Không --> X
    F -- Có --> G --> H
    H -- Không --> I --> J --> K
    H -- Có --> L --> M --> N --> O --> P
    P -- Chưa --> Q --> N
    P -- Rồi --> R --> S --> T
    T -- Có --> U --> W
    T -- Không --> V --> S
```

### 3.4. Flow Explanation

1. **Truy cập hệ thống:** Cửa hàng vào khu vực dành cho người quản lý. Hệ thống kiểm tra quyền truy cập trước khi cho phép xem và xử lý đơn.
2. **Xem đơn mới:** Cửa hàng xem danh sách đơn cần phản hồi. Nếu chưa có đơn mới, quy trình kết thúc tại thời điểm đó và cửa hàng có thể kiểm tra lại sau.
3. **Kiểm tra khả năng phục vụ:** Cửa hàng xem chi tiết đơn, bao gồm món, số lượng và thông tin nhận món cần thiết.
4. **Quyết định tiếp nhận:** Nếu không thể phục vụ, cửa hàng từ chối đơn và hệ thống ghi nhận trạng thái tương ứng để sinh viên biết kết quả. Nếu có thể phục vụ, cửa hàng xác nhận đơn.
5. **Chuẩn bị món:** Cửa hàng cập nhật trạng thái khi bắt đầu xử lý và khi món đã sẵn sàng bàn giao.
6. **Bàn giao đơn:** Cửa hàng thực hiện việc bàn giao theo phương án đã thống nhất. Nếu chưa bàn giao thành công, tình huống cần được xử lý trước khi đơn được xác nhận hoàn tất.
7. **Hoàn thành:** Khi việc bàn giao được xác nhận, đơn chuyển sang trạng thái `Completed`.

### 3.5. Expected Outcome

- Cửa hàng xem được đơn mới và đủ thông tin để quyết định có phục vụ hay không.
- Kết quả tiếp nhận hoặc từ chối được ghi nhận rõ ràng.
- Các trạng thái xử lý được cập nhật theo quy trình thống nhất.
- Sinh viên có thể xem trạng thái tương ứng ở phía mình.
- Đơn chỉ được xem là hoàn tất sau khi quy trình bàn giao đã được xác nhận.

**Lưu ý:** Quy trình trên là mô hình đề xuất. Nhóm cần xác minh cách cửa hàng thực tế xác nhận đơn, xử lý đơn bị từ chối và xác nhận bàn giao trước khi chốt quy tắc triển khai.

## 4. Shared Business Rules and Alternative Paths

Hai luồng trên cần tuân theo các quy tắc chung:

- Đơn mới được tạo ở trạng thái `Pending`.
- Cửa hàng chỉ có thể xác nhận hoặc từ chối đơn đang chờ xử lý.
- Đơn đã bị từ chối không tiếp tục chuyển sang các trạng thái chuẩn bị hoặc hoàn tất.
- Trạng thái đơn phải được lưu nhất quán để cả sinh viên và cửa hàng xem được cùng một kết quả.
- Không hiển thị đơn là hoàn tất nếu việc bàn giao chưa được xác nhận.
- Khi tạo đơn hoặc cập nhật trạng thái thất bại, hệ thống cần phản hồi rõ ràng và không hiển thị thành công khi dữ liệu chưa được lưu.

Các trường hợp cần được làm rõ thêm trong giai đoạn thiết kế gồm: cửa hàng không phản hồi, món hết sau khi sinh viên đặt, sinh viên muốn hủy đơn, và việc bàn giao không thành công. Nhóm chỉ nên đưa những tình huống cần thiết cho MVP vào phạm vi triển khai, nhưng cần xác định cách hệ thống phản hồi trước khi thử nghiệm với người dùng.

## 5. Connection to Evidence and MVP Scope

| Evidence / Hypothesis | User Need | Flow liên quan | MVP Feature |
|---|---|---|---|
| 8/12 sinh viên thuộc nhóm mục tiêu cho biết họ không biết trạng thái đơn; 6/12 gặp khó khăn khi theo dõi đơn. | Sinh viên cần biết tiến trình xử lý đơn. | Student Order Flow; Shop Order Processing Flow | Cập nhật và hiển thị trạng thái đơn. |
| 9/12 sinh viên cho biết họ không biết chính xác thời gian món đến. | Sinh viên cần thông tin rõ hơn về tiến trình và cách nhận món. | Student Order Flow | Trạng thái đơn và thông tin nhận món; cần kiểm chứng liệu như vậy đã đủ hữu ích hay chưa. |
| Khảo sát ghi nhận sinh viên đang sử dụng nhiều kênh đặt món, trong đó Facebook được chọn bởi 6/12 người. | Sinh viên cần một quy trình tìm món và gửi yêu cầu đặt món rõ ràng. | Student Order Flow | Danh sách cửa hàng, thực đơn và tạo đơn. |
| Giả thuyết chưa được xác minh: cửa hàng có thể cần quy trình tiếp nhận đơn tập trung. | Cửa hàng cần xem và xử lý yêu cầu đặt món có hệ thống. | Shop Order Processing Flow | Danh sách đơn, xác nhận/từ chối và cập nhật trạng thái. |

Khảo sát sinh viên là bằng chứng ban đầu cho nhu cầu liên quan đến trạng thái đơn và trải nghiệm đặt món. Tuy nhiên, nhóm chưa có dữ liệu trực tiếp từ cửa hàng hoặc kết quả thử nghiệm hai luồng đầu-cuối. Vì vậy, luồng phía cửa hàng và quy trình nhận món cần được kiểm chứng trước khi kết luận MVP đáp ứng nhu cầu thực tế.

## 6. Validation Plan

Nhóm dự kiến đánh giá hai luồng bằng cách:

- Cho sinh viên thực hiện kịch bản tìm cửa hàng, chọn món, tạo đơn và xem trạng thái.
- Cho cửa hàng thực hiện kịch bản xem đơn, xác nhận hoặc từ chối, cập nhật trạng thái và xác nhận bàn giao.
- Kiểm tra các nhánh lỗi như tạo đơn thất bại, cửa hàng từ chối và thao tác chuyển trạng thái không hợp lệ.
- Ghi nhận tác vụ hoàn thành, lỗi, điểm gây nhầm lẫn và nhu cầu trợ giúp.
- Cập nhật User Stories, Acceptance Criteria và phạm vi MVP dựa trên kết quả thử nghiệm.

Đây là kế hoạch kiểm chứng dự kiến, không phải kết quả thử nghiệm đã hoàn thành.

## 7. Conclusion

Hai Critical User Flows được chọn đại diện cho hai phía của giá trị cốt lõi CampusBite: sinh viên đặt món và cửa hàng xử lý đơn. Khi kết hợp, chúng mô tả được quy trình từ lúc tạo đơn đến lúc bàn giao hoặc từ chối đơn, đồng thời thể hiện các quyết định và nhánh thay thế quan trọng.

Nhóm sẽ sử dụng hai luồng này làm cơ sở cho thiết kế prototype và triển khai MVP, sau đó điều chỉnh dựa trên bằng chứng thu thập được từ sinh viên và cửa hàng.