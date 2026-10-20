# 09 - Critical User Flows

## 1. Overview
Trang này mô tả chi tiết logic tương tác và luồng xử lý của sản phẩm thông qua hai **Critical User Flows** đại diện cho trục giá trị cốt lõi (Core Value Path) của MVP CampusBite:
1. **Flow 1 — Student Ordering & Pickup Tracking Flow (Luồng Đặt món & Theo dõi nhận hàng tại điểm cố định của Sinh viên).**
2. **Flow 2 — Shop Order Intake, ETA Setting & Batch Delivery Flow (Luồng Tiếp nhận đơn, Báo giờ giao dự kiến & Cập nhật giao hàng của Cửa hàng).**

Hai luồng này hoạt động song song và đồng bộ trạng thái với nhau theo thời gian thực: hành động tạo đơn ở **Flow 1** là điểm kích hoạt (trigger) cho **Flow 2**, và mỗi thao tác chuyển trạng thái đơn của Cửa hàng ở **Flow 2** sẽ cập nhật trực tiếp màn hình theo dõi cũng như gửi thông báo đẩy (Push Notification) về thiết bị của Sinh viên ở **Flow 1**.

Các sơ đồ dưới đây tập trung thể hiện **logic sản phẩm, điểm quyết định (decision nodes) và các nhánh ngoại lệ/thất bại (alternative & failure paths)**, làm cơ sở trực tiếp cho giai đoạn thiết kế giao diện (UI/UX Wireframes & Prototype) tiếp theo.

---

## 2. Flow 1 — Student Ordering & Pickup Tracking Flow

### 2.1. Mục tiêu & Liên kết Truy vết (Goal & Traceability)
* **Mục tiêu người dùng (User Goal):** Giúp sinh viên tìm quán ăn quanh Làng Đại học, chọn món còn bán với giá rõ ràng, đặt giao tới điểm hẹn cố định tại KTX và nắm bắt chính xác tiến độ đơn cùng thời điểm đồ ăn tới cổng để chủ động xuống nhận.
* **User Stories đáp ứng:** `US-ST01`, `US-ST02`, `US-ST03`, `US-ST04`, `US-ST05`, `US-ST06`.
* **Tính năng MVP & Yêu cầu hệ thống:** `F01`, `F02`, `F04`, `F05`, `F06`, `F07` | `SYS-01`, `SYS-02`, `SYS-04`.

### 2.2. Sơ đồ Luồng tương tác (Student User Flow Diagram)

```mermaid
flowchart TD
    Start(["Bắt đầu: Sinh viên mở ứng dụng CampusBite"]) --> A["Xem danh sách quán ăn quanh Làng ĐH & Trạng thái Đóng/Mở cửa (US-ST01)"]
    A --> B{"Chọn được quán đang mở cửa?"}
    B -- "Không" --> A
    B -- "Có" --> C["Xem thực đơn, giá bán & tình trạng Còn/Hết món (US-ST01)"]
    
    C --> D{"Món muốn ăn còn hàng?"}
    D -- "Đã khóa Hết món" --> C
    D -- "Còn hàng" --> E["Chọn món, số lượng & nhập ghi chú khẩu vị vào Giỏ hàng (US-ST02)"]
    
    E --> F["Kiểm tra Giỏ hàng, chọn Điểm nhận cố định tại KTX & Thanh toán Tiền mặt/QR (US-ST02, US-ST03)"]
    F --> G{"Thông tin hợp lệ & Xác nhận đặt?"}
    G -- "Chỉnh sửa lại" --> E
    G -- "Bấm Đặt đơn" --> H{"Hệ thống kiểm tra kết nối & tình trạng món (SYS-04)"}
    
    H -- "Lỗi mạng hoặc Món vừa hết" --> I["Hiển thị thông báo lỗi rõ ràng & Yêu cầu cập nhật lại giỏ hàng"]
    I --> E
    
    H -- "Hợp lệ" --> J["Tạo đơn thành công ở trạng thái 1. Pending & Lưu vào Lịch sử đơn (US-ST04, US-ST06)"]
    J --> K{"Phương thức thanh toán đã chọn?"}
    K -- "Chuyển khoản QR" --> L["Hiển thị mã QR tĩnh của quán + Số tiền + Cú pháp gợi ý CB-MãĐơn (US-ST03)"]
    K -- "Tiền mặt COD" --> M["Màn hình Theo dõi trạng thái đơn hàng (US-ST04)"]
    L --> M
    
    M --> N{"Quán phản hồi đơn thế nào?"}
    N -- "Từ chối: 6. Rejected" --> O["Nhận Push Notification báo quán từ chối kèm lý do: Hết món/Quá tải (US-ST04)"]
    O --> P(["Kết thúc nhánh hủy: Quay lại chọn quán khác"])
    P -.-> A
    
    N -- "Xác nhận: 2. Preparing + ETA" --> Q["Nhận Push Notification: Quán đang chuẩn bị + Hiển thị Khung giờ giao dự kiến ETA (US-ST04, US-ST05)"]
    Q --> R["Quán cập nhật 3. Delivering: Nhận thông báo người giao đang đi ra cổng KTX (US-ST05)"]
    R --> S["Sinh viên chủ động chuẩn bị đi từ phòng KTX xuống Điểm nhận cố định"]
    S --> T["Quán cập nhật 4. Arrived at Pickup Point: Nhận thông báo đồ ăn đã tới điểm hẹn (US-ST05)"]
    
    T --> U{"Tìm thấy người giao hàng tại điểm hẹn?"}
    U -- "Chưa thấy / Đông người" --> V["Bấm nút gọi nhanh Phone Dialer Deep-link liên hệ người giao hàng (US-ST05)"]
    V --> W["Nhận đồ ăn & Hoàn tất thanh toán / Đối chiếu QR tại điểm hẹn"]
    U -- "Thấy ngay" --> W
    
    W --> X["Đơn hàng chuyển sang 5. Completed & Lưu trữ trong Lịch sử đơn (US-ST06)"]
    X --> End(["Kết thúc: Sinh viên nhận đồ ăn thành công"])
```

