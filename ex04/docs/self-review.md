# Tự kiểm tra Specification (Giai đoạn 1)

## 1. Mục tiêu kiểm định
Đối chiếu toàn bộ nội dung Spec `ex04/docs/specs/booking-window.md` với nguồn quyết định nghiệp vụ có thẩm quyền cao nhất là `ex04/docs/team-answers.md` nhằm phát hiện các điểm:
- **Bỏ ngỏ:** Spec chưa xác định rõ một quyết định cần thiết.
- **Tự thêm:** Spec đưa vào quy tắc chưa từng được thống nhất trong `team-answers.md`.
- **Đổi điều đã chốt:** Spec diễn đạt sai hoặc thay đổi quyết định trong `team-answers.md`.
- **Thiếu:** Spec bỏ mất một quyết định đã được thống nhất.

## 2. Hai tài liệu được sử dụng
1. Nguồn quyết định nghiệp vụ: `ex04/docs/team-answers.md`
2. Spec cần kiểm định: `ex04/docs/specs/booking-window.md`

---

## 3. Bảng tự kiểm tra

| STT | Câu trong spec | Loại | Chốt lại thế nào |
|---|---|---|---|
| 1 | `- Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` (Mục Phạm vi) | Đổi điều đã chốt | Sửa "một tháng tới" thành **14 ngày kể từ hôm nay, tính cả ngày thứ 14** (theo `team-answers.md`: "Được đặt xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14."). |
| 2 | `- Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` (Mục Phạm vi — vế "hiện lời báo khi vượt") | Thiếu | Bổ sung yêu cầu nội dung lời báo: **lời báo ghi rõ ngày xa nhất còn đặt được** (theo `team-answers.md`: "Lời báo ghi rõ ngày xa nhất còn đặt được."). |
| 3 | `- Không làm: hạn mức theo người; duyệt ngoại lệ.` (Mục Phạm vi) | Tự thêm | `team-answers.md` không hề đề cập đến "hạn mức theo người" hay "duyệt ngoại lệ". Cần xác nhận loại bỏ hoặc hỏi người học quyết định trước khi giữ/xóa. |
| 4 | Mục `## Phạm vi` (phần `Không làm`) | Thiếu | Thiếu quyết định đã chốt trong `team-answers.md`: **Không làm màn quản trị.** |
| 5 | `- Nếu muốn, thêm màn quản trị để đổi số ngày.` (Mục Phạm vi) | Đổi điều đã chốt / Bỏ ngỏ | Loại bỏ hoàn toàn câu này và khẳng định **Không làm màn quản trị** (theo `team-answers.md`: "Không làm màn quản trị."). |
| 6 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` (Mục Hành vi — cụm "web từ chối") | Thiếu / Đổi điều đã chốt | Chỉ ghi "web từ chối" là chưa đúng/chưa đủ. Phải nêu rõ **máy chủ phải từ chối, không chỉ chặn trên màn hình** (theo `team-answers.md`: "Máy chủ phải từ chối, không chỉ chặn trên màn hình."). |
| 7 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` (Mục Hành vi — cụm "báo lỗi phù hợp") | Bỏ ngỏ / Thiếu | Không được ghi chung chung "báo lỗi phù hợp". Phải chốt rõ **lời báo ghi rõ ngày xa nhất còn đặt được** (theo `team-answers.md`). |
| 8 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` (Mục Hành vi) | Bỏ ngỏ / Đổi điều đã chốt | Xóa lựa chọn "bị hủy hoặc", chốt dứt khoát: **Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày** (theo `team-answers.md`). |
| 9 | `- Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` (Mục Trường hợp biên) | Bỏ ngỏ / Đổi điều đã chốt | Chốt rõ: **Tính cả ngày thứ 14** kể từ hôm nay (theo `team-answers.md`: "Được đặt xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14."). |
| 10 | `- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` (Mục Trường hợp biên) | Tự thêm | `team-answers.md` không có quyết định nào về việc đổi giờ một lịch hay miễn kiểm giới hạn. Cần loại bỏ quy tắc tự thêm này hoặc đưa vào danh sách chờ người học quyết định nếu cần thiết. |
| 11 | `- Giới hạn được kiểm ở màn Đặt phòng.` (Mục Trường hợp biên) | Đổi điều đã chốt / Thiếu | Phải sửa/bổ sung để phản ánh đúng: **máy chủ phải kiểm tra và từ chối, không chỉ chặn trên màn hình** (theo `team-answers.md`: "Máy chủ phải từ chối, không chỉ chặn trên màn hình."). |
| 12 | Mục `## Hành vi` và `## Trường hợp biên` (quy tắc ngày hôm nay) | Thiếu | Spec chỉ nhắc "ngày đã qua" mà chưa nêu rõ quy tắc **hôm nay đặt được** (theo `team-answers.md`: "Hôm nay đặt được. Ngày đã qua thì không."). |
| 13 | `1. Đặt một ngày trong khoảng cho phép thì thành công.` (Mục Tiêu chí nghiệm thu) | Bỏ ngỏ | Cụm "khoảng cho phép" chưa gắn mốc cụ thể đã chốt (từ **hôm nay** đến **hết ngày thứ 14**). Cần làm rõ mốc kiểm thử cụ thể. |
| 14 | `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` (Mục Tiêu chí nghiệm thu) | Bỏ ngỏ / Thiếu | Cụm "xử lý hợp lý" bỏ ngỏ hành vi kiểm thử; đồng thời thiếu các tiêu chí nghiệm thu cho: **máy chủ từ chối**, **lời báo ghi rõ ngày xa nhất còn đặt được**, **ngày đã qua bị từ chối**, và **lịch đã đặt từ trước quá 14 ngày vẫn giữ nguyên**. |

