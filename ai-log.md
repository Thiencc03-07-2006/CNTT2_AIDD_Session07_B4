# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `BẮT ĐẦU TỪ GIAI ĐOẠN 0. CHỈ KHẢO SÁT READ-ONLY, SAU ĐÓ CHUYỂN SANG GIAI ĐOẠN 1 VÀ CHỜ TÔI TỰ LẬP BẢNG.` | Báo cáo cấu trúc `ex04`, trạng thái không có Git repo, 5 mục của `booking-window.md`, và cung cấp nguyên văn `team-answers.md` cùng `booking-window.md` rồi dừng lại. | Đối chiếu danh sách file thực tế và kiểm tra không có file nào bị sửa. |
| 2 | `Tự đối chiếu toàn bộ Spec với các quyết định trong team-answers.md... Tạo tài liệu: ex04/docs/self-review.md` | Tạo `ex04/docs/self-review.md` với bảng 14 vấn đề (Bỏ ngỏ: 6, Tự thêm: 2, Đổi điều đã chốt: 6, Thiếu: 7) và giữ nguyên Spec gốc. | Đọc lại `self-review.md`, kiểm tra trích dẫn khớp nguyên văn `booking-window.md`. |
| 3 | `GIAI ĐOẠN 2: KIỂM ĐỊNH SPEC ĐỘC LẬP... tạo: ex04/docs/independent-review.md` | Tạo `ex04/docs/independent-review.md` với bảng 14 vấn đề duy nhất (21 lượt phân loại), nêu 5 vấn đề nghiêm trọng và đề xuất xử lý. | Đọc lại `independent-review.md`, kiểm tra số đếm và trích dẫn từ `team-answers.md`. |
| 4 | `ĐỐI CHIẾU SELF-REVIEW VÀ INDEPENDENT-REVIEW... Tạo: ex04/docs/review-comparison.md` | Tạo `ex04/docs/review-comparison.md`: 12 vấn đề đồng thuận, 2 vấn đề cần xem xét lại (STT 3 và STT 10), 0 tìm thêm/bỏ sót/báo nhầm. | Kiểm tra đặc biệt 2 nhận định về `hạn mức theo người; duyệt ngoại lệ` và `Đổi giờ một lịch...` với `team-answers.md`. |
| 5 | `GIAI ĐOẠN 4 – CHỈNH SỬA SPEC THEO QUYẾT ĐỊNH ĐÃ DUYỆT` (kèm 2 quyết định Giai đoạn 3) | Sửa `ex04/docs/specs/booking-window.md`, tạo `ex04/docs/stage-3-decisions.md`, cập nhật diễn giải trong `ex04/docs/review-comparison.md`. | Đọc lại toàn bộ Spec mới, đối chiếu 6 quyết định trong `team-answers.md`, kiểm tra không sửa `team-answers.md`. |
| 6 | `GIAI ĐOẠN 4.1 – XÁC MINH LỆNH KIỂM CHỨNG EXIT CODE 1` | Chạy tách riêng 3 lệnh: quét từ mơ hồ (`exit 0`, 0 kết quả), kiểm tra file (`exit 0`, đủ 6 file), `git status` (`exit 1` - không phải Git repo). | Xác nhận exit code 1 chỉ do workspace không phải Git repository, không có lỗi nội dung. |
| 7 | `GIAI ĐOẠN 5 – HOÀN THIỆN VÀ KIỂM TRA BÀI NỘP S07 BÀI 04` | Tạo gói nộp `[TenLop]_AIDD_Session07_Ex04`, hoàn thiện `ai-log.md` theo đúng mẫu và kiểm tra đối chiếu bản nguồn. | Đối chiếu file trong gói nộp với bản gốc, kiểm tra không có file thừa/rỗng và ghi nhận ảnh minh chứng còn thiếu. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Spec tự thêm `- Không làm: hạn mức theo người; duyệt ngoại lệ.` (không có trong `team-answers.md`) | Loại bỏ khỏi Spec (ghi nhận tại `stage-3-decisions.md`, không coi là quyết định gốc của nhóm). | `team-answers.md` không xác nhận hai quy tắc này và chúng không cần thiết để mô tả giới hạn đặt trước. |
| Spec tự thêm `- Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` (không có trong `team-answers.md`) | Loại bỏ câu khẳng định khỏi Spec (ghi nhận tại `stage-3-decisions.md`, không tự tạo quy tắc thay thế). | Đây là quy tắc tự bổ sung, không có căn cứ từ `team-answers.md`; không tự suy diễn khi nhóm chưa quyết định. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì:
  1. Ở Giai đoạn 2 (`independent-review.md`), dù bảng đã phân loại đúng 2 nội dung (`hạn mức theo người; duyệt ngoại lệ` và `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi`) là `Tự thêm`, phần diễn giải ở Mục C lại gọi chúng là "Quyết định chưa được giải đáp".
  2. Ở Giai đoạn 4, lệnh kiểm chứng gộp trả về `Exited with code 1` do chạy `git status --short` ở cuối lệnh trong workspace không phải Git repository.
- Phát hiện bằng cách nào:
  1. Phát hiện khi thực hiện bước kiểm tra đặc biệt trong `review-comparison.md` đối chiếu nguyên văn với `team-answers.md`.
  2. Phát hiện khi kiểm tra log chạy lệnh và tách riêng 3 bước kiểm tra tại Giai đoạn 4.1.
- Đã xử lý và kiểm lại ra sao:
  1. Cập nhật Mục 4 của `review-comparison.md` để phân biệt rõ sai lệch diễn giải với kết quả phân loại ở bảng; đồng thời loại bỏ 2 nội dung tự thêm khỏi `booking-window.md` theo quyết định Giai đoạn 3 của người dùng.
  2. Chạy riêng từng lệnh kiểm chứng ở Giai đoạn 4.1: `Select-String` quét từ mơ hồ trả về `Matches: 0` (exit 0), `Get-ChildItem` đủ 6 file (exit 0), `git status --short` xác nhận `NOT APPLICABLE – Workspace không phải Git repository`.
