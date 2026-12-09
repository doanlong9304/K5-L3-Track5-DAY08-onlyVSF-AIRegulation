# Lab 8: ghi chép của nhóm

**Nhóm:** onlyVSF   **Thành viên có mặt:** @CapybaraSlayer96, @doanlong9304, @iat-123

## Ba câu hỏi
1. Hệ thống nào hai luật xếp khác nhau nhiều nhất? Vì sao hai luật khác nhau ở chỗ đó? **U05 MoodCam** lệch nhiều nhất: EU `CAM` (Điều 5, suy luận cảm xúc ở nơi làm việc), VN `THAP` vì Luật 134 không áp dụng cho hệ thống chỉ thí điểm ở Ba Lan. Nhóm U01 DriverFast, U02 SafeScore, U06 Phát hiện gian lận đều EU `CAO` (Phụ lục III điểm 4) nhưng VN `THAP`: EU xếp theo **mục đích** (việc làm và quản lý người lao động là lĩnh vực rủi ro cao), còn Việt Nam xếp theo **danh mục đóng** của QĐ 33/2026, mà danh mục này không có tuyển dụng và quản lý người lao động. Vì thế U01 phải có `EU-RM;EU-DG;EU-TD;EU-HO;EU-CA;EU-AR` ở EU nhưng chỉ `VN-PL;VN-TC` ở Việt Nam.
2. CaseCo đóng vai gì với FaceCheck và Robotaxi, và điều đó đổi nghĩa vụ của CaseCo thế nào? Với **U04 FaceCheck** và **U09 Robotaxi**, CaseCo là `BEN_TRIEN_KHAI`: mua hệ thống của FaceCheck Pte. Ltd. và của hãng xe tự lái nước ngoài. U04 là `TOI_THIEU` ở EU (Phụ lục III điểm 1(a) không gồm xác minh 1:1), nên CaseCo không có nghĩa vụ AI Act riêng mà chỉ còn nghĩa vụ dữ liệu sinh trắc. U09 là VN `CAO` (QĐ 33/2026: lái tự động mức cao); CaseCo không phải làm đánh giá sự phù hợp `VN-CA` hay hồ sơ kỹ thuật `VN-HS` (việc của nhà cung cấp), mà phải giám sát và can thiệp `VN-HO`, xử lý sự cố `VN-SC`, giải trình `VN-GT`, và là bên **bồi thường trước** nếu có thiệt hại.
3. Nếu chỉ được làm một nghĩa vụ trước 2/12/2027 cho DriverFast, nhóm chọn nghĩa vụ nào, vì sao? Chọn **`EU-DG`** (Điều 10, quản trị dữ liệu, xét thiên lệch). Ngày 7 cho thấy dữ liệu tuyển dụng của DriverFast có nguy cơ thiên lệch theo giới và tuổi; sự cố K1 trong `su-co.csv` cũng xuất phát từ dữ liệu huấn luyện. Sửa dữ liệu là gốc của các nghĩa vụ khác: không có dữ liệu đại diện thì `EU-RM`, `EU-CA` cũng không đạt. `EU-AR` cũng bắt buộc nhưng là việc hành chính, có thể làm nhanh sau.

## Câu hỏi nhóm mang sang Ngày 9
- Ai trong CaseCo nên được quyền phê duyệt đưa một hệ thống rủi ro cao vào sử dụng? Nhóm đề xuất một Hội đồng AI do Giám đốc Pháp chế và Tuân thủ chủ trì, owner nghiệp vụ của hệ thống trình hồ sơ; câu hỏi cho Ngày 9 là đánh giá tác động của DriverFast cần những ai ký trước khi bán thêm vào EU.
- Nếu Pháp chế kết luận tài xế ở Ba Lan không phải người lao động, SafeScore và Phát hiện gian lận còn là rủi ro cao không, và cần làm lại đánh giá tác động thế nào?

## Nguồn sử dụng trợ lý AI
Nhóm dùng trợ lý AI (Claude) để lập phân công, hướng dẫn quy trình và nháp các ô trong bài. Mọi bậc, mức và điều luật được kiểm lại với `du-lieu/eu-ai-act-tom-tat.md` và `du-lieu/luat-ai-vn-tom-tat.md`; các căn cứ chỉ dẫn những điều, phụ lục và lĩnh vực có trong hai bản tóm tắt này (Điều 5, 6(3), 50, Phụ lục III điểm 1(a), 4(a), 4(b), 5(b); Điều 7, 9, 10 Luật 134; QĐ 33/2026; NĐ 142).
