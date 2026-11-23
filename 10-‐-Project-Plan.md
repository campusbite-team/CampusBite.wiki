# 10 - Project Plan

## 1. Mục tiêu

Kế hoạch dự án CampusBite xác định các giai đoạn chính từ hoàn thiện định hướng sản phẩm đến xây dựng, tích hợp và kiểm thử MVP. Kế hoạch giúp nhóm thống nhất mục tiêu, thứ tự thực hiện, kết quả cần đạt và cách theo dõi tiến độ.

Kế hoạch được xây dựng dựa trên phạm vi MVP hiện tại, các user stories, critical user flows và bằng chứng nghiên cứu đã thu thập. Đây là kế hoạch dự kiến, có thể được điều chỉnh khi nhóm thu thập thêm bằng chứng hoặc phát hiện rủi ro trong quá trình phát triển.

## 2. Nguyên tắc lập kế hoạch

- **Bám sát MVP:** Ưu tiên những chức năng cần thiết để hoàn thành luồng đặt đơn của sinh viên và luồng tiếp nhận, xử lý đơn của cửa hàng.
- **Có cơ sở:** Công việc phát triển cần liên kết với user needs, user stories, yêu cầu hệ thống hoặc giả thuyết đã xác định.
- **Phân biệt kế hoạch và kết quả:** Một giai đoạn chỉ được xem là hoàn thành khi đáp ứng tiêu chí đầu ra tương ứng.
- **Linh hoạt theo bằng chứng:** Những quyết định chưa được xác thực, đặc biệt liên quan đến quy trình cửa hàng, điểm nhận món và mô hình thu phí, sẽ được xem xét lại khi có dữ liệu mới.
- **Minh bạch tiến độ:** Công việc cụ thể, người phụ trách, trạng thái và milestone được quản lý trên GitHub Projects.

## 3. Các giai đoạn chính

### Phase 1 — Project Foundation & Product Discovery

**Mục tiêu:** Hoàn thiện nền tảng dự án và xác định phạm vi MVP có cơ sở.

**Công việc chính:**
- Hoàn thiện Project Direction và Mobile Product Rationale.
- Tổng hợp Critical Assumptions và Evidence Plan.
- Phân tích kết quả khảo sát sinh viên và các giải pháp thay thế.
- Đánh giá bằng chứng, ghi nhận các quyết định sản phẩm và những điểm chưa chắc chắn.
- Hoàn thiện Business Canvas, Impact–Effort Matrix, MVP Scope, User Stories và Critical User Flows.
- Hoàn thiện GitHub Organization, Wiki và cấu trúc GitHub Projects.

**Kết quả cần đạt:**
- Bộ tài liệu Product Discovery có thể truy xuất và đối chiếu.
- Phạm vi MVP ban đầu và các luồng nghiệp vụ cốt lõi được xác định.
- Các giả thuyết chưa được kiểm chứng được ghi rõ.
- Kế hoạch phát triển có thể chuyển thành các task cụ thể.

**Tiêu chí hoàn thành:** Các nội dung tài liệu chính đã được rà soát; phạm vi MVP, user stories và user flows nhất quán với nhau; các quyết định quan trọng có bằng chứng hoặc được đánh dấu là giả thuyết.

### Phase 2 — MVP Design & Technical Preparation

**Mục tiêu:** Chuẩn bị cấu trúc kỹ thuật và thiết kế đủ để bắt đầu phát triển các chức năng cốt lõi.

**Công việc chính:**
- Xác định kiến trúc tổng quan và công nghệ phù hợp với phạm vi MVP.
- Xác định cấu trúc dữ liệu cơ bản cho cửa hàng, thực đơn, đơn hàng và trạng thái đơn.
- Phác thảo giao diện hoặc prototype mức cần thiết để hỗ trợ triển khai và kiểm thử luồng chính.
- Xác định quy tắc nghiệp vụ, quyền truy cập và cách xử lý lỗi.
- Chuẩn bị cấu trúc repository, môi trường phát triển và quy ước cộng tác.

**Kết quả cần đạt:**
- Cấu trúc kỹ thuật ban đầu.
- Mô hình dữ liệu và quy tắc nghiệp vụ cốt lõi.
- Thiết kế đủ rõ để triển khai các chức năng thuộc MVP.

