# Thao tác CVAT và checker · Day 22 OMS

Dùng từ gốc repo trên PowerShell. Duy chạy các lệnh và export ở cấp task. Các thành viên làm trong job được giao, tự kiểm ảnh và ghi lại bằng chứng tại lúc review. [Kế hoạch nhóm](KE_HOACH_NHOM.md) · [Guideline nhãn](GUIDELINE.md)

## 1. Cài môi trường và gói đúng ca

```powershell
git --version
python --version
python -m venv .venv
$labPython = '.\.venv\Scripts\python.exe'
& $labPython -m pip install -r requirements.txt
& $labPython -m pytest -q
& $labPython -m oms_lab preflight --config config/lab.yaml
```

Nếu máy chỉ có launcher `py`, dùng `py -3 -m venv .venv`. Dòng gán `$labPython` cần chạy lại khi mở terminal mới. `preflight` kiểm môi trường và starter cục bộ. Kiểm quyền CVAT và gói ảnh ở các bước riêng bên dưới. [Cài đặt trong README](../README.md#cài-và-kiểm-tra)

Gói `class-a-student.zip` của ca sáng đã cài trên máy của Duy. Trên máy khác, giải nén ZIP **ngoài thư mục fork** và sửa `$labPack` thành đường dẫn thư mục thực tế chứa `data/`. [Lấy ảnh của lớp](../STUDENT_LAB.md#lấy-ảnh-của-lớp)

```powershell
$labPack = '..\class-a-student'
& $labPython -m oms_lab install-pack --pack $labPack
$workRows = Get-Content -Encoding utf8 qc/pack_manifest.jsonl | ForEach-Object { $_ | ConvertFrom-Json }
$workRows | Group-Object prelabel | Select-Object Count, Name
$workRows | Where-Object pose_required | Sort-Object file_name | Select-Object file_name
```

Đợi `installed 20 work images`. Kiểm 20 dòng, 10 ảnh `prelabel=none`, 10 ảnh `prelabel=noisy`, đúng tiền tố cả ca và đủ tên của 8 ảnh Pose. Giữ `qc/pack_manifest.jsonl` nguyên bản. Checker đọc `work/images.jsonl`; công cụ chuẩn hóa sẽ dùng tên ảnh để nối với manifest. Thư mục `data/prelabels/` và JPEG bài làm chỉ dùng cục bộ.

## 2. Tạo task và phân job

Trên máy Duy, chọn JPEG từ năm thư mục đã kiểm mã băm dưới `work/cvat_upload/`. Trên máy mới, dùng `data/images/` sau khi cài ZIP và chọn ảnh theo bảng. Giữ nguyên tên `d22_waNN.jpg`.

| Task | JPEG của `class-a` | Thư mục dưới `work/cvat_upload/` | Labels → Raw | Segment / overlap | Ai gán |
|---|---|---|---|---|---|
| OMS chính | `d22_wa01.jpg`–`d22_wa20.jpg` | `oms-main/` | [OMS labels](../config/cvat_oms_labels.json) | 5 / 0 | Nhật Anh, Hùng, Cường, Duy theo thứ tự 4 job |
| Pose chính | `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`, `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` | `pose-main/` | [Pose labels](../config/cvat_pose_labels.json) | 4 / 0 | Nhật Anh job 1, Cường job 2 |
| OMS độc lập · Duy | `d22_wa08.jpg` | `oms-independent-duy/` | OMS labels | 1 / 0 | Duy |
| OMS độc lập · Hùng | `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg` | `oms-independent-hung/` | OMS labels | 4 / 0 | Hùng |
| Pose độc lập · Duy | `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` | `pose-independent-duy/` | Pose labels | 3 / 0 | Duy |

1. Dùng workspace CVAT của lớp và tên task có mã ca, tên nhóm, loại nhãn và dấu hiệu nhận biết lượt độc lập. Duy hoặc Coach tạo task từ JPEG gốc, giữ thứ tự tăng dần theo tên và đọc lại khoảng ảnh của mỗi job. Nếu thứ tự khác, chỉnh task trước khi gán để đúng phạm vi.
2. Chỉ ở **OMS chính**, chọn **Actions → Upload annotations → CVAT 1.1**, tải `data/prelabels/work_noisy.xml` lên một lần trước khi giao gán. Mở `w11` kiểm box và thuộc tính. Mở `w01` kiểm ảnh vẫn trống. Giữ các task còn lại trống lúc bắt đầu.
3. Gán người theo bảng, dưới dạng **Shape**. Người gán thử mở job và lưu, người export thử quyền ở cấp task. Cấp quyền phù hợp cho reviewer để xem hai lượt sau khi đã chụp mốc `before`.
4. Khi đổi job hoặc thiết bị, xác nhận thao tác vừa lưu trên CVAT. Đầu CP3, chỉ người sửa được phân công thao tác trên mỗi job để tránh ghi đè. [Tạo task theo đề](../STUDENT_LAB.md#tạo-task-cvat)

## 3. Nhìn gì trên từng ảnh

| Bước | Kiểm trực tiếp |
|---|---|
| OMS · đối tượng | Quét trái → giữa → phải, rồi xem sàn và vùng che khuất. Đếm `person`, `child_seat`, `item`. Trẻ và người lớn bế trẻ đều cần được xem. Ghế trẻ em trống vẫn có box. |
| OMS · thuộc tính | Dùng hông và bệ ghế để chốt S3/S4/S5. Đổi mặc định `seat`, `age`, `belt`, `can_review` nếu sai. Box ôm phần thấy được. Kiểm cờ `occluded` và bằng chứng dây chéo vai–hông. |
| OMS · ảnh prelabel | Xem toàn ảnh trước, rồi đối chiếu từng shape có sẵn. Thêm đối tượng thiếu, sửa lớp, box và thuộc tính sai. Xóa box chỉ khi ảnh cho thấy box thừa. |
| Pose · scope | Với mỗi người, kiểm số điểm visible và mốc đầu. Đủ scope thì gán một skeleton. Thiếu căn cứ thì ghi ảnh, seat, số visible và mốc đầu, rồi chuyển review. |
| Pose · hoàn thiện | Mỗi skeleton có đúng 17 ID. Chẵn ở phải ảnh, lẻ từ 3 ở trái ảnh, mũi là 1. Đánh dấu occluded khi còn căn cứ, outside khi không suy được hoặc ra khung. Đối chiếu seat đúng người trong OMS sau khi mở cả hai lượt. |

## 4. Chụp mốc before, rồi mới review và export after

1. Lưu tất cả job. Duy export hai task chính bằng **Actions → Export task dataset → CVAT for images 1.1** ở cấp task. Tắt **Save images** nếu thấy tùy chọn. Giải nén `annotations.xml`, đặt lần lượt vào `exports/before/oms.xml` và `exports/before/pose.xml`. Tạo hai thư mục export nếu chưa có.
2. Duy và Hùng export các task độc lập tương ứng, có thể lưu vào `work/independent/` với tên phân biệt người và phạm vi, ví dụ `oms-duy-w08.xml`, `oms-hung-w11-w13-w15-w17.xml`, `pose-duy-w08-w13-w20.xml`. Đợi export của cả hai lượt rồi mới chuyển cho reviewer.
3. Reviewer đối chiếu ảnh gốc và ghi log. Giữ lại hai XML `before` đã chụp. Sửa trong task chính và kiểm lại trên cùng ảnh. Xuất task chính lần cuối vào `exports/after/oms.xml` và `exports/after/pose.xml`.
4. Từng file OMS chứa đủ 20 ảnh, từng file Pose chứa đúng 8 ảnh. Mỗi bản chỉ gồm ảnh đúng ca. XML tổng hợp cần phần tử ảnh kể cả khi một ảnh không có đối tượng đủ điều kiện. Nếu thiếu ảnh, kiểm tùy chọn export và phạm vi task với Coach. [Quy cách export](../STUDENT_LAB.md#tạo-task-cvat)

## 5. Chạy checker

Chạy hai dòng đầu nếu muốn xem các lỗi có sẵn trong prelabel. Chạy cặp lệnh `before` sau CP2, còn `after` và `compare` sau khi xuất lại. Đọc đầu ra mỗi bước trước khi chạy bước sau để tránh dùng kết quả của lần chạy cũ.

```powershell
& $labPython -m oms_lab normalize --input data/prelabels/work_noisy.xml --manifest work/images.jsonl --out work/noisy
& $labPython -m oms_lab check --input work/noisy --out reports/noisy --config config/lab.yaml

& $labPython -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
& $labPython -m oms_lab check --input work/before --out reports/before --config config/lab.yaml

& $labPython -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
& $labPython -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
& $labPython -m oms_lab compare --before reports/before --after reports/after --out reports/compare
```

Mở `reports/before/issues.csv`, `reports/after/issues.csv` và `reports/compare/compare.json` (hoặc `report.html` ở từng lượt để đọc trên máy). Chép cột `file_name` vào `image` của review log và dẫn `annotation_uids` khi có. `compare` đặt hai summary cạnh nhau. Kết quả cần được đối chiếu với ảnh để tìm thiếu đối tượng hoặc điểm sai. [Lệnh tự kiểm](../STUDENT_LAB.md#lệnh-tự-kiểm)

| Triệu chứng | Cách xử lý |
|---|---|
| `image checksum mismatch`, tên pack không khớp hoặc đã cài pack khác | Kiểm ZIP từ Coach và thư mục giải nén. Với gói khác ca hoặc gói cũ, dùng clone sạch theo đề rồi cài lại. |
| Prelabel không hiện trên `w11` | Kiểm đang ở task OMS chính, nhãn JSON, định dạng import, tên JPEG và đúng ca. Xử lý trước khi gán; import ghi thay annotation hiện tại. |
| `E_SCHEMA`, `E_BBOX`, `E_SEAT_LAYOUT` | Mở ảnh và shape theo log. Sửa thuộc tính thiếu, box ngoài ảnh hoặc ghế sai. Xuất lại bản cuối. |
| `R_CHILD_REVIEW_FLAG`, `R_PENDING` | Kiểm tuổi theo ảnh. Trẻ đã xác nhận cần `can_review=true`. Cảnh báo `R_PENDING` có thể xuất hiện khi cờ bật; ghi kết luận dựa trên ảnh. |
| `R_DUP_SEAT`, `R_BELT_OCC`, `R_SMALL_ITEM` | Xem ảnh trước khi sửa. Ghi lý do nếu giữ trường hợp hợp lệ; ví dụ người lớn bế trẻ có thể có hai `person` cùng ghế. |
| `E_POSE_IDS`, `E_POSE_GEOM`, `R_SCOPE` hoặc không nối được skeleton với box | Kiểm đủ ID 1–17, tọa độ, trạng thái điểm, phạm vi theo mốc đầu và số visible, nhãn `person` và seat cùng ảnh. |
| `verify-submission` báo ảnh thiếu, tên lạ hoặc lệch kích thước | Xuất lại ở cấp task từ đúng ca và JPEG gốc. So từng `oms.xml`/`pose.xml` với manifest tương ứng rồi làm sạch metadata lại. |
| `verify-submission` báo QC/roster | So tiêu đề và số cột CSV với mẫu, đủ 8 câu và bằng chứng. Kiểm 4 MSSV khác nhau và bốn file cá nhân có tên khớp. |

## 6. Chốt nộp

Khi đã có bốn XML, kết quả review, phiếu QC và các báo cáo, chạy phần dưới và đọc từng kết quả. `strip-metadata` sửa tại chỗ để bỏ `<meta>` khỏi bốn XML. Nếu xuất lại, chạy lại lệnh trước khi stage.

```powershell
& $labPython -m oms_lab strip-metadata
& $labPython -m oms_lab verify-submission
git var GIT_AUTHOR_IDENT
git status --short
```

Sau khi stage các tệp cần nộp, chạy `git diff --cached --name-only` và `git diff --cached --check`. Chỉ kiểm cây tệp public gồm tài liệu, XML đã làm sạch, hai CSV, manifest nộp, báo cáo và các tệp starter được phép. Kiểm kỹ danh sách stage để ảnh lớp, ZIP, prelabel, gold, XML lượt độc lập, log nội bộ và thông tin đăng nhập ở ngoài fork. [Quy định dữ liệu](DATA_USAGE.md) · [Cây bài nộp](../SUBMISSION.md#tệp-cần-có-trong-fork)

Commit và push nhánh chứa bản cuối lên fork được nhóm xác nhận. Với lần nộp đầu tiên, gắn tag ở đúng commit đó và kiểm SHA.

```powershell
git tag day22-submission
git push origin refs/tags/day22-submission
git ls-remote --tags origin refs/tags/day22-submission
git rev-parse day22-submission
```

Duy mở tag trong cửa sổ riêng tư để kiểm quyền xem và đủ tệp. Mỗi thành viên nộp một lần bằng tài khoản LMS của mình, dùng cùng URL fork và SHA nếu được yêu cầu. Nếu cần cập nhật trước hạn, dùng quy trình cập nhật tag của đề. [Kiểm tra và nộp](../SUBMISSION.md#kiểm-tra-và-nộp) · [Cập nhật trước hạn](../SUBMISSION.md#cập-nhật-bài-trước-hạn)
