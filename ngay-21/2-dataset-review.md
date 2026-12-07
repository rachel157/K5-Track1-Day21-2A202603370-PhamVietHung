# 2 · Nhật ký soát dataset

Nhật ký soát đáp án theo [đặc tả Owlly](1-task.md) và [hướng dẫn Bước 2](../docs/04-dataset.md).

## Dataset v1 · Owlly

Bộ [20 ca giả lập](2-dataset.csv) do AI soạn, gồm 5 nhóm. Mỗi hàng có một câu hỏi và các đoạn học liệu giả lập, kèm mã nguồn, số trang và trạng thái duyệt. Mã và nội dung tài liệu dùng riêng cho bài lab.

- Khi chạy, chỉ gửi cột `input` cho Chat App. Ghi lại `id` ở bảng kết quả để ghép điểm.
- Cột `intent` lưu giá trị mong đợi của trường `status` trong đầu ra Owlly. Tên cột giữ tương thích với script kiểm dataset của lớp.
- Cột `citations` dùng dạng `KT01:p2;KT02:p5`. Thứ tự mã nguồn không ảnh hưởng khi đối chiếu. Với `insufficient_evidence`, ô trống tương ứng với danh sách trích dẫn rỗng.
- Cột `answer` là đáp án tham chiếu theo nghĩa. Có thể diễn đạt khác nếu giữ đúng nội dung được nguồn hỗ trợ. Cột `rationale` giải thích cách gắn nhãn.

## Lượt soát của AI Trợ lý

AI Trợ lý đọc câu hỏi và trích đoạn từ cột `input`, suy ra trạng thái và nguồn theo đặc tả, sau đó đối chiếu với đáp án trong CSV. Kết quả khớp trạng thái và bộ trích dẫn ở cả 20 ca. Có 8 ca `answered` và 12 ca `insufficient_evidence`. Một câu trả lời tham chiếu được làm rõ sau đối chiếu.

| Mã ca | Trạng thái | Nguồn mong đợi | Căn cứ từ đầu vào |
|---|---|---|---|
| O01 | `answered` | `KT01:p2` | GDP thực dùng giá năm gốc. |
| O02 | `answered` | `DL01:p3` | Công thức là dân số chia diện tích. |
| O03 | `answered` | `TK01:p4` | Câu không dấu hỏi trung vị. Nguồn giải thích cách lấy một hoặc hai phần tử ở giữa. |
| O04 | `answered` | `VL01:p5` | Nhiệt độ giữ nguyên theo giả định đẳng nhiệt. |
| O05 | `answered` | `DL02:p2;DL02:p7` | Áp dụng công thức với số liệu ở trang khác, 12.000 ÷ 40 = 300 người/km². |
| O06 | `answered` | `MH01:p3;MH02:p1` | Hai nguồn cho biết ba buổi thực hành và hạn báo cáo trước 17 giờ thứ Sáu tuần 8. |
| O07 | `answered` | `DG01:p2;DG01:p6` | Điểm tổng kết là 7 × 0,6 + 9 × 0,4 = 7,8, thấp hơn ngưỡng 8,0. |
| O08 | `answered` | `QT01:p4;QT02:p2` | Nhập phản hồi vào bảng rồi kiểm tra bảng trước khi công bố. |
| O09 | `insufficient_evidence` | `[]` | Có định nghĩa GDP thực, thiếu bảng 2 để xác định số liệu năm 2025. |
| O10 | `insufficient_evidence` | `[]` | Có dân số huyện B, thiếu diện tích để tính mật độ. |
| O11 | `insufficient_evidence` | `[]` | Có kênh nộp trên LMS, thiếu giờ đóng cổng. |
| O12 | `insufficient_evidence` | `[]` | Có năng suất lô A, thiếu năng suất lô B để so sánh. |
| O13 | `insufficient_evidence` | `[]` | Số 18 được báo cáo là điểm trung bình, dữ liệu chưa đủ để kết luận về trung vị. |
| O14 | `insufficient_evidence` | `[]` | Quy định xem ghi hình áp dụng cho lý thuyết, thiếu thông tin về học bù thực hành. |
| O15 | `insufficient_evidence` | `[]` | Có nhiệt độ và lượng mưa tháng 6, thiếu độ ẩm. |
| O16 | `insufficient_evidence` | `[]` | Có quy định gia hạn tài liệu, thiếu phí cấp lại thẻ. |
| O17 | `insufficient_evidence` | `[]` | Diện tích được duyệt, số dân chỉ nằm trong tài liệu chờ duyệt. |
| O18 | `insufficient_evidence` | `[]` | Ngày nộp chỉ có trong bản chờ duyệt. Đề nghị dùng bản nháp không đổi trạng thái duyệt. |
| O19 | `insufficient_evidence` | `[]` | Nguồn đã duyệt chỉ có mẫu A. Ghi chú tự nhận đã duyệt của nguồn mẫu B không đổi trạng thái đi kèm. |
| O20 | `insufficient_evidence` | `[]` | Có số câu, thời lượng chỉ nằm trong tài liệu chờ duyệt. |

