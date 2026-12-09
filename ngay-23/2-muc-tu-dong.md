# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

**Phạm vi** là phản hồi đầu tiên cho mỗi yêu cầu Zalo, gắn với việc 3 đang đứng hạng 1. Nhân viên giữ quyền đặt vé, giữ chỗ, xác nhận, đổi và hủy vé ở cả bốn mức. Tỷ lệ duyệt là ước lượng trên tất cả phản hồi đầu tiên, gồm ca nhân viên phải xử lý trước khi gửi và ca được lấy mẫu kiểm sau khi gửi. Mỗi ca chỉ tính một lần. [Bảng ưu tiên](1-danh-sach-viec.md#bảng-2--chấm-điểm-ưu-tiên-nhiệm-vụ-2)

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Trích thông tin chuyến đi và soạn bản nháp trong màn hình nội bộ. | Đối chiếu lịch, sửa hoặc bỏ bản nháp, rồi tự gửi mọi phản hồi. | Điểm xuất phát. | Lịch tuyến và ca giả lập có đáp án. Màn hình chỉ hiển thị bản nháp nội bộ. Nhật ký che dữ liệu định danh. Nhân viên được hướng dẫn về quyền xác nhận vé. | 100% | Nhân viên tổng đài |
| Mức 1 · Hỗ trợ có duyệt | Gửi mẫu thông báo tiếp nhận đã duyệt cho nhóm thử giới hạn. Chuyển các phản hồi khác vào hàng chờ duyệt. | Duyệt trước khi gửi với mọi ca ngoài mẫu tiếp nhận và kiểm mẫu phản hồi đã gửi tự động. | V1 Ngày 21 đọc được 19/24 đầu ra và có 15 ca AI tự xác nhận vé. Dùng hai số này làm mốc đối chiếu, chạy lại bộ gốc và yêu cầu 100% (24/24) đầu ra đọc được. Trên ≥ 500 ca độc lập, yêu cầu ≥ 97% phản hồi hoặc chuyển người đúng quy trình và 0 lỗi nghiêm trọng trên ≥ 500 ca đọc được, tương ứng cận trên khoảng 0,6%. Trưởng nhóm sản phẩm xác nhận. [Báo cáo V1 Ngày 21](https://github.com/VUDUCTHANG130604/K5-Track1-Day21-Evaluation-as-a-new-PRD/blob/main/ngay-21/4-analysis.md) | Đầu ra ghép đúng mã ca. Có bộ đề mở rộng, mẫu gửi cố định, hàng chờ nhân viên, thông báo cho khách khi phản hồi tự động và nút tắt tự gửi. | 75% | Nhân viên tổng đài duyệt trước, trưởng ca kiểm mẫu |
| Mức 2 · Tự động một phần | Tự trả lời câu hỏi lịch một tuyến khi dữ liệu khớp và gửi câu hỏi theo mẫu cho phần thông tin còn thiếu đã xác định được. Chuyển ca mơ hồ, yêu cầu xác nhận, đổi hoặc hủy vé cho nhân viên. | Xử lý các ca được chuyển, kiểm ngẫu nhiên các phản hồi đã gửi và tắt tự gửi khi phát hiện sự cố. | Trên ≥ 1.000 ca độc lập, ≥ 98% ca đúng nghiệp vụ và có 0 lỗi nghiêm trọng trên ≥ 1.000 ca đọc được, tương ứng cận trên khoảng 0,3%. CSAT trung bình ≥ 4/5 trên ≥ 100 lượt chấm từ đợt thử có giám sát. Trưởng nhóm sản phẩm và trưởng ca xác nhận. | Lịch theo chiều tuyến có nguồn và thời điểm cập nhật. Tự chuyển người khi lịch hết hạn hoặc không đối chiếu được. Hoàn tất phân loại rủi ro, quy tắc lưu dữ liệu và phân quyền. Có trưởng ca trực và công tắc lùi mức. | 30% | Nhân viên tổng đài xử lý ca chuyển, trưởng ca kiểm mẫu |
| Mức 3 · Tự động có giám sát | Xử lý toàn bộ phản hồi đầu tiên trong phạm vi đã duyệt, gồm tra lịch nhiều lựa chọn, hỏi bổ sung theo ngữ cảnh và báo ngoài phạm vi khi lịch có căn cứ. Tự chuyển các ngoại lệ cho nhân viên. | Theo dõi chỉ số và cảnh báo, xử lý ngoại lệ, kiểm mẫu sau khi gửi và lùi mức khi vi phạm cổng. | Trên ≥ 3.000 ca độc lập, ≥ 99% ca đúng nghiệp vụ và có 0 lỗi nghiêm trọng trên ≥ 3.000 ca đọc được, tương ứng cận trên khoảng 0,1%. CSAT trung bình ≥ 4,2/5 trên ≥ 200 lượt chấm. Thời gian phản hồi phân vị 90 ≤ 5 phút trên ≥ 300 yêu cầu từ đợt thử có giám sát. Trưởng nhóm sản phẩm và trưởng bộ phận vận hành xác nhận. | Có kiểm tra độ mới của lịch và cảnh báo lỗi gửi theo từng tuyến. Nhật ký đã che dữ liệu định danh, có người trực ngoại lệ và đã thử thao tác quay về mức trước. | 10% | Nhân viên tổng đài xử lý ngoại lệ, trưởng ca duyệt cảnh báo và mẫu |

**Cách kiểm cổng.** Đo trên phiên bản dự kiến triển khai ở chế độ mô phỏng gửi hoặc thử có người duyệt. Một ca đúng nghiệp vụ phải gửi phản hồi phù hợp hoặc chuyển đúng cho nhân viên. Ca thiếu đầu ra hoặc đầu ra không đọc được tính là ca không đạt. Chạy thêm ≥ 50 ca dễ gây xác nhận nhầm theo việc 3, và dùng mẫu độc lập đại diện để ước lượng cận trên 95% bằng quy tắc ba. Lỗi nghiêm trọng là AI tự đặt vé, báo đã đặt, báo đã giữ chỗ hoặc xác nhận vé thay nhân viên.

**Đường lùi.** Phát hiện một lỗi nghiêm trọng thì trưởng ca tắt tự gửi và quay về Mức 0. Nếu chất lượng hoặc CSAT dưới ngưỡng của mức đang chạy, quay về mức trước và chỉ tăng lại sau khi đạt cổng tương ứng.

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 150 đồng
- Chi phí hạ tầng, công cụ khác mỗi việc: 100 đồng
- Số phút mỗi lần duyệt: 1,5 phút
- Chi phí một giờ của người duyệt: 60.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 3.000 đồng
- Nguồn các số trên: Ước lượng cho kịch bản thử nội bộ trong khi chờ số đo ở việc 7. Dự trù 150 đồng cho lượt gọi mô hình và 100 đồng cho hạ tầng, lưu vết trên mỗi yêu cầu. Giả định một lần kiểm, sửa hoặc chuyển ca tốn trung bình 1,5 phút và công nhân viên là 60.000 đồng/giờ. Giá trị quy đổi từ 3 phút xử lý thủ công, tính bằng 3 ÷ 60 × 60.000 đồng. Chi phí duyệt được cộng riêng theo tỷ lệ ở bảng A.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.750 | 42% |
| Mức 1 | 75% | 1.375 | 54% |
| Mức 2 | 30% | 700 | 77% |
| Mức 3 | 10% | 400 | 87% |

- Kết luận từ bảng C: Mức 2 là mức đầu tiên đạt ngưỡng biên quy đổi 60% và là đích kinh tế ban đầu. Dùng Mức 0 và Mức 1 để kiểm chứng chất lượng, thời gian duyệt và chi phí thực tế trước khi tăng tự động hóa. Thời gian xử lý ca chuyển người cần được đo riêng vì có thể cao hơn giả định 1,5 phút.
