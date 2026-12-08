# Nguyễn Bá Duy · Hướng dẫn làm Day 22 OMS

Duy trực tiếp làm **5 ảnh OMS ở task chính, 1 ảnh OMS độc lập và 3 ảnh Pose độc lập**. Sau khi cả nhóm xuất bản đầu, Duy review 5 ảnh OMS của Cường, phụ trách QC mục 8, tổng hợp báo cáo và đưa hồ sơ lên fork. [Kế hoạch toàn nhóm](KE_HOACH_NHOM.md)

| Phần Duy trực tiếp làm | Ảnh | Người nhận hoặc kiểm |
|---|---|---|
| Sửa OMS có prelabel ở task chính | `w16`, `w17`, `w18`, `w19`, `w20` | Cường kiểm cả 5 ảnh. Hùng gán lượt hai `w17`, Cường phân xử. |
| Gán OMS độc lập từ JPEG trống | `w08` | Hùng gán lượt đầu, Nhật Anh đối chiếu. |
| Gán Pose 17 độc lập từ JPEG trống | `w08`, `w13`, `w20` | Cường gán lượt đầu, Hùng đối chiếu. |
| Kiểm chéo OMS của Cường | `w11`, `w12`, `w13`, `w14`, `w15` | Duy so với ảnh gốc. Lấy thêm bản độc lập của Hùng ở `w11`, `w13`, `w15`. |
| Xuất và làm sạch hồ sơ | Toàn bộ 20 ảnh OMS và 8 ảnh Pose | Cả nhóm ký QC và xác nhận đóng góp. Duy chốt QC mục 8. |

## 0–45 phút · Cài gói và mở CVAT

