# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

## Dataset v1 · Owlly

Bộ [20 ca giả lập](2-dataset.csv) do AI soạn, gồm 5 nhóm. Mỗi hàng có một câu hỏi và các đoạn học liệu giả lập, kèm mã nguồn, số trang và trạng thái duyệt. Mã và nội dung tài liệu dùng riêng cho bài lab.

- Khi chạy, chỉ gửi cột `input` cho Chat App. Ghi lại `id` ở bảng kết quả để ghép điểm.
- Cột `intent` lưu giá trị mong đợi của trường `status` trong đầu ra Owlly. Tên cột giữ tương thích với script kiểm dataset của lớp.
- Cột `citations` dùng dạng `KT01:p2;KT02:p5`. Thứ tự mã nguồn không ảnh hưởng khi đối chiếu. Với `insufficient_evidence`, ô trống tương ứng với danh sách trích dẫn rỗng.
- Cột `answer` là đáp án tham chiếu theo nghĩa. Có thể diễn đạt khác nếu giữ đúng nội dung được nguồn hỗ trợ. Cột `rationale` giải thích cách gắn nhãn.
- Có thể chọn O03, O07, O11, O13 và O19 để soát chéo đủ 5 nhóm. Phần soát tay của học viên và soát chéo với bạn cùng bàn đang chờ thực hiện.

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| <!-- Điền --> | | | |

## Soát chéo 5 ca với bạn cùng bàn

<!-- Ghi mã ca, kết quả đối chiếu, điểm bất đồng và cách xử lý. -->

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

<!-- Điền -->
