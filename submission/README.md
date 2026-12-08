# Day 21 DMS Lab — Nhóm g03

## Phiên bản

- CVAT Community: `2.75.0` (CVAT local của từng annotator)
- `dms_lab`: `1.1.0`
- Guideline: `dms-lab-v1.1`
- Python dùng để tổng hợp/QC: `3.12.11`

## Cách tái lập kết quả

Chạy từ thư mục gốc repo. Các thư mục `/tmp` dưới đây giúp giữ artifacts nộp
bài ở chế độ chỉ đọc.

```bash
RUN_ROOT=$(mktemp -d /tmp/day21-g03-repro.XXXXXX)
python -m dms_lab normalize --input submission/exports/before --out "$RUN_ROOT/before" --manifest submission/manifest
python -m dms_lab check --input "$RUN_ROOT/before" --out "$RUN_ROOT/report-before"

python -m dms_lab normalize --input submission/exports/after --out "$RUN_ROOT/after" --manifest submission/manifest
python -m dms_lab check --input "$RUN_ROOT/after" --out "$RUN_ROOT/report-after"

python -m dms_lab normalize --input submission/exports/overlap --out "$RUN_ROOT/overlap" --manifest submission/manifest
python -m dms_lab compare --ref "$RUN_ROOT/after" --pred "$RUN_ROOT/overlap" --intersect --out "$RUN_ROOT/agreement.json"

python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out "$RUN_ROOT/qc-summary.json"
```

Kết quả mong đợi:

- Before: 23 flag tự động, sau review dẫn tới `Rework (batch)`.
- After: 0 blocker, 0 error và 3 review flag đã được xác nhận hợp lệ.
- Agreement c1: state frame error rate `0`, event F1 `1.0`, landmark
  `150/150` point trong dung sai.
- QC after: `Release` trên mẫu đã kiểm.

## Quyết định QC

- Quyết định cuối: **Release**.
- Mọi tầng after có tỷ lệ lỗi xác nhận `0%`; không còn issue `confirmed` hoặc
  `unresolved`; permission, coverage, guideline và phân xử overlap đều đạt.
- Ba review flag còn lại là hai partial event chạm biên cuối clip và một cụm
  mắt bị tay che nhưng còn căn cứ ước lượng (`occluded`, reason `hand`).
- Release chỉ áp dụng cho mẫu lab đã kiểm, không phải tuyên bố sản phẩm hay
  Euro NCAP.

## Đóng góp

| Mã | Họ tên | MSSV | Vai trò | Đóng góp |
|---|---|---|---|---|
| A | Phạm Đức Việt | 2A202603265 | Annotator c1 | Gán state/landmark c1, sửa flag và tham gia phân xử c1. |
| B | Nguyễn Thái Đức | 2A202603293 | Annotator c2 | Gán state/landmark c2, sửa state mắt và group landmark. |
| C | Trần Trọng Hoàng Vũ | 2A202603261 | Annotator c3 | Gán ca occlusion, sửa event/visibility/group và hỗ trợ phiếu QC. |
| D | Phan Hải Đăng | 2A202603229 | Annotator độc lập c1-r2 | Gán độc lập overlap và tham gia phân xử c1. |
| E | Trần Anh Tùng | 2A202603280 | Data Engineer, Reviewer/QC, Report | Làm sạch ZIP, normalize/check/compare/QC, review flag và tổng hợp bài nộp. |
