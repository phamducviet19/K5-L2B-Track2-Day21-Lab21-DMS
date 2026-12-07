# Phân công công việc — Day 21 DMS Lab (Gói `day21-g03`)

> **Thông tin chung của gói `day21-g03`**
> * `driver_id` (thuộc tính cố định trên track `face_state` của cả 3 video): **`drv-g03`**
> * `role`: **`driver`**
> * `face_uid` trên box `face` của ảnh landmark: **`<clip_id>-drv`** (ảnh tổng hợp: `g03-c1-drv` / `g03-c2-drv` / `g03-c3-drv`; ảnh thật LaPa: `g03-c1r-drv` / `g03-c2r-drv` / `g03-c3r-drv`).
> * Guideline bắt buộc: **`dms-lab-v1.1`** (xem `STUDENT_LAB.md` mục 4).
> * **Lưu ý bảo mật:** Repo fork là **public**. Tuyệt đối **không** commit `data/`, `.env`, ảnh/video hay `day21-g03-package.zip`. Khi gửi ZIP export cho người làm Data, nhớ xóa tên thật/email trong thẻ `<owner>`/`<assignee>` của `annotations.xml`. Trong `submission/README.md` khi chốt nộp bài, dùng mã thành viên `A, B, C, D, E` (theo `SUBMISSION.md`).

---

## 1. Bảng phân công 5 thành viên

| Mã | Thành viên | Vai trò chính | Clip / Task phụ trách | Lệnh tạo task trên máy cá nhân |
|---|---|---|---|---|
| **A** | **Phạm Đức Việt** | Annotator `c1` + Phân xử bất đồng | Video `g03-c1.mp4` (`fatigue`) + 4 ảnh landmark (`c1` & `c1r`) | `python -m dms_lab create-tasks --clips c1 --apply` |
| **B** | **Nguyễn Thái Đức** | Annotator `c2` + Ghi chú ca khó `c2` | Video `g03-c2.mp4` (`distraction`, `simulated_gray`) + 4 ảnh landmark (`c2` & `c2r`) | `python -m dms_lab create-tasks --clips c2 --apply` |
| **C** | **Trần Trọng Hoàng Vũ** | Annotator `c3` + Hỗ trợ phiếu QC | Video `g03-c3.mp4` (`occlusion`) + 4 ảnh landmark (`c3` & `c3r`) | `python -m dms_lab create-tasks --clips c3 --apply` |
| **D** | **Phan Hải Đăng** | **Annotator độc lập (`c1-r2`)** + Phân xử | Video `g03-c1.mp4` + 3 ảnh tổng hợp `c1` (đuôi `-r2`, **KHÔNG xem bài của A trước khi xong!**) | `python -m dms_lab create-tasks --clips c1 --replica 2 --apply` |
| **E** | **Nguyễn Anh Tùng** | **Data Engineer + Reviewer/QC + Báo cáo** | Gom ZIP, `normalize`, `check`, `compare`, `qc`, viết `report.md` & `submission/README.md`, gom `submission/` & gắn tag nộp | Không tạo task gán nhãn (chỉ cần giải nén gói `g03`, chạy `prepare` và `preflight --cvat off`) |

---

## 2. Chi tiết công việc từng thành viên

### A · Phạm Đức Việt — Annotator `c1` + Phân xử
1. Chạy dry-run trước rồi mới `--apply`:
   ```powershell
   python -m dms_lab create-tasks --clips c1
   python -m dms_lab create-tasks --clips c1 --apply
   ```
2. Gán nhãn 2 task trên CVAT local:
   * `day21-g03-state-g03-c1`: 1 track `face_state` (`role=driver`, `driver_id=drv-g03`), 480 frame (`0–479`).
   * `day21-g03-landmark-g03-c1`: 3 ảnh tổng hợp (`face_uid=g03-c1-drv`) + 1 ảnh thật LaPa `g03-c1r_lapa_8604096936_0.jpg` (`face_uid=g03-c1r-drv`, chỉ gán **1 mặt** gần tâm `(740, 800)`, bề rộng mặt ~460 px).
3. Xuất lần 1 (`before`), tự chạy `normalize`/`check`, làm sạch `<owner>`/`<assignee>` trong ZIP rồi gửi **2 file ZIP** cho **E (Nguyễn Anh Tùng)**.
4. Nhận danh sách flag từ **E** → sửa lỗi thật trên CVAT → Save → xuất `exports/after` (làm sạch ZIP) gửi lại **E**.
5. Sau khi có `qc/agreement.json`, họp nhanh với **D** và **E** để phân xử bất đồng trên `c1` và gửi ghi chú ca khó `c1` cho **E**.

