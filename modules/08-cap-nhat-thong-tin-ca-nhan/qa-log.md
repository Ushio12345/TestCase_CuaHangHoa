# Q&A – Cập nhật thông tin cá nhân (`/thanh-vien`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm · ⤵ Đã tách

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> Nguồn: SRS v3 – Cập nhật thông tin cá nhân (`/tai-khoan`, mục Thành viên), Ma trận phân quyền, bảng `khach_hang`, Phụ lục (Danh sách thông báo, Bảng quy tắc kiểm tra từng trường, lỗi cố ý số 5, số 8). App thực tế (`/thanh-vien`, `/thanh-vien?edit=true`) xem 03/12 chỉ để phát hiện sai lệch.
>
> 03/12: BA/PO trả lời 2 đợt → ghi "BA/PO (03/12): …". "Nội dung không cố định" = SRS chưa có mã, BA/PO yêu cầu hiển thị thông báo phù hợp; TC chỉ kiểm tra có thông báo đúng chỗ và không lưu.

## A. Chung

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách, ngày có build test, ngày go-live? | Theo qa-log 05 #1: không theo dõi Dev, ngày build test, go-live | ✅ |
| 2 | URL: test trên `/thanh-vien` + `/thanh-vien?edit=true` (app) hay `/tai-khoan` (SRS)? Thành viên mở `/tai-khoan` → vào đâu? (srs-review #119) | BA/PO (03/12): vào bằng **biểu tượng 👤 trên header** → `/thanh-vien`; test trên `/thanh-vien`, `/thanh-vien?edit=true` | ✅ |
| 3 | Gõ thẳng URL `/thanh-vien?edit=true` (không bấm "THAY ĐỔI THÔNG TIN") có vào được form sửa? | BA/PO (03/12): **có** | ✅ |
| 4 | Form sửa điền sẵn dữ liệu hiện tại của tài khoản ở tất cả ô? | BA/PO (03/12): điền **đầy đủ** thông tin hiện có | ✅ |
| 5 | Tên đăng nhập: chỉ xem, không sửa được? Hiển thị đúng như lưu hay in hoa (`/thanh-vien` "HACHIKO_NGUYEN", header "Hachiko_Nguyen")? | BA/PO (03/12): **không cho sửa**; hiển thị **thống nhất hoa / thường như lưu**, không tự in hoa → app in hoa ở `/thanh-vien` ghi lỗi khi thực thi | ✅ |
| 6 | Giới tính có thuộc phạm vi sửa (SRS bước 2 không có, app có)? (srs-review #120) | BA/PO (03/12): **cho sửa** | ✅ |
| 7 | Cập nhật thành công: dạng, nội dung thông báo; sau đó về `/thanh-vien` hay ở lại form? (srs-review #44, #119) | BA/PO (03/12): khung "Thông Tin Thành Viên" hiện ✓ "CẬP NHẬT THÀNH CÔNG!" – "Đang quay lại trang cá nhân..."; **sau 3 giây** chuyển `/thanh-vien` với thông tin mới | ✅ |
| 8 | Không thay đổi gì mà bấm "Cập nhật thông tin" → vẫn báo thành công hay nút bị khóa? | BA/PO (03/12): **vẫn cho cập nhật** (thành công như #7) | ✅ |
| 9 | Nút "Hủy bỏ": bỏ thay đổi, về `/thanh-vien`? Có hộp thoại xác nhận? | BA/PO (03/12): **quay về `/thanh-vien`**, không lưu (không có hộp thoại xác nhận) | ✅ |
| 10 | Nhiều trường sai: lỗi dưới tất cả ô, cuộn đến ô lỗi đầu tiên? | BA/PO (03/12): **hiện lỗi dưới các ô tương ứng**, **cuộn đến ô lỗi đầu tiên** | ✅ |
| 11 | Lưu thất bại: các ô giữ giá trị vừa nhập, khôi phục dữ liệu cũ, hay xóa? | BA/PO (03/12): **lấy dữ liệu cũ** (chi tiết #58) | ✅ |
| 12 | Kiểm tra định dạng khi rời ô và / hoặc khi bấm "Cập nhật thông tin"? | BA/PO (03/12): **cả 2** | ✅ |
| 13 | Hết phiên khi đang sửa rồi bấm "Cập nhật thông tin" → popup → `/dang-nhap`; dữ liệu? Đăng nhập lại về đâu? (srs-review #124) | BA/PO (03/12): popup hết phiên (qa-log 06 #29) → `/dang-nhap`; **không lưu** (giữ dữ liệu cũ); đăng nhập xong **quay lại form sửa** `/thanh-vien?edit=true` (#66; sửa 23/12, rà soát: theo qa-log 06 #5; trước đó về `/`) (srs-review #125) | ✅ |
| 14 | Quản trị viên mở `/thanh-vien` / `/tai-khoan` → chặn thế nào (theo qa-log 05 #60)? (srs-review #43) | BA/PO (03/12): chuyển về trang quản trị `/quan-tri/tong-quan`. BA/PO (23/12, rà soát): hiện **popup** rồi chuyển về **trang chủ `/`** (thay `/quan-tri/tong-quan`) | ✅ |
| 15 | Khách vãng lai bị chuyển từ `/thanh-vien?edit=true` → đăng nhập xong quay lại đâu? | BA/PO (03/12): khách vãng lai **không truy cập được** `/thanh-vien`; bấm 👤 / mở URL → `/dang-nhap`. Đích sau đăng nhập → #54 | ✅ |
| 16 | Thành viên bị Quản trị viên xóa khi đang ở form sửa, bấm "Cập nhật thông tin" → như qa-log 06 #11 / #36? | BA/PO (03/12): **popup, sau 5 giây chuyển `/dang-nhap`, không lưu** | ✅ |
| 17 | Phạm vi ảnh hưởng – QA đề xuất: Đăng nhập (06), Quên mật khẩu (06), Đăng ký (05 – trùng email / SĐT), Thanh toán (07 – địa chỉ điền sẵn, họ tên / SĐT người nhận), Quản lý thành viên (14), header "Chào, …". Đúng / thiếu? | BA/PO (03/12): **đúng** | ✅ |

## B. Mật khẩu mới (`mat_khau`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 18 | Bắt buộc hay tùy chọn? Để trống (hoặc giữ `••••` điền sẵn) → giữ mật khẩu cũ? (srs-review #122) | BA/PO (03/12): **bắt buộc**; xóa trống → coi như rỗng (báo lỗi). Giữ nguyên `••••` → #55 | ✅ |
| 19 | Có cần nhập Mật khẩu cũ để xác nhận? | BA/PO (03/12): **có** (cách thức – #20) | ✅ |
| 20 | Có ô Nhập lại mật khẩu mới? | BA/PO (03/12): trả lời mô tả xác nhận Mật khẩu cũ: bấm "Cập nhật thông tin" → **popup** ô "Mật khẩu cũ" + nút xác nhận; đúng → cập nhật, sai → báo lỗi phù hợp (nội dung không cố định); chỉ kích hoạt khi bấm cập nhật. Ý "Nhập lại mật khẩu mới" → tách #56 | ⤵ #56 |
| 21 | Độ dài 11 – 30? Sai độ dài FC_41 hay FC_04? (srs-review #25) | BA/PO (03/12): **FC_41** "Mật khẩu mới phải tối thiểu 11 ký tự" | ✅ |
| 22 | Trên 30 ký tự: cho nhập rồi báo lỗi hay chặn gõ? | BA/PO (03/12): **chặn** (tối đa 30) | ✅ |
| 23 | Khoảng trắng: cắt đầu / cuối, toàn khoảng trắng → lỗi? | BA/PO (03/12): **cắt** đầu / cuối; toàn khoảng trắng = rỗng → FC_41 | ✅ |
| 24 | Được trùng mật khẩu hiện tại? | BA/PO (03/12): **không** → báo lỗi (nội dung không cố định), không lưu | ✅ |
| 25 | Đổi mật khẩu thành công: giữ phiên hay đăng xuất? | BA/PO (03/12): **đăng xuất, đăng nhập lại** (chi tiết #57) | ✅ |
| 26 | Trang xem hiển thị Mật khẩu 4 chấm cố định? Ô Mật khẩu mới có nút hiện / ẩn? | BA/PO (03/12): chấm **tượng trưng** (không theo độ dài thật); **có** nút ẩn / hiện | ✅ |

## C. Họ (`ho_kh`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 27 | Để trống: FC_05 hay mã Phụ lục? | BA/PO (03/12): **FC_05** "Họ và tên không được để trống" | ✅ |
| 28 | Chứa chữ số: FC_06 hay FC_38? | BA/PO (03/12): **FC_38** "Họ không được chứa chữ số" | ✅ |
| 29 | Ký tự đặc biệt → FC_06? | BA/PO (03/12): **FC_06** "Họ và tên không được chứa chữ số" | ✅ |
| 30 | Chỉ khoảng trắng → FC_05; cắt đầu / cuối? | BA/PO (03/12): **đúng** | ✅ |
| 31 | Trên 50 ký tự: cho nhập, báo lỗi? | BA/PO (03/12): **chặn gõ và cắt** ở 50 ký tự (dán dài bị cắt) | ✅ |

## D. Tên (`ten_kh`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 32 | Để trống: FC_05? | BA/PO (03/12): **đúng** | ✅ |
| 33 | Chứa chữ số: FC_06 hay FC_39? | BA/PO (03/12): **FC_39** "Tên không được chứa chữ số" | ✅ |
| 34 | Ký tự đặc biệt → FC_06? | BA/PO (03/12): **đúng** | ✅ |
| 35 | Chỉ khoảng trắng → FC_05; cắt đầu / cuối? | BA/PO (03/12): **FC_05**; **cắt** đầu / cuối | ✅ |
| 36 | Trên 50 ký tự: cho nhập, báo lỗi? | BA/PO (03/12): **chặn gõ / cắt** ở 50 ký tự | ✅ |

## E. Số điện thoại (`sdt`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 37 | Áp quy tắc Đăng ký (9 – 12 số, bắt đầu 0)? (srs-review #121) | BA/PO (03/12): **có** | ✅ |
| 38 | Để trống → FC_07? | BA/PO (03/12): **đúng** – FC_07 "Số điện thoại không hợp lệ" | ✅ |
| 39 | Sai định dạng (chữ, không bắt đầu 0, < 9 số, `+84`, dấu cách / chấm / gạch) → FC_07? | BA/PO (03/12): **đúng** | ✅ |
| 40 | Trùng SĐT tài khoản khác → báo trùng dưới ô? Giữ SĐT của mình → không báo? (srs-review #123) | BA/PO (03/12): **đúng** – trùng → lỗi dưới ô (nội dung không cố định, như qa-log 05 #63); SĐT của chính mình không báo | ✅ |
| 41 | Trên 12 số: chặn gõ? | BA/PO (03/12): **đúng** | ✅ |

## F. Email (`email`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 42 | Để trống: FC_09 hay FC_40? | BA/PO (03/12): **FC_09** "Email không hợp lệ" | ✅ |
| 43 | Sai định dạng: FC_09 hay FC_40; quy tắc như qa-log 05 #41? | BA/PO (03/12): **FC_40** "Email không đúng định dạng"; quy tắc **như 05 #41** (có `@`, tên miền có dấu chấm; có dấu, nhiều `@`, khoảng trắng giữa, `..` → sai) | ✅ |
| 44 | Độ dài 5 – 50, ngoài khoảng cho nhập rồi báo lỗi? | BA/PO (03/12): **chặn** gõ quá 50. Dưới 5 → #59 | ✅ |
| 45 | Trùng email tài khoản khác → FC_10? Giữ email của mình → không báo? (srs-review #40, #123) | BA/PO (03/12): **đúng** – FC_10 "Địa chỉ Email này đã được đăng ký"; email của chính mình không báo | ✅ |
| 46 | Kiểm tra trùng phân biệt hoa / thường? | BA/PO (03/12): **có** → `A@Example.com` không trùng `a@example.com` | ✅ |
| 47 | Khoảng trắng đầu / cuối: tự cắt? | BA/PO (03/12): **có** | ✅ |

## G. Địa chỉ (`dia_chi`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 48 | Bắt buộc, 1 – 200? Để trống → FC_11? (srs-review #121) | BA/PO (03/12): **FC_11** "Địa chỉ không được để trống" (bắt buộc, 1 – 200) | ✅ |
| 49 | Trên 200 ký tự: cho nhập, báo FC_12? | BA/PO (03/12): **đúng** – FC_12 "Địa chỉ không quá 200 ký tự" | ✅ |
| 50 | Chỉ khoảng trắng → FC_11; cắt đầu / cuối? | BA/PO (03/12): **đúng**, có **cắt** | ✅ |
| 51 | Có cho xuống dòng? | BA/PO (03/12): **không** | ✅ |

## H. Giới tính (`gioi_tinh`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 52 | Danh sách chọn (app) hay nút chọn (qa-log 05 #50)? | BA/PO (03/12): **danh sách chọn** 2 giá trị Nam, Nữ | ✅ |
| 53 | Chỉ Nam (1) / Nữ (0)? | BA/PO (03/12): **đúng** | ✅ |

## Bổ sung (03/12) – Tách từ câu trả lời đợt 1

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 54 | (#13, #15) Bị chuyển `/dang-nhap` từ `/thanh-vien` (hết phiên / khách vãng lai): đăng nhập xong về `/` hay quay lại `/thanh-vien` (qa-log 06 #5)? | BA/PO (03/12): chuyển sang đăng nhập; đăng nhập xong về `/`. BA/PO (23/12, rà soát): theo đề xuất QA – **quay lại trang đó** như qa-log 06 #5 (srs-review #125; đối chiếu lỗi cố ý số 3) | ✅ |
| 55 | (#18) Không sửa ô Mật khẩu mới (giữ `••••`) → giữ mật khẩu cũ hay báo lỗi? Xóa trống → FC_41? | BA/PO (03/12): **không nhập → giữ mật khẩu cũ**; xóa trống → **FC_41** | ✅ |
| 56 | (#20) Có ô "Nhập lại mật khẩu mới"? | BA/PO (03/12): **không có** | ✅ |
| 57 | (#18, #25) Mỗi lần cập nhật đều phải đổi mật khẩu? Đổi mật khẩu → sau màn hình thành công chuyển `/dang-nhap`? | BA/PO (03/12): **đúng** – có đổi mật khẩu → "CẬP NHẬT THÀNH CÔNG!" → đăng xuất → `/dang-nhap`; **sửa 1 trường bất kỳ cũng được** (không bắt buộc đổi mật khẩu) → test từng trường và kết hợp các trường | ✅ |
| 58 | (#11) Lưu thất bại: các ô về dữ liệu cũ, lỗi dưới ô còn hiện? | BA/PO (03/12): **hiện thông tin cũ, xóa lỗi**. Phạm vi → #63 | ✅ |
| 59 | (#44) Email dưới 5 ký tự → FC_40? | BA/PO (03/12): **đúng** | ✅ |
| 60 | (#20) Popup "Mật khẩu cũ" có Hủy / đóng? Đóng → không lưu, ở lại form? | BA/PO (03/12): **có**; ở lại form với dữ liệu đang nhập, không lưu | ✅ |
| 61 | (#20) Sai Mật khẩu cũ nhiều lần có giới hạn / khóa? | BA/PO (03/12): **không** | ✅ |

## Bổ sung (03/12) – Tách từ câu trả lời đợt 2

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 62 | (#19, #20, #55) Popup "Mật khẩu cũ" hiện mọi lần bấm "Cập nhật thông tin" (kể cả chỉ sửa Họ) hay chỉ khi có đổi Mật khẩu mới? | BA/PO (03/12): **chỉ khi đổi Mật khẩu mới**; sửa trường khác → lưu ngay, không hiện popup | ✅ |
| 63 | (#10, #58) Bấm "Cập nhật thông tin" khi có ô sai: lỗi dưới ô (#10) rồi các ô về dữ liệu cũ, xóa lỗi (#58)? Hay #58 chỉ áp dụng khi máy chủ từ chối (sai Mật khẩu cũ, lỗi máy chủ)? | BA/PO (03/12): **ý 1** – hiện lỗi dưới ô sai, cuộn đến ô lỗi đầu tiên; sau đó các ô hiện lại dữ liệu cũ, thông báo lỗi bị xóa | ✅ |

## Bổ sung (23/12) – Rà soát mâu thuẫn toàn dự án

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 64 | (#58, #63) Lỗi hiện dưới ô rồi các ô về dữ liệu cũ: **sau bao lâu**? | BA/PO (23/12, rà soát): theo đề xuất QA – sau **3 giây** | ✅ |
| 65 | Ô Địa chỉ ở Cập nhật thông tin có loại ký tự đặc biệt như ô Địa chỉ nhận hoa ở Thanh toán (qa-log 07 #9) không? | BA/PO (23/12, rà soát): theo đề xuất QA – **có**: chữ có dấu, số, `, . / - #` hợp lệ; `@ $ % ^ * < >`, emoji, HTML bị loại bỏ, không báo lỗi | ✅ |
| 66 | (#13, #54) Bị chuyển đăng nhập từ **form sửa** `/thanh-vien?edit=true`: đăng nhập xong về form sửa hay trang xem? | BA/PO (23/12, rà soát): theo đề xuất QA – về lại **form sửa** `/thanh-vien?edit=true`, hiển thị dữ liệu cũ | ✅ |
