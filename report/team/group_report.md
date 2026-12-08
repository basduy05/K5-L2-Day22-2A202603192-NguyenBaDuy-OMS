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

Điền số từ `reports/before/summary.json`, `reports/after/summary.json` hoặc `reports/compare/compare.json`. Đếm ảnh OMS và Pose trong từng XML; `n_images` của checker là số ảnh duy nhất sau khi chuẩn hóa chung.

Mốc tham khảo từ prelabel phát kèm gói gồm 10 ảnh, 19 box, 3 `ERROR` và 1 `REVIEW`. Cột `Before` bên dưới lấy từ lần export đầu của nhóm trên toàn bộ task chính.

| Chỉ số | Before | After |
|---|---:|---:|
| Số ảnh OMS trong `oms.xml` | | |
| Số ảnh Pose trong `pose.xml` | | |
| Số box (`n_boxes`) | | |
| Số skeleton (`n_poses`) | | |
| Lỗi schema/hình học (`n_error`) | | |
| Cảnh báo cần review (`n_review`) | | |

| JPEG đúng ca, loại nhãn, seat/UID nếu có | Before và lượt độc lập | Căn cứ trên ảnh và người chốt | After / trạng thái review |
|---|---|---|---|
| | | | |

- Đối chiếu lượt hai — [Điền số ảnh OMS và Pose đã đối chiếu, điểm đồng thuận và bất đồng đáng kể. Nếu log chỉ có header, ghi kết quả trên toàn bộ mẫu gán đôi.]
- Ca Pose chưa đủ scope — [Điền JPEG, seat/người, số điểm visible, mốc đầu và lý do xử lý. Nếu sau khi kiểm đủ 8 ảnh không có ca như vậy, ghi kết quả đã kiểm.]

## QC và quyết định bàn giao

- Bằng chứng — [Phiếu QC 8 mục](../../qc/qc_form.csv) · [Review log](../../qc/review_log.csv)
- Vấn đề còn mở và người phụ trách — [Điền theo kết quả QC và log sau khi soát ảnh.]
- Quyết định nhóm đề xuất — [Điền Release, Hold hoặc Rework sau review.]
- Căn cứ — [Tóm tắt kết quả trên ảnh, phạm vi hai lượt, trường hợp trẻ/belt/Pose và kết quả checker. Với Hold hoặc Rework, ghi phần cần làm lại và điều kiện kiểm lại.]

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

Nguồn soạn thảo gồm đề bài, guideline, rubric và mã checker của starter. Codex hỗ trợ lập kế hoạch và chuẩn bị biểu mẫu. Nhóm ghi thêm nguồn và mã ngoài nếu có dùng, đồng thời chịu trách nhiệm xác nhận các nhãn và bằng chứng thực tế. [Quy tắc lab](../../RULES.md)