**Tiêu chí hoàn thành:** Nhóm thống nhất được cách triển khai các luồng chính và có đủ cơ sở kỹ thuật để bắt đầu xây dựng chức năng. Không yêu cầu hoàn thiện UI hoặc thiết kế hệ thống ở mức sản phẩm thương mại.

> **Cập nhật triển khai Phase 2 (Assignment 2):** Chi tiết các quyết định thiết kế, điều chỉnh phạm vi từ A1 → A2, Design System và truy vết 42 màn hình Figma xem tại [11 - Assignment 2: Design Decisions & Scope Alignment](https://github.com/campusbite-team/CampusBite/wiki/11-%E2%80%90-Assignment-2-Design-&-Scope-Alignment); kết quả kiểm thử prototype và cải tiến giao diện xem tại [12 - Usability Testing & Design Iteration](https://github.com/campusbite-team/CampusBite/wiki/12-%E2%80%90-Usability-Testing-&-Design-Iteration).

### Phase 3 — Core Ordering Flow

**Mục tiêu:** Xây dựng luồng đặt đơn cơ bản dành cho sinh viên.

**Công việc chính:**
- Hiển thị danh sách cửa hàng.
- Hiển thị thực đơn và giá món ăn.
- Cho phép chọn món, số lượng và xem lại thông tin đơn.
- Thu thập thông tin cần thiết để giao hoặc nhận đơn.
- Tạo đơn hàng và thông báo kết quả tạo đơn.
- Lưu thông tin đơn hàng để cửa hàng có thể tiếp nhận và xử lý.

**Kết quả cần đạt:** Sinh viên có thể thực hiện luồng từ xem cửa hàng, chọn món đến tạo đơn thành công.

**Tiêu chí hoàn thành:** Luồng đặt đơn hoạt động theo yêu cầu đã xác định; dữ liệu đơn được lưu đúng và các trường hợp lỗi cơ bản được xử lý.

### Phase 4 — Shop Order Processing & Order Status

**Mục tiêu:** Xây dựng luồng tiếp nhận và xử lý đơn của cửa hàng, đồng thời cho phép sinh viên theo dõi trạng thái.

**Công việc chính:**
- Cho phép cửa hàng xem danh sách đơn mới.
- Hiển thị thông tin chi tiết đơn hàng.
- Cho phép cửa hàng chấp nhận hoặc từ chối đơn theo quy tắc nghiệp vụ.
- Cho phép cửa hàng cập nhật trạng thái trong quá trình chuẩn bị và bàn giao.
- Hiển thị trạng thái mới nhất cho sinh viên.
- Kiểm soát tính nhất quán của trạng thái và dữ liệu giữa các bên.

**Kết quả cần đạt:** Luồng xử lý đơn của cửa hàng được kết nối với luồng đặt đơn của sinh viên.

**Tiêu chí hoàn thành:** Đơn được chuyển qua các trạng thái hợp lệ; thông tin sinh viên nhìn thấy phản ánh đúng trạng thái đã được hệ thống ghi nhận.

### Phase 5 — Integration & Testing

**Mục tiêu:** Kiểm tra khả năng hoạt động xuyên suốt của MVP và phát hiện các vấn đề cần sửa.

**Công việc chính:**
- Tích hợp luồng đặt đơn và luồng xử lý đơn.
- Kiểm thử các trường hợp thành công, từ chối đơn, nhập dữ liệu không hợp lệ và lỗi khi tạo hoặc cập nhật đơn.
- Kiểm tra quyền truy cập và tính nhất quán của trạng thái.
- Kiểm thử các luồng chính với người dùng phù hợp nếu điều kiện cho phép.
- Ghi nhận lỗi, mức độ ảnh hưởng và kết quả sửa lỗi.

**Kết quả cần đạt:** MVP có thể thực hiện luồng nghiệp vụ cốt lõi từ lúc tạo đơn đến khi hoàn tất hoặc bị từ chối.

**Tiêu chí hoàn thành:** Các luồng quan trọng hoạt động theo yêu cầu; lỗi nghiêm trọng ảnh hưởng đến việc tạo và xử lý đơn được giải quyết hoặc được ghi nhận rõ nếu chưa thể khắc phục.

### Phase 6 — Evaluation & Iteration

**Mục tiêu:** Đánh giá MVP dựa trên kết quả kiểm thử và bằng chứng mới, từ đó xác định những điều chỉnh cần thiết.

**Công việc chính:**
- Tổng hợp kết quả kiểm thử và phản hồi người dùng.
- Đối chiếu kết quả với các giả thuyết và tiêu chí thành công ban đầu.
- Xác định chức năng cần giữ, sửa đổi, loại bỏ hoặc tiếp tục điều tra.
- Cập nhật User Stories, MVP Scope, Product Decision Log và GitHub Projects khi có thay đổi đáng kể.
- Ghi nhận các hạn chế còn tồn tại và hướng phát triển tiếp theo.

**Kết quả cần đạt:** Có đánh giá rõ ràng về những gì MVP đã thực hiện được, những gì chưa đạt và các quyết định tiếp theo dựa trên bằng chứng.

**Tiêu chí hoàn thành:** Các kết quả quan trọng, hạn chế và thay đổi quyết định được ghi lại; kế hoạch tiếp theo phản ánh tình hình thực tế của dự án.

## 4. Các giả thuyết và phụ thuộc cần theo dõi

Một số nội dung có thể ảnh hưởng đến phạm vi hoặc thứ tự phát triển:

- **Quy trình cửa hàng:** Chưa có dữ liệu khảo sát hoặc phỏng vấn chủ cửa hàng. Quy trình tiếp nhận, xác nhận và cập nhật trạng thái cần được kiểm tra với cửa hàng thực tế.
- **Điểm nhận hoặc bàn giao đơn:** Cần xác minh cách thức nhận món phù hợp với sinh viên và cửa hàng trước khi cố định quy trình.
- **Mô hình thu phí:** Mức phí dự kiến 1.000đ cho mỗi đơn hoàn thành là giả thuyết kinh doanh, chưa phải mức phí đã được thị trường chấp nhận.
- **Theo dõi tài xế trực tiếp:** Chưa nằm trong phạm vi MVP ban đầu. Việc ưu tiên thông báo trạng thái thay cho bản đồ tài xế cần được xem xét lại nếu có bằng chứng cho thấy cách tiếp cận này không đáp ứng nhu cầu người dùng.

Những giả thuyết này không nhất thiết phải được giải quyết hoàn toàn trước khi bắt đầu mọi công việc kỹ thuật. Tuy nhiên, nhóm cần đánh giá mức độ ảnh hưởng của chúng đối với các chức năng liên quan và cập nhật kế hoạch khi có bằng chứng mới.

## 5. Quản lý tiến độ trên GitHub Projects

GitHub Projects là nơi quản lý các task thực tế được phân rã từ những giai đoạn trên. Mỗi task cần có nội dung rõ ràng, người phụ trách, trạng thái và mối liên hệ với milestone phù hợp.

Nhóm sử dụng workflow dự kiến:

**Backlog → To Do → In Progress → Review → Done**

Các milestone đại diện cho những kết quả lớn của dự án. Task cụ thể được tạo từ MVP Scope, User Stories, Critical User Flows và các công việc kỹ thuật cần thiết. Trạng thái phải phản ánh tiến độ thực tế, không chỉ kế hoạch dự kiến.

Khi một quyết định sản phẩm thay đổi, nhóm rà soát các task liên quan và điều chỉnh thứ tự ưu tiên, phạm vi hoặc tiêu chí hoàn thành tương ứng.

**GitHub Project Board:** [CampusBite Project #5](https://github.com/orgs/campusbite-team/projects/5)

## 6. Nguyên tắc điều chỉnh kế hoạch

Kế hoạch này không phải cam kết rằng mọi chức năng đều phải được xây dựng bất kể kết quả nghiên cứu. Khi có bằng chứng mới, nhóm có thể thay đổi vấn đề ưu tiên, MVP, user stories hoặc thứ tự triển khai.

Mọi thay đổi đáng kể cần ghi rõ:
- Quyết định hoặc phạm vi trước khi thay đổi.
- Bằng chứng mới hoặc vấn đề dẫn đến thay đổi.
- Quyết định sau điều chỉnh và lý do.
- Những user stories, chức năng hoặc task bị ảnh hưởng.

Mục tiêu cuối cùng là xây dựng MVP phù hợp với nhu cầu thực tế và nguồn lực của nhóm, đồng thời duy trì khả năng truy xuất từ bằng chứng đến quyết định sản phẩm và công việc phát triển.
