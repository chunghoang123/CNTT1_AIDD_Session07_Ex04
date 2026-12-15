# Bảng chỗ hở trong spec booking-window.md

## 1. Bảng tự lập (đọc spec và team-answers trước khi hỏi agent)

Quy tắc đối chiếu: điều đã chốt nằm trong `docs/team-answers.md`; spec không được đổi, thêm hoặc bỏ ngỏ điều nào.

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | "chỉ cho đặt trong khoảng một tháng tới" | Đổi điều đã chốt | Sửa thành tối đa 14 ngày kể từ hôm nay, tính cả ngày thứ 14 |
| 2 | "Nếu muốn, thêm màn quản trị để đổi số ngày" | Tự thêm + đổi điều đã chốt | Xóa; team đã chốt "Không làm màn quản trị" |
| 3 | "Không làm: hạn mức theo người; duyệt ngoại lệ" | Tự thêm | Không có trong điều đã chốt; cân nhắc xóa (xem đối chiếu agent ở mục 2) |
| 4 | "web từ chối" và "Giới hạn được kiểm ở màn Đặt phòng" | Đổi điều đã chốt | Máy chủ bắt buộc phải từ chối; kiểm ở màn hình chỉ là phụ trợ báo sớm |
| 5 | "hiện lời báo khi vượt", "báo lỗi phù hợp" | Bỏ ngỏ | Lời báo khi quá xa phải ghi rõ ngày xa nhất còn đặt được (hôm nay + 14 ngày) |
| 6 | "Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên" | Bỏ ngỏ | Giữ nguyên, đúng điều đã chốt; không hủy hồi tố |
| 7 | "Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không" | Bỏ ngỏ | Tính cả ngày thứ 14 |
| 8 | "Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi" | Tự thêm | Team-answers không nhắc đổi giờ; phải tự chốt kèm lý do (mục 3) |
| 9 | Tiêu chí: "Đặt một ngày quá xa thì hệ thống xử lý hợp lý" | Bỏ ngỏ | Viết lại thành ca kiểm chứng được: bị máy chủ từ chối, không tạo lịch, lời báo nêu ngày xa nhất |
| 10 | Tiêu chí nghiệm thu thiếu các biên đã chốt | Thiếu | Bổ sung: hôm nay đặt được; hôm nay + 14 đặt được; hôm nay + 15 bị từ chối; hôm qua bị từ chối; lịch cũ xa hơn 14 ngày vẫn còn nguyên; gọi API trực tiếp đặt ngày quá xa bị máy chủ từ chối (không chỉ chặn trên màn hình) |

## 2. Đối chiếu với agent duyệt ở hội thoại mới

Agent (hội thoại mới, chỉ đọc spec + team-answers) tìm được 12 chỗ hở, đủ 4 loại. Đối chiếu cụ thể:

- **Chỗ agent tìm thêm được:**
  - Agent tách riêng chỗ spec không nhắc "hôm nay đặt được" ở mục Hành vi/Tiêu chí thành một chỗ hở riêng (STT 10 của agent) — bảng tự lập của mình gộp ý này vào hàng thiếu tiêu chí biên (STT 10) nên không sót nội dung, nhưng cách tách riêng của agent rõ ràng hơn.
  - Agent đề xuất xóa hẳn dòng "hạn mức theo người; duyệt ngoại lệ" khỏi Phạm vi (STT 2 của agent). Mình ban đầu định giữ vì cho rằng không trái điều đã chốt; đọc lại quy tắc "spec không được tự thêm điều nào" thì đề xuất của agent đúng hơn, mình chấp nhận xóa.
- **Chỗ agent bỏ sót hoặc báo nhầm:**
  - Trường hợp đổi giờ: agent kết luận "tự thêm" rồi đề xuất ghi "Chưa chốt: hỏi lại team" — bỏ sót yêu cầu tự chốt khi chưa có câu trả lời, và không xét ca lịch cũ đã xa quá 14 ngày bị đổi giờ. Mình tự chốt ở mục 3.
  - Ngoài điểm trên, không thấy agent báo nhầm: các phân loại đổi điều đã chốt (một tháng, màn quản trị, kiểm ở màn hình) và bỏ ngỏ (hủy hay giữ, ngày cuối tính hay không, "xử lý hợp lý") đều khớp bảng tự lập.

## 3. Tự chốt phần chưa có câu trả lời

- **Đổi giờ:** đổi giờ một lịch **không** kiểm lại giới hạn ngày (vẫn kiểm trùng lịch và các quy tắc khác khi triển khai). Lý do: team đã chốt lịch đã đặt từ trước giữ nguyên kể cả khi xa hơn 14 ngày; đổi giờ không tạo thêm quyền giữ chỗ xa hơn ngày hiện có, nên kiểm lại ngày sẽ chặn cả việc đổi giờ hợp lệ của lịch cũ mà không phục vụ mục đích chống giữ chỗ quá xa.
- **Hạn mức theo người / duyệt ngoại lệ:** xóa khỏi spec. Lý do: không nằm trong điều đã chốt, giữ lại là tự thêm phạm vi.
- **Lời báo ngày đã qua:** dùng lời báo riêng "Không đặt được ngày đã qua", tách khỏi lời báo quá xa (lời báo quá xa phải nêu ngày xa nhất còn đặt được theo điều đã chốt).

## 4. Spec sau sửa

`docs/specs/booking-window.md` đã được sửa theo bảng trên và tự chốt ở mục 3. Không viết code.

Đọc lại phần thay đổi: đối chiếu từng câu trong spec mới với `docs/team-answers.md` — mọi điều đã chốt đều xuất hiện đúng (14 ngày tính cả ngày 14, hôm nay đặt được/ngày qua không, lịch cũ giữ nguyên, máy chủ từ chối, lời báo nêu ngày xa nhất, không màn quản trị); hai câu tự thêm (màn quản trị tùy chọn, hạn mức/duyệt ngoại lệ) đã bị xóa; hai chỗ bỏ ngỏ (hủy hay giữ lịch cũ, ngày cuối tính hay không) đã chốt một đường; trường hợp đổi giờ đã tự chốt kèm lý do ở mục 3.
