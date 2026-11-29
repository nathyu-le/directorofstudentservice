# UniSupport — Milestone và kế hoạch theo đầu ra

Revision 6.3 ngày 29/11/2026 đối chiếu `961ad10`. Sáu mốc mục tiêu và phạm vi 24 FR giữ nguyên. Bản 6.3 có 187 TC chức năng và 18 kiểm tra hệ thống, kèm các điểm kiểm sớm NFR.

## Cách đọc kế hoạch

Milestone là điểm xác nhận kết quả nghiệp vụ, 0h/0 ngày. Task tạo đầu ra có effort và dependency. Các task đủ đầu vào được làm song song; không bắt toàn bộ công việc chờ milestone trước. Milestone kế tiếp kế thừa điều kiện milestone trước. FR có một milestone hoàn tất chính; báo cáo QA không tự chứng minh FR đã đạt mọi AC.

Mốc mục tiêu giữ 12/10/2026–22/01/2027, sáu ngày theo bảng dưới. Phương án dùng thứ Hai đến thứ Sáu, khóa ngày 01/01/2027. Giả định một người mỗi vai trò, 4 giờ/ngày; riêng QA tối đa 5 giờ vào 16/11, 04/12 và 18/12 để chạy sau tích hợp trước cổng. Các ngày đó và lịch nghỉ còn lại cần xác nhận theo OQ-05. Ngày trong plan là lịch mô phỏng và các ô trống không chứng minh nguồn lực rảnh.

| Mã | Kết quả cần đạt | Ngày dự kiến | FR hoàn tất tại mốc |
| --- | --- | --- | --- |
| MS-01 | Truy cập hệ thống đúng quyền | 2026-11-06 | FR-IAM-01, FR-IAM-02, FR-IAM-03 |
| MS-02 | Tiếp nhận và theo dõi yêu cầu | 2026-11-16 | FR-STU-01, FR-STU-02, FR-STU-03, FR-DSP-01, FR-DSP-02 |
| MS-03 | Điều phối và phối hợp xử lý | 2026-12-04 | FR-DSP-03, FR-DSP-04, FR-DSP-05, FR-DSP-06, FR-DSP-07, FR-DSP-08, FR-STU-04 |
| MS-04 | Trả kết quả và hoàn tất hỗ trợ | 2026-12-09 | FR-DSP-09, FR-STU-05, FR-DSP-10 |
| MS-05 | Theo dõi và báo cáo đúng dữ liệu | 2026-12-18 | FR-RPT-01, FR-RPT-02, FR-RPT-03, FR-RPT-04, FR-RPT-05, FR-RPT-06 |
| MS-06 | Kiểm chứng và bàn giao chạy lại được | 2027-01-22 | Nghiệm thu xuyên 24 FR |

## MS-01 — Truy cập hệ thống đúng quyền

Đăng nhập/đăng xuất hoạt động; phiên hết hiệu lực bị từ chối; kiểm quyền và phạm vi dữ liệu trên máy chủ, không chỉ ẩn nút. Tài khoản/danh mục dùng seed, không có chức năng tạo tài khoản mới.

Điều kiện đầu vào/công việc bắt buộc: FR-IAM-01.QA.03, FR-IAM-02.QA.03, FR-IAM-03.QA.03, PM-03, PM-04, BE-03, FE-02, QA-02.

Bằng chứng: build/commit, kết quả test với actual/evidence, PR review và biên bản quyết định. Lỗi chặn khiến mốc chưa đạt dù Issue chuẩn bị báo cáo đã đóng. Không ghi Pass, ngày nghiệm thu hoặc người xác nhận trước khi có thật.

## MS-02 — Tiếp nhận và theo dõi yêu cầu

Sinh viên gửi yêu cầu hợp lệ, thấy đúng hồ sơ của mình; điều phối thấy cùng mã trong hàng chờ và hồ sơ xử lý. Kiểm gửi lặp, validation, quyền đọc và lịch sử công khai/nội bộ theo AC. Các trạng thái chưa có thao tác sinh dữ liệu được kiểm bằng fixture; không coi đó là bằng chứng E2E đã chạy.

