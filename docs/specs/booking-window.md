# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt tối đa 14 ngày kể từ hôm nay, tính cả ngày thứ 14. Hôm nay đặt được; ngày đã qua thì không. Hiện lời báo khi vượt giới hạn, nêu rõ ngày xa nhất còn đặt được.
- Không làm: màn quản trị.

## Hành vi
Khi đặt phòng với ngày quá xa hoặc ngày đã qua, **máy chủ phải từ chối** và báo lỗi: lời báo khi quá xa ghi rõ ngày xa nhất còn đặt được (hôm nay + 14 ngày), lời báo khi chọn ngày đã qua là "Không đặt được ngày đã qua". Kiểm thêm ở màn Đặt phòng chỉ để báo sớm cho người dùng, không thay thế kiểm tra phía máy chủ.
Lịch đã đặt từ trước mà vượt giới hạn thì **giữ nguyên**, kể cả khi xa hơn 14 ngày; giới hạn không áp hồi tố.

## Trường hợp biên
- Ngày thứ 14 kể từ hôm nay được tính: đặt vào hôm nay + 14 là hợp lệ, hôm nay + 15 là vượt giới hạn.
- Đổi giờ một lịch không kiểm lại giới hạn ngày (chỉ kiểm trùng lịch và các quy tắc khác). Lý do: lịch cũ giữ nguyên kể cả khi xa hơn 14 ngày theo điều đã chốt, và đổi giờ không tạo thêm quyền giữ chỗ xa hơn ngày hiện có.
- Giới hạn bắt buộc được kiểm ở máy chủ; kiểm ở màn Đặt phòng chỉ là phụ trợ.

## Tiêu chí nghiệm thu
1. Đặt vào hôm nay thì thành công.
2. Đặt vào hôm nay + 14 ngày thì thành công.
3. Đặt vào hôm nay + 15 ngày thì bị máy chủ từ chối, không tạo lịch, lời báo nêu rõ ngày xa nhất còn đặt được (hôm nay + 14 ngày).
4. Đặt vào hôm qua thì bị từ chối.
5. Lịch đã đặt từ trước xa hơn 14 ngày vẫn còn nguyên, không bị hủy.
6. Gọi trực tiếp API đặt ngày quá xa (không qua giao diện) vẫn bị máy chủ từ chối.
