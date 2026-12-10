# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phần A · Ba báo cáo tài chính | Kiểm tra đối chiếu phân loại 11 giao dịch, bảng cân đối và lưu chuyển tiền tệ gián tiếp của Trợ Lý Xanh | Tự xác định kỳ phát sinh của từng giao dịch và trả lời 4 câu hỏi giải thích chênh lệch lãi – tiền mặt | Đối chiếu toàn bộ ô tự kiểm G23:G72, G86:G89 trong Excel đều đạt và khớp lãi sau thuế -174 triệu, tiền cuối kỳ 921 triệu |
| NV1 · Chi phí mỗi việc (dự án P-089) | Trích xuất số đo token (`16.979` vào, `186` ra/lượt trên `gpt-4o-mini`) và tỷ lệ chưa đạt (`19,7%`) từ báo cáo `P-089` vào sheet 1 | Xác định đơn vị "1 việc" = 1 lượt hỏi-đáp hoàn chỉnh, ước lượng công giảng viên kiểm tra (2 phút, 100.000 đ/giờ) và chi phí hạ tầng/eval | Rà lại bảng 4.2 trong `P-089/docs/evaluation/04-cost-performance.md` để không nhân trùng số vòng ReAct, kiểm tra lại `tom_tat.py` ra 800 đ/việc |
| NV2–3 · Định giá và 3 kịch bản | Tính toán thử mô hình gói kết hợp (9 triệu + 2.500 đ/lượt vượt), kiểm tra 3 phép thử và chạy độ nhạy NPV | Chọn mô hình B2B SaaS bán cho khoa/trường đại học (theo quy mô 150 SV và 500 SV của P-089), chốt giả định CAC, churn và vốn ban đầu | Chạy lại công thức trực tiếp bằng Excel để kiểm chứng biên gộp 71,6%, LTV÷CAC 9,6 lần (cơ sở) và tháng hết tiền 10 (xấu) |
| NV4–5 · Quyết định, 3 slide và tự kiểm | Rà soát câu chữ 5 câu quyết định theo khuôn NẾU–TRONG–THÌ–KHÔNG THÌ và đối chiếu số liệu trên Slide 2 | Chốt quyết định "Thử nghiệm nhỏ" 4 tháng (gắn với pilot chưa chạy của P-089) cùng kế hoạch cắt giảm nếu rơi vào kịch bản xấu | Rút gọn 5 câu còn 368 từ theo khuyến nghị, chạy `scripts/tom_tat.py` và `scripts/kiem_nop_bai.py` kiểm tra toàn bộ không còn lỗi hay cảnh báo |
