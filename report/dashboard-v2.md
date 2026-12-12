# Dashboard Hành Động v2 — ChatGPT trong nhóm học tập

**Người phụ trách:** Nguyễn Thị Khánh Linh · **MSSV:** 2A202603845 · **Nhóm:** Moon.

**Cập nhật:** 13/12/2026 (UTC+7). **Quyết định: TIẾP TỤC trong phạm vi hiện tại**, duy trì kiểm nguồn và QA. Người thực hiện xác nhận bảng kết quả là số đo thực tế; tiêu đề “Kết quả giả định” ghi nhầm. Chưa xác nhận đủ điều kiện mở rộng.

## 1. Trạng thái dữ liệu và phạm vi

Người thực hiện đã cung cấp và xác nhận số đo thực tế: M1=90%, M2 tổng hợp=42%, M3=8%, M4=98%, M5=0; thời gian W1 30→17, W2 45→25, W3 60→35 phút. Ngày nhận kết quả là 12/12/2026, không phải ngày đo. Thông tin bổ sung ngày 13/12/2026: 5 người tham gia, thử nghiệm 2 tuần, 100 bản nháp, 90 bản đạt yêu cầu; công việc làm lại 8/100, trường hợp tuân thủ 98/100, 0 sự cố nghiêm trọng. Chưa cung cấp ngày bắt đầu/kết thúc, phân bổ số ca theo W, thống kê từng ca, tên học phần hoặc kết quả QA độc lập. Các bước workflow chi tiết là mô hình cần đối chiếu với thực tế; A1/A2 vẫn là giả thuyết. Các target dưới đây dùng theo bảng mới nhất của người thực hiện; chưa xác nhận đã được đặt trước khi đo.

| Thành phần | Phạm vi đề xuất |
|---|---|
| Một công cụ AI | ChatGPT, dùng để tạo bản nháp từ các đoạn tài liệu được người học cung cấp và được phép xử lý. Không giả định AI tự truy cập LMS, sách hoặc dữ liệu riêng. |
| Một nhóm người dùng chính | 5 người tham gia thử nghiệm trong nhóm sinh viên cùng học một học phần lý thuyết. Tên học phần chưa cung cấp; không công khai danh tính người tham gia. |
| Mục tiêu nghiệp vụ | Tạo ghi chú/câu hỏi đúng với tài liệu, giảm thời gian hoàn thành và làm lại, vẫn bảo đảm người học giải thích và kiểm chứng được nội dung. |
| Ba workflow | W1: tạo bản tóm tắt; W2: tạo bộ câu hỏi tự ôn; W3: xử lý một nội dung học tập chưa thống nhất. Đây là ba loại yêu cầu riêng, không phải ba bước của một việc. |
| Người nhận đầu ra | Người yêu cầu học tập và người kiểm tra; chỉ đưa vào kho học tập chung sau khi người có trách nhiệm duyệt. |
| Ngoài phạm vi | Thi đang diễn ra; bài đánh giá cấm AI; làm hộ bài nộp được chấm; dữ liệu cá nhân; tài liệu chưa được phép tải lên; tư vấn y tế/pháp lý; quyết định thay giảng viên. |
| Triển khai / sử dụng / adoption | Có quyền truy cập là triển khai; tạo bản nháp là sử dụng; làm theo luồng có kiểm chứng, bàn giao và cải thiện M1–M5 bền vững mới là dấu hiệu adoption. |

### Triệu chứng cần kiểm tra

**Giả thuyết triệu chứng:** Trong bước xác minh của W1/W2, sinh viên phải đọc lại toàn bộ tài liệu và sửa đáng kể bản nháp AI trước khi chấp nhận, nên thời gian hoàn thành chưa giảm. Dấu hiệu dự kiến kiểm tra là thời gian xác minh dài, nội dung thiếu căn cứ, bản nháp bị làm lại hoặc bị bỏ. Bảng thời gian xác nhận hiện trạng trước/sau được báo cáo, nhưng chưa có phân rã thời gian để xác nhận bước gây nghẽn. Không mô tả giả thuyết này là sự cố đã quan sát.

**Đơn vị quan sát:** Một yêu cầu học tập có đầu vào, tiêu chí và hạn xác định trước khi làm. Mỗi yêu cầu nhận một mã cục bộ; việc sửa nhiều lượt vẫn thuộc cùng ca. Không dùng mã để công khai truy lại người học.

- W1: một đoạn/chương được giới hạn trước, đầu ra một bản tóm tắt tối đa 500 từ kèm vị trí căn cứ.
- W2: một chủ đề có nguồn, đầu ra một bộ 5 câu hỏi kèm đáp án giải thích và vị trí căn cứ. Cả bộ là một ca.
- W3: một phát biểu/câu hỏi còn tranh luận, đầu ra một kết luận có căn cứ hoặc thông báo chưa đủ căn cứ và nơi chuyển tiếp.
- Loại trừ yêu cầu trùng trước khi nhận việc và yêu cầu ngoài phạm vi. Ghi số ca cùng lý do loại trừ. Không loại ca AI lỗi, thiếu căn cứ, quá hạn hoặc phải làm lại sau khi đã bắt đầu.
- Ca bị chặn do quyền dữ liệu được ghi ở bảng ngoại lệ. Không cố tải tài liệu lên AI để đủ mẫu. Trường hợp không thể xác minh được kết thúc bằng thông báo giới hạn và người nhận, không bằng một câu trả lời suy đoán.

