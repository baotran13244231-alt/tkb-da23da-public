# TKB HK1 2026–2027 (bản công khai)

JSON thời khóa biểu để kiểm tra. Đã bỏ khối thông tin cá nhân (tên, mã sinh viên, lớp, ngành ở cấp độ sinh viên).

Cấu trúc: mỗi tháng một folder (`2026-09/`, `2026-10/`, …) chứa `thoi-khoa-bieu.json`. `index.json` liệt kê các tháng. Mỗi file dưới 10.000 ký tự để Gemini đọc trọn. Buổi học kéo dài qua nhiều tháng xuất hiện ở từng tháng tương ứng.

Cập nhật: khi xuất TKB mới, lấy cấu trúc `hoc_ky`, `mon_hoc[].buoi`, tách theo tháng của `Thời gian học`, cập nhật `index.json`. Kiểm tra mỗi file < 10.000 ký tự. Không thêm thông tin cá nhân.
