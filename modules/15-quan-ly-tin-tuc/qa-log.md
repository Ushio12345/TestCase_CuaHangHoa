# Q&A – Quản lý tin tức (`/quan-tri/tin-tuc`, `/tin-tuc`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> Nguồn: SRS v3 – Quản lý tin tức khuyến mãi: Đăng tin tức (kèm ảnh màn hình quản trị và trang khách), bảng `tin_tuc`, ma trận phân quyền, FC_35, lỗi cố ý số 7.
>
> Đã chốt ở module khác, dùng lại không hỏi lại: qa-log 05 #1 (Dev / ngày: không theo dõi); qa-log 09 #2, #3, #34 (đăng xuất, phiên 30 ngày, đăng nhập Thành viên thì phiên quản trị bị đăng xuất); qa-log 10 #22 ("Số Tin Tức"); qa-log 12 #15, #16 (ký tự và đuôi file trong link ảnh), #30 (popup hỏi lưu).
>
> 23/12: BA/PO trả lời trực tiếp #4, #5, #20, #34, #35, #60, #64; duyệt các câu còn lại theo đề xuất của QA (ghi "theo đề xuất QA"). Tìm kiếm, Sửa, Xóa ngoài phạm vi (#4) → không có câu hỏi.

## A. Chung

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách chức năng Quản lý tin tức là ai? Ngày có build test và ngày go-live? | BA/PO (02/12, qa-log 05 #1): không theo dõi Dev, ngày build test, go-live | ✅ |
| 2 | Tiêu đề trang, menu, nhãn, tên nút lấy theo SRS hay theo màn hình? (srs-review #163) | BA/PO (23/12): theo đề xuất QA – theo **SRS**: "Quản lý tin tức khuyến mãi", nút "Đăng tin tức", "Ảnh đại diện"; phần SRS không có (STT, "THÊM TIN TỨC MỚI", "UPLOAD", "LÀM LẠI", gợi ý nhập, "Tin tức & Sự kiện"…) theo ảnh màn hình | ✅ |
| 3 | Phạm vi ảnh hưởng gồm Trang chủ (02), Đăng nhập quản trị (09), Thống kê (10). Đúng / thiếu? | BA/PO (23/12): theo đề xuất QA – **đúng** | ✅ |
| 4 | Tìm kiếm, Sửa, Xóa (chỉ có trên ảnh màn hình, SRS không mô tả) có thuộc phạm vi test không? (srs-review #162) | BA/PO (23/12): **Không test** các chức năng này; chỉ kiểm tra ô tìm, nút "SỬA", "XÓA" có hiển thị | ✅ |
| 5 | Trang tin tức phía khách có test ở module này không, URL là gì? (srs-review #42) | BA/PO (23/12): **Có**, gồm danh sách tin `/tin-tuc` và trang chi tiết tin | ✅ |

## B. Danh sách tin tức

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 6 | Danh sách có những cột nào? Có ảnh, ngày đăng không? | BA/PO (23/12): theo đề xuất QA – 4 cột như ảnh: **STT, Mã tin tức (`#ma_tt`), Tiêu đề, Thao tác**; không có ảnh, ngày đăng | ✅ |
| 7 | Danh sách sắp xếp theo thứ tự nào? (srs-review #168) | BA/PO (23/12): theo đề xuất QA – **`ngay_dang` giảm dần**, trùng thì `ma_tt` giảm dần | ✅ |
| 8 | Có phân trang không? | BA/PO (23/12): theo đề xuất QA – **Có**, như module 13, 14: **20 tin / trang**, `< 1 2 3 ... cuối >`; ≤ 3 trang không có `...`; `<` disable ở trang 1, `>` disable ở trang cuối; ≤ 20 ẩn thanh phân trang | ✅ |
| 9 | STT ở trang 2 bắt đầu từ mấy? | BA/PO (23/12): theo đề xuất QA – **21** | ✅ |
| 10 | Chưa có tin nào thì hiển thị gì? | BA/PO (23/12): theo đề xuất QA – **một dòng báo trống** (nội dung không cố định) | ✅ |
| 11 | Tiêu đề dài 200 ký tự hiển thị thế nào? | BA/PO (23/12): theo đề xuất QA – **1 dòng**, cắt **`...`** theo độ rộng cột | ✅ |
| 12 | Danh sách có cập nhật real time không? | BA/PO (23/12): theo đề xuất QA – **Không**, chỉ khi tải lại trang | ✅ |
| 13 | Lỗi hệ thống khi tải danh sách thì hiển thị gì? | BA/PO (23/12): theo đề xuất QA – **thông báo lỗi** (nội dung không cố định) | ✅ |

## C. Đăng tin tức

### Ô Tiêu đề

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 14 | Có cắt khoảng trắng đầu / cuối không? Chỉ có khoảng trắng thì sao? | BA/PO (23/12): theo đề xuất QA – **tự cắt**; chỉ khoảng trắng → FC_35 | ✅ |
| 15 | Độ dài tối thiểu? | BA/PO (23/12): theo đề xuất QA – **1 ký tự** | ✅ |
| 16 | Quá 200 ký tự thì chặn hay báo lỗi? (srs-review #171) | BA/PO (23/12): theo đề xuất QA – **chặn gõ** ở 200, dán thì cắt về 200 | ✅ |
| 17 | Ký tự đặc biệt, emoji có được chấp nhận không? | BA/PO (23/12): theo đề xuất QA – **chấp nhận**, hiển thị như chữ thường | ✅ |
| 18 | Trùng tiêu đề với tin đã có thì sao? | BA/PO (23/12): theo đề xuất QA – **cho phép** (CSDL không UNIQUE) | ✅ |

### Ô Ảnh đại diện

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 19 | Có bắt buộc không? (srs-review #166) | BA/PO (23/12): theo đề xuất QA – **Không** | ✅ |
| 20 | Nút "UPLOAD" là chọn file từ máy hay kiểm tra link? | BA/PO (23/12): **chỉ kiểm tra link**, không upload file | ✅ |
| 21 | Nút "UPLOAD" bấm được khi nào? | BA/PO (23/12): theo đề xuất QA – khi ô link **đã có nội dung** (như 12 #48) | ✅ |
| 22 | Loại ảnh nào được chấp nhận qua link? | BA/PO (23/12): theo đề xuất QA – **mọi link ảnh hợp lệ**, gồm `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.svg`, `.bmp` (như 12 #51) | ✅ |
| 23 | Nhập chuỗi không phải link thì sao? | BA/PO (23/12): theo đề xuất QA – **không lưu**, "Đường dẫn ảnh không hợp lệ"; bấm "UPLOAD" cũng báo câu này (như 12 #22) | ✅ |
| 24 | Bấm "UPLOAD" với link 404? | BA/PO (23/12): theo đề xuất QA – "Đường dẫn ảnh không hợp lệ" | ✅ |
| 25 | Bấm "UPLOAD" với link trỏ tới file không phải ảnh (`.pdf`, `.txt`)? | BA/PO (23/12): theo đề xuất QA – "Đường dẫn ảnh không hợp lệ" | ✅ |
| 26 | Bấm "UPLOAD" với link phản hồi chậm? | BA/PO (23/12): theo đề xuất QA – quá **10 giây** → "Đường dẫn ảnh không hợp lệ", trang không treo | ✅ |
| 27 | Không bấm "UPLOAD" mà đăng với link 404 / không phải ảnh / phản hồi chậm? | BA/PO (23/12): theo đề xuất QA – **vẫn lưu**, trang khách hiển thị alt (như 12 #93) | ✅ |
| 28 | Đường dẫn quá 500 ký tự? | BA/PO (23/12): theo đề xuất QA – **không lưu**, "Đường dẫn ảnh vượt quá 500 ký tự" (như 12 #53) | ✅ |
| 29 | Có cắt khoảng trắng đầu / cuối không? | BA/PO (23/12): theo đề xuất QA – **Có** | ✅ |
| 30 | Có ảnh xem trước trên form không? | BA/PO (23/12): theo đề xuất QA – **Không** | ✅ |
| 31 | Có giới hạn kích thước pixel, dung lượng ảnh không? | BA/PO (23/12): theo đề xuất QA – **Không** | ✅ |

### Ô Nội dung

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 32 | Chỉ có khoảng trắng, xuống dòng hoặc đã xóa hết chữ thì sao? | BA/PO (23/12): theo đề xuất QA – tính là **trống** → FC_35 | ✅ |
| 33 | Độ dài tối đa? | BA/PO (23/12): theo đề xuất QA – **không giới hạn** (TEXT) | ✅ |
| 34 | `noi_dung` lưu dạng gì vào CSDL? (srs-review #167) | BA/PO (23/12): lưu dạng **text**; không xét trường hợp nhập script | ✅ |
| 35 | Định dạng từ thanh công cụ (B, I, U, S, Link, HTML) có hiện ở trang chi tiết tin không? (srs-review #167) | BA/PO (23/12): **Không**, chỉ hiện chữ thuần và xuống dòng | ✅ |
| 36 | Ký tự đặc biệt, emoji có được chấp nhận không? | BA/PO (23/12): theo đề xuất QA – **chấp nhận** | ✅ |

### Thao tác trên form

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 37 | FC_35 hiện ở đâu khi thiếu 1 trường / cả 2 trường? (srs-review #165) | BA/PO (23/12): theo đề xuất QA – **dưới ô bị trống**; thiếu cả 2 → dưới cả 2 ô | ✅ |
| 38 | Rời ô trống có báo FC_35 ngay không? (srs-review #164) | BA/PO (23/12): theo đề xuất QA – **Có**, cả khi rời ô và khi bấm đăng | ✅ |
| 39 | Nhiều trường cùng lỗi thì báo một hay tất cả? | BA/PO (23/12): theo đề xuất QA – báo **tất cả** (như 12 #34) | ✅ |
| 40 | Đăng thất bại, các ô có giữ giá trị không? | BA/PO (23/12): theo đề xuất QA – **Có** | ✅ |
| 41 | Thông báo đăng thành công? (srs-review #44) | BA/PO (23/12): theo đề xuất QA – **có thông báo**, nội dung không cố định | ✅ |
| 42 | Sau khi đăng thành công thì ở lại form hay chuyển trang? | BA/PO (23/12): theo đề xuất QA – **về danh sách tin tức**, tin mới ở đầu | ✅ |
| 43 | Nút "LÀM LẠI" làm gì? | BA/PO (23/12): theo đề xuất QA – **xóa trắng 3 ô và thông báo lỗi**, không hỏi lại | ✅ |
| 44 | Bấm nút quay lại khi đã nhập dở? | BA/PO (23/12): theo đề xuất QA – hiện popup hỏi lưu thông tin (như 12 #30); chưa nhập gì → về danh sách, không hỏi. BA/PO (23/12, rà soát): theo đề xuất QA – popup hỏi **có muốn thoát không**: đồng ý → về danh sách, không lưu; không → ở lại form, giữ dữ liệu | ✅ |
| 45 | F5 / đóng tab khi đã nhập dở? | BA/PO (23/12): theo đề xuất QA – hiện **popup hỏi**, đồng ý thoát thì mất dữ liệu (như 12 #31, #44) | ✅ |
| 46 | Bấm đăng nhiều lần liên tục? | BA/PO (23/12): theo đề xuất QA – **khóa nút** khi đang xử lý, chỉ tạo 1 tin (như 12 #50) | ✅ |
| 47 | Lỗi hệ thống (500, mất mạng) khi đăng? (srs-review #171) | BA/PO (23/12): theo đề xuất QA – **thông báo lỗi**, không lưu, giữ dữ liệu đã nhập | ✅ |
| 48 | Hết phiên quản trị khi đang nhập rồi bấm đăng? | BA/PO (23/12): theo đề xuất QA – **không lưu**, chuyển về `/quan-tri/dang-nhap` | ✅ |
| 49 | Gọi trực tiếp `addNews` với dữ liệu trống / không hợp lệ / quá giới hạn? | BA/PO (23/12): theo đề xuất QA – **máy chủ chặn**, không lưu | ✅ |

## D. Trang tin tức phía khách

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 50 | Thẻ tin hiển thị những gì? | BA/PO (23/12): theo đề xuất QA – **ảnh, ngày đăng, tiêu đề, đoạn trích, "ĐỌC TIẾP →"** | ✅ |
| 51 | Thứ tự các tin? (srs-review #168) | BA/PO (23/12): theo đề xuất QA – **tin mới nhất trước**, giống danh sách quản trị (#7) | ✅ |
| 52 | Định dạng ngày đăng? (srs-review #169) | BA/PO (23/12): theo đề xuất QA – **`dd/MM/yyyy`** | ✅ |
| 53 | Đoạn trích cắt thế nào? | BA/PO (23/12): theo đề xuất QA – **3 dòng** + `...`, chỉ có chữ | ✅ |
| 54 | Tiêu đề dài 200 ký tự hiển thị thế nào? | BA/PO (23/12): theo đề xuất QA – **xuống dòng**, không vỡ thẻ | ✅ |
| 55 | Ảnh trống / ảnh lỗi thì hiển thị gì? | BA/PO (23/12): theo đề xuất QA – **alt = tiêu đề** (như 02 #25) | ✅ |
| 56 | Có phân trang không? | BA/PO (23/12): theo đề xuất QA – **Không**, hiện tất cả | ✅ |
| 57 | Chưa có tin nào thì hiển thị gì? | BA/PO (23/12): theo đề xuất QA – **một dòng báo trống** (nội dung không cố định) | ✅ |
| 58 | Khách đang mở `/tin-tuc` khi có tin mới? | BA/PO (23/12): theo đề xuất QA – **tải lại trang** mới thấy | ✅ |
| 59 | Lỗi hệ thống khi tải trang? | BA/PO (23/12): theo đề xuất QA – **thông báo lỗi** (nội dung không cố định) | ✅ |
| 60 | "ĐỌC TIẾP →" mở gì? (srs-review #170) | BA/PO (23/12): mở **trang chi tiết tin** `/tin-tuc/[ma_tt]`; không bấm được là lỗi | ✅ |
| 61 | Trang chi tiết hiển thị những gì? | BA/PO (23/12): theo đề xuất QA – **tiêu đề, ngày đăng, ảnh, toàn bộ nội dung** (chữ và xuống dòng, #35) | ✅ |
| 62 | Mở chi tiết tin không tồn tại / đã xóa / mã là chữ? | BA/PO (23/12): theo đề xuất QA – trang **404** | ✅ |

## E. Phân quyền

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 63 | Khách vãng lai / Thành viên gọi trực tiếp `addNews`? (lỗi cố ý số 7) | BA/PO (23/12): theo đề xuất QA – trả lỗi **401**, không tạo tin | ✅ |
| 64 | Tài khoản quản trị mở `/tin-tuc`, trang chi tiết tin thì sao? (srs-review #172) | BA/PO (23/12): **không vào được** trang khách (như 05 #60, 06 #10). BA/PO (23/12, rà soát): hiện **popup** rồi chuyển về **trang chủ `/`** (thay `/quan-tri/tong-quan`). Kiểm tra tin hiển thị ở trang khách bằng Khách vãng lai hoặc Thành viên. Case đặt ở nhóm Ảnh hưởng của module 15; module 02, 04 giữ nguyên | ✅ |

## Bổ sung (23/12) – Rà soát mâu thuẫn toàn dự án

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 65 | (#8) Đang ở trang giữa (VD trang 5 / 10) thì thanh phân trang hiện những số nào? | BA/PO (23/12, rà soát): theo đề xuất QA – `< 1 ... 4 5 6 ... 10 >` | ✅ |
| 66 | (#44, #45) Đang nhập dở ở form Đăng tin mà bấm **Back của trình duyệt** thì sao? | BA/PO (23/12, rà soát): theo đề xuất QA – popup hỏi **có muốn thoát không** (như F5, #45): đồng ý → không lưu; không → ở lại form, giữ dữ liệu | ✅ |
