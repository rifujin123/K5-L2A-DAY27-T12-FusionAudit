# Báo cáo cá nhân — Lê Tuấn Khôi

## 1. Thông tin thành viên

- Họ tên: Lê Tuấn Khôi
- MSSV: 2A202603024
- Email: chưa cung cấp
- Bí danh và vai trò: P2 — chạy lệnh, quản lý tệp kết quả và cập nhật trạng thái cờ theo xác nhận của nhóm.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Đã chuẩn bị môi trường, giải nén dữ liệu thực hành và kiểm tra CVAT 2.85.0. Đã tạo task `D27-T12-seq01` và `D27-T12-seq03`; mỗi task có 20 frame, ba camera và 10 track.
- Đã chạy bốn bảng `track_health_01..04.csv`, kiểm tra lại một số phép tính theo frame và chạy bộ kiểm tra trên sequence 01–04. Các bảng cờ được tạo trong `ket-qua/flags_01..04.csv`.
- Đã gắn và đẩy tag `lock-d27` trỏ đến commit `024e0fb5c4f481541501e32708ef8000ec02916d` sau khi nhóm thống nhất khóa với sáu cờ chưa xác nhận. Chưa có `flags_holdout.csv`; dữ liệu sequence 05 chưa được chạy trên máy này.
- Quan sát T1 do tôi báo: sequence 01 frame 0, track 1 có cuboid hơi nhỏ so với cụm điểm; track 9 có điểm LiDAR tương ứng, hình chiếu được quan sát là khớp. Chi tiết và giới hạn xem [TEAM.md](../../TEAM.md).
- Ngưỡng tôi đề xuất và số liệu căn cứ: chưa ghi nhận; cần tôi bổ sung nếu có đề xuất thực tế.
- Đã xem cờ `moving_only` trên sequence 03, frame 0, cam05: tôi thấy hình chiếu của track 10 (xe chạy) và track 1 (xe chậm) đều khớp tương đối, không thấy lệch nhiều. Quan sát một frame chưa đủ để chốt cờ trong toàn khoảng frame 0–9; trạng thái đúng/sai đang chờ nhóm đối chiếu.
- Đã xem track 2 ở sequence 03, frame 7, cam03. Ghi nhận ban đầu của tôi là “đúng hết”; cần làm rõ ý này nói về hướng hộp hay về tính đúng của cờ `yaw_flip` trước khi đánh dấu kết quả.
- Trợ lý đã mở sequence 03 frame 12 trong CVAT để hỗ trợ đối chiếu track 4 và 6; giao diện hiển thị cam01, cam03 và cam05. Cần P3 đối chiếu ảnh đã mở và ghi các lượt mới vào nhật ký. Số liệu nhãn cho thấy hai track dịch 8,446 m và 8,444 m giữa frame 11 và 12; vị trí của mỗi track ở frame 11 gần vị trí track còn lại ở frame 12 (0,099 m và 0,061 m). Đây là dấu hiệu nghi đổi chéo ID, chưa phải kết luận được xác nhận bằng mắt.
- Một lần tôi đổi ý khi thấy số liệu mới: chưa ghi nhận; cần tự bổ sung theo trải nghiệm thực tế.
- Dấu hiệu cần đối chiếu để phân biệt calibration và đồng bộ: so độ lệch của xe chậm và xe chạy trên cùng camera, cùng frame; trong seq01 cam03, trung vị hai nhóm tăng từ 1,46/3,49 px ở frame 7 lên 19,09/22,17 px ở frame 8, gợi ý calibration. Đây là số đo script ghép với detection, không phải phép đo tay của tôi.

## 3. Bằng chứng

- Bốn bảng sức khỏe và kết quả kiểm tra: `ket-qua/track_health_01..04.csv`, `ket-qua/flags_01..04.csv`.
- Ngưỡng do P1 bàn giao: [thresholds.yaml](../../ket-qua/thresholds.yaml); nhật ký do P3 phụ trách: [audit_log.csv](../../ket-qua/audit_log.csv).
- `ket-qua/flags_03.csv` hiện chưa có kết luận đúng/sai cho các cờ này. Các quan sát và lượt ảnh cần đối chiếu với P3 trước khi cập nhật flags; không suy ra nguyên nhân gốc chỉ từ số liệu script.
- Có dùng trợ lý AI hỗ trợ chạy lệnh, tính lại số liệu và xem giao diện CVAT; cần đối chiếu kết quả với quan sát và nhật ký của nhóm, đồng thời tuân theo hướng dẫn của coach về sử dụng AI.

## 4. Exit ticket (bản nháp để Khôi tự rà soát)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Dự thảo: Nghi lệch đồng bộ thời gian giữa camera và LiDAR/nhãn, vì xe chạy thay đổi vị trí trong khoảng lệch thời gian còn xe đỗ ít bị ảnh hưởng. Mã có thể là `SNS` hoặc `PRC`; cần thêm bằng chứng theo tốc độ và thời gian trước khi kết luận.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Dự thảo: Khóa ngưỡng trước để sequence 05 kiểm tra bộ ngưỡng đã chọn trên 01–04, tránh điều chỉnh ngưỡng theo chính tập hold-out. Tag `lock-d27` xác định phiên bản dùng cho lần chạy.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Dự thảo: Có thể track bị đổi ID giữa hai xe hoặc tâm cuboid bị đặt sai ở một frame. Chọn ảnh tại frame sau bước nhảy để đối chiếu xe và điểm LiDAR với vị trí track ở frame trước; phối hợp P3 dùng ảnh đã mở hoặc ghi lượt mới. Một ảnh đơn lẻ có thể chưa đủ phân biệt, khi đó cần thêm bằng chứng trong quỹ.