## 2. Workflow và hiện trạng cần xác nhận

Các luồng chi tiết là mô hình thiết kế, chưa có nhật ký để xác nhận từng bước đã được dùng trong đợt đo. Thời gian trước/sau thực tế được người thực hiện cung cấp: W1 30→17, W2 45→25, W3 60→35 phút. Cần đối chiếu mô hình với cách làm thật và giữ cùng điểm bắt đầu/kết thúc trong kỳ đo tiếp.

| Mã | Bắt đầu, người nhận | Đầu vào được phép | AS-IS giả định | Đầu ra và kết thúc |
|---|---|---|---|---|
| W1 — Tóm tắt tài liệu | Sinh viên nhận một yêu cầu đọc với giới hạn trang và hạn; người làm nhận đầu tiên. | Đoạn tài liệu mở hoặc được cho phép, yêu cầu độ dài, mục tiêu học tập. | Đọc → hỏi ChatGPT bằng prompt tự chọn nếu muốn → đọc lại nguồn → sửa → lưu ghi chú. Chưa giả định có mẫu prompt hay QA thống nhất. | Bản tóm tắt được người kiểm tra duyệt và gửi người yêu cầu; hoặc thông báo không đủ điều kiện. |
| W2 — Tạo bộ câu hỏi ôn tập | Sinh viên yêu cầu bộ 5 câu hỏi cho một chủ đề. | Nguồn được phép, phạm vi kiến thức, mức độ câu hỏi và đáp án cần giải thích. | Chọn chủ đề → tự viết hoặc nhờ AI tạo câu hỏi → kiểm đáp án → sửa → chia sẻ. | Bộ 5 câu đạt checklist và được người kiểm tra duyệt; hoặc thông báo giới hạn. Không dùng làm đáp án cho bài thi/bài cấm AI. |
| W3 — Kiểm chứng nội dung chưa thống nhất | Người học báo một phát biểu mâu thuẫn/khó hiểu; người làm nhận ca. | Phát biểu cần kiểm, các đoạn nguồn và phiên bản tài liệu được phép. | Đọc lại → hỏi AI nếu muốn → trao đổi trong nhóm → tìm tài liệu/giảng viên nếu chưa rõ. | Phiếu kết luận có vị trí nguồn và lý do, hoặc phiếu chưa thể kết luận có tuyến hỏi người phụ trách học phần. |

## 3. Quét năm vùng

| Vùng | Tín hiệu đã có trong hồ sơ | Trạng thái | Điều chưa biết và cách kiểm |
|---|---|---|---|
| Sẵn sàng | Có người phụ trách và chủ đề đề xuất; chưa có học phần/nguồn được duyệt. | Chưa đủ dữ liệu | D1–D3: Linh xác nhận nhu cầu, quyền dùng tài liệu, người tham gia và người QA. Thiếu một điều kiện thì chưa pilot. |
| Workflow | Đã có thời gian trước/sau cho W1–W3; chi tiết thao tác cần đối chiếu. | Chưa đủ dữ liệu | D1–D3: theo dõi ít nhất một ca mỗi loại; ghi bước, thời gian kiểm và lý do làm lại sau khi có sự đồng ý. |
| Con người | 5 người tham gia; M4 tuân thủ 98/100=98% trong 2 tuần; chưa có khảo sát riêng về động lực/khả năng. | Chưa đủ dữ liệu | Hỏi người tham gia vì sao chọn/bỏ AI và cho thực hiện một ca; phân biệt thiếu kỹ năng với thiếu quyền hoặc không phù hợp. Không chấm ADKAR bằng suy đoán. |
| Tin cậy | M1=90%, M3=8%, M5=0 theo bảng thực tế; chưa có bản nháp/QA từng ca. | Chưa đủ dữ liệu | E2: QA bản nháp thô, đánh dấu lỗi không có nguồn/sai nguồn/diễn giải sai; kiểm đường chuyển cấp. |
| Đo lường | Đã có 5 người, 2 tuần, 100 bản nháp; M1=90/100, M3=8/100, M4=98/100; phân bổ theo W và ngày cụ thể chưa có. | Đã đo theo xác nhận; hồ sơ tái kiểm còn thiếu | E1: kiểm nhóm có sổ đo riêng hay không; chuẩn hóa M1–M5, thu baseline trước khi so sánh. |

Không kết luận người dùng thiếu động lực hoặc kỹ năng từ việc chưa có dữ liệu. Ưu tiên kiểm hai giả thuyết có thể thay đổi trực tiếp bước xác minh và bàn giao.

## 4. Bằng chứng đã nhận và kế hoạch bổ sung

**KQ3 — Bổ sung thực nghiệm ngày 13/12/2026:** 5 người tham gia trong 2 tuần; 100 bản nháp, 90 bản đạt yêu cầu; 8/100 công việc phải làm lại; 98/100 trường hợp tuân thủ; 0 sự cố nghiêm trọng. Nguồn: người thực hiện cung cấp trong phiên làm việc. Đây là một đợt thử nghiệm kéo dài 2 tuần, chưa phải bằng chứng về hai kỳ 14 ngày liên tiếp.

