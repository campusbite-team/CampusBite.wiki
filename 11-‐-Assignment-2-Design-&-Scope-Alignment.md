# 11 - Assignment 2: Design Decisions & Scope Alignment (A1 → A2)

## 1. Tổng quan & Thông tin nhóm thực hiện

Trang này ghi nhận toàn bộ quá trình chuyển hóa từ tài liệu **Product Discovery (Assignment 1)** sang thiết kế giao diện, hệ thống thiết kế và nguyên mẫu tương tác **(Assignment 2)** của dự án **CampusBite**, bảo đảm tính nhất quán, giải thích rõ các điều chỉnh phạm vi và duy trì khả năng hiện thực ở Assignment 3.

* **Nhóm thực hiện:** `L01_Bo4SiuuuDang`
  * Trương Hoàng Minh — MSSV: `2312130`
  * Triệu Quốc Tính — MSSV: `2313467`
  * Nguyễn Hữu Thời — MSSV: `2313341`
  * Nguyễn Thành Nam — MSSV: `2312180`
* **Cấu trúc file Figma của dự án (`Untitled · CampusBite`):**
  1. `CampusBite · Assignment 2`: Lưu trữ bộ màn hình thiết kế gốc và Design System.
  2. `02 · Interactive Prototype`: Tập trung **42 màn hình** (41 màn hình thiết kế riêng biệt + 1 bản sao chuyên biệt `S08 · Đơn #8842 [QR]` để tách luồng COD/QR không xung đột dây) với **4 Flow Starting Points**.
  3. `03 · Behance Case Study`: Bộ **10 frames** trình bày Case Study tiếng Việt (`00 · Behance Cover` + Slides `01`–`09`).
