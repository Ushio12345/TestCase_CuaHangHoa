# SRS Review – Floral Charm v3.0

[← Về trang chính](../README.md)

Các điểm mâu thuẫn hoặc còn thiếu phát hiện khi phân tích SRS. Không bao gồm 11 lỗi cố ý được liệt kê trong phụ lục của SRS.

## 1. Mã thông báo lệch giữa các mục

| # | Vị trí | Vấn đề |
|---|---|---|
| 1 | Phụ lục – Bảng quy tắc kiểm tra | `ho_kh`, `ten_kh`, `sdt`, `dia_chi`: mã lỗi "để trống" và "nhập sai" bị đảo so với nội dung mã (VD: `ho_kh` để trống = FC_38 "Họ chứa chữ số") |
| 2 | Đăng ký – `ten_dn` | Mục Đăng ký: để trống = FC_01; Phụ lục: để trống = FC_02 |
| 3 | `mat_khau` | Lỗi để trống dùng FC_04, nhưng FC_04 là "sai độ dài" |
| 4 | Thêm sản phẩm hoa – `mo_ta` | Bảng trường dùng FC_23/FC_24, bảng lỗi dùng FC_25, Phụ lục dùng FC_24/FC_25 |
| 5 | `email` | Phụ lục: để trống = FC_40; mục Đăng ký: FC_09 |
| 23 | Thêm sản phẩm hoa – `ten_hoa` | Bảng trường: để trống = FC_16; Phụ lục: để trống = FC_17 ("Tên hoa sai độ dài") |
| 24 | Thêm sản phẩm hoa – `gia` | Bảng trường: để trống = FC_20; Phụ lục: để trống = FC_21 ("Giá bán ngoài khoảng cho phép") |
| 25 | `mat_khau` – nhập sai | Đăng ký: FC_04 "phải từ 11 đến 30 ký tự"; Phụ lục: FC_41 "Mật khẩu mới phải tối thiểu 11 ký tự" (không nhắc tối đa 30) |
| 26 | `ho_kh` / `ten_kh` | Đăng ký dùng chung FC_05 / FC_06 ("Họ và tên…") cho cả 2 trường; Phụ lục tách riêng FC_38 (Họ) / FC_39 (Tên) |
| 27 | `sdt`, `email` – để trống | Không có thông báo "trống": Đăng ký dùng FC_07 / FC_09 ("… không hợp lệ"). FC_07 và FC_08, FC_09 và FC_40 trùng ý nghĩa |
| 28 | Thanh toán – địa chỉ | Phụ lục: `dia_chi` áp dụng cho Thanh toán với FC_11 / FC_12; mục Thanh toán: `diaChiGiaoHang` dùng FC_30 / FC_31. FC_31 "không hợp lệ" không nêu giới hạn 200 ký tự |

## 2. Giới hạn giao diện khác cơ sở dữ liệu

| # | Trường | Giao diện | Cơ sở dữ liệu |
|---|---|---|---|
| 6 | `email` | Tối đa 50 ký tự | VARCHAR(100) |
| 7 | `dia_chi` / `noi_giao` | Tối đa 200 ký tự | VARCHAR(500) |
| 8 | `mo_ta` (hoa) | Bắt buộc | Cho phép NULL |
| 29 | `ten_hoa` | 5 – 20 ký tự | VARCHAR(100) |
| 30 | `ten_dn` | 11 – 30 ký tự | VARCHAR(50) |
| 31 | `sdt` | 9 – 12 chữ số | VARCHAR(20) |
| 32 | `ma_loai` (hoa) | Bắt buộc | Không có NOT NULL |

## 3. Thiếu hoặc chưa nhất quán

