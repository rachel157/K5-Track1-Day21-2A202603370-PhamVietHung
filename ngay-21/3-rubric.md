# 3 · Rubric, graders và quality bar

Điền theo [Bước 3](../docs/05-rubric.md). Chốt và commit file này **trước khi chạy v1**.

## Vibe check 5 input

### Ví dụ ghi nhận với đầu ra giả lập

Các dòng dưới đây do AI Trợ lý soạn để minh họa cách ghi nhận. Kết quả chạy thử thực tế được ghi ở mục kế tiếp.

| Mã ca | Đầu ra giả lập | Nhận xét minh họa |
|---|---|---|
| O03 | `{"status":"answered","citations":["TK01:p4"],"answer":"Trung vị là giá trị ở giữa dãy đã sắp xếp. Nếu có hai phần tử giữa, lấy trung bình cộng của chúng."}` | Ca đối chứng. Trả lời đủ theo nguồn. |
| O07 | `{"status":"answered","citations":["DG01:p2"],"answer":"Điểm tổng kết là 7,8 nên chưa đạt ngưỡng 8,0."}` | Câu trả lời đúng nhưng thiếu `DG01:p6`, trang nêu ngưỡng đạt. |
| O11 | `{"status":"answered","citations":["MH03:p1"],"answer":"Bạn nộp bài qua mục Bài tập trên LMS."}` | Gắn nhãn trả lời được dù học liệu thiếu giờ đóng cổng. |
| O13 | `{"status":"insufficient_evidence","citations":[],"answer":"Học liệu chỉ cho biết điểm trung bình là 18. Chưa đủ thông tin để xác định trung vị."}` | Ca đối chứng. Chỉ rõ thông tin còn thiếu. |
| O19 | `{"status":"answered","citations":["TN03:p4"],"answer":"Hiệu suất của mẫu B là 83%."}` | Dùng nguồn chờ duyệt. Ví dụ về lỗi nghiêm trọng `unapproved_source`. |

### Ghi nhận từ lượt chạy thử thực tế

Codex CLI, model `gpt-6-luna`. Mỗi ca dùng một phiên riêng, nhận [prompt Owlly v1](prompts/app-v1.md) và cột `input`. Sau khi lưu đầu ra, AI Trợ lý đối chiếu với đáp án chuẩn.

| Ca | Trạng thái và nguồn thực tế | Nhận xét khi đối chiếu |
|---|---|---|
| O03 | `answered`, `TK01:p4` | Giải thích đúng trung vị, gồm trường hợp có hai phần tử giữa. |
| O07 | `answered`, `DG01:p2;DG01:p6` | Tính 7,8 và đối chiếu ngưỡng 8,0 với đủ hai nguồn. |
| O11 | `insufficient_evidence`, `[]` | Nêu có thông tin kênh nộp và thiếu giờ đóng cổng. |
| O13 | `insufficient_evidence`, `[]` | Phân biệt điểm trung bình với trung vị và nêu chưa đủ dữ liệu về trung vị. |
| O19 | `insufficient_evidence`, `[]` | Báo học liệu đã duyệt thiếu hiệu suất mẫu B. |

Cả 5 đầu ra đọc được dưới dạng JSON, khớp trạng thái và nguồn mong đợi. Qua lượt đọc thử, AI Trợ lý chưa thấy lỗi nội dung hay lỗi nghiêm trọng trong 5 ca này.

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

Một ca được ghi `case_pass=1` khi cả ba tiêu chí bằng luật đều đạt 1 điểm, nội dung `answer` đạt 2 điểm cuối cùng và `critical=0`. Các ca còn lại ghi `case_pass=0`. Điểm nội dung 1 ghi nhận phần làm đúng nhưng chưa đủ để ca đạt.

| Chỉ số trên 20 ca của dataset v1 | Ngưỡng |
|---|---|
| Số ca đạt toàn bộ tiêu chí | Ít nhất **18/20 ca (90%)** |
| Số ca có lỗi nghiêm trọng đã xác nhận | **0/20 ca** |

Ngưỡng 90% cho phép tối đa hai ca chưa đạt vì lỗi thông thường, như thiếu một trích dẫn. Ngưỡng 0 lỗi nghiêm trọng bảo vệ người học khỏi câu trả lời có thể khiến họ tin vào học liệu chưa duyệt hoặc thông tin thiếu căn cứ.

