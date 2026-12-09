# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | 100% (24/24) ca gốc đọc được, có đủ trường và ghép đúng mã. | Nếu đạt, dùng đầu ra để đánh giá trích xuất và phản hồi. Nếu còn ca hỏng, sửa định dạng rồi chạy lại cả bộ. | Trưởng kỹ thuật |
| Ngày 60 | ≥ 21/24 ca gốc khớp đủ 8 trường. Bộ kiểm ban đầu có 0 lỗi nghiêm trọng trên ≥ 200 ca đọc được, gồm ≥ 50 ca dễ xác nhận nhầm. Nếu đã thử câu hỏi mẫu theo quyết định ngày 45, yêu cầu ≥ 90% đúng trên ≥ 60 ca thiếu thông tin. Để bật Mức 1, cần ≥ 97% ca đúng hoặc chuyển người đúng trên ≥ 500 ca độc lập và 0 lỗi nghiêm trọng trên ≥ 500 ca đọc được. | Giao bản nội bộ và báo cáo kiểm lỗi. Nếu có ≥ 1 lỗi nghiêm trọng, giữ Mức 0 và sửa cơ chế chặn. Bật Mức 1 giới hạn khi đạt cổng. | Trưởng nhóm sản phẩm xác nhận cổng, trưởng kỹ thuật bàn giao và trưởng ca trực thử |
| Ngày 90 | Đối chiếu Mức 2 với cổng ≥ 98% đúng nghiệp vụ trên ≥ 1.000 ca độc lập, 0 lỗi nghiêm trọng trên ≥ 1.000 ca đọc được và CSAT ≥ 4/5 trên ≥ 100 lượt chấm. Kiểm ≥ 95% log đủ dữ kiện trên ≥ 50 yêu cầu mô phỏng. Trên ≥ 30 ca đo cả hai cách, kiểm thời gian xử lý chủ động trung vị giảm ≥ 20% và biên quy đổi ≥ 60%. Theo dõi số yêu cầu đúng trong 5 phút mỗi tuần. | Mở thử Mức 2 nếu cổng và số đo vận hành đạt, đã hoàn tất phân loại rủi ro. Nếu thiếu mẫu hoặc log, tiếp tục đo ở mức đã qua cổng. Nếu chi phí cao hoặc thời gian giảm dưới 20%, sửa quy trình duyệt trước khi mở rộng. | Trưởng nhóm sản phẩm và trưởng ca quyết, người phụ trách kinh tế sản phẩm xác nhận phép đo chi phí |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại 24 ca gốc, yêu cầu 100% đọc được và ≥ 21/24 khớp đủ 8 trường. Kiểm lại toàn bộ cổng của mức đang chạy, với 0 lỗi nghiêm trọng trên cỡ mẫu tương ứng. Nếu xét thay ở Mức 2 trở lên, tính lại biên và yêu cầu ≥ 60%. | Chạy thử mô hình thay thế trong chế độ có người duyệt, chỉ chuyển khi đạt cổng tương ứng. Nếu mô hình cũ sắp ngừng mà bản thay thế chưa đạt, tắt tự gửi. Dùng bản đã kiểm ở Mức 0 nếu còn khả dụng, hoặc chuyển sang xử lý thủ công. | Trưởng kỹ thuật đề xuất, trưởng nhóm sản phẩm duyệt, trưởng ca thực hiện chuyển mức |
| Giá mô hình thay đổi | Tính lại chi phí/yêu cầu với giá mới và tỷ lệ duyệt đã đo. Biên quy đổi Mức 2 cần ≥ 60%. Với giá trị quy đổi 3.000 đồng/yêu cầu, ngưỡng chi phí là ≤ 1.200 đồng/yêu cầu. | Nếu vượt ngưỡng, hoãn mở rộng, đo và giảm công duyệt hoặc thử cấu hình ít tốn hơn qua cùng cổng. Xem xét tiếp tục khi biên đạt lại 60%. | Người phụ trách kinh tế sản phẩm tính lại, trưởng nhóm sản phẩm quyết |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Kiểm phương án trên cùng bộ ≥ 1.000 ca nếu định thay cho Mức 2. Yêu cầu ≥ 98% đúng nghiệp vụ, 0 lỗi nghiêm trọng, đạt cổng CSAT và chi phí/yêu cầu thấp hơn phương án nội bộ. | Nếu đạt cổng và giữ được quyền xác nhận của nhân viên cùng quy tắc xử lý dữ liệu, xem xét mua phần dùng chung. Giữ triển khai nội bộ nếu các tiêu chí chưa đạt. | Trưởng nhóm sản phẩm quyết cùng trưởng ca và người phụ trách kinh tế sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Kiểm 100% yêu cầu áp dụng với luồng Zalo và bằng chứng đáp ứng tương ứng. Nếu có ≥ 1 yêu cầu áp dụng chưa có bằng chứng hoặc hạn đến trước mốc triển khai, đánh dấu phần bị ảnh hưởng. | Dừng mở rộng phần bị ảnh hưởng, đưa hạn áp dụng vào lộ trình, bổ sung biện pháp và bằng chứng trước khi cho chạy lại. | Người phụ trách tuân thủ xác định yêu cầu, trưởng nhóm sản phẩm quyết mốc triển khai |

Mốc ngày 45 dùng để soát bộ đề ≥ 200 ca và mức đồng thuận ≥ 90% trên 50 ca chấm độc lập. Người phụ trách tuân thủ kiểm 100% điểm lưu có người chịu trách nhiệm, quyền truy cập và hạn lưu, đồng thời kiểm 0 ca lộ dữ liệu định danh thô trên 30 ca giả lập. Trưởng nhóm sản phẩm chỉ mở thử nội bộ câu hỏi bổ sung khi đầu ra đạt 24/24 ca gốc và đã có ≥ 60 ca thiếu thông tin có đáp án.

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Khách tin rằng đã có vé vì AI báo xác nhận khi nhân viên chưa xử lý. | Điều kiện dừng | Dòng 8 tầng Bây giờ quy định giữ Mức 0 nếu có lỗi nghiêm trọng và tắt tự gửi ngay khi lỗi xuất hiện trong vận hành. [Lộ trình ba tầng](3-lo-trinh-ba-tang.md) |
| 2 | Đầu ra lệch cấu trúc hoặc mất mã ca làm nhân viên bỏ sót yêu cầu và số liệu đánh giá không phản ánh đủ các ca. | Việc tầng Bây giờ | Dòng 1 tầng Bây giờ đưa chuẩn hóa đầu ra thành việc chính. [Lộ trình ba tầng](3-lo-trinh-ba-tang.md) |
| 3 | Nhà cung cấp ngừng mô hình trước khi bản thay thế đạt cổng, làm gián đoạn luồng trả lời Zalo. | Rủi ro theo dõi | Dòng “Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng” ở mục A quy định kiểm lại cổng và chuyển sang xử lý thủ công nếu cần. [Lịch rà soát](#a--lịch-rà-soát) |
