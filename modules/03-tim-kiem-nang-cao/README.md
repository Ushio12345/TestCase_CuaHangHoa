# 03 – Tìm kiếm nâng cao (`/tim-kiem-nang-cao`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Người dùng tìm sản phẩm hoa theo nhiều tiêu chí kết hợp – Tên sản phẩm, Mô tả, Loại hoa – rồi xem "Kết quả (n)" và danh sách hoa phù hợp, từ đó mở chi tiết hoặc thêm vào giỏ hàng. (SRS v3 – 4.1.3 Tìm kiếm nâng cao, trang 13–14; liên quan 4.1.2 Tìm kiếm sản phẩm hoa: FC_37, lỗi cố ý số 10)

- **Tác nhân:** Khách vãng lai, Thành viên (SRS v3 4.1.3); Quản trị viên không vào được → popup, về trang chủ `/` (qa-log #17)
- **Chức năng liên quan:** Xem trang chủ & lọc hoa, Chi tiết sản phẩm & thêm vào giỏ, Quản lý sản phẩm hoa, Quản lý loại hoa
- **Ngoài phạm vi:** trang `/tim-kiem` (ô từ khóa đơn) và khung "Tìm kiếm nhanh" ở cột phải – xem [module 16](../16-tim-kiem-san-pham/README.md); các khối khác trên trang ("Giá sản phẩm", "Thống kê", "Hoa đặc biệt", Thành viên) – test ở module 02 (qa-log #14)

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Khách vãng lai, Thành viên (SRS v3 4.1.3). Quản trị viên: 4.1.3 không liệt kê nhưng ma trận phân quyền cho phép, BA/PO chốt không vào được → popup, về trang chủ `/` · Dev phụ trách: không theo dõi | SRS v3 4.1.3, ma trận quyền "Tìm kiếm & lọc hoa" · qa-log 02 #30 · qa-log #16, #17 |
| What | Tìm kiếm nâng cao; đầu vào: Tên sản phẩm, Mô tả (ô nhập, tối đa 200, chữ / số / khoảng trắng), Loại hoa (danh sách chọn, mặc định "Tất cả các loài") – nhập 1 hoặc nhiều tiêu chí, trống thì bỏ qua; đầu ra: "Kết quả (n)" + thẻ (ảnh, loại hoa, tên, giá, mô tả cắt 20 ký tự, "Chi tiết", "Thêm vào giỏ") của hoa `trang_thai = 1`, `isDelete = 0` thỏa đồng thời các tiêu chí, 10 hoa / trang; không có kết quả → "Kết quả (0)" + FC_37; ký tự không hợp lệ → lỗi dưới ô; trống cả 3 → không tìm; dữ liệu test: hoa tên / mô tả có dấu, chữ hoa, cụm nhiều từ, > 20 ký tự; hoa Ẩn và hoa xóa mềm khớp điều kiện; loại có / không có hoa; ≥ 21 hoa cùng từ khóa | SRS v3 4.1.3 · qa-log 12 #45, #74 · qa-log #1 – #45 |
| Where | Web; Chrome desktop – https://training-web-flower-sale.vercel.app/tim-kiem-nang-cao; tablet 768px, mobile 375px (DevTools) | docs/test-plan.md |
| When | Build test / go-live: không theo dõi | qa-log #16 |
| Why | Bước đầu của luồng mua hàng (tìm → chi tiết → giỏ hàng) → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW. Lỗi cố ý số 10 không áp cho trang nâng cao (#25, #33) | SRS v3 4.1.3 · docs/test-plan.md |
| How | Nhập tiêu chí → bấm "Tìm kiếm" (hoặc Enter ở ô Tên sản phẩm, Mô tả – #47, #48) → so "Kết quả (n)" và danh sách với query, ví dụ: `SELECT ma_hoa, ten_hoa FROM hoa WHERE ten_hoa ILIKE '%<ten>%' AND mo_ta ILIKE '%<mota>%' AND ma_loai = <loai> AND trang_thai = 1 ORDER BY ngay_d DESC, ten_hoa ASC;` (bỏ điều kiện của tiêu chí trống; ILIKE: không phân biệt hoa / thường, phân biệt dấu, khớp cả cụm) | SRS v3 4.1.3 bước 3 · qa-log #10, #19 – #21 · test-design.md |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Tác nhân | Khách vãng lai, Thành viên (SRS v3 4.1.3); Quản trị viên mở trang → popup, về trang chủ `/` (#17) |
| Vào trang | Link "Tìm kiếm nâng cao" ở khối "Tìm kiếm nhanh" (cột phải) hoặc mở `/tim-kiem-nang-cao` (SRS v3 4.1.3 B1) |
| Tiêu chí | Tên sản phẩm, Mô tả, Loại hoa; nhập 1 hoặc nhiều tiêu chí; trống thì bỏ qua; kết hợp **đồng thời** (AND); URL `/tim-kiem-nang-cao?ten=...&mota=...&loai=...` (SRS v3 4.1.3 B2, B3; #2, #7) |
| Trống cả 3 tiêu chí | Không thực hiện tìm kiếm, không hiển thị kết quả (SRS v3 4.1.3 Ghi chú; #2) |
| Khớp Tên sản phẩm / Mô tả | Gần đúng – chứa từ khóa; nhiều từ → khớp **cả cụm đúng thứ tự**; không phân biệt chữ hoa / thường; **phân biệt** có dấu / không dấu (#3, #19 – #21, #27 – #29) |
| Khoảng trắng | Không cắt đầu / cuối, không gộp khoảng trắng giữa từ; toàn khoảng trắng **không** coi là trống → vẫn tìm (#22, #30) |
| Độ dài | Tối đa **200** ký tự mỗi ô; vượt quá → chặn (gõ / dán); không có tối thiểu (#23, #31) |
| Ký tự hợp lệ | Chữ (kể cả có dấu), số, khoảng trắng; ký tự khác (`%` `_` `'` `<script>` emoji) → bấm "Tìm kiếm" thì hiện lỗi **dưới ô** đó, **không** tìm; nội dung lỗi không cố định; cả 2 ô sai → lỗi dưới cả 2 ô (#24, #32, #44 – #46) |
| Lỗi cố ý số 10 | Không áp cho trang nâng cao; không test qua URL (#25, #33) |
| Loại hoa | Mặc định "Tất cả các loài"; gồm mọi loại trong `loai_hoa` (kể cả loại chưa có hoa), thứ tự như Danh mục = thứ tự thêm (`ma_loai` tăng dần) (SRS v3 4.1.3; #8; qa-log 02 #28); `loai` trên URL không hợp lệ → "Kết quả (0)" + FC_37 (#36) |
| Danh mục bên trái | Tô sáng theo Loại hoa đã chọn; tìm xong → tô sáng "Tất cả các loại hoa" (#51); bấm một loại → sang `/hoa?loai=N` (#18) |
| Phím Enter | Ở ô Tên sản phẩm, Mô tả → tìm như bấm "Tìm kiếm"; ở Loại hoa → chỉ mở / chọn danh sách (#47 – #49) |
| Sau khi tìm | Ô Tên sản phẩm, Mô tả xóa trắng; Loại hoa về "Tất cả các loài"; F5 / Back giữ kết quả; mở trực tiếp URL `?ten=` / `?mota=` / `?loai=N` → tìm theo tham số (#26, #34, #35) |
| Kết quả | "Kết quả (n)", n = **tổng** số hoa phù hợp; thứ tự như `/hoa` mặc định "Mới nhất" (`ngay_d` mới nhất trước, trùng ngày → tên A → Z); không có ô Sắp xếp (SRS v3 4.1.3 B4; #10; qa-log 02 #20, #27) |
| Thẻ kết quả | Ảnh, loại hoa, tên, giá bán, mô tả, nút "Chi tiết", "Thêm vào giỏ"; tên và mô tả tối đa **20** ký tự rồi "…", không tooltip; ảnh lỗi / trống → alt = tên hoa (SRS v3 4.1.3 B4; #11) |
| Phân trang | **10** sản phẩm / trang; chỉ hiện khi kết quả **> 10**; dạng `< 1 2 3 >` như `/hoa`, trang giữa `< 1 ... 4 5 6 ... 10 >` (#50); trang 1 nút `<` disable, trang cuối nút `>` disable; URL không có tham số trang; tìm với tiêu chí mới, F5 / Back khi ở trang ≥ 2 → về trang 1 (#10, #37 – #42) |
| Hoa trong kết quả | Chỉ `trang_thai = 1`, `isDelete = 0`; hoa Ẩn / đã xóa (xóa mềm) không hiện (SRS v3 4.1.3 B3; qa-log 12 #45, #74) |
| Định dạng giá | `150.000đ` (SRS – Định dạng tiền tệ; qa-log 02 #10) |
| Không có kết quả | Vẫn hiện "Kết quả (0)"; FC_37 "Không có sản phẩm nào thỏa mãn các tiêu chí đã nhập" **dưới khung tìm kiếm** (SRS v3 4.1.3; #9, #43) |

**Trạng thái Q&A:** 51 câu – 47 ✅ · 4 ⤵.

Chi tiết câu hỏi và trả lời: [qa-log.md](qa-log.md).

## Tài liệu

| Tài liệu | Xem online | File |
| --- | --- | --- |
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [03 Tìm kiếm nâng cao](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1466891570#gid=1466891570) | [test-cases.xlsx](test-cases.xlsx) – sheet `Test Case` (`TC_01…TC_125`), `Tổng hợp`, `Test Data & Hướng dẫn` |

## Thống kê Test Case

| Kịch bản chính | Số TC |
|---|---|
| FUNCTION – Kiểm tra truy cập màn hình Tìm kiếm nâng cao | 2 |
| FUNCTION – Tìm kiếm thành công khi nhập 1 tiêu chí | 3 |
| FUNCTION – Tìm kiếm thành công khi kết hợp nhiều tiêu chí | 5 |
| FUNCTION – Kiểm tra chức năng tìm kiếm bằng nút Tìm Kiếm và Enter | 7 |
| FUNCTION – Tìm kiếm thất bại khi có trường không hợp lệ | 3 |
| FUNCTION – Không thực hiện tìm kiếm khi để trống cả 3 tiêu chí | 1 |
| FUNCTION – Hiển thị kết quả tìm kiếm | 7 |
| FUNCTION – Phân trang kết quả tìm kiếm | 8 |
| FUNCTION – Trạng thái form và kết quả sau khi tìm kiếm | 8 |
| FUNCTION – Thao tác trên thẻ kết quả | 3 |
| VALIDATION – Kiểm tra ô Tên sản phẩm | 17 |
| VALIDATION – Kiểm tra ô Mô tả | 17 |
| VALIDATION – Kiểm tra Loại hoa | 4 |
| UI – Giao diện mặc định | 9 |
| UI – Behavior | 9 |
| UI – Responsive | 2 |
| PHÂN QUYỀN – Tìm kiếm nâng cao theo từng tác nhân | 4 |
| ẢNH HƯỞNG – Kết quả tìm kiếm cập nhật khi Quản trị viên thay đổi sản phẩm hoa | 8 |
| ẢNH HƯỞNG – Danh sách Loại hoa cập nhật khi Quản trị viên thay đổi loại hoa | 3 |
| **Tổng** | **120** (HIGH 62 · MEDIUM 38 · LOW 20) |

> 02/12: cập nhật theo bản Excel Online `TestCase_Tim_Kiem_Nang_Cao.xlsx` (28/11), giữ nguyên nội dung: bỏ TC tìm tiêu chí mới khi ở trang 2, 2 TC `' OR '1'='1`, TC Danh mục cột trái; thêm 1 TC "Thêm vào giỏ" trên nhiều thẻ (trùng ID TC_43 → đổi thành TC_123 ngày 23/12). 23/12: thêm lại phần Danh mục bên trái (TC_121, TC_122). Bỏ TC_92 (trùng TC_26), điền Test Environment. Trang `/tim-kiem` tách sang [module 16](../16-tim-kiem-san-pham/README.md).

Form checklist (Function): 3 trường đều O → case "chỉ nhập trường R" và "thiếu 1 trường R" không áp dụng. Expected so với Query Data (N = số dòng) trên môi trường test, không ghi cứng số lượng / tên hoa; data cần chuẩn bị ghi ở Pre-conditions và sheet `Test Data & Hướng dẫn`. Sai lệch app 27/11 dự kiến Failed khi thực thi: Loại hoa sắp A → Z (#8), nhập `%` ra toàn bộ hoa (#24), không hiện FC_37 / "Kết quả (0)" (#9), giá `880.000 đ` (#11), ô giữ giá trị sau khi tìm (#26).

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 120 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
