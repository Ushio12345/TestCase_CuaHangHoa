# 01 – Giỏ hàng (`/gio-hang`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Người dùng xem và điều chỉnh danh sách sản phẩm trong giỏ hàng: tăng/giảm/nhập số lượng, xóa sản phẩm, cập nhật lại giá, xem tổng tiền và chuyển sang thanh toán.

- **Tác nhân:** Khách vãng lai, Thành viên, Quản trị viên
- **Chức năng liên quan:** Chi tiết sản phẩm & thêm vào giỏ, Thanh toán & đặt hàng, Đăng nhập, Quản trị sản phẩm hoa

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Số lượng tối đa / sản phẩm | 99 (đạt max thì nút (+) disable) |
| Số lượng = 1, bấm (−) | Về 0 và tự xóa sản phẩm khỏi giỏ |
| Số sản phẩm khác nhau tối đa | 20, phân trang 10 sản phẩm/trang |
| Xóa sản phẩm | Không có popup xác nhận |
| Sản phẩm bị ẩn | Vẫn hiện nhưng làm mờ, không tính tiền; thanh toán → yêu cầu xóa khỏi giỏ; hiển thị lại → dùng bình thường (qa-log #14, #16) |
| Nút "Cập nhật giỏ hàng" | Cập nhật lại giá khi giá sản phẩm thay đổi |
| Giá đổi, chưa bấm cập nhật | Khi thanh toán: popup "Giá đã được cập nhật", dùng giá mới (qa-log #15) |
| Sản phẩm bị xóa | Khi thanh toán: yêu cầu xóa sản phẩm khỏi giỏ (qa-log #16) |
| Lưu giỏ hàng | Theo tài khoản |
| Tổng tiền | sum(đơn giá × số lượng), định dạng 150.000đ |

**Trạng thái Q&A:** 26 câu – 20 ✅ · 6 ❓.

Chi tiết câu hỏi và trả lời: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
|---|---|---|
| Test Design (mindmap) | [test-design.md](test-design.md) | [test-design.xmind](test-design.xmind) |
| Test Case | [Google Sheets](https://docs.google.com/spreadsheets/d/1SoAGQ-Yi0rWPkkC3fgX_paQAvoOxCXqf/edit?gid=1901997707#gid=1901997707) | [test-cases.xlsx](test-cases.xlsx) |

<!-- Sau khi export ảnh mindmap từ XMind (File → Export → PNG), bỏ comment dòng dưới -->
<!-- ![Test Design – Giỏ hàng](test-design.png) -->

## Thống kê Test Case

| Nhóm | Kịch bản | Số TC |
|---|---|---|
| FUNCTION | Truy cập và hiển thị trang giỏ hàng | 6 |
| FUNCTION | Tăng số lượng bằng nút (+) | 7 |
| FUNCTION | Giảm số lượng bằng nút (−) | 6 |
| VALIDATION | Nhập trực tiếp số lượng từ bàn phím | 12 |
| FUNCTION | Xóa sản phẩm khỏi giỏ hàng | 4 |
| FUNCTION | Giới hạn số sản phẩm và phân trang | 10 |
| FUNCTION | Tính tiền và nút "Cập nhật giỏ hàng" | 6 |
| ẢNH HƯỞNG | Sản phẩm bị ẩn / bị xóa sau khi vào giỏ | 6 |
| FUNCTION | Lưu giỏ hàng theo tài khoản | 6 |
| FUNCTION | Thực hiện thanh toán từ giỏ hàng | 3 |
| PHÂN QUYỀN | Phân quyền truy cập giỏ hàng | 3 |
| ẢNH HƯỞNG | Ảnh hưởng và hồi quy các chức năng liên quan | 4 |
| UI | Giao diện mặc định | 6 |
| UI | Responsive | 1 |
| UI | Behavior | 14 |
| **Tổng** | | **94** (HIGH 60 · MEDIUM 13 · LOW 21) |

Theo nhóm: FUNCTION 48 · VALIDATION 12 · UI 21 · PHÂN QUYỀN 3 · ẢNH HƯỞNG 10. Excel không ghi `[Cần xác nhận BA/PO]`: 15 TC chưa có Expected chốt được bỏ khỏi file (ID `TC_27, 31–34, 37, 38, 70, 72, 75, 76, 81, 85, 92, 106` để trống, thêm lại khi BA/PO trả lời, xem node `[Cần xác nhận BA/PO]` trong test-design.md). File theo template mới (giữ thứ tự kịch bản cũ, nên một nhóm có thể xuất hiện nhiều lần).

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 94 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
