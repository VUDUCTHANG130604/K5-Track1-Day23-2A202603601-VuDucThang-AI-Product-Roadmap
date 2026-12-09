# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Chưa thấy file CS9 cho sản phẩm trong thư mục Tuần 5. | Đo thời gian nhân viên xử lý thủ công và khi có AI hỗ trợ. Ước lượng chi phí mô hình, hạ tầng và công duyệt trên mỗi yêu cầu cho NV3 và NV4. |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | Có đặc tả 4 loại yêu cầu, 8 trường trích xuất và quy tắc nhân viên xác nhận vé. Chưa thấy ghi chép phỏng vấn. [Đặc tả Ngày 21](https://github.com/VUDUCTHANG130604/K5-Track1-Day21-Evaluation-as-a-new-PRD/blob/main/ngay-21/1-task.md) | Dùng cho NV1 để viết giả thuyết về trích xuất, hỏi bổ sung và chuyển nhân viên. Xác nhận quy trình với nhân viên trước khi thử. |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | Có kết quả chạy thử trên dữ liệu giả lập. V1 ghép được 19/24 đầu ra theo mã ca và có 15 lỗi xác nhận vé sai thẩm quyền. V2 có 0/24 đầu ra đọc được, nên chưa xác minh được lỗi xác nhận vé ở V2. [Phân tích V1](https://github.com/VUDUCTHANG130604/K5-Track1-Day21-Evaluation-as-a-new-PRD/blob/main/ngay-21/4-analysis.md), [So sánh V1 và V2](https://github.com/VUDUCTHANG130604/K5-Track1-Day21-Evaluation-as-a-new-PRD/blob/main/ngay-21/5-decision.md) | Dùng cho NV1 để ưu tiên sửa định dạng đầu ra và ngăn tự xác nhận vé. Dùng cho NV3 để chọn lỗi nghiêm trọng cần kiểm ở cổng đánh giá. |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | Bộ đề v1.0 có 24 ca giả lập, chia đều 6 nhóm. Cả V1 và V2 đều đạt 0/24 ca theo tiêu chí của bài. Bộ đề v1.1 thêm 2 ca hồi quy chưa dùng để so sánh V1 và V2. [Nhật ký soát bộ đề](https://github.com/VUDUCTHANG130604/K5-Track1-Day21-Evaluation-as-a-new-PRD/blob/main/ngay-21/2-dataset-review.md), [Tiêu chí phát hành](https://github.com/VUDUCTHANG130604/K5-Track1-Day21-Evaluation-as-a-new-PRD/blob/main/ngay-21/3-rubric.md#quality-bar), [Kết quả so sánh](https://github.com/VUDUCTHANG130604/K5-Track1-Day21-Evaluation-as-a-new-PRD/blob/main/ngay-21/5-decision.md) | Dùng bộ 24 ca để so với kết quả Ngày 21. Mở rộng bộ đề lên ít nhất 200 ca, có đáp án và ca lỗi nghiêm trọng, để chuẩn bị cho các cổng đánh giá ở NV3. |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa thấy kế hoạch tuân thủ riêng cho trợ lý đặt vé xe. | Đưa việc phân loại rủi ro vào tầng Bây giờ. Vẽ luồng dữ liệu Zalo, ghi rõ dữ liệu nào được lưu, ai có quyền truy cập và thời hạn lưu. Hoàn tất phân loại trước Mức 2. |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Có báo cáo đánh giá ngoại tuyến, chưa thấy bảng theo dõi thử nghiệm hoặc lịch 30/60/90 cho sản phẩm. | Ghi thời điểm tiếp nhận, gửi phản hồi và kết quả duyệt. Dùng các chỉ số ở mục B để lập lịch rà soát 30/60/90 ở NV4. |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số yêu cầu về vé qua Zalo nhận được phản hồi đầu tiên đúng nghiệp vụ trong vòng 5 phút kể từ khi khách gửi tin (yêu cầu/tuần). Phản hồi cần trả lời đúng lịch, hỏi đúng thông tin còn thiếu hoặc chuyển nhân viên khi cần. Nhân viên chịu trách nhiệm xác nhận vé. Mốc 5 phút là đề xuất để kiểm chứng khi chạy thử.
- Chỉ số đầu vào 1: Tỷ lệ ca khớp đủ 8 trường theo đặc tả trên tổng số ca ở mỗi lượt đánh giá (%). Tính ca có đầu ra không đọc được là ca không đạt.
- Chỉ số đầu vào 2: Tỷ lệ ca có phản hồi đầu tiên đúng nghiệp vụ trên tổng số ca được chọn kiểm mỗi tuần (%). Tính ca thiếu phản hồi hoặc AI tự xác nhận vé là ca không đạt.
- Chỉ số đầu vào 3: Thời gian phản hồi đầu tiên ở phân vị 90 (phút, đo theo tuần), tính từ lúc khách gửi tin Zalo đến lúc phản hồi đầu tiên được gửi qua Zalo. Áp dụng cùng cách đo cho ca do nhân viên gửi và ca gửi tự động.
