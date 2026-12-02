# Báo cáo Day 18

Mã số: 2A202603084

Link fork GitHub: https://github.com/26aithuna-bot/K5-L2A-DAY18-NguyenAnhThu-2A202603084-DomainGapAugmentation

Nơi train và thiết bị: Google Colab, CPU (theo metadata trong kết quả đã xuất).

## 1. Dữ liệu và rà nhãn

Đã rà đủ 24 ảnh test và 30 ảnh train. Lệnh `labels` ghi nhận tập test có 91 car, 21 person: giữ 105 box, chỉnh 6, thêm 1, xóa 32. Tập train có 138 car, 10 person: giữ 148 box và xóa 29. Các cảnh đông xe, xe ở xa và người nhỏ như r020, r028 cần kiểm tra kỹ lớp và giới hạn box theo phần nhìn thấy.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 65.3

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 42.2 | 71.3 | 13.2 | 85.9 |
| synth_only | 34.5 | 50.0 | 19.1 | 99.8 |

Ở `synth_only`, AP50 synth trừ AP50 thật là 99.8 − 34.5 = 65.3 điểm. Ảnh r028 có xe xa và bị che trong cảnh giao thông đông; mô hình bỏ sót 13 box ở ảnh này (9 car, 4 person). Ảnh thật có ánh sáng tự nhiên và vật thể chồng lấp, còn ảnh mô phỏng trong batch có cảnh dựng và điều kiện như đêm hoặc sương.

## 3. Quá trình thử nghiệm

Tất cả lượt dùng seed 0, 400 bước, imgsz 480, freeze 10 và không lọc điều kiện synthetic. `thu1` trộn 200 ảnh synthetic với 30 ảnh thật, không augmentation; AP50 thật 44.7, tăng 2.5 điểm so với `real_only`. `thu2` giảm synthetic xuống 100 và đạt 47.0, tăng 2.3 điểm so với `thu1`. `thu3` giữ 100 ảnh synthetic và thêm lật ngang `fliplr=0.5`; AP50 đạt 52.2, cao hơn `thu2` 5.2 điểm. Ảnh batch của lượt lật cho thấy box vẫn bám các vật thể. `thu4` thêm mosaic `0.5` lên cấu hình `thu3`, nhưng AP50 giảm còn 49.8; vì vậy chọn `thu3` thay vì kết hợp mosaic.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 42.2 | 71.3 | 13.2 | 60.7 | 66.7 | 85.9 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 34.5 | 50.0 | 19.1 | 32.1 | 87.8 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 52.2 | 74.0 | 30.5 | 63.4 | 73.2 | 99.5 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 49.8 | 71.2 | 28.4 | 58.9 | 70.2 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 47.0 | 72.9 | 21.0 | 58.9 | 70.2 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 44.7 | 72.7 | 16.7 | 61.6 | 70.4 | 99.8 |

Chọn `thu3`: AP50 thật 52.2, cao hơn `real_only` 10.0 điểm; cả AP50 car (74.0) và person (30.5) đều cao nhất trong các lượt. Giới hạn là chọn cấu hình trên cùng 24 ảnh test có thể dẫn đến quá khớp; tập này chỉ có 21 box person và chưa thay thế được đánh giá trên tập chấm riêng của Coach.
