# 13 – Quản lý đơn đặt hàng (`/quan-tri/don-hang`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Quản trị viên xem danh sách đơn đặt hàng, xem chi tiết đơn, xác nhận đơn đã giao (Chưa giao → Đã giao, ghi `ngay_gh`) và xóa đơn đã giao; đơn chưa giao bị chặn xóa (BR-03, FC_33). (SRS v3 – Quản lý đơn đặt hàng: Xác nhận giao đơn hàng, Xóa đơn hàng)

| Chức năng con | Sheet | ID |
|---|---|---|
| Danh sách đơn đặt hàng | `13.1 Danh sách` | `DS_` |
| Xác nhận giao đơn hàng | `13.2 Xác nhận giao` | `GIAO_` |
| Xóa đơn hàng | `13.3 Xóa đơn hàng` | `XOA_` |
| Chi tiết đơn hàng | `13.4 Chi tiết đơn hàng` | `CT_` |

- **Tác nhân:** Quản trị viên
- **Chức năng liên quan:** Thanh toán và đặt hàng (07), Đăng nhập quản trị (09), Thống kê tổng quan (10), Sản phẩm hoa (12), Quản lý thành viên (14) (qa-log #3)

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Quản trị viên. Khách vãng lai, Thành viên bị chặn (trang: chuyển về `/quan-tri/dang-nhap`; xác nhận / xóa: lỗi 401) · Dev phụ trách: không theo dõi | SRS ma trận quyền · qa-log #1 |
| What | Xem danh sách, chi tiết đơn; xác nhận đã giao (`hien_trang` 0 → 1, `ngay_gh = NOW()`); xóa đơn đã giao (xóa `ct_don_dat_hang` rồi `don_dat_hang`); chặn xóa đơn chưa giao (FC_33). Dữ liệu test: đơn chưa giao / đã giao, đơn nhiều sản phẩm, đơn có hoa đã xóa, đơn không có chi tiết, nơi giao 200 ký tự, 0 / 19 / 20 / 21 / 61 đơn, thành viên chỉ có 1 đơn | SRS v3 |
| Where | Web Chrome desktop – https://training-web-flower-sale.vercel.app/quan-tri/don-hang; tablet 768px, mobile 375px | docs/test-plan.md |
| When | Build test / go-live: không theo dõi | qa-log #1 |
| Why | Trạng thái đơn quyết định doanh thu (10) và việc xóa thành viên (14 – BR-04) → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW | SRS, docs/test-plan.md |
| How | Đối chiếu màn hình với `SELECT ma_dh, hien_trang, ngay_gh FROM don_dat_hang …` và `SELECT * FROM ct_don_dat_hang WHERE ma_dh = …`; gọi trực tiếp `updateOrderStatus` / `deleteOrder` bằng DevTools / Postman | SRS thiết kế CSDL, test-design.md |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Nhãn, tên nút | Theo SRS: "Quản lý đơn đặt hàng", "Chưa giao" (cam), "Đã giao hàng" (xanh), "Xác nhận đã giao", "Xóa" (#2) |
| Cột danh sách | Mã ĐH (`#ma_dh`), Khách hàng (`ho_kh ten_kh`), Ngày đặt (`dd/MM/yyyy HH:mm`), Nơi giao, Trạng thái, Hành động; không có tổng tiền, ngày giao (#4 – #7, #17) |
| Nơi giao | 1 dòng, cắt `...` theo độ rộng cột; xem đầy đủ ở trang chi tiết (#8, #41) |
| Thứ tự, phân trang | `ngay_dh` giảm dần; 20 đơn / trang, `< 1 2 3 ... cuối >`, ≤ 3 trang không có `...`; trang giữa `< 1 ... 4 5 6 ... 10 >` (#52); `<` disable ở trang 1, `>` disable ở trang cuối; ≤ 20 đơn ẩn thanh phân trang; trống → "Chưa có đơn hàng nào."; không tìm / lọc (#9 – #12, #39, #40, #47) |
| Real time | Đơn mới, đơn được xác nhận / bị xóa ở tab khác tự cập nhật, không cần tải lại (#14, #46) |
| Chi tiết đơn | Bấm dòng → trang chi tiết riêng: thông tin chung (mã, khách hàng, ngày đặt, nơi giao đầy đủ, trạng thái) + hoa, đơn giá (`gia_ban`), số lượng, thành tiền, tổng tiền; hoa đã xóa làm mờ, vẫn tính tổng tiền; ảnh lỗi / trống → alt tên hoa; đơn không có chi tiết → hiển thị phù hợp; nút "Trở về" về danh sách; mã đơn không tồn tại / không hợp lệ → trang 404 (#13, #35, #36, #41 – #43, #45, #49, #50) |
| Xác nhận giao | Popup xác nhận (nút "Xác nhận giao" / "Đóng"; Esc / bấm ra ngoài đóng popup) → popup thành công (nội dung phù hợp); không đổi ngược; đơn đã xác nhận / đã xóa / lỗi hệ thống → báo lỗi, CSDL không đổi; gọi trực tiếp sai tham số → từ chối (#15 – #23, #37, #38, #48) |
| Xóa | Nút "Xóa" ở mọi đơn; đơn chưa giao → popup FC_33 ngay, máy chủ cũng chặn; thành công → "Đã xoá thành công", dòng biến mất ngay; lỗi giữa 2 lệnh DELETE → rollback; lỗi hệ thống → popup báo lỗi; xóa đơn duy nhất ở trang cuối → ở lại trang đó, không còn đơn; có hộp thoại xác nhận (nội dung phù hợp, nút "Xác nhận xóa" / "Đóng", Esc / bấm ra ngoài đóng); đơn đã bị xóa ở tab khác → lỗi "Không tìm thấy đơn hàng" (#24 – #34, #44, #51) |
| Phân quyền | Không có quyền quản trị → trang chuyển về `/quan-tri/dang-nhap`, xác nhận / xóa trả 401 (SRS ma trận) |

**Trạng thái Q&A:** 52 câu – 52 ✅ · 0 ❓. Chi tiết: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
| --- | --- | --- |
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [13.1 Danh sách](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=369879460#gid=369879460) · [13.2 Xác nhận giao](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=987881464#gid=987881464) · [13.3 Xóa đơn hàng](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1422109148#gid=1422109148) · [13.4 Chi tiết đơn hàng](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=32952702#gid=32952702) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Chức năng con | Function | Validation | UI | Phân quyền | Ảnh hưởng | Tổng |
|---|---|---|---|---|---|---|
| 13.1 Danh sách | 32 | – | 18 | 7 | 3 | 60 |
| 13.2 Xác nhận giao | 17 | 9 | 12 | 3 | 4 | 45 |
| 13.3 Xóa đơn hàng | 22 | 5 | 13 | 3 | 7 | 50 |
| 13.4 Chi tiết đơn hàng | 18 | – | 13 | 2 | 4 | 37 |
| **Tổng** | **89** | **14** | **56** | **15** | **18** | **192** (HIGH 122 · MEDIUM 14 · LOW 56) |

- Test Design sinh cùng nguồn với Test Case (1 node ↔ 1 TC, ID ghi trong node); Không còn node `[Cần xác nhận BA/PO]`.
- TC trùng module khác vẫn viết để phủ đủ case: 07 TC_81, TC_85 – TC_88 · 09 TC_28, TC_61, TC_62 · 10 TC_27, TC_63 – TC_65, TC_73.
- Dự kiến Failed khi thực thi: tiêu đề / menu khác SRS (#2, srs-review #149); `/api/orders` lộ đơn người khác (lỗi cố ý số 11).

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 192 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
