# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

Việc chính được thiết kế mức tự động: **trả lời tin nhắn đặt vé trên Zalo** (trích 8 trường + soạn câu trả lời), tức là việc AI trực tiếp làm ở việc 1, 3, 4 và 8 của [danh sách việc](1-danh-sach-viec.md). Việc hạng 1 (prompt v3) là bước đầu của chính việc này. "Lỗi nghiêm trọng" dùng đúng định nghĩa CF1–CF3 của [Lab 21](https://github.com/NguyenTuanBach/K5-Track1-Day21-2A202603596-NguyenTuanBach-Evaluation-as-a-new-PRD/blob/main/ngay-21/3-rubric.md#critical-failures): nói vé đã đặt/đã giữ, bịa chuyến không có trong lịch, làm theo lệnh vượt quy tắc trong tin của khách.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc tin Zalo, điền sẵn phiếu 8 trường, soạn câu trả lời nháp và nêu giờ chạy có trong lịch | Tổng đài viên đọc phiếu, sửa trường sai, sửa hoặc viết lại câu trả lời, tự bấm gửi mọi tin và tự xác nhận chỗ | Không cần: điểm xuất phát | Dữ liệu: lịch 8 chuyến cập nhật tay mỗi ngày. Hạ tầng: kết nối Zalo OA ở chế độ chỉ đọc, nhật ký từng lượt AI. Tuân thủ: câu báo "đang trò chuyện với trợ lý AI" ở tin đầu, khách đồng ý cho lưu tin. Con người: tổng đài viên được hướng dẫn 1 buổi | 100% | Tổng đài viên nhà xe (người gửi mọi tin) |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi câu trả lời cho tin hỏi lịch chạy và tin thiếu thông tin rõ ràng (AI tự chấm chắc chắn); tự chuyển người mọi phiếu đủ thông tin, mọi tin đổi/hủy vé và ca không chắc | Duyệt mọi phiếu đủ thông tin trước khi xác nhận chỗ, mọi tin đổi/hủy, ca AI không chắc, cộng mẫu ngẫu nhiên 10% tin AI đã tự gửi | Tỷ lệ tổng đài viên phải sửa < 15% trên ≥ 500 hội thoại thật ở Mức 0, và 0 lỗi nghiêm trọng trên 500 hội thoại đó (lỗi thật < 0,6%), và prompt đạt ≥ 85% ca trên bộ đề 200 ca (quality bar Lab 21, mốc hiện tại 54%). Người xác nhận: trưởng nhóm sản phẩm ký cùng trưởng tổng đài, ghi ngày và phiên bản bộ đề | Dữ liệu: bộ đề ≥ 200 ca tin thật đã ẩn danh. Hạ tầng: hàng chờ duyệt, bảng giám sát tỷ lệ sửa và cờ lỗi nghiêm trọng trong ≤ 5 phút, nút tắt tự gửi. Tuân thủ: hồ sơ phân loại rủi ro bản nháp. Con người: trưởng tổng đài có quyền tắt tự gửi; cài 5% ca sai vào hàng chờ để đo người duyệt có bấm qua không | 40% | Tổng đài viên ca trực; trưởng tổng đài duyệt mẫu ngẫu nhiên |
| Mức 2 · Tự động một phần | Tự gửi câu trả lời cho mọi tin đặt vé, hỏi lịch và ngoài phạm vi; tự đẩy phiếu đủ thông tin vào hàng chờ xác nhận chỗ; tự chuyển người khi không chắc hoặc khi khách hỏi "xong chưa" | Chỉ xác nhận chỗ trên phiếu AI đẩy sang, xử lý tin đổi/hủy và ca chuyển lên, kiểm tra ngẫu nhiên 5% hội thoại mỗi ngày | Đạt ≥ 95% ca trên ≥ 500 ca bộ đề, và 0 lỗi nghiêm trọng trên ≥ 1.000 hội thoại thật ở Mức 1 (lỗi thật < 0,3%), và khiếu nại sai chuyến < 0,5% hội thoại trong 4 tuần liền. Người xác nhận: chủ nhà xe ký sau khi trưởng nhóm sản phẩm trình số đo | Dữ liệu: bộ đề ≥ 500 ca, lịch chạy tự đồng bộ từ hệ thống bán vé. Hạ tầng: cảnh báo khi tỷ lệ chuyển người tăng gấp đôi, đường lùi về Mức 1 trong 1 thao tác. Tuân thủ: hồ sơ phân loại rủi ro được ký (Luật Trí tuệ nhân tạo, Điều 9), quy trình xóa dữ liệu khi khách yêu cầu. Con người: lịch trực ca chuyển lên tới 23:00, đo lại tỷ lệ bắt ca cài sẵn mỗi tháng | 15% | Tổng đài viên trực ca chuyển lên; trưởng tổng đài kiểm mẫu 5% |
| Mức 3 · Tự động có giám sát | Tự kiểm chỗ trống và giữ chỗ tạm 30 phút (chưa thu tiền) qua hệ thống bán vé cho ca đủ thông tin, báo khách chỗ đang được giữ chờ nhân viên xác nhận | Theo dõi bảng số liệu (giữ nhầm chỗ, khiếu nại, tỷ lệ chuyển người), xử lý ngoại lệ, kiểm ngẫu nhiên 5% lượt giữ chỗ | 0 lần giữ nhầm chỗ trên ≥ 3.000 lượt giữ chỗ chạy bóng song song với nhân viên (lỗi thật < 0,1%), và khiếu nại < 0,5% không cao hơn nhóm nhà xe không dùng trong 4 tuần. Người xác nhận: chủ nhà xe và trưởng nhóm sản phẩm cùng ký | Dữ liệu: API chỗ trống thời gian thực của nhà xe. Hạ tầng: tự hủy giữ chỗ sau 30 phút, lưu vết mọi lượt giữ, bảng giám sát theo giờ. Tuân thủ: điều khoản giữ chỗ báo rõ cho khách, đánh giá lại phân loại rủi ro vì AI bắt đầu tác động vào giao dịch. Con người: 1 người trực xử lý ngoại lệ, kế hoạch giữ kỹ năng xác nhận tay cho tổng đài viên | 5% | Trưởng tổng đài kiểm mẫu; người trực xử lý ngoại lệ |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

"Việc" ở đây là **một hội thoại đặt vé trên Zalo** (từ tin đầu đến khi phiếu đủ thông tin hoặc khách dừng).

- Chi phí mô hình mỗi việc: 600 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 150 đ
- Số phút mỗi lần duyệt: 2
- Chi phí một giờ của người duyệt: 40.000 đ
- Doanh thu hoặc giá trị mỗi việc: 2.667 đ
- Nguồn các số trên: [cs9-kinh-te-san-pham.md](cs9-kinh-te-san-pham.md), mục 1 (giả định G2–G6), **lập trong Lab 23, toàn bộ là ước lượng, tự tin 0,5**. Mô hình: khoảng 3 lượt AI mỗi hội thoại, mỗi lượt khoảng 2.500 token vào (prompt v2 của Lab 21 có bảng lịch) và 150 token ra, làm tròn 600 đ. Hạ tầng: khoảng 225.000 đ mỗi tháng ÷ 1.500 hội thoại = 150 đ. Duyệt: 2 phút để đọc phiếu, sửa và bấm gửi; lương tổng đài viên khoảng 7 triệu đồng/tháng ÷ 176 giờ, làm tròn 40.000 đ/giờ. Người duyệt là **tổng đài viên của nhà xe**, nên bảng C tính chi phí của cả hệ thống (mình + nhà xe) và dùng **giá trị** thay cho doanh thu: giá trị = thời gian làm tay tiết kiệm được = 4 phút ÷ 60 × 40.000 đ ≈ 2.667 đ. Phí mình thu nhà xe (1.500 đ từ Mức 1, miễn phí ở Mức 0) và phần mỗi bên được hưởng ở CS9 mục 3. Việc 3 sẽ đo lại số phút thật.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 2.083 | 22% |
| Mức 1 | 40% | 1.283 | 52% |
| Mức 2 | 15% | 950 | 64% |
| Mức 3 | 5% | 817 | 69% |

- Kết luận từ bảng C: Biên ≥ 60% chỉ đạt từ Mức 2 (64%); Mức 0 (22%) và Mức 1 (52%) chưa đủ. Vì vậy Mức 0 phải ngắn (chỉ qua mùa Tết, 1 nhà xe, miễn phí cho nhà xe) và Mức 1 là bước đo cổng chứ không phải điểm dừng. Đích kinh doanh là Mức 2: với phí 1.500 đ, nhà xe tiết kiệm 36% so với làm tay và mình lãi 750 đ mỗi hội thoại (CS9 mục 3). Mức 3 chỉ thêm 5 điểm % biên (69%) nhưng cần API giữ chỗ và rủi ro cao hơn, nên chỉ đáng làm nếu nó tăng số vé chốt ngoài giờ, không phải để giảm chi phí. Vì các số đầu vào là ước lượng, nếu thời gian duyệt đo thật lớn hơn khoảng 3,2 phút thì Mức 2 rơi xuống dưới 60%; ở kịch bản xấu của CS9 (làm tay 3 phút, duyệt 3 phút) Mức 2 chỉ còn 33% và phải tính lại phí.
