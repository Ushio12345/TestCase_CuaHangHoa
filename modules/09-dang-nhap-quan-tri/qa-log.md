# Q&A – Đăng nhập quản trị (`/quan-tri/dang-nhap`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> Nguồn: SRS v3 4.2.1 Đăng nhập quản trị, Phụ lục (FC_14, FC_15; lỗi cố ý số 8). App thực tế xem 10/12 (chưa đăng nhập) chỉ để phát hiện sai lệch.

## A. Chung

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách chức năng Đăng nhập quản trị là ai? Ngày có build test và ngày go-live? | BA/PO (02/12, qa-log 05 #1): không theo dõi Dev, ngày build test, go-live | ✅ |
| 2 | Đăng xuất quản trị (SRS không có) có thuộc 09 không? Nếu có: nút ở đâu, có hộp thoại xác nhận không, đăng xuất xong chuyển đến trang nào? (srs-review #129) | BA/PO (10/12): **Có** Đăng xuất, có hộp thoại xác nhận; xong → `/quan-tri/dang-nhap`. Vị trí nút → #26 | ✅ |
| 3 | Phiên quản trị (cookie `admin_token`) có thời hạn bao lâu? (srs-review #130) | BA/PO (10/12): Phiên **30 ngày** | ✅ |
| 4 | Khách bị chuyển sang đăng nhập từ trang quản trị khác (VD `/quan-tri/hoa`): đăng nhập xong quay lại trang đó hay luôn về `/quan-tri/tong-quan`? | BA/PO (10/12): Luôn về **`/quan-tri/tong-quan`** | ✅ |
| 5 | Quản trị viên đã đăng nhập mở `/quan-tri/dang-nhap`: hiện form hay chuyển về `/quan-tri/tong-quan`? | BA/PO (10/12): Chuyển về **`/quan-tri/tong-quan`** | ✅ |
| 6 | Thành viên đang đăng nhập mở `/quan-tri/dang-nhap`: hiện form hay chuyển đến trang khác? | BA/PO (10/12): **Hiện form** đăng nhập quản trị | ✅ |
| 7 | Nhập tài khoản Thành viên (bảng `khach_hang`) ở trang đăng nhập quản trị: báo FC_15? | BA/PO (10/12): Báo **FC_15** | ✅ |
| 8 | Đăng nhập sai nhiều lần có khóa tài khoản không? Nếu có: sau mấy lần, khóa bao lâu? (khách hàng: 5 lần, 15 phút – qa-log 06 #7, #8) | BA/PO (10/12): Sai **5 lần** → khóa **15 phút**. Chi tiết → #28 – #31 | ✅ |
| 9 | FC_14 hiển thị ở đâu (dưới ô để trống / thông báo trên form / popup)? | BA/PO (10/12): Hiển thị **dưới ô** để trống | ✅ |
| 10 | FC_15 hiển thị ở đâu (dưới ô / thông báo trên form / popup)? | BA/PO (10/12): Hiển thị **thông báo trên form** | ✅ |
| 11 | Có test lỗi cố ý số 8 (mật khẩu chưa mã hóa) và tài khoản cài cứng không? (module 06 đã bỏ – qa-log 06 #12; srs-review #13) | BA/PO (10/12): **Không test** lỗi cố ý số 8 và tài khoản cài cứng | ✅ |
| 12 | Khi chưa đăng nhập, trang đăng nhập vẫn hiện menu quản trị, khối thống kê và tên quản trị viên: là lỗi hay đúng thiết kế? (srs-review #128) | BA/PO (10/12): Là **lỗi**: chưa đăng nhập không được hiện menu quản trị, thống kê, tên quản trị viên | ✅ |
| 13 | Nhãn, gợi ý nhập, tên nút lấy theo SRS ("Đăng nhập") hay theo app ("Xác Nhận Truy Cập")? (srs-review #127) | BA/PO (10/12): Theo **SRS** (nhãn, gợi ý, nút "Đăng nhập") | ✅ |
| 14 | Phạm vi ảnh hưởng cần test gồm: truy cập các trang quản trị 10 – 15, phiên Thành viên đang đăng nhập song song, trang khách khi đang đăng nhập quản trị. Còn chức năng nào khác không? | BA/PO (10/12): Không còn phạm vi ảnh hưởng nào khác | ✅ |

## B. Tên đăng nhập (`ten_dn`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 15 | Có giới hạn độ dài không (11 – 30 theo Phụ lục, hay tối đa 50 theo bảng `adm`)? Ngoài giới hạn thì báo gì? (srs-review #126) | BA/PO (10/12): Tối đa **50** ký tự. Cách xử lý khi quá 50 → #27 | ✅ |
| 16 | Có khoảng trắng đầu / cuối: tự cắt rồi đăng nhập, hay coi là sai (FC_15)? | BA/PO (10/12): **Tự cắt** khoảng trắng đầu / cuối rồi đăng nhập | ✅ |
| 17 | Có phân biệt hoa / thường không? | BA/PO (10/12): **Có** phân biệt hoa / thường | ✅ |
| 18 | Chỉ nhập khoảng trắng: báo FC_14 hay FC_15? | BA/PO (10/12): Báo **FC_14** | ✅ |
| 19 | Sau khi đăng nhập sai: ô Tên đăng nhập giữ giá trị hay bị xóa? | BA/PO (10/12): **Xóa** giá trị | ✅ |

## C. Mật khẩu (`mat_khau`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 20 | Có giới hạn độ dài không? Ngoài giới hạn thì báo gì? | BA/PO (10/12): **Không giới hạn** độ dài | ✅ |
| 21 | Có khoảng trắng đầu / cuối: cắt rồi đối chiếu, hay giữ nguyên? | BA/PO (10/12): **Cắt** khoảng trắng đầu / cuối rồi đối chiếu | ✅ |
| 22 | Có phân biệt hoa / thường không? | BA/PO (10/12): **Có** phân biệt hoa / thường | ✅ |
| 23 | Chỉ nhập khoảng trắng: báo FC_14 hay FC_15? | BA/PO (10/12): Báo **FC_14** | ✅ |
| 24 | Sau khi đăng nhập sai: ô Mật khẩu giữ giá trị hay bị xóa? | BA/PO (10/12): **Xóa** giá trị | ✅ |
| 25 | Nút biểu tượng cạnh ô Mật khẩu có phải nút hiện / ẩn mật khẩu không? (SRS không nêu) | BA/PO (10/12): **Có** – nút hiện / ẩn mật khẩu | ✅ |

## Bổ sung 10/12

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 26 | (#2) Nút Đăng xuất quản trị nằm ở đâu (thanh menu bên / góc trên / khung tên quản trị viên)? | BA/PO (10/12): Nút nằm ở **cuối sidebar** | ✅ |
| 27 | (#15) Tên đăng nhập quá 50 ký tự: chặn không cho gõ, hay cho gõ rồi báo lỗi (mã / nội dung nào)? | BA/PO (10/12): **Chặn** không cho gõ và dán quá 50 ký tự | ✅ |
| 28 | (#8) Khi bị khóa hiển thị gì (popup / thông báo trên form)? Mỗi lần sai có hiện số lần (x/5)? | BA/PO (10/12): **Như trang khách** (qa-log 06 #7, #8): FC_15 trên form kèm số lần sai (x/5); sai lần 5 → popup khóa 15 phút (nội dung không cố định) | ✅ |
| 29 | (#8) Đăng nhập đúng trước lần sai thứ 5 thì bộ đếm có về 0? | BA/PO (10/12): **Có** – bộ đếm về 0 | ✅ |
| 30 | (#8) Bộ đếm / khóa tính theo tài khoản hay theo trình duyệt? Tên đăng nhập không tồn tại có bị đếm? | BA/PO (10/12): **Như trang khách** (qa-log 06 #41 – #45): đếm theo tài khoản, đang khóa thì trình duyệt khác cũng khóa; tên đăng nhập không tồn tại cũng đếm | ✅ |
| 31 | (#8) Bấm "Đăng nhập" khi để trống (FC_14) có tính vào số lần sai? | BA/PO (10/12): **Có** tính | ✅ |
| 32 | (#14) Thành viên đang đăng nhập rồi đăng nhập quản trị trong cùng trình duyệt: phiên Thành viên còn giữ hay bị đăng xuất? | BA/PO (10/12): **Không giữ** phiên Thành viên – chỉ lấy theo lần đăng nhập cuối | ✅ |
| 33 | Khách vãng lai / Thành viên gọi trực tiếp API `GET /api/admin/stats` (không có `admin_token`): trả lỗi 401? (SRS ma trận chỉ nêu 401 cho thêm / sửa / xóa) | BA/PO (10/12): **Có** – trả lỗi 401 | ✅ |
| 34 | (#32) Quản trị viên đang đăng nhập rồi đăng nhập tài khoản Thành viên (ô đăng nhập trang chủ) trong cùng trình duyệt: phiên quản trị còn giữ hay bị đăng xuất? | BA/PO (10/12): **Bị đăng xuất** | ✅ |

## Bổ sung (23/12) – Rà soát mâu thuẫn toàn dự án

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 35 | (#30, #31) Để trống **Tên đăng nhập** thì tính lần sai cho tài khoản nào? | BA/PO (23/12, rà soát): theo đề xuất QA – **không tính**; chỉ tính khi để trống Mật khẩu (như qa-log 06 #46) | ✅ |
| 36 | (#3) Phiên quản trị 30 ngày có được gia hạn khi đang sử dụng không? | BA/PO (23/12, rà soát): theo đề xuất QA – **không**, tính từ lần đăng nhập (như qa-log 06 #48) | ✅ |
| 37 | (#34) Quản trị viên bị chặn ở `/dang-nhap` (qa-log 06 #10) nhưng vẫn đăng nhập Thành viên được bằng ô đăng nhập ở trang chủ: có cố ý không? | BA/PO (23/12, rà soát): theo đề xuất QA – **cố ý**, giữ cả hai quy tắc | ✅ |