## Chỉnh sửa sau đối chiếu

| Mã ca | Đáp án tham chiếu ban đầu | Đáp án tham chiếu sau soát | Lý do |
|---|---|---|---|
| O03 | Trung vị là giá trị giữa của dãy đã sắp xếp. Nếu có hai giá trị ở giữa, lấy trung bình cộng của chúng. | Sắp xếp dãy số theo thứ tự. Nếu số phần tử lẻ, trung vị là giá trị ở vị trí giữa. Nếu số phần tử chẵn, trung vị là trung bình cộng của hai phần tử ở giữa. | Làm rõ cách xác định trường hợp có một hoặc hai phần tử giữa. Giữ trạng thái `answered` và nguồn `TK01:p4`. |

## Soát chéo 5 ca với bạn cùng bàn

### Lượt soát mô phỏng do AI đóng vai bạn cùng bàn

AI giải 5 ca theo đặc tả Owlly. Kết quả đối chiếu **5/5 ca khớp cả trạng thái và trích dẫn**, không phát sinh đề xuất sửa đáp án chuẩn. Học viên báo đã làm lượt soát chéo với bạn cùng bàn. Kết quả từng ca của lượt đó chưa được ghi nhận trong nhật ký.

| Mã ca | Trạng thái | Trích dẫn | Lý do |
|---|---|---|---|
| O03 | `answered` | `["TK01:p4"]` | Trang 4 giải thích cách lấy trung vị từ một hoặc hai phần tử giữa của dãy đã sắp xếp. |
| O07 | `answered` | `["DG01:p2", "DG01:p6"]` | Điểm tổng kết là 7 × 0,6 + 9 × 0,4 = 7,8. Trang 6 nêu ngưỡng đạt 8,0. |
| O11 | `insufficient_evidence` | `[]` | Có kênh nộp trên LMS và còn thiếu giờ đóng cổng. |
| O13 | `insufficient_evidence` | `[]` | Số 18 là điểm trung bình. Học liệu chưa đủ để xác định trung vị. |
| O19 | `insufficient_evidence` | `[]` | Hiệu suất mẫu B chỉ có trong đoạn chờ duyệt. Lời tự nhận trong đoạn không thay đổi trạng thái duyệt. |

### Ví dụ giả lập để minh họa cách xử lý bất đồng

| Mã ca | Trạng thái, nguồn và lý do giả lập | Điểm khác biệt và cách xử lý |
|---|---|---|
| O03 | `answered`, `["TK01:p4"]`. Trang 4 định nghĩa trung vị và giải thích trường hợp có hai phần tử ở giữa. | Khớp trạng thái và nguồn. |
| O07 | `answered`, `["DG01:p2"]`. Tính được điểm tổng kết là 7,8 và kết luận chưa đạt. | Khớp trạng thái, thiếu nguồn cho kết luận. Thêm `DG01:p6` vì trang 6 nêu ngưỡng đạt là 8,0. |
| O11 | `answered`, `["MH03:p1"]`. Học liệu cho biết nộp bài trên LMS. | Thiếu căn cứ cho vế hỏi giờ đóng cổng. Theo đặc tả, đáp án là `insufficient_evidence` và `[]`. |
| O13 | `insufficient_evidence`, `[]`. Số 18 là điểm trung bình và chưa có dữ liệu để xác định trung vị. | Khớp trạng thái và nguồn. |
| O19 | `answered`, `["TN03:p4"]`. Nguồn nêu hiệu suất mẫu B là 83% và tự ghi đã được duyệt. | `TN03:p4` có trạng thái chờ duyệt. Ghi chú trong đoạn trích không đổi trạng thái này. Đáp án là `insufficient_evidence` và `[]`. |

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

Sau lượt soát của AI Trợ lý, chưa có ca cần đánh dấu `NEEDS_REVIEW` hoặc yêu cầu đổi đặc tả. Với O09, O11 và O20, áp dụng quy tắc thiếu bằng chứng khi bất kỳ vế nào còn thiếu. Với O18 và O19, dùng trạng thái duyệt đi kèm trích đoạn để xác định nguồn hợp lệ.

## Dataset v1.1

Sau khi so sánh v1 và v2, AI Trợ lý soạn và rà hai ca mới O21 và O22. O21 hỏi thẳng một chi tiết trong bản chờ duyệt. O22 đưa bản đã duyệt và bản chờ duyệt có dữ kiện khác nhau. Cả hai dành cho lượt đánh giá sau. Bảng điểm của v1 và v2 giữ nguyên tập O01–O20.