Điều kiện đầu vào/công việc bắt buộc: MS-01, FR-STU-01.QA.03, FR-STU-02.QA.03, FR-STU-03.QA.03, FR-DSP-01.QA.03, FR-DSP-02.QA.03, PM-06, BE-04, FE-03, QA-03, QA-RG-02.

Bằng chứng: build/commit, kết quả test với actual/evidence, PR review và biên bản quyết định. Lỗi chặn khiến mốc chưa đạt dù Issue chuẩn bị báo cáo đã đóng. Không ghi Pass, ngày nghiệm thu hoặc người xác nhận trước khi có thật.

## MS-03 — Điều phối và phối hợp xử lý

Phân loại, phân công, đặt hạn, bắt đầu xử lý, cập nhật tiến độ và vòng yêu cầu/bổ sung thông tin hoạt động đúng vai trò, scope, state và version. Kiểm quyền sau đổi người phụ trách, không ghi dữ liệu/lịch sử một phần.

Điều kiện đầu vào/công việc bắt buộc: MS-02, FR-DSP-03.QA.03, FR-DSP-04.QA.03, FR-DSP-05.QA.03, FR-DSP-06.QA.03, FR-DSP-07.QA.03, FR-DSP-08.QA.03, FR-STU-04.QA.03, QA-RG-03.

Bằng chứng: build/commit, kết quả test với actual/evidence, PR review và biên bản quyết định. Lỗi chặn khiến mốc chưa đạt dù Issue chuẩn bị báo cáo đã đóng. Không ghi Pass, ngày nghiệm thu hoặc người xác nhận trước khi có thật.

## MS-04 — Trả kết quả và hoàn tất hỗ trợ

Ghi kết quả, sinh viên đọc kết quả và phản hồi; đóng yêu cầu theo đúng điều kiện trong PRD. Không thêm email, SMS hay xuất file. Xác nhận đọc tiến độ/lịch sử liên quan không bị hồi quy.

Điều kiện đầu vào/công việc bắt buộc: MS-03, FR-DSP-09.QA.03, FR-STU-05.QA.03, FR-DSP-10.QA.03, PM-07, QA-RG-04.

Bằng chứng: build/commit, kết quả test với actual/evidence, PR review và biên bản quyết định. Lỗi chặn khiến mốc chưa đạt dù Issue chuẩn bị báo cáo đã đóng. Không ghi Pass, ngày nghiệm thu hoặc người xác nhận trước khi có thật.

## MS-05 — Theo dõi và báo cáo đúng dữ liệu

Sáu báo cáo đúng tập nguồn, phạm vi quyền, bộ lọc, biên thời gian và công thức PRD; đối chiếu với fixture có expected xác định. Bản tích hợp đủ 24 FR; không có chức năng xuất dữ liệu ngoài baseline.

Điều kiện đầu vào/công việc bắt buộc: MS-04, FR-RPT-01.QA.03, FR-RPT-02.QA.03, FR-RPT-03.QA.03, FR-RPT-04.QA.03, FR-RPT-05.QA.03, FR-RPT-06.QA.03, BE-05, FE-04, QA-RG-05.

Bằng chứng: build/commit, kết quả test với actual/evidence, PR review và biên bản quyết định. Lỗi chặn khiến mốc chưa đạt dù Issue chuẩn bị báo cáo đã đóng. Không ghi Pass, ngày nghiệm thu hoặc người xác nhận trước khi có thật.

## MS-06 — Kiểm chứng và bàn giao chạy lại được

Có kết quả thật của 187 TC chức năng và 18 kiểm tra hệ thống; đối chiếu toàn bộ AC. Không còn lỗi chặn luồng, sai quyền hoặc làm mất/sai dữ liệu; lỗi khác phải có ghi nhận tác động và quyết định chấp nhận. Có build/commit, test report, source/seed/guide và bằng chứng người khác chạy lại. Kết quả MET dưới mục tiêu phải được báo cáo, không tự coi đạt; xác nhận nghiệm thu bởi người có thẩm quyền, không giả chữ ký.

Điều kiện đầu vào/công việc bắt buộc: MS-05, PM-09, PM-05, QA-08, QA-09, QA-10.

Bằng chứng: build/commit, kết quả test với actual/evidence, PR review và biên bản quyết định. Lỗi chặn khiến mốc chưa đạt dù Issue chuẩn bị báo cáo đã đóng. Không ghi Pass, ngày nghiệm thu hoặc người xác nhận trước khi có thật.

