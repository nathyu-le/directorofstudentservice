# UniSupport — Team Charter

## 1. Ban quản lý và đội thực thi

Ban quản lý dự án là Nhóm 5 Solo Leveling, chịu trách nhiệm về hồ sơ, kế hoạch và quyết định của nhóm. Danh sách thành viên và phân công thực tế cần xác nhận.

**Đội thực thi (Mô phỏng)** gồm bốn vị trí, mỗi vị trí một người giả định. Dùng nguồn lực và trần giờ trong [Master Plan](UniSupport_Master_Plan.xlsx), sheet Resources. **Khách hàng (Mô phỏng)** là Aurora University. Đại diện Phòng Công tác Sinh viên có thẩm quyền theo [quy trình CR](docs/05-project/change-control.md).

| Vai trò theo proposal | Việc chịu trách nhiệm | Người review đầu ra |
| --- | --- | --- |
| PM/BA | Làm rõ yêu cầu, quản lý PRD/AC, chuẩn bị task, sắp phụ thuộc và lịch, ghi quyết định/thay đổi, kiểm điều kiện hoàn thành | BE/FE/QA review đặc tả và lịch liên quan |
| BE | Schema/seed, query/API, session/quyền, transaction và tính nhất quán, đóng gói môi trường chạy | FE review contract/kết nối; QA kiểm hành vi và dữ liệu |
| FE | Màn hình desktop/mobile, trạng thái giao diện, validation, kết nối API và hiển thị lỗi | BE review contract; QA kiểm thao tác và khả năng sử dụng |
| QA/tài liệu | Fixture/case, thực thi và evidence, bug/retest/regression, phép đo mục tiêu và hướng dẫn chạy lại | PM review nội dung; BE/FE review môi trường và tính tái lập |

Mỗi task có một owner. Reviewer không thay owner; người viết không tự xác nhận review của mình. Điều phối là quyền nghiệp vụ trong prototype, không thêm người hoặc vai trò dự án ngoài bốn vai trò trên. PM lấy xác nhận từ đại diện được ủy quyền của Phòng Công tác Sinh viên Aurora University (Mô phỏng) khi thay phạm vi hoặc cam kết, không ký thay.

## 2. Quy tắc nhận việc và cập nhật

1. Chỉ nhận task đủ mã, đầu vào, đầu ra, FR/AC/TC liên quan, owner, reviewer, estimate, ngày mục tiêu và predecessor. Chưa có input thì ghi câu hỏi/blocker, không tự bịa quy tắc để code.
2. Mỗi người ưu tiên hoàn tất một việc triển khai trước khi mở việc khác. Nếu cần làm song song, PM kiểm giờ theo ngày và dependency trước khi giao. Có task kéo dài trên Gantt không có nghĩa làm toàn thời gian mỗi ngày.
3. Owner cập nhật sau mỗi phiên: phần đã làm, link đầu ra/build/PR, giờ thực tế, phần còn lại, blocker và dự báo. Không điền actual start/finish, Pass hoặc xác nhận review trước khi xảy ra.
4. Ngày mục tiêu giữ để thấy trễ; forecast và actual ghi riêng. Không đẩy due date âm thầm để xóa dấu trễ. Đổi baseline cần quyết định và phiên bản.
5. Dùng dữ liệu giả lập. Không đưa thông tin sinh viên thật, secret hoặc mật khẩu vào repository/task/evidence.

Mẫu cập nhật task: `Task ID / build hoặc PR / đã làm / actual hours / còn lại / blocker / người cần hỗ trợ / forecast finish`.

## 3. Quy trình từ yêu cầu đến hoàn thành

### 3.1 Làm rõ và chuẩn bị

PM lấy FR từ `docs/05-project/requirements.json`, đối chiếu Markdown và proposal. BE/FE/QA review đầu vào, quyền, trạng thái, trường dữ liệu, lỗi và AC. Câu hỏi chưa đủ nguồn ghi vào Open Questions, không coi thiết kế đề xuất là quyết định đã được đại diện Aurora University (Mô phỏng) duyệt.

