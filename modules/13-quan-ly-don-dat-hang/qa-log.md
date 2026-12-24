# Q&A – Quản lý đơn đặt hàng (`/quan-tri/don-hang`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> Nguồn: SRS v3 – Quản lý đơn đặt hàng: Xác nhận giao đơn hàng, Xóa đơn hàng (kèm ảnh "Trang quản lý đơn đặt hàng"), sơ đồ trạng thái, ma trận phân quyền, bảng `don_dat_hang` / `ct_don_dat_hang`, FC_33, Phụ lục lỗi cố ý số 7, 9, 11.
>
> Đã chốt ở module khác, dùng lại không hỏi lại: qa-log 05 #1 (Dev / ngày: không theo dõi); qa-log 07 #8, #11 (`noi_giao` tối đa 200 ký tự, xuống dòng gộp 1 dòng), #24 (`gia_ban` = đơn giá trong giỏ); qa-log 09 #3 (phiên 30 ngày); qa-log 10 #9 – #12 (doanh thu = đơn đã giao, tổng số đơn gồm cả 2 trạng thái); qa-log 12 #60 (đơn cũ giữ `gia_ban` cũ), #64, #74 (hoa đã xóa: `isDelete = 1`, vẫn hiển thị làm mờ trong đơn), #72 (danh sách hoa quản trị 20 dòng / trang).
>
> 14/12: BA/PO trả lời #2 – #24, #26 – #30, #32 – #36 (đồng ý đề xuất của QA trừ #8, #10, #13 – #16, #36). Chưa trả lời: #25, #31. Phát sinh khi viết Test Design: #37 – #51; BA/PO (14/12) trả lời #25, #31, #37 – #51; không còn ❓.