## Ngân sách và giới hạn nguồn lực

324,65 giờ kế hoạch gồm PM/BA 53 giờ, BE 101,5 giờ, FE 66 giờ và QA 104,15 giờ. Giữ 32 giờ dự phòng chưa phân bổ, tổng đề xuất 356,65 giờ. So với bản 6.2, tăng 30,65 giờ QA và 6 giờ sửa lỗi BE/FE. Đây là dự toán điều chỉnh, vượt mốc tham chiếu 320 giờ của bản 6.2 và cần phê duyệt CR trước khi cam kết. PM-05 giữ một giờ theo dõi mỗi tuần.

## GitHub, Excel và dữ liệu chuẩn

[Manifest](requirements.json) là nguồn task, FR, ngày, giờ, predecessor và FR → milestone (trường `traceability[].milestone`). [Workbook](../../UniSupport_Master_Plan.xlsx) gồm Master_Gantt, Milestones, WBS, Resources và Change log. Mỗi task công việc có một issue và mốc đích. Issue cha FR không cộng effort. GitHub milestone due là ngày cổng, ngày task giữ trong body.

Mỗi Issue ghi input/output/DoD, link PRD, AC/TC, role, estimate, start/due và links predecessors. Assignee chưa gán khi chưa biết người thật. Link trong body chỉ là truy vết; không tuyên bố đã tạo native dependency. Tiến độ đóng Issue không thay kiểm tra điều kiện nghiệm thu. TC đi theo các task QA hiện có và định mức mới trong sheet QA Estimates. Rà effort qua [R-08](risk-register.md) và [OQ-08](open-questions.md).

Áp dụng [quy trình CR](change-control.md) khi đổi phạm vi, ngày, giờ hoặc phụ thuộc. Gantt phản ứng theo Start/Due, kế hoạch phân bổ và successor cần được rà khi lập lại lịch.

## Kiểm thử và thứ tự bàn giao

Điểm kiểm sớm theo [NFR của PRD](../01-overview/non-functional-requirements.md) trên các task QA trước MS-01 đến MS-05. QA ghi bằng chứng trên issue liên quan. FE tự kiểm giao diện trên các task tích hợp hiện có.

Fixture và FE.01 được chuẩn bị sau contract, song song với BE khi đủ đầu vào. FE.02 chỉ tích hợp khi backend tương ứng đã self-check. QA.02 chỉ chạy sau fixture và FE.02. Kiểm quyền/validation/concurrency được kiểm ở từng FR từ sớm, không để tới cuối.

QA-04 chạy E2E-01..07; QA-05 chạy 5 NFR trừ DEP; QA-06 đo 4 MET. BE/FE sửa trước QA-07 retest/regression. BE-08 và FE-07 chuẩn bị gói/hướng dẫn, sau đó QA-10 chạy E2E-08 và NFR-DEP-01 trên môi trường sạch. QA-09 chốt test report sau QA-10; QA-08 rà hồ sơ; PM-08 review rồi PM-09 bàn giao. Không kiểm chạy lại trước khi có gói/hướng dẫn. Thay code sau kiểm chứng phải đánh giá và chạy lại test bị ảnh hưởng.

## Hồi quy trước các mốc

MS-01 dùng bộ ca IAM để lập kết quả gốc. Từ MS-02, QA chạy các ca dưới đây trên build đã có đầu vào, bao gồm ca thuộc phần đã giao. PM/BA xem kết quả trước khi xác nhận cổng. Với đầu vào cùng ngày, chạy tích hợp trước, hồi quy sau, rồi mới trình nghiệm thu.