* **Product Landing Page:** [campusbite-team.github.io/CampusBite](https://campusbite-team.github.io/CampusBite/) *(triển khai công khai qua GitHub Pages)*.

---

## 2. Change Log & Scope Refinement (Assignment 1 → Assignment 2)

Trong quá trình thiết kế UI/UX và chạy thử tương tác đầu-cuối trên Figma, nhóm phát hiện một số điểm cần điều chỉnh so với tài liệu Assignment 1. Bảng dưới đây ghi rõ thay đổi, cơ sở UX và định hướng code cho Assignment 3:

| Hạng mục | Thiết kế dự kiến ở Assignment 1 | Điều chỉnh tại Assignment 2 (Figma & Prototype) | Lý do UX & Tác động tới Assignment 3 |
| :--- | :--- | :--- | :--- |
| **1. Thời điểm mở khóa mã QR chuyển khoản** | Trong [09 - Critical User Flows](09-%E2%80%90-Critical-User-Flows), sinh viên vừa tạo đơn ở trạng thái `Pending` là màn hình hiển thị mã QR tĩnh của quán ngay lập tức. | **Chỉ mở khóa màn hình thanh toán QR (`S07`) sau khi quán xác nhận còn món (`S09Q`)**; bổ sung màn hình `S07W` (Đang kiểm tra thanh toán), `S09P` (Đã thanh toán) và màn hình đối soát thủ công `H11` bên quán (mã giao dịch `CB8842`). | Tránh tình trạng sinh viên chuyển tiền xong thì quán báo hết món/từ chối đơn vào giờ cao điểm (`11:00–13:00`), gây phiền toái hoàn tiền thủ công. Vẫn dùng QR tĩnh kèm cú pháp gợi ý nên độ phức tạp code ở A3 không tăng nhiều. |
| **2. Hủy đơn chủ động khi còn `Pending` & Biên lai** | Mới nêu dưới dạng quy tắc nghiệp vụ ở trang `09` mục 4 (*"chỉ hủy được khi đơn còn Pending"*), chưa phân tách màn hình thao tác cụ thể. | Bổ sung cặp màn hình xác nhận hủy đơn **`S19 → S20`** (chỉ khả dụng khi đơn đang `Pending`) và màn hình biên lai chi tiết **`S23`** xem lại từ Lịch sử đơn (`S14`). | Bảo vệ quyền chủ động của sinh viên nếu đổi ý trước khi bếp nấu, đồng thời giữ đúng quy tắc khóa hủy khi đơn đã chuyển sang `Preparing`/`Delivering`. |
| **3. Hệ thống Edge Cases & Error Handling cho Mobile** | Mới mô tả tổng quát yêu cầu xử lý lỗi nhập liệu/mất mạng (`SYS-04`) và nhánh từ chối (`Rejected`). | Thiết kế đầy đủ **6 màn hình trạng thái biên & phục hồi lỗi**: `S17` (Giỏ hàng trống), `S18` (Không có kết quả), `S21` (Mất kết nối mạng + Thử lại), `S22` (Món vừa hết hàng + Gợi ý đổi món), `S13` (Quán từ chối kèm lý do), `H12` (Quán chưa có đơn chờ). | Đáp ứng đặc thù mạng di động 4G/5G không ổn định quanh KTX và tránh "ngõ cụt" (dead-end) khi món vừa hết lúc cao điểm; các trạng thái rỗng/lỗi giúp frontend A3 xử lý sạch ngay từ đầu. |
| **4. Phân tách Core MVP (code A3) vs. Stretch UI (trình diễn A2)** | Trong [07 - MVP Scope](07-%E2%80%90-Impact%E2%80%90Effort-Matrix-%26-MVP-Scope), Tìm kiếm/Lọc (`F10`) được xếp *Post-MVP*, và Quản lý thực đơn (`F09`) chỉ giới hạn ở nút gạt *Còn hàng / Hết món*. | Bộ UI Assignment 2 có thêm **`S02` (Tìm kiếm)**, **`H09` (Chỉnh sửa món)**, **`H13` (Thêm món mới)** và **`H10` (Báo cáo hôm nay)** để hoàn chỉnh bố cục 4 tab quản lý của quán. | **Kỷ luật phạm vi Assignment 3:** Nhóm vẫn ưu tiên hiện thực **Core MVP (`F01–F09`)** trước (đặc biệt luồng đặt đơn 5 trạng thái + ETA + nút gạt Còn/Hết món). Các màn `S02`, `H09`, `H13`, `H10` là **Stretch Scope** chỉ triển khai khi Core MVP đã chạy ổn định. |
| **5. Kịch bản dữ liệu thống nhất (Single Source of Truth)** | Các mô tả ở A1 dùng ví dụ tổng quát (*quán cơm quanh KTX, hộp cơm 25k–35k, 15–20 phút*). | Chuẩn hóa 1 bộ dữ liệu xuyên suốt toàn bộ 42 màn hình: SV `Nguyễn Văn An`, điểm hẹn `Cổng B2 · KTX khu B`, quán `Bún bò O Xuân (500m)`, đơn `#8842` (`55.000đ + 49.000đ + 5.000đ = 109.000đ`), ghi chú `Không hành, thêm cay`, mã QR `CB8842`. | Giúp người tham gia Usability Testing nhập vai liên tục từ màn hình Sinh viên sang Quán ăn mà không bị rối ngữ cảnh. |

### Những quyết định từ Assignment 1 được giữ nguyên 100%
Dựa trên bằng chứng khảo sát (`n = 12`) tại [05 - Evidence Evaluation](05-%E2%80%90-Evidence-Evaluation-&-Product-Decisions) và [07 - MVP Scope](07-%E2%80%90-Impact%E2%80%90Effort-Matrix-%26-MVP-Scope), Assignment 2 **tiếp tục loại trừ** 5 hạng mục sau để giữ MVP khả thi cho Assignment 3:
1. **Không làm bản đồ Live GPS theo dõi tài xế (`D2`):** Thay bằng **Điểm nhận cố định (`Cổng B2 · KTX khu B`, cùng các điểm hẹn cố định tại khu phòng trọ & chung cư quanh Làng Đại học) + 5 mốc trạng thái + chọn nhanh ETA `15 / 20 / 30 phút`**. *(Làm rõ sự đồng bộ với Landing Page: ngoài sinh viên nội trú KTX, CampusBite phục vụ cả sinh viên ở phòng trọ và chung cư quanh Làng Đại học — giao tới cổng/sảnh điểm hẹn cố định của khu trọ/chung cư mà không cần Live GPS).*
2. **Không làm hệ thống Rating/Review & Bình luận (`D4`):** Chỉ `1/12 (8,3%)` sinh viên khảo sát quan tâm đến tính năng này.
3. **Không tích hợp Payment Gateway / Ví điện tử tự động (`F14`):** Dùng mã QR chuyển khoản tĩnh gắn theo mã đơn (`CB8842`) kết hợp COD và đối soát thủ công (`H11`).
4. **Không làm hệ thống thu phí tự động `1.000 VNĐ/đơn` (`D5`):** Giả định A1 chưa được phỏng vấn chủ quán để xác nhận; MVP chỉ dừng ở việc đếm đơn hoàn tất.
5. **Không làm In-app Chat hay Group Order chia tiền (`US-EX04`):** Dùng ghi chú món nổi bật màu vàng và nút gọi điện nhanh qua trình quay số mặc định của điện thoại.

---

## 3. Bảng truy vết 42 màn hình Figma ↔ User Stories & Phạm vi MVP

### 3.1. Phía Sinh viên (`28` frames: `27` màn hình gốc + `1` bản sao `S08 [QR]`)

| Mã màn hình | Tên frame trên Figma | Luồng chính | User Story / System Req | Hạng mục MVP | Vai trò trong luồng |
| :--- | :--- | :---: | :--- | :---: | :--- |
| `S01` | `S01 · Khám phá` | Flow 1 | `US-ST01`, `US-ST02` | `F01` | Màn hình chính, chọn điểm hẹn mặc định & vào quán `Bún bò O Xuân` |
| `S02` | `S02 · Tìm kiếm` | Flow 1 (Nhánh) | `F10` *(Stretch)* | Stretch UI | Tìm kiếm quán/món theo từ khóa, minh họa bộ lọc |
| `S03` | `S03 · Chi tiết quán` | Flow 1 | `US-ST01` | `F01` | Thực đơn quán, giá bán minh bạch, trạng thái còn/hết món |
| `S04` | `S04 · Chi tiết món` | Flow 1 | `US-ST02` | `F02` | Chọn số lượng & nhập ghi chú khẩu vị (`Không hành, thêm cay`) |
| `S05` | `S05 · Giỏ hàng` | Flow 1 | `US-ST02` | `F02` | Kiểm tra danh sách món, điểm nhận cố định, tổng tiền `109.000đ` |
| `S06` | `S06 · Thanh toán` | Flow 1 | `US-ST02`, `US-ST03` | `F02, F07` | Xác nhận đơn thanh toán Tiền mặt (COD) |
| `S06Q` | `S06Q · Thanh toán · QR` | Flow 2 | `US-ST03` | `F07` | Xác nhận đặt đơn phương thức Chuyển khoản QR (chưa mở mã QR) |
| `S07` | `S07 · Thanh toán QR` | Flow 2 | `US-ST03` | `F07` | Hiển thị mã QR tĩnh + số tiền `109.000đ` + cú pháp `CB8842` sau khi quán duyệt |
| `S07W` | `S07W · Đang kiểm tra thanh toán` | Flow 2 | `US-ST03`, `SYS-02` | `F07` | Trạng thái chờ quán xác nhận đã nhận tiền chuyển khoản |
| `S08` | `S08 · Đơn #8842` | Flow 1 | `US-ST04` | `F04` | Trạng thái `1. Pending` (Chờ quán xác nhận) — nhánh COD |
| `S08 [QR]` | `S08 · Đơn #8842 [QR]` | Flow 2 | `US-ST04` | `F04` | Trạng thái `1. Pending` — bản sao riêng cho Flow 2 để tránh đứt/nhầm dây Flow 1 |
| `S09` | `S09 · Đơn #8842` | Flow 1 | `US-ST04`, `US-ST05` | `F04, F05` | Trạng thái `2. Preparing` + ETA `20 phút` (COD) |
| `S09Q` | `S09Q · Đơn #8842 · Chưa thanh toán` | Flow 2 | `US-ST03`, `US-ST04` | `F04, F07` | Quán đã nhận đơn → Mở khóa nút xem mã QR thanh toán |
| `S09P` | `S09P · Đơn #8842 · Đã thanh toán` | Flow 2 | `US-ST03`, `SYS-02` | `F04, F07` | Hiển thị badge `Đã thanh toán QR` và tiếp tục theo dõi tiến trình nấu |
| `S10` | `S10 · Đơn #8842` | Flow 1, Flow 2 | `US-ST04`, `US-ST05` | `F04, F05` | Trạng thái `3. Delivering` — đang giao ra `Cổng B2 · KTX khu B` |
| `S11` | `S11 · Đơn #8842` | Flow 1 | `US-ST04`, `US-ST05` | `F04, F05` | Trạng thái `4. Arrived` — đã tới điểm hẹn, có nút gọi nhanh |
| `S12` | `S12 · Đơn đã hoàn tất` | Flow 1 | `US-ST04`, `US-ST06` | `F04, F06` | Trạng thái `5. Completed` — hoàn tất nhận món & lưu lịch sử |
| `S13` | `S13 · Quán từ chối đơn` | Flow 4 | `US-ST04`, `SYS-04` | `F03, F05` | Trạng thái `6. Rejected` kèm lý do cụ thể & nút quay lại chọn quán khác |
| `S14` | `S14 · Đơn hàng` | Flow 1 (Tab) | `US-ST06` | `F06` | Danh sách lịch sử đơn đang xử lý và đã hoàn tất |
| `S15` | `S15 · Cá nhân` | Flow 1 (Tab) | `SYS-01` | `F08` | Hồ sơ SV `Nguyễn Văn An` & nút chuyển tường minh sang giao diện Quán ăn |
| `S16` | `S16 · Chọn điểm nhận` | Flow 1 (Nhánh) | `US-ST02` | `F02` | Danh sách điểm nhận cố định chuẩn hóa quanh ĐHQG-HCM |
| `S17` | `S17 · Giỏ hàng trống` | Flow 4 | `SYS-04` | `F02` | Empty state khi chưa có món trong giỏ + CTA quay lại chọn món |
| `S18` | `S18 · Không có kết quả` | Flow 4 | `SYS-04` | Stretch UI | Empty state khi tìm kiếm không khớp món/quán |
| `S19` | `S19 · Hủy yêu cầu đặt món` | Flow 1 (Nhánh) | `SYS-03` | `F02, F04` | Xác nhận hủy đơn khi đơn còn đang ở `1. Pending` |
| `S20` | `S20 · Đơn đã hủy` | Flow 1 (Nhánh) | `SYS-03`, `US-ST06` | `F04, F06` | Xác nhận đơn đã hủy thành công & CTA quay lại Khám phá |
| `S21` | `S21 · Mất kết nối` | Flow 4 | `SYS-04` | Core UX | Error recovery khi mất mạng 4G/Wi-Fi + nút Thử lại |
| `S22` | `S22 · Món vừa hết hàng` | Flow 4 | `SYS-04`, `US-SH04` | `F09` | Chặn đặt đơn khi quán vừa khóa hết món & gợi ý cập nhật giỏ |
| `S23` | `S23 · Chi tiết đơn` | Flow 1 (Nhánh) | `US-ST06` | `F06` | Xem biên lai đầy đủ của đơn cũ từ Lịch sử (`S14`) |

### 3.2. Phía Cửa hàng / Quán ăn (`14` frames)

| Mã màn hình | Tên frame trên Figma | Luồng chính | User Story / System Req | Hạng mục MVP | Vai trò trong luồng |
| :--- | :--- | :---: | :--- | :---: | :--- |
| `H01` | `H01 · Quán Bún bò O Xuân` | Flow 3 | `US-SH01`, `SYS-01` | `F03, F08` | Trang tổng quan Quán ăn giờ cao điểm, thấy nhanh thẻ đơn `#8842` |
| `H02` | `H02 · Đơn hàng` | Flow 3 | `US-SH01` | `F03` | Danh sách đơn tập trung theo trạng thái (`#8842` COD, `#8843` QR) |
| `H03` | `H03 · Xác nhận đơn #8842` | Flow 3 | `US-SH01`, `US-SH02` | `F03` | Xem chi tiết món, banner ghi chú vàng & chọn nhanh ETA `15 / 20 / 30 phút` |
| `H04` | `H04 · Lý do từ chối` | Flow 3 (Nhánh) | `US-SH02` | `F03` | Chọn lý do từ chối sẵn (*Hết món / Quá tải / Đóng cửa*) mà không cần gõ phím |
| `H05` | `H05 · Đang nấu · #8842` | Flow 3 | `US-SH03` | `F04` | Hiển thị ghi chú món nổi bật & nút 1 chạm chuyển sang `Đang giao` |
| `H06` | `H06 · Đang giao · #8842` | Flow 3 | `US-SH03` | `F04` | Trạng thái `Delivering` hướng ra `Cổng B2 · KTX khu B` & nút `Đã tới điểm hẹn` |
| `H07` | `H07 · Chờ khách nhận · #8842` | Flow 3 | `US-SH03` | `F04, F05` | Trạng thái `Arrived` + nút gọi nhanh cho SV + nút `Hoàn tất đơn` |
| `H08` | `H08 · Thực đơn` | Flow 3 (Tab) | `US-SH04` | `F09` | Danh sách món ăn kèm nút gạt bật/tắt `Còn hàng / Hết món` trong 1 chạm |
| `H09` | `H09 · Chỉnh sửa món` | Flow 3 (Nhánh) | `F09` *(Stretch)* | Stretch UI | Giao diện sửa thông tin/giá món ăn trong thực đơn |
| `H10` | `H10 · Báo cáo hôm nay` | Flow 3 (Tab) | `US-SH01` *(Stretch)* | `F06` / Stretch | Thống kê số đơn hoàn tất trong ngày & nút quay về giao diện Sinh viên |
| `H11` | `H11 · Đối soát QR · #8842` | Flow 3 (Nhánh) | `US-ST03`, `US-SH03` | `F07` | Quán kiểm tra giao dịch chuyển khoản `CB8842` / `CB8843` (`109.000đ`) |
| `H12` | `H12 · Không có đơn chờ` | Flow 3 / Flow 4 | `SYS-04` | Core UX | Empty state khi quán đã xử lý hết đơn chờ |
| `H13` | `H13 · Thêm món mới` | Flow 3 (Nhánh) | `F09` *(Stretch)* | Stretch UI | Giao diện thêm món mới vào thực đơn quán |
| `H14` | `H14 · Đã giao thành công` | Flow 3 | `US-SH03` | `F04` | Xác nhận kết thúc đơn `#8842` (`5. Completed`) và quay về danh sách đơn |

---

## 4. Design System & Chất lượng UI/UX Mobile (Tái sử dụng cho Assignment 3)

Để phục vụ trực tiếp quá trình lập trình ở Assignment 3 (không chỉ dừng ở thiết kế minh họa), hệ thống giao diện trên Figma được chuẩn hóa thành Design System đầy đủ:

* **Design Tokens (38 Local Variables — Bộ `CampusBite`, chế độ `Light`):**
  * **Màu thương hiệu:** `brand/primary` (`#425B9A`), `brand/sky` (`#76C0EC`), `brand/pink` (`#FF95A5`).
  * **Màu nền & Chữ:** `surface/app` (`#FFF6DC`), `surface/card` (`#FFFFFF`), `surface/subtle` (`#F4F5F7`), `surface/canvas` (`#FFFBF2`), `text/ink` (`#223052`), `text/secondary` (`#5C6B90`), `border/subtle` (`#E8DFC8`), `border/control` (`#E3E7EF`).
  * **Màu ngữ nghĩa trạng thái:** `state/success-strong` (`#007A53`) / `state/success-bg` (`#E6F4ED`), `state/warning` (`#B25E09`) / `state/warning-bg` (`#FFF0D9`), `state/danger` (`#B3261E`) / `state/danger-bg` (`#FCEDEA`), `state/info-bg` (`#EAF3FC`).
* **Hệ thống Component & Typography:** **60 Local Components (`CB/*`)** dùng chung (nút bấm, thẻ đơn hàng, badge trạng thái, bottom bar, banner cảnh báo), **14 Text Styles**, và **17 Lucide Icons (24px)**. Trên bản trình bày Behance tiếng Việt sử dụng font **Be Vietnam Pro** để bảo đảm hiển thị dấu tiếng Việt rõ nét ở mọi kích cỡ chữ.
* **Tuân thủ đặc thù Mobile (Apple HIG / Material Design & WCAG AA):**
  * Chuẩn khung màn hình **`390×844`**, khoảng trống vùng an toàn trên/dưới.
  * Vùng chạm (Touch Target) tối thiểu **`≥ 44–48px`**; các nút điều hướng và nút quay lại trong prototype được mở rộng vùng bấm an toàn (`56×56px` cho nút Back, chiều cao `72px` cho Bottom Nav).
  * Độ tương phản văn bản chính (`#223052` trên nền trắng/kem `#FFF6DC`) đạt chuẩn **WCAG AA** để dễ đọc ngoài trời khi đứng nhận hàng ở cổng KTX.
  * **Phân tách ranh giới vai trò (Role Boundary):** Luồng đặt/thanh toán của Sinh viên (Flow 1, Flow 2) và luồng xử lý của Quán (Flow 3) chạy độc lập trong phạm vi vai trò tương ứng, chỉ chuyển đổi qua nút chuyển vai trò tường minh trên `S15` và `H10`.

---

## 5. Kiến trúc Interactive Prototype (4 Flow Starting Points)

Trang `02 · Interactive Prototype` cung cấp 4 điểm bắt đầu rõ ràng để kiểm thử và trình diễn nhanh:

1. **`FLOW 1 · Đặt món COD` (Bắt đầu tại `S01`):** Khám phá quán `Bún bò O Xuân` → chọn món + ghi chú → kiểm tra giỏ hàng → xác nhận COD → theo dõi các mốc `S08 → S09 → S10 → S11 → S12` (tự động chuyển sau `2,5 giây` hoặc bấm chạm trực tiếp) + nhánh chọn điểm nhận (`S16`), tìm kiếm (`S02`), hủy đơn khi `Pending` (`S19 → S20`), lịch sử (`S14 → S23`).
2. **`FLOW 2 · Thanh toán QR` (Bắt đầu tại `S06Q`):** Thuần vai trò Sinh viên — đặt đơn QR (`S06Q`) → chờ quán xác nhận (`S08 [QR]`) → mở khóa nút thanh toán (`S09Q`) → xem mã QR `CB8842` (`S07`) → chờ xác nhận (`S07W`) → hoàn tất trạng thái đã thanh toán (`S09P → S10`).
3. **`FLOW 3 · Quán ăn (Merchant)` (Bắt đầu tại `H01`):** Thuần vai trò Quán ăn — xem danh sách đơn (`H01/H02`) → mở đơn `#8842` (`H03`) → xác nhận ETA `20 phút` (`H05`) hoặc nhánh từ chối (`H04 → H02`) → giao hàng & hoàn tất (`H06 → H07 → H14 → H12`) + đối soát QR `#8843` (`H11`) + quản lý thực đơn gạt Còn/Hết (`H08/H09/H13`) + báo cáo (`H10`).
4. **`FLOW 4 · Edge Cases & Xử lý lỗi` (Bắt đầu tại `S17`):** Trình duyệt nhanh vòng lặp 5 trạng thái biên/lỗi cốt lõi (`S17 → S18 → S21 → S22 → S13 → S17`).

---

## 6. Công bố sử dụng Generative AI (Generative AI Usage Disclosure)

Nhằm tuân thủ quy định liêm chính học thuật của môn học, nhóm **L01_Bo4SiuuuDang** công bố minh bạch phạm vi sử dụng công cụ Generative AI trong Assignment 2:

* **Công cụ đã dùng & Vai trò hỗ trợ:** Nhóm sử dụng trợ lý AI cho việc rà soát cấu trúc tài liệu, biên tập ngôn ngữ tiếng Việt nhất quán giữa Wiki Assignment 1 và Assignment 2, gợi ý bố cục slide trình bày Behance Case Study, và hỗ trợ tự động hóa kiểm tra/nối dây prototype trong Figma qua plugin nội bộ.
* **Phần do nhóm tự thực hiện, kiểm chứng và chịu trách nhiệm hoàn toàn:**
  * Toàn bộ dữ liệu khảo sát sinh viên (`n = 12`) và quan sát thực địa tại Làng Đại học (thực hiện từ giai đoạn Assignment 1).
  * Các quyết định thiết kế sản phẩm, chỉnh sửa ranh giới vai trò giữa Sinh viên và Quán ăn, rà soát từng màn hình và từng tương tác trên Figma Desktop.
  * Hoạt động **Usability Testing trực tiếp với `≥ 3` người dùng ngoài nhóm (`P1–P3`)**, thu thập phản hồi thật và quyết định chỉnh sửa thiết kế (tài liệu hóa trung thực tại trang [12 - Usability Testing & Design Iteration](12-%E2%80%90-Usability-Testing-&-Design-Iteration)).
