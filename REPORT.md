# Báo cáo Day 18

Mã số: 03308
Link fork GitHub: https://github.com/thinkabu/K5-L2L3-Lab-Day18-NguyenHuuThinh-03308-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU (device 0)

## 1. Dữ liệu và rà nhãn

Nhãn của 24 ảnh `test_real` và 30 ảnh `real_train` được rà riêng. So với nhãn sơ bộ, `r011.jpg` giảm từ 10 xuống 8 box, còn `r057.jpg` tăng từ 4 lên 6 box. Hai ảnh minh họa lỗi thừa và thiếu box. Ca cần cân nhắc là vật thể ở xa hoặc bị che. Khi rà loại vật thể này, tiêu chí là chỉ giữ đối tượng đủ kích thước và đặt box sát phần nhìn thấy.

| Tập ảnh | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|
| test_real | 127 | 2 | 2 | 14 |
| real_train | 155 | 1 | 11 | 21 |

## 2. Baseline và domain gap

Domain gap (điểm AP50): 65.6

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 46.6 | 62.4 | 30.8 | 83.2 |
| synth_only | 29.9 | 38.7 | 21.0 | 95.5 |

Trên `r028.jpg`, tấm `results/synth_only_misses.jpg` đánh dấu đỏ chiếc xe sáng màu bị cắt ở mép phải. Trong ảnh này, nhiều xe đỗ sát nhau và che lấp một phần nhau. Bóng cây và độ tương phản giữa nền trời và mặt đường cũng làm cảnh thật khác các cảnh mô phỏng nhìn thấy trong batch. Chênh lệch AP50 giữa hai tập cho thấy kết quả tốt trên ảnh mô phỏng chưa chuyển tương ứng sang ảnh thật.

## 3. Quá trình thử nghiệm

Bốn lượt dùng cùng seed 0 và 400 bước train. Các ảnh mô phỏng được lấy theo số lượng trong cấu hình, không đặt bộ lọc thời tiết hay danh sách loại ảnh.

- `thu1` thử xem 200 ảnh mô phỏng có cải thiện AP50 thật hay không. AP50 vẫn là 46.6 như `real_only`, nên lượt sau giảm lượng synthetic.
- `thu2` thử giả thuyết rằng tăng tỷ trọng ảnh thật trong hỗn hợp sẽ giúp model. Giảm từ 200 xuống 100 ảnh mô phỏng đưa AP50 lên 49.0, nên giữ lượng này để thử lật ngang.
- `thu3` dùng lật ngang với xác suất 0.5 để model gặp vật thể ở cả hai hướng. AP50 lên 49.5, trong đó AP50 `person` tăng từ 29.8 lên 34.0. Giữ lật ngang để đo thêm mosaic.
- `thu4` thêm mosaic với xác suất 0.5 để thay đổi vị trí và kích thước vật thể trong ảnh ghép. AP50 lên 52.1. Ở ô `r046.jpg` của `results/thu4_batch.jpg`, cảnh thật được ghép cạnh cảnh mô phỏng. Các box xe nhỏ vẫn nằm trên dãy xe ở phần ảnh thật. Trong cùng batch cũng có vật thể chỉ còn một phần ở đường ghép, khiến việc nhận dạng bằng mắt khó hơn. Kết quả này đưa `thu4` lên đầu bảng.

| Lượt | Ảnh thật | Ảnh mô phỏng | Thay đổi | AP50 thật |
|---|---:|---:|---|---:|
| thu1 | 30 | 200 | Trộn ảnh mô phỏng | 46.6 |
| thu2 | 30 | 100 | Giảm lượng ảnh mô phỏng | 49.0 |
| thu3 | 30 | 100 | Thêm lật ngang (0.5) | 49.5 |
| thu4 | 30 | 100 | Thêm mosaic (0.5) | 52.1 |

## 4. Kết quả và kết luận

Cấu hình `thu4` có AP50 thật 52.1, tăng 5.5 điểm so với `real_only`. AP50 của `car` tăng từ 62.4 lên 68.1 và của `person` từ 30.8 lên 36.1. Cùng 24 ảnh thật được dùng nhiều lần để so và chọn cấu hình. Kết quả có thể nhạy với vài ảnh hoặc vật thể trong tập nhỏ này, nên mức cải thiện trên ảnh thật mới cần được đo bằng một tập chấm độc lập.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 46.6 | 62.4 | 30.8 | 55.7 | 66.4 | 83.2 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 29.9 | 38.7 | 21.0 | 25.2 | 78.6 | 95.5 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 52.1 | 68.1 | 36.1 | 55.7 | 73.7 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 49.5 | 65.1 | 34.0 | 56.5 | 72.5 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 49.0 | 68.2 | 29.8 | 52.7 | 72.6 | 100.0 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 46.6 | 65.3 | 28.0 | 50.4 | 73.3 | 99.8 |

Cấu hình đã chọn: `thu4`
Chênh lệch AP50 thật so với `real_only`: +5.5 điểm
