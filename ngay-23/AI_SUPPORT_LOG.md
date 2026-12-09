# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn hoặc nhóm làm, và đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-va-nop-bai.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phản biện khả năng bị mô hình miễn phí thay thế (NV1) | Dự báo trong 12 tháng, soạn câu hỏi bổ sung (việc 4) và định dạng đầu ra (phần của việc 1) dễ bị thay thế vì là tác vụ ngôn ngữ và định dạng phổ biến. Đối chiếu lịch theo chiều tuyến, quyền xác nhận của nhân viên và quy tắc lưu dữ liệu phụ thuộc vào quy trình nhà xe (việc 2, 3, 6). | Yêu cầu AI viết các giả thuyết dựa trên đầu vào đã gom ở NV0. | AI đối chiếu nhận định với mô tả quy trình và lỗi ghi trong bài Ngày 21. Mức rủi ro của từng việc sẽ được người làm bài xác nhận ở NV2. |
| Chấm điểm ưu tiên (NV2) | Đề xuất bảy hệ số cho từng việc, ghi căn cứ và chạy script tính điểm, hạng. | Yêu cầu chấm điểm cho tám việc của trợ lý đặt vé xe. | AI đối chiếu mức sẵn sàng với bộ đề và kết quả Ngày 21, ghi rõ các ước lượng, rồi chạy trình kiểm tra của lab để so lại điểm và hạng. |
| Thiết kế mức tự động (NV3) | Viết bốn mức, đề xuất ngưỡng và cỡ mẫu cho ba cổng, lập kịch bản chi phí và chạy script tính chi phí từng mức. | Yêu cầu thiết kế mức tự động cho trợ lý đặt vé xe. | AI đối chiếu giới hạn xác nhận vé với đặc tả Ngày 21, kiểm cỡ mẫu bằng quy tắc ba và dùng cùng cách đo thời gian phản hồi cho ca tự động và ca có người duyệt. |
| Lộ trình và lịch rà soát (NV4) | Xếp các việc vào ba tầng, viết lịch rà soát và đưa ba nguyên nhân thất bại giả định vào đúng điểm xử lý. | Yêu cầu hoàn thiện lộ trình và lịch rà soát cho trợ lý đặt vé xe. | AI đối chiếu ngày giao và ngày quyết định với từng cổng, kiểm lại ngưỡng chi phí theo bảng C và chạy trình tự kiểm cho lộ trình cùng lịch rà soát. |
| Slide lãnh đạo và kiểm bài (NV5) | Rút gọn lộ trình thành năm ô, dựng slide PDF và soạn câu trả lời cho hai câu hỏi của lãnh đạo. | Yêu cầu làm slide và chuẩn bị nộp bài. | AI đối chiếu ngưỡng 97%, 500 ca, 0 lỗi nghiêm trọng và các mốc 30/60/90 với bảng cổng và lộ trình. Ngân sách 1 triệu đồng và 8 giờ chuyên gia được ghi là đề xuất. |