### 2.3. Giải thích chi tiết các bước & Nhánh ngoại lệ (Step-by-Step Logic & Edge Cases)
1. **Khám phá & Kiểm tra tình trạng món (`US-ST01`):** Sinh viên chọn quán đang mở cửa và xem thực đơn. Các món đã bị quán gạt nút "Hết hàng" sẽ bị làm mờ ngay từ đầu để ngăn chặn lỗi đặt nhầm món hết (giảm thiểu việc quán phải nhắn tin hỏi đổi món như trên Zalo/Facebook).
2. **Thiết lập đơn hàng có cấu trúc (`US-ST02`, `US-ST03`):** Sinh viên chọn số lượng, nhập ghi chú ngắn, chọn **Điểm nhận cố định** từ danh sách chuẩn hóa (ví dụ: *Cổng B2 KTX Khu B*, *Sảnh tòa BA4*) và chọn hình thức thanh toán (*Tiền mặt* hoặc *Chuyển khoản QR*).
3. **Xử lý lỗi lúc tạo đơn (Failure Path – `SYS-04`):** Nếu đúng lúc sinh viên bấm gửi đơn mà kết nối mạng bị đứt hoặc quán vừa khóa món đó sang "Hết hàng", hệ thống chặn việc tạo đơn lỗi và báo ngay để sinh viên điều chỉnh giỏ hàng.
4. **Thanh toán QR không cần cổng trung gian (`US-ST03`):** Khi đơn được tạo ở trạng thái `1. Pending`, nếu sinh viên chọn chuyển khoản, màn hình hiển thị ngay mã QR ngân hàng của quán cùng cú pháp chuyển khoản chuẩn hóa (`CB [Mã đơn]`), giúp sinh viên thanh toán nhanh mà không cần gửi ảnh chụp biên lai qua khung chat.
5. **Nhánh rẽ khi Cửa hàng Từ chối đơn (Alternative Path – `Rejected`):** Nếu quán quá tải hoặc hết nguyên liệu đột xuất và bấm Từ chối, sinh viên nhận được thông báo đẩy ngay lập tức kèm lý do cụ thể để nhanh chóng quay về danh sách chọn quán khác (không bị rơi vào cảnh chờ đợi vô vọng 15–20 phút như khi nhắn tin Messenger).
6. **Theo dõi tiến độ & Chủ động xuống cổng nhận đồ (`US-ST04`, `US-ST05`):**
   * Khi quán duyệt đơn sang `2. Preparing`, sinh viên biết ngay **Khung giờ giao dự kiến (ETA)** (ví dụ: *11:45 – 11:55*).
   * Khi quán bấm `3. Delivering` (bắt đầu chạy xe ra KTX) và `4. Arrived at Pickup Point` (đã đứng ở cổng KTX), Push Notification báo về máy giúp sinh viên canh đúng thời điểm đi bộ từ phòng xuống cổng.
   * **Nhánh hỗ trợ liên lạc tại cổng:** Nếu cổng KTX giờ trưa quá đông, sinh viên bấm nút gọi điện nhanh (**Deep-link**) ngay trên màn hình đơn hàng để gặp người giao hàng, nhận đồ và kết thúc đơn ở trạng thái `5. Completed`.

---

## 3. Flow 2 — Shop Order Intake, ETA Setting & Batch Delivery Flow

