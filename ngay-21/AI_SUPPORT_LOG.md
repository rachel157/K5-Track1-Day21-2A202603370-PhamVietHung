# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Xem [hướng dẫn nộp bài](../docs/08-submission.md).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Chọn nhiệm vụ và chốt đặc tả | Đề xuất thu hẹp phạm vi đánh giá đến một lượt hỏi–đáp dựa trên học liệu đã duyệt. Soạn đặc tả đầu vào, JSON và ca biên. | Chọn trợ giảng Owlly và chốt quy ước báo thiếu bằng chứng nếu thiếu căn cứ cho bất kỳ vế nào. | AI đối chiếu 6 ca biên với nhãn và nguồn trong dataset. |
| Dataset và soát đáp án | Soạn ca giả lập, đối chiếu với CSV, làm rõ đáp án O03 và tạo ví dụ minh họa bất đồng. AI cũng thực hiện một lượt giải mô phỏng. | Cung cấp kết quả của 5 ca và xác nhận đây là câu trả lời do bạn cùng bàn tự giải. | AI đối chiếu kết quả được cung cấp với dataset. Cả 5/5 ca khớp trạng thái và nguồn. Nhật ký ghi bảng soát thực tế và ví dụ minh họa ở hai mục riêng. |
| Rubric và ngưỡng | Soạn tiêu chí bằng luật, thang nội dung 0–2, cờ lỗi nghiêm trọng, prompt Judge và luật quyết định. | Yêu cầu chốt các tiêu chí và ngưỡng trước lượt v1. | Lịch sử Git ghi rubric trước kết quả v1. AI kiểm các ví dụ Ship, Iterate và Revert. |
| Chạy v1 và kiểm Giám khảo | Chạy từng ca với Codex CLI và `gpt-6-luna`, lưu đầu ra thô, chấm bằng luật và phiên Giám khảo riêng, đọc lại các đầu ra để rà lỗi nghiêm trọng. | Chấm tay 8 ca đại diện và báo cả 8 ca được 2/2 điểm nội dung. | Điểm tay khớp điểm Giám khảo 8/8 ca. Mẫu toàn điểm 2 nên chưa kiểm được khả năng phân biệt mức 0 và 1. |
| Chạy v2 và ra quyết định | Sửa prompt dựa vào O18, chạy lại cùng 20 ca với cùng model và cách chấm, tổng hợp kết quả và áp dụng luật đã chốt. Soạn ca mới cho lần đánh giá sau. | Yêu cầu chạy lại và hoàn thiện hồ sơ theo rubric đã chốt. | Đối chiếu mã ca, tiêu chí, nhóm tình huống và số lỗi nghiêm trọng giữa hai bản. Ghi kết quả trong [quyết định](5-decision.md). |
