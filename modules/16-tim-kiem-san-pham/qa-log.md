# Q&A – Tìm kiếm sản phẩm hoa (`/tim-kiem`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

## 1. Phạm vi

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách, ngày có build test, ngày go-live? | BA/PO (23/12, rà soát): theo đề xuất QA – **không** theo dõi trong tài liệu test (như qa-log 05 #1) | ✅ |
| 2 | SRS 4.1.2 ghi ô tìm kiếm ở **thanh đầu trang**; app không có ô tìm ở đó mà có ở khối "Tìm Kiếm Nhanh" (cột phải). Test ở đâu? (srs-review #193) | BA/PO (23/12, rà soát): theo đề xuất QA – test ở **2 ô**: ô từ khóa trang `/tim-kiem` và ô ở khối **"Tìm Kiếm Nhanh"**; quy tắc của 2 ô như nhau | ✅ |
| 3 | Tìm theo **tên hoa** (SRS) hay cả **loại hoa** (gợi ý trong ô: "Nhập tên hoa, loại hoa...")? (srs-review #194) | BA/PO (23/12, rà soát): theo đề xuất QA – **chỉ tên hoa**, theo SRS 4.1.2 | ✅ |

## 2. Ô từ khóa ở trang `/tim-kiem`

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 4 | Ô từ khóa `/tim-kiem`: khớp **một phần** hay **toàn bộ** tên hoa? | BA/PO (23/12, rà soát): theo đề xuất QA – khớp **một phần** – tên hoa chứa từ khóa (như qa-log 03 #19) | ✅ |
| 5 | Ô từ khóa `/tim-kiem`: có phân biệt **hoa / thường**, **có dấu / không dấu** không? | BA/PO (23/12, rà soát): theo đề xuất QA – **không** phân biệt hoa / thường (SRS); **có** phân biệt dấu – "hong" không ra "Hồng" (như qa-log 03 #20) | ✅ |
| 6 | Ô từ khóa `/tim-kiem`: nhập **nhiều từ** thì khớp cả cụm hay từng từ? | BA/PO (23/12, rà soát): theo đề xuất QA – khớp **cả cụm, đúng thứ tự** (như qa-log 03 #21) | ✅ |
| 7 | Ô từ khóa `/tim-kiem`: **khoảng trắng** đầu / cuối, ở giữa, chỉ có khoảng trắng? | BA/PO (23/12, rà soát): theo đề xuất QA – **không** cắt đầu / cuối, **không** gộp ở giữa; chỉ khoảng trắng → **vẫn tìm** nguyên chuỗi (như qa-log 03 #22) | ✅ |
| 8 | Ô từ khóa `/tim-kiem`: **độ dài** tối đa? Nhập / dán vượt quá thì sao? | BA/PO (23/12, rà soát): theo đề xuất QA – tối đa **200** ký tự; vượt quá → **chặn** (gõ và dán) (như qa-log 03 #23) | ✅ |
| 9 | Ô từ khóa `/tim-kiem`: **ký tự đặc biệt**, emoji (`%` `_` `'` `<script>` 🌹) → chặn gõ hay báo lỗi? | BA/PO (23/12, rà soát): theo đề xuất QA – chỉ nhận **chữ, số, khoảng trắng**; ký tự khác → **báo lỗi dưới ô** khi bấm tìm / nhấn Enter, **không** tìm, nội dung lỗi không cố định (như qa-log 03 #44) | ✅ |
| 10 | Ô từ khóa `/tim-kiem`: để **trống** rồi bấm tìm / nhấn Enter? | BA/PO (23/12, rà soát): theo đề xuất QA – **ở lại trang, không tìm**, không thông báo | ✅ |
| 11 | Ô từ khóa `/tim-kiem`: tìm xong ô có **giữ** từ khóa không? | BA/PO (23/12, rà soát): theo đề xuất QA – **xóa trắng**; từ khóa hiện ở tiêu đề `Kết quả cho "…"` (như qa-log 03 #26) | ✅ |

## 3. Ô từ khóa ở khối "Tìm Kiếm Nhanh"

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 12 | Ô "Tìm Kiếm Nhanh": khớp **một phần** hay **toàn bộ** tên hoa? | BA/PO (23/12, rà soát): theo đề xuất QA – khớp **một phần** – tên hoa chứa từ khóa (như #4) | ✅ |
| 13 | Ô "Tìm Kiếm Nhanh": có phân biệt **hoa / thường**, **có dấu / không dấu** không? | BA/PO (23/12, rà soát): theo đề xuất QA – **không** phân biệt hoa / thường (SRS); **có** phân biệt dấu – "hong" không ra "Hồng" (như #5) | ✅ |
| 14 | Ô "Tìm Kiếm Nhanh": nhập **nhiều từ** thì khớp cả cụm hay từng từ? | BA/PO (23/12, rà soát): theo đề xuất QA – khớp **cả cụm, đúng thứ tự** (như #6) | ✅ |
| 15 | Ô "Tìm Kiếm Nhanh": **khoảng trắng** đầu / cuối, ở giữa, chỉ có khoảng trắng? | BA/PO (23/12, rà soát): theo đề xuất QA – **không** cắt đầu / cuối, **không** gộp ở giữa; chỉ khoảng trắng → **vẫn tìm** nguyên chuỗi (như #7) | ✅ |
| 16 | Ô "Tìm Kiếm Nhanh": **độ dài** tối đa? Nhập / dán vượt quá thì sao? | BA/PO (23/12, rà soát): theo đề xuất QA – tối đa **200** ký tự; vượt quá → **chặn** (gõ và dán) (như #8) | ✅ |
| 17 | Ô "Tìm Kiếm Nhanh": **ký tự đặc biệt**, emoji (`%` `_` `'` `<script>` 🌹) → chặn gõ hay báo lỗi? | BA/PO (23/12, rà soát): theo đề xuất QA – chỉ nhận **chữ, số, khoảng trắng**; ký tự khác → **báo lỗi dưới ô** khi bấm tìm / nhấn Enter, **không** tìm, nội dung lỗi không cố định (như #9) | ✅ |
| 18 | Ô "Tìm Kiếm Nhanh": để **trống** rồi bấm tìm / nhấn Enter? | BA/PO (23/12, rà soát): theo đề xuất QA – **ở lại trang, không tìm**, không thông báo (như #10) | ✅ |
| 19 | Ô "Tìm Kiếm Nhanh": tìm xong ô có **giữ** từ khóa không? | BA/PO (23/12, rà soát): theo đề xuất QA – **xóa trắng**; từ khóa hiện ở tiêu đề `Kết quả cho "…"` (như #11) | ✅ |

## 4. Trang kết quả (`/hoa?keyword=…`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 20 | Không có kết quả: SRS có 2 nội dung cho FC_37, dùng nội dung nào? (srs-review #86) | BA/PO (23/12, rà soát): theo đề xuất QA – **"Không có sản phẩm nào khớp với từ khóa"** (như qa-log 12 #99) | ✅ |
| 21 | FC_37 hiển thị ở đâu? Dòng đếm, phân trang, ô Sắp xếp, link "Khám phá tất cả các loài hoa →"? | BA/PO (23/12, rà soát): theo đề xuất QA – FC_37 **thay lưới** sản phẩm; **ẩn** dòng đếm và phân trang; **vẫn hiện** ô Sắp xếp (như FC_36 – qa-log 02 #11); **giữ** link → `/hoa` | ✅ |
| 22 | Mỗi trang kết quả bao nhiêu sản phẩm? Khi nào hiện phân trang? | BA/PO (23/12, rà soát): theo đề xuất QA – **10** sản phẩm / trang; ≤ 10 → **ẩn** phân trang (như qa-log 03 #37 – #41); dạng `< 1 2 3 >`, trang đầu `<` disable, trang cuối `>` disable; ở giữa: `< 1 ... 4 5 6 ... 10 >` | ✅ |
| 23 | Đang xem kết quả mà bấm một **loại hoa** hoặc **khoảng giá**? | BA/PO (23/12, rà soát): theo đề xuất QA – **giữ** từ khóa, lọc theo tất cả điều kiện (**AND**, như qa-log 02 #37); không có hoa nào thỏa → FC_37 (#20) | ✅ |
| 24 | Đổi **sắp xếp**, **chuyển trang**, **F5** ở trang kết quả? | BA/PO (23/12, rà soát): theo đề xuất QA – **giữ** từ khóa và kết quả | ✅ |
| 25 | Mở URL `/hoa?keyword=` (từ khóa rỗng)? | BA/PO (23/12, rà soát): theo đề xuất QA – hiện **toàn bộ** hoa như `/hoa` | ✅ |

## 5. Từ khóa phổ biến, phân quyền, ảnh hưởng

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 26 | "Từ khóa phổ biến" là danh sách cố định hay các từ được tìm nhiều nhất? | BA/PO (23/12, rà soát): theo đề xuất QA – **4 từ cố định**: Hoa hồng → `hồng`, Hoa cưới → `cưới`, Hoa sinh nhật → `sinh nhật`, Hoa lan → `lan` | ✅ |
| 27 | Quản trị viên vào `/tim-kiem` được không? Khung bên phải hiển thị gì? | BA/PO (23/12, rà soát): theo đề xuất QA – **vào và tìm được** (ma trận phân quyền SRS); trang khách coi như **chưa đăng nhập** (như qa-log 02 #30) | ✅ |
| 28 | Phạm vi chức năng bị ảnh hưởng? | BA/PO (23/12, rà soát): theo đề xuất QA – Quản lý sản phẩm hoa (thêm, sửa tên, đổi giá, ẩn / hiện, xóa) và Quản lý loại hoa (đổi tên loại) → kết quả tìm | ✅ |

## 6. Bổ sung khi viết Test Design (23/12)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 29 | (#23) Đang xem kết quả tìm mà bấm **"Tất cả các loại hoa"** → bỏ cả từ khóa hay giữ từ khóa? | BA/PO (24/12): **chỉ bỏ loại hoa**, giữ từ khóa và khoảng giá (AND, như qa-log 02 #40) | ✅ |
| 30 | (#23) Đang lọc theo loại / khoảng giá ở trang kết quả mà **tìm từ khóa mới** ở "Tìm Kiếm Nhanh" → giữ hay bỏ bộ lọc? | BA/PO (23/12): **giữ** bộ lọc – lọc theo tất cả điều kiện (**AND**): từ khóa mới + loại hoa + khoảng giá đang chọn (app: mất bộ lọc → ghi lỗi khi thực thi) | ✅ |
| 31 | (#23) Bấm lại **loại hoa** đang chọn ở trang kết quả thì sao? | BA/PO (24/12): **bỏ chọn** loại hoa, giữ từ khóa và khoảng giá (như qa-log 02 #44) | ✅ |
| 32 | (#23) Bấm lại **khoảng giá** đang chọn ở trang kết quả thì sao? | BA/PO (24/12): **bỏ chọn** khoảng giá, giữ từ khóa và loại hoa (như qa-log 02 #45) | ✅ |
