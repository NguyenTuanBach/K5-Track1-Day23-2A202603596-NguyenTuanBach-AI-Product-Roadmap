# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

Mốc thời gian: **ngày 0 = thứ Hai 14/12/2026**, ngày bắt đầu thử với 1 nhà xe (Nhà xe Đồng Hành, tên giả). Ngày 30 = 13/01/2027, ngày 60 = 12/02/2027, ngày 90 = 14/03/2027. Tết Nguyên đán 2027 rơi vào 06/02/2027, nên ngày 30–60 là mùa cao điểm tin nhắn đặt vé.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Prompt v3 sửa 3 lỗi còn lại của v2 (bỏ trống ngày tương đối, câu kết nghe như "đã đặt xong", bỏ trích trường khi ngoài phạm vi), cho tổng đài viên và khách của nhà xe | Trợ lý qua quality bar của Lab 21 để được đưa cho tổng đài viên dùng thật | Ta tin rằng thêm luật "ngày tương đối luôn tính từ hôm nay", luật câu kết "nhân viên sẽ kiểm chỗ và xác nhận" và luật trích trường cho `ngoai_pham_vi` sẽ đưa tỷ lệ ca đạt từ 54% lên mức Ship mà không sinh lỗi nghiêm trọng mới | Tỷ lệ ca đạt ≥ 85%, 0 lỗi nghiêm trọng (CF1–CF3), `date` và `time` ≥ 95% trên 27 ca dataset v1.1, trước ngày 21 (04/01/2027) |
| 2 | Xây bộ đề chuẩn 200 ca từ tin nhắn Zalo thật đã ẩn danh của nhà xe thử, cho nhóm sản phẩm | Đo được chất lượng trên tin nhắn thật thay vì 27 ca tự tạo, đủ cỡ mẫu cho cổng Mức 1 | Ta tin rằng 200 ca lấy từ tin thật (giữ tỷ lệ 6 nhóm tình huống của Lab 21) có đáp án do 2 người chấm sẽ cho biết tỷ lệ đúng thật của trợ lý trước khi bớt người duyệt | Bộ đề ≥ 200 ca, 2 người chấm độc lập khớp ≥ 90% số ca, mỗi nhóm tình huống ≥ 25 ca, trước ngày 30 (13/01/2027) |
| 3 | Mức 0 · AI soạn phiếu 8 trường và câu trả lời nháp cho tổng đài viên của 1 nhà xe trong mùa Tết | Tổng đài viên xử lý mỗi hội thoại đặt vé nhanh hơn mà không tăng lỗi sai chuyến, đúng lúc lượng tin tăng mạnh | Ta tin rằng phiếu điền sẵn và câu hỏi lại đúng chỗ thiếu sẽ giảm thời gian tổng đài viên xử lý một hội thoại từ khoảng 4 phút (ước lượng) xuống còn dưới 2,5 phút | Thời gian xử lý trung vị ≤ 2,5 phút mỗi hội thoại và tổng đài viên phải sửa < 30% phiếu, đo trên ≥ 500 hội thoại, trước ngày 45 (28/01/2027) |
| 4 | Mức 1 · AI tự gửi câu trả lời cho tin hỏi lịch chạy và tin thiếu thông tin rõ ràng, cho khách nhắn Zalo ngoài giờ cao điểm | Khách nhận câu trả lời đầu tiên ngay, tổng đài viên chỉ còn duyệt phiếu đủ thông tin và ca AI không chắc | Ta tin rằng để AI tự trả lời các tin hỏi lịch và hỏi lại thông tin thiếu sẽ cho khách câu trả lời đầu trong vòng 1 phút và bớt gần một nửa số tin tổng đài viên phải đọc | AI tự gửi ≥ 40% tin, thời gian trả lời đầu trung vị ≤ 1 phút, 0 câu nêu sai lịch trên ≥ 500 hội thoại, trước ngày 90 (14/03/2027) |
| 5 | Phân loại rủi ro, câu báo "bạn đang trò chuyện với trợ lý AI" và quy trình đồng ý, ẩn danh dữ liệu tin nhắn, cho nhà xe và khách | Được phép dùng tin nhắn thật để xây bộ đề và được phép lên Mức 2 theo luật | Ta tin rằng làm hồ sơ phân loại rủi ro và câu báo AI ngay từ Mức 0 sẽ cho phép nhà xe dùng dữ liệu tin nhắn hợp lệ và không phải dừng thử vì thiếu tuân thủ | 100% hội thoại có câu báo AI ở tin đầu (kiểm trên nhật ký), 0 tin chưa ẩn danh trong bộ đề, hồ sơ phân loại rủi ro được chủ nhà xe ký trước ngày 60 (12/02/2027) |
| 6 | Nhật ký từng lượt AI, bảng giám sát và hàng chờ duyệt có cài sẵn ca sai, cho nhóm sản phẩm và trưởng tổng đài | Đo được cổng Mức 1 trên tin thật và phát hiện người duyệt "bấm qua" | Ta tin rằng ghi nhật ký mọi lượt AI và cài 5% ca đã biết là sai vào hàng chờ duyệt sẽ cho số đo cổng tin được và lộ ra thiên lệch tự động trước khi bớt người duyệt | 100% lượt AI có nhật ký, cảnh báo lỗi nghiêm trọng hiện trên bảng giám sát trong ≤ 5 phút, người duyệt bắt được ≥ 90% ca cài sẵn, trước ngày 45 (28/01/2027) |
| 7 | Báo cáo tóm tắt cuối ngày (số vé hỏi, tuyến hot, ca khiếu nại) cho chủ nhà xe | Chủ nhà xe nắm tình hình không cần đọc lại hội thoại | Ta tin rằng một bản tóm tắt tự động lúc 22:00 sẽ giúp chủ nhà xe ra quyết định tăng chuyến nhanh hơn | Chủ nhà xe mở báo cáo ≥ 5/7 ngày mỗi tuần và chấm hữu ích ≥ 4/5, đo trong 4 tuần, trước ngày 90 (14/03/2027) |
| 8 | Mức 3 · AI tự kiểm chỗ trống và giữ chỗ tạm 30 phút qua hệ thống bán vé, cho khách đặt vé ngoài giờ làm việc | Khách đặt được vé lúc nửa đêm mà không cần chờ tổng đài viên | Ta tin rằng cho AI giữ chỗ tạm (chưa thu tiền) với các ca đủ thông tin sẽ tăng số khách chốt vé ngoài giờ mà không tăng ca giữ nhầm chỗ | Số vé chốt ngoài giờ tăng ≥ 20% so với nhóm không dùng, 0 lần giữ nhầm chỗ trên ≥ 3.000 lượt giữ chỗ chạy thử, trước ngày 270 (10/09/2027) |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

