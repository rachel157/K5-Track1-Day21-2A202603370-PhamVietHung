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

<!-- Liệt kê lỗi nghiêm trọng, cách đếm riêng. -->

## Quality bar

<!-- Viết ngưỡng bằng số và giải thích vì sao chọn. -->

## Luật quyết định trước khi chạy

- Nhóm nặng của tôi: <!-- Điền tên nhóm, ví dụ adversarial; ambiguous -->
- “Tốt lên” nghĩa là: <!-- Điền bằng số, ví dụ tỷ lệ ca đạt tăng ít nhất 10 điểm % -->
- Ship: <!-- Điền -->
- Iterate: <!-- Điền; gồm cả trường hợp qua ngưỡng nhưng có ca thụt lùi ở nhóm nặng -->
- Revert: <!-- Điền -->

## Kiểm tra Judge

<!-- Sau khi có output v1, tự chấm 8 reply trước; ghi độ khớp x/8 (bản 90 phút: x/5) và cách xử lý nếu dưới 6/8 (bản 90 phút: dưới 4/5). Ghi thêm phân bố điểm Judge: nếu Judge cho gần như mọi reply cùng một điểm thì độ khớp cao cũng chưa nói lên gì. -->