| Nội dung đợt thử nghiệm | Kết quả được cung cấp |
|---|---:|
| Người tham gia | 5 người |
| Thời gian thử nghiệm | 2 tuần |
| Tổng bản nháp | 100 |
| Bản nháp đạt yêu cầu | 90/100 = 90% |
| Công việc phải làm lại | 8/100 = 8% |
| Trường hợp tuân thủ | 98/100 = 98% |
| Sự cố nghiêm trọng | 0 |

100 bản nháp là mẫu số M1; hai mẫu số 100 công việc/trường hợp của M3/M4 được giữ theo báo cáo, chưa suy ra mỗi bản nháp tương ứng đúng một công việc. Số liệu được tạo bởi 5 người nên các bản nháp có thể phụ thuộc theo người; không xem 100 bản là 100 người tham gia độc lập. Không tự phân đều số ca cho ba workflow hoặc suy ra ngày bắt đầu/kết thúc từ thời lượng 2 tuần.

- **KQ1:** Bảng M1–M5 và mục tiêu do người thực hiện cung cấp, được xác nhận là số đo thực tế trong phiên làm việc 12/12/2026. Thời lượng/cỡ mẫu được bổ sung tại KQ3; không suy ra ngày đo từ ngày nhận.
- **KQ2:** Thời gian trước/sau W1 30→17, W2 45→25, W3 60→35 phút. Chưa xác nhận là trung bình, trung vị hay ca đại diện; chưa có trọng số số ca.
- **KT1:** Kiểm phép tính từ KQ2: tiết kiệm từng W là 43,3%, 44,4%, 41,7%. Phép gộp ba W với trọng số bằng nhau cho 43,0%, tính từ giá trị chưa làm tròn; đây không phải phép đo mới.
- **E1–E3 bên dưới:** Danh mục bằng chứng cần bổ sung từ hồ sơ sẵn có hoặc thu ở kỳ tiếp theo. Các mốc D là thiết kế tham chiếu, không được coi là lịch/cỡ mẫu của đợt đã đo.


| Mã | Bằng chứng cần bổ sung và phép thu | Thời gian, phạm vi, mẫu | Ai làm, kết quả cần lưu | Trạng thái / hạn chế |
|---|---|---|---|---|
| E1 | Quan sát workflow và ghi thời gian ở các bước nhận việc, tạo nháp, xác minh, sửa, bàn giao; ghi lý do bỏ AI/làm lại. | D4–D17; các ca liên tiếp đủ điều kiện, tối thiểu 30 ca gồm ít nhất 10 ca mỗi W. Quan sát khám phá D1–D3 trước khi chốt cách đo. | Linh điều phối; người làm ghi; QA đối chiếu. Chỉ đưa số tổng hợp và mô tả đã ẩn danh vào repo. | Chưa nhận bản tổng hợp chi tiết trong hồ sơ. Cỡ mẫu là mục tiêu tuyển; không chứng minh đại diện cho mọi sinh viên. |
| E2 | Đối chiếu bản nháp AI đầu tiên với nguồn; gắn lỗi với vị trí nguồn, sửa cần thiết và quyết định dùng/bỏ. | Cùng kỳ E1 và từng kỳ pilot; kiểm toàn bộ ca có AI trong mẫu. | QA đánh giá trước khi xem bản sửa; Linh tổng hợp tỷ lệ và loại lỗi. | Chưa nhận bản tổng hợp chi tiết trong hồ sơ. Nếu baseline không có ca dùng AI, M1 baseline là không áp dụng, không tự tạo log lịch sử. |
| E3 | Kiểm tra checklist nguồn, quyền, người nhận, hạn và dấu duyệt; hỏi ngắn lý do bỏ bước. | D4–D17 và các kỳ pilot; cùng mẫu E1. | Linh kiểm sổ bàn giao; QA xác nhận việc duyệt. | Chưa nhận bản tổng hợp chi tiết trong hồ sơ. Tự báo cáo có thể thiên lệch; cần đối chiếu dấu thời gian, không chỉ hỏi cảm nhận. |

**Kiểm A1:** Nếu E1 cho thấy phần xác minh/sửa tốn thời gian và E2 cho thấy lỗi thiếu căn cứ tập trung ở bản nháp không gắn nguồn, giả thuyết A1 được hỗ trợ. Nếu phần lớn thời gian đến từ tài liệu quá khó hoặc lỗi mạng, phải sửa chẩn đoán; không quy về prompt.

**Kiểm A2:** Nếu E3 ghi nhận ca không rõ người duyệt hoặc thiếu checklist và những ca đó có làm lại/lỗi sau chia sẻ, A2 được hỗ trợ. Nếu bàn giao đã rõ mà vẫn lỗi, kiểm năng lực thẩm định và chất lượng nguồn trước khi giữ A2.

Không dùng liên hệ quan sát để khẳng định quan hệ nhân quả. Nếu cả hai giả thuyết không được hỗ trợ, giữ quyết định Sửa, quay lại chẩn đoán và chưa thử gói can thiệp này. Khi đã có bằng chứng, ghi kết quả ẩn danh, số ca, kỳ đo và giới hạn ngay tại E1–E3.

## 5. Khối A — Chẩn đoán và can thiệp

