# Kiểm định Specification Độc Lập (Giai đoạn 2)

## 1. Tài liệu đầu vào
- **Nguồn quyết định nghiệp vụ chính thức:** `ex04/docs/team-answers.md`
- **Spec cần kiểm định:** `ex04/docs/specs/booking-window.md`

---

## 2. Bảng kết quả kiểm định

| STT | Vị trí/câu trong Spec | Loại vấn đề | Bằng chứng từ team-answers | Đề xuất xử lý |
|---|---|---|---|---|
| 1 | `## Phạm vi`: `- Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` (vế `khoảng một tháng tới`) | Đổi điều đã chốt | `- Được đặt xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14.` | Sửa `khoảng một tháng tới` thành `14 ngày kể từ hôm nay, tính cả ngày thứ 14`. |
| 2 | `## Phạm vi`: `- Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` (vế `hiện lời báo khi vượt`) | Thiếu | `- Lời báo ghi rõ ngày xa nhất còn đặt được.` | Bổ sung yêu cầu nội dung lời báo phải ghi rõ ngày xa nhất còn đặt được. |
| 3 | `## Phạm vi`: `- Không làm: hạn mức theo người; duyệt ngoại lệ.` | Tự thêm | Không có bằng chứng trong `team-answers.md` (chưa được đề cập). | Không coi là quyết định đã chốt; chuyển người học quyết định giữ lại hay loại bỏ khỏi Spec. |
| 4 | `## Phạm vi` (phần `Không làm`) | Thiếu | `- Không làm màn quản trị.` | Bổ sung `màn quản trị` vào danh sách `Không làm`. |
| 5 | `## Phạm vi`: `- Nếu muốn, thêm màn quản trị để đổi số ngày.` | Đổi điều đã chốt; Bỏ ngỏ | `- Không làm màn quản trị.` | Loại bỏ hoàn toàn câu này để đúng với quyết định không làm màn quản trị. |
| 6 | `## Hành vi`: `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` (cụm `web từ chối`) | Thiếu; Đổi điều đã chốt | `- Máy chủ phải từ chối, không chỉ chặn trên màn hình.` | Sửa rõ thành máy chủ phải từ chối (không chỉ chặn trên màn hình). |
| 7 | `## Hành vi`: `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` (cụm `báo lỗi phù hợp`) | Bỏ ngỏ; Thiếu | `- Lời báo ghi rõ ngày xa nhất còn đặt được.` | Thay `báo lỗi phù hợp` bằng quy định cụ thể: lời báo ghi rõ ngày xa nhất còn đặt được. |
| 8 | `## Hành vi`: `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` | Bỏ ngỏ; Đổi điều đã chốt | `- Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày.` | Loại bỏ phương án `bị hủy hoặc`, chốt rõ lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày. |
| 9 | `## Trường hợp biên`: `- Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` | Bỏ ngỏ; Đổi điều đã chốt | `- Được đặt xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14.` | Sửa thành khẳng định: tính cả ngày thứ 14 kể từ hôm nay. |
| 10 | `## Trường hợp biên`: `- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` | Tự thêm | Không có bằng chứng trong `team-answers.md` (chưa được đề cập). | Chưa thể kết luận từ `team-answers.md`; chuyển người học tự quyết định có giữ quy tắc đổi giờ này hay loại bỏ. |
| 11 | `## Trường hợp biên`: `- Giới hạn được kiểm ở màn Đặt phòng.` | Đổi điều đã chốt; Thiếu | `- Máy chủ phải từ chối, không chỉ chặn trên màn hình.` | Bổ sung/sửa rõ giới hạn phải được kiểm tra và từ chối ở phía máy chủ, không chỉ ở màn Đặt phòng. |
| 12 | `## Hành vi` & `## Trường hợp biên` (quy tắc cho ngày hôm nay) | Thiếu | `- Hôm nay đặt được. Ngày đã qua thì không.` | Bổ sung rõ trường hợp ngày hôm nay được phép đặt (Spec hiện mới nhắc `ngày đã qua`). |
| 13 | `## Tiêu chí nghiệm thu`: `1. Đặt một ngày trong khoảng cho phép thì thành công.` | Bỏ ngỏ | `- Được đặt xa nhất 14 ngày kể từ hôm nay, **tính cả** ngày thứ 14.` và `- Hôm nay đặt được. Ngày đã qua thì không.` | Làm rõ `khoảng cho phép` trong tiêu chí nghiệm thu là từ hôm nay đến hết ngày thứ 14. |
| 14 | `## Tiêu chí nghiệm thu`: `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` | Bỏ ngỏ; Thiếu | `- Máy chủ phải từ chối, không chỉ chặn trên màn hình.` / `- Lời báo ghi rõ ngày xa nhất còn đặt được.` / `- Hôm nay đặt được. Ngày đã qua thì không.` / `- Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày.` | Thay `xử lý hợp lý` bằng tiêu chí cụ thể: máy chủ từ chối và trả về lời báo ghi rõ ngày xa nhất còn đặt được; bổ sung tiêu chí cho ngày đã qua và lịch đặt từ trước giữ nguyên. |