## A. Chung

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách chức năng Quản lý đơn đặt hàng là ai? Ngày có build test và ngày go-live? | BA/PO (02/12, qa-log 05 #1): không theo dõi Dev, ngày build test, go-live | ✅ |
| 2 | Tiêu đề trang, nhãn trạng thái, tên nút lấy theo SRS hay theo màn hình? (srs-review #149) | BA/PO (14/12): Theo **SRS** – tiêu đề / menu "Quản lý đơn đặt hàng", nhãn "Chưa giao" / "Đã giao hàng", nút "Xác nhận đã giao", "Xóa" | ✅ |
| 3 | Phạm vi ảnh hưởng gồm Thanh toán (07), Đăng nhập quản trị (09), Thống kê (10), Sản phẩm hoa (12), Thành viên (14). Đúng / thiếu? | BA/PO (14/12): **Đúng** | ✅ |

## B. Danh sách đơn đặt hàng

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 4 | Danh sách có những cột nào? Có cột tổng tiền, ngày giao không? (srs-review #148) | BA/PO (14/12): 6 cột như ảnh – **Mã ĐH, Khách hàng, Ngày đặt, Nơi giao, Trạng thái, Hành động**; không có tổng tiền, ngày giao | ✅ |
| 5 | Cột Mã ĐH hiển thị dạng nào? | BA/PO (14/12): **`#ma_dh`** | ✅ |
| 6 | Cột Khách hàng hiển thị gì? | BA/PO (14/12): **`ho_kh ten_kh`** | ✅ |
| 7 | Cột Ngày đặt định dạng nào? | BA/PO (14/12): **`dd/MM/yyyy HH:mm`** | ✅ |
| 8 | Nơi giao dài (200 ký tự) hiển thị thế nào? | BA/PO (14/12): Trên **1 dòng**, không xuống dòng, cắt dạng **`...`** theo độ rộng cột | ✅ |
| 9 | Danh sách sắp xếp theo thứ tự nào? | BA/PO (14/12): **`ngay_dh` giảm dần** | ✅ |
| 10 | Có phân trang không? | BA/PO (14/12): **Có**, như quy tắc phân trang danh sách hoa: **20 đơn / trang**, dạng `< 1 2 3 ... cuối >` | ✅ |
| 11 | Chưa có đơn nào thì hiển thị gì? | BA/PO (14/12): **"Chưa có đơn hàng nào."** | ✅ |
| 12 | Có tìm kiếm / lọc theo trạng thái không? | BA/PO (14/12): **Không** | ✅ |
| 13 | Có xem chi tiết đơn (hoa, đơn giá, số lượng, thành tiền, tổng tiền) không? Ở đâu? (srs-review #148) | BA/PO (14/12): **Có** – bấm vào dòng đơn → xem chi tiết: hoa, đơn giá, số lượng, thành tiền, tổng tiền; hoa đã xóa hiển thị làm mờ | ✅ |
| 14 | Nhãn "ĐANG ĐỒNG BỘ TRỰC TUYẾN": đơn mới có tự hiện mà không cần tải lại trang? (srs-review #155) | BA/PO (14/12): **Real time** – đơn mới tự hiện, không cần tải lại | ✅ |

## C. Xác nhận giao đơn hàng

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 15 | Có hộp thoại xác nhận trước khi đổi trạng thái không? (srs-review #150) | BA/PO (14/12): **Có** – popup xác nhận, nội dung phù hợp (không cố định) | ✅ |
| 16 | Có thông báo thành công không? | BA/PO (14/12): **Có** – popup, nội dung phù hợp (không cố định) | ✅ |
| 17 | `ngay_gh` có hiển thị trên giao diện không? (srs-review #151) | BA/PO (14/12): **Không** | ✅ |
| 18 | Có đổi ngược Đã giao → Chưa giao không? (srs-review #151) | BA/PO (14/12): **Không** | ✅ |
| 19 | Đơn đã được xác nhận ở tab khác, bấm xác nhận lại ở tab cũ thì sao? (srs-review #151) | BA/PO (14/12): Báo lỗi, `ngay_gh` không đổi, tải lại dòng | ✅ |
| 20 | Đơn đã bị xóa ở tab khác, bấm xác nhận ở tab cũ thì sao? | BA/PO (14/12): Báo lỗi, không tạo lại đơn | ✅ |
| 21 | Lỗi hệ thống (500, mất mạng) khi xác nhận? | BA/PO (14/12): Thông báo lỗi, đơn giữ **"Chưa giao"** | ✅ |
| 22 | Gọi trực tiếp `updateOrderStatus` với trạng thái khác 1 (0, 2, -1, chữ)? | BA/PO (14/12): **Từ chối**, CSDL không đổi | ✅ |
| 23 | Gọi trực tiếp với `ma_dh` không tồn tại / không phải số? | BA/PO (14/12): **Báo lỗi**, CSDL không đổi | ✅ |

## D. Xóa đơn hàng

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 24 | Nút "Xóa" hiển thị ở đơn chưa giao không? (srs-review #152) | BA/PO (14/12): **Có**, bấm → FC_33 | ✅ |
| 25 | Hộp thoại xác nhận xóa: có không, nội dung, tên nút, Esc / bấm ra ngoài có đóng không? (srs-review #45) | BA/PO (14/12): **Có** hộp thoại xác nhận, nội dung phù hợp (không cố định); Esc **có** đóng, bấm ra ngoài **có** đóng (khác đề xuất QA). Tên nút → #51 | ✅ |
| 26 | Đơn chưa giao: FC_33 hiện ngay hay sau hộp thoại xác nhận? | BA/PO (14/12): **Ngay**, không hiện hộp thoại | ✅ |
| 27 | FC_33 hiện dạng nào? (srs-review #152) | BA/PO (14/12): **Popup** "Không thể xóa đơn hàng chưa giao", đơn vẫn còn | ✅ |
| 28 | Thông báo xóa thành công? | BA/PO (14/12): **"Đã xoá thành công"** | ✅ |
| 29 | Sau khi xóa, danh sách cập nhật ngay? | BA/PO (14/12): Dòng **biến mất ngay**, không cần tải lại | ✅ |
| 30 | Lỗi giữa 2 lệnh DELETE → rollback? (srs-review #153) | BA/PO (14/12): **Rollback**, đơn và chi tiết giữ nguyên, thông báo lỗi | ✅ |
| 31 | Đơn đã bị xóa ở tab khác, bấm xóa ở tab cũ thì sao? | BA/PO (14/12): Hiển thị lỗi "Không tìm thấy sản phẩm". BA/PO (23/12, rà soát): theo đề xuất QA – sửa thành **"Không tìm thấy đơn hàng"** | ✅ |
| 32 | Lỗi hệ thống (500, mất mạng) khi xóa? | BA/PO (14/12): **Popup báo lỗi**, đơn vẫn còn | ✅ |
| 33 | Gọi trực tiếp `deleteOrder` cho đơn chưa giao → máy chủ có chặn FC_33? (srs-review #152) | BA/PO (14/12): **Có** chặn | ✅ |
| 34 | Gọi trực tiếp `deleteOrder` với `ma_dh` không tồn tại / không phải số? | BA/PO (14/12): **Báo lỗi**, không xóa gì | ✅ |

## E. Chi tiết đơn hàng

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 35 | Hoa đã xóa (làm mờ) có tính vào tổng tiền đơn không? | BA/PO (14/12): **Có** tính (`gia_ban × sl_dat`) | ✅ |
| 36 | Ảnh hoa lỗi / trống trong chi tiết đơn hiển thị gì? | BA/PO (14/12): Hiển thị **alt tên hoa** (khớp srs-review #70: alt = tên hoa; srs-review #154) | ✅ |

## Bổ sung (14/12) – phát sinh khi viết Test Design

### Xác nhận giao – popup xác nhận (#15)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 37 | Popup xác nhận giao có những nút nào, tên gì? | BA/PO (14/12): nút hủy tên **"Đóng"** (tên nút đồng ý → #48) | ✅ |
| 38 | Popup xác nhận giao: nhấn Esc / bấm ra ngoài có đóng popup không? | BA/PO (14/12): **Có** đóng, không đổi trạng thái | ✅ |
| 48 | (#37) Popup xác nhận giao: nút đồng ý tên gì? | BA/PO (14/12): **"Xác nhận giao"** | ✅ |

### Danh sách – phân trang (#10)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 39 | Nút `<` ở trang 1 và nút `>` ở trang cuối: disable hay ẩn? | BA/PO (14/12): như phân trang các trang khác → `<` **disable** ở trang 1, `>` **disable** ở trang cuối (qa-log 02 #24, #29; 03 #38) | ✅ |
| 40 | Hiển thị bao nhiêu số trang trước `...`? Có ≤ 3 trang thì có hiện `...` không? | BA/PO (14/12): ≤ 3 trang **không hiện** `...` (số trang đầu theo #10: `1 2 3`) | ✅ |
| 47 | Chỉ có 1 trang (≤ 20 đơn): hiện thanh phân trang với trang "1" (như `/hoa` – qa-log 02 #4) hay ẩn cả thanh (như Tìm kiếm nâng cao – qa-log 03 #37)? | BA/PO (14/12): **Ẩn** thanh phân trang | ✅ |
| 44 | Xóa đơn duy nhất ở trang cuối → ở lại trang đó (trống) hay về trang trước? | BA/PO (14/12): **Ở lại** trang đó, hiện không có đơn | ✅ |

### Danh sách – cột Nơi giao (#8)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 41 | Nơi giao bị cắt `...`: xem nội dung đầy đủ ở đâu (tooltip khi hover, chi tiết đơn)? | BA/PO (14/12): Ở **chi tiết đơn** | ✅ |

### Danh sách – real time (#14)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 46 | Đơn được xác nhận / bị xóa ở tab quản trị khác: tab đang mở có tự cập nhật không (liên quan #19, #20, #31)? | BA/PO (14/12): **Có** (real time) | ✅ |

### Chi tiết đơn hàng (#13)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 42 | Chi tiết đơn hiển thị dạng popup hay trang riêng (URL)? Đóng / quay lại bằng cách nào? | BA/PO (14/12): **Trang chi tiết** riêng (cách quay lại → #50) | ✅ |
| 43 | Ngoài danh sách hoa, chi tiết có hiển thị thông tin chung của đơn (mã đơn, khách hàng, ngày đặt, nơi giao đầy đủ, trạng thái) không? | BA/PO (14/12): **Có**, hiện toàn bộ | ✅ |
| 45 | Đơn không có dòng chi tiết (lỗi cố ý số 9) mở chi tiết thì hiển thị gì? | BA/PO (14/12): Hiển thị **phù hợp** (nội dung không cố định) | ✅ |
| 49 | (#42) Mở URL trang chi tiết với mã đơn không tồn tại / không hợp lệ → hiển thị gì? | BA/PO (14/12): Trang **404** | ✅ |
| 50 | (#42) Trang chi tiết có nút quay lại danh sách không? Tên nút? | BA/PO (14/12): **Có**, nút **"Trở về"** | ✅ |

## Bổ sung (14/12) – từ trả lời #25

### Hộp thoại xác nhận xóa

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 51 | (#25) Hộp thoại xác nhận xóa: tên nút xác nhận và nút hủy là gì? | BA/PO (14/12): theo đề xuất QA → **"Xác nhận xóa"** / **"Đóng"** (giống popup xác nhận giao – #37, #48) | ✅ |

## Bổ sung (23/12) – Rà soát mâu thuẫn toàn dự án

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 52 | (#10, #40) Đang ở trang giữa (VD trang 5 / 10) thì thanh phân trang hiện những số nào? | BA/PO (23/12, rà soát): theo đề xuất QA – `< 1 ... 4 5 6 ... 10 >` | ✅ |
