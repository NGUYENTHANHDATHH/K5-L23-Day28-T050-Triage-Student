# Tái lập số liệu - Nhóm NHOM_D28

Lệnh đã chạy (dán nguyên văn):

```
python -m evalkit --metrics all --pack "D:\VinUni\K5-L23-Day28-T050-Triage-Student\student_pack\student_pack" --v1 --json
python -m evalkit --metrics all --pack "D:\VinUni\K5-L23-Day28-T050-Triage-Student\student_pack\student_pack" --json
```

## Gộp 5 sequence

| Chỉ số | Bản | Đội mô hình công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số | Giải thích chênh lệch |
| --- | --- | --- | --- | --- | --- | --- |
| Recall | v1 | 83,4% | 83,38% | +0,02 điểm phần trăm | 5683 / 6816 | Khớp công bố; gộp bằng cộng tử số và mẫu số |
| Recall | v2 | 79,8% | 79,78% | +0,02 điểm phần trăm | 5438 / 6816 | Khớp công bố; gộp bằng cộng tử số và mẫu số |
| Precision | v1 | 96,8% | 96,83% | +0,03 điểm phần trăm | 5683 / 5869 | Khớp công bố |
| Precision | v2 | 95,9% | 95,86% | -0,04 điểm phần trăm | 5438 / 5673 | Khớp công bố |
| IDSW | v1 | 49 | 49 | 0 | 49 lần | Đếm khi pred ID khác lần khớp trước trên track nhãn |
| IDSW | v2 | 94 | 94 | 0 | 94 lần | Đếm khi pred ID khác lần khớp trước trên track nhãn |
| Frag | v1 | 207 | 207 | 0 | 207 sự kiện | Tổng (số đoạn khớp liên tiếp - 1) trên track nhãn |
| Frag | v2 | 225 | 225 | 0 | 225 sự kiện | Tổng (số đoạn khớp liên tiếp - 1) trên track nhãn |

Recall = TP / số hộp nhãn. Precision = TP / số hộp dự đoán. IDSW và Frag là số đếm sự kiện.

## Theo sequence (v1)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1450 | 1431 | 86,10% (1431/1662) | 98,69% (1431/1450) | 18 | 57 |
| sequence_02 | 1079 | 987 | 987 | 91,47% (987/1079) | 100,00% (987/987) | 0 | 26 |
| sequence_03 | 1155 | 1006 | 869 | 75,24% (869/1155) | 86,38% (869/1006) | 12 | 33 |
| sequence_04 | 1422 | 1125 | 1110 | 78,06% (1110/1422) | 98,67% (1110/1125) | 10 | 50 |
| sequence_05 | 1498 | 1301 | 1286 | 85,85% (1286/1498) | 98,85% (1286/1301) | 9 | 41 |

## Theo sequence (v2)

| Sequence | Số hộp nhãn | Số hộp dự đoán | TP | Recall | Precision | IDSW | Frag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sequence_01 | 1662 | 1378 | 1350 | 81,23% (1350/1662) | 97,97% (1350/1378) | 25 | 62 |
| sequence_02 | 1079 | 941 | 931 | 86,28% (931/1079) | 98,94% (931/941) | 11 | 32 |
| sequence_03 | 1155 | 969 | 825 | 71,43% (825/1155) | 85,14% (825/969) | 22 | 34 |
| sequence_04 | 1422 | 1099 | 1071 | 75,32% (1071/1422) | 97,45% (1071/1099) | 20 | 54 |
| sequence_05 | 1498 | 1286 | 1261 | 84,18% (1261/1498) | 98,06% (1261/1286) | 16 | 43 |

## Giao thức đã kiểm

- Ngưỡng IoU: 0,3 BEV.
- Cách khớp: tham lam theo cặp IoU cao nhất trước.
- Có xét class không: không; khớp không xét class.
- Cách gộp sequence: cộng tử số và mẫu số 5 sequence rồi mới chia.
- Số đo khớp công bố mà không cần phép thử thay đổi. Chênh lệch chỉ do làm tròn.