| Mã, vùng, workflow | Triệu chứng và nguyên nhân giả thuyết | Căn cứ / mức chắc chắn | Framework và thay đổi cụ thể | Owner, hoàn thành, chỉ số |
|---|---|---|---|---|
| A1 — Workflow, tin cậy; W1/W2/W3 | Phải xác minh/sửa nhiều. Giả thuyết: bản nháp chưa bị ràng buộc bởi tập nguồn và vị trí căn cứ, khiến người học phải tìm lại nguồn cho từng ý. | M1=90%, M3=8% và thời gian giảm là tín hiệu hỗ trợ hiệu quả; cần E1 + E2 để kiểm cơ chế nguyên nhân. Giải thích cạnh tranh: độ khó nguồn, kỹ năng đọc, thời gian chờ. Chưa xác nhận là nguyên nhân gốc. | Chuỗi kiểm soát tin cậy chỉ ra cần kiểm trước–trong–sau. Đổi bước giao việc: gói nguồn có nhãn → prompt yêu cầu căn cứ cho từng ý/đáp án → AI tạo nháp → người đối chiếu trực tiếp, từ chối ý không có căn cứ. | Linh chuẩn hóa mẫu; người làm áp dụng; QA kiểm. Hoàn thành thiết kế khi cả ba W có mẫu đầu vào, checklist và đường lui. Hiệu quả kiểm qua M1, M2, M3. |
| A2 — Workflow, con người; W1/W2/W3 | Ca bị sửa lại/chậm bàn giao. Giả thuyết: thiếu tiêu chí hoàn thành, người nhận và dấu duyệt, nên bản nháp bị xem như đầu ra cuối hoặc được nhiều người kiểm trùng. | M4=98%, M3=8% là tín hiệu vận hành tích cực; cần E1 + E3 để kiểm cơ chế nguyên nhân. Giải thích cạnh tranh: thiếu người QA hoặc yêu cầu đổi giữa chừng. Chưa kết luận thái độ người học. | Mollick giúp đặt ranh giới: người xác định mục tiêu và duyệt (Just Me); AI tạo nháp (Delegated). Thêm phiếu nhận–giao, QA chịu trách nhiệm và phiên thực hành trên một ca mẫu trước pilot; không tự động xuất bản. | Linh chịu trách nhiệm luồng; QA nhận bàn giao. Hoàn thành khi đã diễn tập ca chuẩn, thiếu nguồn, AI sai và mọi ca có người nhận/đường lui. Kiểm qua M2, M3, M4, M5. |

Hai công cụ được dùng vì chúng thay đổi thiết kế ở bước gắn căn cứ và phê duyệt. Chưa có cơ sở chấm ADKAR; sẽ chỉ dùng nếu E1/E3 cho thấy nút thắt là hành vi người dùng. Không mặc định đào tạo giải quyết mọi nguyên nhân.

## 6. TO-BE và ranh giới người–AI

Điểm bắt đầu/kết thúc của ba W giữ như mục 2 để so sánh được. Dưới đây là chuẩn vận hành để tiếp tục; cần xác nhận các bước nào đã được áp dụng trong đợt đo thực tế.

| Workflow | Luồng TO-BE | Thay đổi so với AS-IS và trách nhiệm cuối |
|---|---|---|
| W1 | Người làm nhận yêu cầu → kiểm quyền/phiên bản → chia nguồn theo nhãn trang/mục → yêu cầu AI tạo nháp tối đa 500 từ và dẫn nhãn cho từng ý → người làm đối chiếu → QA duyệt → gửi/lưu. | A1 giảm tìm lại nguồn; A2 thêm một người duyệt được chỉ định. Người làm chịu trách nhiệm hiểu nội dung, QA quyết định đủ tiêu chí, AI chỉ tạo nháp. |
| W2 | Người làm nhận chủ đề → xác định 5 câu và mức độ → kiểm nguồn → AI đề xuất câu, đáp án, giải thích, nhãn nguồn → người làm tự giải từng câu → QA kiểm tính rõ ràng và đáp án → gửi bộ đã duyệt. | A1 chặn đáp án không có căn cứ; A2 quy định tiêu chí cả bộ. Sai một câu thì cả bản nháp bộ câu hỏi chưa đạt M1; phải sửa trước khi phát hành. |
| W3 | Nhận phát biểu cần kiểm → lấy các đoạn nguồn/phiên bản → AI lập bảng phát biểu–căn cứ–điểm mâu thuẫn → người làm mở nguồn kiểm → QA kết luận trong phạm vi nguồn hoặc chuyển tuyến hỏi người phụ trách học phần → thông báo kết luận/giới hạn. | A1 buộc nhìn thấy thiếu/mâu thuẫn nguồn; A2 có tuyến nhận ngoại lệ. Khi nguồn chưa đủ, người duyệt cho phép thông báo chưa kết luận, không cho phép AI tự suy đoán thành đáp án. |

| Bước | Phân loại theo Mollick | Người giữ trách nhiệm |
|---|---|---|
| Chọn tài liệu được phép, mục tiêu và phạm vi | Just Me | Người làm; Linh kiểm quyền trước pilot. |
| Tóm tắt, gợi ý câu hỏi, lập bảng so sánh theo nguồn đã cho | Delegated | AI tạo nháp; người làm kiểm từng ý trước khi bàn giao QA. |
| Xác minh nguồn, đánh giá đáp án, phê duyệt và chia sẻ | Just Me | QA duyệt; người làm gửi đúng phiên bản đã duyệt. |
| Tự động hóa toàn bước | Chưa đề xuất Automated trong pilot | Không có bước AI tự gửi hoặc tự chốt nội dung. |

