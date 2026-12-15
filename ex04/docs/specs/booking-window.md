# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
- Làm: chỉ cho đặt phòng trong khoảng từ hôm nay đến hết ngày thứ 14 kể từ hôm nay (tính cả ngày thứ 14); từ chối ở phía máy chủ và hiện lời báo ghi rõ ngày xa nhất còn đặt được khi vượt giới hạn.
- Không làm: màn quản trị.

## Hành vi
- Người dùng được đặt phòng từ hôm nay đến xa nhất 14 ngày kể từ hôm nay, tính cả ngày thứ 14.
- Ngày đã qua không được đặt.
- Khi đặt phòng với ngày xa hơn 14 ngày, máy chủ phải từ chối (không chỉ chặn trên màn hình) và lời báo phải ghi rõ ngày xa nhất còn đặt được.
- Khi đặt phòng với ngày đã qua, máy chủ phải từ chối (không chỉ chặn trên màn hình).
- Lịch đã đặt từ trước được giữ nguyên, kể cả khi xa hơn 14 ngày.

## Trường hợp biên
- Hôm nay: đặt được.
- Ngày đã qua: không đặt được, máy chủ từ chối.
- Ngày thứ 14 kể từ hôm nay: là ngày cuối cùng của khoảng cho phép và được tính là hợp lệ.
- Ngày thứ 15 kể từ hôm nay trở đi: vượt giới hạn, máy chủ từ chối và lời báo ghi rõ ngày xa nhất còn đặt được.
- Kiểm tra ở máy chủ: mọi yêu cầu đặt phòng đều phải được kiểm tra và từ chối tại máy chủ, không chỉ chặn trên màn hình.

## Tiêu chí nghiệm thu
1. Đặt phòng vào ngày hôm nay thành công.
2. Đặt phòng vào ngày thứ 14 kể từ hôm nay thành công.
3. Đặt phòng vào ngày thứ 15 kể từ hôm nay bị từ chối và lời báo ghi rõ ngày xa nhất còn đặt được.
4. Đặt phòng vào ngày trong quá khứ bị từ chối.
5. Lịch đã đặt từ trước có ngày xa hơn 14 ngày vẫn được giữ nguyên.
6. Gửi yêu cầu đặt ngày không hợp lệ trực tiếp lên máy chủ (bỏ qua giao diện) vẫn bị máy chủ từ chối.
7. Lời báo khi vượt giới hạn đặt trước hiển thị rõ ngày xa nhất còn đặt được.
