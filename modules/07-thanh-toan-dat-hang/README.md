# 07 – Thanh toán và đặt hàng (`/thanh-toan`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Thành viên đã đăng nhập, giỏ hàng có sản phẩm, bấm "Thực hiện thanh toán" ở trang giỏ hàng để mở `/thanh-toan`, kiểm tra / sửa Địa chỉ nhận hoa, chọn Ngày giao hàng mong muốn rồi bấm "Xác nhận đặt hàng" → popup "Xác nhận đơn hàng" → "XÁC NHẬN"; hệ thống lưu đơn `don_dat_hang` và từng sản phẩm vào `ct_don_dat_hang`, xóa giỏ hàng và hiển thị màn hình "Đặt hàng thành công!". (SRS v3 – Thanh toán và đặt hàng, mục Thành viên; qa-log #32 – #39)

- **Tác nhân:** Thành viên. Khách vãng lai bị chuyển về `/dang-nhap`; Quản trị viên → popup, về trang chủ `/` (SRS v3 ma trận quyền; qa-log #5)
- **Chức năng liên quan:** Quản lý giỏ hàng (01), Xác nhận giao đơn hàng (SRS v3); ảnh hưởng: Giỏ hàng (01), Thêm vào giỏ (04), Đăng nhập (06), Cập nhật thông tin cá nhân (08), Thống kê tổng quan (10), Quản lý sản phẩm hoa (12), Quản lý đơn hàng (13), Quản lý thành viên (14) (qa-log #29)

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: chỉ Thành viên được thanh toán, đặt hàng; Khách vãng lai → `/dang-nhap`, đăng nhập xong → `/gio-hang`; Quản trị viên → popup, về trang chủ `/` · Dev phụ trách: không theo dõi | SRS v3 ma trận quyền · qa-log #1, #5, #36 |
| What | Tạo đơn hàng từ giỏ; đầu vào: Địa chỉ nhận hoa (điền sẵn từ tài khoản, 1 – 200 ký tự), Ngày giao hàng mong muốn (mặc định hôm nay, chỉ chọn lịch), giỏ hàng; đầu ra: popup "Xác nhận đơn hàng", bản ghi `don_dat_hang` (`ma_kh`, `ngay_dh`, `noi_giao`, `hien_trang = 0`) + `ct_don_dat_hang` (`gia_ban`, `sl_dat`), màn hình "Đặt hàng thành công!", giỏ trống, lỗi FC_30 / FC_31 / FC_32; dữ liệu test: Thành viên A / B, Hoa A – E (hiển thị, sẽ ẩn, sẽ xóa, sẽ đổi giá), SP1 – SP20, tài khoản quản trị | SRS v3 Thanh toán, bảng `don_dat_hang`, `ct_don_dat_hang` · qa-log #2 – #39 |
| Where | Web; Chrome desktop – https://training-web-flower-sale.vercel.app/thanh-toan; tablet 768px, mobile 375px (DevTools) | docs/test-plan.md |
| When | Có build test, go-live: không theo dõi | qa-log #1 |
| Why | Bước cuối luồng mua hàng, tạo đơn và doanh thu; sai dữ liệu làm sai Quản lý đơn hàng, Thống kê → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW | SRS v3 · docs/test-plan.md |
| How | Đặt hàng → kiểm tra popup xác nhận, màn hình thành công, badge, giỏ trống · `SELECT * FROM don_dat_hang WHERE ma_kh = <ma_kh> ORDER BY ma_dh DESC LIMIT 1;` · `SELECT * FROM ct_don_dat_hang WHERE ma_dh = <ma_dh>;` · lỗi: thông báo dưới ô, số đơn không đổi · Ngày giao chỉ kiểm tra trên giao diện (không kiểm tra CSDL) | SRS v3 B3 – B6 · qa-log #18 · test-design.md |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Luồng | Giỏ hàng → "Thực hiện thanh toán" → nhập địa chỉ, ngày → "Xác nhận đặt hàng" → popup "Xác nhận đơn hàng" ("HỦY BỎ" / "XÁC NHẬN") → lưu đơn → xóa giỏ → màn hình thành công (SRS v3 B1 – B6; #32, #34, #38) |
| Vào trang | Chỉ bằng nút "Thực hiện thanh toán"; gõ URL → popup cảnh báo → `/gio-hang`; giỏ trống → popup "Không có sản phẩm trong giỏ, vui lòng thêm sản phẩm để tiếp tục" → `/gio-hang` (#2, #30, #37) |
| Hiển thị | Sản phẩm (ảnh, tên, đơn giá, SL, thành tiền), tổng = `sum(gia * sl_dat)`, người nhận (họ tên, SĐT), nút quay lại giỏ; không sửa SL; không phí giao hàng; không chọn phương thức thanh toán; tiền `150.000đ` (#3, #4, #31) |
| Địa chỉ nhận hoa | Điền sẵn địa chỉ tài khoản, sửa không cập nhật tài khoản; 1 – 200 ký tự, gõ quá 200 bị cắt; chữ có dấu, số, `, . / - #` hợp lệ, ký tự khác / emoji / HTML bị loại bỏ; trống / chỉ khoảng trắng → FC_30; trim; xuống dòng tính vào 200, lưu gộp 1 dòng; dán > 200 → cắt hoặc FC_31; lỗi dưới ô (#7 – #13) |
| Ngày giao hàng | Mặc định hôm nay; xóa trống → báo lỗi (khác SRS); quá khứ → FC_32; hôm nay hợp lệ; không giới hạn tối đa; chỉ chọn lịch; `dd/MM/yyyy` có số 0 đầu; không kiểm tra CSDL (#14 – #19) |
| Nhiều lỗi | Hiện dưới từng ô (#20) |
| Thành công | Ở lại `/thanh-toan`: ✓, "Đặt hàng thành công!", "Cảm ơn bạn đã tin tưởng Floral Charm. Đơn hàng của bạn đang được chuẩn bị.", nút "QUAY LẠI TRANG CHỦ" → `/`; badge 0; giỏ tài khoản trống ở mọi trình duyệt (#21 – #23, #35, #39). App "Floral Soul" → ghi lỗi khi thực thi |
| Hủy | "HỦY BỎ" → ở lại trang, không tạo đơn (#34) |
| Giá | `gia_ban` = đơn giá trong giỏ; giá đổi → popup "Giá đã được cập nhật", dùng giá mới (#24, #33) |
| Hoa bị ẩn / xóa | Làm mờ ở giỏ và trang thanh toán, không tính tiền; bấm thanh toán / xác nhận → chặn, popup yêu cầu xóa (#25) |
| Số lượng sai | SL ≤ 0 hoặc > 99 → ẩn nút "Xác nhận đặt hàng" (#26; lỗi cố ý số 1) |
| Lỗi | Hết phiên → popup → `/dang-nhap`, giữ giỏ, không giữ form (#6); lỗi lưu chi tiết → không tạo đơn, giữ giỏ (#27; lỗi cố ý số 9); Thành viên bị xóa → đăng xuất ngay (qa-log 06 #11) |
| Lịch sử đơn | Thành viên không có trang lịch sử đơn (#28) |

**Trạng thái Q&A:** 42 câu – 42 ✅.

Chi tiết câu hỏi và trả lời: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
|---|---|---|
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [07 Thanh toán & đặt hàng](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=30028786#gid=30028786) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Kịch bản chính | Số TC |
|---|---|
| FUNCTION – Vào trang thanh toán từ giỏ hàng | 4 |
| FUNCTION – Hiển thị thông tin đơn hàng trên trang thanh toán | 5 |
| FUNCTION – Đặt hàng thành công khi form hợp lệ | 8 |
| FUNCTION – Popup xác nhận đơn hàng | 2 |
| FUNCTION – Đặt hàng thất bại khi form không hợp lệ | 5 |
| FUNCTION – Giỏ hàng thay đổi trong lúc thanh toán | 8 |
| FUNCTION – Xử lý lỗi phiên và lỗi lưu đơn | 2 |
| VALIDATION – Kiểm tra ô Địa chỉ nhận hoa | 16 |
| VALIDATION – Kiểm tra ô Ngày giao hàng mong muốn | 7 |
| UI – Giao diện mặc định | 6 |
| UI – Behavior | 12 |
| UI – Responsive | 2 |
| PHÂN QUYỀN – Truy cập trang thanh toán và đặt hàng theo từng tác nhân | 8 |
| ẢNH HƯỞNG – Chức năng liên quan sau khi đặt hàng và khi dữ liệu thay đổi | 9 |
| **Tổng** | **94** (HIGH 51 · MEDIUM 23 · LOW 20) |

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 94 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