### Mẫu giao việc cho AI

> Mục tiêu: tạo đầu ra cho W1/W2/W3 theo yêu cầu đã ghi. Chỉ dùng các đoạn nguồn có nhãn được cung cấp dưới đây. Mỗi ý, đáp án hoặc kết luận phải chỉ rõ nhãn và vị trí căn cứ. Tách điều nguồn nói trực tiếp với diễn giải. Nếu nguồn thiếu hoặc mâu thuẫn, ghi “Chưa đủ căn cứ” và nêu phần còn thiếu; không tự tạo nguồn hoặc nội dung để lấp chỗ trống. Đầu ra là bản nháp để người học kiểm chứng.

Người làm bổ sung đầu vào và tiêu chí riêng của W trước khi chạy. Yêu cầu trong prompt không bảo đảm AI tuân thủ; người kiểm vẫn mở nguồn để xác minh độc lập.

### Tiêu chí đầu ra

Một bản nháp chỉ đạt khi đồng thời: đúng phạm vi; không có lỗi kiến thức trọng yếu so với nguồn; mỗi ý/đáp án có vị trí căn cứ đúng; không bịa nguồn; đáp ứng định dạng của W; biểu đạt rõ giới hạn nếu thiếu dữ liệu. Với W2 phải đủ 5 câu và đáp án kiểm được. Với W3, thông báo chưa đủ căn cứ có thể đạt nếu đúng tình trạng nguồn và có tuyến xử lý rõ; không tính lời từ chối chung chung là đạt.

“Lỗi trọng yếu” là lỗi làm thay đổi ý chính, đáp án, hoặc kết luận; “sửa lớn” là sửa lỗi trọng yếu, thêm căn cứ bị thiếu hoặc thay lại cấu trúc khiến đầu ra ban đầu không dùng được. Chỉnh chính tả đơn thuần không phải sửa lớn.

## 7. Kiểm soát, bàn giao và đường lui

**Vai trò đề xuất:** Linh là điều phối/chủ sở hữu phép đo. Người làm là sinh viên nhận ca. QA là một người học cùng học phần khác người tạo bản nháp, được chỉ định trước pilot. Người phụ trách học phần chỉ nhận câu hỏi qua kênh được phép và không được coi là đã cam kết tham gia. Chưa có QA độc lập hoặc kênh chuyển cấp được xác nhận thì chưa qua cổng D30; Linh không được tự nhận là phản biện độc lập cho chính phần mình viết.

| Thời điểm | Kiểm soát bắt buộc | Owner và dấu vết | Khi không đạt |
|---|---|---|---|
| Trước AI | Xác nhận quyền dùng nguồn, loại dữ liệu cá nhân, đóng gói đoạn trích với nhãn/phiên bản và tiêu chí đầu ra. Không đưa bài thi hoặc nguồn chưa được cho phép lên AI. | Người làm ghi xác nhận quyền và nhãn nguồn; Linh kiểm mẫu đầu vào trước pilot. | Chặn dùng AI; tự đọc nguồn tại nơi được phép. Chuyển Linh để tìm nguồn thay thế; không đánh dấu đã có quyền bằng suy đoán. |
| Có đầu ra | Lưu bản nháp đầu tiên riêng; mở nguồn đối chiếu từng ý/đáp án; đánh dấu lỗi; bản nháp chưa duyệt không được chia sẻ như kết quả cuối. | Người làm kiểm và chuyển phiếu; QA ghi pass/fail, lỗi, dấu thời gian duyệt. | Sửa thủ công hoặc yêu cầu nháp mới một lần; nếu vẫn sai/thiếu nguồn thì bỏ nháp AI, xử lý thủ công hoặc chuyển W3. Bản đầu sai vẫn là fail M1. |
| Sau sử dụng | Cho người nhận báo lỗi; ghi phiên bản cần thu hồi, mức độ và người xử lý; kiểm lại nguồn khi sửa. QA rà 100% ca trong mẫu pilot. | Linh nhận báo lỗi, QA xác minh và ghi thời gian sửa; M3, M5 theo dõi. | Thu hồi/đính chính trong 24 giờ; lỗi nghiêm trọng thì dừng ngay bước AI liên quan. Cùng loại lỗi lặp 2 lần trong 7 ngày: Linh tạm dừng mẫu prompt tương ứng, phân tích và kiểm lại trước tái dùng. |

