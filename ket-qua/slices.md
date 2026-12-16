# Cắt lát - Nhóm NHOM_D28

Mỗi ô recall ghi cả tỉ lệ và tử số/mẫu số. Lát ít mẫu vẫn ghi rõ mẫu số. Điều kiện lọc nhãn giống nhau cho v1 và v2.

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Khoảng cách 0-10 m | khoảng cách BEV từ tâm hộp nhãn tới ego, cận trên 10 m | 92,32% (493/534) | 91,20% (487/534) | Giảm 1,12 điểm phần trăm |
| Khoảng cách >10 m | khoảng cách BEV >10 m | 82,62% (5190/6282) | 78,81% (4951/6282) | Giảm 3,81 điểm phần trăm |
| Class 5 | nhãn có cls = 5 | 84,48% (441/522) | 44,25% (231/522) | Giảm 40,23 điểm phần trăm; lát mạnh |
| < 8 điểm LiDAR trong hộp | src=label trong support.csv | 8,22% (73/888) | 8,00% (71/888) | Giảm 0,22 điểm phần trăm; recall thấp ở cả hai bản |
| Gần khoảng đứt dữ liệu | hộp nhãn trong vòng 1 frame quanh T[k] = None | 89,88% (968/1077) | 85,70% (923/1077) | Giảm 4,18 điểm phần trăm |
| Khung đầu sequence | frame 0-19 | 88,00% (2427/2758) | 83,76% (2310/2758) | Giảm 4,24 điểm phần trăm |
| Giữa sequence | frame 20-39 | 83,16% (1808/2174) | 79,21% (1722/2174) | Giảm 3,95 điểm phần trăm |
| Cuối sequence | frame 40-59 | 76,86% (1448/1884) | 74,63% (1406/1884) | Giảm 2,23 điểm phần trăm |

## Lát nào suy giảm nhiều nhất từ v1 sang v2?

Class 5 suy giảm mạnh nhất: từ 84,48% xuống 44,25%, giảm 40,23 điểm phần trăm trên 522 hộp nhãn. Lát gần khoảng đứt giảm 4,18 điểm phần trăm và lát xa (>10 m) giảm 3,81 điểm phần trăm.

## Lát nào có recall thấp ở cả hai bản (khả năng không phải do mô hình)?

Lát `<8 điểm LiDAR` có recall thấp ở cả hai bản: 8,22% v1 (73/888) và 8,00% v2 (71/888). Suy giảm chỉ 0,22 điểm phần trăm, nên không hỗ trợ quy phần lớn suy giảm recall cho v2 chỉ vào lớp mô hình. Mô hình, chất lượng nhãn/cảm biến và quy trình vẫn cần phân biệt theo episode.