| Mốc | Task QA | Giờ dự kiến | Ca chọn trước |
| --- | --- | --- | --- |
| MS-02 | [QA-RG-02](https://github.com/nathyu-le/directorofstudentservice/issues/284) | 2 | TC-IAM-02-03, TC-IAM-03-03, TC-STU-01-04, TC-DSP-01-01 |
| MS-03 | [QA-RG-03](https://github.com/nathyu-le/directorofstudentservice/issues/285) | 2 | TC-STU-01-04, TC-STU-03-05, TC-DSP-04-04, TC-STU-04-05 |
| MS-04 | [QA-RG-04](https://github.com/nathyu-le/directorofstudentservice/issues/287) | 1.75 | TC-STU-03-05, TC-STU-04-05, TC-DSP-09-01, TC-STU-05-04, TC-DSP-10-01 |
| MS-05 | [QA-RG-05](https://github.com/nathyu-le/directorofstudentservice/issues/286) | 1.75 | TC-IAM-03-06, TC-DSP-10-01, TC-RPT-02-04, TC-RPT-05-04, TC-RPT-06-07 |

Bốn lượt hồi quy dùng 7,5 giờ theo số ca chạy lại, NFR sớm và thời gian chuẩn bị. QA-04/05/07 vẫn có đủ dự toán cho E2E, NFR trên build tích hợp và retest theo rủi ro, với căn cứ trong sheet QA Estimates.

## Căn cứ ước lượng kiểm thử và sửa lỗi

Mỗi ca chức năng được xếp theo mức thao tác trong [danh mục kiểm thử](requirements.json): 8 phút cho ca một thao tác, 14 phút cho ca đối chiếu quyền, dữ liệu, số liệu hoặc biên, 22 phút cho ca nhiều lượt gửi, lỗi giao dịch, tranh chấp phiên bản hoặc cấu hình phức tạp. Định mức gồm lưu kết quả và bằng chứng. Mỗi FR thêm 5 phút chuẩn bị/reset và làm tròn lên 15 phút. Với FR-STU-01, 11 ca gồm 4 × 8, 4 × 14 và 3 × 22 phút, cộng 5 phút bằng 159 phút, làm tròn thành **2,75 giờ**, so với 1,2 giờ trước. Toàn bộ 187 ca có 87 ca mức 8, 71 ca mức 14 và 29 ca mức 22; sheet QA Estimates đối chiếu chi tiết với các task QA.02, hồi quy và kiểm thử dùng chung.

Dự toán sửa lỗi gồm 3 tình huống NFR ở BE-06, 5 lỗi nghiệp vụ/API/dữ liệu ở BE-07 và 3 lỗi giao diện ở FE-06, cùng giờ tích hợp và tự kiểm. Đây là kịch bản tải mô phỏng. Đếm một lần với lỗi trùng, không xem số giả định là số lỗi đã phát hiện. QA-07 dự toán riêng giờ xác nhận lại lỗi và hồi quy. Sau lần chạy đại diện, đo thời gian thao tác, đối chiếu và ghi bằng chứng. Sai lệch, thiếu người hoặc lỗi vượt kịch bản thì xử lý theo [R-08](risk-register.md) và [OQ-08](open-questions.md).

## Điều kiện cho mượn nhân sự

Cần lịch tham gia thật, effort còn lại, task/nguồn lực đang chặn, hạn quay lại và tính lại ảnh hưởng mọi successor/milestone. 4h/ngày chỉ là giả định lập lịch, không là số giờ rảnh đã xác nhận. Chưa có các dữ liệu đó thì không kết luận cho mượn được.

## Lịch sử thay đổi

6.3 bổ sung dự toán theo ca, khóa 01/01/2027, cập nhật ngày task chịu ảnh hưởng và giữ sáu cổng mục tiêu. Giờ và ngày mới được ghi vào Change log.

Bản 6.1 ngày 25/11/2026 thêm bốn sheet và điểm kiểm sớm. Theo Resources, tải BE cao nhất tuần 4 (18 giờ) và tải QA cao nhất tuần 2 (10,5 giờ). Nếu BE giảm còn 2 giờ/ngày, tuần 4 là tuần đầu vượt tải (8 giờ). Cần lập lại thứ tự và dự báo MS-01 vì đây là tuần kết thúc cổng MS-01. Người xác nhận ghi tại Change log khi có quyết định.

Thay MS-01..06 cũ theo tuần bằng sáu cổng kết quả trên; giữ mã milestone để không mất liên kết. Giữ nguyên mã task để truy vết nhưng đổi tên công việc dùng chung còn gắn W6/W7/W11/W14/W15. Không thêm tạo tài khoản, email/SMS hoặc xuất dữ liệu từ ảnh minh họa. Phạm vi chức năng và form đặc tả giữ nguyên.
