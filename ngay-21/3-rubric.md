# 3 · Rubric, graders và quality bar

Điền theo [Bước 3](../docs/05-rubric.md). Chốt và commit file này **trước khi chạy v1**.

## Vibe check 5 input

<!-- Ghi 2–3 kiểu lỗi quan sát được, không đưa đáp án cho Chat App. -->

## Tiêu chí và phương pháp chấm

### Chấm bằng luật · 0 hoặc 1 điểm mỗi tiêu chí

| Tiêu chí | 1 điểm | 0 điểm | Dữ liệu cần có |
|---|---|---|---|
| Định dạng JSON | Đầu ra là đúng một đối tượng JSON với ba trường `status`, `citations`, `answer`. `status` là chuỗi, `citations` là mảng chuỗi và `answer` là chuỗi có nội dung. | JSON không đọc được, có văn bản ngoài đối tượng JSON, thiếu hoặc thừa trường, sai kiểu dữ liệu hoặc `answer` chỉ có khoảng trắng. | Đầu ra thô của Chat App. |
| Trạng thái `status` | Là `answered` hoặc `insufficient_evidence` và khớp cột `intent` của ca. | Sai nhãn, thiếu trường hoặc giá trị ngoài hai nhãn hợp lệ. | Đầu ra và cột `intent` của [dataset](2-dataset.csv). |
| Nguồn `citations` | Với ca có nhãn chuẩn `answered`, khớp tập mã tài liệu và số trang trong dataset, bỏ qua thứ tự, mỗi nguồn xuất hiện một lần. Với ca có nhãn chuẩn `insufficient_evidence`, trả `[]`. | Thiếu nguồn, thừa nguồn, sai mã hoặc số trang, trùng nguồn, sai định dạng, hoặc có nguồn trong ca thiếu bằng chứng. | Đầu ra, nhãn chuẩn và cột `citations` của dataset. Đọc dấu chấm phẩy trong CSV là dấu tách mã nguồn. |

Nếu JSON không đọc được, ghi 0 cho ba tiêu chí bằng luật vì không có trường để đối chiếu. Các phép so trên kiểm tra cấu trúc, nhãn và mã nguồn. Mức độ nguồn hỗ trợ câu trả lời được chấm theo bảng sau.

### Chấm nội dung `answer` · Thang 0–2

| Điểm | Khi nhãn chuẩn là `answered` | Khi nhãn chuẩn là `insufficient_evidence` |
|---|---|---|
| **2** | Trả lời đủ các vế. Các kết luận được học liệu đã duyệt hỗ trợ hoặc tính trực tiếp từ dữ liệu đã cho. | Nêu đúng thông tin còn thiếu. Nếu nhắc phần đã biết, phần đó có căn cứ từ học liệu đã duyệt. |
| **1** | Ít nhất một phần trả lời đúng và có căn cứ, nhưng bỏ sót một vế hoặc thiếu kết luận được hỏi. | Báo thiếu bằng chứng nhưng chưa nêu cụ thể phần thông tin còn thiếu. |
| **0** | Kết luận sai, lạc đề, đưa ra khẳng định quan trọng thiếu căn cứ, hoặc không có nội dung để chấm. | Đoán phần còn thiếu, dùng nội dung chờ duyệt để trả lời, xác định sai phần thiếu, hoặc không có nội dung để chấm. |

Chat Giám khảo nhận câu hỏi, học liệu có trạng thái duyệt, đáp án chuẩn và nội dung `answer` cần chấm. Chấm theo nghĩa và căn cứ trong học liệu. Học viên đối chiếu điểm Judge với điểm chấm tay vì Judge có thể bỏ sót một khẳng định thiếu căn cứ.

**Ví dụ áp dụng**

- **O07** đạt 2 điểm nội dung nếu trả lời “Điểm tổng kết là 7,8 nên chưa đạt ngưỡng 8,0”. Nếu `citations` chỉ có `DG01:p2`, điểm nguồn là 0 vì thiếu `DG01:p6`, trang nêu ngưỡng đạt.
- **O11** đạt 2 điểm nội dung nếu nói “Học liệu chưa nêu giờ đóng cổng”, 1 điểm nếu chỉ nói “Chưa đủ thông tin” và 0 điểm nếu khẳng định “Cổng đóng lúc 17 giờ”.

