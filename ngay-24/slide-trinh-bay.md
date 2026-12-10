# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Thử nghiệm nhỏ trong 4 tháng trên 2–3 khoa/trường với giá 9.000.000 đồng/tháng (gồm 3.000 lượt hỏi, vượt hạn mức 2.500 đồng/lượt), vì kịch bản cơ sở có lãi (NPV 379,3 triệu, LTV ÷ CAC 9,6 lần) nhưng kịch bản xấu hết tiền vào tháng 10 (NPV -3.358,4 triệu) và dự án chưa chạy pilot đo churn thật.

- **Sản phẩm (InternFlow · VIN-15):** Nền tảng quản lý thực tập B2B SaaS tích hợp Trợ lý AI chính sách có trích dẫn và Tác tử giám sát tiến độ; 1 việc là 1 lượt hỏi-đáp hoàn chỉnh của Trợ lý chính sách.
- **Điều kiện mở rộng sau 4 tháng:** Đo thật từ pilot theo `docs/evaluation/05-pilot.md` đạt churn ≤ 4%/tháng, CAC ≤ 25 triệu và tỷ lệ cần giảng viên rà soát lại giảm xuống ≤ 15%.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 800 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 71,6% | Sheet 4, C7 |
| LTV ÷ CAC | 9,6 lần | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 lần | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 2,6 tháng | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 6,1 tháng | Sheet 4, D12 |
| NPV 24 tháng | 379,3 triệu đồng | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | -3.358,4 triệu đồng | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 10 | Sheet 5, D47 |

## Slide 3 · Rủi ro

- **Biến nguy hiểm nhất (sheet 5, B66):** **Doanh thu bình quân giảm** — giảm 20% làm NPV 24 tháng giảm 1.688,2 triệu xuống còn -1.308,9 triệu. Dễ xảy ra vì 25% khách dùng nhiều tạo 49,5% tổng doanh thu và đang trả 147,2% lương 1 cán bộ nên dễ mặc cả hoặc rời bỏ (nếu mất nhóm này và thay bằng khách thường, NPV tụt xuống -1.498,5 triệu).
- **Luật xử lý (sheet 7, câu 4):** NẾU doanh thu bình quân dưới 12.773.953 đồng/tháng hoặc biên lợi nhuận gộp dưới 67,1%, TRONG 2 tháng liên tiếp trên ≥ 3 trường thí điểm, THÌ dừng mở rộng bán hàng và định tuyến câu hỏi đơn giản sang RAG một lượt để hạ chi phí; KHÔNG THÌ không hạ giá vượt hạn mức dưới giá sàn 2.399 đồng/lượt hay mở gói không giới hạn.
- **Mức cảnh báo theo dõi hằng tuần (sheet 5, dòng 72–77):** Doanh thu ≥ 12.773.953 đ/tháng; biên gộp ≥ 67,1%; CAC ≤ 29.492.933 đ; khách mới ≥ 2 trường/tháng; chi cố định ≤ 168.391.879 đ/tháng; chia đối tác ≤ 4,5%.

## Link slide của nhóm (nếu có)

- Link deploy & video demo 3 phút của sản phẩm (InternFlow · VIN-15): https://internai.duckdns.org/
