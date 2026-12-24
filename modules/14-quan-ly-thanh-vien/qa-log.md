# Q&A – Quản lý thành viên (`/quan-tri/thanh-vien`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> Nguồn: SRS v3 – Quản lý thành viên: Xóa thành viên khách hàng (kèm ảnh "Trang quản lý thành viên"), bảng `khach_hang`, ma trận phân quyền, bảng sự kiện, BR-04, FC_34.
>
> Đã chốt ở module khác, dùng lại không hỏi lại: qa-log 01 #17 (giỏ theo tài khoản); qa-log 05 #1 (Dev / ngày: không theo dõi), #15, #16 (`ten_dn` gồm chữ, số, cho phép chữ có dấu); qa-log 06 #11, #36 (thành viên bị xóa khi đang đăng nhập); qa-log 08 #16 (bị xóa khi đang sửa thông tin); qa-log 09 #3 (phiên 30 ngày); qa-log 10 #2, #6, #18 (số khách hàng, khách hàng mới).
>
> 15/12: BA/PO trả lời "theo SRS"; chốt riêng #4 (test cả Tìm kiếm và Xem chi tiết), #34, #35 (có hộp thoại xác nhận). Các câu SRS không nêu → **dùng đề xuất của QA** (ghi "theo đề xuất QA"). #50 – #53 phát sinh khi viết Test Design, áp dụng cùng quyết định chung này.

