# Báo cáo công bố orders

## R1 · Chất lượng và đối soát

*Nguồn số liệu* — `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trên lô tích hợp, Q01 chính xác có 32/4.054 đơn vị lỗi và Q02 nhất quán có 8/2.000, đều `HOLD`. Q03 đầy đủ có 9/4.252 và Q04 hợp lệ có 27/4.252 lần nhận lỗi, đều `QUARANTINE`. Q05 duy nhất có 162/4.090 khóa lặp và trả `WARN` vì Silver có thể gộp replay cùng nội dung. Nếu nâng Q05 lên `HOLD`, một lô chỉ có replay mà Silver xử lý được cũng bị chặn ở lượt đầu. Q06 đúng hạn có 60/4.252 lần nhận lỗi, vẫn `PASS` theo ngưỡng 95% và có cảnh báo đến trễ riêng. Gold so số hàng và tổng VND theo cutoff, ngày, vùng và tiền tệ để các chênh lệch trái dấu giữa nhóm không triệt tiêu, còn chênh lệch O-1042 từ 240.000 lên 480.000 VND khiến ca `hold` giữ `gold-prev`.

## R2 · Nguồn đối chứng

*Nguồn số liệu* — `results/quarantine.jsonl` (`Q01`), `data/integration/order_events.jsonl` (dòng 817), `data/integration/payments_ledger.csv`.

Đơn `O-00141`, `source_seq=2`, có lần nhận `orders:0:816` được cách ly vì `ACCURACY_MISMATCH`. Dòng 817 ghi 261.500 VND là số nguyên không âm và trạng thái `paid`, nên qua Q04. Ledger của cùng khóa ghi 261.000 VND, lệch 500 VND, nên Q01 đánh dấu sai. Hệ thống thật cần đối chứng độc lập từ sổ giao dịch đã ghi nhận thanh toán, có khóa liên kết tới đơn và phiên bản giao dịch để đối soát đúng lần cập nhật.

## R3 · Hợp đồng và RACI

*Nguồn số liệu* — `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

Bản 1.5.0 bị chặn với `BREAKING_REQUIRES_MAJOR` vì xóa `status` và thêm cột bắt buộc `order_status`. Bản 2.0.0 thiếu duyệt bị `MISSING_CONSUMER_APPROVAL`, còn ca đủ phê duyệt theo SHA-256 của tệp đề xuất và đạt kiểm migration cùng dữ liệu mẫu trả `MIGRATION_VERIFIED`. Phương án đề xuất là thêm `order_status` dưới dạng cột optional ở 1.5.0, giữ hai cột trong 14 ngày và chỉ bỏ `status` ở 2.0.0 sau khi cả ba consumer xác nhận chuyển xong. Ba consumer cần duyệt là `revenue_dashboard`, `cancel_training_set` và `orders_agent`, với `orders_owner` chịu trách nhiệm chốt thay đổi.

RACI cho thay đổi hợp đồng — **A** `orders_owner` · **R** `orders_steward`, `platform_custodian` · **C** `privacy_officer` và ba consumer trên.

## R4 · Lineage và độ phủ

*Nguồn số liệu* — `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Run `normalize_orders` ở ca deck mang ID `7924f02e-8cad-5692-bb04-7b3993fccb16`. Đường từ `source.orders/status` đi qua `bronze.order_events/after.status` rồi `silver.orders/status` đến `serving.orders_agent/order_status`. Với độ phủ 2/3, tác động từ nguồn là `POSSIBLE_IMPACT`, còn từ Bronze là `CONFIRMED_IMPACT` vì hai cạnh cuối đã được quan sát. Ca full đạt 3/3 nhờ `START` và `COMPLETE` của `ingest_orders`, trong đó `COMPLETE` ghi cạnh nguồn → Bronze và xác nhận toàn bộ đường tới view.

## R5 · Quyền đọc và lưu giữ

*Nguồn số liệu* — `results/audit.jsonl`, `results/access.json`, `results/pii.json` và [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

`req-01` trả `ALLOW_REGION`, chạy một SQL và trả O-1042 đã che dữ liệu, còn `req-03` trả `REGION_DENIED` với 0 SQL khi agent NORTH yêu cầu SOUTH. Detector tìm đúng 78 span trên tập công khai với 0 báo nhầm và 0 bỏ sót. Theo Điều 2 khoản 1, 11 của Luật 91/2025/QH15 và Điều 3 khoản 1, 7, 11 của Nghị định 356/2025/NĐ-CP, cần bảo vệ họ tên, điện thoại, CCCD, email và các mã có thể nối tới hồ sơ cá nhân. Nhãn `restricted` bảo vệ các cột định danh ngay cả khi detector bỏ sót một giá trị, còn view thu hẹp cột và vùng đọc nhưng email đã che hoặc mã đơn vẫn có thể dùng để liên kết. Đề xuất giữ quarantine tối đa 30 ngày để đối soát và phát lại, xóa sớm khi xong việc và ghi lý do cùng người duyệt ngoại lệ, theo nguyên tắc lưu trong thời gian phù hợp và xóa an toàn tại Điều 3 khoản 4 và Điều 14 của Luật.