Mỗi FR là parent không tính giờ riêng. PM/BA (Mô phỏng) chịu trách nhiệm theo dõi đầu ra, mốc và điều kiện đóng parent issue. Owner từng task con được ghi theo vai trò; mọi task dùng danh mục AC/TC ở [ma trận truy vết](docs/04-acceptance/traceability-matrix.md). Task triển khai gồm:

| Task con | Owner | Đầu vào | Đầu ra và điều kiện chuyển bước |
| --- | --- | --- | --- |
| `.PM.01` | PM | Proposal, FR, câu hỏi mở | Đặc tả và contract có nhận xét BE/FE/QA; các quyết định chưa chốt được chỉ ra |
| `.BE.01` | BE | Contract, schema/seed | Query hoặc mapping dữ liệu đúng FR và index/constraint cần thiết |
| `.BE.02` | BE | Dữ liệu ở BE.01 | Endpoint/logic theo từng bước, trạng thái và công thức của FR |
| `.BE.03` | BE | Endpoint và middleware | Quyền, validation, concurrency/retry/rollback phù hợp; self-check và PR review |
| `.FE.01` | FE | FR, wireframe, contract | Màn hình, dữ liệu nhập/đọc, trạng thái loading/empty/error và thao tác đúng quyền |
| `.FE.02` | FE | UI và backend đã review | Kết nối thật, xử lý HTTP theo contract, self-check desktop/mobile; không lấy mock làm bằng chứng tích hợp |
| `.QA.01` | QA | TC/AC, build và seed | Fixture, actor và dữ liệu biên của FR được chuẩn bị, khả năng chạy được xác nhận |
| `.QA.02` | QA | Build tích hợp và fixture | Toàn bộ TC thuộc FR có actual/result/evidence; Fail tạo bug, Blocked có nguyên nhân |
| `.QA.03` | QA | Kết quả QA.02 | Báo cáo và liên kết bug/retest; lỗi chưa sửa ghi mở, không giả định đã retest |

Các package lịch gom task cùng role/FR theo thứ tự nội bộ. Giờ package là tổng task con, không cộng thêm vào effort. Task cùng package có thể cùng ngày nhưng phải thực hiện tuần tự. FE.01 thiết kế và QA.01 chuẩn bị fixture có thể song song BE sau contract/seed và đầu vào tương ứng. FE.02 cần backend đã self-check; QA.02 cần build tích hợp và fixture. Giữa package dùng Finish-to-Start; không bắt QA chạy trước khi build/fixture sẵn sàng. Đầu ra dùng chung như setup, E2E/NFR/MET và handoff nằm riêng trong Master, không tạo module thứ năm.

### 3.2 Triển khai và review

Owner xác nhận đã hiểu task và input. BE/FE thống nhất contract trước khi tách việc. Branch/PR mang mã task, ví dụ `feat/FR-STU-01-BE-02`. PR ghi FR, phạm vi sửa, cách chạy, kết quả tự kiểm và phần chưa hoàn tất.

Reviewer kiểm theo đặc tả và AC, ghi nhận xét trên PR/task. Owner sửa và gửi lại. Review xong mới merge/tích hợp. BE/FE cung cấp build ID, seed revision và cấu hình cho QA; review code không thay thực thi test.

### 3.3 Kiểm thử, bug và retest

QA reset fixture để case trước không ảnh hưởng case sau, thực hiện đúng actor/data/steps. Case quyền gọi API trực tiếp; case ghi kiểm dữ liệu/version/history; case báo cáo đối chiếu tập nguồn và biên kỳ. Ghi một trong bốn giá trị:

- `Not Run`: chưa chạy.
- `Pass`: đã chạy và actual đáp ứng expected đầy đủ.
- `Fail`: đã chạy nhưng khác expected, có bug ID.
- `Blocked`: chưa chạy được, có nguyên nhân và người cần hỗ trợ.

Bug ghi `FR / TC / build / môi trường / dữ liệu / bước tái hiện / expected / actual / severity / evidence / owner / retest`. QA và PM thống nhất ưu tiên theo ảnh hưởng. BE/FE sửa, review, cung cấp build mới; QA retest case lỗi rồi regression phần liên quan. Bug chỉ đóng sau retest đạt. Task QA.03 ban đầu là ghi nhận và theo dõi, không giả rằng mọi lỗi đã được sửa trong giờ đó; sửa lỗi có task/budget riêng hoặc change request khi vượt dự toán.