### 3.1. Mục tiêu & Liên kết Truy vết (Goal & Traceability)
* **Mục tiêu người dùng (User Goal):** Giúp chủ quán và người giao hàng tiếp nhận đơn mới tập trung, phản hồi khả năng phục vụ kèm khung giờ giao dự kiến chỉ bằng vài chạm, và cập nhật trạng thái giao hàng nhanh chóng mà không cần gõ tin nhắn trả lời từng sinh viên.
* **User Stories đáp ứng:** `US-SH01`, `US-SH02`, `US-SH03`, `US-SH04`.
* **Tính năng MVP & Yêu cầu hệ thống:** `F03`, `F04`, `F05`, `F08`, `F09` | `SYS-01`, `SYS-02`, `SYS-03`.

### 3.2. Sơ đồ Luồng tương tác (Shop User Flow Diagram)

```mermaid
flowchart TD
    Start(["Bắt đầu: Cửa hàng mở giao diện Quản lý đơn CampusBite"]) --> A{"Kiểm tra phiên đăng nhập & Quyền Cửa hàng (SYS-01)"}
    A -- "Không hợp lệ" --> B["Yêu cầu đăng nhập đúng tài khoản Cửa hàng"]
    B --> A
    
    A -- "Hợp lệ" --> C["Hiển thị Danh sách đơn hàng theo tab & Nhận âm báo khi có đơn 1. Pending mới (US-SH01)"]
    C --> D["Bấm xem chi tiết đơn mới: Món ăn, Số lượng, Ghi chú, Điểm hẹn KTX, Thanh toán (US-SH01)"]
    
    D --> E{"Quán có đủ món & khả năng giao đơn này?"}
    
    E -- "Không thể phục vụ" --> F["Bấm Từ chối đơn & Chọn nhanh lý do: Hết món / Quá tải / Đóng cửa (US-SH02)"]
    F --> G["Hệ thống chuyển đơn sang 6. Rejected & Gửi Push Notification báo ngay cho Sinh viên (SYS-02)"]
    G --> H{"Lý do từ chối là do vừa bán hết món?"}
    H -- "Có" --> I["Chủ quán gạt nút khóa món đó sang Hết hàng trên thực đơn (US-SH04)"]
    H -- "Không" --> C
    I --> C
    
    E -- "Có thể phục vụ" --> J["Bấm Xác nhận đơn & Chọn nhanh nút Khung giờ giao dự kiến ETA: 15p / 20p / 30p (US-SH02)"]
    J --> K["Hệ thống chuyển trạng thái sang 2. Preparing + ETA & Thông báo cho Sinh viên (SYS-02, SYS-03)"]
    
    K --> L["Bếp chế biến món ăn, đóng hộp & Gom các đơn cùng Điểm hẹn KTX"]
    L --> M["Bấm nút Bắt đầu giao khi người giao hàng xuất phát"]
    M --> N["Hệ thống chuyển trạng thái sang 3. Delivering & Gửi Push Notification cho Sinh viên (US-SH03)"]
    
    N --> O["Người giao hàng di chuyển tới Điểm nhận cố định tại cổng/sảnh KTX"]
    O --> P["Bấm nút Đã tới điểm hẹn trên ứng dụng"]
    P --> Q["Hệ thống chuyển trạng thái sang 4. Arrived at Pickup Point & Báo khẩn cho Sinh viên xuống nhận (US-SH03)"]
    
    Q --> R{"Sinh viên đã xuống nhận đồ trong thời gian chờ?"}
    R -- "Chưa thấy xuống" --> S["Bấm nút gọi điện nhanh Phone Dialer Deep-link gọi trực tiếp cho Sinh viên (US-SH03)"]
    S --> R
    
    R -- "Đã gặp & Giao đồ" --> T["Kiểm tra tiền mặt COD hoặc xác nhận màn hình chuyển khoản QR của Sinh viên"]
    T --> U["Bấm nút Hoàn tất đơn hàng (US-SH03)"]
    U --> V["Hệ thống chuyển đơn sang 5. Completed & Cộng 1 vào bộ đếm đơn hoàn tất trong ngày"]
    V --> End(["Kết thúc: Hoàn thành xử lý đơn hàng"])
```

