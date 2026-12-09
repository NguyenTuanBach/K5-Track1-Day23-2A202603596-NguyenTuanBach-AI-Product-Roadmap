# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

Sản phẩm: **Trợ lý đặt vé Nhà xe Đồng Hành** (tên giả, dữ liệu tự tạo), sản phẩm đã đặc tả và đánh giá ở Lab 21. Nguồn số liệu thật: repo Public [Lab 21 · Evaluation as a new PRD](https://github.com/NguyenTuanBach/K5-Track1-Day21-2A202603596-NguyenTuanBach-Evaluation-as-a-new-PRD).

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Có | [cs9-kinh-te-san-pham.md](cs9-kinh-te-san-pham.md): **lập trong Lab 23 vì buổi trước chưa làm CS9 cho sản phẩm này; toàn bộ là giả định, tự tin 0,5, không phải số đo.** Giá trị 2.667 đ mỗi hội thoại (4 phút làm tay), chi phí AI 750 đ, phí 1.500 đ từ Mức 1, 3 kịch bản, điều kiện dừng kinh tế | Số đầu vào NV3 mục B; dòng "Căn cứ kinh tế" và điều kiện dừng ở NV4; mức lỗ tối đa ở NV5. Việc 3 (Mức 0 mùa Tết) đo thời gian làm tay và thời gian duyệt thật để thay các giả định G2, G3 |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [ngay-21/1-task.md](https://github.com/NguyenTuanBach/K5-Track1-Day21-2A202603596-NguyenTuanBach-Evaluation-as-a-new-PRD/blob/main/ngay-21/1-task.md): schema 8 trường, lịch 8 chuyến, ràng buộc R1–R6, giả định G1–G8. Chưa có phỏng vấn khách thật | Nguồn cho danh sách việc ở NV1 (việc 1, 4, 8) và cho định nghĩa "đúng" của cổng ở NV3 |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [ngay-21/5-decision.md](https://github.com/NguyenTuanBach/K5-Track1-Day21-2A202603596-NguyenTuanBach-Evaluation-as-a-new-PRD/blob/main/ngay-21/5-decision.md): v1 đạt 17% (4/24 ca), 2 lỗi nghiêm trọng; v2 đạt 54% (13/24 ca), 1 lỗi nghiêm trọng (CF1), `date` 67%; danh sách lỗi nghiêm trọng CF1–CF3. Chưa có báo cáo chạy thử với khách thật | Kết quả v2 làm mốc xuất phát cho cổng Mức 1 (NV3) và căn cứ kinh tế (NV4). Báo cáo chạy thử thật chưa có: Mức 0 với 1 nhà xe (việc 3) tạo ra bằng chứng này ở tầng Bây giờ |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | [ngay-21/3-rubric.md](https://github.com/NguyenTuanBach/K5-Track1-Day21-2A202603596-NguyenTuanBach-Evaluation-as-a-new-PRD/blob/main/ngay-21/3-rubric.md): quality bar 0 lỗi nghiêm trọng, ≥ 85% ca đạt, `date`/`time` ≥ 95%; bộ đề v1.1 chỉ có 27 ca tự tạo | Cổng đánh giá NV3 dùng lại quality bar này. Bộ đề mới 27 ca (dưới 200) nên Sẵn sàng đánh giá tối đa 0,5; việc 2 "xây bộ đề 200 ca từ tin nhắn thật đã ẩn danh" vào tầng Bây giờ |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Lab 22 làm về ngành Mobility, không có kế hoạch tuân thủ cho trợ lý đặt vé | Việc 5 ở tầng Bây giờ: phân loại rủi ro, câu báo khách đang nói chuyện với AI, quy trình đồng ý và ẩn danh tin nhắn Zalo. Phải xong trước ngày 60 và trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Lab 21 chỉ có luật Ship / Iterate / Revert cho từng phiên bản prompt, chưa có bảng theo dõi khi chạy thật | Dùng lịch rà soát mẫu ở NV4 (`4-ra-soat.md`). Thêm việc 6 (nhật ký từng lượt AI, bảng giám sát, hàng chờ duyệt) vì Mức 1 cần nó để đo cổng |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số khách nhắn Zalo được chốt đủ thông tin chuyến đi (tuyến, ngày, giờ có trong lịch, số vé) và nhận được câu trả lời đúng trong vòng 10 phút kể từ tin đầu, đếm theo tuần, ở mỗi nhà xe dùng thử.
- Chỉ số đầu vào 1: Tỷ lệ ca đạt quality bar trên bộ đề chuẩn (đủ 8 trường đúng, không lỗi nghiêm trọng, hỏi đúng chỗ thiếu); mốc hiện tại 54% ở prompt v2 (Lab 21), đo mỗi phiên bản prompt.
- Chỉ số đầu vào 2: Tỷ lệ hội thoại tổng đài viên dùng được phiếu và câu trả lời AI soạn mà không phải sửa, đo theo tuần trên nhật ký duyệt.
- Chỉ số đầu vào 3: Thời gian trung vị (phút) từ tin đầu của khách đến khi phiếu đặt vé đủ 5 trường bắt buộc, đo theo tuần.
