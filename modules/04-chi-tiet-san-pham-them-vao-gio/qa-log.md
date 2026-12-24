# Q&A – Xem chi tiết sản phẩm và thêm vào giỏ hàng (`/hoa/[id]`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm · ⤵ Đã tách thành câu hỏi mới (xem # mới)

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> Nguồn: SRS v3 4.1.4 Xem chi tiết sản phẩm và thêm vào giỏ hàng (ảnh "Trang chi tiết sản phẩm hoa"), Ma trận phân quyền, Định dạng tiền tệ. App thực tế xem 02/12 chỉ để phát hiện sai lệch (`/hoa/89`: không có ô số lượng, nút "Thêm vào giỏ", giá `5.000 ₫`; bấm thêm → giỏ lưu ở `localStorage.cart`, SL 1, badge 1, ở lại trang; `id` không tồn tại / chữ / 0 / âm → 404).
>
> Đã chốt ở module khác, dùng lại không hỏi lại: qa-log 01 #1, #3, #4 (SL tối đa 99, spam, đạt 99), #8 (tối đa 20 sản phẩm), #14 (hoa bị ẩn trong giỏ), #17 (giỏ theo tài khoản), #21 (tên nút "Thêm vào giỏ hàng"), #22 (thiếu ô số lượng = bug), #23 (popup thêm thành công thuộc 04), #24 (badge = số sản phẩm khác nhau); qa-log 02 #6 (bấm ảnh / tên → `/hoa/[ma_hoa]`); qa-log 12 #66 (hoa đã xóa → 404).
>
> 02/12: #1 dùng lại qa-log 05 #1; #6 dùng lại qa-log 02 #25. BA/PO trả lời 3 đợt (02/12): đợt 1 #2 – #25, đợt 2 #26 – #33, đợt 3 #34, #35. #4, #9, #17 sửa tại chỗ theo câu trả lời sau (#26, #34, #32).