---

## 4. Phân tích từng vấn đề

1. **Khoảng thời gian đặt phòng (`1 tháng` vs `14 ngày`):**
   - Spec ghi `chỉ cho đặt trong khoảng một tháng tới`, thay đổi hoàn toàn con số `14 ngày kể từ hôm nay` trong `team-answers.md`.
2. **Ngày biên thứ 14 và ngày hôm nay:**
   - Spec để ngỏ `Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không`, trong khi `team-answers.md` đã chốt `tính cả ngày thứ 14`.
   - Spec cũng thiếu khẳng định tường minh `Hôm nay đặt được` (chỉ mới đề cập `ngày đã qua`).
3. **Màn quản trị:**
   - `team-answers.md` chốt `Không làm màn quản trị`, nhưng Spec lại viết `- Nếu muốn, thêm màn quản trị để đổi số ngày.` và thiếu nội dung này ở phần `Không làm`.
4. **Phạm vi "Không làm" tự thêm (`hạn mức theo người; duyệt ngoại lệ`):**
   - `team-answers.md` không đề cập hai mục này; Spec tự đưa vào phần `Không làm`.
5. **Xử lý lịch đã đặt từ trước:**
   - Spec để ngỏ `sẽ bị hủy hoặc giữ nguyên`, trái với quyết định đã chốt `Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày`.
6. **Nơi kiểm tra và từ chối (`màn hình` vs `máy chủ`):**
   - Spec chỉ nói `web từ chối` và `Giới hạn được kiểm ở màn Đặt phòng`, làm sai lệch/thiếu quyết định `Máy chủ phải từ chối, không chỉ chặn trên màn hình`.
7. **Nội dung lời báo lỗi:**
   - Spec chỉ ghi `hiện lời báo khi vượt` và `báo lỗi phù hợp`, bỏ ngỏ nội dung thông báo và thiếu yêu cầu `Lời báo ghi rõ ngày xa nhất còn đặt được`.
8. **Quy tắc đổi giờ một lịch:**
   - Câu `- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` là quy tắc tự thêm, không có căn cứ trong `team-answers.md`.
9. **Tiêu chí nghiệm thu:**
   - Tiêu chí 1 dùng `khoảng cho phép` chưa rõ mốc ngày hôm nay và ngày thứ 14.
   - Tiêu chí 2 dùng `xử lý hợp lý` mang tính bỏ ngỏ, không thể kiểm thử và thiếu các tiêu chí cho máy chủ từ chối, nội dung lời báo, ngày đã qua, và lịch cũ giữ nguyên.

---

## 5. Tổng hợp kết quả

1. **Tổng số vấn đề phát hiện:** 14 vấn đề (trên 10 câu/mục trích dẫn cụ thể và các nội dung thiếu trong Spec).
2. **Số vấn đề theo từng loại:**
   *(Lưu ý: một số câu trong Spec chứa đồng thời nhiều loại lỗi)*
   - **Bỏ ngỏ:** 6 vấn đề (STT 5, 7, 8, 9, 13, 14)
   - **Tự thêm:** 2 vấn đề (STT 3, 10)
   - **Đổi điều đã chốt:** 6 vấn đề (STT 1, 5, 6, 8, 9, 11)
   - **Thiếu:** 7 vấn đề (STT 2, 4, 6, 7, 11, 12, 14 — gồm thiếu nội dung lời báo ở Phạm vi/Hành vi, thiếu "Không làm màn quản trị", thiếu từ chối ở máy chủ, thiếu quy tắc "Hôm nay đặt được", thiếu tiêu chí nghiệm thu chi tiết)
3. **Các quyết định trong `team-answers.md` chưa được Spec phản ánh đầy đủ:**
   - `Được đặt xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14.` → Bị đổi thành 1 tháng và để ngỏ ngày cuối.
   - `Hôm nay đặt được. Ngày đã qua thì không.` → Thiếu vế "Hôm nay đặt được".
   - `Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày.` → Bị để ngỏ "hủy hoặc giữ nguyên".
   - `Máy chủ phải từ chối, không chỉ chặn trên màn hình.` → Chỉ ghi "web từ chối" và "kiểm ở màn Đặt phòng".
   - `Lời báo ghi rõ ngày xa nhất còn đặt được.` → Chỉ ghi "hiện lời báo khi vượt" và "báo lỗi phù hợp".
   - `Không làm màn quản trị.` → Bị đổi thành "Nếu muốn, thêm màn quản trị để đổi số ngày."
4. **Những câu cần thay thế hoặc loại bỏ:**
   - **Cần sửa / thay thế:**
     - `- Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.`
     - `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.`
     - `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.`
     - `- Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.`
     - `- Giới hạn được kiểm ở màn Đặt phòng.`
     - `1. Đặt một ngày trong khoảng cho phép thì thành công.`
     - `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.`
   - **Cần loại bỏ (hoặc chờ người học chốt lại đối với phần tự thêm):**
     - `- Nếu muốn, thêm màn quản trị để đổi số ngày.` (loại bỏ vì trái quyết định "Không làm màn quản trị")
     - `- Không làm: hạn mức theo người; duyệt ngoại lệ.` (tự thêm — cần xác nhận loại bỏ hoặc chốt lại)
     - `- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` (tự thêm — cần xác nhận loại bỏ hoặc chốt lại)
