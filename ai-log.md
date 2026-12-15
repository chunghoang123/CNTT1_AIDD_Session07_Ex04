# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đề bài S07 Bài 04 và câu "lm và đẩy lên từng repo" | Agent đọc `booking-window.md` đối chiếu `team-answers.md`, lập bảng chỗ hở trước khi hỏi agent duyệt | Tự đọc đối chiếu từng câu trong spec với từng điều đã chốt trong team-answers |
| 2 | "Bạn là agent được nhờ duyệt một bản spec ở hội thoại mới, chưa từng thấy bản phân tích nào trước đây. Chỉ đọc, không sửa bất kỳ file nào. Đọc spec booking-window.md và team-answers.md... lập bảng mọi chỗ hở: STT, câu trong spec, loại (bỏ ngỏ/tự thêm/đổi điều đã chốt/thiếu), chốt lại thế nào." | Agent (hội thoại mới) trả 12 chỗ hở đủ 4 loại | Đối chiếu từng hàng với bảng tự lập, ghi rõ chỗ agent tìm thêm được và chỗ bỏ sót ở `docs/bang-cho-ho.md` mục 2 |
| 3 | "Giao agent sửa spec, đọc lại phần thay đổi. Không viết code." (theo yêu cầu bài) | Agent sửa `docs/specs/booking-window.md` theo bảng đã chốt | Đọc lại toàn bộ spec sau sửa, đối chiếu từng điều đã chốt trong team-answers (ảnh `evidence/ex04-doi-chieu-spec.png`) |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đổi giờ một lịch có kiểm giới hạn ngày không | Không kiểm lại giới hạn ngày khi đổi giờ (chỉ kiểm trùng lịch và quy tắc khác) | Team đã chốt lịch cũ giữ nguyên kể cả xa hơn 14 ngày; đổi giờ không tạo quyền giữ chỗ xa hơn ngày hiện có, kiểm lại ngày sẽ chặn cả đổi giờ hợp lệ của lịch cũ. Đây là chỗ team-answers chưa nói nên tự chốt kèm lý do |
| Dòng "Không làm: hạn mức theo người; duyệt ngoại lệ" trong spec gốc | Xóa khỏi spec | Không nằm trong điều đã chốt, giữ lại là tự thêm phạm vi (chấp nhận đề xuất của agent duyệt) |
| Lời báo ngày đã qua | Dùng câu riêng "Không đặt được ngày đã qua", tách khỏi lời báo quá xa | Lời báo quá xa phải nêu ngày xa nhất còn đặt được theo điều đã chốt; hai trường hợp khác nhau nên nói rõ từng câu |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Agent duyệt ở hội thoại mới bỏ sót việc tự chốt trường hợp đổi giờ — agent đề xuất bỏ câu "đổi giờ không cần kiểm giới hạn" và ghi "Chưa chốt: hỏi lại team", trong khi yêu cầu bài là chỗ chưa có câu trả lời thì tự chốt và ghi lý do. Agent cũng không xét ca lịch cũ đã xa hơn 14 ngày bị đổi giờ.
- Phát hiện bằng cách nào: Đối chiếu bảng 12 chỗ của agent với yêu cầu bài và với bảng tự lập (mục 2 trong `docs/bang-cho-ho.md`); đồng thời ghi nhận agent tìm thêm được cách tách riêng điều "hôm nay đặt được" và đề xuất xóa dòng hạn mức/duyệt ngoại lệ mà bản tự lập còn định giữ.
- Đã xử lý và kiểm lại ra sao: Tự chốt đổi giờ như bảng quyết định ở trên, ghi lý do vào cả spec và bảng chỗ hở; sửa spec theo các chốt rồi đọc lại đối chiếu với team-answers. Không viết code.
