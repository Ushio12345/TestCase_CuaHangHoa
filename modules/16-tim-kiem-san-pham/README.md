# 16 – Tìm kiếm sản phẩm hoa (`/tim-kiem`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Người dùng nhập từ khóa ở trang `/tim-kiem` hoặc khối "Tìm Kiếm Nhanh", nhấn Enter hoặc bấm nút tìm; hệ thống hiển thị các hoa có tên chứa từ khóa ở trang kết quả `/hoa?keyword=…`. Không có kết quả → FC_37. (SRS v3 – 4.1.2 Tìm kiếm sản phẩm hoa; lỗi cố ý số 2, số 10)

- **Tác nhân:** Khách vãng lai, Thành viên, Quản trị viên (SRS v3 4.1.2)
- **Chức năng liên quan:** Xem trang chủ & lọc hoa (02), Tìm kiếm nâng cao (03), Chi tiết sản phẩm & thêm vào giỏ (04), Quản lý loại hoa (11), Quản lý sản phẩm hoa (12)
- **Ngoài phạm vi:** trang `/tim-kiem-nang-cao` (xem [module 03](../03-tim-kiem-nang-cao/README.md)); logo, menu, footer chung

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Khách vãng lai, Thành viên, Quản trị viên (đều được phép) · Dev phụ trách: không theo dõi | SRS ma trận quyền · qa-log #1, #27 |
| What | Tìm hoa theo tên; đầu vào: 1 từ khóa (tối đa 200 ký tự, chữ, số, khoảng trắng); đầu ra: danh sách hoa Hiển thị có tên chứa từ khóa, hoặc FC_37; dữ liệu test: xem sheet Test Data & Hướng dẫn | SRS 4.1.2 · qa-log |
| Where | Web Chrome desktop, 768px, 375px; `/tim-kiem`, khối "Tìm Kiếm Nhanh", `/hoa?keyword=…` | docs/test-plan.md · qa-log #2 |
| When | Có build test, go-live: không theo dõi | qa-log #1 |
| Why | Đường chính để khách tìm hoa rồi mua hàng → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW | SRS, docs/test-plan.md |
| How | Tìm từ khóa → so danh sách, dòng đếm, thứ tự với `SELECT ma_hoa, ten_hoa, gia, ngay_d FROM hoa WHERE ten_hoa ILIKE '%<từ khóa>%' AND trang_thai = 1 AND isDelete = 0 ORDER BY ngay_d DESC, ten_hoa ASC;` | test-design.md |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Nơi tìm | Trang `/tim-kiem` (nút "Tìm kiếm") và khối "Tìm Kiếm Nhanh" (nút "TÌM"); Enter như bấm nút; quy tắc 2 ô như nhau (#2) |
| Phạm vi khớp | Chỉ tên hoa, không theo loại hoa, mô tả (#3); chỉ hoa Hiển thị, chưa xóa (qa-log 12 #45, #74) |
| Kiểu khớp | Một phần tên (#4, #12); nhiều từ → cả cụm, đúng thứ tự (#6, #14); không phân biệt hoa / thường, có phân biệt dấu (#5, #13) |
| Khoảng trắng | Không cắt đầu / cuối, không gộp ở giữa; chỉ khoảng trắng → vẫn tìm (#7, #15) |
| Độ dài | Tối đa 200 ký tự, vượt quá → chặn cả gõ và dán (#8, #16) |
| Ký tự hợp lệ | Chữ, số, khoảng trắng; ký tự khác, emoji → báo lỗi dưới ô khi bấm tìm, không tìm (#9, #17) |
| Để trống | Ở lại trang, không tìm, không thông báo (#10, #18) |
| Sau khi tìm | Ô xóa trắng; tiêu đề `Kết quả cho "…"` (#11, #19) |
| Không có kết quả | FC_37 "Không có sản phẩm nào khớp với từ khóa" thay lưới; ẩn dòng đếm, phân trang; vẫn hiện ô Sắp xếp, link "Khám phá tất cả các loài hoa →" → `/hoa` (#20, #21) |
| Phân trang | 10 sản phẩm / trang; ≤ 10 → ẩn; trang 5 / 10: `< 1 ... 4 5 6 ... 10 >` (#22) |
| Kết hợp điều kiện | Từ khóa + loại hoa + khoảng giá → lọc theo tất cả (AND), theo thứ tự nào cũng vậy (#23); đang lọc mà tìm từ khóa mới → giữ loại hoa và khoảng giá (#30) |
| Bỏ điều kiện lọc | "Tất cả các loại hoa" → chỉ bỏ loại hoa, giữ từ khóa và khoảng giá (#29); bấm lại loại hoa / khoảng giá đang chọn → bỏ chọn mục đó, giữ từ khóa và điều kiện còn lại (#31, #32) |
| Sắp xếp, chuyển trang, F5 | Giữ từ khóa và kết quả (#24); mặc định Mới nhất (qa-log 02 #20, #27) |
| `/hoa?keyword=` rỗng | Toàn bộ hoa như `/hoa` (#25) |
| Từ khóa phổ biến | 4 từ cố định: Hoa hồng, Hoa cưới, Hoa sinh nhật, Hoa lan (#26) |

**Trạng thái Q&A:** 32 câu – 32 ✅.

Chi tiết câu hỏi và trả lời: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
| --- | --- | --- |
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [16 Tìm kiếm sản phẩm hoa](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=117380134#gid=117380134) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Kịch bản chính | Số TC |
|---|---|
| Function – Tìm kiếm thành công từ trang /tim-kiem và khối "Tìm Kiếm Nhanh" | 8 |
| Function – Quy tắc khớp từ khóa với tên hoa | 11 |
| Function – Không có hoa nào khớp từ khóa | 3 |
| Function – Tìm bằng "Từ khóa phổ biến" | 2 |
| Function – Danh sách kết quả và sắp xếp | 6 |
| Function – Phân trang kết quả (10 sản phẩm / trang) | 5 |
| Function – Kết hợp từ khóa với loại hoa và khoảng giá (AND) | 11 |
| Function – Tải lại trang và mở kết quả bằng URL | 3 |
| Validation – Kiểm tra ô từ khóa ở trang /tim-kiem | 17 |
| Validation – Kiểm tra ô từ khóa ở khối "Tìm Kiếm Nhanh" | 8 |
| Validation – Kiểm tra tham số keyword trên URL | 1 |
| UI – Giao diện mặc định | 9 |
| UI – Behavior | 10 |
| UI – Responsive | 4 |
| Phân quyền – Tìm kiếm theo từng tác nhân | 3 |
| Ảnh hưởng – Dữ liệu hoa và loại hoa thay đổi ở trang quản trị | 8 |
| **Tổng** | **109** (HIGH 60 · MEDIUM 26 · LOW 23) |

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 109 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |

## Đối chiếu ID cũ → ID mới

> 23/12: viết lại 39 TC từ bản Excel Online `Search_Test_Cases.xlsx` (28/11) theo template chung. Các TC cũ đều chưa chạy.

| ID cũ | ID mới |
|---|---|
| `TC_SEARCH_01` | TC_01 |
| `TC_SEARCH_02` | TC_02 |
| `TC_SEARCH_03` | TC_10 |
| `TC_SEARCH_04` | TC_32 |
| `TC_SEARCH_05` | TC_20 |
| `TC_SEARCH_06` | TC_09 |
| `TC_SEARCH_07` | TC_13 |
| `TC_SEARCH_08` | TC_20 |
| `TC_SEARCH_09` | TC_22 |
| `TC_SEARCH_10` | TC_20 |
| `TC_SEARCH_11` | TC_25 |
| `TC_SEARCH_12` | TC_31 |
| `TC_SEARCH_13` | TC_32 |
| `TC_SEARCH_14` | TC_33 |
| `TC_SEARCH_15` | TC_01 |
| `TC_SEARCH_16` | TC_02 |
| `TC_SEARCH_17` | TC_69 |
| `TC_SEARCH_18` | TC_23 |
| `TC_SEARCH_19` | TC_43 |
| `TC_SEARCH_20` | TC_47, TC_48, TC_49, TC_50, TC_51 |
| `TC_SEARCH_21` | TC_53, TC_54, TC_55, TC_56, TC_58 |
| `TC_SEARCH_22` | TC_13 |
| `TC_SEARCH_23` | TC_52 |
| `TC_SEARCH_24` | TC_12 |
| `TC_SEARCH_25` | TC_57 |
| `TC_SEARCH_26` | TC_44, TC_45, TC_46 |
| `TC_SEARCH_27` | TC_43 |
| `TC_SEARCH_28` | TC_69 |
| `TC_SEARCH_29` | Bỏ – logo / menu / footer chung, không thuộc chức năng tìm kiếm |
| `TC_SEARCH_30` | Bỏ – logo / menu / footer chung, không thuộc chức năng tìm kiếm |
| `TC_SEARCH_31` | TC_69 |
| `TC_SEARCH_32` | TC_69 |
| `TC_SEARCH_33` | TC_70, TC_75 |
| `TC_SEARCH_34` | TC_69 |
| `TC_SEARCH_35` | Bỏ – logo / menu / footer chung, không thuộc chức năng tìm kiếm |
| `TC_SEARCH_36` | Bỏ – logo / menu / footer chung, không thuộc chức năng tìm kiếm |
| `TC_SEARCH_37` | Bỏ – logo / menu / footer chung, không thuộc chức năng tìm kiếm |
| `TC_SEARCH_38` | TC_92 |
| `TC_SEARCH_39` | TC_93 |
