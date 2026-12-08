# Báo cáo Day 21 DMS Lab — Nhóm g03

## 1. Phạm vi và quy trình

Nhóm gán ba clip 16 giây `g03-c1`, `g03-c2`, `g03-c3` (480 frame/clip,
30 fps) và 12 ảnh landmark theo guideline `dms-lab-v1.1`. Mỗi ảnh có một face
box, 7 skeleton và 50 point. Bản `g03-c1-r2` được D gán độc lập, không xem bản
A trước khi export, để đo đồng thuận.

Quy trình là: export annotations-only → làm sạch metadata → normalize → check
→ review bằng video/ảnh và guideline → sửa trên CVAT → export after → chạy lại
từ đầu. `qc/review_log.csv` có 30 dòng review: 28 lỗi đã sửa và 2 flag được
xác nhận là false positive/review hợp lệ; không còn dòng confirmed hoặc
unresolved.

## 2. Các ca khó và cách xử lý

- **c1 — fatigue:** đoạn 188–193 có hai mắt bất đối xứng nên dùng
  `eye=unknown`, reason `asymmetric`, `can_review=true`. Mắt đóng 466–479 chạm
  biên cuối clip, chỉ 14 frame, được giữ dưới dạng partial pending với reason
  `partial_event` thay vì positive thông thường.
- **c2 — distraction, simulated gray:** phone event đúng 30 frame. Bản before
  giữ nhầm eye=closed từ 106–349; reviewer đối chiếu video và yêu cầu sửa
  keyframe mắt, không bật event dựa trên state sai. Modality được giữ là
  `simulated_gray`, không gọi là NIR.
- **c3 — occlusion:** yawn đúng ở 55–84; hai đoạn mắt đóng 8 và 15 frame không
  đủ ngưỡng 16; kính râm dùng point `outside` + reason `sunglasses`; khẩu trang
  dùng point môi `outside` + reason `mask`; tay che mắt nhưng còn căn cứ ước
  lượng dùng `occluded` + reason `hand`. Đoạn 472–479 là partial pending.
- **Ảnh LaPa:** chỉ gán mặt được chỉ định, không đưa ảnh vào bài nộp. Các lỗi
  group ở before được sửa bằng cách group face box và đủ 7 skeleton. Nhóm không
  tra nhãn gốc LaPa.

## 3. Kết quả trước và sau review

Mẫu số của từng tầng được giữ riêng. State error được khử trùng lặp theo frame.
Ở before, `BAD_GROUP` làm toàn bộ 50 point của face không truy vết được, nên
12 face tương ứng 600 point lỗi ở tầng landmark.

| Tầng | Mẫu số before | Lỗi xác nhận before | Tỷ lệ before | Mẫu số after | Lỗi after | Tỷ lệ after |
|---|---:|---:|---:|---:|---:|---:|
| State frames | 1.440 | 401 | 27,85% | 1.440 | 0 | 0% |
| Landmark points | 600 | 600 | 100% | 600 | 0 | 0% |
| Events | 6 | 3 | 50% | 5 | 0 | 0% |

Before có 23 flag tự động (17 error, 6 review). Khi các lỗi cấu trúc được sửa,
checker nhìn sâu hơn và tạo thêm các review request về visibility/missing point;
tất cả đều được ghi vào review log thay vì bỏ qua. After còn 3 review flag,
đều đã được người review xác nhận hợp lệ: hai partial event và một cụm mắt
occluded bởi tay.

## 4. Đồng thuận và phân xử c1

Phép `compare --intersect` chỉ đo phần chung: 480 state frame, các event có thể
đánh giá và 3 ảnh tổng hợp (150 point); ảnh thật c1r không thuộc bản r2.

- State: 0 frame khác biệt, frame error rate `0`.
- Event: TP=1, FP=0, FN=0, F1=`1.0`; partial pending bị loại khỏi mẫu số.
- Landmark: 150/150 point trong dung sai, point error rate `0`,
  NME≈`0.00647`.

Đây là agreement giữa annotator, không phải accuracy/gold. A, D và E phân xử
theo guideline; khác biệt partial event ở bản before của A đã được sửa trước
phép so sánh chính thức.

## 5. Quyết định QC

QC before là **Rework (batch)** vì cả ba tầng vượt 10%. Sau sửa, mọi tầng có
tỷ lệ lỗi xác nhận 0%, coverage đủ, quyền dữ liệu rõ, guideline cố định, overlap
đã phân xử và review hoàn tất. Quyết định cuối là **Release** cho mẫu lab đã
kiểm. Không còn lỗi nghiêm trọng hoặc unresolved.

## 6. Hạn chế

- Ba clip chỉ dài 16 giây và phần lớn media là tổng hợp, chưa đại diện đầy đủ
  cho cabin, camera, ánh sáng và nhân khẩu học thực tế.
- Ảnh LaPa không phải ảnh cabin và không có ground truth visibility từng point.
- Checker chỉ phát flag cấu trúc/nhất quán; accuracy với gold không được đánh
  giá trong repo học viên.
- Agreement cao trên một clip overlap nhỏ không chứng minh khả năng khái quát.
- Partial event ở biên clip không cho biết sự kiện kéo dài bao lâu ngoài clip.