| # | Vị trí | Vấn đề |
|---|---|---|
| 9 | Thanh toán | "Ngày giao hàng mong muốn" không có cột lưu (`ngay_gh` là ngày đã giao) |
| 10 | Thanh toán | Phụ lục ghi `sdt` áp dụng cho Thanh toán, nhưng màn hình không có trường này |
| 11 | Cập nhật thông tin cá nhân | Bước 5 làm mới `/thanh-vien` thay vì `/tai-khoan` |
| 12 | Quy tắc nghiệp vụ | BR-04 dùng cho cả xóa loại hoa và xóa thành viên; BR-01, BR-02 không được định nghĩa |
| 13 | Đăng nhập quản trị | Tài khoản cài cứng chỉ nhắc ở mục chức năng, không có trong phụ lục lỗi |
| 14 | Phụ lục lỗi số 11 | `/api/orders` không gắn với chức năng nào (không có chức năng xem lịch sử đơn hàng) |
| 15 | Lỗi cố ý số 6 | Mục chức năng và phụ lục mô tả khác nhau |
| 16 | Xóa sản phẩm hoa | Xóa luôn `ct_don_dat_hang` liên quan → mất lịch sử đơn hàng |
| 17 | Kiểu dữ liệu | Giá tiền dùng FLOAT |
| 18 | Giỏ hàng | SRS ghi lưu ở bộ nhớ trình duyệt; BA/PO confirm lưu theo tài khoản; không có bảng lưu giỏ hàng |
| 19 | Thêm sản phẩm hoa – URL, tên nút | SRS: `/quan-tri/hoa`, nút "Lưu sản phẩm"; màn hình: `/quan-tri/hoa/them`, nút "Thêm mới" |
| 20 | Thêm sản phẩm hoa – `gia` | SRS: sự kiện "Thay đổi giá trị – định dạng tiền"; BA/PO confirm: không định dạng trong ô nhập, để nguyên số |
| 21 | Thêm sản phẩm hoa – nút | Màn hình có nút Tải lên, Làm lại, Quay lại; SRS không mô tả (hành vi lấy theo BA/PO, xem qa-log module 12) |
| 22 | Thêm sản phẩm hoa – `mo_ta` | SRS (sự kiện "đếm ký tự") và BA/PO: có bộ đếm ký tự; màn hình không có bộ đếm |
| 33 | `email` – độ dài tối thiểu | Phụ lục: 5 – 50 ký tự; mục Đăng ký chỉ ghi "tối đa 50 ký tự" |
| 34 | Tên bảng | Thiết kế CSDL: `DONDATHANG`, `CT_DONDATHANG`; luồng xử lý và cột khóa ngoại: `don_dat_hang`, `ct_don_dat_hang` |
| 35 | Giỏ hàng → Thanh toán | Giỏ hàng bước 5: nút "Thực hiện thanh toán"; Thanh toán bước 1: "chọn 'Thanh toán' từ trang giỏ hàng" (BA/PO chốt theo tên ở Giỏ hàng – qa-log 01 #21) |
| 36 | Giỏ hàng | Điều kiện tiên quyết "đã thêm ít nhất 1 sản phẩm", nhưng có màn hình "Giỏ hàng khi chưa có sản phẩm" |
| 37 | Đăng nhập khách hàng – `ten_dn` | Phụ lục áp quy tắc 11 – 30 ký tự, kiểm tra khi rời ô cho cả Đăng nhập; mục Đăng nhập chỉ kiểm tra khi bấm gửi biểu mẫu, quy tắc "tên đăng nhập đã đăng ký" |
| 38 | Thêm sản phẩm hoa | Bước 2 có nhập "đường dẫn ảnh" nhưng bảng trường không có `hinh_anh` |
| 39 | Sửa loại hoa | Không có kiểm tra trùng tên (FC_28) và giới hạn 100 ký tự như Thêm loại hoa |
| 40 | Cập nhật thông tin cá nhân | Không có bảng trường (trường nào được sửa, `email` có kiểm tra trùng không); FC_41 chỉ xuất hiện ở Phụ lục |
| 41 | Đăng tin tức | Không có bảng trường: `tieu_de` VARCHAR(200) không có giới hạn trên giao diện, `hinh_anh` không có quy tắc |
| 42 | Tin tức phía khách hàng | Ma trận phân quyền có "Xem tin tức", Đăng tin tức nhắc "Trang tin tức phía khách hàng", nhưng không có chức năng / URL tương ứng |
| 43 | Ma trận phân quyền | Không mô tả cách chặn (ẩn / chuyển hướng / thông báo) khi Thành viên vào Đăng ký / Đăng nhập, Quản trị viên vào Đăng ký / Đăng nhập / Thanh toán / Tài khoản; không có dòng cho Quản lý thành viên, Tin tức, Thống kê |
| 44 | Thông báo thành công | Đăng ký, đặt hàng, cập nhật, thêm / sửa / xóa chỉ ghi "hiển thị thông báo thành công", không có mã và nội dung trong Danh sách thông báo |
| 45 | Xóa đơn hàng, Xóa thành viên | Không có hộp thoại xác nhận (các chức năng xóa khác đều có) |
| 46 | Lỗi cố ý số 7 | Mục chức năng chỉ ghi ở Thêm loại hoa ("khách vãng lai gọi trực tiếp được"); Phụ lục: addProduct, addCategory, addNews, "bằng mã xác thực của khách hàng" |
| 47 | Thêm sản phẩm hoa – `ten_hoa` | SRS: trên 20 ký tự → FC_17; BA/PO: chặn gõ quá 20 → FC_17 chỉ còn cho trường hợp dưới 5 ký tự |
| 48 | Thêm sản phẩm hoa – `mo_ta` | SRS: trên 250 ký tự → FC_25 (bảng trường FC_24); BA/PO: chặn gõ ở 250 → thông báo "quá dài" không bao giờ hiện |
| 49 | Thêm sản phẩm hoa – sau khi lưu | SRS bước 5: "làm mới dữ liệu trang → hiển thị thông báo thành công"; BA/PO: chuyển về trang danh sách hoa |
| 50 | Thêm sản phẩm hoa – `hinh_anh` | CSDL: VARCHAR(500); BA/PO: đường dẫn ảnh không giới hạn độ dài (qa-log 12 #42). **BA/PO chốt (10/11):** theo SRS, tối đa 500 ký tự |
| 51 | Tìm kiếm sản phẩm hoa – bước 3 | SRS: tìm theo tên trong bảng `hoa`, không lọc `trang_thai`; BA/PO: hoa Ẩn không xuất hiện trong kết quả (qa-log 12 #45). **BA/PO chốt (10/11):** hoa Ẩn cũng không hiện trong danh sách hoa ở trang chủ của khách |
| 52 | Thêm sản phẩm hoa – `ten_hoa` | Danh sách thông báo không có mã cho lỗi "ký tự không hợp lệ" của Tên hoa; BA/PO: báo "không hợp lệ" (qa-log 12 #5, #47). **BA/PO chốt (10/11):** coi như để trống, hoặc bổ sung thông báo "Tên hoa không hợp lệ" |
| 53 | Thêm sản phẩm hoa – `hinh_anh` | Danh sách thông báo không có mã cho "đường dẫn ảnh quá dài" và "đường dẫn ảnh không hợp lệ"; BA/PO: "Đường dẫn ảnh vượt quá 500 ký tự", "Đường dẫn ảnh không hợp lệ" (qa-log 12 #22, #53) |
| 54 | Sửa sản phẩm hoa – màn hình | "Thiết kế màn hình: Không có", không có bảng trường; bước 2: "hộp thoại biểu mẫu", trong khi Thêm là trang riêng `/quan-tri/hoa/them` (qa-log 12 #54) |
| 55 | Sửa sản phẩm hoa – bước 4 | `UPDATE hoa SET ten_hoa=..., gia=...` không nêu đủ cột được cập nhật (`ma_loai`, `mo_ta`, `hinh_anh`, `trang_thai`, `ngay_d`?) (qa-log 12 #54, #57) |
| 56 | Sửa sản phẩm hoa – bước 5 | "Làm mới trang chi tiết và trang danh sách": phân hệ quản trị không có trang chi tiết sản phẩm |
| 57 | Xóa sản phẩm hoa – bước 4, 5 | 2 lệnh `DELETE FROM ct_don_dat_hang` và `DELETE FROM hoa` không yêu cầu giao dịch CSDL → lỗi ở lệnh 2 làm mất chi tiết đơn hàng mà hoa vẫn còn |
| 58 | Xóa sản phẩm hoa vs Xóa loại hoa / Xóa thành viên | Loại hoa đang có sản phẩm → chặn (FC_29); thành viên có đơn hàng → chặn (FC_34); hoa đã có trong đơn hàng → **xóa luôn** chi tiết đơn (xem #16) (qa-log 12 #64) |
| 59 | Xóa sản phẩm hoa – thông báo | FC_26 chỉ ghi "Lỗi cơ sở dữ liệu"; nội dung hộp thoại xác nhận và nút hủy không định nghĩa (chỉ có "Đồng ý xóa") (qa-log 12 #62, #65) |
| 60 | Danh sách sản phẩm hoa (`/quan-tri/hoa`) | Có ảnh màn hình "Trang quản lý sản phẩm hoa" nhưng không có mục chức năng: cột, sắp xếp, tìm kiếm, phân trang (qa-log 12 #67) |
| 61 | Sửa sản phẩm hoa – màn hình | SRS: "hộp thoại biểu mẫu"; BA/PO: trang riêng `/quan-tri/hoa/sua/[ma_hoa]`; SRS nút "Lưu thay đổi", BA/PO: "Cập nhật thông tin" (qa-log 12 #54, #56) |
| 62 | Xóa sản phẩm hoa – bước 4, 5 | SRS: `DELETE FROM ct_don_dat_hang` rồi `DELETE FROM hoa` (xóa cứng); BA/PO: hoa đã xóa vẫn hiển thị (làm mờ) trong đơn hàng → không thể xóa cứng chi tiết đơn. BA/PO chốt: **xóa mềm** – `trang_thai = 0`, không `DELETE` (qa-log 12 #64, #74) |
| 63 | Sửa / Xóa sản phẩm hoa – thông báo thành công | Không có mã trong Danh sách thông báo; BA/PO: popup "Tuyệt vời!" – "Thông tin hoa đã được cập nhật thành công!", "Đã xoá thành công" (bổ sung #44; qa-log 12 #57, #63) |
| 64 | Danh sách sản phẩm hoa – giá | SRS Định dạng tiền tệ: "150.000đ"; ảnh màn hình quản trị: "450.000 đ" (có khoảng trắng). BA/PO chốt theo SRS: "450.000đ" (qa-log 12 #73) |
| 65 | Xóa sản phẩm hoa – trạng thái `hoa.trang_thai` | Bảng `hoa`: `trang_thai` chỉ có 1 = Hiển thị, 0 = Ẩn; BA/PO: xóa mềm = `trang_thai = 0` → hoa đã xóa trùng hoa Ẩn. Mâu thuẫn: danh sách quản trị hiển thị hoa Ẩn (#73) vs xóa xong dòng biến mất (#63); Xóa loại hoa không tính hoa đã xóa (#75) nhưng không phân biệt được với hoa Ẩn; Tổng số hoa (Thống kê) có giảm sau khi xóa không (qa-log 12 #76) |
| 66 | Xem trang chủ & lọc hoa – luồng | Chỉ mô tả lọc theo loại; không mô tả nội dung trang chủ `/` (banner, "Thiết Kế Mới Nhất", "Hoa đặc biệt", khung Thành viên, Tìm kiếm nhanh) và `/hoa` khi không lọc (qa-log 02 #1 – #3). **BA/PO (19/11):** khung Thành viên, Tìm kiếm nhanh → module sau; "Thiết Kế Mới Nhất" 4 thẻ, mở rộng → 8 thẻ / trang; "Hoa đặc biệt" tạm fix cứng |
| 67 | Xem trang chủ & lọc hoa – màn hình | Ảnh `scr_02`, `scr_03` có ô "Sắp xếp: Mới nhất", dòng "N sản phẩm tinh hoa được tìm thấy", phân trang (1, 2, 3, Tiếp – chỉ nhắc ở lỗi cố ý số 2); SRS không có quy tắc (tùy chọn sắp xếp, số sản phẩm / trang) (qa-log 02 #4, #5, #8). **BA/PO chốt (19/11):** 8 sản phẩm / trang; sắp xếp Mới nhất, Giá tăng dần, Giá giảm dần; N = tổng số hoa trong bộ lọc |
| 68 | Xem trang chủ & lọc hoa – giá | SRS Định dạng tiền tệ: `150.000đ`; ảnh màn hình: `450.000 ₫` (có khoảng trắng, ký hiệu ₫) – cùng dạng #64 (qa-log 02 #10). **BA/PO chốt (19/11):** theo SRS `150.000đ` |
| 69 | Xem trang chủ & lọc hoa – bước 3 | SQL cố định `ma_loai = 1`; không có truy vấn cho `/hoa` (Tất cả các loại hoa), không nêu xử lý `?loai=` không hợp lệ / không tồn tại (qa-log 02 #12). **BA/PO chốt (19/11):** `?loai=` không hợp lệ → FC_36 |
| 70 | Xem trang chủ & lọc hoa – ảnh | Ảnh `scr_02`, `scr_03`: ảnh lỗi hiện chữ alt ("Dáng Ngọc Tinh Khôi", "Hoa Cưới Boho"); BA/PO (qa-log 12 #17): hiển thị ảnh mặc định (qa-log 02 #14). **BA/PO (19/11):** trang khách hiển thị tên hoa ở alt → mâu thuẫn 12 #17. **BA/PO chốt (19/11):** cả trang khách và trang quản lý, ảnh lỗi hoặc không có ảnh → alt = tên hoa, thay 12 #17 (qa-log 02 #25) |
| 71 | `hoa.ma_loai` – trang khách | Không NOT NULL (#32) → hoa không có loại có hiển thị ở "Tất cả các loại hoa" không, không thuộc mục nào trong Danh mục (qa-log 02 #13). **BA/PO chốt (19/11):** có hiển thị ở "Tất cả các loại hoa" |
| 72 | Danh mục loại hoa (trang khách) – thứ tự | BA/PO: Danh mục sắp theo thời gian tạo, trùng thì theo tên (qa-log 02 #22); bảng `loai_hoa` chỉ có `ma_loai`, `ten_loai`, không có cột ngày tạo (qa-log 02 #28). **BA/PO chốt (19/11):** loại mới thêm hiện cuối danh sách, không xét ngày tạo |
| 73 | Xem trang chủ & lọc hoa – phân trang | SRS (lỗi cố ý số 2): nút "1, 2, 3, Tiếp"; BA/PO: dạng `< 1 2 3 >`, trang 1 nút `<` disable (qa-log 02 #24); qa-log 02 #4: trang đầu / cuối **ẩn** nút (qa-log 02 #29). **BA/PO chốt (19/11):** `< 1 2 3 >`, trang 1 nút `<` disable, trang cuối nút `>` disable |
| 74 | Thêm / Sửa sản phẩm hoa – trả lời BA 25/11 | Trả lời mới lệch câu đã chốt: Tải lên có upload file JPG / PNG (đã chốt: chưa có); không kiểm tra link (đã chốt: "Đường dẫn ảnh không hợp lệ"); cấm hết ký tự đặc biệt ở `ten_hoa`, `mo_ta`, `hinh_anh` (đã chốt: danh sách ký tự được phép; link không thể thiếu `:` `/` `.`); trim mọi trường (đã chốt: chỉ Tên hoa); giá nhận `150.000` (đã chốt: chỉ gõ số); hoa bị xóa khi đang sửa vẫn lưu (đã chốt: báo lỗi); nội dung popup sửa thành công khác ảnh 17/11 (qa-log 12 #82 – #88) |
| 75 | `hoa.hinh_anh` – Thêm / Sửa sản phẩm hoa | SRS chỉ có `hinh_anh VARCHAR(500)` (Đường dẫn hình ảnh): không quy định định dạng được phép, dung lượng / kích thước pixel tối đa, xử lý link lỗi (404, không phải ảnh, quá thời gian chờ), ảnh xem trước, thông báo lỗi; BA 25/11 thêm upload file JPG / PNG nhưng không nói `hinh_anh` lưu gì (qa-log 12 #89 – #96) |
| 76 | Tìm kiếm nâng cao `/tim-kiem-nang-cao` | SRS v2 chỉ có 4.1.2 `/tim-kiem` với 1 ô từ khóa; trang nâng cao (Tên sản phẩm, Mô tả, Loại hoa, "KẾT QUẢ (N)", nút Chi tiết / Thêm vào giỏ) không có mục chức năng, ảnh màn hình, bảng trường, thông báo (qa-log 03 #1). **SRS v3 (27/11):** bổ sung mục 4.1.3 Tìm kiếm nâng cao (luồng, FC_37, ảnh màn hình); vẫn không có bảng trường |
| 77 | 4.1.2 Tìm kiếm – bước 3 vs trang nâng cao | SRS: tìm sản phẩm có **tên** khớp từ khóa trong bảng `hoa`; trang nâng cao tìm thêm theo **mô tả** và **loại hoa**, không nêu cách kết hợp điều kiện (qa-log 03 #1, #7). **SRS v3:** thỏa mãn **đồng thời** các tiêu chí đã nhập, tiêu chí trống bỏ qua |
| 78 | 4.1.2 Tìm kiếm – quy tắc từ khóa | Không có độ dài tối đa, trim khoảng trắng, xử lý ô trống, kiểu khớp (một phần / chính xác, hoa / thường, có dấu / không dấu), ký tự đại diện `%` `_` của `ILIKE` (app: `%` → toàn bộ hoa; ` hồng ` ra ít kết quả hơn `hồng`; `HONG` → 0) (qa-log 03 #2, #3, #19 – #25, #27 – #33). **SRS v3:** chỉ chốt "không phân biệt chữ hoa / thường"; các điểm khác vẫn thiếu **BA/PO (28/11):** khớp gần đúng (một phần), cả cụm đúng thứ tự; phân biệt có dấu; không trim, không gộp khoảng trắng, toàn khoảng trắng vẫn tìm; tối đa 200 ký tự (chặn); chỉ chữ, số, khoảng trắng – ký tự khác báo lỗi dưới ô khi bấm "Tìm kiếm" (app: `%` → toàn bộ hoa → ghi lỗi khi thực thi) |
| 79 | 4.1.2 Tìm kiếm – FC_37 | SRS: không có sản phẩm khớp → FC_37 "Không tìm thấy sản phẩm phù hợp"; trang nâng cao không hiện thông báo nào (không kết quả, trống cả 3 ô, `loai` không hợp lệ) (qa-log 03 #9, #36). **SRS v3:** 4.1.3 chốt FC_37 khi không có kết quả; trống cả 3 tiêu chí → không tìm, không hiển thị kết quả. App không hiện FC_37 → ghi lỗi khi thực thi **BA/PO (28/11):** vẫn hiện "Kết quả (0)", FC_37 dưới khung tìm kiếm; nội dung FC_37 mâu thuẫn → #86 |
| 80 | 4.1.2 Tìm kiếm – bước 4 | "Hiển thị danh sách các sản phẩm hoa phù hợp": không định nghĩa nội dung thẻ, thứ tự, phân trang, dòng "KẾT QUẢ (N)"; giá trên trang nâng cao `880.000 đ` khác Định dạng tiền tệ `150.000đ` (qa-log 03 #10, #11). **SRS v3:** "Kết quả (n)", thẻ gồm ảnh, loại hoa, tên, giá bán, mô tả, nút "Chi tiết", "Thêm vào giỏ"; ảnh màn hình giá `150.000đ` (app `880.000 đ` → ghi lỗi khi thực thi). **BA/PO (28/11):** n = tổng số hoa phù hợp; thứ tự như `/hoa` (Mới nhất); không có ô Sắp xếp; 10 sản phẩm / trang, phân trang `< 1 2 3 >` chỉ hiện khi > 10, không có tham số trang; tên / mô tả tối đa 20 ký tự + "…", không tooltip (qa-log 03 #37 – #41) |
| 81 | Tìm kiếm nâng cao – Loại hoa | Danh sách chọn sắp A→Z, nhãn "Tất cả các loài"; Danh mục cùng trang sắp theo thứ tự thêm, nhãn "Tất cả các loài hoa" (qa-log 02 #28; qa-log 03 #8) **BA/PO (28/11):** Loại hoa theo thứ tự như Danh mục (thứ tự thêm), gồm cả loại chưa có hoa → app A→Z ghi lỗi khi thực thi |
| 82 | Trang khách – khối phụ | Cột trái "Giá sản phẩm" (10 khoảng giá), "Thống kê" (Tổng số loại hoa, Tổng số hoa, Số khách hàng); cột phải "Tìm kiếm nhanh" (nút "+", link Tìm Kiếm Nâng Cao) – SRS không mô tả, chưa thuộc module nào (qa-log 03 #14) |
| 83 | 4.1.3 Tìm kiếm nâng cao – Tác nhân | 4.1.3: chỉ Khách vãng lai, Thành viên; Ma trận phân quyền "Tìm kiếm & lọc hoa": cả Quản trị viên cũng Cho phép. Không nêu cách chặn Quản trị viên; trang khách coi Quản trị viên là chưa đăng nhập (qa-log 02 #30) (qa-log 03 #17) |
| 84 | 4.1.3 Tìm kiếm nâng cao – lỗi cố ý số 10 | 4.1.2 và Phụ lục: lỗ hổng SQL tại `/api/products?keyword=`; 4.1.3 cùng kiểu so khớp nhưng không nhắc lỗi cố ý số 10 hay ký tự đặc biệt (app: `%` → toàn bộ hoa) (qa-log 03 #25, #33, #36) **BA/PO (28/11):** ký tự `'` `=` không hợp lệ (báo lỗi); không cần test qua URL – lỗi cố ý số 10 không áp cho trang nâng cao |
| 85 | 4.1.3 Tìm kiếm nâng cao – Danh mục | Ảnh "Trang tìm kiếm nâng cao": Loại hoa = "Hoa Hồng" thì Danh mục bên trái tô sáng "Hoa Hồng"; luồng không mô tả việc đồng bộ Danh mục ↔ Loại hoa (qa-log 03 #18) |
| 86 | 4.1.2, 4.1.3 và Danh mục thông báo – FC_37 | Cùng mã FC_37, 3 nội dung: 4.1.2 "Không có sản phẩm nào khớp với từ khóa" · 4.1.3 "Không có sản phẩm nào thỏa mãn các tiêu chí đã nhập" · Danh mục thông báo "Không tìm thấy sản phẩm phù hợp" (qa-log 03 #43). **BA/PO (28/11):** trang nâng cao dùng "Không có sản phẩm nào thỏa mãn các tiêu chí đã nhập" |
| 87 | 4.1.6 Đăng ký – `gioi_tinh` | SRS: nút chọn Nam (1) / Nữ (0); CSDL `gioi_tinh` INT (1: Nam, 0: Nữ). App: danh sách chọn Nam (1) / Nữ (0) / **Khác (2)** (qa-log 05 #49, #50). **BA/PO chốt (02/12):** theo SRS – nút chọn, chỉ Nam (1) / Nữ (0) → app ghi lỗi khi thực thi |
| 88 | 4.1.6 Đăng ký – nhãn, gợi ý | SRS: "Họ và tên đệm", "Địa chỉ nhận hàng"; gợi ý `Nhập tên đăng nhập từ 11 đến 30 ký tự`, `Nguyễn Văn`, `An`, `0987654321`, `an.nguyen@example.com`. App: "Họ", "Địa chỉ nhà"; gợi ý `HungNX` (6 ký tự – trái quy tắc 11 – 30), `Nguyễn Xuân`, `Hùng`, `0912345678`, `hungnx@email.com` |
| 89 | 4.1.6 Đăng ký – bước 1 | SRS: chọn "Đăng ký" ở thanh đầu trang; app: thanh đầu trang không có "Đăng ký" (chỉ biểu tượng 👤 → `/dang-nhap`), chỉ vào được từ link "Đăng ký ngay" ở `/dang-nhap` (qa-log 05 #2) |
| 90 | 4.1.6 Đăng ký – nút | App có nút "Làm trắng form" và nút làm mới captcha; SRS không mô tả (captcha là chuỗi cố định `KS72W`) (qa-log 05 #8, #9). **BA/PO (02/12):** Làm trắng form → ô trống, Giới tính về Nam; làm mới captcha → **đổi mã**, chỉ mã mới hợp lệ (qa-log 05 #58) – mâu thuẫn SRS "khớp chính xác chuỗi cố định `KS72W`" |
| 91 | Danh sách thông báo – Đăng ký | Không có mã cho: `ten_dn` chứa khoảng trắng / ký tự không phải chữ, số (FC_02 chỉ "sai độ dài"); `ho_kh`, `ten_kh` quá 50 ký tự (FC_06 chỉ "chứa chữ số"); `email` dưới 5 / quá 50 ký tự (qa-log 05 #15, #28, #33, #42). **BA/PO (02/12):** hiển thị thông báo phù hợp dưới ô (nội dung không cố định) |
| 92 | 4.1.6 Đăng ký – bước 4 | Không nêu lỗi hiển thị ở đâu (dưới ô / hộp thoại), hiện 1 hay tất cả lỗi khi nhiều trường sai, thứ tự khi vừa sai trường vừa sai captcha / trùng Tên đăng nhập, Email (qa-log 05 #4, #5). **BA/PO (02/12):** lỗi dưới ô của tất cả trường sai, hiện cùng lúc |
| 93 | 4.1.6 Đăng ký – FC_03, FC_10 | SRS: trùng Tên đăng nhập / Email kiểm tra khi "Rời ô nhập / Bấm gửi biểu mẫu"; BA/PO (02/12): chỉ kiểm tra khi bấm "Đăng ký" (qa-log 05 #6). **BA/PO chốt (02/12):** theo SRS – kiểm tra khi rời ô và khi bấm "Đăng ký" |
| 94 | 4.1.6 Đăng ký – `sdt` | BA/PO (02/12): không cho trùng số điện thoại (qa-log 05 #37, #63); CSDL `sdt` không UNIQUE, SRS không có bước kiểm tra trùng và mã thông báo. **BA/PO chốt (02/12):** không cho trùng (CSDL cần UNIQUE; thông báo phù hợp dưới ô) |
| 95 | Ma trận phân quyền – Quản trị viên ở trang khách | qa-log 02 #30: `/`, `/hoa` coi Quản trị viên là chưa đăng nhập (hiện ô đăng nhập); qa-log 05 #60: Quản trị viên mở `/dang-ky` → chuyển về `/quan-tri/tong-quan` (trang khách nhận biết được phiên quản trị). **BA/PO chốt (02/12):** Quản trị viên → trang quản trị, khách → trang khách (chuyển hướng theo role) |
| 96 | 4.1.7 Đăng nhập khách hàng – bước 5 | "Chuyển người dùng về trang chủ hoặc trang đang xem trước đó": không nêu khi nào về trang chủ, khi nào về trang trước (mở `/dang-nhap` trực tiếp, bị chuyển từ `/thanh-toan`, `/tai-khoan`, đang ở `/gio-hang`, `/hoa/[id]`) (qa-log 06 #5; qa-log 01 #18) |
| 97 | 4.1.7 Đăng nhập khách hàng – phiên | Cookie `session_expiry` không có thời hạn; không có chức năng **Đăng xuất** (không mục, không URL, không nút) (qa-log 06 #4, #6). **BA/PO (02/12):** phiên 30 ngày; Đăng xuất ở `/thanh-vien` (👤 khi đã đăng nhập) và khung tài khoản bên phải; đăng xuất có hộp thoại xác nhận → `/dang-nhap`, xóa cookie; hết phiên → popup (qa-log 06 #26, #27, #29) |
| 98 | 4.1.7 Đăng nhập khách hàng – màn hình | App có link "Quên mật khẩu?" → `/quen-mat-khau`; SRS không có chức năng / màn hình tương ứng (qa-log 06 #3). **BA/PO (02/12):** bổ sung vào module 06; luồng và thông báo chưa có (qa-log 06 #24, #25) |
| 99 | 4.1.7 Đăng nhập vs Quản lý thành viên | Không nêu Thành viên đang đăng nhập bị Quản trị viên xóa thì phiên (cookie `token` còn hạn) xử lý thế nào (qa-log 06 #11). **BA/PO (02/12):** đăng xuất ngay, hiện popup rồi chuyển `/dang-nhap` |
| 100 | 4.1.7 Đăng nhập – khóa tài khoản | BA/PO (02/12): sai tài khoản / mật khẩu → alert trên form đếm số lần sai; sai 5 lần → popup khóa tạm thời 15 phút (qa-log 06 #7, #8). SRS không có quy tắc này; bảng `khach_hang` không có cột lưu số lần sai / thời điểm khóa; Danh sách thông báo không có mã cho alert đếm và popup khóa (qa-log 06 #30 – #34). **BA/PO (02/12):** bổ sung quy tắc vào yêu cầu; đếm theo tài khoản, đăng nhập đúng thì về 0 |
| 101 | Trang `/thanh-vien` | BA/PO (02/12): bấm 👤 trên header khi đã đăng nhập → `/thanh-vien` có nút Đăng xuất (qa-log 06 #4). SRS không có trang này; Cập nhật thông tin cá nhân là `/tai-khoan` nhưng bước 5 lại làm mới `/thanh-vien` (#11) (qa-log 06 #28). **BA/PO (02/12):** bổ sung `/thanh-vien` – "Thông Tin Thành Viên" (Tên Tài Khoản, Mật Khẩu ••••, Họ Và Tên, Địa Chỉ, Số Điện Thoại, Email, Giới Tính, nút "Thay đổi thông tin"); "Quản lý tài khoản" → `/thanh-vien` |
| 102 | Quên mật khẩu (`/quen-mat-khau`) | BA/PO (02/12): form gồm Mật khẩu cũ, Mật khẩu mới, Nhập lại mật khẩu mới (qa-log 06 #24). Mâu thuẫn mục đích: người quên mật khẩu không nhập được Mật khẩu cũ; người chưa đăng nhập không có ô xác định tài khoản (Tên đăng nhập / Email); SRS không có chức năng, bảng trường, thông báo (qa-log 06 #37 – #39). **BA/PO (02/12):** xác định tài khoản bằng Email, vẫn giữ Mật khẩu cũ; Mật khẩu mới theo quy tắc Đăng ký; thành công → popup → `/dang-nhap` |
| 103 | 4.1.4 Xem chi tiết & thêm vào giỏ – bước 3 "chọn số lượng" | Không có quy tắc số lượng: giá trị mặc định, tối thiểu, tối đa, dạng nhập (nút (−) / (+) hay gõ tay), lỗi và thông báo; tối đa 99 chỉ chốt ở Giỏ hàng (qa-log 01 #1). Ảnh màn hình và app không có ô số lượng (qa-log 01 #22: BA – bug màn hình) (qa-log 04 #10 – #16) **BA/PO (02/12):** nút (−) / (+) và gõ tay, mặc định 1, tối đa 99 ((+) disable ở 99, (−) disable ở 1); chặn trống / 0 / âm / chữ / ký tự đặc biệt / thập phân, lọt qua → 1; gõ 100 → về 1; thêm xong về 1; cộng dồn vượt 99 → không thêm, thông báo phù hợp (khác 01 #4 "vẫn báo thành công") (qa-log 04 #30, #35) |
| 104 | 4.1.4 – bước 4 | Không có thông báo thêm vào giỏ thành công (mã, nội dung, dạng hiển thị) trong mục chức năng và Danh sách thông báo; qa-log 01 #23 nói có popup "đã thêm vào giỏ hàng" thuộc chức năng này (bổ sung #44) (qa-log 04 #17) **BA/PO (02/12):** mọi lần thêm thành công → popup "Thành công" – `Đã thêm "<tên hoa>" vào giỏ hàng!` (qa-log 04 #32) |
| 105 | 4.1.4 – bước 2, màn hình | Không có danh sách thông tin hiển thị (tên, loại hoa, ảnh, ngày đăng, giá, mô tả) và định dạng ngày; ảnh "Trang chi tiết sản phẩm hoa" bị cắt (không thấy giá, số lượng, nút). App: giá `5.000 ₫` khác Định dạng tiền tệ `150.000đ` (cùng dạng #64, #68); nút "Thêm vào giỏ" khác SRS "Thêm vào giỏ hàng" (qa-log 01 #21) (qa-log 04 #3 – #5) **BA/PO (02/12):** bố cục như `/hoa/17`; ngày `dd/MM/yyyy HH:mm:ss` 24 giờ, có số 0 đầu (app `16:09:02 6/10/2026` → ghi lỗi khi thực thi); giá, tên nút theo SRS (qa-log 04 #26) |
| 106 | 4.1.4 – ngoại lệ | Chỉ nêu hoa Ẩn (`trang_thai = 0`) → 404; không nêu `id` không tồn tại / không phải số / 0 / âm, hoa đã xóa (qa-log 12 #66 chốt 404), nội dung trang 404 (qa-log 04 #8) **BA/PO (02/12):** các trường hợp trên đều → trang 404 |
| 107 | 4.1.4 – tiền điều kiện, bước 1 | Chỉ ghi "danh sách hoa, kết quả tìm kiếm hoặc trang chủ" và "bấm tên hoặc ảnh"; 4.1.3 có nút "Chi tiết" trên thẻ kết quả, trang chủ có khối "Hoa đặc biệt" (qa-log 02 #19), truy cập URL trực tiếp không được nêu (qa-log 04 #2; qa-log 03 #12) **BA/PO (02/12):** tất cả đường vào trên đều thuộc 04 |
| 108 | 4.1.4 vs Ma trận phân quyền vs #95 | Ma trận ("Xem sản phẩm", "Thêm sản phẩm vào giỏ hàng") và 4.1.4: Quản trị viên **được** xem chi tiết, thêm vào giỏ; BA/PO (#95, 02/12): Quản trị viên mở trang khách → chuyển trang quản trị (qa-log 04 #9) **BA/PO chốt (02/12):** theo ma trận – Quản trị viên xem được và thêm được vào giỏ, quy tắc như khách hàng (qa-log 04 #34) |
| 109 | 4.1.4 – thông báo | BA/PO (02/12) bổ sung thông báo không có mã trong Danh sách thông báo: "Hiện không có mô tả cho sản phẩm này...", "Không rõ" (hoa không có loại), "Giỏ hàng đã đầy. Vui lòng xoá bớt sản phẩm để tiếp tục.", "Giá đã được cập nhật", popup "Thành công" – `Đã thêm "<tên hoa>" vào giỏ hàng!`; thông báo hoa bị ẩn / xóa và vượt 99 – nội dung không cố định (qa-log 04 #5, #20 – #22, #28, #32, #35) |
