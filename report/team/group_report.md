# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: T12
- Lớp / Level: L2A
- Nhánh thực hiện: Chưa được ghi nhận trong `TEAM.md`.
- Thành viên và phân công: xem [TEAM.md](../../TEAM.md).

## 2. Tóm tắt ngưỡng và kết quả kiểm định

Nhóm đã tạo bảng sức khỏe cho 41 track thuộc `sequence_01–04` và đề xuất giữ bộ ngưỡng hiện tại trong [thresholds.yaml](../../ket-qua/thresholds.yaml). Một số căn cứ chính:

- Tốc độ trung vị chia thành hai nhóm: 25 track ở mức 0–0,75 m/s và 16 track ở mức 6,77–13,36 m/s; do đó dùng `moving_speed_ms = 1.0`.
- `calib_deg = 0.5` được giữ theo tiêu chí cố định của bài. `calib_min_frames = 3` giúp lọc dao động ngắn và vẫn bắt được đoạn cam03 của sequence 01 từ frame 8 đến 19.
- `size_cv = 0.05` đặt ngưỡng thay đổi kích thước mỗi frame ở mức 10% so với ba frame đầu; track 3 của sequence 01 có `size_cv = 0.1111`.
- `yaw_jump_deg = 120` giữ cờ nhảy hướng 180° của track 2 sequence 03; `v_max_car_ms = 50` giữ hai bước nhảy khoảng 84,44–84,46 m/s ở sequence 03 để kiểm tra.
- `no_support_frames = 3` bắt được đoạn 8 frame của track 90 sequence 04 có ít hơn 10 điểm LiDAR.

Bộ kiểm tra phát ra **8 cờ**: sequence 01 có 2, sequence 02 có 0, sequence 03 có 4, sequence 04 có 2. P1 đã xác nhận đúng 2 cờ ở sequence 01: `calib_step` trên cam03 (frame 8–19, 1,10°) và `size_drift` của track 3 (frame 10–19, chiều dài tăng khoảng 25%). P4 tái tạo lại 8 cờ và 41 dòng sức khỏe track; trong 2 cờ đã xem, có **2 đúng, 0 sai (precision mẫu 2/2)**. Sáu cờ sequence 03–04 vẫn chưa có kết luận CVAT; không được tính là đúng hoặc sai.

Sequence 02 không có cờ. Độ lệch trung vị lớn nhất theo camera/frame là 4,13 px, thấp hơn mức tương đương 0,5° (khoảng 8,73 px với tiêu cự 1000 px). Đây là kết quả sàng lọc của script, chưa phải kết luận Release đã được xác nhận bằng kiểm tra ảnh.

### Phân biệt calibration và đồng bộ thời gian

Ở sequence 01 cam03, giữa frame 7 và 8, độ lệch tăng ở cả nhóm xe chậm (1,46 → 19,09 px) lẫn nhóm xe chạy (3,49 → 22,17 px); tại frame 8 chênh hai nhóm là 3,07482 px. Cùng với ngoại tham số đổi góc 0,90° và quan sát CVAT của P1, bằng chứng hỗ trợ calibration trên cam03.

Ở sequence 03 cam05, chênh trung vị xe chạy trừ xe chậm là 9,67 px trong frame 0–9, giảm còn 2,42 px trong frame 10–19; tại frame 0 hai nhóm lần lượt là 1,56 px và 14,98 px. Đây là dấu hiệu gợi ý đồng bộ thời gian, nhưng cờ chưa được nhóm chốt đúng/sai trên ảnh.

Chi tiết số đo và trạng thái từng luật nằm trong [check_report.md](../../ket-qua/check_report.md).

## 3. Nhật ký và hold-out

