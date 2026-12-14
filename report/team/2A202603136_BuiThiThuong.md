# Báo cáo cá nhân — Bùi Thị Thường

## 1. Thông tin thành viên

- Họ tên: Bùi Thị Thường
- MSSV: 2A202603136
- Email: Chưa ghi trong `TEAM.md`.
- Bí danh và vai trò: P5 — Điều phối thời gian, báo cáo nhóm và slide.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Đã rà soát các đầu ra hiện có và tổng hợp tiến độ, số liệu T2–T3 vào [báo cáo nhóm](./group_report.md); các kết luận chưa được xác nhận được đánh dấu là đang chờ.
- Đã xác định các đầu vào còn cần từ P1–P4 để hoàn thiện hold-out, xác nhận cờ và cập nhật slide; các đầu việc QC/decision của P4 nay đã được merge.
- Chưa có lượt xem CVAT nào của P5 được ghi trong `audit_log.csv`; báo cáo này không nhận các lượt xem của thành viên khác là quan sát cá nhân.
- Chưa ghi nhận lần đổi ý cá nhân sau khi xem số liệu mới.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ là đối chiếu độ lệch xe chậm/đỗ với xe chạy trên cùng camera và cùng thời điểm: hai nhóm cùng lệch gợi ý calibration; xe chạy lệch nhiều hơn trong khi xe đỗ khớp gợi ý đồng bộ thời gian.

## 3. Bằng chứng và trạng thái phần việc

- Tệp ngưỡng, bảng track health, cờ sequence 01–04 và bảng tổng hợp đang có trong `ket-qua/`.
- Nhật ký hiện ghi 2 lượt, cả hai ở sequence 01, cam03, frame 7 và 8, track 7, reviewer P1.
- Hai cờ sequence 01 đã được đánh dấu đúng; sáu cờ ở sequence 03–04 còn chờ xác nhận ảnh. P2 có báo cáo thêm một số lượt xem ở sequence 03, nhưng P3 cần đối chiếu và cập nhật nhật ký trước khi các lượt đó được tính.
- P4 đã tạo `qc6.csv` (15 dòng: 1 Rework, 14 Hold, 0 Release) và `decision.md`; track 3 sequence 01 có một quyết định Rework riêng theo track.
- Chưa có tag `lock-d27` hoặc `flags_holdout.csv`; dù P4 báo gói sequence 05 đã có, sequence này chưa được chạy.
- Đã cập nhật [bản nháp 5 slide](../../ket-qua/present.pdf) theo QC/decision mới. Hold-out và ví dụ cờ sai vẫn chưa có bằng chứng để đưa vào như kết quả đã chốt.
- Trước khi nộp cần cập nhật nội dung này theo kết quả nhóm, xác nhận nhánh thực hiện và kiểm tra với coach xem việc dùng trợ lý AI để tổng hợp văn bản/số liệu có được cho phép hay không.

## 4. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**

   Nghi lệch đồng bộ thời gian giữa camera và LiDAR/nhãn: xe đỗ không đổi vị trí đáng kể, còn xe chạy đã di chuyển giữa hai thời điểm thu nhận. Mã nguyên nhân có thể là `SNS` nếu do timestamp/cảm biến hoặc `PRC` nếu do quy trình đồng bộ.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**

   Sequence 05 là hold-out để đánh giá bộ ngưỡng đã chọn từ sequence 01–04. Khóa ngưỡng trước giúp tránh điều chỉnh theo kết quả kiểm tra, nhờ đó đánh giá không bị rò rỉ dữ liệu hoặc quá khớp với hold-out.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**

   Có thể đã đổi ID giữa hai xe, hoặc cuboid bị đặt sai vị trí ở một frame. Mở frame xảy ra bước nhảy trên camera nhìn rõ track và đối chiếu với frame liền kề cùng điểm LiDAR: nếu track chuyển sang ôm một xe khác thì nghi đổi ID; nếu hộp không khớp xe/điểm nào thì nghi sai vị trí cuboid.
