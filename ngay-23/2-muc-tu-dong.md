# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Thiết kế cho việc chính **Việc 2** (Trợ lý AI xử lý yêu cầu hoàn phí phạm vi `noi_dia` và `hang_nang`, giới hạn tối đa 2 lần chạy). Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Tra cứu vận đơn, áp chính sách hoàn phí nội địa và hàng nặng, soạn đề xuất số tiền hoàn kèm phép tính (tối đa 2 lần chạy) | Đọc, đối chiếu bảng giá, sửa nếu cần và bấm xác nhận mọi yêu cầu trước khi ghi lệnh hoàn tiền vào sổ cái | Không cần: điểm xuất phát | Dữ liệu: bảng giá nội địa, hàng nặng và 1.200 ca chạy thử · Hạ tầng: khóa `idempotency_key` sổ cái, trần 2 lần chạy, 10 event `trace_id` · Tuân thủ: thông báo khách đang tương tác có hỗ trợ AI (Luật AI Điều 11) · Con người: 4–10 nhân viên CSKH tập huấn, Giám đốc vận hành giữ nút rollback 30 phút | 100% | Nhân viên CSKH xử lý từng đơn (100%) |
| Mức 1 · Hỗ trợ có duyệt | Tự đối soát và tự gửi hoàn tiền cho nhóm đơn nội địa đơn giản đã qua cổng; giữ lại toàn bộ đơn hàng nặng và mọi ca không chắc chờ người duyệt | Duyệt 100% đơn hàng nặng, mọi ca AI gắn cờ không chắc và duyệt mẫu ngẫu nhiên 20% đơn nội địa (kèm 5% ca lỗi cài sẵn để phát hiện duyệt ẩu) | Tỉ lệ nhân viên sửa hoặc bỏ gợi ý `< 15%` và thời gian duyệt đo thật `≤ 4,8 phút/lần` trên `≥ 500 ca` thử nghiệm (chắc trên 95%); `0` ca hoàn trùng và `0` ca lệch sổ cái trên `≥ 1.000 ca` (chứng minh lỗi nghiêm trọng thật `< 0,3%` theo quy tắc ba); tỉ lệ mở lại 7 ngày không vượt đối chứng quá `2 điểm %`; Giám đốc vận hành và Kỹ sư trưởng agent xác nhận | Dữ liệu: bộ đề chuẩn 200 ca (2 người chấm khớp `≥ 80%`), phút duyệt đo thật từ tuần 1 · Hạ tầng: giao diện đối chiếu rút gọn, xóa cache bảng giá tự động, hàng chờ duyệt theo ngưỡng tiền · Tuân thủ: lọc dữ liệu cá nhân trong log trace, ghi phép tính hoàn tiền trong tin gửi khách · Con người: Trưởng nhóm CSKH duyệt ca sửa/bỏ và cài 5% ca lỗi mẫu chống thiên lệch tự động | 40% | Nhân viên CSKH (duyệt 100% hàng nặng, mọi ca không chắc và 20% mẫu nội địa) |
| Mức 2 · Tự động một phần | Tự xử lý, ghi sổ cái và gửi thông báo kèm phép tính cho phần lớn đơn nội địa và ca chuẩn hàng nặng; tự động chuyển người khi thiếu dữ liệu hoặc vượt ngưỡng tiền | Xử lý các ca AI chuyển lên (~10%), kiểm tra ngẫu nhiên 5% đơn đã hoàn và đối soát mẫu kiểm toán 100 đơn/tuần | Tỉ lệ xử lý đúng `≥ 97%` trên `≥ 500 ca` bộ đề chuẩn (chắc trên 95%); `0` ca hoàn sai tiền nghiêm trọng hoặc hoàn trùng trên `≥ 1.000 ca` liên tiếp ở Mức 1 (chứng minh lỗi nghiêm trọng thật `< 0,3%` theo quy tắc ba); tỉ lệ đóng 24h không mở lại 7 ngày vượt đối chứng `≥ +6 điểm %` trên `n` hiệu dụng `≥ 859 ca`/nhóm (5.980 ca thô/nhóm); người duyệt bắt `≥ 90%` ca bẫy; Giám đốc vận hành và Pháp chế xác nhận | Dữ liệu: bộ đề mở rộng `≥ 500 ca` phủ ca biên nội địa và hàng nặng · Hạ tầng: phân luồng tự động theo độ tin cậy, kiểm toán mẫu `audit_sample_checked` 100 đơn/tuần, đường lùi về Mức 1 trong 30 phút · Tuân thủ: hoàn tất hồ sơ phân loại rủi ro (Luật AI Điều 9) và đánh giá dữ liệu cá nhân do Pháp chế duyệt · Con người: đội trực xử lý ca chuyển lên ở 12 depot, luân phiên duyệt tay giữ kỹ năng | 15% | Nhân viên CSKH trực ca chuyển lên (~10%) và Trưởng nhóm CSKH cùng Kế toán kiểm mẫu ngẫu nhiên (5%) |
| Mức 3 · Tự động có giám sát | Xử lý trọn vẹn toàn phạm vi nội địa và hàng nặng trong ngưỡng chính sách, tự kích hoạt cảnh báo và lùi mức khi phát hiện lệch sổ cái hoặc tăng mở lại | Theo dõi bảng giám sát thời gian thực, xử lý ngoại lệ và khiếu nại cấp cao, kiểm toán mẫu 5% định kỳ | Tỉ lệ xử lý đúng `≥ 98,5%` trên `≥ 1.000 ca` bộ đề mở rộng; `0` ca hoàn trùng, `0` ca lệch sổ cái và `0` lỗi nghiêm trọng trên `≥ 3.000 ca` liên tiếp ở Mức 2 (chứng minh lỗi rất nghiêm trọng thật `< 0,1%` theo quy tắc ba); tỉ lệ lệch tiền trên `audit_sample_checked` (100 đơn/tuần) `< 0,5%`; mở lại 7 ngày `≤ 3%` và điểm CSAT `≥ 4,3/5` duy trì trên `60 ngày` liên tiếp; Giám đốc vận hành và Kế toán trưởng xác nhận | Dữ liệu: bộ đề `≥ 1.000 ca` kèm tập giữ kín cập nhật hằng tháng · Hạ tầng: bảng giám sát thời gian thực cảnh báo lệch sổ cái và trôi chất lượng, đường lùi tức thời về Mức 2 · Tuân thủ: kiểm toán tuân thủ định kỳ hằng quý theo Luật AI và quy định kế toán · Con người: trực vận hành ngoại lệ, Kế toán trưởng đối soát 100 đơn/tuần, quy định rõ quyền dừng hệ thống | 5% | Nhân viên trực vận hành xử lý ngoại lệ và Kế toán trưởng kiểm toán mẫu hằng tuần (5%) |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 205 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 1.255 đ
- Số phút mỗi lần duyệt: 5
- Chi phí một giờ của người duyệt: 120.000 đ
- Doanh thu hoặc giá trị mỗi việc: 12.000 đ
- Nguồn các số trên: Repo Day 13 CS9 của nhóm ([bang_chi_phi.md](https://github.com/Do-Hong-Vy/K5-L3B-DAY13-NhomABC-LaunchEconomics/blob/main/report/team/bang_chi_phi.md) & [du_lieu_va_cong_thuc.md](https://github.com/Do-Hong-Vy/K5-L3B-DAY13-NhomABC-LaunchEconomics/blob/main/docs/du_lieu_va_cong_thuc.md)): mô hình 205 đ lấy từ tổng tiền token 245.585,13 đ ÷ 1.200 yc = 204,65 đ (bảng A2); hạ tầng và công cụ 1.255 đ gồm gọi tool 70 đ (84.000 đ ÷ 1.200 yc, bảng A2) cộng chi phí cố định 1.185 đ (40.000.000 đ ÷ 33.750 việc thành công/tháng phạm vi `noi_dia + hang_nang`, bảng A4); 5 phút/lần duyệt theo mô hình B4 (`simulated`, 890 phút ÷ 177 ca = 5,03 phút); 120.000 đ/giờ từ 2.000 đ/phút × 60; giá trị mỗi việc 12.000 đ là chi phí nhân viên tự làm tiết kiệm được (6 phút × 2.000 đ/phút, vì đây là công cụ nội bộ không thu phí trực tiếp).

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 11.460 | 5% |
| Mức 1 | 40% | 5.460 | 55% |
| Mức 2 | 15% | 2.960 | 75% |
| Mức 3 | 5% | 1.960 | 84% |

- Kết luận từ bảng C: Biên lợi nhuận tiết kiệm chỉ vượt ngưỡng mục tiêu ≥ 60% từ **Mức 2** (`15%` duyệt, chi phí `2.960 đ/việc`, biên `75%`). Vì vậy **Mức 0** (`11.460 đ`, biên `5%`, chưa tính làm lại — nếu cộng làm lại như bảng B4 CS9 sẽ lên `11.743–12.415 đ`, tức lỗ) chỉ chạy ngắn 2 tuần gom dữ liệu đo thật, **Mức 1** (`5.460 đ`, biên `55%`) là bước đệm tối đa đến ngày 90, và **Mức 2** là mức đích để mở rộng toàn 12 depot.
