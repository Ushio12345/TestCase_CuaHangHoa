# Q&A – Đăng ký tài khoản (`/dang-ky`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> Nguồn: SRS v3 4.1.6 Đăng ký tài khoản thành viên, Phụ lục (Danh sách thông báo, Bảng quy tắc kiểm tra từng trường, lỗi cố ý số 4). App thực tế xem 02/12 chỉ để phát hiện sai lệch.
>
> 02/12: BA/PO trả lời 2 đợt → ghi "BA/PO (02/12): …". "Nội dung không cố định" = SRS chưa có mã, BA/PO yêu cầu hiển thị thông báo phù hợp dưới ô; TC chỉ kiểm tra có lỗi dưới ô đúng trường và không lưu.

## A. Chung

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách chức năng Đăng ký là ai? Ngày có build test và ngày go-live? | BA/PO (02/12): không theo dõi Dev, ngày build test, go-live | ✅ |
| 2 | SRS bước 1: khách chọn "Đăng ký" ở thanh đầu trang; app không có link này (chỉ biểu tượng 👤 → `/dang-nhap`), chỉ vào được từ "Đăng ký ngay" ở `/dang-nhap`. Đường vào nào là đúng? (srs-review #89) | BA/PO (02/12): vào bằng URL `https://training-web-flower-sale.vercel.app/dang-ky`; không test link "Đăng ký" ở thanh đầu trang | ✅ |
| 3 | Hộp thoại đăng ký thành công: tiêu đề, nội dung, nút? Tự chuyển `/dang-nhap` sau bao lâu hay sau khi bấm nút? (srs-review #44) | BA/PO (02/12): tự chuyển `/dang-nhap` sau **5 giây**. Nội dung hộp thoại → #53 | ✅ |
| 4 | Nhiều trường sai cùng lúc: hiện lỗi dưới tất cả ô hay chỉ ô đầu tiên? Có cuộn đến ô lỗi đầu tiên? Lỗi dưới ô hay trong hộp thoại? (srs-review #92) | BA/PO (02/12): hiện lỗi **dưới ô nhập** của **tất cả** các trường sai. Cuộn đến ô lỗi → #54 | ✅ |
| 5 | Vừa có trường sai định dạng, vừa sai captcha, vừa trùng Tên đăng nhập / Email: báo lỗi nào trước, có báo cùng lúc không? (srs-review #92) | BA/PO (02/12): báo **cùng lúc**, mỗi lỗi dưới ô của trường đó | ✅ |
| 6 | Trùng Tên đăng nhập (FC_03) / Email (FC_10): báo ngay khi rời ô hay chỉ khi bấm "Đăng ký"? | BA/PO (02/12) – đợt 1: chỉ khi bấm "Đăng ký". **Đổi (02/12, srs-review #93): theo SRS** – kiểm tra **khi rời ô và khi bấm "Đăng ký"** | ✅ |
| 7 | Gửi thất bại: các ô có giữ giá trị đã nhập không? Riêng Mật khẩu và Captcha có bị xóa không? | BA/PO (02/12): **xóa hết** (chi tiết #55) | ✅ |
| 8 | Nút "Làm trắng form": xóa những ô nào, Giới tính về Nam, xóa lỗi đang hiện, có hỏi xác nhận? (srs-review #90) | BA/PO (02/12): các ô nhập về trống, Giới tính về mặc định (Nam). Xóa lỗi → #56; xác nhận → #57 | ✅ |
| 9 | Nút làm mới captcha: mã đổi hay vẫn `KS72W`? (srs-review #90) | BA/PO (02/12): **mã đổi** (mã hợp lệ → #58) | ✅ |
| 10 | Thành viên đã đăng nhập mở `/dang-ky`: chặn bằng cách nào? (srs-review #43) | BA/PO (02/12): chuyển hướng (đích → #59) | ✅ |
| 11 | Quản trị viên mở `/dang-ky`: ma trận "Từ chối" vs qa-log 02 #30 "coi như chưa đăng nhập" – Quản trị viên có đăng ký được không? Chặn thế nào? | BA/PO (02/12): Quản trị viên không đăng ký; tài khoản tạo từ `/dang-ky` chỉ có role khách (`customer`). Cách chặn → #60 | ✅ |
| 12 | Lỗi cố ý số 4: app hiển thị nhãn Tên đăng nhập có "(*)". Expected khi để trống Tên đăng nhập và bấm "Đăng ký"? | BA/PO (02/12): hiện lỗi dưới ô "không được để trống" = **FC_01** (#14), không đăng ký. App hiện lỗi máy chủ không rõ ràng → Fail (lỗi cố ý số 4) | ✅ |
| 13 | Phạm vi ảnh hưởng: Đăng nhập (06) bằng tài khoản mới, Quản lý thành viên (14), "Số khách hàng" ở Thống kê (10) và khối "Thống kê" trang khách, Cập nhật thông tin cá nhân (08), Thanh toán (07) điền sẵn địa chỉ? Có chức năng nào khác? | BA/PO (02/12): không có chức năng nào khác → test 5 chức năng đã liệt kê | ✅ |

## B. Tên đăng nhập (`ten_dn`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 14 | Để trống: FC_01 (4.1.6) hay FC_02 (Phụ lục)? (srs-review #2) | BA/PO (02/12): **FC_01** "Tên đăng nhập không được để trống" | ✅ |
| 15 | Chứa khoảng trắng hoặc ký tự không phải chữ, số (`@`, `_`, `.`, `-`…): mã và nội dung thông báo? (srs-review #91) | BA/PO (02/12): không hợp lệ; SRS chưa có mã → thông báo phù hợp dưới ô (nội dung không cố định) | ✅ |
| 16 | Chữ có dấu tiếng Việt (VD `nguyễnvăn123`) có hợp lệ? | BA/PO (02/12): **có** | ✅ |
| 17 | Khoảng trắng đầu / cuối: tự trim hay báo lỗi? | BA/PO (02/12): **tự cắt**; độ dài, định dạng kiểm tra sau khi cắt | ✅ |
| 18 | Kiểm tra trùng có phân biệt hoa / thường (`ThanhVien001` vs `thanhvien001`)? | BA/PO (02/12): **có phân biệt** → đã có `ThanhVien001` vẫn đăng ký được `thanhvien001` | ✅ |
| 19 | Trên 30 ký tự: chặn gõ hay cho nhập rồi báo FC_02? | BA/PO (02/12): **cho nhập**, báo **FC_02** "Tên đăng nhập phải từ 11 đến 30 ký tự" (app chặn ở 30 → ghi lỗi khi thực thi) | ✅ |

## C. Mật khẩu (`mat_khau`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 20 | Để trống: FC_04 hay thông báo trống riêng? (srs-review #3) | BA/PO (02/12): **FC_04** "Mật khẩu phải từ 11 đến 30 ký tự" | ✅ |
| 21 | Sai độ dài: FC_04 (4.1.6) hay FC_41 (Phụ lục)? (srs-review #25) | BA/PO (02/12): **FC_04** | ✅ |
| 22 | Khoảng trắng (đầu / cuối / giữa, toàn khoảng trắng) có hợp lệ, có trim? | BA/PO (02/12): khoảng trắng là ký tự hợp lệ; **cắt đầu / cuối**, độ dài tính sau khi cắt (toàn khoảng trắng → rỗng → FC_04) | ✅ |
| 23 | Trên 30 ký tự: chặn gõ hay báo lỗi? | BA/PO (02/12): **cho nhập**, báo **FC_04** (app chặn ở 30 → ghi lỗi khi thực thi) | ✅ |

## D. Họ (`ho_kh`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 24 | Để trống: FC_05 (4.1.6) hay mã Phụ lục? (srs-review #1, #26) | BA/PO (02/12): **FC_05** "Họ và tên không được để trống" | ✅ |
| 25 | Chứa chữ số: FC_06 (4.1.6) hay FC_38 (Phụ lục)? (srs-review #26) | BA/PO (02/12): **FC_06** "Họ và tên không được chứa chữ số" | ✅ |
| 26 | Ký tự đặc biệt (`@`, `#`, `!`, `<script>`, emoji) có hợp lệ? | BA/PO (02/12): **không** hợp lệ (thông báo → #61) | ✅ |
| 27 | Chỉ nhập khoảng trắng: hợp lệ hay báo trống? Trim đầu / cuối? | BA/PO (02/12): chỉ khoảng trắng → lỗi trống **FC_05**. Trim đầu / cuối → #62 | ✅ |
| 28 | Trên 50 ký tự: chặn gõ hay báo lỗi (mã nào)? (srs-review #91) | BA/PO (02/12): **cho nhập**, báo lỗi dưới ô; SRS chưa có mã → nội dung không cố định (app chặn ở 50 → ghi lỗi khi thực thi) | ✅ |

## E. Tên (`ten_kh`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 29 | Để trống: FC_05 hay mã Phụ lục? | BA/PO (02/12): **FC_05** | ✅ |
| 30 | Chứa chữ số: FC_06 hay FC_39 (Phụ lục)? (srs-review #26) | BA/PO (02/12): **FC_06** | ✅ |
| 31 | Ký tự đặc biệt có hợp lệ? | BA/PO (02/12): **không** chứa ký tự đặc biệt → báo **FC_06** | ✅ |
| 32 | Chỉ nhập khoảng trắng: hợp lệ hay báo trống? Trim đầu / cuối? | BA/PO (02/12): chỉ khoảng trắng → lỗi trống **FC_05**; **tự cắt** đầu / cuối | ✅ |
| 33 | Trên 50 ký tự: chặn gõ hay báo lỗi (mã nào)? | BA/PO (02/12): **cho nhập**, báo lỗi dưới ô; SRS chưa có mã → nội dung không cố định (app chặn ở 50 → ghi lỗi khi thực thi) | ✅ |

## F. Số điện thoại (`sdt`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 34 | Để trống: FC_07 hay FC_08? (srs-review #1, #27) | BA/PO (02/12) hỏi lại FC_07 / FC_08 là gì. Gửi lại: FC_07 "Số điện thoại không hợp lệ" · FC_08 "Số điện thoại không hợp lệ (phải từ 9-12 số và bắt đầu bằng 0)" – để trống dùng mã nào? **BA/PO (02/12): FC_07** | ✅ |
| 35 | Sai định dạng: khi nào FC_07, khi nào FC_08? (srs-review #27) | BA/PO (02/12): sai định dạng (chứa chữ, không bắt đầu bằng 0, dưới 9 số) → **FC_07** | ✅ |
| 36 | `+84…`, dấu cách, dấu chấm, gạch ngang có hợp lệ? | BA/PO (02/12): **không** → FC_07 (#35) | ✅ |
| 37 | Có cho phép trùng số điện thoại? (CSDL không UNIQUE) | BA/PO (02/12): **không cho trùng** (thông báo → #63; srs-review #94) | ✅ |
| 38 | Trên 12 số: chặn gõ / dán hay báo lỗi? | BA/PO (02/12): **chặn gõ** (tối đa 12 ký tự) | ✅ |

## G. Email (`email`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 39 | Để trống: FC_09 (4.1.6) hay FC_40 (Phụ lục)? (srs-review #5) | BA/PO (02/12): **FC_09** "Email không hợp lệ" | ✅ |
| 40 | Sai định dạng: FC_09 hay FC_40? | BA/PO (02/12): **FC_09** | ✅ |
| 41 | "Đúng định dạng email" cụ thể: `a@b`, ký tự có dấu, nhiều `@`, khoảng trắng giữa, `..` liên tiếp – trường hợp nào hợp lệ? | BA/PO (02/12): dạng `…@gmail.com` (có `@` và tên miền có dấu chấm) → `a@b` → FC_09; cắt khoảng trắng đầu / cuối. BA/PO (02/12) – đợt 2: nhận **mọi tên miền**; có dấu, nhiều `@`, khoảng trắng giữa, `..` liên tiếp → **không hợp lệ** → FC_09 | ✅ |
| 42 | Độ dài tối thiểu 5 (Phụ lục) có áp dụng? Dưới 5 / trên 50 báo mã nào, hay chặn gõ? (srs-review #33, #91) | BA/PO (02/12): áp dụng **5 – 50**; ngoài khoảng → **cho nhập**, báo lỗi dưới ô, nội dung không cố định (app chặn ở 50 → ghi lỗi khi thực thi) | ✅ |
| 43 | Kiểm tra trùng có phân biệt hoa / thường? | BA/PO (02/12): **có phân biệt** → đã có `a@example.com` vẫn đăng ký được `A@Example.com` | ✅ |
| 44 | Khoảng trắng đầu / cuối: trim hay báo sai định dạng? | BA/PO (02/12): **tự cắt** | ✅ |

## H. Địa chỉ (`dia_chi`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 45 | Để trống: FC_11 (4.1.6) hay FC_12 (Phụ lục)? (srs-review #1) | BA/PO (02/12): **FC_11** "Địa chỉ không được để trống" | ✅ |
| 46 | Trên 200 ký tự: chặn gõ hay báo FC_12? | BA/PO (02/12): **cho nhập**, báo **FC_12** "Địa chỉ không quá 200 ký tự" (app chặn ở 200 → ghi lỗi khi thực thi) | ✅ |
| 47 | Chỉ nhập khoảng trắng: hợp lệ hay báo trống? Trim đầu / cuối? | BA/PO (02/12): chỉ khoảng trắng → **FC_11**; **tự cắt** đầu / cuối | ✅ |
| 48 | Ô nhiều dòng: có cho xuống dòng? | BA/PO (02/12): **không** cho xuống dòng | ✅ |

## I. Giới tính (`gioi_tinh`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 49 | App có "Khác" (2); SRS chỉ Nam (1) / Nữ (0). Có giữ "Khác"? (srs-review #87) | BA/PO (02/12): **chỉ Nam (1) / Nữ (0)** → app có "Khác" ghi lỗi khi thực thi | ✅ |
| 50 | Dạng điều khiển: nút chọn (SRS) hay danh sách chọn (app)? (srs-review #87) | BA/PO (02/12): **theo SRS** – nút chọn | ✅ |

## J. Captcha (`captcha`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 51 | Có phân biệt hoa / thường (`ks72w`)? | BA/PO (02/12): **có phân biệt** → `ks72w` báo **FC_13** | ✅ |
| 52 | Khoảng trắng đầu / cuối (` KS72W `): trim hay FC_13? | BA/PO (02/12): **không cắt** → báo **FC_13** | ✅ |

## Bổ sung (02/12) – Tách từ câu trả lời đợt 1

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 53 | (#3) Hộp thoại đăng ký thành công: tiêu đề, nội dung, nút? Bấm nút có chuyển `/dang-nhap` ngay (trước 5 giây) không? | BA/PO (02/12): hộp thoại "Đăng ký thành công"; bấm nút → chuyển `/dang-nhap` **ngay**; không bấm → tự chuyển sau 5 giây (#3) | ✅ |
| 54 | (#4) Bấm "Đăng ký" có lỗi: trang có cuộn đến ô lỗi đầu tiên không? | BA/PO (02/12): **có** | ✅ |
| 55 | (#7) Gửi thất bại "xóa hết": xóa cả các ô nhập đúng? Giới tính về Nam? Thông báo lỗi vẫn hiện dưới các ô sai? | BA/PO (02/12): xóa hết = xóa giá trị **tất cả** các ô (kể cả ô đúng), Giới tính về mặc định Nam; thông báo lỗi hiện dưới các ô sai (#4, #5) | ✅ |
| 56 | (#8) "Làm trắng form" có xóa các thông báo lỗi đang hiện không? | BA/PO (02/12): **có** | ✅ |
| 57 | (#8) "Làm trắng form" có hộp thoại xác nhận trước khi xóa không? | BA/PO (02/12): **không** | ✅ |
| 58 | (#9) Sau khi làm mới, mã hợp lệ là mã đang hiển thị (nhập `KS72W` → FC_13)? Mã ban đầu luôn là `KS72W`? | BA/PO (02/12): sau khi làm mới, chỉ **mã mới** hợp lệ → nhập `KS72W` (mã cũ) báo FC_13. Mã khi mở trang: `KS72W` (SRS 4.1.6) | ✅ |
| 59 | (#10) Thành viên mở `/dang-ky` bị chuyển hướng về trang nào? Có thông báo không? | BA/PO (02/12): role nào chuyển về trang của role đó → Thành viên về **trang chủ `/`** | ✅ |
| 60 | (#11) Quản trị viên đang đăng nhập phân hệ quản trị mở `/dang-ky`: hiện form như khách (02 #30) hay bị chuyển hướng (đi đâu)? | BA/PO (02/12): role nào chuyển về trang của role đó → Quản trị viên về **`/quan-tri/tong-quan`** (trang sau đăng nhập quản trị – SRS 4.2.1 B6) (srs-review #95). **BA/PO (23/12, rà soát): hiện popup rồi chuyển về trang chủ `/` (thay `/quan-tri/tong-quan`)** | ✅ |
| 61 | (#26) Họ chứa ký tự đặc biệt: báo FC_06 (như Tên – #31) hay thông báo khác? | BA/PO (02/12): **FC_06** | ✅ |
| 62 | (#27) Họ: khoảng trắng đầu / cuối có tự cắt không (Tên: có – #32)? | BA/PO (02/12): **có cắt** | ✅ |
| 63 | (#37) Trùng số điện thoại: thông báo gì? Kiểm tra khi bấm "Đăng ký" (như #6)? | BA/PO (02/12): **báo trùng** dưới ô, nội dung không cố định; kiểm tra khi rời ô và khi bấm "Đăng ký" (như #6) | ✅ |

## Bổ sung (23/12) – Rà soát mâu thuẫn toàn dự án

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 64 | Ô Địa chỉ ở Đăng ký có loại ký tự đặc biệt như ô Địa chỉ nhận hoa ở Thanh toán (qa-log 07 #9) không? | BA/PO (23/12, rà soát): theo đề xuất QA – **có**: chữ có dấu, số, `, . / - #` hợp lệ; `@ $ % ^ * < >`, emoji, HTML bị loại bỏ, không báo lỗi | ✅ |
