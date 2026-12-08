# Kế hoạch nhóm 4 người · Day 22 OMS

**Thời lượng dự kiến 4 giờ**, tính từ lúc nhóm bắt đầu làm. Phạm vi gồm 20 ảnh OMS, Pose 17 trên 8 ảnh, gán độc lập 5 ảnh OMS và 3 ảnh Pose, sau đó review và bàn giao. Duy điều phối và xuất bản. Cả bốn người thực hành gán nhãn, kiểm chéo và nộp URL bằng tài khoản LMS của mình. Dùng đề, checkpoint và rubric làm căn cứ. [Đề lab](../STUDENT_LAB.md) · [Checkpoints](../CHECKPOINTS.md) · [Rubric](../RUBRIC.md)

## 1. Việc cần xác nhận khi bắt đầu

| Việc | Người phụ trách | Hoàn tất khi |
|---|---|---|
| Tên nhóm, level, hạn nộp theo GMT+7, mục LMS và quyền fork | Nguyễn Bá Duy | Cập nhật [TEAM.md](../TEAM.md) và báo lại cho nhóm. Level L2, URL `origin` và MSSV của Duy được điền tạm theo tên/cấu hình repo hiện tại. Xác nhận URL public và tên fork theo quy ước trên [trang nộp](../SUBMISSION.md#tên-repo-nộp). |
| Ca và gói đề | Duy | Đã cài `class-a-student.zip` của ca sáng. Mã `w08` trong bảng là `d22_wa08.jpg`. Dùng tiền tố `d22_wa` xuyên suốt các task, XML và bằng chứng. [Manifest](../qc/pack_manifest.jsonl) |
| Danh sách và quyền CVAT | Cả nhóm | Mỗi người xác nhận MSSV, đăng nhập và thử mở job được giao. Duy hoặc Coach thử quyền tạo task, import và export ở cấp task. |
| Chỗ lưu nội bộ | Duy | Thống nhất cách gửi bản gán độc lập trong workspace lớp hoặc kênh nội bộ được lớp cho phép. Dùng `work/` để lưu bản nháp cục bộ. |

Mở [hướng dẫn thao tác và lệnh PowerShell](VAN_HANH_CVAT.md) trong suốt buổi lab. Nếu CVAT thiếu quyền, báo Coach trong CP1 với tên task, việc cần làm và lỗi đã che thông tin tài khoản. Cả nhóm tiếp tục calibration trong lúc chờ. [Quy tắc lab](../RULES.md)

Duy dùng [hướng dẫn riêng theo từng checkpoint](HUONG_DAN_NGUYEN_BA_DUY.md) để theo dõi việc tự gán, review, xuất XML và nộp.

## 2. Phân công gán lần đầu và kiểm chéo

Giao theo **tên JPEG thực tế** sau khi tạo task. OMS có 4 job, mỗi job 5 ảnh. Pose có 2 job, mỗi job 4 ảnh nếu thứ tự tăng dần theo tên tệp. Reviewer kiểm ảnh gốc, ghi quyết định và xác nhận lại sau khi người gán cập nhật, hoặc tự sửa nếu được giao quyền.

| Task | Ảnh | Gán lần đầu | Kiểm chéo | Việc cần làm |
|---|---|---|---|---|
| OMS 1 | `w01`–`w05` | Hoàng Nhật Anh | Phạm Mạnh Hùng | Vẽ box từ ảnh trống, điền lớp, thuộc tính và cờ che khuất. |
| OMS 2 | `w06`–`w10` | Phạm Mạnh Hùng | Hoàng Nhật Anh | Vẽ box từ ảnh trống. `w08` có lượt OMS thứ hai. |
| OMS 3 | `w11`–`w15` | Nguyễn Đức Cường | Nguyễn Bá Duy | Soát prelabel từng ảnh, thêm box thiếu, sửa box/thuộc tính sai, xóa box thừa. `w11`, `w13`, `w15` có lượt OMS thứ hai. |
| OMS 4 | `w16`–`w20` | Nguyễn Bá Duy | Nguyễn Đức Cường | Soát prelabel như OMS 3. `w17` có lượt OMS thứ hai. |
| Pose 1 | `w01`, `w03`, `w04`, `w05` | Hoàng Nhật Anh | Nguyễn Đức Cường | Gán Pose 17 cho từng người đủ scope, đánh dấu trạng thái điểm và đối chiếu ghế. |
| Pose 2 | `w08`, `w09`, `w13`, `w20` | Nguyễn Đức Cường | Phạm Mạnh Hùng | Gán Pose 17 và đối chiếu ghế. `w08`, `w13`, `w20` có lượt Pose thứ hai. |

### Lượt gán độc lập và người chốt

| Nhãn | Ảnh | Người gán lần đầu | Người gán độc lập | Người chốt |
|---|---|---|---|---|
| OMS | `w08` | Hùng | Duy | Nhật Anh |
| OMS | `w11`, `w13`, `w15` | Cường | Hùng | Duy |
| OMS | `w17` | Duy | Hùng | Cường |
| Pose | `w08`, `w13`, `w20` | Cường | Duy | Hùng |

1. Gán lượt hai từ JPEG trong task riêng, để trống annotation ban đầu. Trong lúc gán, người làm lượt hai chỉ xem ảnh gốc và guideline. Hai người giữ kín XML, ảnh chụp và nhận xét của mình cho đến khi đã export cả hai lượt. Giữ các trao đổi qua lại về nhãn ở mức quy tắc chung đến hết CP2.
2. Duy xác nhận hai XML chính đã được lưu vào `exports/before/` trước khi mở bản gán độc lập cho reviewer. Bản độc lập lưu trong `work/independent/` hoặc vùng nội bộ được lớp cấp, tách khỏi thư mục `exports/` dùng để nộp.
3. Reviewer nhìn cả hai bản cùng ảnh gốc. So OMS theo từng đối tượng, box, seat, age, belt và `occluded`. So Pose theo từng người, seat, scope, phía ảnh, trạng thái điểm và tọa độ. Khi hai người cùng ghế, dùng vị trí và đối tượng trong ảnh để ghép; mã shape giữa các task có thể khác.
4. Ghi bất đồng vào [review log](../qc/review_log.csv) theo từng vấn đề và trích ca điển hình vào [báo cáo nhóm](../report/team/group_report.md). Chỉ sửa task chính sau khi đã chụp mốc `before`. Reviewer kiểm lại cùng ảnh trong bản sau sửa trước khi đánh dấu `fixed`.

### Ai chịu trách nhiệm chốt 8 mục QC

Các reviewer kiểm toàn bộ ảnh trong job được giao và gửi nhận xét cho người tổng hợp từng mục. Tên đã điền trong [phiếu QC](../qc/qc_form.csv) là người dự kiến ký xác nhận. Cập nhật theo người thực sự kiểm.

| Mục | Người chốt | Dữ liệu cần đối chiếu |
|---|---|---|
| 1 · Person, kể cả trẻ | Hùng | Kiểm đủ người trên 20 ảnh; xem kỹ người nhỏ, người khuất và người lớn bế trẻ. |
| 2 · Ghế trẻ em | Nhật Anh | Kiểm `child_seat` bao gồm ghế có người và ghế trống. |
| 3 · Seat và trùng ghế | Cường | Ghi mã ghế, vị trí hông và kết luận với ảnh có `R_DUP_SEAT`. |
| 4 · Age và `can_review` | Hùng | Ghi dấu hiệu xác định tuổi, mở lại từng `R_CHILD_REVIEW_FLAG`. |
| 5 · Belt | Nhật Anh | Ghi chi tiết nhìn thấy vùng vai–hông hoặc lý do dùng `unknown`. |
| 6 · Item | Cường | Xác nhận vật rời, vị trí và cách xử lý `R_SMALL_ITEM`. |
| 7 · Box và `occluded` | Cường | So đường biên phần nhìn thấy và cờ che khuất sau khi sửa. |
| 8 · Lưu và xuất | Duy | Đối chiếu định dạng, đủ 4 XML, thứ tự lượt xuất, thuộc tính và kết quả kiểm cuối. |

## 3. Tiến độ 240 phút

| Mốc | Thời lượng | Việc của nhóm | Điều kiện chuyển tiếp |
|---|---:|---|---|
| CP1 · Chuẩn bị | 0–20′ | Duy mở các thư mục ảnh đã chuẩn bị trên máy và tạo task chính. Cường kiểm thứ tự ảnh, nhãn và prelabel. Nhật Anh mở ảnh calibration. Hùng chuẩn bị task gán độc lập theo bảng ảnh ca sáng. | Đúng ca, đủ 20/8 ảnh, job có đúng người, mở được prelabel trên `w11`. |
| CP1 · Calibration | 20–45′ | Cả nhóm xem cả 4 ảnh. Nhật Anh dẫn `c01`, Hùng `c02`, Cường `c03`, Duy `c04`. Chốt quy ước có căn cứ về S3/S4/S5, belt, ghế trẻ em và scope. | Mỗi người nhắc lại được quy tắc seat, một ca belt thiếu căn cứ và cách đánh dấu điểm outside. |
| CP2 · Gán song song | 45–115′ | Nhật Anh và Cường làm cả hai loại nhãn theo job; Hùng ưu tiên `w06`–`w10` rồi 4 ảnh OMS độc lập; Duy ưu tiên `w16`–`w20` rồi `w08` OMS và 3 ảnh Pose độc lập. Chỉ báo tiến độ và vướng mắc, chưa mở bản của nhau. | Ảnh đã làm lưu trên CVAT, ảnh thiếu và trở ngại có người xử lý. |
| CP2 · Tự soát và lưu mốc | 115–150′ | Đếm ảnh và soát thuộc tính, Pose 17 và các ảnh chưa xong. Duy export hai task chính. Duy và Hùng export lượt độc lập theo task/job được giao. | Có 2 XML chính trong `exports/before/` và đủ phạm vi lượt hai ở khu vực nội bộ. |
| CP3 · Đối chiếu | 150–180′ | Reviewer dùng ma trận phân công để kiểm chéo toàn bộ 20 ảnh OMS, 8 ảnh Pose và đối chiếu các ảnh gán đôi. Chạy checker `before` song song. | Mỗi bất đồng và cảnh báo cần xử lý có ảnh, kết luận tạm và người phụ trách. |
| CP3 · Sửa và xuất cuối | 180–210′ | Sửa task chính, kiểm lại cùng mẫu, Duy export `after` và chạy `compare`. Người phụ trách điền đủ `answer`, `evidence` và `reviewer` cho 8 mục QC. | Có 2 XML `after`. Bản cuối qua schema và bằng chứng review khớp ảnh. Nếu còn điểm chặn, ghi trạng thái và người xử lý. |
| CP4 · Hoàn thiện và nộp | 210–240′ | Cả nhóm hoàn thiện báo cáo cá nhân. Duy tổng hợp báo cáo nhóm, chạy `strip-metadata` và `verify-submission`, stage, push và gắn tag theo đề. Sau khi kiểm tag public, mỗi người nộp URL trên LMS. | Tag mở được khi chưa đăng nhập GitHub, cây tệp đủ và cả bốn người xác nhận đã nộp. |

Tại phút 90, mỗi người báo số ảnh đã lưu, ảnh còn lại và việc đang vướng. Nếu cần đổi người, chỉ chuyển ảnh sau khi đối chiếu ma trận để hai lượt vẫn do hai người khác nhau gán và có reviewer thứ ba. Cập nhật TEAM, bảng việc và ghi đóng góp thực tế. Ưu tiên 20 OMS, 8 Pose, lượt gán đôi, QC và hồ sơ nộp trước phần bonus tự chọn.

### Phiếu nháp calibration

Sao chép bảng dưới vào `work/calibration.md` và điền sau khi cả nhóm nhìn ảnh. Mỗi dòng cần một dấu hiệu quan sát làm căn cứ. Giữ ghi chú này trong nhóm. [Phạm vi calibration](../STUDENT_LAB.md#calibration-không-nộp)

| Ảnh starter | Người dẫn | Lớp, ghế, ghế trẻ trống | Belt và dấu hiệu | Ca khó và quy ước đã thống nhất |
|---|---|---|---|---|
| `d22_c01.jpg` | Nhật Anh | | | |
| `d22_c02.jpg` | Hùng | | | |
| `d22_c03.jpg` | Cường | | | |
| `d22_c04.jpg` | Duy | | | |

## 4. Cách ghi bằng chứng và quyết định bàn giao

- Dùng tên JPEG đúng ca. Ghi loại nhãn, seat hoặc đặc điểm định vị và `annotation_uid` nếu lấy từ `issues.csv`. Ghi rõ UID thuộc `before` hay `after` vì số thứ tự box hoặc skeleton có thể đổi sau khi export. Với đối tượng bị thiếu, ghi vị trí trên ảnh và dấu hiệu quan sát được. Shape ID giữa các task có thể khác nhau.
- Một dòng review log gồm `image,issue,status,reason,reviewer`. Dùng `open` khi cần xem, `confirmed` khi đã xác nhận vấn đề nhưng còn chờ sửa, `fixed` sau khi đã sửa và kiểm lại, `ignored` khi xem ảnh thấy giữ nguyên là có căn cứ. Ví dụ cách ghi trường `issue` là `OMS trước/sau · [seat và đối tượng] · [vấn đề quan sát]`; điền giá trị thật trước khi lưu. Khi hai lượt hoàn toàn đồng thuận, CSV có thể chỉ có header và báo cáo phải ghi rõ phạm vi đã đối chiếu.
- Phiếu QC dùng `yes`, `no` hoặc `N/A` từng mục kèm bằng chứng và họ tên thật. Với mục có vấn đề đã sửa, dẫn log và vị trí ở `after`. Với `N/A`, ghi vì sao không áp dụng. Nếu nhóm có nhiều ca trong một mục, tóm tắt trong phiếu và dẫn từng dòng review log.
- Với pose, kiểm toàn bộ người có box trên 8 ảnh. Ghi `UNCERTAIN_SCOPE` hoặc lý do ngoài scope theo ảnh, ghế, số điểm visible và mốc đầu. Khi có hai người cùng ghế, thêm dấu hiệu phân biệt để Coach truy vết.
- Duy đưa đề xuất Release, Hold hoặc Rework sau khi xem 4 XML, hai lượt gán, phiếu QC, log và các ca khó. Đối chiếu rubric theo thứ tự Rework → Hold → Release. Coach tính tỷ lệ lỗi box và độ chính xác thuộc tính từ gold của ca. Trong báo cáo, dùng số `ERROR`/`REVIEW` để mô tả kết quả checker và nêu riêng căn cứ quan sát bằng mắt. [Quy tắc nộp](../SUBMISSION.md) · [Quyết định bàn giao](../RUBRIC.md#release-hold-và-rework)

| Quyết định | Điều kiện rubric dùng khi chấm |
|---|---|
| Rework | Lỗi box trên 10%, từ 3 đơn vị cùng kiểu lỗi, hoặc trẻ trong gold bị bỏ sót/gán sai lớp hay sai thành người lớn. |
| Hold | Lỗi box trên 5% đến 10%, hoặc có thuộc tính được chấm dưới 98%. Hồ sơ thiếu bằng chứng QC, review hoặc pose cũng cần Hold để bổ sung. |
| Release | Lỗi box tối đa 5%, các thuộc tính được chấm đạt ít nhất 98% và hồ sơ đủ bằng chứng để Coach duyệt. |

Trước khi nộp, đối chiếu đủ năm mục chấm chính. Seat map, manifest và quyền dữ liệu được 10 điểm. Box và thuộc tính OMS được 30 điểm. Pose được 25 điểm. QC và review được 25 điểm. Báo cáo và lệnh chạy lại được 10 điểm. [Bảng điểm đầy đủ](../RUBRIC.md)

## 5. Hồ sơ đã soạn và việc còn cần người làm

| Hồ sơ | Đã có sẵn | Việc phải hoàn tất khi làm lab |
|---|---|---|
| [TEAM.md](../TEAM.md) | Tên, vai trò, phạm vi, gói ca sáng, URL origin tham chiếu | Xác nhận level, tên nhóm, URL fork nộp và đủ 4 MSSV. |
| [Guideline](GUIDELINE.md) và [hướng dẫn vận hành](VAN_HANH_CVAT.md) | Quy tắc nhãn, task CVAT, lệnh PowerShell, cách xử lý lỗi | Làm calibration chung và ghi các quyết định quan sát vào ghi chú nội bộ. |
| `exports/before/` và `exports/after/` | Tên file và quy trình đã chốt | Gán bằng tay, export từ task chính và chạy `strip-metadata`. Mỗi thư mục có `oms.xml` và `pose.xml`. |
| [Phiếu QC](../qc/qc_form.csv) | 8 câu và người chốt dự kiến | Điền kết quả, bằng chứng và cập nhật người thực sự kiểm. |
| [Review log](../qc/review_log.csv) | Header theo mẫu của đề | Ghi từng bất đồng, cảnh báo cần lý giải và các sửa đổi thực tế. |
| [Manifest gói](../qc/pack_manifest.jsonl) | Đã sinh từ gói `class-a`, xác minh khớp nguyên bản trong ZIP | Giữ nguyên manifest. Trên máy mới, cài cùng gói để có JPEG và `work/images.jsonl`. |
| [Báo cáo nhóm](../report/team/group_report.md) | Đủ bốn mục, dữ liệu chung, bảng đối chiếu, lệnh chạy lại | Điền kết quả before/after, ca khó, số QC và đề xuất quyết định. |
| [Báo cáo cá nhân](../report/team/README.md) | 4 bản nháp theo tên và phần việc | Mỗi người xác nhận đóng góp, điền ca đã giải quyết, mã bằng chứng và đổi tên theo MSSV khi cần. |

**Điều kiện bàn giao.** Duy kiểm một lần theo [hướng dẫn nộp chính thức](../SUBMISSION.md). Bốn thành viên tự nộp cùng URL fork trên LMS. Hạn lấy từ LMS hoặc Coach của ca.