### 3.3. Giải thích chi tiết các bước & Nhánh ngoại lệ (Step-by-Step Logic & Edge Cases)
1. **Tiếp nhận đơn hàng tập trung (`US-SH01`):** Khi sinh viên tạo đơn, đơn hàng lập tức xuất hiện ở tab `Chờ xác nhận (Pending)` trên máy của quán kèm âm báo. Chủ quán nhìn thấy ngay danh sách món, ghi chú và Điểm nhận cố định mà không cần mở nhiều cuộc hội thoại chat.
2. **Quyết định Duyệt đơn kèm ETA hoặc Từ chối 1 chạm (`US-SH02`):**
   * **Nhánh Tiếp nhận (Happy Path):** Chủ quán bấm **Xác nhận** và chạm chọn 1 trong các mốc thời gian dự kiến có sẵn (ví dụ: *15–20 phút*, *20–30 phút*). Đơn chuyển ngay sang `2. Preparing` và gửi giờ ETA về máy sinh viên mà chủ quán không cần gõ một chữ nào trên bàn phím.
   * **Nhánh Từ chối & Khóa món hết (Alternative Path – `US-SH02`, `US-SH04`):** Nếu món sinh viên đặt vừa bán hết tại quầy, chủ quán bấm **Từ chối**, chọn lý do *"Hết món"*, sau đó gạt luôn công tắc món đó sang **Hết hàng** (`F09`) để các sinh viên sau không đặt trùng nữa.
3. **Gom đơn & Cập nhật tiến độ giao hàng ra cổng KTX (`US-SH03`):**
   * Sau khi chuẩn bị xong các phần ăn cùng hướng giao (ví dụ: cùng giao ra Cổng B2), người giao hàng bấm **`Bắt đầu giao (Delivering)`** trước khi lên xe để sinh viên trên lầu chuẩn bị đi xuống.
   * Khi vừa dừng xe tại cổng KTX, người giao hàng bấm **`Đã tới điểm hẹn (Arrived)`** để hệ thống phát thông báo nhắc sinh viên ra lấy ngay.
4. **Xử lý ngoại lệ tại điểm giao & Đóng đơn (`US-SH03`):** Nếu sinh viên chưa kịp xuống hoặc không nghe thấy thông báo đẩy do tắt mạng, người giao hàng bấm nút gọi điện trực tiếp (**Deep-link**) ngay trên thẻ đơn hàng. Sau khi trao đồ ăn và nhận tiền mặt (hoặc kiểm tra giao dịch QR), người giao hàng bấm **`Hoàn tất (Completed)`** để kết thúc vòng đời đơn hàng.

---

## 4. Cross-Flow Interaction & State Synchronization Rules

Bảng dưới đây tóm tắt các quy tắc nghiệp vụ (Business Rules) đảm bảo hai luồng của Sinh viên và Cửa hàng luôn khớp nhau và không xảy ra xung đột trạng thái (`SYS-02`, `SYS-03`):

| Tình huống tương tác (Scenario) | Hành động phía Cửa hàng (Flow 2) | Phản hồi hệ thống & Trạng thái phía Sinh viên (Flow 1) | Quy tắc ràng buộc (Validation Rule) |
| :--- | :--- | :--- | :--- |
| **Mới gửi đơn hàng** | Nhận thông báo có đơn mới trong tab `Pending`. | Màn hình hiển thị trạng thái `1. Pending (Chờ quán xác nhận)`. | Sinh viên chỉ có thể yêu cầu hủy đơn khi đơn còn ở trạng thái `Pending`. |
| **Quán xác nhận đơn** | Bấm `Xác nhận` + Chọn khung giờ `ETA`. | Nhận Push Notification; trạng thái đổi sang `2. Preparing` kèm khung giờ giao dự kiến. | Không cho phép bấm `Xác nhận` nếu không chọn khung giờ ETA dự kiến. |
| **Quán từ chối đơn** | Bấm `Từ chối` + Chọn lý do từ chối. | Nhận Push Notification báo đơn bị từ chối (`6. Rejected`) kèm lý do. | Đơn đã `Rejected` bị đóng vĩnh viễn, không thể chuyển sang trạng thái khác. |
| **Xuất phát đi giao** | Bấm `Bắt đầu giao` trên các đơn trong đợt giao. | Nhận Push Notification; trạng thái đổi sang `3. Delivering`. | Chỉ các đơn đang ở `2. Preparing` mới được phép chuyển sang `3. Delivering`. |
| **Tới cổng/điểm hẹn KTX** | Bấm `Đã tới điểm hẹn` tại cổng KTX. | Nhận Push Notification khẩn; trạng thái đổi sang `4. Arrived at Pickup Point`; làm nổi bật nút Gọi nhanh. | Chỉ các đơn đang ở `3. Delivering` mới được phép chuyển sang `4. Arrived`. |
| **Giao nhận & Thu tiền xong** | Bấm `Hoàn tất đơn hàng`. | Trạng thái đổi sang `5. Completed`; đơn chuyển vào danh sách Lịch sử đơn hàng. | Chỉ Cửa hàng mới có quyền bấm xác nhận `Completed` sau khi đã bàn giao món và kiểm tra thanh toán. |