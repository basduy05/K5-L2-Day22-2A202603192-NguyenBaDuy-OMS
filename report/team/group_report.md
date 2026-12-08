# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm dùng camera hàng sau của Renault Zoe trong SVIRO, ảnh RGB tổng hợp, giấy phép CC BY-NC-SA 4.0. Seat map `zoe_rear_v1` có S3 bên trái ảnh, S4 giữa và S5 bên phải. Xác định seat từ vị trí hông trên bệ ghế. S1 và S2 thuộc hàng trước, nằm ngoài phạm vi camera. [Seat map](../../config/seat_maps/zoe_rear.json) · [Dữ liệu và giấy phép](../../docs/DATA_USAGE.md)

| Thông tin | Giá trị |
|---|---|
| Level, ca, mã gói đã dùng | L2 theo tên repo, ca sáng theo gói `class-a-student.zip` (`class-a`). |
| Phạm vi OMS theo đề | 20 ảnh, gồm `w01`–`w10` vẽ mới và `w11`–`w20` sửa prelabel. |
| Phạm vi Pose theo đề | `w01`, `w03`, `w04`, `w05`, `w08`, `w09`, `w13`, `w20`. |
| Phạm vi gán độc lập theo đề | OMS `w08`, `w11`, `w13`, `w15`, `w17`. Pose `w08`, `w13`, `w20`. |
| Manifest gói nộp | [Manifest gói `class-a`](../../qc/pack_manifest.jsonl). `install-pack` đã kiểm SHA-256 của 20 JPEG `d22_wa01.jpg`–`d22_wa20.jpg`. Tất cả ảnh có kích thước 960 × 640. |

## Before/after và ca khó

Số liệu trích trực tiếp từ `reports/before/summary.json`, `reports/after/summary.json` và `reports/compare/compare.json`. Đếm ảnh OMS và Pose trực tiếp trong từng XML xuất từ CVAT (`CVAT for images 1.1`).

Mốc tham khảo từ prelabel phát kèm gói (`work_noisy.xml`) gồm 10 ảnh, 19 box, 3 `ERROR` và 1 `REVIEW`. Cột `Before` bên dưới là lần export đầu tiên của nhóm trên toàn bộ task chính sau khi gán mới `w01`–`w10` và sửa prelabel `w11`–`w20`.

| Chỉ số | Before | After |
|---|---:|---:|
| Số ảnh OMS trong `oms.xml` | 20 | 20 |
| Số ảnh Pose trong `pose.xml` | 8 | 8 |
| Số box (`n_boxes`) | 38 | 38 |
| Số skeleton (`n_poses`) | 8 | 8 |
| Lỗi schema/hình học (`n_error`) | 0 | 0 |
| Cảnh báo cần review (`n_review`) | 7 (3 `R_CHILD_REVIEW_FLAG`, 4 `R_PENDING`) | 7 (0 `R_CHILD_REVIEW_FLAG`, 7 `R_PENDING`) |

| JPEG đúng ca, loại nhãn, seat/UID nếu có | Before và lượt độc lập | Căn cứ trên ảnh và người chốt | After / trạng thái review |
|---|---|---|---|
| `d22_wa12.jpg`, OMS, `item` bên phải ảnh (`x=552..800`) | Bản chính trước review đổi lớp từ `person` sang `item` nhưng `seat` bị về mặc định `S3`. | Vật nằm hoàn toàn bên phải ảnh thuộc vùng ghế `S5` theo `zoe_rear_v1`. Nguyễn Bá Duy chốt. | Đã sửa `seat=S5` ở `after` (`fixed` trong `review_log.csv`). |
| `d22_wa13.jpg` (`a227a59d85cedf62-b3`) & `d22_wa15.jpg` (`74ee075b719f8332-b1`), OMS, `person` `child` | Bản chính của Cường để `can_review=false` (`R_CHILD_REVIEW_FLAG`); bản độc lập của Hùng bật `can_review=true`. | Trẻ ngồi trong `child_seat` ở `S3` (`w13`) và `S5` (`w15`), cần bật `can_review=true` theo guideline. Nguyễn Bá Duy chốt. | Đã bật `can_review=true` ở `after`, hết `R_CHILD_REVIEW_FLAG` (`fixed`). |
| `d22_wa04.jpg`, OMS, `person` `S3` (`7fceb871ac636a18-b2`) | Bản chính trước review để `can_review=false` (`R_CHILD_REVIEW_FLAG`). | Xác nhận trẻ ngồi `child_seat` ở `S3`. Phạm Mạnh Hùng chốt. | Đã bật `can_review=true` ở `after` (`fixed`). |
| `d22_wa03.jpg`, Pose, `person` bên phải ảnh | Bản chính trước review đặt nhầm `seat=S3` cho skeleton người bên phải. | Người đủ scope Pose ngồi bên phải ảnh khớp box OMS `S5`. Nguyễn Đức Cường chốt. | Đã sửa `seat=S5` ở `after` (`fixed`). |
| `d22_wa08.jpg`, OMS (`2e0451039b057f52-b2`) & Pose | OMS Hùng chính và Duy độc lập đồng thuận 100% (3 box); Pose Cường chính và Duy độc lập đồng thuận số người và ghế (`S3`, `S5`), chỉ khác 2–3 điểm bị che (`outside` vs `occluded`). | Hoàng Nhật Anh chốt OMS `w08`; Phạm Mạnh Hùng chốt Pose `w08`. | Giữ nguyên bản chính (`ignored`), cờ `R_PENDING` hợp lệ cho trẻ `S3`. |

