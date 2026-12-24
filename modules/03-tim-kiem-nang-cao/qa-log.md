# Q&A – Tìm kiếm nâng cao (`/tim-kiem-nang-cao`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm · ⤵ Đã tách thành câu hỏi theo từng trường (xem # mới ở mục D)

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> 23/12: BA/PO đồng ý đề xuất QA cho 11 câu còn mở (#12, #14, #15, #17, #18, #36, #42, #46 – #49).
>
> 28/11: BA/PO trả lời các câu #8 – #11, #19 – #41, #43 – #45 → ghi "BA/PO (28/11): …" và chuyển ✅.
>
> 27/11: SRS v3 bổ sung mục **4.1.3 Tìm kiếm nâng cao** → các câu SRS v3 trả lời được ghi "SRS v3 4.1.3: …"; phần chưa trả lời ghi "Còn hỏi: …" và giữ ❓.

## A. Phạm vi & form tìm kiếm

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Trang `/tim-kiem-nang-cao` không có trong SRS (SRS 3.5 chỉ có `/tim-kiem` với 1 ô từ khóa). QA áp quy tắc SRS 3.5 – chỉ hoa `trang_thai = 1`, FC_37 khi không có kết quả, lỗi cố ý số 10 – cho cả 3 điều kiện Tên sản phẩm, Mô tả, Loại hoa? (srs-review #76, #77) | SRS v3 4.1.3: có mục riêng; chỉ tìm hoa `trang_thai = 1`; không có kết quả → FC_37. Lỗi cố ý số 10 không nhắc ở 4.1.3 → hỏi ở #6 (srs-review #84) | ✅ |
| 2 | Cả 3 trường (Tên sản phẩm, Mô tả, Loại hoa) đều không bắt buộc? Để trống cả 3 (Loại hoa = "Tất cả các loài") rồi bấm "Tìm kiếm" → hiển thị toàn bộ hoa, chặn không tìm (thông báo gì), hay FC_37? | SRS v3 4.1.3: nhập **một hoặc nhiều** tiêu chí (không trường nào bắt buộc); tiêu chí trống được bỏ qua. Ghi chú: để trống cả 3 → **không thực hiện tìm kiếm và không hiển thị kết quả** (không thông báo) | ✅ |
| 3 | Tên sản phẩm, Mô tả: khớp một phần (chứa từ khóa)? Không phân biệt chữ hoa / thường? Có phân biệt có dấu / không dấu không (VD: "hong" có ra "Hoa Hồng" – như qa-log 12 #69)? Từ khóa nhiều từ ("hồng đỏ") khớp cả cụm hay từng từ? (srs-review #78) | SRS v3 4.1.3: so khớp **không phân biệt chữ hoa / thường** (áp dụng cho Tên sản phẩm và Mô tả). Phần còn hỏi đã tách theo trường → Tên sản phẩm #19 – #21 · Mô tả #27 – #29 | ✅ |
| 4 | Có cắt khoảng trắng đầu / cuối từ khóa không (VD: " hồng ")? Chỉ nhập khoảng trắng → coi như để trống? (srs-review #78) | Đã tách theo trường → Tên sản phẩm #22 · Mô tả #30 | ⤵ |
| 5 | Độ dài tối đa của Tên sản phẩm và Mô tả là bao nhiêu? Vượt quá thì chặn gõ hay báo lỗi (nội dung thông báo)? (srs-review #78) | Đã tách theo trường → Tên sản phẩm #23 · Mô tả #31 | ⤵ |
| 6 | Ký tự đặc biệt `%`, `_`, `'`, `<script>`, emoji: tìm như ký tự thường (VD: `%` chỉ ra hoa có tên chứa "%")? Nhập `' OR '1'='1` (lỗi cố ý số 10) → kết quả đúng mong đợi là FC_37? (srs-review #78) | Đã tách theo trường → Tên sản phẩm #24, #25 · Mô tả #32, #33 · Loại hoa (`loai` trên URL) #36 | ⤵ |
| 7 | Khi nhập nhiều điều kiện, kết quả là hoa thỏa **tất cả** điều kiện (AND) hay **một trong** các điều kiện (OR)? (srs-review #77) | SRS v3 4.1.3: thỏa mãn **đồng thời** các tiêu chí đã nhập (AND); tiêu chí để trống được bỏ qua | ✅ |
| 8 | Loại hoa: danh sách gồm "Tất cả các loài" + toàn bộ loại trong `loai_hoa` (kể cả loại chưa có hoa)? Sắp A→Z (như trang đang hiển thị) hay theo thứ tự thêm như Danh mục (qa-log 02 #28)? Mặc định là "Tất cả các loài" hay "Tất cả các loại hoa"? (srs-review #81) | SRS v3 4.1.3: mặc định **"Tất cả các loài"**. BA/PO (28/11): danh sách gồm "Tất cả các loài" + **mọi** loại trong `loai_hoa` (**kể cả loại chưa có hoa**); thứ tự **như Danh mục trang danh sách hoa** = thứ tự thêm (`ma_loai` tăng dần – qa-log 02 #28) | ✅ |

## B. Hiển thị kết quả

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 9 | Không có kết quả → FC_37 "Không tìm thấy sản phẩm phù hợp" hiển thị ở đâu (vị trí khối kết quả)? Có hiện "KẾT QUẢ (0)" không? (srs-review #79) | SRS v3 4.1.3: không có sản phẩm thỏa tiêu chí → **FC_37** (nội dung: #43). BA/PO (28/11): vẫn hiện **"Kết quả (0)"**; FC_37 hiện **dưới khung tìm kiếm**. BA/PO (23/12, rà soát) xác nhận lại: hiện "Kết quả (0)", không ẩn | ✅ |
| 10 | "KẾT QUẢ (N)": N = tổng số hoa phù hợp? Kết quả sắp theo thứ tự nào? Có phân trang (8 hoa / trang như qa-log 02 #4) và ô Sắp xếp không? (srs-review #80) | SRS v3 4.1.3: hiển thị "Kết quả (n)" và danh sách sản phẩm phù hợp. BA/PO (28/11): **n = tổng số hoa phù hợp** (không phải số hoa trên trang); thứ tự **như trang danh sách hoa** – mặc định "Mới nhất": `ngay_d` mới nhất trước, trùng ngày → tên A → Z (qa-log 02 #5, #20, #27); **không có ô Sắp xếp**; **có phân trang** kiểu `/hoa` (số trang 1, 2, 3… + nút chuyển trang), ẩn khi kết quả < 11 sản phẩm (chi tiết #37 – #42) | ✅ |
| 11 | Thẻ kết quả gồm những thông tin nào (ảnh, loại, tên, giá, mô tả)? Tên / mô tả dài cắt mấy dòng, có tooltip không? Giá theo SRS `150.000đ` (trang đang hiển thị `880.000 đ`)? Ảnh lỗi → alt = tên hoa (qa-log 02 #25)? (srs-review #80) | SRS v3 4.1.3: thẻ gồm ảnh, loại hoa, tên, giá bán, mô tả, nút "Chi tiết", "Thêm vào giỏ"; giá `150.000đ`. BA/PO (28/11): tên và mô tả hiện **tối đa 20 ký tự** rồi "…" (≤ 20 ký tự hiện đủ); **không có tooltip**; ảnh lỗi / trống → **alt = tên hoa** (như 02 #25) | ✅ |
| 12 | Nút "Chi tiết" (và bấm ảnh / tên) → `/hoa/[ma_hoa]`? Nút "Thêm vào giỏ" ở module 03 chỉ kiểm tra badge giỏ hàng (như qa-log 02 #6)? | SRS v3 4.1.3: thẻ có nút **"Chi tiết"** và **"Thêm vào giỏ"**; chức năng liên quan: Xem chi tiết sản phẩm và thêm vào giỏ hàng. BA/PO (23/12): theo đề xuất QA – "Chi tiết" / ảnh / tên → `/hoa/[ma_hoa]`; "Thêm vào giỏ" chỉ kiểm tra badge | ✅ |
| 13 | Sau khi tìm, các ô giữ giá trị đã nhập? F5 / Back / mở trực tiếp URL `?ten=&mota=&loai=` → tìm lại theo tham số? `loai` không tồn tại / là chữ → FC_37 (như qa-log 02 #12)? | SRS v3 4.1.3: tìm kiếm gọi `/tim-kiem-nang-cao?ten=...&mota=...&loai=...`. Phần còn hỏi đã tách theo trường → Tên sản phẩm #26 · Mô tả #34 · Loại hoa #35, #36 | ⤵ |
| 14 | Các khối khác trên trang – cột trái "Giá sản phẩm" (10 khoảng giá), "Thống kê"; cột phải Thành viên, "Tìm kiếm nhanh" (nút "+", link "Tìm Kiếm Nâng Cao"), "Hoa đặc biệt" – test ở module 03 hay module khác? (srs-review #82) | SRS v3 4.1.3 bước 1: vào trang bằng link "Tìm kiếm nâng cao" ở khối "Tìm kiếm nhanh" (→ test điều hướng ở 03). BA/PO (23/12): theo đề xuất QA – test ở module 02; module 03 chỉ test link vào trang | ✅ |

## C. Phân quyền & Ảnh hưởng

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 15 | Phạm vi chức năng bị ảnh hưởng – QA đề xuất: Quản lý sản phẩm hoa (thêm / sửa tên, mô tả, loại, giá, ảnh / ẩn / hiện / xóa mềm → kết quả tìm kiếm), Quản lý loại hoa (thêm / đổi tên / xóa → danh sách Loại hoa, tìm theo loại), Chi tiết sản phẩm (nút Chi tiết), Giỏ hàng (nút Thêm vào giỏ). Đúng / thiếu? | BA/PO (23/12): theo đề xuất QA – đúng phạm vi đã nêu | ✅ |
| 16 | Dev phụ trách chức năng Tìm kiếm nâng cao? Thời điểm có build test và ngày go-live? | BA/PO (10/12, theo qa-log 05 #1): không theo dõi Dev, ngày build test, go-live | ✅ |

## Bổ sung (27/11) – SRS v3

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 17 | SRS v3 4.1.3 ghi tác nhân chỉ gồm **Khách vãng lai, Thành viên**, trong khi ma trận phân quyền "Tìm kiếm & lọc hoa" cho phép cả Quản trị viên. Quản trị viên có bị chặn Tìm kiếm nâng cao không? Nếu có, chặn thế nào (ẩn link / chuyển hướng / thông báo)? Trang khách coi Quản trị viên là chưa đăng nhập (qa-log 02 #30) → phân biệt bằng cách nào? (srs-review #83) | BA/PO (23/12): theo đề xuất QA – **có**, không vào được. BA/PO (23/12, rà soát): hiện **popup** rồi chuyển về **trang chủ `/`** (thay `/quan-tri/tong-quan`) | ✅ |
| 18 | Ảnh màn hình v3: chọn Loại hoa = "Hoa Hồng" thì Danh mục bên trái tô sáng "Hoa Hồng". Danh mục có đồng bộ theo Loại hoa đã chọn không? Ngược lại, bấm một loại ở Danh mục khi đang ở trang nâng cao thì đổi Loại hoa / kết quả hay chuyển sang `/hoa?loai=N`? (srs-review #85) | BA/PO (23/12): theo đề xuất QA – Danh mục **tô sáng theo** Loại hoa đã chọn; bấm một loại ở Danh mục → sang `/hoa?loai=N` | ✅ |

## D. Câu hỏi theo từng trường (tách từ #3 – #6, #13 – 27/11)

### Tên sản phẩm (`ten`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 19 | Khớp **một phần** (VD: "hồng" ra hoa có tên sản phẩm "Hoa Hồng Đỏ") hay phải khớp **toàn bộ** tên sản phẩm? (từ #3) | BA/PO (28/11): tìm kiếm **gần đúng** – khớp **một phần** (tên sản phẩm chứa từ khóa) | ✅ |
| 20 | Có phân biệt **có dấu / không dấu** không (VD: "hong" có ra tên sản phẩm chứa "hồng" không)? (từ #3) | BA/PO (28/11): **có phân biệt** có dấu / không dấu – "hong" **không** ra tên sản phẩm chứa "hồng" | ✅ |
| 21 | Nhập **nhiều từ** (VD: "hồng đỏ"): khớp cả cụm đúng thứ tự, hay chỉ cần chứa từng từ? (từ #3) | BA/PO (28/11): khớp **cả cụm, đúng thứ tự** – "hồng đỏ" ra tên sản phẩm chứa "hồng đỏ", **không** ra tên sản phẩm chỉ chứa các từ rời ("Hồng nhung đỏ thắm") | ✅ |
| 22 | Có cắt **khoảng trắng đầu / cuối** không (VD: " hồng ")? Khoảng trắng thừa giữa các từ có được gộp không? Chỉ nhập khoảng trắng → coi như để trống (bỏ qua tiêu chí Tên sản phẩm)? (từ #4) | BA/PO (28/11): **không** cắt khoảng trắng đầu / cuối (" hồng " tìm nguyên chuỗi); **không** gộp khoảng trắng thừa giữa các từ; chỉ nhập khoảng trắng → **không** coi là trống, vẫn tìm bình thường (gần đúng). Khoảng trắng được nhập (ký tự hợp lệ: chữ, số, khoảng trắng). BA/PO (23/12, rà soát) xác nhận lại: giữ nguyên quy tắc này | ✅ |
| 23 | **Độ dài tối đa** của ô Tên sản phẩm là bao nhiêu ký tự? Nhập / dán vượt quá thì chặn gõ, tự cắt, hay báo lỗi (nội dung thông báo)? (từ #5) | BA/PO (28/11): tối đa **200** ký tự; vượt quá → **chặn** (gõ hay dán đều không nhập được ký tự thứ 201). Không có độ dài tối thiểu (trường không bắt buộc) | ✅ |
| 24 | **Ký tự đặc biệt** `%`, `_`, `'`, `<script>`, emoji: tìm như ký tự thường (VD: `%` chỉ ra hoa có tên sản phẩm chứa "%", không ra toàn bộ)? (từ #6) | BA/PO (28/11): **chỉ chấp nhận chữ (kể cả chữ có dấu tiếng Việt) và số** (cùng khoảng trắng – #22); `%`, `_`, `'`, `<script>`, emoji **không hợp lệ** → báo lỗi (#44) | ✅ |
| 25 | Nhập `' OR '1'='1` vào ô Tên sản phẩm (cùng kiểu lỗi cố ý số 10): kết quả đúng mong đợi là FC_37 (tìm như chuỗi thường)? (từ #6; srs-review #84) | BA/PO (28/11): `' OR '1'='1` chứa ký tự không hợp lệ → báo lỗi như #44; **không cần** test qua URL; lỗi cố ý số 10 không áp cho trang nâng cao | ✅ |
| 26 | Sau khi tìm, ô Tên sản phẩm có **giữ giá trị** đã nhập không? F5 / Back → giữ giá trị và kết quả? Mở trực tiếp URL `?ten=...` → tự điền ô và tìm theo tham số? (từ #13) | BA/PO (28/11): sau khi tìm **xóa trắng** ô Tên sản phẩm; F5 / Back → **giữ kết quả** tìm (ô vẫn trống); mở trực tiếp URL `?ten=...` → **tìm theo tham số** (ô vẫn trống) | ✅ |

### Mô tả (`mota`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 27 | Khớp **một phần** (VD: "tươi" ra hoa có mô tả "Hoa tươi nhập trực tiếp từ vườn Đà Lạt") hay phải khớp **toàn bộ** mô tả? (từ #3) | BA/PO (28/11): tìm kiếm **gần đúng** – khớp **một phần** (mô tả chứa từ khóa) | ✅ |
| 28 | Có phân biệt **có dấu / không dấu** không (VD: "tuoi" có ra mô tả chứa "tươi" không)? (từ #3) | BA/PO (28/11): **có phân biệt** có dấu / không dấu – "tuoi" **không** ra mô tả chứa "tươi" | ✅ |
| 29 | Nhập **nhiều từ** (VD: "hoa tươi"): khớp cả cụm đúng thứ tự, hay chỉ cần chứa từng từ? (từ #3) | BA/PO (28/11): khớp **cả cụm, đúng thứ tự** – "hoa tươi" ra mô tả chứa "hoa tươi", **không** ra mô tả chỉ chứa các từ rời ("Hoa hồng tươi") | ✅ |
| 30 | Có cắt **khoảng trắng đầu / cuối** không (VD: " tươi ")? Khoảng trắng thừa giữa các từ có được gộp không? Chỉ nhập khoảng trắng → coi như để trống (bỏ qua tiêu chí Mô tả)? (từ #4) | BA/PO (28/11): **không** cắt khoảng trắng đầu / cuối (" tươi " tìm nguyên chuỗi); **không** gộp khoảng trắng thừa giữa các từ; chỉ nhập khoảng trắng → **không** coi là trống, vẫn tìm bình thường (gần đúng). Khoảng trắng được nhập (ký tự hợp lệ: chữ, số, khoảng trắng). BA/PO (23/12, rà soát) xác nhận lại: giữ nguyên quy tắc này | ✅ |
| 31 | **Độ dài tối đa** của ô Mô tả là bao nhiêu ký tự? Nhập / dán vượt quá thì chặn gõ, tự cắt, hay báo lỗi (nội dung thông báo)? (từ #5) | BA/PO (28/11): tối đa **200** ký tự; vượt quá → **chặn** (gõ hay dán đều không nhập được ký tự thứ 201). Không có độ dài tối thiểu (trường không bắt buộc) | ✅ |
| 32 | **Ký tự đặc biệt** `%`, `_`, `'`, `<script>`, emoji: tìm như ký tự thường (VD: `%` chỉ ra hoa có mô tả chứa "%", không ra toàn bộ)? (từ #6) | BA/PO (28/11): **chỉ chấp nhận chữ (kể cả chữ có dấu tiếng Việt) và số** (cùng khoảng trắng – #30); `%`, `_`, `'`, `<script>`, emoji **không hợp lệ** → báo lỗi (#45) | ✅ |
| 33 | Nhập `' OR '1'='1` vào ô Mô tả (cùng kiểu lỗi cố ý số 10): kết quả đúng mong đợi là FC_37 (tìm như chuỗi thường)? (từ #6; srs-review #84) | BA/PO (28/11): `' OR '1'='1` chứa ký tự không hợp lệ → báo lỗi như #45; **không cần** test qua URL; lỗi cố ý số 10 không áp cho trang nâng cao | ✅ |
| 34 | Sau khi tìm, ô Mô tả có **giữ giá trị** đã nhập không? F5 / Back → giữ giá trị và kết quả? Mở trực tiếp URL `?mota=...` → tự điền ô và tìm theo tham số? (từ #13) | BA/PO (28/11): sau khi tìm **xóa trắng** ô Mô tả; F5 / Back → **giữ kết quả** tìm (ô vẫn trống); mở trực tiếp URL `?mota=...` → **tìm theo tham số** (ô vẫn trống) | ✅ |

### Loại hoa (`loai`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 35 | Sau khi tìm, ô Loại hoa có **giữ lựa chọn** không? F5 / Back → giữ lựa chọn và kết quả? Mở trực tiếp URL `?loai=N` (N là mã loại tồn tại) → tự chọn loại N và tìm theo loại đó? (từ #13) | BA/PO (28/11): sau khi tìm Loại hoa **về "Tất cả các loài"**; F5 / Back → **giữ kết quả**; mở trực tiếp URL `?loai=N` (N tồn tại) → **tìm theo loại N** | ✅ |
| 36 | Tham số `loai` trên URL **không hợp lệ** – mã không tồn tại (999), loại vừa bị xóa, chữ (`abc`), số âm, `' OR '1'='1` → hiển thị FC_37, bỏ qua tiêu chí Loại hoa (như "Tất cả các loài"), hay báo lỗi? (từ #6, #13) | BA/PO (23/12): theo đề xuất QA – "Kết quả (0)" + **FC_37** | ✅ |

## Bổ sung (28/11) – Phân trang kết quả (từ #10)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 37 | Mỗi trang kết quả hiển thị **bao nhiêu sản phẩm**? "Ẩn phân trang khi < 11" ngụ ý **10** sản phẩm / trang, khác `/hoa` (**8** / trang – qa-log 02 #4). Nếu 8 / trang thì kết quả 9 – 10 sản phẩm bị ẩn phân trang mà không xem được sản phẩm thứ 9 – 10 → xác nhận 10 / trang? | BA/PO (28/11): **10** sản phẩm / trang; thanh phân trang **chỉ hiện khi kết quả > 10** (≤ 10 → ẩn) | ✅ |
| 38 | Nút chuyển trang hiển thị **chữ "Trước" / "Tiếp"** hay **biểu tượng `<` `>`** như `/hoa` (qa-log 02 #24)? Ở trang 1 nút Trước và ở trang cuối nút Tiếp bị **disable** như `/hoa` (qa-log 02 #24, #29)? | BA/PO (28/11): trang 1 nút về trang trước **disable**, trang cuối nút sang trang tiếp **disable** (như 02 #24, #29). Kiểu nút (chữ / biểu tượng) → #41 | ✅ |
| 39 | URL có **tham số trang** (VD: `&page=2`) như `/hoa` (qa-log 02 #4) không? F5 / Back khi đang ở trang ≥ 2 → giữ trang đang xem và tiêu chí tìm? | BA/PO (28/11): URL **không có** tham số trang. F5 / Back khi ở trang ≥ 2 → #42 | ✅ |
| 40 | Đang ở trang ≥ 2, nhập tiêu chí mới rồi bấm "Tìm kiếm" → kết quả **về trang 1**? | BA/PO (28/11): có – tìm với tiêu chí mới → kết quả **về trang 1** | ✅ |

## Bổ sung (28/11) – Tách từ #38, #39 và đối chiếu SRS v3

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 41 | Nút chuyển trang hiển thị chữ "Trước" / "Tiếp" (câu trả lời #10 ngày 28/11) hay biểu tượng `<` `>` như `/hoa` (qa-log 02 #24)? (từ #38) | BA/PO (28/11): **như trang danh sách hoa** – biểu tượng `<` `>` (dạng `< 1 2 3 >`) | ✅ |
| 42 | URL không có tham số trang (#39) → đang ở trang ≥ 2 bấm F5 / Back thì về trang 1 (giữ kết quả tìm) hay giữ trang đang xem? (từ #39) | BA/PO (23/12): theo đề xuất QA – về **trang 1**, giữ kết quả tìm | ✅ |
| 43 | Nội dung FC_37 khác nhau ở 3 chỗ trong SRS v3: 4.1.2 "Không có sản phẩm nào khớp với từ khóa" · 4.1.3 "Không có sản phẩm nào thỏa mãn các tiêu chí đã nhập" · Danh mục thông báo "Không tìm thấy sản phẩm phù hợp". Trang nâng cao hiển thị nội dung nào? (srs-review #86) | BA/PO (28/11): **"Không có sản phẩm nào thỏa mãn các tiêu chí đã nhập"** | ✅ |

## Bổ sung (28/11) – Ký tự không hợp lệ (tách từ #24, #32)

### Tên sản phẩm (`ten`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 44 | Nhập ký tự không hợp lệ (`%` `_` `'` `<script>` emoji) vào ô Tên sản phẩm → chặn gõ hay báo lỗi? Nếu báo lỗi: nội dung, báo lúc gõ hay lúc bấm "Tìm kiếm", hiện ở đâu, có tìm không? (từ #24) | BA/PO (28/11): **báo lỗi** khi bấm **"Tìm kiếm"**; lỗi hiện **dưới ô** Tên sản phẩm; **không** tìm; nội dung lỗi **không cố định** (Dev tự chọn) → TC chỉ kiểm tra có thông báo lỗi dưới ô | ✅ |

### Mô tả (`mota`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 45 | Nhập ký tự không hợp lệ (`%` `_` `'` `<script>` emoji) vào ô Mô tả → chặn gõ hay báo lỗi? Nếu báo lỗi: nội dung, báo lúc gõ hay lúc bấm "Tìm kiếm", hiện ở đâu, có tìm không? (từ #32) | BA/PO (28/11): **báo lỗi** khi bấm **"Tìm kiếm"**; lỗi hiện **dưới ô** Mô tả; **không** tìm; nội dung lỗi **không cố định** (Dev tự chọn) → TC chỉ kiểm tra có thông báo lỗi dưới ô | ✅ |

## Bổ sung (28/11) – Khi viết Test Design

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 46 | Cả ô Tên sản phẩm và ô Mô tả cùng có ký tự không hợp lệ rồi bấm "Tìm kiếm" → hiện lỗi dưới **cả 2 ô** cùng lúc, hay chỉ ô đầu tiên? (#44, #45) | BA/PO (23/12): theo đề xuất QA – lỗi dưới **cả 2 ô** | ✅ |

## Bổ sung (28/11) – Phím Enter

SRS 4.1.3 B2 chỉ ghi "bấm nút 'Tìm kiếm'" ([Sự kiện: Bấm gửi biểu mẫu]), không nói phím Enter ở từng ô.

### Tên sản phẩm (`ten`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 47 | Đang ở ô Tên sản phẩm nhấn Enter → có tìm kiếm như bấm "Tìm kiếm" không (gồm báo lỗi ký tự không hợp lệ #44, không tìm khi trống cả 3 tiêu chí)? | BA/PO (23/12): theo đề xuất QA – **có**, như bấm "Tìm kiếm" | ✅ |

### Mô tả (`mota`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 48 | Đang ở ô Mô tả nhấn Enter → có tìm kiếm như bấm "Tìm kiếm" không (gồm báo lỗi ký tự không hợp lệ #45, không tìm khi trống cả 3 tiêu chí)? | BA/PO (23/12): theo đề xuất QA – **có**, như bấm "Tìm kiếm" | ✅ |

### Loại hoa (`loai`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 49 | Đang focus ô Loại hoa nhấn Enter → tìm kiếm ngay, hay chỉ mở / chọn danh sách loại hoa? | BA/PO (23/12): theo đề xuất QA – chỉ mở / chọn danh sách, **không** tìm ngay | ✅ |
| 50 | (#41) Kết quả nhiều trang, đang ở trang giữa (VD trang 5 / 10) thì thanh phân trang hiện những số nào? | BA/PO (23/12, rà soát): theo đề xuất QA – như trang quản trị (qa-log 13 #52): `< 1 ... 4 5 6 ... 10 >` | ✅ |
| 51 | (#18, #26) Tìm xong, ô Loại hoa về "Tất cả các loài" thì Danh mục bên trái tô sáng mục nào? | BA/PO (23/12, rà soát): theo đề xuất QA – **"Tất cả các loại hoa"**, theo ô Loại hoa đang hiện | ✅ |
