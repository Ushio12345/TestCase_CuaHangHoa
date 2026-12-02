# 16 – Tìm kiếm sản phẩm hoa (`/tim-kiem`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Người dùng nhập từ khóa vào ô tìm kiếm ở thanh đầu trang hoặc trang `/tim-kiem`, nhấn Enter hoặc bấm biểu tượng tìm kiếm; hệ thống tìm sản phẩm hoa có tên khớp từ khóa và hiển thị danh sách. Không có kết quả → FC_37. (SRS v3 – 4.1.2 Tìm kiếm sản phẩm hoa; lỗi cố ý số 10)

- **Tác nhân:** Khách vãng lai, Thành viên, Quản trị viên (SRS v3 4.1.2)
- **Chức năng liên quan:** Xem trang chủ & lọc hoa (02), Tìm kiếm nâng cao (03), Chi tiết sản phẩm & thêm vào giỏ (04)
- **Ghi chú:** tách khỏi module 03 (03 chỉ gồm `/tim-kiem-nang-cao`).

## Tài liệu

| Tài liệu | File |
|---|---|
| Test Case | [test-cases.xlsx](test-cases.xlsx) – bản Excel Online `Search_Test_Cases.xlsx` (28/11), giữ nguyên |
| Test Design | Chưa có |
| Q&A | Chưa có |

## Thống kê Test Case

| Nhóm – Kịch bản | Số TC |
|---|---|
| Function – Tìm kiếm | 9 |
| Function – Danh sách | 2 |
| Function – Phân trang | 3 |
| Function – function tìm kiếm | 2 |
| Function – Tìm kiếm bằng Từ khoá phổ biến | 2 |
| Validate – Textbox tìm kiếm | 8 |
| Validate – Button tìm kiếm | 1 |
| UI – Header · Container · Footer | 4 · 3 · 3 |
| Phân Quyền – Guest & User | 2 |
| **Tổng** | **39** (HIGH 18 · MEDIUM 10 · LOW 11) |

ID `TC_SEARCH_01` – `TC_SEARCH_39`, sheet `Sheet1`, có thêm cột "Android Results". Chưa có nhóm Ảnh hưởng.

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 39 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