1. Gói của nhóm là **`class-a-student.zip`, ca sáng**. Xem LMS để đối chiếu level, tên nhóm, giờ nộp và mục nộp. Kiểm MSSV dự kiến `2A202603192`, nhắc ba bạn gửi MSSV để đặt đúng tên báo cáo và kiểm đường dẫn fork sẽ dùng. [Danh sách nhóm](../TEAM.md) · [Quy cách đặt tên fork](../SUBMISSION.md#tên-repo-nộp)
2. Trên máy của Duy, gói đã cài vào `data/images/` và có sẵn năm thư mục JPEG trong `work/cvat_upload/`. Chọn ảnh upload theo bảng task trong hướng dẫn vận hành. Mọi mã `wNN` trong hướng dẫn này là tên JPEG `d22_waNN.jpg`. Ví dụ `w16` là `d22_wa16.jpg`. [Bảng ảnh theo task](VAN_HANH_CVAT.md#2-tạo-task-và-phân-job)
3. Mở PowerShell tại gốc repo và dùng Python trong `.venv`. Nếu chuyển máy, giải nén ZIP bên ngoài fork, cài môi trường và chạy `install-pack` theo hướng dẫn chung để tái tạo JPEG và manifest làm việc. Trên máy hiện tại, kiểm ca và phạm vi ảnh bằng các lệnh sau. [Cài môi trường và gói](VAN_HANH_CVAT.md#1-cài-môi-trường-và-gói-đúng-ca)

```powershell
$labPython = '.\.venv\Scripts\python.exe'
& $labPython -m oms_lab preflight --config config/lab.yaml
$labRows = Get-Content -Encoding utf8 qc/pack_manifest.jsonl | ForEach-Object { $_ | ConvertFrom-Json }
$labRows | Group-Object prelabel | Select-Object Name, Count
$labRows | Where-Object pose_required | Sort-Object file_name | Select-Object file_name
```

4. Trong CVAT lớp, tạo **OMS chính** với 20 JPEG, Labels → Raw dùng `config/cvat_oms_labels.json`, segment 5 và overlap 0. Xác nhận bốn job lần lượt thuộc Nhật Anh, Hùng, Cường, Duy. Chỉ import `data/prelabels/work_noisy.xml` vào OMS chính qua **Actions → Upload annotations → CVAT 1.1**. Mở `w11` kiểm có box và thuộc tính, `w01` phải còn trống.
5. Tạo **Pose chính** với `w01`, `w03`, `w04`, `w05`, `w08`, `w09`, `w13`, `w20`. Dùng `config/cvat_pose_labels.json`, segment 4, overlap 0. Kiểm thứ tự rồi giao 4 ảnh đầu cho Nhật Anh, 4 ảnh sau cho Cường. Duy làm ở **hai task riêng** gồm OMS `w08` và Pose `w08`, `w13`, `w20`. Hùng có task OMS độc lập `w11`, `w13`, `w15`, `w17`. Cả ba task độc lập bắt đầu từ JPEG trống annotation. Thử quyền giao job và export trước khi gán. [Bảng tạo task và quyền CVAT](VAN_HANH_CVAT.md#2-tạo-task-và-phân-job)
6. Calibration cùng nhóm trên cả 4 ảnh starter. Duy dẫn `d22_c04.jpg`. Lần lượt chỉ vùng ghế trái, giữa, phải trong ảnh, mô tả bằng chứng belt nhìn thấy hoặc bị che, kiểm ghế trẻ em và nêu cách xử lý pose nếu ít điểm visible. Ghi nháp vào `work/calibration.md` theo bảng trong kế hoạch. [Phiếu calibration](KE_HOACH_NHOM.md#phiếu-nháp-calibration)

## 45–150 phút · Gán và lưu bản trước review

### Sửa 5 ảnh OMS trong job của Duy

Mở lần lượt `w16`–`w20`. Với mỗi ảnh, làm đủ các bước sau rồi lưu trong CVAT.

1. **Đếm lại từ ảnh gốc.** Quét từ trái sang phải, kiểm ghế giữa, sàn, trẻ bị che và ghế trẻ em trống. Đối chiếu danh sách bạn nhìn thấy với các rectangle prelabel.
2. **Sửa rectangle theo phần nhìn thấy.** Thêm box thiếu bằng chế độ Shape, kéo cạnh box vào sát phần nhìn thấy, bật `occluded` khi có che khuất. Xác nhận bằng ảnh trước khi xóa box thừa hoặc đổi lớp `person`, `child_seat`, `item`.
3. **Kiểm từng thuộc tính.** Chọn `seat` bằng vị trí hông trên bệ ghế. S3 bên trái ảnh, S4 ở giữa, S5 bên phải ảnh. `person` có thêm `age`, `belt`, `can_review`. Trẻ đã xác nhận dùng `age=child` và bật `can_review`. `belt=fastened` cần thấy dây chéo vai–hông. Dùng `not_fastened` nếu vùng cần nhìn thấy rõ và cho thấy không cài. Dùng `unknown` khi bị che hoặc thiếu căn cứ. `item` có thể dùng `floor` hoặc `other` theo vị trí.
4. **Ghi lại một ca có ích cho báo cáo.** Lưu tên JPEG, đối tượng, seat, sửa gì và dấu hiệu quan sát được. Với `w17`, giữ bản sửa ở task chính để Cường đối chiếu sau khi Hùng đã export lượt độc lập. [Guideline OMS](GUIDELINE.md#lớp)

### Gán độc lập OMS `w08` và Pose `w08`, `w13`, `w20`

- **OMS `w08`** · Mở task độc lập của Duy. Vẽ lại tất cả box từ JPEG, điền thuộc tính và lưu như quy trình OMS. Hai lượt dùng ảnh và guideline. Chờ cả Duy và Hùng export rồi mới mở bản của nhau hoặc gửi Nhật Anh phân xử.
- **Pose `w08`, `w13`, `w20`** · Với từng người trên JPEG, đếm điểm visible và xem có ít nhất một mốc đầu ID 1–5 visible hoặc occluded hay không. Từ 6 điểm visible trở lên và có mốc đầu thì vẽ skeleton 17 điểm. Có mốc đầu nhưng dưới 6 visible thì ghi `UNCERTAIN_SCOPE`, số điểm và dấu hiệu trên ảnh để Hùng review. Ghi lý do nếu người nằm ngoài scope.
- **Đặt điểm Pose** · `1` mũi, `2/3` mắt, `4/5` tai, `6/7` vai, `8/9` khuỷu, `10/11` cổ tay, `12/13` hông, `14/15` gối, `16/17` cổ chân. Trong từng cặp, số chẵn nằm bên phải ảnh, số lẻ nằm bên trái ảnh. Điểm nhìn rõ để visible, điểm bị che nhưng còn căn cứ để occluded, điểm ra khung hoặc không suy được thì bật outside. Chọn seat theo JPEG. Sau khi cả hai lượt export, kiểm seat skeleton với box của đúng người trong OMS chính. [Guideline Pose](GUIDELINE.md#pose-17)

### Xuất XML `before` trước khi mở lượt độc lập

1. Hỏi Nhật Anh, Hùng và Cường đã lưu xong tất cả job của lượt đầu chưa. Mở **từng task chính** và chọn **Actions → Export task dataset → CVAT for images 1.1**. Tắt **Save images** nếu có, giải nén `annotations.xml`. Tạo `exports/before/` nếu cần. Đặt XML OMS thành `exports/before/oms.xml`, XML Pose thành `exports/before/pose.xml`.
2. Kiểm XML OMS đủ 20 JPEG đúng ca và XML Pose đúng 8 JPEG. Đây là bản chụp trước review, giữ nguyên trong những lần xuất sau. Export hai task độc lập của Duy vào `work/independent/oms-duy-w08.xml` và `work/independent/pose-duy-w08-w13-w20.xml`.
3. Bàn giao sau khi cả hai bản tương ứng đã được xuất. Gửi OMS `w08` cho Nhật Anh và Pose `w08`, `w13`, `w20` cho Hùng qua kênh nội bộ được lớp cấp. Nhận bản độc lập OMS của Hùng để kiểm `w11`, `w13`, `w15`. Cường nhận phần `w17` của Hùng để đối chiếu với OMS chính của Duy. [Quy trình xuất](VAN_HANH_CVAT.md#4-chụp-mốc-before-rồi-mới-review-và-export-after)

## 150–210 phút · Review, xuất bản cuối và chốt QC 8

1. Chạy hai lệnh `normalize` và `check` cho `before`. Mở `reports/before/issues.csv`, lọc `d22_wa11.jpg`–`d22_wa15.jpg`. Trên máy đã chạy thử checker cho prelabel ban đầu, có thể mở `reports/noisy/issues.csv` lúc soát box trong CP2 để biết checker báo gì. Lấy số `before` và `after` từ XML do nhóm export ở CP2–CP3.
2. Review cả 5 ảnh OMS của Cường bằng JPEG. Ở `w12`, `w14`, so bản chính với ảnh. Ở `w11`, `w13`, `w15`, mở thêm bản độc lập của Hùng. Kiểm số box, box thiếu/thừa, lớp, ghế, tuổi, belt, `can_review`, `occluded` và biên rectangle. Nếu phân vân, phóng ảnh và mô tả dấu hiệu làm căn cứ chốt.
3. Với mỗi bất đồng, thêm một dòng vào `qc/review_log.csv`. Điền tên JPEG đầy đủ vào `image`, ghi đối tượng + seat hoặc UID theo lượt vào `issue`, lý do quan sát được vào `reason` và `Nguyễn Bá Duy` vào `reviewer` khi Duy chốt. Dùng `confirmed` khi đã xác định cần sửa, `fixed` khi đã sửa và kiểm lại, `ignored` khi giữ nguyên có căn cứ, `open` khi còn chờ xem. Gửi Cường các điểm cần sửa trên job của Cường. Nhận kết luận của Cường về `w16`–`w20` và cập nhật job của Duy.
4. Khi các reviewer xác nhận kiểm lại, xuất lại hai task **chính** theo cùng cách, đặt vào `exports/after/oms.xml` và `exports/after/pose.xml`. Chạy các lệnh `after` và `compare`, giữ số kết quả thực tế để đưa vào báo cáo. Nếu có lỗi schema hoặc hình học ở `after`, sửa trên task và xuất lại trước khi kiểm tiếp.

```powershell
& $labPython -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
& $labPython -m oms_lab check --input work/before --out reports/before --config config/lab.yaml

& $labPython -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
& $labPython -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
& $labPython -m oms_lab compare --before reports/before --after reports/after --out reports/compare
```

5. Duy ghi **QC mục 8** trong `qc/qc_form.csv`. So bốn XML với manifest, kiểm 20/8 ảnh cho mỗi mốc, định dạng CVAT for images 1.1 và các thuộc tính. Bằng chứng có thể ghi theo mẫu `[tên 4 XML] · [số ảnh thật mỗi XML] · [kết quả kiểm] · [ảnh/UID đối chiếu thuộc tính]`. Điền câu trả lời theo kết quả kiểm. Nhắc Nhật Anh chốt mục 2/5, Hùng mục 1/4, Cường mục 3/6/7. [Phiếu QC](../qc/qc_form.csv)

## 210–240 phút · Hoàn tất báo cáo và nộp

1. Điền `report/team/group_report.md` bằng số box, skeleton, ERROR và REVIEW của hai lần chạy; thêm ít nhất ca thực tế đủ bằng chứng để trình bày cách xử lý. Nhận ca khó Pose từ Hùng/Nhật Anh/Cường theo việc đã kiểm. Đề xuất Release, Hold hoặc Rework dựa trên ảnh, review và hồ sơ. Tỷ lệ lỗi theo gold do Coach chấm. [Báo cáo nhóm](../report/team/group_report.md) · [Rubric bàn giao](../RUBRIC.md#release-hold-và-rework)
2. Hoàn tất báo cáo cá nhân Duy bằng một ca đã xử lý và tên JPEG/seat/UID. Kiểm ba báo cáo còn lại có tên kiểu `MSSV_HoTen.md`, MSSV khớp `TEAM.md`. Đọc lại 8 mục QC đủ `yes`, `no` hoặc `N/A`, bằng chứng và người kiểm. [Báo cáo Duy](../report/team/2A202603192_NguyenBaDuy.md) · [Danh sách báo cáo cá nhân](../report/team/README.md)
3. Chạy `strip-metadata` rồi `verify-submission`. Nếu vừa xuất lại XML, chạy lại cả hai. Chỉ tiếp tục nộp sau khi kiểm thành công. Khi stage, chọn đúng bốn XML chính, manifest, hai CSV, TEAM và các báo cáo đã hoàn tất. Đọc `git diff --cached --name-only` để chắc ảnh ca, ZIP, prelabel, gold, thông tin đăng nhập và XML độc lập ở ngoài fork.

```powershell
& $labPython -m oms_lab strip-metadata
& $labPython -m oms_lab verify-submission
git status --short
git diff --cached --name-only
```

4. Commit và push bản cuối, tạo tag `day22-submission` tại commit đó, rồi push tag. Mở tag trên fork trong cửa sổ riêng tư để kiểm Coach xem được và đủ tệp. Gửi URL fork và SHA nếu LMS yêu cầu cho ba bạn. Duy nộp qua tài khoản LMS của mình, rồi xác nhận từng người đã nộp cùng URL. Nếu tag đã tồn tại, dùng quy trình cập nhật của đề. [Lệnh Git và bước nộp](VAN_HANH_CVAT.md#6-chốt-nộp) · [Cập nhật tag trước hạn](../SUBMISSION.md#cập-nhật-bài-trước-hạn)