## A. Chung – xem chi tiết

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách chức năng Xem chi tiết sản phẩm và thêm vào giỏ hàng là ai? Ngày có build test và ngày go-live? | BA/PO (02/12, qa-log 05 #1): không theo dõi Dev, ngày build test, go-live | ✅ |
| 2 | Các đường vào `/hoa/[ma_hoa]`: bấm ảnh / tên thẻ hoa ở `/`, `/hoa`, `/tim-kiem`; nút "Chi tiết" (và ảnh / tên) ở `/tim-kiem-nang-cao`; khối "Hoa đặc biệt"; gõ URL trực tiếp – tất cả đều mở trang chi tiết của đúng hoa đó và thuộc phạm vi 04? (srs-review #107; qa-log 03 #12) | BA/PO (02/12): **có** – mọi đường vào trên đều mở `/hoa/[ma_hoa]` của đúng hoa đó, thuộc 04 | ✅ |
| 3 | Trang chi tiết hiển thị những thông tin nào, theo thứ tự nào? (ảnh SRS: tên hoa, ảnh, "Tên sản phẩm", "Ngày đăng"…; app thêm "Giá bán", mô tả). Có hiển thị tên loại hoa không? (srs-review #105) | BA/PO (02/12): **như trang `/hoa/17`** – nhãn "3.3. GIỚI THIỆU CHI TIẾT SẢN PHẨM" → tên hoa (chữ nhỏ) → tiêu đề tên hoa (chữ lớn) → ảnh → "TÊN SẢN PHẨM" → "NGÀY ĐĂNG" → "GIÁ BÁN" → mô tả trong ngoặc kép → nút thêm vào giỏ. Giá theo SRS `150.000đ` (app `480.000 ₫` → ghi lỗi khi thực thi); tên nút theo SRS "Thêm vào giỏ hàng" (01 #21) | ✅ |
| 4 | Ngày đăng (`ngay_d`) hiển thị theo định dạng nào? (app: `18:05:03 28/11/2026`) (srs-review #105) | BA/PO (02/12, sửa theo #26): **`dd/MM/yyyy HH:mm:ss`** (VD `06/10/2026 16:09:02`). App `16:09:02 6/10/2026` → ghi lỗi khi thực thi | ✅ |
| 5 | Mô tả (`mo_ta` cho phép NULL) rỗng thì hiển thị gì (ẩn dòng / để trống / chữ mặc định)? Mô tả dài có cắt hay hiển thị đủ? | BA/PO (02/12): mô tả rỗng / NULL → hiện **"Hiện không có mô tả cho sản phẩm này..."**. Mô tả dài → #27 | ✅ |
| 6 | Ảnh trống (`hinh_anh` NULL) hoặc link ảnh lỗi: hiển thị alt = tên hoa như trang khách khác (qa-log 02 #25)? | BA/PO (19/11, qa-log 02 #25): trang khách và trang quản lý – ảnh lỗi hoặc không có ảnh → **alt = tên hoa** | ✅ |
| 7 | Danh mục loại hoa bên trái có tô sáng loại của hoa đang xem (như ảnh SRS – tô sáng "Hoa Sinh Nhật")? Hoa không có loại (`ma_loai` NULL – qa-log 02 #13) thì sao? | BA/PO (02/12): **có** – Danh mục tô sáng loại của hoa đang xem; hoa không có loại → **"Không rõ"** (chi tiết #28) | ✅ |
| 8 | `id` không tồn tại, không phải số (`abc`), 0, số âm → trang 404 như hoa Ẩn? Trang 404 hiển thị nội dung gì, có link về trang chủ không? (srs-review #106) | BA/PO (02/12): **trang 404** | ✅ |
| 9 | Quản trị viên (đang đăng nhập quản trị) mở `/hoa/[id]`: được xem và thêm vào giỏ như ma trận phân quyền, hay chuyển về trang quản trị như BA/PO chốt ở srs-review #95? (srs-review #108) | BA/PO (02/12, chốt ở #34): theo ma trận SRS – Quản trị viên **xem được** và **thêm được** vào giỏ, quy tắc như khách hàng | ✅ |

## B. Số lượng (srs-review #103)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 10 | Ô số lượng dạng nào: nút (−) / (+), gõ tay, hay cả hai? Giá trị mặc định khi mở trang = 1? | BA/PO (02/12): **cả hai** – nút (−) / (+) và gõ tay; mặc định **1** | ✅ |
| 11 | Giá trị nhỏ nhất = 1? Gõ 0 hoặc số âm → chặn gõ, tự về 1, hay báo lỗi (nội dung)? Nút (−) khi đang là 1 có bị disable? | BA/PO (02/12): nút số lượng có chức năng **như ở Giỏ hàng** (01 #1: (+) tăng 1, tối đa 99, đạt 99 → (+) disable); viết đủ TC cho nút ở trang chi tiết. Nhỏ nhất 1; (−) ở 1 → #30. Gõ 0 / âm → chặn (#13) | ✅ |
| 12 | Giá trị lớn nhất = 99 (như Giỏ hàng – qa-log 01 #1)? Gõ 100 → chặn gõ, tự về 99, hay báo lỗi (nội dung)? Nút (+) khi đang là 99 có bị disable? | BA/PO (02/12): tối đa **99** (#11); gõ giá trị ngoài khoảng (VD 100) → ô hiện lại mặc định **1** | ✅ |
| 13 | Xóa trống ô số lượng rồi bấm "Thêm vào giỏ hàng" → báo lỗi (nội dung), coi là 1, hay nút bị disable? | BA/PO (02/12): **chặn** không cho để trống; trường hợp lọt qua được (VD xóa trống rồi bấm thêm) → mặc định **1** | ✅ |
| 14 | Gõ / dán (paste) chữ, ký tự đặc biệt, số thập phân (`1.5`), khoảng trắng → chặn không cho nhập hay báo lỗi (nội dung)? | BA/PO (02/12): **chặn** – không nhập được (gõ và dán) | ✅ |
| 15 | Sau khi thêm thành công, ô số lượng trở về 1 hay giữ giá trị vừa chọn? | BA/PO (02/12): về **1** | ✅ |
| 16 | Cộng dồn vượt 99 **một phần** (giỏ đang SL 98, chọn 5 rồi thêm) → SL trong giỏ thành 99 hay giữ 98? Có thông báo riêng không? (qa-log 01 #4 chỉ nói trường hợp giỏ đã đạt 99) | BA/PO (02/12): badge tính theo **số sản phẩm khác nhau**, không theo số lượng. Kết quả SL khi vượt 99 → ⤵ #31 → #35 | ⤵ |

## C. Thêm vào giỏ hàng

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 17 | Popup thêm thành công (qa-log 01 #23): dạng (popup / toast), tiêu đề, nội dung, có nút "Xem giỏ hàng" / "Tiếp tục mua", tự tắt sau bao lâu? (srs-review #104) | BA/PO (02/12, sửa theo #32): **mọi lần thêm thành công** → popup tiêu đề **"Thành công"**, nội dung **`Đã thêm "<tên hoa>" vào giỏ hàng!`** (VD `Đã thêm "Giai Điệu Mùa Thu" vào giỏ hàng!`); badge cập nhật | ✅ |
| 18 | Sau khi thêm thành công: ở lại trang chi tiết hay chuyển sang `/gio-hang`? | BA/PO (02/12): **ở lại trang chi tiết** | ✅ |
| 19 | Giỏ hàng theo tài khoản (qa-log 01 #17) nhưng SRS bước 4 lưu vào bộ nhớ cục bộ trình duyệt và CSDL không có bảng giỏ hàng: Khách vãng lai lưu ở đâu, Thành viên lưu ở đâu? QA kiểm tra dữ liệu giỏ bằng cách nào (Local Storage / API / CSDL)? (srs-review #18) | BA/PO (02/12): Khách vãng lai → **Local Storage** của trình duyệt; Thành viên → **theo tài khoản**. Kiểm tra theo trạng thái đăng nhập: khách – DevTools → Application → Local Storage `cart`; Thành viên – đăng nhập cùng tài khoản ở trình duyệt khác thấy cùng giỏ | ✅ |
| 20 | Giỏ đã có 20 sản phẩm khác nhau (qa-log 01 #8), thêm sản phẩm thứ 21 từ trang chi tiết → chặn và báo gì? (qa-log 01 #11) | BA/PO (02/12): không thêm, thông báo **"Giỏ hàng đã đầy. Vui lòng xoá bớt sản phẩm để tiếp tục."** | ✅ |
| 21 | Đang mở trang chi tiết thì Quản trị viên ẩn hoặc xóa hoa đó, người dùng bấm "Thêm vào giỏ hàng" → báo lỗi (nội dung), chuyển 404, hay vẫn thêm được? | BA/PO (02/12): **không cho thêm**, hiện thông báo (nội dung không cố định) | ✅ |
| 22 | Đang mở trang chi tiết thì Quản trị viên đổi giá, người dùng bấm "Thêm vào giỏ hàng" (không tải lại trang) → giỏ lưu giá cũ (đang hiển thị) hay giá mới? (qa-log 01 #15) | BA/PO (02/12): thêm với **giá mới**, hiện thông báo **"Giá đã được cập nhật"** | ✅ |
| 23 | Khách vãng lai thêm sản phẩm vào giỏ rồi đăng nhập → giỏ khách được gộp vào giỏ tài khoản, bị bỏ, hay thay thế? (qa-log 01 #19) | BA/PO (02/12): **cộng vào** – giỏ khách gộp vào giỏ tài khoản | ✅ |
| 24 | Nút "Thêm vào giỏ" trên thẻ hoa ở `/`, `/hoa`, `/tim-kiem-nang-cao` (thêm SL 1): luồng thêm (popup, cộng dồn, giới hạn 99 / 20) test ở 04, hay chỉ kiểm tra badge ở module của trang đó (như qa-log 02 #6)? | BA/PO (02/12): nút trên thẻ chỉ thêm **1** sản phẩm / lần; chọn số lượng tùy ý chỉ ở trang chi tiết và giỏ hàng | ✅ |
| 25 | Phạm vi chức năng bị ảnh hưởng – QA đề xuất: Giỏ hàng (01 – SL, đơn giá, thành tiền sau khi thêm), Thanh toán (07), Đăng nhập (06 – giỏ sau đăng nhập, quay lại `/hoa/[id]` theo qa-log 06 #5), Quản lý sản phẩm hoa (12 – sửa tên / giá / ảnh / loại, ẩn, xóa → trang chi tiết), Quản lý loại hoa (11 – đổi tên / xóa loại → tên loại trên trang chi tiết). Đúng / thiếu? | BA/PO (02/12): **đúng** | ✅ |

## Bổ sung (02/12) – Tách từ câu trả lời đợt 1

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 26 | (#4) Ngày đăng: giờ 24 giờ hay 12 giờ? Ngày, tháng, giờ < 10 có số 0 đầu (`06/10/2026 09:05:03`)? | BA/PO (02/12): định dạng **`dd/MM/yyyy HH:mm:ss`**, **24 giờ**, **có số 0 đầu** | ✅ |
| 27 | (#5) Mô tả dài (tối đa 250 ký tự – quy tắc Thêm hoa) hiển thị đủ hay cắt? | BA/PO (02/12): **hiển thị hết** | ✅ |
| 28 | (#7) Hoa không có loại: "Không rõ" hiển thị ở đâu? Danh mục bên trái tô mục nào? | BA/PO (02/12): Danh mục **không tô** mục nào; chỗ hiển thị loại hoa: có loại → tên loại, không có → **"Không rõ"** | ✅ |
| 29 | (#9) Quản trị viên thêm vào giỏ ở trang khách: giỏ lưu ở đâu? | BA/PO (02/12): ban đầu "Quản trị viên không được thêm giỏ"; **chốt ở #34**: được thêm, quy tắc như khách hàng – trang khách coi Quản trị viên là chưa đăng nhập (qa-log 02 #30) → giỏ ở Local Storage như Khách vãng lai | ✅ |
| 30 | (#11) Nút (−) khi số lượng đang là 1: disable hay bấm không đổi? | BA/PO (02/12): **disable** | ✅ |
| 31 | (#16) Giỏ đang SL 98, chọn 5 rồi thêm: SL trong giỏ thành 99 hay giữ 98? | BA/PO (02/12): "99 sản phẩm khác nhau…, thêm 1 thôi" – khác 01 #1 (99 = SL 1 sản phẩm), 01 #8 (20 sản phẩm khác nhau) → hỏi lại kèm ví dụ ở #35 | ⤵ #35 |
| 32 | (#17) Thêm thành công không có thông báo – thay 01 #4, #23? | BA/PO (02/12): **mọi lần thêm** → popup **"Thành công"** – `Đã thêm "<tên hoa>" vào giỏ hàng!` (sửa #17; khớp 01 #23) | ✅ |
| 33 | (#20) Giỏ đủ 20 sản phẩm khác nhau, thêm sản phẩm **đã có** → cộng dồn hay báo đầy? | BA/PO (02/12): **cộng số lượng** bình thường, không báo đầy | ✅ |

## Bổ sung (02/12) – Tách từ câu trả lời đợt 2

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 34 | (#29) Quản trị viên mở `/hoa/[id]`: xem được không? Bị chặn thêm vào giỏ bằng cách nào? | BA/PO (02/12): **xem được**; SRS cho thêm thì **thêm được**, nguyên tắc như khách hàng | ✅ |
| 35 | (#31) Giỏ có Hoa A SL 98, ở trang chi tiết Hoa A chọn 5 rồi thêm → SL trong giỏ là bao nhiêu? | BA/PO (02/12): vượt tối đa (99) → **không thêm** phần nào (SL giữ nguyên), **hiện thông báo** (nội dung không cố định – SRS không có). Áp cả trường hợp giỏ đã 99 | ✅ |

## Bổ sung (23/12) – Rà soát mâu thuẫn toàn dự án

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 36 | (#23) Đăng nhập gộp giỏ, cùng 1 hoa cộng lại **vượt 99** (VD 60 + 50) thì số lượng là bao nhiêu? | BA/PO (23/12, rà soát): theo đề xuất QA – lấy **99**, hiện thông báo (như qa-log 01 #32) | ✅ |
| 37 | (#20, #23) Đăng nhập gộp giỏ, tổng **vượt 20 sản phẩm** khác nhau thì giữ sản phẩm nào? | BA/PO (23/12, rà soát): theo đề xuất QA – giữ giỏ tài khoản, thêm từ giỏ khách đến **đủ 20**, hiện thông báo (như qa-log 01 #33) | ✅ |
| 38 | Nhấn **Enter** trong ô Số lượng thì có thêm vào giỏ không? | BA/PO (23/12, rà soát): theo đề xuất QA – **không** thêm vào giỏ, giữ nguyên số đã nhập | ✅ |
| 39 | Nhấn **Esc** trong ô Số lượng thì số đã nhập có đổi không? | BA/PO (23/12, rà soát): theo đề xuất QA – **không** đổi, không thêm vào giỏ | ✅ |
