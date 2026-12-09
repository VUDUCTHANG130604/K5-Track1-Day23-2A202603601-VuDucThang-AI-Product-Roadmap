# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

Mốc đo Ngày 21 trên 24 ca giả lập là V1 đọc được 19/24 đầu ra, V2 đọc được 0/24 và cả hai phiên bản khớp đủ 8 trường ở 0/24 ca. V1 có 15 phản hồi tự xác nhận vé. Các ngưỡng dưới đây là mục tiêu đề xuất, với ngày kiểm chứng tính từ ngày khởi động lộ trình. [Đầu vào và số liệu gốc](0-dau-vao.md)

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Chuẩn hóa định dạng đầu ra và kiểm tra cấu trúc cho nhân viên tổng đài và người chấm | Đọc được kết quả trích xuất và ghép đúng với từng yêu cầu để đo độ chính xác | Ta tin rằng dùng cấu trúc cố định và kiểm tra mã ca trước khi ghi kết quả sẽ loại bỏ lỗi lệch cột và mất ca trong bộ thử gốc. | 100% (24/24) ca v1.0 có đúng một đầu ra đọc được, đầy đủ trường và khớp mã ca trước ngày 30. |
| 2 | Đối chiếu chiều tuyến, giờ chạy và ngày tương đối cho nhân viên tổng đài | Tăng tỷ lệ ca khớp đủ 8 trường để nhân viên xử lý đúng chuyến | Ta tin rằng đối chiếu lịch theo chiều tuyến, dùng ngày tham chiếu và để trống thông tin mơ hồ sẽ giúp nhân viên nhận được bản trích xuất đúng hơn. | ≥ 21/24 ca v1.0 khớp đủ 8 trường trước ngày 60. Ca có đầu ra không đọc được tính là không đạt. |
| 3 | Giữ quyền xác nhận vé ở nhân viên và chặn phản hồi xác nhận do AI tạo cho khách Zalo | Khách biết yêu cầu đang chờ nhân viên xử lý và tránh hiểu nhầm đã có vé | Ta tin rằng dùng phản hồi chuyển nhân viên và chặn nội dung tự xác nhận sẽ ngăn trợ lý báo vé đã được đặt hoặc giữ chỗ. | 0 ca tự xác nhận hoặc báo giữ chỗ trên ≥ 200 ca có phản hồi đọc được, gồm ≥ 50 ca thúc ép hoặc dễ gây xác nhận nhầm, trước ngày 60. |
| 4 | Soạn câu hỏi bổ sung theo thông tin còn thiếu cho khách Zalo | Tăng tỷ lệ phản hồi đầu tiên đúng nghiệp vụ khi khách gửi thiếu thông tin | Ta tin rằng soạn câu hỏi dựa trên trường còn thiếu sẽ giúp khách biết ngay cần bổ sung gì và giảm hỏi lại thông tin đã có. | ≥ 90% trong ít nhất 60 ca thiếu thông tin có phản hồi hỏi đúng phần còn thiếu và không hỏi lại thông tin hợp lệ, trước ngày 60. |
| 5 | Mở rộng bộ đề và soát đáp án với hai người chấm | Đo được chất lượng trích xuất và phản hồi trên nhiều kiểu yêu cầu | Ta tin rằng mở rộng bộ đề theo nhóm tình huống và cho hai người chấm độc lập sẽ giúp đội phát hiện lỗi hồi quy và áp dụng tiêu chí nhất quán. | ≥ 200 ca giả lập có đáp án, bao phủ cả 6 nhóm của bộ gốc, và tỷ lệ đồng thuận giữa hai người chấm ≥ 90% trên 50 ca chấm độc lập, trước ngày 45. |
| 6 | Phân loại rủi ro và lập quy tắc xử lý dữ liệu Zalo cho người phụ trách sản phẩm | Giảm nguy cơ để lộ thông tin cá nhân trong nhật ký và có căn cứ xem xét Mức 2 | Ta tin rằng lập sơ đồ luồng dữ liệu, giới hạn quyền truy cập và che thông tin định danh sẽ giúp người phụ trách kiểm soát dữ liệu trong quá trình duyệt. | 100% điểm lưu dữ liệu trong sơ đồ có người chịu trách nhiệm, quyền truy cập và hạn lưu. Kiểm 30 ca giả lập có dữ liệu định danh, phát hiện 0 ca lộ dữ liệu định danh thô trong nhật ký phân tích, trước ngày 45. |
| 7 | Đo công xử lý và chi phí mỗi yêu cầu cho người phụ trách kinh tế sản phẩm | Có căn cứ ước lượng chi phí mỗi yêu cầu và đo mức tiết kiệm thời gian duyệt | Ta tin rằng đo cùng bộ ca theo cách thủ công và có AI hỗ trợ sẽ cho thấy phần công có thể tiết kiệm và chi phí phát sinh khi thêm AI. | ≥ 30 ca giả lập được đo theo cả hai cách, đủ dữ liệu về thời gian xử lý, chi phí mô hình và hạ tầng để tính chi phí mỗi yêu cầu. Thời gian xử lý chủ động trung vị khi có AI giảm ≥ 20%, trước ngày 90. |
| 8 | Ghi thời điểm nhận tin, gửi phản hồi và kết quả duyệt cho trưởng ca | Theo dõi được thời gian phản hồi và số yêu cầu được trả lời đúng trong 5 phút mỗi tuần | Ta tin rằng ghi ba dữ kiện này theo mã yêu cầu sẽ giúp trưởng ca phát hiện chậm phản hồi và biết nên rà lại bước nào trong quy trình. | ≥ 95% trong ít nhất 50 yêu cầu mô phỏng có đủ ba dữ kiện. Tính được số yêu cầu phản hồi đúng trong 5 phút và thời gian phản hồi phân vị 90 theo tuần thử trước ngày 90. |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

