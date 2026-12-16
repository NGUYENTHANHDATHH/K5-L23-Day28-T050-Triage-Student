# Báo cáo cá nhân · Day 28

- MSSV: `2A202603309`
- Họ và tên: Nguyễn Hải Nam
- Mã nhóm và vai trò: `NHOM_D28` · `P2` (Trưởng phân loại)

## Việc đã thực hiện

- Phụ trách chặng T4 (phân loại 40 episode lỗi của bản `v2` theo mã nhóm `NHOM_D28`, ngưỡng BEV IoU ≥ 0,3).
- Xuất và đồng bộ mẫu cố định 40/1009 episode tại [`ket-qua/sample40.json`](../../ket-qua/sample40.json) (lưu bản sao bàn giao tại [`team-pack/P2/sample40.json`](../../team-pack/P2/sample40.json)).
- Hoàn thiện phân loại nguyên nhân gốc và nâng cấp lập luận bằng chứng có số liệu, kèm giả thuyết cạnh tranh và phép đo phân biệt cho đủ 40/40 episode tại [`ket-qua/triage.json`](../../ket-qua/triage.json) (bản sao bàn giao tại [`team-pack/P2/triage.json`](../../team-pack/P2/triage.json)).
- Cập nhật thông tin thành viên `P2` trong [`TEAM.md`](../../TEAM.md).

## Kiểm chứng và điều đã học

- **Kết quả đã kiểm:** Đủ 40/40 episode không trùng lặp và khớp đúng danh sách trong `sample40.json`; 40/40 mục đều có số đo trong `evidence` (phân bố: `MDL` 17/40, `SNS` 11/40, `LBL` 7/40, `PRC` 5/40). Đã kiểm định dạng JSON và chạy bộ kiểm thử đơn vị của `evalkit`.
- **Điều đã học:** Không được gán nguyên nhân gốc hàng loạt theo loại lỗi (`id`, `size`, `cls`, `miss`, `fp`) hay theo một chỉ số đơn lẻ; cần kết hợp số điểm LiDAR, khoảng cách, IoU, bước nhảy nhãn và khoảng đứt dữ liệu (`gap`), đồng thời nêu rõ giả thuyết cạnh tranh cùng phép đo phân biệt khi bằng chứng chưa tách bạch hoàn toàn.
