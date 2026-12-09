# CS9 · Kinh tế sản phẩm: Trợ lý đặt vé Nhà xe Đồng Hành

"Việc" = **một hội thoại đặt vé trên Zalo**, từ tin đầu của khách đến khi phiếu đủ 5 trường bắt buộc hoặc khách dừng.

## 1 · Thông số đầu vào

| # | Thông số | Giá trị | Ghi chú |
|---|---|---|---|
| G1 | Số hội thoại đặt vé của 1 nhà xe | 1.500 mỗi tháng | 50 hội thoại mỗi ngày cho một nhà xe 4 tuyến, 8 chuyến mỗi ngày (lịch Lab 21); mùa Tết gấp 2–3 lần |
| G2 | Thời gian tổng đài viên xử lý tay một hội thoại, không có AI | 4 phút | Đọc tin, hỏi lại thông tin thiếu 1–2 lượt, tra lịch, nhập phiếu |
| G3 | Thời gian duyệt một bản nháp AI (đọc phiếu, sửa, bấm gửi) | 2 phút | Bằng một nửa xử lý tay; mục tiêu ≤ 2,5 phút của việc 3 |
| G4 | Chi phí một giờ của tổng đài viên | 40.000 đ | Lương 7 triệu đồng mỗi tháng ÷ 176 giờ, làm tròn |
| G5 | Chi phí mô hình mỗi hội thoại | 600 đ | 3 lượt AI mỗi hội thoại; mỗi lượt 2.500 token vào (prompt v2 của Lab 21 có bảng lịch) và 150 token ra; khoảng 200 đ mỗi lượt với mô hình hạng trung có cache prompt |
| G6 | Chi phí hạ tầng mỗi hội thoại | 150 đ | Máy chủ, lưu nhật ký, công cụ kết nối Zalo OA 225.000 đ mỗi tháng ÷ 1.500 hội thoại |
| G7 | Phí thu nhà xe | 1.500 đ mỗi hội thoại từ Mức 1; **miễn phí ở Mức 0** trong thời gian thử | Bằng khoảng 56% chi phí làm tay (2.667 đ) để nhà xe có lợi rõ từ Mức 1; Mức 0 miễn phí vì nhà xe chưa bớt được người |
| G8 | Tỷ lệ hội thoại có người duyệt theo mức | 100% / 40% / 15% / 5% | Theo thiết kế 4 mức ở [2-muc-tu-dong.md](2-muc-tu-dong.md) |

**Về người duyệt:** người duyệt là **tổng đài viên của nhà xe**, không phải người của mình. Vì vậy:

- **Giá trị mỗi việc** = thời gian xử lý tay tiết kiệm được = 4 ÷ 60 × 40.000 ≈ **2.667 đ** (sản phẩm tính theo giá trị cho nhà xe, theo hướng dẫn Nhiệm vụ 3).
- **Chi phí hệ thống mỗi việc** = mô hình + hạ tầng + % duyệt × giờ duyệt của tổng đài viên. Đây là con số bảng C ở Nhiệm vụ 3 tính.
- **Biên** ở bảng C = phần giá trị còn lại sau khi trừ toàn bộ chi phí, cho cả mình và nhà xe. Phần này chia thành phí mình thu (mục 3) và phần nhà xe giữ lại.

## 2 · Chi phí mỗi việc và biên theo mức (kịch bản cơ sở)

Một lần duyệt = 2 ÷ 60 × 40.000 ≈ 1.333 đ. Chi phí AI (mô hình + hạ tầng) = 750 đ.

| Mức | % duyệt | Chi phí hệ thống mỗi hội thoại | Biên trên giá trị 2.667 đ |
|---|---|---|---|
| Mức 0 · Gợi ý | 100% | 2.083 đ | 22% |
| Mức 1 · Hỗ trợ có duyệt | 40% | 1.283 đ | 52% |
| Mức 2 · Tự động một phần | 15% | 950 đ | 64% |
| Mức 3 · Tự động có giám sát | 5% | 817 đ | 69% |