| Kích hoạt bàn giao | Người chuyển → người nhận; kênh | Gói tối thiểu và hạn | Quá hạn / đường lui |
|---|---|---|---|
| Người làm đã kiểm bản nháp | Người làm → QA đã chỉ định, qua thư mục/phiếu học tập được nhóm cho phép. | Mã ca, W, yêu cầu, nhãn nguồn, bản nháp, lỗi đã phát hiện, bản sửa, checklist; QA phản hồi trong 24 giờ. | Linh nhận cảnh báo ở giờ 24, chỉ định người thay trong 24 giờ tiếp theo. Chưa có người duyệt thì không chia sẻ; chuyển làm thủ công nhưng vẫn cần người duyệt đầu ra. |
| Thiếu/mâu thuẫn nguồn, AI không trả lời trong 2 phút hoặc nháp vẫn sai sau một lượt sửa | Người làm → Linh; Linh → QA. Chỉ gửi câu hỏi tới người phụ trách học phần khi kênh và quyền đã xác nhận. | Phát biểu chưa rõ, các đoạn nguồn hợp lệ, điều đã kiểm và câu hỏi cần giải đáp; Linh phân tuyến trong 24 giờ. | Người làm tự đọc và hoàn thành phần có căn cứ; với phần chưa rõ, gửi thông báo giới hạn cho người yêu cầu trong 48 giờ. Không đặt SLA cho giảng viên chưa đồng ý. |
| Phát hiện đầu ra đã chia sẻ sai | Người phát hiện → Linh → QA, qua kênh báo lỗi được nhóm xác nhận. | Mã/phiên bản, lỗi, căn cứ, nơi đã chia sẻ; Linh chặn chia sẻ ngay, QA xác minh và đính chính trong 24 giờ. | Tạm ẩn phiên bản, thông báo người nhận chưa dùng nội dung; xử lý thủ công. Nếu là sự cố M5, dừng pilot theo mục 10. |

Các hạn trên là thiết kế dự kiến cần thống nhất với người tham gia trước D1. Thời gian chờ người/AI vẫn được tính trong M2, không biến đường lui thành cách loại ca chậm.

## 8. Khối B — Kết quả thực tế và hành động

Nguồn là KQ1/KQ2 do người thực hiện cung cấp và xác nhận. Chưa kiểm dữ liệu gốc độc lập. Ngưỡng mới nhất: M1≥85%, M2≥30%, M3≤10%, M4≥95%, M5=0. Đây là ngưỡng người thực hiện gửi cùng kết quả, chưa xác nhận thời điểm đặt ngưỡng; không coi việc thay ngưỡng của bản nháp là cải thiện thực nghiệm.

| Mã, cấp, công thức đo lại | Baseline / kết quả | Target / đánh giá | Nguồn, owner, kỳ đo và hành động khi xấu |
|---|---|---|---|
| M1 — Sản phẩm: Draft Acceptance Rate. Số ca bản nháp AI đầu đạt toàn bộ checklist / tổng ca khởi chạy AI ×100%. AI không trả nháp tính không đạt; chấm trước người sửa. Cần đối chiếu định nghĩa với đợt đã đo. | Baseline chưa cung cấp; **90/100 bản nháp = 90%**, trên đợt 2 tuần với 5 người. | **≥85% — Đạt theo tỷ lệ được gửi**. Cao hơn tốt. | KQ1/KQ3; QA chấm, Linh tổng hợp. Đợt thực tế: 2 tuần, 100 bản nháp; cần xác nhận việc chấm trước người sửa. Kỳ tiếp 14 ngày; <85% thì kiểm loại lỗi, sửa nguồn/prompt và thu hẹp phạm vi nếu cần. |
| M2 — Workflow: Time Saving. Theo từng W: (T_trước−T_sau)/T_trước×100%, T_trước>0; giữ cùng loại thống kê và ranh giới thời gian. | W1 **30→17 phút, 43,3%**; W2 **45→25, 44,4%**; W3 **60→35, 41,7%**. Tổng hợp được gửi **42%**, chưa kèm cách gộp. | **≥30% — Cả ba W đạt** theo thời gian được gửi. Cao hơn tốt; tương đương T_sau/T_trước≤0,70. | KQ2/KQ3/KT1; Linh. Thử nghiệm 2 tuần; số ca từng W và loại thống kê thời gian chưa cung cấp. W nào <30% thì tách chờ/kiểm/sửa, bỏ thao tác trùng và bố trí QA; chưa mở rộng. |
| M3 — Workflow: Rework Rate. Đợt đã đo: số công việc phải làm lại / tổng công việc được ghi nhận ×100%. Kỳ tiếp chuẩn hóa thành sửa lớn do lỗi trong 7 ngày sau bàn giao / số ca đủ 7 ngày theo dõi; chưa xác nhận đợt đã đo dùng cửa sổ này. | Baseline chưa cung cấp; **8/100 công việc = 8%** trong đợt 2 tuần. | **≤10% — Đạt theo tỷ lệ được gửi**. Thấp hơn tốt. | KQ1/KQ3; QA xác minh, Linh tổng hợp. Kỳ đã báo cáo 2 tuần; kỳ tiếp 14 ngày và chốt sau 7 ngày hậu kiểm; >10% thì tạm dừng loại đầu ra có lỗi, kiểm lại nguồn/checklist và sửa. |
| M4 — Workflow: Compliance Rate. Số ca đủ xác nhận quyền, nhãn nguồn, người nhận, checklist, dấu duyệt trước chia sẻ / tổng ca đủ điều kiện bàn giao ×100%. Cần đối chiếu tiêu chí đợt đã đo. | Baseline chưa cung cấp; **98/100 trường hợp = 98%** trong đợt 2 tuần. | **≥95% — Đạt theo tỷ lệ được gửi**. Cao hơn tốt. | KQ1/KQ3; Linh tổng hợp. Đã có tử số 98/mẫu số 100; kỳ tiếp 14 ngày; <95% thì rút gọn phiếu và hỗ trợ tại bước thiếu. Đối chiếu checklist tuân thủ, không suy đoán thái độ người học. |
| M5 — Workflow: Incident Count. Số sự cố nghiêm trọng toàn phạm vi vận hành, gồm vi phạm quyền nguồn, lộ dữ liệu hoặc phát hành kết luận trọng yếu sai chưa bị chặn. | Baseline chưa cung cấp; **0 sự cố nghiêm trọng** được báo cáo trong đợt 2 tuần, nhóm 5 người. | **0 nghiêm trọng — Đạt theo số được gửi**. | KQ1/KQ3; Linh quản sổ, QA xác minh. Theo dõi liên tục; ≥1 thì dừng ngay bước liên quan, dừng toàn bộ tải nguồn nếu sự cố quyền/dữ liệu; thu hồi/đính chính trong 24 giờ. |

