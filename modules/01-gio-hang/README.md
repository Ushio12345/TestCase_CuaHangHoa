# 01 – Giỏ hàng (`/gio-hang`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Người dùng xem và điều chỉnh danh sách sản phẩm trong giỏ hàng: tăng/giảm/nhập số lượng, xóa sản phẩm, cập nhật lại giá, xem tổng tiền và chuyển sang thanh toán.

- **Tác nhân:** Khách vãng lai, Thành viên, Quản trị viên
- **Chức năng liên quan:** Chi tiết sản phẩm & thêm vào giỏ, Thanh toán & đặt hàng, Đăng nhập, Quản trị sản phẩm hoa

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Số lượng tối đa / sản phẩm | 99 (đạt max thì nút (+) disable); thêm vượt 99 → không thêm, hiện thông báo vượt số lượng tối đa (qa-log #4) |
| Nhập số lượng sai | 0, số âm, chữ, ký tự đặc biệt, số thập phân, khoảng trắng → không nhập được; để trống hoặc trên 99 → về 1 (qa-log #7) |
| Số lượng = 1, bấm (−) | Về 0 và tự xóa sản phẩm khỏi giỏ |
| Số sản phẩm khác nhau tối đa | 20, phân trang 10 sản phẩm/trang, dạng `< 1 2 >`; sản phẩm thứ 21 → "Giỏ hàng đã đầy. Vui lòng xoá bớt sản phẩm để tiếp tục."; xóa hết trang 2 → về trang 1 (qa-log #11, #12, #30) |
| Xóa sản phẩm | Không có popup xác nhận |
| Sản phẩm bị ẩn | Vẫn hiện nhưng làm mờ, không tính tiền; thanh toán → yêu cầu xóa khỏi giỏ; hiển thị lại → dùng bình thường (qa-log #14, #16) |
| Nút "Cập nhật giỏ hàng" | Cập nhật lại giá khi giá thay đổi lúc giỏ đang mở sẵn; mở / tải lại giỏ → thấy giá mới ngay (qa-log #13; 12 #60) |
| Giá đổi, chưa bấm cập nhật | Khi thanh toán: popup "Giá đã được cập nhật", dùng giá mới (qa-log #15) |
| Sản phẩm bị xóa | Khi thanh toán: yêu cầu xóa sản phẩm khỏi giỏ (qa-log #16) |
| Đổi tên / ảnh hoa | Giỏ hiển thị theo dữ liệu mới sau khi tải lại trang (qa-log #28) |
| Lưu giỏ hàng | Theo tài khoản; khách đăng nhập → gộp giỏ khách vào giỏ tài khoản (cùng sản phẩm vượt 99 → lấy 99; vượt 20 sản phẩm → giữ giỏ tài khoản, thêm đến đủ 20; đều hiện thông báo – qa-log #32, #33); mở 2 tab không tự đồng bộ (qa-log #19, #20) |
| Giỏ hàng trống | Ẩn nút "Thực hiện thanh toán" (qa-log #31) |
| Giỏ của người khác | Gọi API xem / sửa → từ chối (qa-log #29) |
| Tổng tiền | sum(đơn giá × số lượng), định dạng 150.000đ; tính lại khi rời ô số lượng hoặc nhấn Enter; F5 khi đang nhập → giữ số cũ (qa-log #26, #27) |

**Trạng thái Q&A:** 33 câu – 33 ✅.

Chi tiết câu hỏi và trả lời: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
|---|---|---|
| Test Design (mindmap) | [test-design.md](test-design.md) | [test-design.xmind](test-design.xmind) |
| Test Case | Google Sheets: [01 Giỏ hàng](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1998051205#gid=1998051205) | [test-cases.xlsx](test-cases.xlsx) |

<!-- Sau khi export ảnh mindmap từ XMind (File → Export → PNG), bỏ comment dòng dưới -->
<!-- ![Test Design – Giỏ hàng](test-design.png) -->

## Thống kê Test Case

| Nhóm | Kịch bản | Số TC |
|---|---|---|
| FUNCTION | Truy cập và hiển thị trang giỏ hàng | 6 |
| FUNCTION | Tăng số lượng bằng nút (+) | 7 |
| FUNCTION | Giảm số lượng bằng nút (−) | 6 |
| VALIDATION | Nhập trực tiếp số lượng từ bàn phím | 19 |
| FUNCTION | Xóa sản phẩm khỏi giỏ hàng | 4 |
| FUNCTION | Giới hạn số sản phẩm và phân trang | 10 |
| FUNCTION | Tính tiền và nút "Cập nhật giỏ hàng" | 7 |
| ẢNH HƯỞNG | Sản phẩm bị ẩn / bị xóa sau khi vào giỏ | 6 |
| FUNCTION | Lưu giỏ hàng theo tài khoản | 10 |
| FUNCTION | Thực hiện thanh toán từ giỏ hàng | 5 |
| PHÂN QUYỀN | Phân quyền truy cập giỏ hàng | 4 |
| ẢNH HƯỞNG | Ảnh hưởng và hồi quy các chức năng liên quan | 5 |
| UI | Giao diện mặc định | 7 |
| UI | Responsive | 1 |
| UI | Behavior | 15 |
| **Tổng** | | **112** (HIGH 70 · MEDIUM 19 · LOW 23) |

Theo nhóm: FUNCTION 55 · VALIDATION 19 · UI 23 · PHÂN QUYỀN 4 · ẢNH HƯỞNG 11. 23/12: đã thêm lại 15 TC từng chờ BA/PO (`TC_27, 31–34, 37, 38, 70, 72, 75, 76, 81, 85, 92, 106`). File theo template mới (giữ thứ tự kịch bản cũ, nên một nhóm có thể xuất hiện nhiều lần).

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 112 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