- Nhật ký hiện ghi **2/30 lượt**, đều ở sequence 01, cam03, track 7, frame 7 và 8, reviewer P1. Mức dùng ở sequence 01 là 2/10 và ở track 7 là 2/3. Xem [audit_log.csv](../../ket-qua/audit_log.csv).
- Hai cờ sequence 01 được đánh dấu `checked=yes, correct=yes` trong [flags_01.csv](../../ket-qua/flags_01.csv). Sáu cờ sequence 03–04 vẫn đang chờ xác nhận.
- Báo cáo P2 có thêm quan sát CVAT ở sequence 03 (cam05 frame 0; cam03 frame 7 và 12), nhưng các lượt tương ứng chưa có trong nhật ký. P3 cần đối chiếu với người xem để ghi đủ `frame`, `cam`, `track_id`, `reason`, `finding`; trước đó không tính các quan sát này vào quỹ đã xác minh hoặc precision.
- P4 báo gói `day27_holdout_seq05.zip` đã có, nhưng tag `lock-d27` chưa xuất hiện trên `origin`. Chưa có `flags_holdout.csv`; sequence 05 chưa được chạy và kết quả chưa được kiểm định.

## 4. Quyết định bàn giao

P4 đã tạo [qc6.csv](../../ket-qua/qc6.csv) với 15 dòng (5 sequence × 3 camera): **1 Rework, 14 Hold, 0 Release**. [decision.md](../../ket-qua/decision.md) còn ghi riêng hai phạm vi Rework có bằng chứng:

- `sequence_01 / cam03 / frame 8–19`: Rework, nguyên nhân `SNS`, cờ calibration 1,10°.
- `sequence_01 / track 3 / frame 10–19`: Rework, nguyên nhân `LBL`, chiều dài tăng 25%. Đây là quyết định theo track, không gán tùy ý vào ba camera trong QC6.

Các phạm vi còn lại giữ Hold và nêu điều kiện kiểm tiếp; sáu cờ ở sequence 03–04 chưa được mở ảnh xác nhận. Trước khi kết luận cuối cần cập nhật audit sau khi P3 đối chiếu lượt xem P2, xác nhận các cờ trên CVAT, khóa ngưỡng bằng tag, chạy hold-out đúng một lần rồi rà lại quyết định.

Mọi Hold hoặc Rework cần nêu phạm vi lỗi nhỏ nhất có bằng chứng và điều kiện cụ thể để mở lại quyết định.

## 5. Đóng góp và trạng thái hồ sơ

- P1 — Nguyễn Viết Quang: phân tích phân bố 41 track, đề xuất ngưỡng; xác nhận hai cờ sequence 01 và ghi nhận quan sát camera. Xem [báo cáo cá nhân P1](./2A202603056_NguyenVietQuang.md).
- P2 — Lê Tuấn Khôi: chạy bộ kiểm tra và lập task CVAT cho sequence 01/03; báo cáo thêm một số quan sát đang chờ P3 đối chiếu nhật ký. Xem [báo cáo cá nhân P2](./2A202603024_LeTuanKhoi.md).
- P3 — Nguyễn Trường Giang: quản lý audit log, ghi hai lượt cam03 đã xác minh và bàn giao kế hoạch kiểm tra các cờ còn lại. Xem [báo cáo cá nhân P3](./2A202603073_NguyenTruongGiang.md).
- P4 — Phạm Đức Manh: tái tạo số liệu, hoàn thiện QC 6 và quyết định theo camera/track; sáu cờ vẫn được giữ chờ xem ảnh. Xem [báo cáo cá nhân P4](./2A202603079_PhamDucManh.md).
- P5 — Bùi Thị Thường: điều phối phần tổng hợp, rà các đầu ra còn thiếu và chuẩn bị báo cáo/slide dựa trên bằng chứng hiện có. Xem [báo cáo cá nhân P5](./2A202603136_BuiThiThuong.md).
- [Bản nháp present.pdf](../../ket-qua/present.pdf) có đủ 5 slide nhưng hold-out chưa chạy và sáu cờ chưa được chốt. Slide về QC được cập nhật theo quyết định P4; vẫn cần bổ sung kết quả sequence 05 và một ví dụ cờ sai đã xác nhận (nếu có) trước khi nộp.
