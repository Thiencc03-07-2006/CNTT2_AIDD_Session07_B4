Đã hoàn thành **Giai đoạn 4.1 — Xác minh lệnh kiểm chứng (chỉ đọc/kiểm tra, không chỉnh sửa tài liệu)**.

### 1. Kết quả chạy riêng từng lệnh

#### Lệnh 1 — Kiểm tra các cụm từ mơ hồ trong Spec
- **Lệnh đã chạy:** `cd "D:\Doanh nghiep\AI_Driven_Software_Development\S7\homework-session-07-bank"; $m = Select-String -Path "ex04\docs\specs\booking-window.md" -Pattern "một tháng|hợp lý|có thể|hoặc|nếu muốn|tùy trường hợp" -AllMatches; Write-Output "Matches: $($m.Count)"; exit $LASTEXITCODE`
- **Exit code:** `0`
- **Kết quả thực tế:** `Matches: 0` (không tìm thấy cụm từ mơ hồ nào trong [booking-window.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/homework-session-07-bank/ex04/docs/specs/booking-window.md)).
- **Kết luận:** **PASS**

#### Lệnh 2 — Kiểm tra sự tồn tại của các file cần thiết
- **Lệnh đã chạy:** `cd "D:\Doanh nghiep\AI_Driven_Software_Development\S7\homework-session-07-bank"; Get-ChildItem -Recurse ex04 -File -Name`
- **Exit code:** `0`
- **Kết quả thực tế:** Tìm thấy đầy đủ 6 file:
  - [independent-review.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/homework-session-07-bank/ex04/docs/independent-review.md)
  - [review-comparison.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/homework-session-07-bank/ex04/docs/review-comparison.md)
  - [self-review.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/homework-session-07-bank/ex04/docs/self-review.md)
  - [stage-3-decisions.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/homework-session-07-bank/ex04/docs/stage-3-decisions.md)
  - [team-answers.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/homework-session-07-bank/ex04/docs/team-answers.md)
  - [booking-window.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/homework-session-07-bank/ex04/docs/specs/booking-window.md)
- **Kết luận:** **PASS**

#### Lệnh 3 — Kiểm tra Git repository và Git status
- **Lệnh đã chạy:** `cd "D:\Doanh nghiep\AI_Driven_Software_Development\S7\homework-session-07-bank"; git status --short`
- **Exit code:** `1`
- **Kết quả thực tế:** `fatal: not a git repository (or any of the parent directories): .git`
- **Kết luận:** **NOT APPLICABLE – Workspace không phải Git repository**

---

### 2. Kết luận
- **Exit code 1 xuất phát từ bước nào?** Xuất phát từ bước kiểm tra `git status --short` (nằm ở cuối chuỗi lệnh gộp ở Giai đoạn 4), do thư mục workspace không phải là Git repository.
- **Có bước kiểm tra nội dung nào thực sự thất bại không?** **Không.** Cả hai bước kiểm tra nội dung (quét cụm từ mơ hồ trong Spec và kiểm tra tồn tại các tài liệu) đều đạt **PASS** với exit code `0`.
- **Spec hiện tại có đáp ứng sáu quyết định chính thức không?** **Có.** [booking-window.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/homework-session-07-bank/ex04/docs/specs/booking-window.md) hiện tại phản ánh đầy đủ cả 6 quyết định trong [team-answers.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/homework-session-07-bank/ex04/docs/team-answers.md) và đã loại bỏ 2 nội dung tự thêm theo [stage-3-decisions.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/homework-session-07-bank/ex04/docs/stage-3-decisions.md).
- **Có thể chuyển sang Giai đoạn 5 chưa?** **Có thể chuyển sang Giai đoạn 5** (kiểm tra cuối sau chỉnh sửa và chuẩn bị đóng gói bài nộp).

Dừng tại đây theo yêu cầu, chưa chỉnh sửa hay tạo thêm file nào.

Đã hoàn thành **Giai đoạn 5 — Hoàn thiện và kiểm tra bài nộp S07 Bài 04**.

### A. Kết quả kiểm tra
- **Chất lượng Spec cuối cùng ([booking-window.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/%5BTenLop%5D_AIDD_Session07_Ex04/ex04/docs/specs/booking-window.md)):** Đáp ứng đầy đủ 6 quyết định trong [team-answers.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/%5BTenLop%5D_AIDD_Session07_Ex04/ex04/docs/team-answers.md) (14 ngày tính cả ngày thứ 14, hôm nay đặt được / ngày đã qua không đặt được, lịch cũ giữ nguyên, máy chủ từ chối, lời báo ghi rõ ngày xa nhất còn đặt được, không làm màn quản trị) và 2 quyết định Giai đoạn 3 (loại bỏ `hạn mức theo người; duyệt ngoại lệ` và loại bỏ câu khẳng định về đổi giờ không cần kiểm giới hạn).
- **Đối chiếu bản nguồn:** Đã kiểm tra SHA-256 toàn bộ 6 file trong `ex04/docs/` giữa bản gốc (`homework-session-07-bank\ex04`) và bản trong thư mục nộp bài — **6/6 file khớp hoàn toàn (`match=True`)**.
- **Tính sạch của gói nộp:** Không có file thừa, không có file rỗng, không có `node_modules`, `build`, hoặc tài liệu ngoài `ex04`. Bản gốc trong `homework-session-07-bank\ex04` được giữ nguyên.
- **Trạng thái Git:** `NOT APPLICABLE` — Workspace không phải là Git repository (không khởi tạo Git mới, không commit/push).

