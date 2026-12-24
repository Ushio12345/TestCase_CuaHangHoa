# 04 – Xem chi tiết sản phẩm và thêm vào giỏ hàng (`/hoa/[id]`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Người dùng bấm tên hoặc ảnh một sản phẩm hoa để mở trang chi tiết `/hoa/[id]`, xem thông tin hoa, chọn số lượng rồi bấm "Thêm vào giỏ hàng"; hệ thống cập nhật giỏ hàng và số trên biểu tượng giỏ hàng ở thanh đầu trang. Hoa đang Ẩn (`trang_thai = 0`) → trang 404. (SRS v3 – 4.1.4 Xem chi tiết sản phẩm và thêm vào giỏ hàng)

- **Tác nhân:** Khách vãng lai, Thành viên, Quản trị viên – cả 3 xem và thêm vào giỏ được, cùng quy tắc (SRS v3 4.1.4, ma trận quyền; qa-log #9, #34)
- **Chức năng liên quan:** Quản lý giỏ hàng (01) (SRS v3 4.1.4); đường vào: Xem trang chủ & lọc hoa (02), Tìm kiếm nâng cao (03), Tìm kiếm sản phẩm (16); ảnh hưởng: Giỏ hàng (01), Đăng nhập (06), Thanh toán (07), Quản lý loại hoa (11), Quản lý sản phẩm hoa (12) (qa-log #25)

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Khách vãng lai, Thành viên, Quản trị viên đều xem chi tiết và thêm vào giỏ được, quy tắc như nhau (Quản trị viên không bị chuyển về trang quản trị) · Dev phụ trách: không theo dõi | SRS v3 ma trận quyền, 4.1.4 · qa-log #1, #9, #34 |
| What | Xem chi tiết hoa và thêm vào giỏ; đầu vào: `ma_hoa` trên URL, Số lượng (1 – 99, nút (−) / (+) và gõ tay); đầu ra: thông tin hoa theo bố cục `/hoa/17` (ngày `dd/MM/yyyy HH:mm:ss`, giá `150.000đ`), giỏ hàng cập nhật, badge = số sản phẩm khác nhau, popup "Thành công" – `Đã thêm "<tên hoa>" vào giỏ hàng!`, các thông báo giỏ đầy / vượt 99 / giá đổi / hoa bị ẩn, hoa Ẩn / đã xóa / `id` sai → 404; dữ liệu test: Hoa A – F (đủ trường, không mô tả / ảnh, Ẩn, đã xóa, không loại, mô tả 250 ký tự), SP1 – SP20, giỏ mẫu SL 98 / 99, Thành viên A / B, tài khoản quản trị | SRS v3 4.1.4, Định dạng tiền tệ · qa-log #3 – #35 · qa-log 01 #1, #8, #24 |
| Where | Web; Chrome desktop – https://training-web-flower-sale.vercel.app/hoa/[id]; tablet 768px, mobile 375px (DevTools) | docs/test-plan.md |
| When | Có build test, go-live: không theo dõi | qa-log #1 |
| Why | Đường vào chính của Giỏ hàng (chọn số lượng) → Thanh toán; dữ liệu sai làm sai tổng tiền đơn hàng → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW | SRS v3 4.1.4 · docs/test-plan.md |
| How | Mở `/hoa/[ma_hoa]` → đối chiếu thông tin với `SELECT h.*, l.ten_loai FROM hoa h LEFT JOIN loai_hoa l ON h.ma_loai = l.ma_loai WHERE h.ma_hoa = <id>;` · chọn số lượng → "Thêm vào giỏ hàng" → kiểm tra popup, badge, `/gio-hang` (SL, đơn giá, thành tiền), Khách vãng lai / Quản trị viên: DevTools → Application → Local Storage `cart`; Thành viên: đăng nhập cùng tài khoản ở trình duyệt khác thấy cùng giỏ (#19) · hoa Ẩn / đã xóa / `id` sai → 404 | SRS v3 4.1.4 B2 – B4 · test-design.md |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Luồng | Bấm tên / ảnh hoa → truy vấn theo `ma_hoa`, mở `/hoa/[id]` → chọn số lượng, bấm "Thêm vào giỏ hàng" → cập nhật giỏ, cập nhật badge giỏ hàng (SRS v3 4.1.4 B1 – B4) |
| Đường vào | Ảnh / tên thẻ ở `/`, `/hoa`, `/tim-kiem`; nút "Chi tiết" ở `/tim-kiem-nang-cao`; "Hoa đặc biệt"; gõ URL (#2) |
| Bố cục | Như `/hoa/17`: nhãn "3.3. GIỚI THIỆU CHI TIẾT SẢN PHẨM", tên hoa, tiêu đề, ảnh, "TÊN SẢN PHẨM", "NGÀY ĐĂNG", "GIÁ BÁN", mô tả trong ngoặc kép, Số lượng, nút "Thêm vào giỏ hàng" (#3; qa-log 01 #21) |
| Ngày đăng | `dd/MM/yyyy HH:mm:ss`, 24 giờ, có số 0 đầu (#4, #26). App `16:09:02 6/10/2026` → ghi lỗi khi thực thi |
| Giá | `150.000đ` (SRS v3 Định dạng tiền tệ). App `480.000 ₫` → ghi lỗi khi thực thi |
| Mô tả | Rỗng → "Hiện không có mô tả cho sản phẩm này..."; dài → hiển thị hết (#5, #27) |
| Ảnh trống / lỗi | alt = tên hoa (#6; qa-log 02 #25) |
| Loại hoa | Danh mục tô sáng loại của hoa; không có loại → không tô, ghi "Không rõ" (#7, #28) |
| 404 | Hoa Ẩn, hoa đã xóa, `id` không tồn tại / chữ / 0 / âm (SRS v3 4.1.4; #8; qa-log 12 #66) |
| Số lượng | Nút (−) / (+) và gõ tay; mặc định 1; 1 – 99; (−) disable ở 1, (+) disable ở 99; chặn trống / 0 / âm / chữ / ký tự đặc biệt / thập phân / khoảng trắng (gõ và dán); lọt qua hoặc nhập 100 → 1; thêm xong về 1; Enter / Esc trong ô → không thêm vào giỏ, giữ nguyên số (#38, #39) (#10 – #15, #30; qa-log 01 #1) |
| Thêm thành công | Mọi lần thêm → popup "Thành công" – `Đã thêm "<tên hoa>" vào giỏ hàng!`; ở lại trang chi tiết (#17, #18, #32) |
| Badge giỏ hàng | Số sản phẩm khác nhau (#16; qa-log 01 #24) |
| Vượt 99 | Cộng dồn vượt 99 (VD giỏ 98 + 5, giỏ 99 + 1) → không thêm, thông báo phù hợp (#35) |
| Giỏ đầy | Tối đa 20 sản phẩm khác nhau; thêm sản phẩm thứ 21 → "Giỏ hàng đã đầy. Vui lòng xoá bớt sản phẩm để tiếp tục."; thêm sản phẩm đã có → cộng dồn (#20, #33; qa-log 01 #8) |
| Lưu giỏ hàng | Khách vãng lai, Quản trị viên: Local Storage; Thành viên: theo tài khoản (#19, #29; qa-log 01 #17) |
| Đăng nhập | Khách thêm rồi đăng nhập → giỏ khách gộp vào giỏ tài khoản (#23); cùng hoa vượt 99 → lấy 99, vượt 20 sản phẩm → giữ giỏ tài khoản, thêm đến đủ 20, đều hiện thông báo (#36, #37) |
| Hoa thay đổi khi đang xem | Bị ẩn / xóa → không thêm, thông báo phù hợp; đổi giá → thêm giá mới, "Giá đã được cập nhật" (#21, #22) |
| Nút trên thẻ | Thêm 1 / lần; chọn số lượng chỉ ở trang chi tiết và giỏ hàng (#24) |

**Trạng thái Q&A:** 39 câu – 37 ✅ · 2 ⤵.

Chi tiết câu hỏi và trả lời: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
| --- | --- | --- |
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [04 Chi tiết & thêm vào giỏ](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=2132113913#gid=2132113913) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Kịch bản chính | Số TC |
|---|---|
| FUNCTION – Vào trang chi tiết sản phẩm | 6 |
| FUNCTION – Hiển thị thông tin chi tiết sản phẩm | 7 |
| FUNCTION – Trang 404 khi hoa bị ẩn, bị xóa hoặc không tồn tại | 3 |
| FUNCTION – Thêm sản phẩm vào giỏ hàng thành công | 6 |
| FUNCTION – Giới hạn số lượng và số sản phẩm khác nhau trong giỏ | 5 |
| FUNCTION – Nút tăng (+) / giảm (−) số lượng | 6 |
| VALIDATION – Kiểm tra ô Số lượng | 13 |
| VALIDATION – Kiểm tra tham số mã hoa trên URL | 3 |
| UI – Giao diện mặc định | 5 |
| UI – Behavior | 11 |
| UI – Responsive | 2 |
| PHÂN QUYỀN – Xem chi tiết và thêm vào giỏ theo từng tác nhân | 5 |
| ẢNH HƯỞNG – Chức năng liên quan khi thêm vào giỏ và khi dữ liệu hoa thay đổi | 13 |
| **Tổng** | **85** (HIGH 51 · MEDIUM 16 · LOW 18) |

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 85 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