### 3.4 Điều kiện hoàn thành

Task đặc tả/tài liệu cần link phiên bản và review. Task BE/FE cần source/PR, review, build và self-check. Parent FR chỉ hoàn tất khi triển khai tích hợp, mọi AC/TC của FR đã đạt và không còn lỗi chặn. Số TC của mỗi FR lấy từ manifest, không mặc định bốn case.

Sáu mốc MS-01..06 lần lượt xác nhận truy cập đúng quyền; tiếp nhận/theo dõi; điều phối/phối hợp xử lý; trả kết quả/hoàn tất; báo cáo; kiểm chứng/bàn giao. Mỗi mốc có danh sách FR, task bắt buộc và điều kiện nghiệm thu tại `docs/05-project/master-alignment.md`. Hoàn thành nội bộ không đồng nghĩa bên duyệt đã nghiệm thu. [Các phép đo MET (Mô phỏng)](docs/06-product/success-metrics.md) dùng bộ dữ liệu thử.

## 4. Xử lý chặn và điều chuyển nhân sự

Blocker báo ngay khi biết: task, input thiếu, người cần hỗ trợ, việc phía sau bị ảnh hưởng, phương án và ngày dự báo. PM phản hồi trong phiên làm việc kế tiếp theo lịch nhóm chốt. Việc độc lập đủ input vẫn tiếp tục; không phá dependency để đánh dấu xong.

Trước khi cho mượn BE/FE hoặc người khác:

1. Owner báo lịch tham gia thật, giờ dự án khác, nghỉ, task còn lại và giờ cần giữ theo từng ngày trong task hoặc log nhóm. Ô chưa có dữ liệu không phải số 0.
2. PM đối chiếu Start/Due, giờ còn lại, predecessor trong [manifest](docs/05-project/requirements.json) tại `plan.tasks` và các mốc trên Master Gantt. Khoảng trống trên Gantt không chứng minh người đó rảnh.
3. PM tính phần giờ có thể điều chuyển bằng lịch thật đã xác nhận; rà ảnh hưởng tới BE/FE/QA nối tiếp. Sheet Resources là tải dự kiến theo tuần. Khi năng lực thực thay đổi, PM/BA lập lại lịch và rà phân bổ trước khi duyệt.
4. Chốt việc bàn giao, thời gian quay lại, task/mốc bị ảnh hưởng và người xác nhận; sau xác nhận mới điều chỉnh việc ngoài dự án.
5. Đổi baseline theo [quy trình CR](docs/05-project/change-control.md).

Mẫu đề nghị: `Role/người / ngày từ–đến / giờ mỗi ngày / task đang làm / task bị ảnh hưởng / mốc có nguy cơ / cách bàn giao / người xác nhận / ngày quay lại`.

## 5. Giao tiếp và quyết định

Nhóm tự xác nhận kênh chat, giờ tham gia và thời gian phản hồi. Đề xuất họp đầu tuần 20 phút để chốt input/capacity/dependency, cuối tuần 20 phút để review đầu ra/bug/forecast. Đây chưa là lịch mời đã được gửi.

PM ghi quyết định sau họp/chat vào log và task, gồm người xác nhận, lý do, phiên bản, owner và hạn. Vấn đề FR/AC/scope hỏi PM; API/DB/quyền hỏi BE; UI/kết nối hỏi FE; fixture/result/bug hỏi QA. Nếu vắng, owner bàn giao task/branch/build/input/blocker, PM xác nhận người tiếp nhận; không mặc định có người rảnh thay.

### Xử lý bất đồng

