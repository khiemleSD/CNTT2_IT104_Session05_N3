# Trả lời bài S05-N3

## Quy tắc 1: h1, h2
- **Bộ chọn:** `h1, h2` (Bộ chọn nhóm phần tử)
- **Số phần tử khớp:** Toàn bộ các thẻ `<h1>` và `<h2>` có trên trang *(bạn điền tổng số thẻ `<h1>` + `<h2>` trong file HTML của mình)*.
- **Vì sao không rộng hơn:** Chỉ liệt kê đích danh hai thẻ tiêu đề `h1` và `h2`, tránh làm ảnh hưởng đến font chữ và màu sắc của các thẻ nội dung khác trên trang (như `<p>`, `<li>`, `<h3>`...).

## Quy tắc 2: mốc giờ
- **Bộ chọn:** `.schedule > li` (Bộ chọn con trực tiếp)
- **Số phần tử khớp:** Chỉ các thẻ `<li>` là con trực tiếp cấp 1 bên trong `.schedule` *(bạn điền số lượng các dòng mốc giờ chính trong file HTML)*.
- **Vì sao không rộng hơn:** Dùng dấu `>` để giới hạn chỉ chọn các `<li>` mốc giờ ngoài cùng, không để chữ in đậm (`700`) và màu xanh (`#1b4f72`) bị lan xuống các thẻ `<li>` trận đấu nằm lồng bên trong.

## Quy tắc 3: các trận
- **Bộ chọn:** `.schedule ul` (Bộ chọn hậu duệ)
- **Số phần tử khớp:** Toàn bộ các thẻ `<ul>` nằm bên trong `.schedule` *(bạn điền số lượng danh sách `<ul>` chứa các trận đấu trong file HTML)*.
- **Vì sao không rộng hơn:** Giới hạn phạm vi chỉ trong vùng `.schedule`, giúp định dạng riêng danh sách các trận đấu (và các `<li>` bên trong kế thừa cỡ chữ thường `400`, màu xám `#3d3d3d`) mà không làm thay đổi các danh sách `<ul>` khác bên ngoài như thanh điều hướng hay chân trang.
