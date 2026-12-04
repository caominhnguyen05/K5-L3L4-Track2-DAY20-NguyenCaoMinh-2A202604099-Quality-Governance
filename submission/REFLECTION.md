# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | `run.py baseline` cho thấy cộng theo lần nhận làm O-1042 tăng lên 480.000 VND. Pipeline chuyển sang gộp replay theo khóa nguồn rồi đối soát Gold theo nhóm. `test_replay_keeps_one_row` xác nhận Silver chỉ còn một hàng 240.000 VND. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector trong ghi chú dựa vào mẫu cú pháp. Họ tên trong ghi chú hoặc một số điện thoại có định dạng ngoài mẫu có thể lọt qua. Nhãn hợp đồng và danh sách cột của view bảo vệ các trường có cấu trúc, còn ghi chú tự do vẫn có giới hạn này. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Codex được dùng để giải thích tài liệu, tóm tắt các file markdown, hỗ trợ viết code và giải thích, SQL và workflow CP1–CP5, và chạy kiểm tra. Các kết quả được kiểm bằng `run.py test`, `run.py all`, `evaluate.py` và đối chiếu trực tiếp báo cáo với JSON, JUnit, RunEvent và audit sinh từ pipeline. |