1. Người phát hiện ghi ngay vào issue đang bị ảnh hưởng. Hai bên ghi phương án, FR/AC hoặc dữ liệu liên quan, effort và rủi ro của từng phương án. Với bất đồng về expected, dùng phiên bản PRD/OQ đã ghi và bằng chứng tái hiện. Với tranh chấp nguồn lực, dùng WBS, lịch đã xác nhận và dependency.
2. PM/BA lắng nghe hai bên và đưa ra quyết định nội bộ hoặc phương án tạm thời trước cuối ngày làm việc kế tiếp, trong phạm vi đã thống nhất. Nếu có nguy cơ chặn mốc, báo ngay và xử lý trước khi tiếp tục task bị ảnh hưởng. Việc độc lập có thể tiếp tục.
3. Nếu hết hạn vẫn chưa có quyết định, hoặc PM/BA là một bên của bất đồng, một thành viên không liên quan thuộc Ban quản lý dự án ghi nhận, lấy ý kiến và quyết định phần nội bộ. Người tham gia bất đồng không tự phê duyệt. Đổi hành vi, phạm vi, tiêu chí nghiệm thu, giá hoặc mốc đã cam kết phải qua CR, gửi đại diện được ủy quyền của Aurora University (Mô phỏng) theo quy trình bên dưới.
4. Người điều phối ghi trên issue thời điểm, căn cứ, phương án được chọn, người quyết định, người thực hiện, hạn theo dõi và liên kết quyết định/CR. Trong khi chưa có kết luận, ghi Blocked cho task hoặc case bị ảnh hưởng khi có trở ngại thực tế. Giữ expected và kết quả đã ghi cho đến khi có quyết định hợp lệ.

Thay đổi hành vi, phân loại, đánh giá, người duyệt và đồng bộ theo [quy trình CR](docs/05-project/change-control.md). Reviewer tra issue quyết định trước khi nhập PR.

## 6. Lưu đầu ra và đồng bộ

GitHub lưu bản tài liệu, task, bug, feedback, quyết định, PR và milestone. Ngày từng task ghi trong issue, due của milestone là ngày cổng. Đối chiếu dữ liệu phiên bản tại [Master Plan](docs/05-project/master-alignment.md), ghi trạng thái theo đầu ra và gắn bằng chứng QA với build, TC và ngày chạy.

## 7. Xác nhận áp dụng

PM/BA lưu xác nhận lịch và đầu mối thật trong GitHub Issue khi có. Dự toán giờ và dự phòng dùng bản hiện hành của [Master Plan](docs/05-project/master-alignment.md#ngân-sách-và-giới-hạn-nguồn-lực). Số điều chỉnh cần CR trước khi cam kết. Giờ dự phòng chưa giao task; chỉ dùng khi PM ghi nhận nguyên nhân, owner, tác động chi phí/mốc và quyết định. Phân bổ giờ theo task và ngày trong Master vẫn là đề xuất cần review, không là giờ thực tế đã làm. Khi thiếu giờ, ghi chênh lệch và xử lý dự phòng/CR; không tự cắt scope hoặc ghi Done/Pass để vừa ngân sách.

## 8. Review cổng kết quả và bàn giao

PM và QA đối chiếu task/FR/AC với checklist từng milestone; demo trên build xác định và lưu actual/evidence. Issue báo cáo được đóng không có nghĩa FR hoặc milestone đã nghiệm thu. Không đóng milestone khi còn lỗi chặn luồng, sai quyền hoặc sai/mất dữ liệu; ngoại lệ khác cần ghi người có thẩm quyền chấp nhận và tác động. Mốc sau kế thừa điều kiện mốc trước; các task độc lập đủ input vẫn được triển khai song song.

QA-04 chạy E2E-01..07; QA-05 chạy 5 NFR trừ NFR-DEP-01; QA-06 đo 4 MET. BE/FE sửa rồi QA-07 retest/regression; BE-08 và FE-07 chuẩn bị gói/hướng dẫn. QA-10 mới kiểm E2E-08 và NFR-DEP-01 trên môi trường sạch; QA-09 chốt test report, QA-08 rà hồ sơ, PM-08 review rồi PM-09 bàn giao. Thay code sau kiểm chứng phải chạy lại test bị ảnh hưởng.

Giờ và lịch dự kiến dùng [Master Plan](docs/05-project/master-alignment.md). Đối chiếu Capacity Calendar trước khi chốt, vì năng lực theo vai trò vẫn cần xác nhận. Khi nhóm cung cấp lịch thật, PM phải tính lại lịch và tác động trước khi cam kết hoặc cho mượn người. Không coi thay kế hoạch là đã hoàn tất công việc quá khứ.

