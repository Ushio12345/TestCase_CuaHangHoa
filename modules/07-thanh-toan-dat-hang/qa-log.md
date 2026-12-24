# Q&A – Thanh toán và đặt hàng (`/thanh-toan`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm · ⤵ Đã tách thành câu hỏi mới (xem # mới)

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> Nguồn: SRS v3 Thanh toán và đặt hàng (bảng trường `diaChiGiaoHang`, `ngayGiaoHang`), Ma trận phân quyền, bảng `don_dat_hang`, `ct_don_dat_hang`, Danh sách thông báo FC_30 – FC_32, Phụ lục lỗi cố ý số 1, 3, 6, 9, 11. App thực tế xem 02/12 chỉ để phát hiện sai lệch: khách vãng lai mở `/thanh-toan` → `/dang-nhap`. Ảnh BA/PO gửi 02/12: popup "Xác nhận đơn hàng" và màn hình "Đặt hàng thành công!".
>
> Đã chốt ở module khác, dùng lại không hỏi lại: qa-log 01 #1, #8 (SL tối đa 99, tối đa 20 sản phẩm), #17 (giỏ theo tài khoản), #21 (nút "Thực hiện thanh toán"); qa-log 04 #19 (khách vãng lai: Local Storage, Thành viên: theo tài khoản), #23 (đăng nhập → gộp giỏ), #34 (Quản trị viên thêm vào giỏ như khách); qa-log 05 #1 (Dev / ngày: không theo dõi); qa-log 06 #11 (Thành viên bị xóa → đăng xuất ngay), #29 (hết phiên → popup); qa-log 12 #64, #74 (xóa hoa = xóa mềm).
>
> 02/12: #1 dùng lại qa-log 05 #1. BA/PO trả lời 5 đợt (02/12): đợt 1 #2 – #29; đợt 2 #8, #9, #23, #25; đợt 3 #5, #30 – #33; đợt 4 #34 – #37; đợt 5 #38, #39. #21, #22, #24 sửa tại chỗ theo câu trả lời sau (#35, #34, #33).

