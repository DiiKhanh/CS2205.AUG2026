# Phát hiện bất thường zero-shot trên ảnh X-quang răng toàn cảnh dựa trên nhận biết vị trí răng

*Tooth-Aware Zero-Shot Anomaly Detection in Panoramic Dental Radiographs*

| Đồ án cuối kỳ | CS2205 - Phương pháp luận nghiên cứu khoa học |
| --- | --- |
| **Trường** | Đại học Công nghệ Thông tin, ĐHQG-HCM |
| **Lớp** | CS2205.AUG2026 |
| **Giảng viên** | PGS.TS. Lê Đình Duy |
| **Học viên** | Phạm Duy Khánh |
| **Mã số học viên** | 26848096 |

**[Xem video thuyết trình](https://youtu.be/Y2I9R39wlDw)** · [Đề cương nghiên cứu](CS2205.AUG2026.26848096.Proposal.pdf) · [Slide thuyết trình](CS2205.AUG2026.26848096.Slides.pdf) · [Poster A3](CS2205.AUG2026.26848096.Poster.pdf)

Răng 46 và răng 36 là hai răng hàm lớn thứ nhất ở hai bên hàm dưới. Trên cùng một phim X-quang, nếu một răng có hình ảnh khác hẳn răng đối xứng, liệu sự khác biệt đó có giúp phát hiện bất thường? Nếu cả hai răng cùng có tổn thương, việc so sánh với răng cùng vị trí trên các phim khác có giúp ích thêm?

Đề tài nghiên cứu hai câu hỏi này trên bộ dữ liệu **DENTEX**. Mỗi răng được định vị, gắn số theo hệ thống đánh số răng quốc tế FDI và chấm một điểm bất thường. Mục tiêu là đo xem thông tin về vị trí răng cải thiện khả năng phát hiện bất thường đến mức nào khi mô hình chưa từng học từ nhãn bệnh nha khoa.

> **Phạm vi đồ án** · Đây là đề cương nghiên cứu cuối kỳ CS2205. Kho lưu trữ gồm tài liệu trình bày và kế hoạch thực nghiệm. Hai giả thuyết bên dưới đang chờ kiểm chứng. Chưa có mã nguồn mô hình hay kết quả thực nghiệm được công bố trong kho này.

## Tài liệu đồ án

| Tài liệu | Nội dung |
| --- | --- |
| [Video thuyết trình](https://youtu.be/Y2I9R39wlDw) | Bối cảnh, câu hỏi nghiên cứu và cách kiểm chứng đề xuất |
| [Đề cương PDF](CS2205.AUG2026.26848096.Proposal.pdf) | Bìa, thông tin chung và 5 trang đề cương với quy tắc gán nhãn, công thức tính điểm và 12 tài liệu tham khảo |
| [Bài trình bày PDF](CS2205.AUG2026.26848096.Slides.pdf) | 10 slide. Slide 4 trình bày sơ đồ tổng thể, slide 6-8 mô tả dữ liệu, phương pháp và thiết kế thực nghiệm |
| [Poster PDF](CS2205.AUG2026.26848096.Poster.pdf) | Một trang A3 dọc, minh họa cách so sánh răng 46 với răng 36 và với các răng 46 trên phim khác |

## Từ một phim X-quang đến điểm bất thường cho từng răng

[![Sơ đồ mô tả cách định vị răng, trích xuất đặc trưng bằng AA-CLIP rồi kết hợp điểm văn bản, đối xứng và tham chiếu cho từng răng.](assets/tooth-aware-zsad.png)](assets/tooth-aware-zsad.png)

*Hình 1 trong [đề cương](CS2205.AUG2026.26848096.Proposal.pdf), trang 4 của PDF. Khung cam đánh dấu phần đề xuất. Ảnh X-quang minh họa lấy từ [DENTEX](https://arxiv.org/abs/2305.19112v2).*

Bộ phát hiện trả về khung bao và số FDI của từng răng. Mỗi vùng ảnh được cắt với một khoảng lề cố định để giữ lại ngữ cảnh xung quanh. Mô hình **AA-CLIP** giữ nguyên trọng số trong suốt quá trình chấm điểm. Ba tín hiệu dưới đây cùng mô tả một răng theo ba cách khác nhau.

| Tín hiệu | Cách tính dự kiến | Ví dụ với răng 46 |
| --- | --- | --- |
| Văn bản (`s_text`) | So sánh độ tương đồng của ảnh với hai mô tả về cùng loại răng, một bình thường và một có tổn thương. | Dùng mô tả dành riêng cho răng hàm lớn thứ nhất hàm dưới. |
| Đối xứng (`s_sym`) | Lật ngang ảnh răng đối xứng để hai răng cùng hướng, rồi đo khoảng cách giữa các đặc trưng ảnh. | So răng 46 với răng 36 trên cùng phim. |
| Tham chiếu (`s_ref`) | Tìm *k* răng gần nhất về đặc trưng trong các phim không nhãn khác. Loại phim đang xét và các bản trùng. | Chỉ tìm trong các răng mang số 46. |

Hai thiết lập được đánh giá riêng vì lượng thông tin có thể sử dụng khi dự đoán khác nhau.

- **Zero-shot thuần** chỉ sử dụng phim đang xét. Hai điểm văn bản và đối xứng được đưa về khoảng [0, 1] và lấy trung bình. Nếu thiếu răng đối xứng, mô hình chỉ dùng điểm văn bản.
- **Transductive** sử dụng thêm các phim không nhãn khác trong tập đánh giá. Các điểm được chuẩn hóa theo thứ hạng trước khi lấy trung bình với trọng số bằng nhau. Nếu thiếu răng đối xứng, mô hình kết hợp điểm văn bản và điểm tham chiếu.

Đầu ra gồm một điểm cho mỗi răng và một bản đồ thể hiện vùng ảnh đóng góp vào điểm bất thường. Khi cả hai răng đối xứng cùng có tổn thương, chúng vẫn có thể trông giống nhau. Đây là một lý do để đánh giá riêng các cặp có nhãn bệnh ở một bên và ở cả hai bên.

## Dữ liệu DENTEX và quy tắc đánh giá

Trong đề tài này, **zero-shot về bệnh** cho phép bộ định vị học vị trí và số răng. Nhãn bệnh chỉ được dùng ở bước đánh giá. Các câu mô tả, ngưỡng ghép, số láng giềng *k* và trọng số được chốt trước khi tính kết quả.

| Nhãn có sẵn | Số ảnh theo đề cương | Cách sử dụng dự kiến |
| --- | ---: | --- |
| Góc phần tư | 693 | Không sử dụng trong thực nghiệm chính |
| Góc phần tư và số răng | 634 | Loại 369 ảnh có nội dung trùng với tập đánh giá, còn 265 ảnh để huấn luyện bộ định vị |
| Góc phần tư, số răng và chẩn đoán | 1.005 | Đánh giá trên các phần 705, 50 và 250 ảnh theo cách chia gốc |

Bốn nhóm bất thường gồm sâu răng, sâu răng mức độ sâu, tổn thương quanh chóp và răng mọc ngầm. Phần 250 ảnh dùng bộ mã khác với hai phần còn lại. Kế hoạch là xác nhận cách quy đổi nhãn, báo cáo riêng phần này và chỉ tính một lần đối với ảnh xuất hiện ở cả phần 705 và phần 250 khi gộp kết quả.

**Một răng được tính là bất thường khi nào?** Khung răng dự đoán phải có cùng số FDI với khung mang nhãn bệnh và đạt ngưỡng giao trên hợp (IoU) đã định. Các trường hợp khung chồng lấp nhưng khác số FDI và các răng bệnh bị bộ định vị bỏ sót được thống kê riêng.

Răng không ghép được với nhãn bệnh được xem là bình thường theo quy ước đánh giá của đề tài. Răng đó vẫn có thể có miếng trám hoặc bệnh ngoài bốn nhóm. DENTEX đánh dấu khung bao cả răng, nên bản đồ bất thường chỉ có thể được kiểm tra ở mức trỏ đúng răng, chưa đủ để kết luận vị trí chính xác của tổn thương.

## Kế hoạch kiểm chứng

| Giả thuyết | Phép so sánh | Tiêu chí chính |
| --- | --- | --- |
| **H1** · Thông tin vị trí giúp phát hiện bất thường tốt hơn. | So sánh phiên bản zero-shot thuần với AA-CLIP gốc trên cùng vùng cắt và cùng bộ trọng số. | Chênh lệch AUPRC ở mức răng |
| **H2** · Điểm đối xứng hữu ích hơn khi chỉ một bên có nhãn bệnh. | Đo mức tăng độ nhạy khi thêm `s_sym` trong từng nhóm cặp răng, rồi so sánh mức tăng giữa hai nhóm. | Chênh lệch mức tăng độ nhạy tại cùng tỷ lệ báo động giả |

Các phương pháp đối chiếu gồm **WinCLIP, AnomalyCLIP và AA-CLIP** trong thiết lập thuần, cùng **MuSc** trong thiết lập transductive. Tất cả dự kiến được chạy lại trên cùng vùng cắt răng và cùng quy tắc đánh giá.

- **AUPRC** là diện tích dưới đường cong precision-recall. Khi thay đổi ngưỡng cảnh báo, precision cho biết trong số răng bị cảnh báo có bao nhiêu phần trăm mang nhãn bệnh, còn recall cho biết mô hình tìm được bao nhiêu phần trăm số răng mang nhãn bệnh. Đề tài ưu tiên AUPRC vì răng bất thường chiếm tỷ lệ thấp.
- **AUROC** là diện tích dưới đường cong ROC, thể hiện mối quan hệ giữa tỷ lệ phát hiện đúng răng bất thường và tỷ lệ báo động giả khi thay đổi ngưỡng.
- **Độ bất định** được ước lượng bằng cách lấy mẫu lặp lại theo ảnh (bootstrap), giữ các răng của cùng một phim trong cùng mẫu. Một giả thuyết được ủng hộ khi cận dưới của khoảng tin cậy 95% cho chênh lệch lớn hơn 0.
- **Đóng góp của từng thành phần** được kiểm tra bằng cách thay mô tả chung bằng mô tả theo loại răng, lần lượt thêm điểm đối xứng và điểm tham chiếu, rồi thay đổi lề vùng cắt.
- **Sai số định vị** được khảo sát trên 363 ảnh đánh giá có sẵn khung chuẩn từng răng. So sánh điểm trên khung dự đoán với điểm trên khung chuẩn giúp tách ảnh hưởng của bước định vị khỏi bước chấm điểm.

## Tài liệu nền tảng

Số thứ tự tương ứng với danh mục trong [đề cương đầy đủ](CS2205.AUG2026.26848096.Proposal.pdf).

- **[2]** Du và cộng sự. *Prompting Vision-Language Models for Dental Notation Aware Abnormality Detection*. MICCAI 2024.
- **[6]** Ma và cộng sự. *AA-CLIP: Enhancing Zero-Shot Anomaly Detection via Anomaly-Aware CLIP*. CVPR 2025.
- **[7]** Li và cộng sự. *MuSc: Zero-Shot Industrial Anomaly Classification and Segmentation with Mutual Scoring of the Unlabeled Images*. ICLR 2024.
- **[10]** Hamamci và cộng sự. *[DENTEX: Dental Enumeration and Tooth Pathosis Detection Benchmark for Panoramic X-ray](https://arxiv.org/abs/2305.19112v2)*. [Bộ dữ liệu DENTEX](https://huggingface.co/datasets/ibrahimhamamci/DENTEX) được phát hành theo giấy phép [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Hình minh họa sử dụng các vùng ảnh được cắt và lật ngang để so sánh.