## A. Chung

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách chức năng Quản lý thành viên là ai? Ngày có build test và ngày go-live? | BA/PO (02/12, qa-log 05 #1): không theo dõi Dev, ngày build test, go-live | ✅ |
| 2 | Tiêu đề trang, menu, tên nút xóa lấy theo SRS hay theo màn hình? (srs-review #157) | BA/PO (15/12): Theo **SRS** – tiêu đề / menu "Quản lý thành viên", nút "Xóa"; phần SRS không có (STT, Tên khách hàng, "XEM", "TÌM"…) theo ảnh màn hình | ✅ |
| 3 | Phạm vi ảnh hưởng gồm Giỏ hàng (01), Đăng ký (05), Đăng nhập (06), Thanh toán (07), Thông tin cá nhân (08), Đăng nhập quản trị (09), Thống kê (10), Đơn hàng (13). Đúng / thiếu? | BA/PO (15/12): theo đề xuất QA – **đúng** | ✅ |
| 4 | Tìm kiếm và Xem chi tiết (chỉ có trên ảnh màn hình, không có mục chức năng) có thuộc phạm vi test không? (srs-review #156) | BA/PO (15/12): **Có**, test cả 2 | ✅ |

## B. Danh sách thành viên

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 5 | Danh sách có những cột nào? Có SĐT, email, địa chỉ không? (srs-review #156) | BA/PO (15/12): theo đề xuất QA – 4 cột như ảnh: **STT, Tên khách hàng, Tên đăng nhập, Thao tác**; không có SĐT, email, địa chỉ | ✅ |
| 6 | Cột Tên khách hàng hiển thị gì? | BA/PO (15/12): theo đề xuất QA – **`ho_kh ten_kh`**, dòng dưới **"MÃ KH: `ma_kh`"** | ✅ |
| 7 | Danh sách sắp xếp theo thứ tự nào? | BA/PO (15/12): theo đề xuất QA – **`ma_kh` tăng dần** | ✅ |
| 8 | Có phân trang không? | BA/PO (15/12): theo đề xuất QA – **Có**, như Quản lý đơn đặt hàng (qa-log 13 #10, #39, #40, #47): **20 thành viên / trang**, `< 1 2 3 ... cuối >`; ≤ 3 trang không có `...`; `<` disable ở trang 1, `>` disable ở trang cuối; ≤ 20 ẩn thanh phân trang | ✅ |
| 9 | STT ở trang 2 bắt đầu từ mấy? | BA/PO (15/12): theo đề xuất QA – **21** (chạy liên tục qua các trang) | ✅ |
| 10 | Nhãn "n KHÁCH HÀNG" đếm gì? Khi đang tìm có đổi không? | BA/PO (15/12): theo đề xuất QA – **tổng số thành viên** trong CSDL; khi tìm = **số kết quả** | ✅ |
| 11 | Chưa có thành viên nào thì hiển thị gì? | BA/PO (15/12): theo đề xuất QA – **một dòng báo trống** (nội dung không cố định) | ✅ |
| 12 | Họ tên dài (100 ký tự) hiển thị thế nào? | BA/PO (15/12): theo đề xuất QA – **1 dòng**, cắt **`...`** theo độ rộng cột | ✅ |
| 13 | Danh sách có cập nhật real time khi có đăng ký mới / xóa ở tab khác không? | BA/PO (15/12): theo đề xuất QA – **Không**, chỉ cập nhật khi tải lại trang | ✅ |

## C. Tìm kiếm thành viên

### Ô Tên đăng nhập

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 14 | Tìm theo trường nào? | BA/PO (15/12): theo đề xuất QA – chỉ **`ten_dn`** | ✅ |
| 15 | Khớp một phần hay toàn bộ? | BA/PO (15/12): theo đề xuất QA – **khớp một phần** | ✅ |
| 16 | Có phân biệt chữ hoa / thường không? | BA/PO (15/12): theo đề xuất QA – **Không** | ✅ |
| 17 | Có phân biệt có dấu / không dấu không? | BA/PO (15/12): theo đề xuất QA – **Không** | ✅ |
| 18 | Khoảng trắng đầu / cuối xử lý thế nào? Chỉ nhập khoảng trắng? | BA/PO (15/12): theo đề xuất QA – **tự cắt**; chỉ khoảng trắng = để trống | ✅ |
| 19 | Độ dài tối đa bao nhiêu, vượt quá thì sao? (srs-review #161) | BA/PO (15/12): theo đề xuất QA – **50** ký tự (theo CSDL), **chặn** gõ / dán quá 50 | ✅ |
| 20 | Nhập ký tự đặc biệt (`%`, `_`, `'`, `<script>`, emoji, `' OR '1'='1`) thì sao? | BA/PO (15/12): theo đề xuất QA – tìm **như ký tự thường**, không gây lỗi | ✅ |
| 21 | Ô trống rồi bấm "TÌM"? | BA/PO (15/12): theo đề xuất QA – hiện **toàn bộ** danh sách | ✅ |
| 22 | Không có kết quả thì hiển thị gì? | BA/PO (15/12): theo đề xuất QA – **một dòng báo không tìm thấy** (nội dung không cố định) | ✅ |
| 23 | Nhấn Enter trong ô có tìm như bấm "TÌM" không? | BA/PO (15/12): theo đề xuất QA – **Có** | ✅ |
| 24 | Sau khi tìm, ô có giữ giá trị không? F5 thì sao? | BA/PO (15/12): theo đề xuất QA – **giữ** giá trị; F5 → về **toàn bộ** danh sách | ✅ |
| 25 | Đang ở trang ≥ 2 rồi tìm? | BA/PO (15/12): theo đề xuất QA – kết quả về **trang 1** | ✅ |
| 26 | Xóa thành viên khi đang tìm thì danh sách sau khi xóa thế nào? | BA/PO (15/12): theo đề xuất QA – **giữ từ khóa**, kết quả bớt 1 dòng | ✅ |

## D. Xem chi tiết thành viên

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 27 | "XEM" mở popup hay trang riêng? | BA/PO (15/12): theo đề xuất QA – **trang riêng** | ✅ |
| 28 | Trang chi tiết hiển thị những thông tin nào? | BA/PO (15/12): theo đề xuất QA – **mã KH, họ, tên, tên đăng nhập, SĐT, email, địa chỉ, giới tính** | ✅ |
| 29 | Có hiển thị mật khẩu (kể cả chuỗi Bcrypt) không? | BA/PO (15/12): theo đề xuất QA – **Không**; phản hồi từ máy chủ cũng không có `mat_khau` | ✅ |
| 30 | Có hiển thị lịch sử đơn hàng của thành viên không? | BA/PO (15/12): theo đề xuất QA – **Không** | ✅ |
| 31 | Quản trị viên có sửa / khóa được thành viên không? | BA/PO (15/12): theo đề xuất QA – **Không**, chỉ xem | ✅ |
| 32 | Quay lại danh sách bằng nút nào? | BA/PO (15/12): theo đề xuất QA – nút **"Trở về"** | ✅ |
| 33 | Mở chi tiết thành viên không tồn tại / đã bị xóa / mã không phải số? | BA/PO (15/12): theo đề xuất QA – trang **404** | ✅ |

## E. Xóa thành viên

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 34 | Có hộp thoại xác nhận xóa không? Tên nút, Esc / bấm ra ngoài? (srs-review #45) | BA/PO (15/12): **Có** (theo bảng sự kiện SRS); nút **"Xác nhận xóa"** / **"Đóng"**; Esc / bấm ra ngoài **đóng** hộp thoại | ✅ |
| 35 | Thành viên có đơn: FC_34 hiện ngay hay sau khi xác nhận? | BA/PO (15/12): **Ngay**, không hiện hộp thoại | ✅ |
| 36 | FC_34 hiện dạng nào? | BA/PO (15/12): theo đề xuất QA – **popup** "Không thể xóa thành viên đã có lịch sử đặt hàng", thành viên vẫn còn | ✅ |
| 37 | Thông báo xóa thành công? (srs-review #44) | BA/PO (15/12): theo đề xuất QA – **"Đã xoá thành công"** | ✅ |
| 38 | Sau khi xóa, danh sách cập nhật thế nào? | BA/PO (15/12): theo đề xuất QA – dòng **mất ngay**, STT đánh lại, nhãn số khách hàng −1 | ✅ |
| 39 | Xóa cứng hay xóa mềm? (srs-review #160) | BA/PO (15/12): **Xóa cứng** theo SRS (`DELETE FROM khach_hang`) | ✅ |
| 40 | Tên đăng nhập của thành viên đã xóa có đăng ký lại được không? | BA/PO (15/12): theo đề xuất QA – **Được** | ✅ |
| 41 | Email của thành viên đã xóa có đăng ký lại được không? | BA/PO (15/12): theo đề xuất QA – **Được** | ✅ |
| 42 | Giỏ hàng của thành viên bị xóa xử lý thế nào? (srs-review #159) | BA/PO (15/12): theo đề xuất QA – **xóa theo**; đăng ký lại cùng tên đăng nhập → giỏ trống | ✅ |
| 43 | Thành viên đã bị xóa ở tab khác, bấm xóa ở tab cũ? (srs-review #158) | BA/PO (15/12): theo đề xuất QA – **báo lỗi**, tải lại danh sách | ✅ |
| 44 | Lỗi hệ thống (500, mất mạng) khi xóa? | BA/PO (15/12): theo đề xuất QA – **popup báo lỗi** (nội dung không cố định), thành viên vẫn còn | ✅ |
| 45 | Thành viên đặt hàng trong lúc hộp thoại xóa đang mở, rồi Quản trị viên bấm "Xác nhận xóa"? (srs-review #158) | BA/PO (15/12): theo đề xuất QA – **chặn FC_34**, thành viên và đơn còn nguyên | ✅ |
| 46 | Xóa thành viên duy nhất ở trang cuối? | BA/PO (15/12): theo đề xuất QA – **ở lại** trang đó, hiện trống | ✅ |
| 47 | Gọi trực tiếp `deleteMember` cho thành viên có đơn? | BA/PO (15/12): theo đề xuất QA – máy chủ **chặn FC_34** | ✅ |
| 48 | Gọi trực tiếp `deleteMember` với `ma_kh` không tồn tại / không phải số? | BA/PO (15/12): theo đề xuất QA – **báo lỗi**, không xóa gì | ✅ |
| 49 | Khách vãng lai / Thành viên gọi trực tiếp `deleteMember`? (srs-review #43) | BA/PO (15/12): theo đề xuất QA – lỗi **401**, không xóa | ✅ |

## Bổ sung (15/12) – phát sinh khi viết Test Design

Áp dụng quyết định chung ngày 15/12: SRS không nêu → dùng đề xuất của QA.

### Danh sách thành viên

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 50 | Lỗi hệ thống (500, mất mạng) khi tải danh sách thì hiển thị gì? | Theo đề xuất QA – **thông báo lỗi** (nội dung không cố định), không hiện số liệu sai (như qa-log 10 #7) | ✅ |

### Tìm kiếm thành viên

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 51 | Lỗi hệ thống (500, mất mạng) khi tìm thì hiển thị gì? | Theo đề xuất QA – **thông báo lỗi** (nội dung không cố định), giữ từ khóa trong ô | ✅ |

### Xem chi tiết thành viên

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 52 | Lỗi hệ thống (500, mất mạng) khi mở chi tiết thì hiển thị gì? | Theo đề xuất QA – **thông báo lỗi** (nội dung không cố định), không hiện thông tin sai | ✅ |

### Xóa thành viên

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 53 | Số điện thoại của thành viên đã xóa có đăng ký lại được không? | Theo đề xuất QA – **Được** (như #40, #41) | ✅ |

## Bổ sung (23/12) – Rà soát mâu thuẫn toàn dự án

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 54 | (#8) Đang ở trang giữa (VD trang 5 / 10) thì thanh phân trang hiện những số nào? | BA/PO (23/12, rà soát): theo đề xuất QA – `< 1 ... 4 5 6 ... 10 >` | ✅ |