## A. Chung – vào trang

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách, ngày có build test, ngày go-live? | BA/PO (02/12, qa-log 05 #1): không theo dõi Dev, ngày build test, go-live | ✅ |
| 2 | Đường vào `/thanh-toan`: chỉ nút "Thực hiện thanh toán" ở `/gio-hang` hay cả gõ URL trực tiếp? Giỏ trống mà mở `/thanh-toan` → chặn thế nào? (srs-review #110) | BA/PO (02/12): **chỉ bấm "Thực hiện thanh toán"** ở `/gio-hang`. Gõ URL / giỏ trống → #30 | ✅ |
| 3 | Trang thanh toán hiển thị những thông tin nào, theo thứ tự nào? Có sửa số lượng ở trang này không? (srs-review #110) | BA/PO (02/12): **đúng** như QA liệt kê – danh sách sản phẩm (ảnh, tên, đơn giá, số lượng, thành tiền), tổng tiền, thông tin người nhận (họ tên, số điện thoại), nút quay lại giỏ; **không** sửa số lượng | ✅ |
| 4 | Có phí giao hàng / chọn phương thức thanh toán không? Tổng tiền = `sum(gia * sl_dat)`? (srs-review #110) | BA/PO (02/12): tổng tiền = `sum(gia * sl_dat)`; **không** có phí giao hàng. Phương thức thanh toán → #31 | ✅ |
| 5 | Quản trị viên bấm "Thực hiện thanh toán" / mở `/thanh-toan` → bị chặn thế nào? (srs-review #116, #43) | BA/PO hỏi lại "SRS cho role nào?" – QA: SRS tác nhân chỉ Thành viên; ma trận: Quản trị viên **Từ chối** `/thanh-toan` và "Thực hiện đặt hàng", không nêu cách chặn. BA/PO (02/12): chỉ Thành viên – Quản trị viên bị chặn, **chuyển về trang chủ `/`**. BA/PO (23/12, rà soát): hiện **popup** trước khi chuyển | ✅ |
| 6 | Phiên hết hạn rồi bấm "Xác nhận đặt hàng" → popup hết phiên rồi chuyển `/dang-nhap`? Giỏ và dữ liệu đã nhập có giữ? (srs-review #111; lỗi cố ý số 6) | BA/PO (02/12): **có** – popup hết phiên → `/dang-nhap`; **chỉ giữ giỏ hàng**, địa chỉ / ngày đã nhập không giữ | ✅ |

## B. Địa chỉ nhận hoa (`diaChiGiaoHang`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 7 | Ô có điền sẵn `khach_hang.dia_chi`? Sửa được không, sửa có cập nhật địa chỉ tài khoản? (srs-review #112) | BA/PO (02/12): điền sẵn địa chỉ mặc định của tài khoản; **sửa được**; đơn lưu địa chỉ đã sửa, **không** cập nhật thông tin khách hàng | ✅ |
| 8 | Tối thiểu 1 ký tự? Gõ quá 200 → chặn ở 200 hay báo FC_31? (srs-review #112, #7) | BA/PO (02/12): **cắt chữ** – tối thiểu 1 ký tự (trống → FC_30); gõ quá 200 → bị cắt / chặn ở 200 ký tự, không báo FC_31 | ✅ |
| 9 | Ký tự được phép? Ký tự đặc biệt khác, emoji, thẻ HTML / script → hợp lệ hay FC_31? (srs-review #112) | BA/PO (02/12): **cắt chữ** – chữ có dấu, số, `, . / - #` hợp lệ; ký tự đặc biệt khác (`@ $ % ^ * < >`), emoji, thẻ HTML / script bị loại bỏ (không nhập / không lưu), không báo FC_31 | ✅ |
| 10 | Chỉ nhập khoảng trắng → FC_30? Khoảng trắng đầu / cuối có bị cắt khi lưu? (srs-review #112) | BA/PO (02/12): chỉ khoảng trắng → **FC_30**; khoảng trắng đầu / cuối **bị cắt** khi lưu | ✅ |
| 11 | Xuống dòng lưu giữ dòng hay gộp? Có tính vào 200 ký tự? (srs-review #112) | BA/PO (02/12): **có tính** vào 200 ký tự; khi lưu **gộp thành 1 dòng** | ✅ |
| 12 | Dán chuỗi > 200 ký tự → tự cắt hay báo FC_31? (srs-review #112) | BA/PO (02/12): **một trong hai** đều đạt – tự cắt còn 200 ký tự, hoặc báo FC_31; TC ghi 2 Expected chấp nhận. Cả hai: không lưu quá 200 ký tự | ✅ |
| 13 | Dùng FC_30 / FC_31 hay FC_11 / FC_12? Lỗi hiển thị dưới ô? (srs-review #1, #28) | BA/PO (02/12): **FC_30 / FC_31** (mục Thanh toán); hiển thị ngay dưới ô (#20) | ✅ |

## C. Ngày giao hàng mong muốn (`ngayGiaoHang`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 14 | Mở trang: ô hiển thị sẵn ngày hiện tại hay trống? Xóa trống rồi đặt → lấy ngày hiện tại? (srs-review #113) | BA/PO (02/12): mặc định **ngày hiện tại**; xóa trống rồi đặt → **báo lỗi** (nội dung không cố định), không tự lấy ngày hiện tại (khác SRS – srs-review #113) | ✅ |
| 15 | Ngày quá khứ → FC_32? Hôm nay hợp lệ? (srs-review #113) | BA/PO (02/12): **có** – quá khứ → FC_32; hôm nay **hợp lệ** | ✅ |
| 16 | Có giới hạn ngày tối đa? (srs-review #113) | BA/PO (02/12): **không giới hạn** | ✅ |
| 17 | Gõ tay được không hay chỉ chọn lịch? Gõ sai định dạng → FC_32? (srs-review #113) | BA/PO (02/12): **chỉ chọn trên lịch** – không gõ tay được | ✅ |
| 18 | Ngày giao lưu ở đâu? QA kiểm tra bằng cách nào? (srs-review #9) | BA/PO (02/12): **không kiểm tra CSDL** (SRS là hệ thống giả lập, CSDL không đủ) – chỉ kiểm tra trên giao diện | ✅ |
| 19 | Định dạng hiển thị `dd/MM/yyyy` có số 0 đầu? (srs-review #113) | BA/PO (02/12): **có** (VD `05/12/2026`) | ✅ |

## D. Xác nhận đặt hàng

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 20 | Địa chỉ trống và ngày không hợp lệ cùng lúc → lỗi cả 2 ô hay ô đầu? | BA/PO (02/12): hiện lỗi **cả 2 ô**, ngay dưới từng ô | ✅ |
| 21 | Thông báo đặt hàng thành công: dạng, nội dung, có hiện `ma_dh`? (srs-review #44, #115) | BA/PO (02/12, sửa theo #35): **không có popup**, không hiện mã đơn; trang `/thanh-toan` hiển thị màn hình thành công: biểu tượng ✓, "Đặt hàng thành công!", "Cảm ơn bạn đã tin tưởng Floral Charm. Đơn hàng của bạn đang được chuẩn bị." (#39), nút "QUAY LẠI TRANG CHỦ"; badge giỏ hàng về 0 | ✅ |
| 22 | Sau khi đặt: chuyển trang nào? Badge về 0? (srs-review #115) | BA/PO (02/12, sửa theo #34): **ở lại `/thanh-toan`** với màn hình thành công; bấm "QUAY LẠI TRANG CHỦ" → `/`; badge về 0 | ✅ |
| 23 | Sau khi đặt, giỏ ở trình duyệt / thiết bị khác cùng tài khoản cũng trống? (srs-review #115, #18) | BA/PO (02/12): **xóa** – giỏ của tài khoản trống ở mọi trình duyệt / thiết bị | ✅ |
| 24 | `gia_ban` lưu giá trong giỏ hay giá hiện tại? Giá đổi → có thông báo? (srs-review #114; qa-log 01 #15) | BA/PO (02/12, sửa theo #33): `gia_ban` = đơn giá trong giỏ, tổng tiền đơn = tổng trong giỏ; giá hoa đổi → popup "Giá đã được cập nhật", giỏ / trang thanh toán cập nhật giá mới → `gia_ban` = giá mới | ✅ |
| 25 | Hoa trong giỏ bị ẩn / xóa khi đang ở trang thanh toán, bấm xác nhận → chặn cả đơn hay bỏ sản phẩm đó? Thông báo gì? (srs-review #114; qa-log 12 #64) | BA/PO (02/12): hiện popup (nội dung không cố định); sản phẩm bị ẩn / xóa vẫn hiện nhưng **disable (làm mờ)** ở giỏ hàng và trang thanh toán, **không tính tiền**; bấm "Thực hiện thanh toán" / "Xác nhận đặt hàng" → **chặn**, popup yêu cầu xóa sản phẩm đó khỏi giỏ (nội dung không cố định) | ✅ |
| 26 | Giỏ có SL ≤ 0 (lỗi cố ý số 1) hoặc > 99 → chặn đặt hàng? (srs-review #114) | BA/PO (02/12): **chặn** – ẩn nút "Xác nhận đặt hàng" | ✅ |
| 27 | Lưu chi tiết đơn lỗi (lỗi cố ý số 9) → không tạo đơn, giỏ giữ nguyên, thông báo gì? (srs-review #114) | BA/PO (02/12): **đúng** – không tạo đơn (rollback), giỏ giữ nguyên; thông báo lỗi phù hợp (nội dung không cố định) | ✅ |
| 28 | Thành viên có trang xem lịch sử / trạng thái đơn? (srs-review #14) | BA/PO (02/12): **hiện tại không có** | ✅ |
| 29 | Phạm vi ảnh hưởng – QA đề xuất: Giỏ hàng (01), Thêm vào giỏ (04), Đăng nhập (06), Cập nhật thông tin cá nhân (08), Quản lý sản phẩm hoa (12), Quản lý đơn hàng (13), Quản lý thành viên (14 – FC_34), Thống kê tổng quan (10). Đúng / thiếu? | BA/PO (02/12): **đúng** | ✅ |

## Bổ sung (02/12) – Tách từ câu trả lời đợt 1

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 30 | (#2) Gõ thẳng URL `/thanh-toan` vào được như bấm nút? Giỏ trống mà mở `/thanh-toan` → xử lý thế nào? | BA/PO (02/12): **không** vào được – hiện popup cảnh báo không cho truy cập (nội dung không cố định); giỏ trống → popup `Không có sản phẩm trong giỏ, vui lòng thêm sản phẩm để tiếp tục`. Sau popup → #37 | ✅ |
| 31 | (#4) Có chọn phương thức thanh toán không? | BA/PO (02/12): **không** chọn | ✅ |
| 32 | (#21) Popup đặt hàng thành công: tiêu đề, nội dung, có `ma_dh`? | BA/PO (02/12): gửi nội dung **popup xác nhận trước khi đặt** – bấm "Xác nhận đặt hàng" → popup "Xác nhận đơn hàng" – "Bạn có chắc chắn muốn đặt đơn hàng này không? Vui lòng kiểm tra kỹ thông tin giao hàng." Nút → #34, #38; popup thành công → #35 | ✅ |
| 33 | (#24) Admin đổi giá hoa sau khi Thành viên đã thêm vào giỏ: giữ giá theo giỏ hay hiện "Giá đã được cập nhật"? | BA/PO (02/12): hiện popup **"Giá đã được cập nhật"** và **cập nhật giá mới** (sửa #24) | ✅ |

## Bổ sung (02/12) – Tách từ câu trả lời đợt 3

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 34 | (#32) Popup "Xác nhận đơn hàng" có những nút nào? Bấm hủy / đóng → ở lại trang, giữ dữ liệu, không tạo đơn? | BA/PO (02/12): **có nút đóng** (tên #38) → popup tắt, ở lại trang thanh toán, không tạo đơn. Đồng ý → ở lại `/thanh-toan`, hiển thị màn hình thành công như ảnh (sửa #22) | ✅ |
| 35 | (#21, #32) Popup đặt hàng thành công: tiêu đề, nội dung, có mã đơn? | BA/PO (02/12): **không hiện** popup – thay bằng màn hình thành công như ảnh (sửa #21) | ✅ |
| 36 | (#30, qa-log 06 #5) Khách vãng lai mở `/thanh-toan` → `/dang-nhap` → đăng nhập xong vào được trang thanh toán hay bị chặn? | BA/PO (02/12): đăng nhập xong **chuyển sang `/gio-hang`** (khác qa-log 06 #5 "quay lại `/thanh-toan`" – srs-review #118) | ✅ |
| 37 | (#30) Sau popup cảnh báo (gõ URL / giỏ trống), người dùng ở trang nào? | BA/PO (02/12): **chuyển vào `/gio-hang`** | ✅ |

## Bổ sung (02/12) – Tách từ câu trả lời đợt 4

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 38 | (#34) Popup "Xác nhận đơn hàng": tên các nút? | BA/PO (02/12, ảnh): biểu tượng "!", nút **"HỦY BỎ"** (nút đóng ở #34) và **"XÁC NHẬN"** | ✅ |
| 39 | (#35) Màn hình thành công ghi "Floral Soul" – tên hệ thống trong SRS là Floral Charm: kiểm tra theo ảnh hay ghi lỗi? | BA/PO (02/12): Expected ghi **đúng tên cửa hàng "Floral Charm"**; "Floral Soul" là lỗi Dev → ghi lỗi khi thực thi | ✅ |
| 40 | Nhấn **F5 khi đang nhập** ở trang thanh toán thì sao? | BA/PO (23/12, rà soát): theo đề xuất QA – ở lại `/thanh-toan`; địa chỉ và ngày giao về mặc định (#7, #14) | ✅ |
| 41 | Nhấn **F5 ở màn hình "Đặt hàng thành công!"** thì sao? | BA/PO (23/12, rà soát): theo đề xuất QA – giỏ đã trống → popup "Không có sản phẩm trong giỏ…" → `/gio-hang` (như #30, #37) | ✅ |
| 42 | (#34, #38) Nhấn **Esc** khi popup "Xác nhận đơn hàng" đang mở thì sao? | BA/PO (23/12, rà soát): theo đề xuất QA – **đóng popup** như nút "HỦY BỎ", ở lại trang thanh toán, không tạo đơn | ✅ |
