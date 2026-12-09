# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Tiến độ ĐK1–ĐK2: `0` ca hoàn trùng/lệch sổ cái trên `refund_ledger_write`; `10/10` event ghi phút duyệt thật; bộ đề `200 ca` đạt đồng thuận `≥ 80%`; `100%` hội thoại có nhãn AI Điều 11; tỉ lệ sửa+bỏ `< 40%` và phút duyệt `≤ 4,8 phút/lần` ở bước `0.10–0.25` | Chốt đủ điều kiện mở bước `0.50` (20+20 nhân viên) lên Mức 1, hoặc giữ nguyên ở bước `0.25` sửa UX/bộ đề trước khi mở rộng | Giám đốc vận hành và Kỹ sư trưởng agent |
| Ngày 60 | Kết quả pilot 20+20 nhân viên: phút duyệt đo thật `≤ 4,8 phút/lần`; tỉ lệ duyệt `≤ 40%`; sửa+bỏ `< 15%`; CPS biến đổi `≤ 8.000 đ`; `0` ca lệch sổ cái trên `≥ 1.000 ca`; mở lại 7 ngày `≤ 6%` và không vượt đối chứng `≥ 2 điểm %`; lệch tiền kiểm toán `100 đơn/tuần` `< 1%` | Nghiệm thu cổng Mức 1, chuẩn bị hồ sơ Pháp chế Điều 9 cho ngày 90, hoặc kích hoạt rollback `30 phút` / thu hẹp về chỉ `noi_dia` nếu vượt ngưỡng dừng | Giám đốc vận hành và Trưởng nhóm CSKH |
| Ngày 90 | Kết quả đóng 24h không mở lại 7 ngày (`≥ +6 điểm %` so với đối chứng, `n` hiệu dụng `≥ 859/nhóm`), đúng `≥ 97%` trên `≥ 500 ca`, bắt `≥ 90%` ca bẫy, biên dự kiến Mức 2 `≥ 75%` (`≤ 2.960 đ/việc`), Pháp chế duyệt Điều 9 và `0` vi phạm dữ liệu cá nhân | Đi tiếp (mở Mức 2 cho `noi_dia ≤ 200.000 đ` toàn 12 depot) / Sửa (giữ Mức 1 thêm 30 ngày) / Đổi hướng (chỉ chạy `noi_dia`) / Dừng dự án | Hội đồng vận hành (Giám đốc vận hành, PM trợ lý hoàn phí, Pháp chế) |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | 5 bước (slide trang 69): (1) chạy lại bộ đề 200–500 ca & tập giữ kín; (2) tính lại chi phí mỗi việc và biên ở Bảng C; (3) rà rủi ro bị nuốt mới; (4) chấm lại ưu tiên & cập nhật lộ trình; (5) báo CSKH nếu hành vi đổi, theo dõi mở lại 7 ngày (`≤ 4%`) và sửa+bỏ (`< 15%`) trong 2 tuần | Chuyển sang mô hình mới nếu F1/độ chính xác `≥ 97%` và biên giữ `≥ 60%`, hoặc giữ mô hình dự phòng trong chuỗi fallback | Kỹ sư trưởng agent (chạy eval) và PM trợ lý hoàn phí (tính lại biên & chốt) |
| Giá mô hình thay đổi | Thay đổi chi phí token (hiện `205 đ/việc`, ~7% tổng chi phí Mức 2) làm thay đổi biên ở Bảng C: biên Mức 1 (hiện 55%) hoặc Mức 2 (hiện 75%) có tụt xuống `< 60%` không | Nếu giá tăng khiến biên `< 60%`: đổi sang model rẻ hơn hoặc đẩy nhanh điều kiện lên Mức 2/3; nếu giá giảm ≥ 30%: mở rộng tầng tự động sớm hơn | PM trợ lý hoàn phí và Kế toán trưởng |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | So sánh tỉ lệ bị nuốt của 8 việc trong `1-danh-sach-viec.md`: tính năng mới của CRM/hãng model có đạt đúng `≥ 97%` trên quy trình bảng giá nội địa và khóa sổ cái của LogiX-VN với chi phí `< 2.960 đ/việc` không | Chuyển các việc chung (như Việc 6 tóm tắt hội thoại) sang Mua; giữ Tự làm cho quy trình gắn sổ cái và bảng giá riêng; bỏ nếu đối thủ đáp ứng rẻ hơn ≥ 30% | PM trợ lý hoàn phí |
| Quy định mới hoặc hạn tuân thủ | Hiệu lực Luật Trí tuệ nhân tạo (Điều 9, Điều 11) hoặc quy định bảo vệ dữ liệu cá nhân/kế toán: % hội thoại gắn nhãn AI (`100%`), % ca không lộ PII trong log LLM (`100%`), thời hạn nộp hồ sơ phân loại rủi ro | Thêm bước kiểm soát bắt buộc vào Điều kiện cần, đặt hạn tuân thủ làm mốc cứng ưu tiên trên bảng lộ trình, hoặc tạm lùi về Mức 0 nếu chưa đạt | Pháp chế và Giám đốc vận hành |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Nhân viên CSKH không rút ngắn được giờ duyệt (vẫn mất `> 4,8 phút/lần`) và vẫn giữ tỉ lệ duyệt `> 50%` (hoặc bấm duyệt ẩu vì thiên lệch tự động), khiến chi phí thực tế vọt lên `11.743–12.415 đ/việc` (`≥` chi phí tự làm `12.000 đ`) và phát sinh lỗi hoàn tiền ngầm | Điều kiện dừng | Dòng 8 tầng Bây giờ (`3-lo-trinh-ba-tang.md`): dừng mở rộng nếu vào ngày 60 phút duyệt đo thật `> 4,8 phút/lần` hoặc tỉ lệ duyệt `> 50%`; đồng thời cài 5% ca bẫy ở Bảng A Mức 1–2 (`2-muc-tu-dong.md`) |
| 2 | Lỗi kỹ thuật và dữ liệu ngầm ngay đầu triển khai: thiếu khóa `idempotency_key` gây hoàn trùng tiền, cache bảng giá cũ tính sai tiền hoàn (ca 17), hoặc chưa có bộ đề 200 ca có 2 người chấm độc lập khiến đội dự án đánh giá sai chất lượng thật | Việc tầng Bây giờ | Việc 1 và Việc 3 trong `1-danh-sach-viec.md` và dòng 1, dòng 6 tầng Bây giờ (`3-lo-trinh-ba-tang.md`): khóa sổ cái, 10 event `trace_id`, xóa cache bảng giá, kiểm toán 100 đơn/tuần và chốt bộ đề 200 ca trước ngày 30 |
| 3 | Thay đổi đột ngột từ bên ngoài: nhà cung cấp ngừng mô hình đang dùng hoặc thay đổi đơn giá/chính sách Luật AI về dữ liệu giao dịch tài chính khiến quy trình tự động Mức 2 bị đình trệ hoặc mất biên lợi nhuận | Rủi ro theo dõi | Bảng A mục "Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng", "Giá mô hình thay đổi" và "Quy định mới hoặc hạn tuân thủ" trong `4-ra-soat.md` (kèm quy trình 5 bước kiểm tra lại bộ đề và tính lại biên) |
