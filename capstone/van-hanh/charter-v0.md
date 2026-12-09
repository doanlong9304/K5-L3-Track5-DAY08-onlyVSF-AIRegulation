# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–7 từ fork Ngày 7. Ngày 8 điền mục "Tuân thủ pháp luật về AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

Điền ở Ngày 7.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>

## Tuân thủ pháp luật về AI

- Thị trường CaseCo hoạt động và luật về AI áp dụng ở mỗi nơi (Luật 134/2025; EU AI Act nếu có hệ thống dùng ở EU): CaseCo hoạt động ở Việt Nam và EU (Berlin, sắp mở Ba Lan), nên chịu cả Luật AI 134/2025 của Việt Nam và EU AI Act. Bốn hệ thống A11–A14 nằm ngoài phạm vi EU theo Điều 2, với giả định công cụ và đầu ra chỉ dùng nội bộ ở Việt Nam; nếu đầu ra được dùng ở EU thì phải rà lại.
- Số hệ thống rủi ro cao theo từng luật, và hệ thống nào hai luật xếp khác nhau: EU: 3 hệ thống rủi ro cao (A05 Phát hiện cuốc xe gian lận và A08 SafeScore theo Phụ lục III điểm 4(b); A10 DriverFast theo Phụ lục III điểm 4(a)). VN: 0 hệ thống rủi ro cao, vì cả ba không thuộc danh mục QĐ 33/2026. Hai luật xếp khác nhau ở cả ba vì Phụ lục III của EU bao trùm quản lý lao động và tuyển dụng, còn danh mục của Việt Nam thì không. A05 và A08 còn phụ thuộc giả định tài xế thuộc phạm vi quản lý lao động (chờ Pháp chế xác nhận). Chi tiết: capstone/khung-ai/xep-loai-rui-ro.csv
- Ai trong CaseCo tự phân loại hệ thống trước khi đưa vào sử dụng, và ai ký hồ sơ phân loại: Chủ hệ thống (cột owner_tuan_thu) lập hồ sơ phân loại, ví dụ Trưởng phòng Quản lý rủi ro cho A05, Trưởng phòng Vận hành tài xế cho A08, Trưởng phòng Tuyển dụng tài xế cho A10. Trưởng phòng Pháp chế rà và ký, nên Pháp chế chịu trách nhiệm xác nhận cuối cùng. Với hệ thống do chính Pháp chế làm chủ (A13) thì Giám đốc Vận hành ký để giữ tính độc lập.
- Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành (ví dụ trước 2/12/2027 cho hệ thống thuộc Phụ lục III): EU-RM (quản lý rủi ro, Điều 9), EU-HO (giám sát của con người, Điều 14) và EU-LOG (tự ghi nhật ký sự kiện, Điều 12), vì cả ba áp dụng cho mọi hệ thống rủi ro cao của CaseCo với vai nhà cung cấp. Hạn luật là 2/12/2027; hạn nội bộ là cuối tháng 11/2027 (trước hạn luật vài ngày) để dự phòng.
- Khung quản lý dùng để tổ chức việc tuân thủ (NIST AI RMF, ISO/IEC 42001) và lý do chọn: Dùng cả hai. NIST AI RMF để tổ chức công việc hằng ngày theo Govern, Map, Measure, Manage. ISO/IEC 42001 là hệ thống quản lý có thể được chứng nhận, giúp tổ chức việc tuân thủ và làm bằng chứng quản trị với khách hàng như hãng taxi ở Berlin, nhưng không thay thế đánh giá sự phù hợp theo EU AI Act. Câu hỏi cho Pháp chế: mức độ chứng nhận ISO/IEC 42001 có thể được công nhận trong hồ sơ tuân thủ EU AI Act đến đâu.