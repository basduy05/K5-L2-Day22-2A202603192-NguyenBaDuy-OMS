# Báo cáo cá nhân · Hoàng Nhật Anh

MSSV: `2A202603183` — đã khớp tên tệp `2A202603183_HoangNhatAnh.md` và [TEAM.md](../../TEAM.md).

## Phần việc phụ trách

- Gán mới từ JPEG trống 5 ảnh OMS chính `d22_wa01.jpg`–`d22_wa05.jpg` (7 box) và 4 ảnh Pose chính `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg` (3 skeleton; `w03` người `S3` ngoài scope và `w05` không có người).
- Bàn giao đầy đủ bản `before` và bản sửa `after` cho nhóm tổng hợp đúng tên JPEG ca sáng.

## Đóng góp và kiểm chéo

- Review OMS `w06`–`w10`, phân xử ca gán đôi OMS `d22_wa08.jpg` (bản chính Hùng so với bản độc lập Duy), và chốt QC mục 2 (`child_seat`) và mục 5 (`belt`).
- Ca thực tế đã xử lý: trên `d22_wa08.jpg` (`2e0451039b057f52-b2`), đối chiếu ảnh gốc cùng hai lượt gán của Hùng và Duy cho thấy đồng thuận 100% cả 3 đối tượng (`child_seat` `S3`, `person` `S3` `age=child` `can_review=true`, `person` `S5` `adult` `belt=not_fastened`), xác nhận giữ nguyên kết quả. Đồng thời trên phần tự gán, đã sửa `seat` skeleton `d22_wa03.jpg` từ `S3` sang `S5` và bật `can_review=true` cho trẻ ở `d22_wa04.jpg` (`7fceb871ac636a18-b2`).

## Bằng chứng

- JPEG, seat hoặc UID theo lượt — `d22_wa03.jpg` (Pose `S3`→`S5`), `d22_wa04.jpg` (`7fceb871ac636a18-b2`, `S3`, `child`), `d22_wa08.jpg` (`2e0451039b057f52-b2`, `S3`/`S5`).
- Hồ sơ được dẫn — QC mục 2 và 5 trong [qc_form.csv](../../qc/qc_form.csv), dòng `d22_wa08.jpg` trong [review_log.csv](../../qc/review_log.csv) và bảng đối chiếu trong [group_report.md](group_report.md).
