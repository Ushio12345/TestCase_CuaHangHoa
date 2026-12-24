# 14 – Quản lý thành viên (`/quan-tri/thanh-vien`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Quản trị viên xem danh sách thành viên, tìm theo tên đăng nhập, xem chi tiết và xóa thành viên chưa có đơn hàng; thành viên đã có lịch sử đặt hàng bị chặn xóa (BR-04, FC_34). (SRS v3 – Quản lý thành viên: Xóa thành viên khách hàng; danh sách, tìm kiếm, xem chi tiết: theo ảnh màn hình trong SRS, qa-log #4)

| Chức năng con | Sheet | ID |
|---|---|---|
| Danh sách thành viên | `14.1 Danh sách` | `DS_` |
| Tìm kiếm thành viên | `14.2 Tìm kiếm` | `TIM_` |
| Xem chi tiết thành viên | `14.3 Xem chi tiết` | `XEM_` |
| Xóa thành viên khách hàng | `14.4 Xóa thành viên` | `XOA_` |

- **Tác nhân:** Quản trị viên
- **Chức năng liên quan:** Giỏ hàng (01), Đăng ký (05), Đăng nhập (06), Thanh toán và đặt hàng (07), Cập nhật thông tin cá nhân (08), Đăng nhập quản trị (09), Thống kê tổng quan (10), Quản lý đơn đặt hàng (13) (qa-log #3)

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Quản trị viên. Khách vãng lai, Thành viên bị chặn (trang: chuyển về `/quan-tri/dang-nhap`; gọi xóa: lỗi 401) · Dev phụ trách: không theo dõi | SRS ma trận quyền · qa-log #1, #49 |
| What | Xem danh sách, tìm theo `ten_dn`, xem chi tiết, xóa thành viên chưa có đơn (`DELETE FROM khach_hang`); chặn xóa thành viên có đơn (FC_34). Dữ liệu test: thành viên 0 đơn / 1 đơn chưa giao / 1 đơn đã giao / 3 đơn / đã xóa hết đơn, đang đăng nhập, có giỏ hàng, họ tên dài 100 ký tự; 0 / 19 / 20 / 21 / 61 / 101 thành viên | SRS v3 · ảnh màn hình |
| Where | Web Chrome desktop – https://training-web-flower-sale.vercel.app/quan-tri/thanh-vien; tablet 768px, mobile 375px | docs/test-plan.md |
| When | Build test / go-live: không theo dõi | qa-log #1 |
| Why | Xóa tài khoản không hoàn tác được, ảnh hưởng đăng nhập, đơn hàng, thống kê; trang chứa dữ liệu cá nhân → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW | SRS, docs/test-plan.md |
| How | Đối chiếu màn hình với `SELECT ma_kh, ho_kh, ten_kh, ten_dn FROM khach_hang ORDER BY ma_kh` và `SELECT COUNT(*) FROM don_dat_hang WHERE ma_kh = …`; gọi trực tiếp `deleteMember` bằng DevTools / Postman | SRS thiết kế CSDL, test-design.md |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Nhãn, tên nút | Theo SRS: "Quản lý thành viên", "Xóa"; phần SRS không có theo ảnh: "XEM", "TÌM" (#2) |
| Cột danh sách | STT, Tên khách hàng (`ho_kh ten_kh` + "MÃ KH: `ma_kh`"), Tên đăng nhập, Thao tác; không có SĐT, email, địa chỉ; họ tên dài → 1 dòng, cắt `...` (#5, #6, #12) |
| Thứ tự, phân trang | `ma_kh` tăng dần; 20 thành viên / trang, `< 1 2 3 ... cuối >`, trang giữa `< 1 ... 4 5 6 ... 10 >` (#54), ≤ 20 ẩn thanh phân trang; STT chạy liên tục qua các trang; trống → một dòng báo trống; không real time (#7 – #9, #11, #13) |
| Nhãn "n KHÁCH HÀNG" | Tổng số thành viên trong CSDL; khi tìm = số kết quả (#10) |
| Tìm kiếm | Chỉ theo `ten_dn`, khớp một phần, không phân biệt hoa / thường, có dấu / không dấu; tự cắt khoảng trắng đầu / cuối; tối đa 50 ký tự (chặn gõ); ký tự đặc biệt như ký tự thường; ô trống → toàn bộ; Enter = "TÌM"; giữ từ khóa, F5 → toàn bộ; kết quả về trang 1 (#14 – #26) |
| Xem chi tiết | Trang riêng, chỉ xem: mã KH, họ, tên, tên đăng nhập, SĐT, email, địa chỉ, giới tính; không có mật khẩu (kể cả trong phản hồi), không có lịch sử đơn; nút "Trở về"; không tồn tại / đã xóa / sai mã → 404 (#27 – #33) |
| Xóa – thành công | Hộp thoại "Xác nhận xóa" / "Đóng" (Esc, bấm ra ngoài đóng) → xóa cứng, "Đã xoá thành công", dòng mất ngay, STT đánh lại, nhãn −1 (#34, #37 – #39) |
| Xóa – bị chặn | Có ít nhất 1 đơn (mọi trạng thái) → popup FC_34 "Không thể xóa thành viên đã có lịch sử đặt hàng" ngay, không qua hộp thoại; máy chủ cũng chặn; đặt hàng khi hộp thoại đang mở → FC_34 (#35, #36, #45, #47) |
| Xóa – lỗi | Đã bị xóa ở tab khác → báo lỗi, tải lại danh sách; 500 / mất mạng → popup báo lỗi, thành viên còn; `ma_kh` sai → báo lỗi, không xóa gì (#43, #44, #48) |
| Sau khi xóa | Thành viên đang đăng nhập bị đăng xuất (qa-log 06 #11, #36); tên đăng nhập, email, SĐT đăng ký lại được; giỏ hàng xóa theo (#40 – #42, #53) |
| Phân quyền | Không có quyền quản trị → trang chuyển về `/quan-tri/dang-nhap`; gọi `deleteMember` → 401 (SRS ma trận, #49) |

**Trạng thái Q&A:** 54 câu – 54 ✅ · 0 ❓. Chi tiết: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
| --- | --- | --- |
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [14.1 Danh sách](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=566829866#gid=566829866) · [14.2 Tìm kiếm](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1180608973#gid=1180608973) · [14.3 Xem chi tiết](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1222428504#gid=1222428504) · [14.4 Xóa thành viên](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=143095201#gid=143095201) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Chức năng con | Function | Validation | UI | Phân quyền | Ảnh hưởng | Tổng |
|---|---|---|---|---|---|---|
| 14.1 Danh sách | 31 | – | 16 | 7 | 4 | 58 |
| 14.2 Tìm kiếm | 20 | 18 | 12 | 2 | 2 | 54 |
| 14.3 Xem chi tiết | 15 | – | 14 | 6 | 2 | 37 |
| 14.4 Xóa thành viên | 24 | 6 | 16 | 4 | 13 | 63 |
| **Tổng** | **90** | **24** | **58** | **19** | **21** | **212** (HIGH 130 · MEDIUM 24 · LOW 58) |

- Test Design sinh cùng nguồn với Test Case (1 node ↔ 1 TC, ID ghi trong node); không còn node `[Cần xác nhận BA/PO]`.
- TC trùng module khác vẫn viết để phủ đủ case: 05 TC_123 · 06 TC_38, TC_39 · 07 TC_82, TC_89 · 08 TC_44, TC_115 · 09 TC_28, TC_61, TC_62, TC_69, TC_70 · 10 TC_04, TC_66, TC_67 · 13 GIAO_45, XOA_48, XOA_49.
- Dự kiến Failed khi thực thi: tiêu đề, menu, nút xóa khác SRS (#2, srs-review #138, #157).

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 212 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
