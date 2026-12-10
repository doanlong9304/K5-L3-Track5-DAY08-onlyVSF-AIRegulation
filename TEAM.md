# TEAM · Track 5 · Day 08

- **Tên nhóm**: onlyVSF
- **Lớp**: L3 - Track5
- **Nhóm đọc chéo ma trận nghĩa vụ của chúng tôi**: Nhóm BaChiEm

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 8 và capstone vào cột Phân công.

> **Ghi chú:** Cột "Họ và tên" và "MSSV" của thành viên được điền theo yêu cầu của labcoach, nên khác với hướng dẫn mặc định ở trên (để trống trên fork công khai).

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | iat-123 | Trần Văn Tài | 2A202603506 | Chu trình 3: `nist.csv`. Lab 8 bước 5: `tranh-luan.md` (U02, U06). Capstone: bổ sung `EU-LOG` vào `xep-loai-rui-ro.csv` và mục "Tuân thủ pháp luật về AI" trong Charter |
| 2 | doanlong9304 | Đoàn Gia Long | 2A202603443 | Chủ fork (lượt 0). Lượt 2: Chu trình 2, `so-sanh.csv`. Lượt 5: Lab 8 bước 3–4, mức VN, nghĩa vụ, quyết định trong `ma-tran.csv`. Lượt 8: capstone, `xep-loai-rui-ro.csv` và `danh-muc-ai.csv` |
| 3 | CapybaraSlayer96 | Đoàn Xuân Duy Bảo | 2A202603858 | Lượt 1: Chu trình 1, `bac-eu.csv`. Lượt 4: Lab 8 bước 1–2, vai và bậc EU (`vai_caseco`, `bac_eu`, `can_cu_eu`) trong `ma-tran.csv`. Lượt 7: Lab 8 bước 6, ghi chép `lab-8.md` |

## Vai trong ba chu trình và Lab 8

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to thẻ tình huống, đối chiếu tóm tắt luật, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-08/lab-8.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · EU AI Act | CapybaraSlayer96 | doanlong9304 | iat-123 |
| Chu trình 2 · Luật AI Việt Nam | doanlong9304 | iat-123 | CapybaraSlayer96 |
| Chu trình 3 · NIST AI RMF | iat-123 | CapybaraSlayer96 | doanlong9304 |
| Lab 8 · Bước 1–2 | CapybaraSlayer96 | doanlong9304 | iat-123 |
| Lab 8 · Bước 3–4 | doanlong9304 | iat-123 | CapybaraSlayer96 |
| Lab 8 · Bước 5 | iat-123 | CapybaraSlayer96 | doanlong9304 |
| Lab 8 · Bước 6 | CapybaraSlayer96 | doanlong9304 | iat-123 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @iat-123

- Việc đã làm: Viết lập luận hai phía cho U02 SafeScore và U06 Phát hiện gian lận trong `ngay-08/tranh-luan.md`, tách dữ kiện của thẻ khỏi giả định và chuyển các điều chưa biết (tài xế có phải người lao động không, có người xem xét thật không) thành câu hỏi cho Pháp chế.
- Điều học được: Profiling chỉ chặn ngoại lệ Điều 6(3), không tự đưa hệ thống vào Phụ lục III; phải khớp Phụ lục III trước rồi mới xét ngoại lệ.

### @CapybaraSlayer96

- Việc đã làm: Lượt 1, 4, 7: xếp bậc EU cho 6 tình huống (`bac-eu.csv`), xác định vai CaseCo và bậc EU kèm căn cứ cho 10 thẻ trong `ma-tran.csv`, viết ghi chép `lab-8.md`.
- Điều học được: Bậc EU đi theo mục đích sử dụng, không theo công nghệ: cùng là khuôn mặt nhưng FaceCheck đối chiếu 1:1 chỉ ở bậc tối thiểu (Phụ lục III điểm 1(a) không gồm xác minh), còn MoodCam suy luận cảm xúc ở nơi làm việc thì bị cấm theo Điều 5.

### @doanlong9304

- Việc đã làm: đối chiếu các tình huống của CaseCo với EU AI Act và Luật Trí tuệ nhân tạo Việt Nam, rồi điền mức rủi ro, căn cứ, nghĩa vụ chính, người phụ trách và hạn hoàn thành. Dùng danh mục Ngày 7 của nhóm, rà lại các trường hợp DriverFast, MoodCam và PayLater, đồng thời kiểm tra cả mã lẫn tên để tránh ghép nhầm FaceCheck với trợ lý lập trình.
- Điều học được: Trước khi xếp mức rủi ro, cần xác định luật nào áp dụng, hệ thống được dùng vào việc gì và ai chịu trách nhiệm ở từng thị trường. Em cũng học được rằng script có thể báo đạt dù tên hệ thống bị ghép sai, vì vậy cần đối chiếu kết quả với danh mục gốc
