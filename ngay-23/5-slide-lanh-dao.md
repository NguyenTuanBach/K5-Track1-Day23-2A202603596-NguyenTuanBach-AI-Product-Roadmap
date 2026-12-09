# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Thử trợ lý AI đặt vé Zalo với 1 nhà xe qua Tết: tổng đài viên xử lý mỗi hội thoại ≤ 2,5 phút, prompt đạt ≥ 85% ca, 0 lỗi hứa sai vé. Ngày 60 (12/02/2027) quyết định bật Mức 1 (AI tự trả lời tin đơn giản) hay dừng. |
| 2. Ba việc chính | Bây giờ: prompt v3, bộ đề 200 ca, Mức 0 nhân viên duyệt 100% qua Tết, bật Mức 1 nếu qua cổng. · Tiếp theo: Mức 2, AI tự trả lời, nhân viên chỉ xác nhận chỗ; quyết định ngày 90. · Sau này: AI giữ chỗ tạm ngoài giờ, chỉ khi nhà xe có API. |
| 3. Cần gì | 1 người (tôi) bán thời gian 3 tháng; trưởng tổng đài 4 giờ mỗi tuần để chấm bộ đề và ký cổng; khoảng 3,4 triệu đồng mô hình và hạ tầng cho 4.500 hội thoại; quyền dùng tin nhắn Zalo đã ẩn danh; chủ nhà xe ký hồ sơ phân loại rủi ro trước ngày 60. |
| 4. Rủi ro lớn nhất | AI nói "xong rồi ạ" khi vé chưa được xác nhận (prompt v2 ở Lab 21 còn 1 ca như vậy), khách ra bến không có chỗ. Kiểm sớm: 0 lỗi nghiêm trọng trên 500 hội thoại Mức 0, và cài 5% ca sai vào hàng chờ, người duyệt phải bắt ≥ 90%. |
| 5. Khi nào xem lại | Ngày 30 (13/01/2027): prompt và bộ đề. Ngày 60 (12/02/2027): cổng Mức 1. Ngày 90 (14/03/2027): đi tiếp, sửa, đổi hướng hay dừng. Khi có mô hình mới: chạy lại bộ đề trong 7 ngày trước khi đổi. |

## B · Slide

- Link hoặc file slide: [ngay-23/slide-lanh-dao.pdf](slide-lanh-dao.pdf)

Trang 1 là slide 5 ô (ô 1 ở trên cùng), trang 2 là bảng lộ trình ba tầng. Mã nguồn của slide: [slide-lanh-dao.html](slide-lanh-dao.html).

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ: ngày 60 (12/02/2027) em giao Mức 0 chạy ổn qua Tết cho 1 nhà xe, prompt v3 qua quality bar, bộ đề 200 ca. Mức 1 bật từ 16/02/2027 nếu qua cổng: sửa < 15% và 0 lỗi nghiêm trọng trên 500 hội thoại. Tầng Tiếp theo: ngày 90 (14/03/2027) em đưa quyết định có lên Mức 2 không, ngày 180 quyết định có mở cho nhà xe thứ 2. Tầng Sau này (AI giữ chỗ): em chưa hứa ngày, chỉ làm khi nhà xe có API giữ chỗ và Mức 2 đã qua cổng. |
| Nếu sai thì sao? | Ngày 30 em báo trước nếu prompt chưa đạt 85% ca. Ngày 60 chưa qua cổng thì không lên Mức 1, giữ Mức 0 duyệt 100%, khách không bị ảnh hưởng vì người vẫn gửi mọi tin. Ngày 90 vẫn dưới 85% hoặc sửa ≥ 30% thì dừng dự án. Mức lỗ tối đa khoảng 5,3 triệu đồng (3,4 triệu mô hình và hạ tầng cộng 48 giờ của trưởng tổng đài × 40.000 đ) cộng 3 tháng công bán thời gian của em. Nếu xuất hiện lỗi nghiêm trọng gửi tới khách thì lùi một mức ngay trong ngày. |