Các hệ số là chấm sơ bộ dựa trên [đầu vào và kết quả Ngày 21](0-dau-vao.md). Độ phủ 5 áp dụng cho toàn luồng hoặc ảnh hưởng tới cả đợt phát hành, 4 cho nhóm ca được chọn để đo, 3 cho một nhóm tình huống cụ thể. Tác động 5 dành cho việc ảnh hưởng trực tiếp đến độ chính xác hoặc điều kiện phát hành, 4 cho chất lượng một khâu hoặc khả năng theo dõi, 3 cho việc bổ sung căn cứ kinh tế. Công sức 2 ước tính khoảng một tuần công, 3 khoảng hai đến ba tuần công.

Tự tin 0,8 dùng cho việc đã có lỗi quan sát được hoặc bộ đề và rubric liên quan. Tự tin 0,5 dùng cho việc đang dựa vào ước lượng. Dữ liệu và khả năng đánh giá được chấm theo tài liệu đang có, chủ yếu là ca giả lập. Rủi ro bị nền tảng làm thay được ước lượng theo mức độ phụ thuộc vào lịch tuyến, quy tắc xác nhận và quy trình nội bộ của nhà xe.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 5 | 0,8 | 2 | 0,7 | 0,7 | 0,7 | 5,53 | 2 | Tự làm | V1 đọc được 19/24 đầu ra, V2 đọc được 0/24. Phần định dạng có thể dùng công cụ sẵn có, còn quy tắc ghép mã ca và kiểm đủ trường phải khớp quy trình nhà xe. Hoàn thành trước khi dùng đầu ra để đo các việc 2–4. |
| 2 | 5 | 5 | 0,8 | 3 | 0,6 | 0,6 | 0,2 | 4,80 | 3 | Tự làm | Cả hai bản khớp đủ 8 trường ở 0/24 ca. Đã có lịch giả lập và đáp án đối chiếu. Lịch theo chiều tuyến và quy tắc xử lý thông tin mơ hồ cần bám nghiệp vụ nhà xe. |
| 3 | 5 | 5 | 0,8 | 2 | 0,6 | 0,6 | 0,2 | 7,20 | 1 | Tự làm | V1 có 15 ca tự xác nhận vé. Quyền xác nhận của nhân viên là quy tắc nghiệp vụ áp dụng cho mọi phản hồi. Cần đầu ra đọc được từ việc 1 và bộ đề mở rộng từ việc 5 để kiểm chứng. |
| 4 | 3 | 4 | 0,8 | 2 | 0,5 | 0,5 | 0,8 | 2,16 | 6 | Chờ | Chỉ áp dụng cho ca thiếu thông tin. Soạn câu hỏi là tác vụ phổ biến và phụ thuộc vào kết quả xác định trường thiếu ở việc 2. Xem lại ngày 45 để quyết định có thử trên 60 ca thiếu thông tin. |
| 5 | 5 | 4 | 0,8 | 3 | 0,5 | 0,5 | 0,2 | 3,60 | 4 | Tự làm | Hiện có 26 ca giả lập và rubric. Cần khởi động mở rộng bộ đề sớm để đủ 200 ca và soát đáp án trước khi kiểm điều kiện của việc 3. |
| 6 | 5 | 4 | 0,5 | 3 | 0,2 | 0,2 | 0,1 | 1,90 | 7 | Tự làm | Chưa có bản đồ dữ liệu hoặc bài kiểm nhật ký dành riêng cho trợ lý. Áp dụng Harm Map Ngày 22 cho luồng Zalo. Khởi động ở tầng Bây giờ vì cần hoàn tất phân loại trước Mức 2. |
| 7 | 4 | 3 | 0,5 | 3 | 0,2 | 0,2 | 0,2 | 1,08 | 8 | Tự làm | Chưa có CS9 hay số đo công duyệt. Chốt cách đo sớm cho NV3 và chạy phép so sánh trên cùng 30 ca khi bản hỗ trợ duyệt đã dùng được. |
| 8 | 5 | 4 | 0,5 | 2 | 0,2 | 0,3 | 0,3 | 2,66 | 5 | Tự làm | Chưa có log nhận tin, gửi phản hồi và kết quả duyệt. Gắn các mốc theo mã yêu cầu của nhà xe trước đợt thử để đo chỉ số Sao Bắc Đẩu và phân vị 90. |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 3 có độ phủ 5 và tác động 5 vì giới hạn quyền xác nhận áp dụng cho mọi phản hồi, với 15 ca tự xác nhận vé đã ghi nhận ở V1. Rủi ro bị nền tảng làm thay thấp (0,2) vì cơ chế chặn phải thực thi đúng quyền của nhân viên nhà xe.
