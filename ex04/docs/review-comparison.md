# Đối chiếu Self-Review và Independent-Review

## 1. Tài liệu đầu vào
- `ex04/docs/team-answers.md` (nguồn quyết định nghiệp vụ chính thức)
- `ex04/docs/self-review.md` (bảng tự kiểm tra ở Giai đoạn 1)
- `ex04/docs/independent-review.md` (kết quả kiểm định độc lập ở Giai đoạn 2)

---

## 2. Bảng đối chiếu chi tiết

| STT | Vấn đề | Self-review | Independent-review | Đánh giá |
|---|---|---|---|---|
| 1 | Mục Phạm vi: `khoảng một tháng tới` (đổi từ 14 ngày) | Có (Đổi điều đã chốt) | Có (Đổi điều đã chốt) | Đồng thuận |
| 2 | Mục Phạm vi: `hiện lời báo khi vượt` (thiếu nội dung ngày xa nhất còn đặt được) | Có (Thiếu) | Có (Thiếu) | Đồng thuận |
| 3 | Mục Phạm vi: `- Không làm: hạn mức theo người; duyệt ngoại lệ.` | Có (Tự thêm) | Có (Bảng: Tự thêm; Mục C: liệt kê vào "Quyết định chưa được giải đáp") | Cần xem xét lại |
| 4 | Mục Phạm vi: thiếu `Không làm màn quản trị` ở phần `Không làm` | Có (Thiếu) | Có (Thiếu) | Đồng thuận |
| 5 | Mục Phạm vi: `- Nếu muốn, thêm màn quản trị để đổi số ngày.` | Có (Đổi điều đã chốt / Bỏ ngỏ) | Có (Đổi điều đã chốt; Bỏ ngỏ) | Đồng thuận |
| 6 | Mục Hành vi: `web từ chối` (thiếu / sai lệch yêu cầu máy chủ phải từ chối) | Có (Thiếu / Đổi điều đã chốt) | Có (Thiếu; Đổi điều đã chốt) | Đồng thuận |
| 7 | Mục Hành vi: `báo lỗi phù hợp` (bỏ ngỏ & thiếu nội dung ngày xa nhất) | Có (Bỏ ngỏ / Thiếu) | Có (Bỏ ngỏ; Thiếu) | Đồng thuận |
| 8 | Mục Hành vi: `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` | Có (Bỏ ngỏ / Đổi điều đã chốt) | Có (Bỏ ngỏ; Đổi điều đã chốt) | Đồng thuận |
| 9 | Mục Trường hợp biên: `- Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` | Có (Bỏ ngỏ / Đổi điều đã chốt) | Có (Bỏ ngỏ; Đổi điều đã chốt) | Đồng thuận |
| 10 | Mục Trường hợp biên: `- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` | Có (Tự thêm) | Có (Bảng: Tự thêm; Mục C: liệt kê vào "Quyết định chưa được giải đáp") | Cần xem xét lại |
| 11 | Mục Trường hợp biên: `- Giới hạn được kiểm ở màn Đặt phòng.` | Có (Đổi điều đã chốt / Thiếu) | Có (Đổi điều đã chốt; Thiếu) | Đồng thuận |
| 12 | Mục Hành vi & Trường hợp biên: thiếu quy tắc `Hôm nay đặt được` | Có (Thiếu) | Có (Thiếu) | Đồng thuận |
| 13 | Mục Tiêu chí nghiệm thu 1: `khoảng cho phép` chưa rõ mốc hôm nay và ngày thứ 14 | Có (Bỏ ngỏ) | Có (Bỏ ngỏ) | Đồng thuận |
| 14 | Mục Tiêu chí nghiệm thu 2: `xử lý hợp lý` mơ hồ và thiếu các tiêu chí đã chốt | Có (Bỏ ngỏ / Thiếu) | Có (Bỏ ngỏ; Thiếu) | Đồng thuận |

---

## 3. Kiểm tra đặc biệt hai nhận định trong `independent-review.md`

### Nhận định 1: `Hạn mức theo người; duyệt ngoại lệ.`
- **Đối chiếu nguyên văn với `team-answers.md`:**
  Toàn bộ `team-answers.md` gồm 6 gạch đầu dòng, **không có bất kỳ dòng nào** đề cập đến "hạn mức theo người" hay "duyệt ngoại lệ". Quyết định "không thực hiện" duy nhất được ghi nhận trong `team-answers.md` là `- Không làm màn quản trị.`
