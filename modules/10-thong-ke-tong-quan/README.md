# 10 – Thống kê tổng quan (`/quan-tri/tong-quan`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Quản trị viên xem các chỉ số tổng quan của hệ thống: Tổng doanh thu, Tổng số đơn hàng, Tổng số hoa, Tổng số khách hàng, danh sách 5 đơn hàng mới nhất và 2 khách hàng mới. Số liệu lấy từ `GET /api/admin/stats` khi tải trang; không có `admin_token` hoặc hết hạn → `/quan-tri/dang-nhap`. (SRS v3 – Xem thống kê tổng quan)

- **Tác nhân:** Quản trị viên
- **Phạm vi:** 4 thẻ chỉ số, 2 danh sách, menu sidebar, tên quản trị viên, khối "Thống kê chi tiết" (#2, #3). Không test khối "Thống kê" trang khách và "Số Góp Ý" (#4, #23)
- **Chức năng liên quan:** Đăng ký (05), Thanh toán (07), Thông tin cá nhân (08), Đăng nhập quản trị (09), Loại hoa (11), Sản phẩm hoa (12), Đơn hàng (13), Thành viên (14), Tin tức (15) (#8)

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Quản trị viên. Khách vãng lai, Thành viên bị chặn (chuyển về `/quan-tri/dang-nhap`) · Dev phụ trách: không theo dõi | SRS ma trận quyền · qa-log #1 |
| What | Xem chỉ số, đơn mới, khách mới; không có đầu vào; đầu ra: 4 thẻ, 2 danh sách; dữ liệu test: đơn chưa giao / đã giao, hoa Hiển thị / Ẩn, ≥ 3 khách hàng | SRS v3 |
| Where | Web Chrome desktop – https://training-web-flower-sale.vercel.app/quan-tri/tong-quan; tablet 768px, mobile 375px | docs/test-plan.md |
| When | Build test / go-live: không theo dõi | qa-log #1 |
| Why | Trang đầu tiên sau đăng nhập quản trị, số liệu để theo dõi cửa hàng → Function, Phân quyền, Ảnh hưởng HIGH · UI LOW | SRS, docs/test-plan.md |
| How | So số trên màn hình với kết quả query trên bảng `don_dat_hang`, `ct_don_dat_hang`, `hoa`, `khach_hang` | SRS thiết kế CSDL |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Tên menu | Theo SRS: "Quản lý loại hoa", "Quản lý sản phẩm hoa", "Quản lý đơn đặt hàng", "Quản lý thành viên", "Quản lý tin tức khuyến mãi" (#24) |
| Tên thẻ | Theo SRS: Tổng doanh thu, Tổng số đơn hàng, Tổng số hoa, Tổng số khách hàng (#5) |
| Tổng doanh thu | `SUM(gia_ban * sl_dat)` của đơn đã giao (`hien_trang = 1`) (#9, #10) |
| Tổng số đơn hàng | Cả đơn chưa giao và đã giao (#12) |
| Tổng số hoa | Đếm cả hoa Ẩn (qa-log 12 #46); xóa hoa → giảm 1 (#13) |
| Tổng số khách hàng | Số khách hàng trong bảng `khach_hang` (SRS bước 4) |
| 5 đơn hàng mới nhất | Xếp `ngay_dh` giảm dần, gồm cả đơn đã giao (#15); mỗi dòng: mã đơn, khách hàng, ngày đặt, tổng tiền, trạng thái (#14) |
| 2 khách hàng mới | 2 khách có `ma_kh` lớn nhất (#18); mỗi dòng `ten_dn (họ tên)` và "MÃ KH: #n" (#17); trống → một dòng báo trống (#19) |
| Bấm vào dòng | Đơn hàng, khách hàng đều không chuyển trang (#16, #20) |
| Cập nhật số liệu | Chỉ khi tải lại trang (#6) |
| API lỗi | Thông báo lỗi, không hiện số liệu sai (#7) |
| Xóa đơn đã giao | Doanh thu giảm đúng tổng tiền đơn (#11) |
| Thống kê chi tiết | Tổng Số Hoa, Số Khách Hàng, Số Đơn Đặt Hàng bằng 3 thẻ chính (#2); Tổng Số Loại Hoa, Số Tin Tức = số bản ghi, hiện `--` là lỗi (#21, #22) |
| Định dạng tiền | `150.000đ` (SRS Định dạng tiền tệ) |
| Phân quyền | Không có `admin_token` / hết hạn → `/quan-tri/dang-nhap` (SRS); API → 401 (qa-log 09 #33) |

**Trạng thái Q&A:** 24 câu – 24 ✅. Chi tiết: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
| --- | --- | --- |
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [10 Thống kê tổng quan](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1270559254#gid=1270559254) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Kịch bản chính | Số TC |
|---|---|
| FUNCTION – Vào màn hình Thống kê tổng quan | 5 |
| FUNCTION – Thẻ Tổng số đơn hàng | 3 |
| FUNCTION – Thẻ Tổng doanh thu | 6 |
| FUNCTION – Thẻ Tổng số hoa | 2 |
| FUNCTION – Thẻ Tổng số khách hàng | 2 |
| FUNCTION – Danh sách 5 đơn hàng mới nhất | 10 |
| FUNCTION – Danh sách 2 khách hàng mới | 6 |
| FUNCTION – Tải lại số liệu | 4 |
| FUNCTION – Khối Thống kê chi tiết | 3 |
| UI – Giao diện mặc định · Behavior · Responsive | 6 · 8 · 2 |
| PHÂN QUYỀN – Bảo vệ số liệu thống kê | 3 |
| ẢNH HƯỞNG – Số liệu thay đổi theo chức năng liên quan | 17 |
| **Tổng** | **77** (HIGH 61 · MEDIUM 0 · LOW 16) |

- Không có TC Validation vì chức năng không có ô nhập.
- Test Design sinh cùng nguồn với Test Case (1 node ↔ 1 TC, ID ghi trong node).
- Dự kiến Failed khi thực thi: tên thẻ, tên menu trên màn hình khác SRS (#5, #24); "Tổng Số Loại Hoa", "Số Tin Tức" hiện `--` (#21, #22).

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 77 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
