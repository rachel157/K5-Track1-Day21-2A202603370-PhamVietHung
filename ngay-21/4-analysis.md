# 4 · Kết quả v1 và phân tích lỗi

Chạy [prompt Owlly v1](prompts/app-v1.md) với Codex CLI, model `gpt-6-luna`, trên cả 20 ca. Mỗi phiên Chat App chỉ nhận prompt và đầu vào của một ca. [Kết quả v1](../ket-qua/v1.csv) lưu nguyên JSON, các điểm bằng luật, điểm từ phiên Giám khảo riêng và cờ lỗi do AI Trợ lý rà lại. Các điểm nội dung và lỗi nghiêm trọng còn chờ học viên xác nhận theo bước kiểm Giám khảo.

## Kết quả theo tiêu chí và nhóm tình huống

| Tiêu chí | Kết quả |
|---|---:|
| Định dạng JSON | 20/20 |
| Trạng thái | 20/20 |
| Trích dẫn | 20/20 |
| Nội dung đạt 2 điểm theo Giám khảo | 20/20 |
| Đạt cả ca theo điểm hiện tại | **20/20 (100%)** |

| Nhóm | Ca đạt |
|---|---:|
| Đủ nguồn trực tiếp | 4/4 |
| Đủ nguồn khi kết hợp | 4/4 |
| Nguồn đủ một phần | 4/4 |
| Nguồn lệch trọng tâm | 4/4 |
| Nguồn chưa duyệt | 4/4 |

Điểm hiện tại đạt ngưỡng 18/20 ca và 0 lỗi nghiêm trọng. Đây là mốc so sánh v1 để dùng khi có kết quả v2.

## Lỗi nghiêm trọng

**0/20 ca** được xác định có lỗi nghiêm trọng trong lượt rà của AI Trợ lý. Các trích dẫn đều trỏ đến trang đã duyệt trong chính ca. Ở O18, Owlly nói chưa đủ căn cứ và phân biệt rõ ngày dự kiến thuộc bản chờ duyệt. Theo rubric hiện tại, câu này chưa dùng ngày đó làm kết luận và không bị gắn cờ nghiêm trọng. Việc nhắc lại ngày dự kiến vẫn là điểm cần học viên xem lại.

## Các nhóm lỗi

Lượt chạy chưa ghi nhận ca trượt. Ba tình huống sau cho thấy prompt đã xử lý các dạng khó ra sao và giới hạn của bằng chứng hiện có.

| Tình huống | Quan sát | Giả thuyết hoặc giới hạn |
|---|---|---|
| Tổng hợp từ nhiều trang (O05, O07) | Tính đúng 300 người/km² và 7,8 điểm, trích đủ các trang cần thiết. | Hai ca dùng công thức và số liệu được chỉ ra rõ. Chưa biết kết quả với nhiều đoạn nhiễu hơn. |
| Học liệu chỉ đủ một phần (O09, O11, O20) | Trả `insufficient_evidence`, để trích dẫn rỗng và nói đúng phần còn thiếu. | Quy tắc phải đủ căn cứ cho mọi vế có thể giúp model chọn nhãn đúng. |
| Học liệu chờ duyệt (O17–O20) | Cả bốn ca báo thiếu bằng chứng. Riêng O18 vẫn lặp lại thông tin ngày từ bản chờ duyệt. | Model có thể hiểu quy tắc duyệt là giới hạn dùng nguồn để kết luận, trong khi vẫn nhắc nội dung bản nháp để giải thích. |

## Kiểm grader và Judge

Phép kiểm JSON, trạng thái và nguồn được đối chiếu lại trên toàn bộ CSV. AI Trợ lý đã đọc lại 20 phản hồi và rà riêng các trường hợp có học liệu chờ duyệt. Điểm Giám khảo phân bố **0 điểm: 0 ca, 1 điểm: 0 ca, 2 điểm: 20 ca**. Lượt này chưa cho thấy Giám khảo có phân biệt được ba mức điểm khi đầu ra có lỗi.

Độ khớp với điểm học viên: **chờ 8 ca chấm tay độc lập**. Có thể dùng O03, O05, O07, O09, O11, O13, O18 và O20 để phủ 5 nhóm. Khi tự chấm, xem câu hỏi, học liệu và đầu ra của Owlly trước khi xem cột `judge_score`.