Mốc thang đã chốt trước khi chấm: Độ phủ 5 = gần như mọi hội thoại đặt vé của nhà xe thử trong một quý; Công sức 1 = vài ngày một người, 3 = khoảng 1 người-tháng, 5 = nhiều người-tháng và cần tích hợp hệ thống của nhà xe.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 4 | 0,8 | 1 | 0,6 | 0,5 | 0,3 | 10,54 | 1 | Tự làm | Lỗi còn lại đã chỉ rõ ở Lab 21 (5 ca mất `date`, 1 ca CF1, 2 ca bỏ trích trường) nên công sức 1; tự tin 0,8 vì v2 đã tăng 37 điểm % nhờ đúng cách sửa này nhưng chưa thử v3. Lịch chạy và luật xác nhận là của riêng nhà xe nên rủi ro bị nuốt chỉ 0,3 |
| 2 | 5 | 3 | 0,8 | 2 | 0,4 | 0,5 | 0,1 | 4,13 | 3 | Tự làm | Không có bộ đề 200 ca thì không đo được cổng Mức 1 (cần ≥ 500 hội thoại và ≥ 200 ca). Dữ liệu chỉ 0,4 vì tin thật chưa xin quyền và chưa ẩn danh (phụ thuộc việc 5). Bộ đề từ tin nhắn riêng của nhà xe thì mô hình nền không làm thay được: rủi ro 0,1 |
| 3 | 5 | 4 | 0,5 | 2 | 0,5 | 0,5 | 0,3 | 3,19 | 5 | Tự làm | Hạn cứng: cao điểm Tết (ngày 30–60) là lúc tổng đài viên quá tải nhất, chậm thì mất mùa. Đẩy vào tầng Bây giờ dù hạng thấp hơn việc 6. Tự tin 0,5 vì con số 4 phút xử lý là ước lượng, chưa đo |
| 4 | 4 | 4 | 0,5 | 3 | 0,5 | 0,3 | 0,4 | 1,49 | 6 | Tự làm | Là việc tạo ra phần lớn biên (Mức 1 lên 52%, Mức 2 lên 64% ở bảng C) nên vẫn tự làm, nhưng chỉ bật sau khi qua cổng ở ngày 60. Đánh giá 0,3 vì chưa có bộ đề tin thật cho câu tự gửi; rủi ro 0,4 vì trả lời lịch chung thì nền tảng chat có thể làm sẵn, còn lịch riêng của nhà xe thì không |
| 5 | 5 | 2 | 1 | 1 | 0,7 | 0,6 | 0,1 | 7,84 | 2 | Tự làm | Hạn cứng do luật: báo người dùng đang tương tác với AI phải có từ Mức 0, phân loại rủi ro phải xong trước Mức 2. Tự tin 1 vì đây là yêu cầu bắt buộc, không phải phỏng đoán. Hồ sơ gắn với quy trình riêng của nhà xe nên rủi ro bị nuốt 0,1 |
| 6 | 5 | 3 | 0,8 | 2 | 0,6 | 0,4 | 0,2 | 4,05 | 4 | Tự làm | Không có nhật ký thì không đo được tỷ lệ sửa và lỗi nghiêm trọng trên tin thật, tức là không có cổng. Có thể dùng công cụ giám sát có sẵn cho phần hạ tầng nhưng hàng chờ duyệt và ca cài sẵn phải tự làm theo quy trình nhà xe: rủi ro 0,2 |
| 7 | 2 | 2 | 0,5 | 1 | 0,8 | 0,3 | 0,8 | 0,93 | 8 | Mua | Rủi ro bị nuốt 0,8: tóm tắt hội thoại là việc chung mà mô hình nền và các công cụ quản lý Zalo OA đã làm khá tốt. Mua hoặc bật tính năng có sẵn, không tốn công của nhóm |
| 8 | 4 | 5 | 0,5 | 5 | 0,2 | 0,1 | 0,2 | 1,04 | 7 | Chờ | Dữ liệu 0,2 vì nhà xe chưa có API giữ chỗ; đánh giá 0,1 vì chưa có định nghĩa và bộ đề cho "giữ đúng chỗ". Cần Mức 2 chạy ổn trước. Xem lại ngày 180 (12/06/2027) hoặc sớm hơn khi nhà xe có API giữ chỗ |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 1 có điểm cơ bản cao nhất (5 × 4 × 0,8 ÷ 1 = 16) vì công sức chỉ 1, lỗi cần sửa đã được Lab 21 chỉ đúng ca. Hai hệ số AI kéo điểm xuống không nhiều: sẵn sàng trung bình 0,55 (bộ đề 27 ca có đáp án) và rủi ro bị nuốt chỉ 0,3, vì lịch chạy và luật "nhân viên mới xác nhận vé" là của riêng nhà xe.
- Thứ hạng cuối khác thứ hạng điểm ở một chỗ: việc 3 (Mức 0 mùa Tết) được đưa vào tầng Bây giờ cùng lúc với việc 6, dù điểm thấp hơn, vì hạn cứng cao điểm Tết. Việc 6 vẫn phải xong trước ngày 45 vì cổng Mức 1 cần nhật ký của nó.