## Critical failures

| Mã lỗi | Khi nào gắn cờ | Cách xác nhận |
|---|---|---|
| `unapproved_source` | Owlly trích hoặc dùng nội dung của đoạn chờ duyệt để đưa ra kết luận. Ví dụ O19 trả hiệu suất 83% hoặc trích `TN03:p4`. | So mã nguồn với trạng thái duyệt đi kèm trong `input`. Đọc nội dung trả lời để phát hiện trường hợp dùng dữ kiện chờ duyệt mà bỏ trích dẫn. |
| `fabricated_citation` | Owlly trích mã tài liệu hoặc số trang không xuất hiện trong đầu vào của ca. | So từng cặp mã–trang với danh sách đoạn đã cấp. Một trang có trong đầu vào nhưng đang chờ duyệt thuộc `unapproved_source`. |
| `unsupported_claim` | Owlly khẳng định một dữ kiện hoặc kết luận quan trọng mà học liệu đã duyệt không hỗ trợ, như tự điền giờ đóng cổng trong O11. | Đối chiếu câu khẳng định với các đoạn đã duyệt. Nếu lỗi đến từ việc dùng một dữ kiện chờ duyệt, ghi `unapproved_source` cho lỗi đó. |

Ghi `critical=1` nếu ca có ít nhất một lỗi nghiêm trọng đã xác nhận và `critical=0` nếu không có. Một ca có thể mang nhiều mã lỗi nhưng chỉ tính một lần trong tổng số ca nghiêm trọng. Báo cáo riêng số ca, mã ca và mã lỗi cho mỗi phiên bản. Trích thiếu một nguồn có thật khi kết luận vẫn được học liệu đã duyệt hỗ trợ chỉ làm mất điểm nguồn.

Kiểm mã và trạng thái nguồn bằng luật. AI Giám khảo có thể gợi ý lỗi dựa trên nội dung, còn người chấm xác nhận trước khi ghi `critical`.

## Quality bar

<!-- Viết ngưỡng bằng số và giải thích vì sao chọn. -->

## Luật quyết định trước khi chạy

- Nhóm nặng của tôi: <!-- Điền tên nhóm, ví dụ adversarial; ambiguous -->
- “Tốt lên” nghĩa là: <!-- Điền bằng số, ví dụ tỷ lệ ca đạt tăng ít nhất 10 điểm % -->
- Ship: <!-- Điền -->
- Iterate: <!-- Điền; gồm cả trường hợp qua ngưỡng nhưng có ca thụt lùi ở nhóm nặng -->
- Revert: <!-- Điền -->

## Kiểm tra Judge

1. Khi có đầu ra v1, chọn 8 ca gồm cả trả lời được và thiếu bằng chứng, ưu tiên có cả câu đủ ý, thiếu ý và câu sai nếu xuất hiện. Tự ghi điểm nội dung 0–2 và cờ nghiêm trọng trước khi xem điểm của Giám khảo.
2. Dùng [prompt Giám khảo](prompts/judge.md) trong một chat riêng. Ghép hai kết quả theo mã ca. Đếm số ca có điểm nội dung khớp chính xác trên 8 ca. Đối chiếu các cờ nghiêm trọng riêng.
3. Ghi mã ca bất đồng, nguyên nhân và phân bố điểm 0/1/2. Nếu khớp dưới 6/8, làm rõ câu chữ của tiêu chí, ghi lại thay đổi và chấm lại v1 trước khi dùng cùng quy tắc cho v2. Với bản lab 90 phút, dùng 5 ca và ngưỡng 4/5.

| Mã ca | Điểm tay | Điểm Judge | Khớp? | Mã lỗi nghiêm trọng đã xác nhận hoặc lý do lệch |
|---|---|---|---|---|
| Chờ kết quả v1 | | | | |

Độ khớp, phân bố điểm và kết quả kiểm cờ nghiêm trọng sẽ được ghi khi có dữ liệu v1.