Biên ≥ 60% chỉ đạt từ Mức 2. Mức 2 giữ được 60% khi thời gian duyệt mỗi lần **≤ khoảng 3,2 phút** (giữ nguyên các số khác).

## 3 · Ai được gì ở mỗi mức (kịch bản cơ sở)

| Mức | Nhà xe trả (phí + giờ duyệt của tổng đài viên) | Nhà xe tiết kiệm so với làm tay 2.667 đ | Mình thu | Mình lãi mỗi hội thoại |
|---|---|---|---|---|
| Mức 0 | 0 + 1.333 = 1.333 đ | 1.333 đ (50%) | 0 đ (miễn phí thử) | −750 đ |
| Mức 1 | 1.500 + 533 = 2.033 đ | 633 đ (24%) | 1.500 đ | 750 đ (50% doanh thu) |
| Mức 2 | 1.500 + 200 = 1.700 đ | 967 đ (36%) | 1.500 đ | 750 đ (50%) |
| Mức 3 | 1.500 + 67 = 1.567 đ | 1.100 đ (41%) | 1.500 đ | 750 đ (50%) |

Ở Mức 0 mình chịu lỗ 750 đ mỗi hội thoại. Thử 3 tháng với khoảng 4.500 hội thoại thì phần lỗ tiền mặt tối đa khoảng **3,4 triệu đồng**, nếu không bao giờ qua được Mức 1. Đây là con số "mức lỗ tối đa" trong [slide lãnh đạo](5-slide-lanh-dao.md).

## 4 · Kịch bản

| Kịch bản | Khác cơ sở | Biên Mức 1 | Biên Mức 2 | Nhà xe tiết kiệm ở Mức 2 | Mình lãi mỗi hội thoại |
|---|---|---|---|---|---|
| Tốt | Làm tay 5 phút (giá trị 3.333 đ), duyệt 1,5 phút, mô hình 400 đ | 72% | 79% | 1.683 đ (50%) | 950 đ |
| Cơ sở | Như mục 1 | 52% | 64% | 967 đ (36%) | 750 đ |
| Xấu | Làm tay chỉ 3 phút (giá trị 2.000 đ), duyệt 3 phút, mô hình 900 đ | 8% | 33% | 200 đ (10%) | 450 đ |

Ở kịch bản xấu, nhà xe **lỗ 300 đ mỗi hội thoại ở Mức 1** (trả 2.300 đ cho việc làm tay chỉ tốn 2.000 đ). Khi đó Mức 2 cũng không đạt 60%. Biến nguy hiểm nhất là **G3 (thời gian duyệt)**, rồi đến **G2 (thời gian làm tay)**: cả hai đều chưa đo, và cả hai được đo ở tầng Bây giờ.

## 5 · Điều kiện dừng về kinh tế

Khớp với dòng 8 tầng Bây giờ ở [3-lo-trinh-ba-tang.md](3-lo-trinh-ba-tang.md):

- **NẾU** tuần đầu (ngày 7) thời gian làm tay đo được dưới 3 phút mỗi hội thoại **THÌ** tính lại giá trị và phí trước khi bật Mức 0, vì giá trị sẽ dưới 2.000 đ.
- **NẾU VÀO** ngày 60 (12/02/2027) thời gian duyệt trung vị ở Mức 0 vẫn trên 3 phút **THÌ** không lên Mức 1 và không mời thêm nhà xe: ở mức đó Mức 2 chỉ còn sát 60% và nhà xe gần như không có lợi ở Mức 1.
- **NẾU VÀO** ngày 90 (14/03/2027) chi phí AI thật (mô hình + hạ tầng) trên 1.050 đ mỗi hội thoại **THÌ** thử mô hình nhỏ hơn trên bộ đề trước khi lên Mức 2, vì phí 1.500 đ chỉ còn lãi dưới 30%.