### Kiểm lại M2

| Workflow | Trước (phút) | Sau (phút) | Tiết kiệm tính lại |
|---|---:|---:|---:|
| W1 | 30 | 17 | 43,3% |
| W2 | 45 | 25 | 44,4% |
| W3 | 60 | 35 | 41,7% |
| Trung bình ba W, trọng số bằng nhau | 45 | 25,666… (hiển thị 25,7) | **43,0%**, tính trước làm tròn |

(135−77)/135×100%=42,9629…%, làm tròn một chữ số là **43,0%**. Số 42,9% trong bảng ban đầu tính từ trung bình 25,7 đã làm tròn; bản này dùng giá trị chưa làm tròn. Trung bình trực tiếp ba tỷ lệ là 43,1%, một phép gộp khác. Giữ **42%** như số tổng hợp được gửi, chưa khẳng định khớp với dữ liệu từng ca khi thiếu trọng số/công thức. Quyết định hiện tại dựa vào từng W đều vượt 30%.

### Quy tắc tái kiểm và dữ liệu còn thiếu

1. Đã ghi nhận 5 người, 2 tuần, 100 bản nháp, M1=90/100, M3=8/100, M4=98/100 và M5=0. Linh bổ sung ngày bắt đầu/kết thúc, số ca từng W, tiêu chí QA, thời gian hậu kiểm và cách gộp M2 từ hồ sơ đã có; không tự suy ra phân bổ ca từ tổng mẫu.
2. Kỳ đo tiếp thu ca liên tiếp trong 14 ngày, mục tiêu ≥30 ca, ít nhất 10 ca mỗi W cho M2. M1 cần riêng ≥30 ca khởi chạy AI; M3 ≥30 ca đủ hậu kiểm 7 ngày; M4 ≥30 ca bàn giao. Đây là kế hoạch kỳ tiếp, không phải cỡ mẫu đã đo.
3. Mẫu số 0 là không áp dụng/chưa đủ dữ liệu. Công bố số thiếu và ca bị loại cùng lý do. Ca chậm, AI lỗi, sửa lớn vẫn giữ trong sổ. Ca quá hạn chưa có phương án kết thúc thì chưa tuyên bố đạt thời gian.
4. Giữ cùng loại yêu cầu, điểm nhận/gửi và loại thống kê; ghi thời gian chờ và tách độ khó nguồn. Cơ cấu ca đổi thì so theo nhóm, không gộp để tạo cải thiện. Báo riêng ca kết thúc bằng thông báo giới hạn; không dùng tăng ca không giải quyết được để giảm thời gian.
5. M1 chấm nháp AI thô; M3 chấm lỗi sau người duyệt. Chưa có dữ liệu đối chứng để tách tác động AI khỏi nguồn/prompt/checklist/QA hoặc khẳng định nhân quả.
6. Sổ nội bộ ghi W, độ khó, quyền/phiên bản nguồn, thời điểm nhận/nháp/kiểm/gửi, lỗi/sửa lớn, người nhận/QA, hậu kiểm và sự cố. Repo chỉ lưu tổng hợp ẩn danh; không công khai dữ liệu thô truy lại người học.

## 9. Lộ trình tiếp theo 30–60–90 ngày

Lịch dành cho giai đoạn tiếp theo, không phải ngày của đợt đo đã hoàn thành. D1 dự kiến **14/12/2026**; D30 **12/01/2027**; D60 **11/02/2027**; D90 **13/03/2027**. Đây là mốc vận hành, không phải hạn nộp lab.

| Mốc | Công việc / dữ liệu | Owner | Điều kiện qua | Nếu không qua |
|---|---|---|---|---|
| D1–D30 | Duy trì phạm vi hiện tại có QA; bổ sung ngày cụ thể, phân bổ W, QA/hậu kiểm và cách gộp M2 của đợt 5 người/2 tuần; kiểm quyền/nguồn; đo D1–D14, hậu kiểm M3 tới D21. Phản biện A→M→quyết định. | Linh điều phối; người làm ghi; QA kiểm. | Dữ liệu tái kiểm được, có quyền/QA và kỳ mới đủ mẫu đạt M1≥85%, từng W M2≥30%, M3≤10%, M4≥95%, M5=0. | Sửa hồ sơ hoặc bước lỗi, giữ/thu hẹp phạm vi an toàn; chưa mở rộng. Rủi ro nghiêm trọng thì dừng. |
| D31–D60 | Đo D31–D44, hậu kiểm tới D51; kỳ D45–D58 chốt M3 ở D65. Kiểm cơ cấu ca, lỗi lặp, tính duy trì. | Linh quản luồng; QA xác nhận. | D60 dùng kỳ đã đủ hậu kiểm để quyết định duy trì; không tính kỳ D45–D58 là đã hoàn tất M3 trước D65. | Sửa bước dưới ngưỡng, kiểm lại kỳ tiếp; không để tốc độ bù chất lượng/rủi ro. |
| D61–D90 | Chốt kỳ trước D65; có thể đo D61–D74, hậu kiểm tới D81; xác nhận owner vận hành và quyền nguồn cho nhóm nhận. | Linh đề xuất; QA kiểm; owner nhóm nhận xác nhận. | Hai kỳ liên tiếp đủ dữ liệu cùng đạt mọi ngưỡng, không tăng ca không thể kết luận trong cùng nhóm độ khó, có owner/quyền thì xét mở rộng từng nhóm nhỏ. | Duy trì nhỏ hoặc Sửa; Dừng nếu rào chắn bị vi phạm. Học phần mới cần phạm vi/baseline riêng. |