---

## 3. Phân tích bổ sung

### A. Tổng hợp
- **Tổng số vấn đề duy nhất:** 14 vấn đề (tương ứng STT 1 đến 14 trong bảng).
- **Tổng số lượt phân loại:** 21 lượt (do một số vị trí/câu trong Spec chứa đồng thời 2 loại vấn đề):
  - **Bỏ ngỏ:** 6 lượt (STT 5, 7, 8, 9, 13, 14)
  - **Tự thêm:** 2 lượt (STT 3, 10)
  - **Đổi điều đã chốt:** 6 lượt (STT 1, 5, 6, 8, 9, 11)
  - **Thiếu:** 7 lượt (STT 2, 4, 6, 7, 11, 12, 14)
- **Nhận xét nhất quán giữa các mục:**
  - Mục `Vấn đề` (`Có người giữ chỗ trước cả quý rồi không dùng.`) phù hợp với bối cảnh và không mâu thuẫn với `team-answers.md`.
  - Cụm `khoảng cho phép` ở `Trường hợp biên` và `Tiêu chí nghiệm thu` phụ thuộc vào `một tháng tới` ở `Phạm vi` nên kéo theo sự sai lệch dây chuyền so với mốc 14 ngày.

### B. Vấn đề nghiêm trọng
Những nội dung dưới đây có nguy cơ khiến người triển khai hiểu sai hoàn toàn yêu cầu nghiệp vụ:
1. **Sai số ngày giới hạn (STT 1, 9):** Ghi `một tháng tới` và để ngỏ ngày cuối thay vì `14 ngày kể từ hôm nay, tính cả ngày thứ 14`.
2. **Bỏ qua kiểm tra ở máy chủ (STT 6, 11):** Chỉ viết `web từ chối` và `kiểm ở màn Đặt phòng`, dễ dẫn đến chỉ validate phía giao diện mà bỏ qua yêu cầu bắt buộc `Máy chủ phải từ chối`.
3. **Để ngỏ số phận lịch đã đặt từ trước (STT 8):** Viết `sẽ bị hủy hoặc giữ nguyên` có thể dẫn đến xóa/hủy dữ liệu lịch hợp lệ đã đặt trước đó.
4. **Mở cửa cho màn quản trị (STT 4, 5):** Viết `Nếu muốn, thêm màn quản trị để đổi số ngày` trái ngược hoàn toàn với quyết định `Không làm màn quản trị`.
5. **Tiêu chí nghiệm thu mơ hồ (STT 14):** Dùng `xử lý hợp lý` khiến không có chuẩn kiểm thử rõ ràng cho thông báo lỗi chứa ngày xa nhất còn đặt được và hành vi từ chối của máy chủ.

### C. Quyết định chưa được giải đáp
Các nội dung sau xuất hiện trong Spec nhưng **không có câu trả lời** trong `team-answers.md`, nên chưa thể kết luận chỉ từ nguồn chính thức:
1. `hạn mức theo người; duyệt ngoại lệ` (STT 3 — mục `Phạm vi / Không làm`): Không rõ nhóm có muốn giữ làm ranh giới loại trừ hay loại bỏ khỏi Spec.
2. `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` (STT 10 — mục `Trường hợp biên`): Chưa có quyết định chính thức về việc khi chỉnh sửa giờ của một lịch đã tồn tại có cần kiểm tra giới hạn ngày hay không (đặc biệt với lịch cũ đặt xa hơn 14 ngày).

### D. Đề xuất
- **Với 12 vấn đề đã có bằng chứng rõ ràng trong `team-answers.md` (STT 1, 2, 4, 5, 6, 7, 8, 9, 11, 12, 13, 14):** Chỉnh sửa Spec theo đúng từng điểm đã chốt trong `team-answers.md` như nêu ở cột "Đề xuất xử lý".
- **Với 2 vấn đề tự thêm chưa có câu trả lời trong `team-answers.md` (STT 3, 10):** Trình bày cho người học xem xét và tự chốt:
  - Quyết định giữ lại hay xóa `- Không làm: hạn mức theo người; duyệt ngoại lệ.`
  - Quyết định giữ lại, chỉnh sửa hay xóa `- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.`