### B. Các file đã tạo hoặc cập nhật
- Tạo thư mục gói nộp `D:\Doanh nghiep\AI_Driven_Software_Development\S7\[TenLop]_AIDD_Session07_Ex04` (giữ nguyên `[TenLop]` vì chưa có tên lớp thực tế trong workspace).
- Tạo [ai-log.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/%5BTenLop%5D_AIDD_Session07_Ex04/ai-log.md) theo đúng 3 mục của template [templates/ai-log.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/homework-session-07-bank/templates/ai-log.md).
- Sao chép đầy đủ 6 tài liệu mới nhất từ `homework-session-07-bank\ex04\docs\` sang thư mục nộp bài và tạo sẵn thư mục `evidence/`.

### C. Cấu trúc thư mục bài nộp
```text
[TenLop]_AIDD_Session07_Ex04/
├── ex04/
│   └── docs/
│       ├── team-answers.md
│       ├── self-review.md
│       ├── independent-review.md
│       ├── review-comparison.md
│       ├── stage-3-decisions.md
│       └── specs/
│           └── booking-window.md
├── ai-log.md
└── evidence/
```

### D. Ảnh minh chứng đã có
- Hiện chưa có ảnh `.png` nào trong `evidence/` (không tạo ảnh giả trong môi trường terminal).

### E. Ảnh minh chứng còn thiếu
Cần người dùng tự chụp màn hình thực tế từ giao diện IDE/chat và lưu vào `D:\Doanh nghiep\AI_Driven_Software_Development\S7\[TenLop]_AIDD_Session07_Ex04\evidence\`:
1. `01-self-review.png`: Nội dung bảng tự rà soát trong `ex04/docs/self-review.md` (và đối chiếu với Spec ban đầu / `team-answers.md`).
2. `02-agent-independent-review.png`: Kết quả kiểm định độc lập trong `ex04/docs/independent-review.md`.
3. `03-comparison-and-decisions.png`: Bảng đối chiếu trong `ex04/docs/review-comparison.md` và quyết định Giai đoạn 3 trong `ex04/docs/stage-3-decisions.md`.
4. `04-spec-changes.png`: Nội dung Spec cuối cùng trong `ex04/docs/specs/booking-window.md`.
5. `05-final-verification.png`: Kết quả kiểm chứng cuối (Giai đoạn 4.1 và kiểm tra gói nộp).

### F. Đối chiếu yêu cầu đề bài
- Spec khớp 100% với `team-answers.md`: **Đạt**
- Loại bỏ nội dung tự thêm theo Giai đoạn 3: **Đạt**
- Không viết code / không triển khai tính năng: **Đạt**
- `ai-log.md` theo đúng template: **Đạt**
- Tên lớp `[TenLop]` và ảnh minh chứng `evidence/`: **Chờ người dùng hoàn tất**

### G. Vấn đề còn tồn tại
1. Tên thư mục đang để dạng giữ chỗ `[TenLop]_AIDD_Session07_Ex04` do chưa có thông tin tên lớp cụ thể.
2. Thư mục `evidence/` hiện đang trống, cần bổ sung 5 ảnh chụp màn hình thực tế.

### H. Hướng dẫn bước cuối để người dùng nộp bài
1. Chụp 5 ảnh màn hình thực tế nêu ở mục E và lưu vào thư mục `evidence/` với đúng tên file tương ứng.
2. Đổi tên thư mục `[TenLop]_AIDD_Session07_Ex04` bằng tên lớp thật của bạn (ví dụ: `D22CQCN01_AIDD_Session07_Ex04`).
3. Kiểm tra lại một lần cuối [ai-log.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/%5BTenLop%5D_AIDD_Session07_Ex04/ai-log.md) và [booking-window.md](file:///D:/Doanh%20nghiep/AI_Driven_Software_Development/S7/%5BTenLop%5D_AIDD_Session07_Ex04/ex04/docs/specs/booking-window.md), sau đó nén hoặc nộp thư mục theo hướng dẫn của lớp.

Dừng tại đây để bạn kiểm tra và duyệt gói bài nộp.