### B · Nguyễn Thái Đức — Annotator `c2` + Ghi chú ca khó
1. Chạy dry-run rồi `--apply`:
   ```powershell
   python -m dms_lab create-tasks --clips c2
   python -m dms_lab create-tasks --clips c2 --apply
   ```
2. Gán nhãn 2 task trên CVAT local:
   * `day21-g03-state-g03-c2`: 1 track `face_state` (`role=driver`, `driver_id=drv-g03`), 480 frame (`0–479`).
   * `day21-g03-landmark-g03-c2`: 3 ảnh tổng hợp (`face_uid=g03-c2-drv`) + 1 ảnh thật LaPa `g03-c2r_lapa_11895262983_1.jpg` (`face_uid=g03-c2r-drv`, chỉ gán **1 mặt** gần tâm `(370, 442)`, bề rộng mặt ~286 px).
3. Xuất `exports/before`, tự kiểm, làm sạch `<owner>`/`<assignee>` trong ZIP và gửi **2 file ZIP** cho **E**.
4. Sửa lỗi thật theo review của **E** → Save → xuất `exports/after` (làm sạch ZIP) gửi lại **E**.
5. Tổng hợp các ca khó trên `c2` (nhất là ảnh bị che khuất và `simulated_gray`) gửi **E** đưa vào `submission/report.md`.

### C · Trần Trọng Hoàng Vũ — Annotator `c3` + Hỗ trợ phiếu QC
1. Chạy dry-run rồi `--apply`:
   ```powershell
   python -m dms_lab create-tasks --clips c3
   python -m dms_lab create-tasks --clips c3 --apply
   ```
2. Gán nhãn 2 task trên CVAT local:
   * `day21-g03-state-g03-c3`: 1 track `face_state` (`role=driver`, `driver_id=drv-g03`), 480 frame (`0–479`).
   * `day21-g03-landmark-g03-c3`: 3 ảnh tổng hợp (`face_uid=g03-c3-drv`) + 1 ảnh thật LaPa `g03-c3r_lapa_6590115311_3.jpg` (`face_uid=g03-c3r-drv`, chỉ gán **1 mặt** gần tâm `(296, 393)`, bề rộng mặt ~247 px).
3. Xuất `exports/before`, tự kiểm, làm sạch `<owner>`/`<assignee>` trong ZIP và gửi **2 file ZIP** cho **E**.
4. Sửa lỗi thật theo review của **E** → Save → xuất `exports/after` (làm sạch ZIP) gửi lại **E**.
5. Hỗ trợ **E** điền phiếu `qc/qc_form.csv` (các mục A1–A8, B1–B7 cho từng clip) và đối chiếu danh sách tệp trong `submission/` trước khi nộp.

### D · Phan Hải Đăng — Annotator độc lập (`c1-r2`) + Phân xử
1. Chạy dry-run rồi `--apply`:
   ```powershell
   python -m dms_lab create-tasks --clips c1 --replica 2
   python -m dms_lab create-tasks --clips c1 --replica 2 --apply
   ```
2. Gán **độc lập hoàn toàn** (không xem nhãn và không trao đổi đáp án với **A** cho tới khi cả hai xuất xong):
   * `day21-g03-state-g03-c1-r2`: 1 track `face_state` (`role=driver`, `driver_id=drv-g03`), 480 frame.
   * `day21-g03-landmark-g03-c1-r2`: 3 ảnh tổng hợp của `c1` (`face_uid=g03-c1-drv`, bản `-r2` không có ảnh thật LaPa).
3. Xuất 2 ZIP overlap, làm sạch `<owner>`/`<assignee>` rồi gửi **E**:
   ```powershell
   python -m dms_lab export --replica 2 --out exports/overlap
   ```
4. Sau khi **E** chạy `compare --intersect`, cùng **A** và **E** phân xử các điểm bất đồng trên `c1`, đồng thời hỗ trợ **E** review chéo flag của `c2` và `c3`.

### E · Nguyễn Anh Tùng — Data Engineer + Reviewer/QC + Báo cáo
1. **Giờ 1 (trong lúc A, B, C, D gán nhãn):**
   * Giải nén `day21-g03-package.zip`, cài `.venv` + FFmpeg, chạy `prepare` & `preflight --cvat off`.
   * Chạy thử `fixtures/public/` để nắm trước các loại flag trong `report.html`.
   * Chuẩn bị sẵn khung `submission/README.md`, `submission/report.md`, `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml`.
