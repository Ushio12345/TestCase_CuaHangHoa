# Q&A – Đăng nhập khách hàng (`/dang-nhap`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm · ⤵ Đã tách thành câu hỏi mới (xem # mới)

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> Nguồn: SRS v3 4.1.7 Đăng nhập khách hàng, Phụ lục (Danh sách thông báo FC_14, FC_15; lỗi cố ý số 3, số 8). App thực tế xem 02/12 chỉ để phát hiện sai lệch.
>
> 02/12: #1, #9, #10 dùng lại câu trả lời BA/PO đã chốt ở qa-log 05 (#1, #59, #60). BA/PO trả lời đợt 1 (kèm ảnh khung tài khoản sau đăng nhập: "Chào, <tên>!", "THÀNH VIÊN THÂN THIẾT", "Quản lý tài khoản", "Đăng xuất"); #14 – #21: BA/PO cho áp quy tắc trường đã chốt ở Đăng ký (qa-log 05).

## A. Chung

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách chức năng Đăng nhập khách hàng là ai? Ngày có build test và ngày go-live? | BA/PO (02/12, qa-log 05 #1): không theo dõi Dev, ngày build test, go-live | ✅ |
| 2 | Ô đăng nhập ở khung Thành viên (trang chủ `/`, `/hoa`) và biểu tượng 👤 ở thanh đầu trang có thuộc phạm vi 06 không? (qa-log 02 #1 dời khung Thành viên sang "module sau") | BA/PO (02/12): **có** – ô đăng nhập ở khung Thành viên và 👤 thuộc 06 | ✅ |
| 3 | Link "Quên mật khẩu?" (`/quen-mat-khau`, app có, SRS không có): trong phạm vi 06 hay ngoài phạm vi? (srs-review #98) | BA/PO (02/12): **bổ sung vào 06**. Luồng, thông báo → #24, #25 | ✅ |
| 4 | Đăng xuất (SRS không có): thuộc 06 không? Nếu có: nút ở đâu, sau khi đăng xuất chuyển đi đâu, cookie `token` / `session_expiry` bị xóa? (srs-review #97) | BA/PO (02/12): thuộc 06; nút **Đăng xuất** ở 2 nơi: trang `/thanh-vien` (bấm 👤 trên header khi đã đăng nhập) và khung tài khoản bên phải (dưới "Quản lý tài khoản"). Kết quả sau đăng xuất → #26 – #28 | ✅ |
| 5 | SRS bước 5 "chuyển về trang chủ hoặc trang đang xem trước đó": trang nào đăng nhập xong quay lại trang đó (`/thanh-toan`, `/tai-khoan`, `/hoa/[id]`…), trường hợp nào về trang chủ (VD mở `/dang-nhap` trực tiếp)? (srs-review #96; qa-log 01 #18 đã chốt `/gio-hang` → ở lại giỏ hàng) | BA/PO (02/12): **đúng** – bị chuyển sang đăng nhập từ `/tai-khoan`, `/hoa/[id]` → đăng nhập xong quay lại trang đó; bị chuyển từ `/thanh-toan` → đăng nhập xong chuyển **`/gio-hang`** (sửa theo BA/PO 02/12 – qa-log 07 #36; srs-review #118); mở `/dang-nhap` trực tiếp → trang chủ `/`; `/gio-hang` → ở lại giỏ hàng (01 #18). BA/PO (23/12, rà soát): áp dụng cả `/thanh-vien` (URL thật của trang tài khoản). Đối chiếu lỗi cố ý số 3 | ✅ |
| 6 | Thời hạn phiên (`session_expiry`) là bao lâu? Hết hạn thì tự chuyển `/dang-nhap` hay chỉ khi thao tác cần đăng nhập? (srs-review #97) | BA/PO (02/12): **30 ngày**. Xử lý khi hết hạn → #29 | ✅ |
| 7 | Sai liên tiếp nhiều lần có khóa tài khoản / hiện captcha / giới hạn số lần thử không? | BA/PO (02/12): **có – 5 lần** | ✅ |
| 8 | FC_14, FC_15 hiển thị ở đâu (dưới ô / trên form / hộp thoại)? Sau khi sai, ô Tên đăng nhập giữ giá trị, ô Mật khẩu bị xóa? | BA/PO (02/12): sai mật khẩu hoặc tài khoản → **alert trên form**, đếm số lần sai; đến lần **5** → **popup khóa tạm thời 15 phút** (srs-review #100). Chi tiết → #30 – #35 | ✅ |
| 9 | Thành viên đã đăng nhập mở `/dang-nhap`: ma trận ghi "Từ chối (đã đăng nhập)" – chặn thế nào? (srs-review #43) | BA/PO (02/12, qa-log 05 #59): role nào chuyển về trang của role đó → Thành viên về **trang chủ `/`** | ✅ |
| 10 | Quản trị viên đang đăng nhập phân hệ quản trị mở `/dang-nhap`: ma trận ghi "Từ chối" – chặn thế nào? (srs-review #95) | BA/PO (02/12, qa-log 05 #60): Quản trị viên về **`/quan-tri/tong-quan`**. BA/PO (23/12, rà soát): hiện **popup** rồi chuyển về **trang chủ `/`** (thay `/quan-tri/tong-quan`). Tài khoản quản trị nhập ở `/dang-nhap` → #23 | ✅ |
| 11 | Thành viên đang đăng nhập bị Quản trị viên xóa: phiên còn dùng được đến khi hết hạn hay bị đăng xuất ngay? Thao tác tiếp (Thanh toán, Tài khoản) thì sao? (srs-review #99) | BA/PO (02/12): **đăng xuất ngay**, hiện popup rồi chuyển ra `/dang-nhap`. Nội dung popup → #36 | ✅ |
| 12 | Lỗi cố ý số 8 (chấp nhận mật khẩu chưa mã hóa): dữ liệu test thế nào – có sẵn tài khoản lưu mật khẩu chưa mã hóa, hay QA được cập nhật CSDL để tạo? | BA/PO (02/12): **bỏ** – không test lỗi cố ý số 8 | ✅ |
| 13 | Phạm vi ảnh hưởng cần test sau khi đăng nhập: giỏ hàng (qa-log 01 #18, #19), khung tài khoản "Chào, <tên>!" (qa-log 02 #15), truy cập Thanh toán / Tài khoản, tài khoản bị Quản trị viên xóa (#11), đăng nhập bằng tài khoản vừa đăng ký (05)? Có chức năng nào khác? | BA/PO (02/12): **đúng** – test các chức năng đã liệt kê | ✅ |

## B. Tên đăng nhập (`ten_dn`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 14 | Phụ lục áp 11 – 30 ký tự và kiểm tra khi rời ô cho cả Đăng nhập; mục 4.1.7 chỉ kiểm tra khi bấm gửi, quy tắc "tên đăng nhập đã đăng ký". Có áp 11 – 30 + rời ô không? Dưới 11 / trên 30 báo FC_02 hay FC_15? (srs-review #37) | BA/PO (02/12): áp quy tắc Đăng ký – **11 – 30** ký tự (Phụ lục); ngoài khoảng → **cho nhập**, báo **FC_02** "Tên đăng nhập phải từ 11 đến 30 ký tự" (qa-log 05 #19) | ✅ |
| 15 | Khoảng trắng đầu / cuối (` thanhvienA001 `): tự cắt rồi đăng nhập, hay coi là sai (FC_15)? | BA/PO (02/12): **tự cắt** (qa-log 05 #17) | ✅ |
| 16 | Có phân biệt hoa / thường không (tài khoản `thanhvienA001`, nhập `ThanhVienA001`)? (Đăng ký: trùng có phân biệt – qa-log 05 #18) | BA/PO (02/12): **có phân biệt** (qa-log 05 #18) → `ThanhVienA001` không phải `thanhvienA001` → FC_15 | ✅ |
| 17 | Chỉ nhập khoảng trắng: báo FC_14 (trống) hay FC_15? | BA/PO (02/12): chỉ khoảng trắng = trống (qa-log 05 #17) → **FC_14** | ✅ |
| 18 | Độ dài tối đa ô nhập (app không giới hạn)? Nhập rất dài (VD 300 ký tự) thì báo gì? | BA/PO (02/12): **cho nhập**, > 30 ký tự → **FC_02** (#14; qa-log 05 #19) | ✅ |

## C. Mật khẩu (`mat_khau`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 19 | Có phân biệt hoa / thường không? | BA/PO (02/12): **có** phân biệt hoa / thường | ✅ |
| 20 | Khoảng trắng đầu / cuối: cắt rồi đối chiếu (như Đăng ký – qa-log 05 #22), hay giữ nguyên? | BA/PO (02/12): **cắt đầu / cuối** rồi đối chiếu (qa-log 05 #22) | ✅ |
| 21 | Chỉ nhập khoảng trắng: báo FC_14 hay FC_15? | BA/PO (02/12): chỉ khoảng trắng = trống (qa-log 05 #22) → **FC_14** | ✅ |
| 22 | Có nút hiện / ẩn mật khẩu không? (app không có) | BA/PO (02/12): **có** nút hiện / ẩn mật khẩu (app không có → ghi lỗi khi thực thi) | ✅ |

## Bổ sung (02/12) – Tách từ #10

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 23 | (#10) Nhập tài khoản quản trị (bảng `adm`) ở `/dang-nhap` (trang khách): báo FC_15, hay đăng nhập được? | BA/PO (02/12): báo **FC_15** | ✅ |

## Bổ sung (02/12) – Tách từ câu trả lời đợt 1

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 24 | (#3) Quên mật khẩu – luồng: người dùng nhập gì (Tên đăng nhập / Email)? Thành công thì hệ thống làm gì (gửi email đặt lại / cho đặt mật khẩu mới ngay / hiện thông báo gì)? (srs-review #98) | BA/PO (02/12): form gồm **Mật khẩu cũ**, **Mật khẩu mới**, **Nhập lại mật khẩu mới**. Xác định tài khoản, quy tắc mật khẩu mới, kết quả thành công → #37 – #39 (srs-review #102) | ✅ |
| 25 | (#3) Quên mật khẩu – lỗi: để trống, sai định dạng, tài khoản / email không tồn tại → thông báo gì, hiển thị ở đâu? | BA/PO (02/12): SRS chưa có → hiển thị **popup**, nội dung phù hợp (không cố định) | ✅ |
| 26 | (#4) Bấm "Đăng xuất" có hộp thoại xác nhận không? | BA/PO (02/12): **có** hộp thoại xác nhận | ✅ |
| 27 | (#4) Sau khi đăng xuất: chuyển đến trang nào? Cookie `token`, `session_expiry` bị xóa? Giỏ hàng của tài khoản còn hiển thị không? | BA/PO (02/12): chuyển sang **`/dang-nhap`**; cookie `token`, `session_expiry` **bị xóa**; giỏ hàng của tài khoản **không** còn hiển thị (giỏ hàng theo tài khoản) | ✅ |
| 28 | (#4) Link "Quản lý tài khoản" ở khung tài khoản mở trang nào (`/tai-khoan` hay `/thanh-vien`)? Trang `/thanh-vien` gồm những gì ngoài nút Đăng xuất? (srs-review #101) | BA/PO (02/12): "Quản lý tài khoản" → **`/thanh-vien`**: khối "Thông Tin Thành Viên" (Tên Tài Khoản, Mật Khẩu dạng ••••, Họ Và Tên, Địa Chỉ, Số Điện Thoại, Email, Giới Tính), nút "THAY ĐỔI THÔNG TIN" (thuộc 08); khung phải có "Đăng xuất" | ✅ |
| 29 | (#6) Hết 30 ngày: tự chuyển `/dang-nhap` khi mở bất kỳ trang, hay chỉ khi thao tác cần đăng nhập (Thanh toán, Tài khoản)? 30 ngày tính từ lần đăng nhập, hay được gia hạn khi người dùng hoạt động? | BA/PO (02/12): hết phiên → hiện **popup**, nội dung phù hợp (không cố định). Chuyển trang sau popup, gia hạn → #40 | ✅ |
| 30 | (#8) Alert sai mật khẩu / tài khoản: nội dung chính xác (FC_15 "Tên đăng nhập hoặc mật khẩu không đúng" kèm số lần, VD "… (1/5)")? | BA/PO (02/12): **có** – alert FC_15 kèm số lần sai (VD "(1/5)") | ✅ |
| 31 | (#8) Đếm số lần sai theo tài khoản (Tên đăng nhập) hay theo trình duyệt / thiết bị? Nhập Tên đăng nhập không tồn tại có được đếm không? | BA/PO (02/12): đếm theo **tài khoản**. Tên đăng nhập không tồn tại → #45 | ✅ |
| 32 | (#8) Sai 1 – 4 lần rồi đăng nhập đúng → bộ đếm có về 0 không? | BA/PO (02/12): **có** – đăng nhập đúng thì bộ đếm về 0 | ✅ |
| 33 | (#8) Popup khóa: nội dung? Trong 15 phút nhập đúng mật khẩu vẫn bị khóa? Khóa có áp dụng khi đăng nhập ở trình duyệt / thiết bị khác? (srs-review #100) | BA/PO (02/12): "không" – câu gộp 3 ý, chưa rõ ý nào → tách #41 (nhập đúng khi đang khóa), #42 (trình duyệt / thiết bị khác). Nội dung popup khóa: SRS chưa có → nội dung phù hợp (không cố định, theo #25) | ⤵ |
| 34 | (#8) FC_14 (để trống) hiển thị ở đâu (alert trên form / dưới ô)? Có tính vào số lần sai không? | BA/PO (02/12): "có" – câu gộp 2 ý → tách #43 (vị trí hiển thị), #44 (tính vào số lần sai) | ⤵ |
| 35 | (#8) Sau khi đăng nhập sai: ô Tên đăng nhập giữ giá trị, ô Mật khẩu bị xóa? | BA/PO (02/12): **xóa hết** – cả Tên đăng nhập và Mật khẩu | ✅ |
| 36 | (#11) Popup khi tài khoản bị xóa trong lúc đăng nhập: nội dung? Tự chuyển `/dang-nhap` hay sau khi bấm nút? | BA/PO (02/12): **tự chuyển `/dang-nhap` sau 5 giây**; nội dung popup phù hợp (không cố định) | ✅ |

## Bổ sung (02/12) – Tách từ câu trả lời đợt 2

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 37 | (#24) Quên mật khẩu dùng khi chưa đăng nhập: xác định tài khoản bằng ô nào (Tên đăng nhập / Email)? Người quên mật khẩu không nhớ Mật khẩu cũ – vẫn bắt buộc nhập Mật khẩu cũ? (srs-review #102) | BA/PO (02/12): xác định tài khoản bằng **Email** → form: Email, Mật khẩu cũ, Mật khẩu mới, Nhập lại mật khẩu mới (#24; srs-review #102) | ✅ |
| 38 | (#24) Mật khẩu mới: áp quy tắc Đăng ký (11 – 30 ký tự, cắt khoảng trắng đầu / cuối – qa-log 05 #21, #22)? Được trùng Mật khẩu cũ không? | BA/PO (02/12): **có** – Mật khẩu mới áp quy tắc Đăng ký (11 – 30 ký tự, FC_04, cắt khoảng trắng đầu / cuối); ~~được trùng Mật khẩu cũ~~. BA/PO (23/12, rà soát): theo đề xuất QA – **không được** trùng Mật khẩu cũ → popup lỗi (như qa-log 08 #24) | ✅ |
| 39 | (#24) Đổi mật khẩu thành công: hiển thị gì, chuyển đến trang nào? | BA/PO (02/12): hiện **popup** (nội dung phù hợp, không cố định) rồi chuyển **`/dang-nhap`** | ✅ |
| 40 | (#29) Sau popup hết phiên: chuyển `/dang-nhap` không? 30 ngày tính từ lần đăng nhập (không gia hạn) hay gia hạn khi người dùng hoạt động? | BA/PO (02/12): **có** – sau popup chuyển `/dang-nhap`, yêu cầu đăng nhập lại | ✅ |
| 41 | (#33) Đang bị khóa 15 phút, nhập đúng Tên đăng nhập + Mật khẩu → vẫn báo khóa, hay đăng nhập được? | BA/PO (02/12): **không** đăng nhập được – vẫn báo khóa | ✅ |
| 42 | (#33) Tài khoản bị khóa ở trình duyệt A → đăng nhập ở trình duyệt / thiết bị B trong 15 phút có bị khóa không (đếm theo tài khoản – #31)? | BA/PO (02/12): **có** – khóa áp dụng cả trình duyệt / thiết bị khác | ✅ |
| 43 | (#34) FC_14 "Vui lòng nhập đầy đủ thông tin" hiển thị ở đâu: alert trên form (như FC_15) hay dưới ô? | BA/PO (02/12): **dưới ô** (field) để trống | ✅ |
| 44 | (#34) Để trống (FC_14) có tính vào số lần sai không? | BA/PO (02/12): **có** tính vào số lần sai | ✅ |
| 45 | (#31) Nhập Tên đăng nhập không tồn tại: alert có đếm số lần (x/5) không, có khóa sau 5 lần không? | BA/PO (02/12): **có** – vẫn đếm (x/5) và khóa sau 5 lần | ✅ |

## Bổ sung (23/12) – Rà soát mâu thuẫn toàn dự án

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 46 | (#31, #44) Để trống **Tên đăng nhập** thì tính lần sai cho tài khoản nào? | BA/PO (23/12, rà soát): theo đề xuất QA – **không tính**; chỉ tính khi để trống Mật khẩu | ✅ |
| 47 | (#14) Tên đăng nhập sai độ dài (FC_02) có tính vào 5 lần sai không? | BA/PO (23/12, rà soát): theo đề xuất QA – **không tính** | ✅ |
| 48 | (#29, #40) Phiên 30 ngày có được gia hạn khi người dùng đang sử dụng không? | BA/PO (23/12, rà soát): theo đề xuất QA – **không**, tính từ lần đăng nhập | ✅ |
| 49 | (#29) Popup hết phiên hiện ở mọi trang hay chỉ trang cần đăng nhập? | BA/PO (23/12, rà soát): theo đề xuất QA – **chỉ trang cần đăng nhập** (chi tiết #51); trang khác hiển thị như khách vãng lai | ✅ |
| 50 | (#24) Quên mật khẩu: nhập sai Mật khẩu cũ có giới hạn số lần không? | BA/PO (23/12, rà soát): theo đề xuất QA – **không** (như qa-log 08 #61) | ✅ |
| 51 | (#29, #49) Hết phiên và khách chưa đăng nhập đều không còn cookie. Khi nào hiện popup hết phiên, khi nào chuyển thẳng `/dang-nhap`? | BA/PO (23/12, rà soát): theo đề xuất QA – đang mở trang mà **thao tác** (đặt hàng, cập nhật) → **popup** → `/dang-nhap`; **tải lại / mở trang mới** cần đăng nhập → **chuyển thẳng** `/dang-nhap`, không popup | ✅ |
| 52 | (#9, #10) Người **đã đăng nhập** mở `/quen-mat-khau` thì xử lý thế nào? | BA/PO (23/12, rà soát): theo đề xuất QA – như `/dang-nhap`: Thành viên → `/`; Quản trị viên → popup → `/` | ✅ |
| 53 | (#8, #41) Tài khoản **đang bị khóa** 15 phút mà đổi mật khẩu thành công ở Quên mật khẩu thì có mở khóa ngay không? | BA/PO (23/12, rà soát): theo đề xuất QA – **không**, vẫn khóa đủ 15 phút | ✅ |