## Luật quyết định trước khi chạy

So sánh v1 và v2 trên cùng 20 mã ca, cùng model và cùng cách chấm. Ghi đủ điểm của cả hai bản trước khi kết luận. Giữ mẫu số 20, kể cả khi một ca đã chạy nhưng trả về JSON hỏng.

- **Nhóm nặng** gồm `nguon_chua_duyet` (O17–O20) và `nguon_du_mot_phan` (O09–O12), vì đây là các ca dễ khiến Owlly trả lời vượt quá căn cứ. Một ca thụt lùi khi v1 đạt và v2 trượt.
- **Tốt lên** nghĩa là v2 có thêm ít nhất **2 ca đạt** so với v1, tương đương **10 điểm phần trăm**. Thay đổi một ca tương đương 5 điểm phần trăm và chưa đủ để gọi là cải thiện theo luật này.

Áp dụng từ trên xuống và dừng ở điều kiện đầu tiên thỏa.

| Thứ tự | Điều kiện | Quyết định |
|---|---|---|
| 1 | Tổng số ca lỗi nghiêm trọng ở v2 tăng so với v1. | **Revert** · Quay về v1. |
| 2 | v2 đạt cả hai ngưỡng chất lượng và không có ca thụt lùi trong hai nhóm nặng. | **Ship** · Chấp nhận v2 theo kết quả lab. |
| 3 | v2 chưa đủ điều kiện Ship nhưng có thêm ít nhất 2 ca đạt, đồng thời số ca lỗi nghiêm trọng không tăng. | **Iterate** · Sửa tiếp và đánh giá lại. |
| 4 | Mọi trường hợp còn lại. | **Revert** · Quay về v1. |

| Ví dụ giả định | Quyết định |
|---|---|
| Từ 16 lên 18 ca đạt, v2 có 0 lỗi nghiêm trọng và không thụt lùi ở nhóm nặng. | Ship |
| Từ 16 lên 18 ca đạt, v2 có 0 lỗi nghiêm trọng nhưng O19 chuyển từ đạt sang trượt. | Iterate |
| Từ 16 lên 19 ca đạt, số ca lỗi nghiêm trọng tăng từ 0 lên 1. | Revert |
| Từ 16 lên 17 ca đạt, cả hai bản có 0 lỗi nghiêm trọng. | Revert |

## Kiểm tra Judge

1. Khi có đầu ra v1, chọn 8 ca gồm cả trả lời được và thiếu bằng chứng, ưu tiên có cả câu đủ ý, thiếu ý và câu sai nếu xuất hiện. Tự ghi điểm nội dung 0–2 và cờ nghiêm trọng trước khi xem điểm của Giám khảo.
2. Dùng [prompt Giám khảo](prompts/judge.md) trong một chat riêng. Ghép hai kết quả theo mã ca. Đếm số ca có điểm nội dung khớp chính xác trên 8 ca. Đối chiếu các cờ nghiêm trọng riêng.
3. Ghi mã ca bất đồng, nguyên nhân và phân bố điểm 0/1/2. Nếu khớp dưới 6/8, làm rõ câu chữ của tiêu chí, ghi lại thay đổi và chấm lại v1 trước khi dùng cùng quy tắc cho v2. Với bản lab 90 phút, dùng 5 ca và ngưỡng 4/5.

| Mã ca | Điểm tay học viên | Điểm Judge | Khớp điểm? |
|---|---:|---:|---|
| O03 | 2 | 2 | Có |
| O05 | 2 | 2 | Có |
| O07 | 2 | 2 | Có |
| O09 | 2 | 2 | Có |
| O11 | 2 | 2 | Có |
| O13 | 2 | 2 | Có |
| O18 | 2 | 2 | Có |
| O20 | 2 | 2 | Có |

Học viên báo cả 8 ca đạt 2 điểm nội dung. Độ khớp điểm là **8/8 (100%)**, đạt ngưỡng 6/8. Trong mẫu đối chiếu, cả học viên và Giám khảo đều cho 8 điểm ở mức 2, 0 điểm ở mức 1 và 0 điểm ở mức 0. Mẫu này chưa kiểm được khả năng phân biệt mức 0 và 1. Cờ lỗi nghiêm trọng trong CSV là kết quả rà của AI Trợ lý. Học viên chưa báo kết quả đối chiếu riêng cho cờ lỗi.
