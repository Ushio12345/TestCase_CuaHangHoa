# 11 – Quản lý loại hoa (`/quan-tri/loai-hoa`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Quản trị viên xem, thêm, sửa, xóa loại hoa (danh mục của sản phẩm hoa). Tên loại bắt buộc, tối đa 100 ký tự, không trùng; không xóa được loại đang có hoa. (SRS v3 – Thêm loại hoa mới, Sửa loại hoa, Xóa loại hoa)

| Chức năng con | Sheet | ID |
|---|---|---|
| Danh sách loại hoa | `11.1 Danh sách` | `DS_` |
| Thêm loại hoa mới | `11.2 Thêm loại hoa` | `THEM_` |
| Sửa loại hoa | `11.3 Sửa loại hoa` | `SUA_` |
| Xóa loại hoa | `11.4 Xóa loại hoa` | `XOA_` |

- **Tác nhân:** Quản trị viên
- **Chức năng liên quan:** Trang chủ & lọc hoa (02), Tìm kiếm nâng cao (03), Chi tiết sản phẩm (04), Thống kê tổng quan (10), Sản phẩm hoa (12) (qa-log #3)

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Quản trị viên. Khách vãng lai, Thành viên bị chặn (trang: chuyển về `/quan-tri/dang-nhap`; thêm / sửa / xóa: lỗi 401) · Dev phụ trách: không theo dõi | SRS ma trận quyền · qa-log #1 |
| What | Xem, thêm, sửa, xóa loại hoa; đầu vào: `ten_loai`; đầu ra: danh sách loại, thông báo FC_27 – FC_29; dữ liệu test: loại chưa có hoa, loại có hoa Hiển thị / Ẩn / đã xóa | SRS v3 |
| Where | Web Chrome desktop – https://training-web-flower-sale.vercel.app/quan-tri/loai-hoa; tablet 768px, mobile 375px | docs/test-plan.md |
| When | Build test / go-live: không theo dõi | qa-log #1 |
| Why | Danh mục nền cho sản phẩm, trang khách và tìm kiếm → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW | SRS, docs/test-plan.md |
| How | Đối chiếu màn hình với `SELECT * FROM loai_hoa` và `SELECT COUNT(*) FROM hoa WHERE ma_loai = …` | SRS thiết kế CSDL |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Nhãn, tên nút | Theo SRS (#2) |
| Thẻ loại hoa | `#n`, tên, `ID: #n`, nút sửa, xóa (#4) |
| Danh sách | `ma_loai` tăng dần, không phân trang; trống → một dòng báo trống (#5 – #7) |
| Tên loại hoa | Bắt buộc, 1 – 100 ký tự, chặn gõ / dán quá 100, cắt khoảng trắng đầu / cuối (#8 – #11); khoảng trắng liên tiếp ở giữa giữ nguyên (#37) |
| Ký tự được phép | Chữ có dấu, số, khoảng trắng, `. _ ; - , : ( ) / '`; khác → "Tên loại hoa không hợp lệ" (#12, #13) |
| Trùng tên | Không phân biệt hoa / thường → FC_28; chỉ khác dấu thì không trùng (#14, #15) |
| Thêm | Lỗi hiện dưới ô, giữ giá trị; thành công → form đóng, loại mới ở cuối; lỗi hệ thống → FC_28 (#16 – #21) |
| Sửa | Sửa ngay trên thẻ, nút "Cập nhật" / "Hủy"; quy tắc tên như Thêm; giữ nguyên tên thì không báo trùng (#22 – #29); lỗi hệ thống → thông báo lỗi, giữ tên cũ (#39) |
| Xóa | Hộp thoại "Xác nhận xóa" / "Hủy", Esc / bấm ra ngoài không đóng; thành công → "Đã xoá thành công" (#30, #34); lỗi hệ thống → popup báo lỗi (#40) |
| Loại còn hoa | Hoa Hiển thị hoặc Ẩn → không xóa, "Loại đang có hoa. Không được xoá" (#31, #33) |
| Xóa hết hoa trong loại | Loại vẫn còn, chỉ mất khi Quản trị viên bấm xóa loại (#38) |
| Loại chỉ còn hoa đã xóa | Xóa được, hoa đó có `ma_loai = NULL` (#32, qa-log 12 #75) |
| Hoa Ẩn và hoa đã xóa | Ẩn: `trang_thai = 0`, `isDelete = 0` · Đã xóa: `isDelete = 1` (#38, qa-log 12 #76) |
| Phân quyền | Không có quyền quản trị → trang chuyển về `/quan-tri/dang-nhap`, thêm / sửa / xóa trả 401 (SRS ma trận) |

**Trạng thái Q&A:** 40 câu – 40 ✅. Chi tiết: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
| --- | --- | --- |
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [11.1 Danh sách](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1748198579#gid=1748198579) · [11.2 Thêm loại hoa](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=607874887#gid=607874887) · [11.3 Sửa loại hoa](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=403594896#gid=403594896) · [11.4 Xóa loại hoa](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=992192858#gid=992192858) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Chức năng con | Function | Validation | UI | Phân quyền | Ảnh hưởng | Tổng |
|---|---|---|---|---|---|---|
| 11.1 Danh sách | 9 | – | 12 | 3 | – | 24 |
| 11.2 Thêm loại hoa | 13 | 17 | 14 | 2 | 5 | 51 |
| 11.3 Sửa loại hoa | 14 | 12 | 11 | 2 | 6 | 45 |
| 11.4 Xóa loại hoa | 18 | – | 12 | 2 | 6 | 38 |
| **Tổng** | **54** | **29** | **49** | **9** | **17** | **158** (HIGH 80 · MEDIUM 29 · LOW 49) |

- Test Design sinh cùng nguồn với Test Case (1 node ↔ 1 TC, ID ghi trong node).
- Không viết lại TC đã có: chặn truy cập trang (09 TC_61, TC_62, TC_28), "Tổng Số Loại Hoa" (10 TC_75, TC_76).
- Dự kiến Failed khi thực thi: tên nút, nhãn, gợi ý trên màn hình khác SRS (#2); gọi trực tiếp `addCategory` (lỗi cố ý số 7).
- SRS chưa có cột `isDelete` (srs-review #147) → xác nhận Dev đã thêm cột trước khi thực thi.

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 158 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
