# P2 - Trưởng phân loại

Phụ trách T4. Bàn giao mẫu cố định và 40 nhãn nguyên nhân gốc cho mã nhóm `NHOM_D28`.

- `ket-qua/sample40.json` (bản sao lưu tại `team-pack/P2/sample40.json`): mẫu v2 cố định 40/1009 episode theo mã `NHOM_D28`.
- `ket-qua/triage.json` (bản sao lưu tại `team-pack/P2/triage.json`): đủ 40/40 episode (`MDL` 17, `SNS` 11, `LBL` 7, `PRC` 5), mọi `evidence` đều có số đo thực nghiệm, lập luận nguyên nhân gốc, giả thuyết cạnh tranh và phép đo phân biệt khi có nhiều giả thuyết cùng khớp.

Quy tắc phân loại áp dụng: lỗi cấu trúc `cls/size/yaw` nghiêng `LBL` (riêng các ca `area jump 0.00` hoặc `1 frame` có ghi kèm giả thuyết `MDL`/`SNS`); gần `data gap` giữ `PRC`; `0` điểm LiDAR hoặc tầm xa `> 40 m` nghiêng `SNS`; phần còn lại có điểm dày và IoU cao nghiêng `MDL`.