- Đối chiếu lượt hai — Đã đối chiếu đủ **5 ảnh OMS độc lập** (`w08`, `w11`, `w13`, `w15`, `w17`) và **3 ảnh Pose độc lập** (`w08`, `w13`, `w20`). Trên cả 5 ảnh OMS, hai lượt đồng thuận 100% về số đối tượng, lớp, `seat`, `age` và `belt`; 2 bất đồng thuộc tính `can_review` ở `w13`, `w15` đã sửa sang `true` ở `after`, còn chênh cờ `occluded` trên `child_seat` ở `w17` đã xem ảnh và ghi nhận trong `review_log.csv`. Trên cả 3 ảnh Pose, hai lượt đồng thuận 100% về số người đủ scope và `seat`, chỉ khác nhỏ ở trạng thái 1–3 điểm bị che khuất (`outside` so với `occluded`).
- Ca Pose chưa đủ scope — Đã kiểm toàn bộ người trên đủ 8 ảnh Pose:
  - `d22_wa03.jpg`: người ở ghế `S3` bị che khuất nặng, không đủ điều kiện scope Pose (không đủ 6 điểm visible / mốc đầu) nên chỉ gán 1 skeleton cho người ở `S5` (12 visible).
  - `d22_wa05.jpg`: chỉ có `child_seat` trống, không có `person` nên 0 skeleton (vẫn giữ thẻ `<image>` trong `pose.xml`).
  - `d22_wa09.jpg`: người ở `S5` có 7 điểm visible và đủ mốc đầu nên đạt ngưỡng ≥ 6 visible và đã gán đủ 17 điểm (7 visible, 10 outside).

## QC và quyết định bàn giao

- Bằng chứng — [Phiếu QC 8 mục](../../qc/qc_form.csv) · [Review log](../../qc/review_log.csv)
- Vấn đề còn mở và người phụ trách — Không còn lỗi `ERROR` hay `R_CHILD_REVIEW_FLAG` mở. Toàn bộ 7 cảnh báo `R_PENDING` ở bản `after` tương ứng đúng 7 box `age=child` (`w04`, `w08`, `w13`, `w15`, `w17`, `w18`, `w20`) đã được reviewer xác nhận giữ `can_review=true` trong `review_log.csv`.
- Quyết định nhóm đề xuất — **Release**
- Căn cứ — Toàn bộ 20 ảnh OMS (38 box: 19 `person`, 15 `child_seat`, 4 `item`) và 8 ảnh Pose (8 skeleton 17 điểm) đều đã được gán, kiểm chéo 100%, đối chiếu đủ 5 ảnh OMS + 3 ảnh Pose độc lập và sửa dứt điểm 5 lỗi phát hiện ở CP3 (`w03` Pose seat, `w04`/`w13`/`w15` `can_review`, `w12` item seat). Checker bản `after` đạt `0 ERROR` (`--fail-on-confirmed-errors` pass), 8/8 mục QC đạt `yes` có bằng chứng và người kiểm, đã `strip-metadata` và qua `verify-submission`.

Rubric giao Coach đối chiếu OMS với gold riêng của ca để tính tỷ lệ lỗi box và độ chính xác thuộc tính. Báo cáo nhóm ghi số checker và bằng chứng review. [Rubric bàn giao](../../RUBRIC.md#release-hold-và-rework)

## Phân công và lệnh chạy lại

Cập nhật đóng góp thực tế trong [TEAM.md](../../TEAM.md) và [các báo cáo cá nhân](README.md). Dùng Python trong `.venv`, chạy từ gốc repo sau khi cài gói của đúng ca. [Hướng dẫn vận hành](../../docs/VAN_HANH_CVAT.md)

```powershell
$labPython = '.\.venv\Scripts\python.exe'
& $labPython -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
& $labPython -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
& $labPython -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
& $labPython -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
& $labPython -m oms_lab compare --before reports/before --after reports/after --out reports/compare
& $labPython -m oms_lab strip-metadata
& $labPython -m oms_lab verify-submission
```

Nguồn soạn thảo gồm đề bài, guideline, rubric và mã checker của starter. Trợ lý AI hỗ trợ tự động hóa thao tác CVAT API, chạy checker và tổng hợp biểu mẫu; các thành viên trực tiếp gán nhãn trên ảnh, đối chiếu và xác nhận toàn bộ nhãn và bằng chứng thực tế. [Quy tắc lab](../../RULES.md)
