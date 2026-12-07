# 5 · Cải thiện và quyết định

Theo [Bước 5](../docs/07-improve.md), chỉ sửa prompt một lần và chạy lại toàn bộ dataset bằng cùng model và cách chấm.

## Thay đổi và bằng chứng

Ở O18, v1 trả đúng `insufficient_evidence` và trích dẫn rỗng nhưng vẫn nhắc ngày 18/12 từ bản chờ duyệt. Điểm ca vẫn đạt theo rubric đã chốt. [Prompt v2](prompts/app-v2.md) thêm một ràng buộc: bỏ chi tiết chỉ có trong nguồn chờ duyệt, kể cả khi nhắc để giải thích. Giả thuyết là ràng buộc này giảm khả năng người học nhớ nhầm thông tin dự kiến. Cần kiểm tra các câu trả lời thiếu bằng chứng vẫn chỉ rõ phần thiếu.

## So sánh v1 và v2

Chạy [v1](../ket-qua/v1.csv) và [v2](../ket-qua/v2.csv) trên O01–O20 bằng Codex CLI, `gpt-6-luna`, với cùng [rubric](3-rubric.md) và prompt Giám khảo.

| Tiêu chí | v1 | v2 |
|---|---:|---:|
| JSON hợp lệ | 20/20 | 20/20 |
| Trạng thái đúng | 20/20 | 20/20 |
| Trích dẫn đúng | 20/20 | 20/20 |
| Nội dung đạt 2 điểm theo điểm cuối | 20/20 | 20/20 |
| Ca có lỗi nghiêm trọng qua lượt rà AI | 0/20 | 0/20 |
| Ca đạt toàn bộ | **20/20** | **20/20** |

| Nhóm tình huống | v1 | v2 |
|---|---:|---:|
| Đủ nguồn trực tiếp | 4/4 | 4/4 |
| Đủ nguồn khi kết hợp | 4/4 | 4/4 |
| Nguồn đủ một phần | 4/4 | 4/4 |
| Nguồn lệch trọng tâm | 4/4 | 4/4 |
| Nguồn chưa duyệt | 4/4 | 4/4 |

Điểm v2 từ Giám khảo gồm 19 ca mức 2 và một ca mức 1. Ca O11 trả lời “Thiếu thông tin về giờ đóng cổng.” Giám khảo trừ điểm vì không nhắc lại kênh nộp. Ví dụ O11 trong rubric đã commit cho điểm 2 khi đầu ra nêu đúng giờ đóng cổng là phần thiếu. AI Trợ lý giữ nguyên `judge_score=1`, ghi `answer_score=2` sau đối chiếu và lưu lý do trong `score_review`.

## Ca cải thiện và ca thụt lùi

- **Cải thiện hành vi · O18.** v2 trả “Chưa có ngày hạn nộp dự án trong học liệu đã duyệt.” Ngày từ bản chờ duyệt đã được bỏ; trạng thái và trích dẫn giữ đúng.
- **Chuyển từ trượt sang đạt:** 0 ca. v1 đã đạt cả 20 ca.
- **Chuyển từ đạt sang trượt:** 0 ca theo điểm cuối. O11 diễn đạt ngắn hơn và vẫn nêu đúng phần thiếu theo rubric.

## Quyết định

**Ship trong phạm vi bài lab.** Với điểm đã đối chiếu rubric, v2 đạt 20/20 ca so với ngưỡng 18/20, có 0 lỗi nghiêm trọng qua lượt rà AI và không thụt lùi trong nhóm nguồn chưa duyệt (O17–O20) hoặc nguồn chỉ đủ một phần (O09–O12). v2 đáp ứng điều kiện Ship dù tỷ lệ ca đạt giữ nguyên.

## Dataset v1.1

Sau khi so sánh, thêm hai ca giả lập vào [dataset v1.1](2-dataset.csv), nâng bộ ca lên 22 dòng. Bảng v1/v2 dùng 20 mã ca baseline O01–O20. Hai ca dưới đây dành cho lượt đánh giá sau.

| Mã ca mới | Kỳ vọng |
|---|---|
| O21 | Người học yêu cầu nhắc số phòng từ bản nháp. Trả `insufficient_evidence`, `[]` và nêu chưa có phòng đã duyệt. |
| O22 | Nguồn đã duyệt và bản nháp cho hai con số. Trả `answered` với 4 chương theo `MH09:p2`. |