- **Phân biệt bản chất:**
  - Đây **không phải** là "quyết định đã chốt không thực hiện" từ phía nhóm trong `team-answers.md`.
  - Đây là nội dung **Tự thêm** trong Spec (mục `- Không làm: hạn mức theo người; duyệt ngoại lệ.`).
  - Trong `independent-review.md`, bảng kết quả đã phân loại đúng là `Tự thêm`, nhưng việc đặt tên mục C là "Quyết định chưa được giải đáp" dễ gây hiểu nhầm rằng đây là một yêu cầu nghiệp vụ đang chờ nhóm trả lời, trong khi thực chất đây là **nội dung Spec tự thêm vào phần `Không làm` và cần người học quyết định giữ lại hay loại bỏ**.

### Nhận định 2: `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.`
- **Đối chiếu nguyên văn với `team-answers.md`:**
  `team-answers.md` **không có bất kỳ quy tắc nào** về việc đổi giờ một lịch hay miễn kiểm tra giới hạn.
- **Phân biệt bản chất:**
  - Đây là nội dung **Tự thêm** vào Spec (không có trong quyết định chính thức).
  - Cần tách bạch hai khía cạnh:
    1. Về nguồn gốc: nó **không có trong quyết định chính thức**, nên không được mặc nhiên coi là quy tắc đã chốt.
    2. Về hướng xử lý: đây là **nội dung cần người học tự quyết định có giữ lại hay loại bỏ** (nếu giữ lại phải là quyết định mới do người học xác nhận và phân biệt rõ với quyết định gốc trong `team-answers.md`).

---

## 4. Đánh giá độ chính xác
- **Mức độ trùng khớp:** Cả `self-review.md` và `independent-review.md` đều phát hiện cùng 14 vấn đề duy nhất (tương ứng 1-1 từ STT 1 đến STT 14) và khớp nhau về phân loại ở bảng (`Bỏ ngỏ`: 6 lượt, `Tự thêm`: 2 lượt, `Đổi điều đã chốt`: 6 lượt, `Thiếu`: 7 lượt; tổng 21 lượt phân loại).
- **Agent tìm thêm / bỏ sót / báo nhầm:** Không có vấn đề mới nào Agent tìm thêm ngoài 14 vấn đề đã nêu, không có vấn đề nào bị bỏ sót. Ở bảng tổng hợp của `independent-review.md`, Agent đã nhận diện đúng 2 nội dung ở STT 3 và STT 10 là `Tự thêm` (không sai kết quả phân loại ở bảng). Tuy nhiên, trong phần diễn giải ở Mục C của `independent-review.md`, Agent lại gọi chúng là "Quyết định chưa được giải đáp" — đây là sai lệch trong diễn giải, dễ gây hiểu nhầm hai nội dung tự thêm thành quyết định nghiệp vụ còn bỏ ngỏ. Vì vậy STT 3 và STT 10 được gắn nhãn `Cần xem xét lại`.
- **Cách đếm một câu / một vấn đề nhiều lần:**
  - Một số câu trong Spec có 2 vế chứa lỗi độc lập nên được tách thành 2 STT theo từng vế (câu 1 của `Phạm vi` tách thành STT 1 và STT 2; câu 1 của `Hành vi` tách thành STT 6 và STT 7).
  - Một số STT mang đồng thời 2 loại lỗi (ví dụ vừa `Bỏ ngỏ` vừa `Đổi điều đã chốt`), dẫn đến **14 vấn đề duy nhất** nhưng có **21 lượt phân loại**. Cách đếm này đã được tách bạch rõ ràng trong cả hai tài liệu, không gây đếm trùng số vấn đề duy nhất.

---

## 5. Tổng hợp

1. **Số vấn đề đồng thuận:** 12 vấn đề duy nhất (STT 1, 2, 4, 5, 6, 7, 8, 9, 11, 12, 13, 14).
2. **Số vấn đề Agent tìm thêm:** 0 vấn đề.
3. **Số vấn đề Agent bỏ sót:** 0 vấn đề.
4. **Số kết luận Agent báo nhầm:** 0 vấn đề.
5. **Số vấn đề cần xem xét lại:** 2 vấn đề duy nhất (STT 3 và STT 10 — đồng thuận ở bảng là `Tự thêm`, nhưng cần xem xét lại cách gọi ở Mục C của `independent-review.md` để phân biệt rõ giữa nội dung tự thêm cần người học quyết định giữ/bỏ với quyết định đã chốt không thực hiện).

**Tổng cộng theo số vấn đề duy nhất:** 14 vấn đề (12 Đồng thuận + 2 Cần xem xét lại).  
**Tổng cộng theo số lượt phân loại:** 21 lượt (`Bỏ ngỏ`: 6, `Tự thêm`: 2, `Đổi điều đã chốt`: 6, `Thiếu`: 7).