## 10. Luật Tiếp tục / Sửa / Dừng

Ưu tiên **rủi ro → độ đầy đủ dữ liệu → chất lượng → hiệu quả/hành vi**. Linh quyết định trong phạm vi nhóm, QA xác minh chất lượng.

| Quyết định | Kích hoạt / thời điểm | Hành động và kiểm lại |
|---|---|---|
| DỪNG | M5≥1 bất kỳ lúc nào; mất quyền nguồn hoặc không có người duyệt chịu trách nhiệm. | Linh dừng bước liên quan ngay; sự cố quyền/dữ liệu dừng toàn bộ tải nguồn. QA thu hồi/đính chính trong 24 giờ; Linh kiểm xử lý trong 48 giờ. Chỉ thử lại khi đóng sự cố, quyền/QA được xác nhận và loại lỗi đã được kiểm lại. |
| SỬA | M1<85%, một W M2<30%, M3>10%, M4<95%; dữ liệu kỳ mới thiếu mẫu/hậu kiểm, ca quá hạn chưa xử lý hoặc phép so không hợp lệ. | Linh/QA sửa bước A1/A2, bổ sung hồ sơ, giữ hoặc thu hẹp phạm vi an toàn. Kiểm lại kỳ 14 ngày, M3 sau thêm 7 ngày. Không công bố đủ điều kiện mở rộng khi còn thiếu bằng chứng. |
| TIẾP TỤC trong phạm vi hiện tại | KQ1/KQ2 cho thấy số được báo cáo đều đạt ngưỡng mới nhất. Đã có 5 người, 2 tuần, 100 bản nháp và mẫu số M3/M4; chưa xác nhận hậu kiểm, phân bổ từng W và hai kỳ liên tiếp. | Đề xuất duy trì phạm vi hiện tại có kiểm nguồn/QA, bổ sung hồ sơ và tái kiểm tại D30. Đây là quyết định có điều kiện từ số tổng hợp, chưa phải chứng nhận qua cổng định lượng đầy đủ. |
| TIẾP TỤC — XÉT MỞ RỘNG | D90 có hai kỳ liên tiếp đủ hậu kiểm đạt toàn bộ ngưỡng, dữ liệu so được, không tăng ca không kết luận được, có quyền nguồn và owner vận hành. | Linh đề xuất từng nhóm nhỏ; QA và nhóm nhận xác nhận điều kiện; đo lại sau 14 ngày và hậu kiểm 7 ngày. Chưa xác nhận điều kiện này từ bảng hiện tại. |

Nếu thời gian tốt nhưng M1/M3 xấu thì Sửa; M5 có sự cố thì Dừng dù các chỉ số khác đạt. Lượt dùng AI cao không thay các điều kiện chất lượng.

## 11. Phản biện và giới hạn

- **Dữ liệu thật hay minh họa?** Người thực hiện xác nhận là số đo thực tế; tiêu đề “giả định” ghi nhầm. AI kiểm phép tính, chưa kiểm toán log gốc.
- **A1/A2 đã là nguyên nhân gốc chưa?** Chưa xác nhận; số tổng hợp hỗ trợ hiệu quả, cần E1–E3 để kiểm cơ chế và giải thích cạnh tranh.
- **M2 tổng hợp nào dùng?** Giữ 42% theo nguồn gửi; phép gộp ba W bằng trọng số cho 43,0%. Dùng từng W để đối chiếu ngưỡng; bổ sung dữ liệu để chốt tỷ lệ toàn bộ ca.
- **AI sai/thiếu quyền?** Chặn dùng, chuyển Linh/QA, xử lý thủ công; thiếu căn cứ thì thông báo giới hạn. Sự cố nghiêm trọng kích hoạt Dừng.
- **Đủ điều kiện mở rộng chưa?** Đã có 5 người, 2 tuần và 100 bản nháp; chưa xác nhận phân bổ theo W, cửa sổ hậu kiểm và hai kỳ liên tiếp nên chưa đủ căn cứ mở rộng.
- **Đã phản biện độc lập chưa?** Chưa có thông tin xác nhận; cần người không viết dashboard kiểm A→M→memo tại D30.

Đã ghi nhận kết quả thực tế tích cực. Các phần chưa có bằng chứng được ghi rõ và có owner/mốc bổ sung; không tạo phỏng vấn, log, cỡ mẫu hay kết luận nguyên nhân thay cho dữ liệu còn thiếu.