2. **Vòng `before` (1:15–1:35):**
   * Nhận đủ **6 ZIP** từ A, B, C vào `exports/before/` (kiểm tra đã xóa tên thật/email trong `annotations.xml` và không chứa ảnh).
   * Chạy:
     ```powershell
     python -m dms_lab normalize --input exports/before --out work/before
     python -m dms_lab check --input work/before --out reports/before
     ```
   * Mở `reports/before/report.html`, tạo `qc/review_log.csv` từ `reports/before/issues.csv`, phân tích từng flag (tối thiểu 3 flag khác nhau đủ `status`, `decision`, `evidence_ref`) và báo lại `clip_id` + frame/tên ảnh cho A, B, C sửa.
3. **Vòng `after` & `overlap` (2:00–2:35):**
   * Nhận **6 ZIP mới** vào `exports/after/` → chạy `normalize` + `check` ra `work/after` và `reports/after`.
   * Nhận **2 ZIP `-r2`** từ **D** vào `exports/overlap/` → chạy:
     ```powershell
     python -m dms_lab normalize --input exports/overlap --out work/overlap
     python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
     ```
   * Cùng A & D phân xử bất đồng trên `c1`.
   * Lập `qc/qc_input_before.yaml` & `qc/qc_input_after.yaml` (**tính mẫu số riêng cho từng tầng** `A_state_frames`, `A_landmark_points`, `B_events`), rồi chạy:
     ```powershell
     python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
     python -m dms_lab qc --form-template qc/qc_form.csv
     ```
4. **Hoàn thiện báo cáo & nộp bài (2:35–3:00):**
   * Hoàn thiện `submission/report.md` (1–2 trang) và `submission/README.md` (lệnh tái lập, phiên bản CVAT/toolkit/guideline, bảng đóng góp).
   * Gom toàn bộ tệp vào **`submission/`** (số ít — không phải `submissions/`) theo `SUBMISSION.md`, kiểm tra `git diff --cached --name-only`, commit, push, gắn tag `day21-submission` và nộp link fork lên LMS trước **23:59**.

---

## 3. Lịch mốc đồng bộ cả nhóm

| Mốc | Việc cần hoàn tất | Người chịu trách nhiệm |
|---|---|---|
| **0:00–0:15** | Cài `.venv`, FFmpeg, CVAT, chạy `prepare` & `preflight --cvat on`, làm nháp E1–E4 | Cả 5 người (E chỉ cần `--cvat off`) |
| **0:15–1:15** | Gán xong lần 1 trên CVAT và bấm Save | A (`c1`), B (`c2`), C (`c3`), D (`c1-r2`) · E chuẩn bị pipeline & template |
| **1:15–1:35** | Xuất `before`, làm sạch ZIP, gửi E chạy `normalize` + `check` | A, B, C → E |
| **1:35–2:15** | Review flag (`qc/review_log.csv`), sửa lỗi thật trên CVAT, xuất `after` → E chạy lại | E → A, B, C → E |
| **2:15–2:35** | D gửi 2 ZIP `overlap` → E chạy `compare --intersect`, phân xử `c1`, chạy `qc` & điền `qc_form.csv` | D, A, C, E |
| **2:35–3:00** | Chốt `report.md`, `README.md`, gom `submission/`, commit, push, gắn tag `day21-submission` | E chủ trì, cả nhóm duyệt |

---

## 4. Nhắc nhanh 5 lỗi dễ mất điểm nhất khi gán nhãn

1. **Video `face_state`:** Chỉ dùng **1 track** duy nhất suốt clip (`role=driver`, `driver_id=drv-g03`). Trái/phải tính **theo ảnh**.
2. **Ngưỡng sự kiện (30 fps):** `eyes_closed` **≥ 16 frame** (15 frame chưa đủ!), `yawn` **≥ 30 frame**, `phone` **≥ 30 frame**. Đặt `true` tại `start` và **`false` tại `end + 1`**.
3. **Gộp `eye`:** 1 mắt `closed` + 1 mắt `open`/`half` → `eye=unknown` + `review_reason=asymmetric` + tích `can_review`.
4. **Landmark 50 điểm:** 1 box `face` + 7 cụm skeleton phải **gộp chung 1 group (`group_id`)**. Không xóa điểm, không đặt `(0,0)` — khuất còn ước lượng được thì `occluded`, mất căn cứ/ngoài ảnh thì `outside` + ghi `visibility_reason`.
5. **Xuất ZIP:** Luôn dùng `python -m dms_lab export` (hoặc tắt **Save images** nếu xuất bằng UI) và **xóa tên thật/email** trong `<owner>`/`<assignee>` của `annotations.xml` trước khi gửi.
