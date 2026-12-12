# Rà soát theo rubric — Moon

**Nguyễn Thị Khánh Linh — 2A202603845 · 13/12/2026 (UTC+7).**

Đối chiếu [rubric](../RUBRIC.md) với [dashboard](dashboard-v2.md), [memo](decision-memo.md) và [TEAM](../TEAM.md). Đây là rà soát hồ sơ, không phải điểm tự chấm hoặc xác nhận kiểm toán dữ liệu.

| Tiêu chí | Phần đáp ứng / bằng chứng | Giới hạn hoặc việc bổ sung |
|---|---|---|
| P1 — Phạm vi | Dashboard 1–2: một công cụ, một nhóm người dùng, ba W có đầu vào/đầu ra. | Đã có 5 người tham gia thử nghiệm; tên học phần chưa cung cấp. |
| P2 — Triệu chứng | Dashboard 1–2: thời gian trước/sau, đơn vị một yêu cầu học tập. | Chưa có thời gian theo bước để xác nhận điểm nghẽn. |
| C1 — Năm vùng | Dashboard 3 quét đủ năm vùng, phân biệt số đã nhận với dữ liệu thiếu. | Bổ sung quyền nguồn, mô tả QA/hành vi từ hồ sơ thật. |
| C2 — Nguyên nhân | Dashboard 4–5: KQ1/KQ2, A1/A2 và E1–E3 để kiểm cơ chế. | A1/A2 vẫn là giả thuyết; số tổng hợp chưa chứng minh nguyên nhân gốc. |
| C3 — Framework | Chuỗi kiểm soát tin cậy và Mollick làm thay đổi bước gắn nguồn/duyệt. | Không chấm ADKAR khi chưa có dữ liệu. |
| T1 — Workflow | Dashboard 2, 5–6: AS-IS/TO-BE, người–AI, owner. | Chi tiết bước thiết kế cần đối chiếu thao tác đã diễn ra. |
| T2 — Kiểm soát | Dashboard 7: trước/trong/sau, người nhận, hạn và đường lui. | Cần xác nhận QA và kênh nhận thực tế. |
| T3 — 30/60/90 | Dashboard 9: việc, owner, điều kiện qua và nếu không qua. | Đây là lịch tiếp theo; không gán làm kỳ đo đã hoàn thành. |
| D1 — Hai cấp | M1 sản phẩm; M2–M5 workflow; A1/A2 có liên kết chỉ số. | Không dùng lượt mở công cụ làm bằng chứng hiệu quả. |
| D2 — Đo lại | Dashboard 8: công thức, số được gửi, baseline/thiếu baseline, target, owner, nguồn và hành động. | Đã có 2 tuần, 5 người, 100 bản nháp; M1=90/100, M3=8/100, M4=98/100. Còn thiếu ngày cụ thể, phân bổ W, loại thống kê/hậu kiểm và dữ liệu gốc. |
| D3 — Quyết định | Dashboard 10: Tiếp tục/Sửa/Dừng, ưu tiên rủi ro/chất lượng. | Tiếp tục phạm vi hiện tại có điều kiện; chưa xác nhận cổng mở rộng. |
| M1 — Memo | Memo dẫn số thực tế, giả thuyết, can thiệp và ngưỡng khớp dashboard. | Không coi phép gộp ba W là trung bình toàn bộ ca. |
| M2 — Tiếp theo | Memo có owner, D30/D60/D90 và cách kiểm. | Cần hoàn thiện hồ sơ thực nghiệm theo danh mục. |

## Kiểm tra trước push

- Đã cập nhật họ tên/MSSV, bảng đo thực tế và xác nhận tiêu đề ghi nhầm.
- Đã rà phép tính M2: W1 43,3%, W2 44,4%, W3 41,7%; gộp thời gian ba W bằng trọng số 43,0%. Giữ 42% theo nguồn gửi với ghi chú thiếu cách gộp.
- Đã phân biệt ngưỡng người thực hiện cung cấp với số đo, giả thuyết với nguyên nhân đã chứng minh.
- Hồ sơ chính có đủ TEAM, dashboard, memo và liên kết README; đề bài gốc giữ nguyên.
- Đã bổ sung đợt thử nghiệm 2 tuần, 5 người, 100 bản nháp, 90 bản đạt; 8/100 làm lại; 98/100 tuân thủ; 0 sự cố nghiêm trọng.
- Còn thiếu ngày cụ thể, số ca từng W, cửa sổ hậu kiểm, dữ liệu gốc hoặc xác nhận phản biện độc lập; không tự điền thay.
- Push main là lưu bài lên repo; chưa xác nhận nộp link trên LMS.

## Nhật ký cập nhật

- **13/12/2026 (UTC+7):** Bổ sung dữ liệu thực tế mới do người thực hiện cung cấp vào dashboard, memo, TEAM, README gốc, chỉ mục report và bảng rà soát này. Giữ nguyên các giá trị tỷ lệ, ngưỡng và thời gian W đã báo cáo; không thay đổi ngày/giờ commit trước đó hoặc khẳng định bản sửa được nộp trước hạn. Chưa xác nhận nộp LMS.
