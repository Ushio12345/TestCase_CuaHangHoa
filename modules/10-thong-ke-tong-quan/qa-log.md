# Q&A – Thống kê tổng quan (`/quan-tri/tong-quan`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> Nguồn: SRS v3 – Xem thống kê tổng quan (kèm ảnh màn hình), sơ đồ trạng thái, thiết kế CSDL. Chức năng chỉ xem, không có ô nhập → câu hỏi gom theo từng khối trên màn hình.

## A. Chung

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách chức năng Thống kê tổng quan là ai? Ngày có build test và ngày go-live? | BA/PO (02/12, qa-log 05 #1): không theo dõi Dev, ngày build test, go-live | ✅ |
| 2 | Khối "Thống kê chi tiết" ở sidebar (SRS không mô tả) có test trong module này không? "Tổng Số Hoa", "Số Khách Hàng", "Số Đơn Đặt Hàng" trong khối có bằng đúng 3 thẻ chính? (srs-review #135) | BA/PO (10/12): **Có** test. "Tổng Số Hoa", "Số Khách Hàng", "Số Đơn Đặt Hàng" bằng đúng 3 thẻ chính | ✅ |
| 3 | Điều hướng 6 mục menu sidebar và tên quản trị viên ở góc trên có test trong module này không? (srs-review #138) | BA/PO (10/12): **Có** test menu sidebar và tên quản trị viên | ✅ |
| 4 | Khối "Thống kê" ở trang khách (srs-review #82, qa-log 03 #14) có thuộc module này không? | BA/PO (10/12): **Không** thuộc module này | ✅ |
| 5 | Tên thẻ, tiêu đề khối lấy theo SRS hay theo màn hình? (srs-review #131) | BA/PO (10/12): Theo **SRS** ("Tổng doanh thu", "Tổng số đơn hàng", "Tổng số hoa", "Tổng số khách hàng") | ✅ |
| 6 | Số liệu có tự cập nhật khi đang mở trang, hay chỉ khi tải lại trang? (srs-review #136) | BA/PO (10/12): Chỉ cập nhật **khi tải lại** trang | ✅ |
| 7 | `GET /api/admin/stats` lỗi (500, mất mạng) thì trang hiển thị gì? (srs-review #137) | BA/PO (10/12): Hiển thị **thông báo lỗi** (nội dung không cố định), không hiện số liệu sai | ✅ |
| 8 | Phạm vi ảnh hưởng gồm Đăng ký (05), Thanh toán (07), Thông tin cá nhân (08), Đăng nhập quản trị (09), Loại hoa (11), Sản phẩm hoa (12), Đơn hàng (13), Thành viên (14), Tin tức (15). Đúng / thiếu? | BA/PO (10/12): Phạm vi ảnh hưởng đã **đủ** | ✅ |

## B. Thẻ Tổng doanh thu

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 9 | Doanh thu tính tất cả đơn hay chỉ đơn đã giao (`hien_trang = 1`)? (srs-review #132) | BA/PO (10/12): Chỉ đơn **đã giao** | ✅ |
| 10 | Công thức = `SUM(gia_ban * sl_dat)`? (srs-review #132) | BA/PO (10/12): **Đúng** | ✅ |
| 11 | Xóa một đơn đã giao thì doanh thu có giảm đúng bằng tổng tiền đơn đó không? | BA/PO (10/12): **Có** giảm đúng bằng tổng tiền đơn đã xóa | ✅ |

## C. Thẻ Tổng số đơn hàng

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 12 | Tổng số đơn hàng đếm những đơn nào? | BA/PO (10/12): Cả đơn **chưa giao và đã giao** | ✅ |

## D. Thẻ Tổng số hoa

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 13 | Xóa hoa (xóa mềm) thì Tổng số hoa có giảm 1 không? (qa-log 12 #76 ý 3) | BA/PO (10/12): **Có** giảm. Hoa Ẩn vẫn được đếm (qa-log 12 #46) | ✅ |

## E. Danh sách 5 đơn hàng mới nhất

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 14 | Mỗi dòng đơn hàng hiển thị những thông tin nào? (srs-review #134) | BA/PO (10/12): **Mã đơn, khách hàng, ngày đặt, tổng tiền, trạng thái** | ✅ |
| 15 | "Mới nhất" xếp theo `ngay_dh` giảm dần, gồm cả đơn đã giao? (srs-review #134) | BA/PO (10/12): **Đúng** | ✅ |
| 16 | Bấm vào 1 đơn trong danh sách có chuyển trang không? | BA/PO (10/12): **Không** chuyển trang | ✅ |

## F. Danh sách 2 khách hàng mới

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 17 | Mỗi dòng gồm `ten_dn (ho_kh ten_kh)` và "MÃ KH: #ma_kh" như ảnh màn hình? | BA/PO (10/12): **Đúng** | ✅ |
| 18 | Bảng `khach_hang` không có ngày tạo: khách hàng "mới" xác định theo `ma_kh` lớn nhất? (srs-review #133) | BA/PO (10/12): **Đúng** | ✅ |
| 19 | Chưa có khách hàng nào thì khối này hiển thị gì? (srs-review #134) | BA/PO (10/12): Hiển thị **một dòng báo trống** (nội dung không cố định) | ✅ |
| 20 | Bấm vào 1 khách hàng trong danh sách có chuyển trang không? | BA/PO (10/12): **Không** chuyển trang | ✅ |

## G. Khối "Thống kê chi tiết" (phụ thuộc #2)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 21 | "Tổng Số Loại Hoa" = số bản ghi bảng `loai_hoa`? Hiển thị `--` như ảnh màn hình là lỗi? (srs-review #135) | BA/PO (10/12): **Đúng** – hiển thị `--` là lỗi | ✅ |
| 22 | "Số Tin Tức" = số bản ghi bảng `tin_tuc`? Hiển thị `--` là lỗi? (srs-review #135) | BA/PO (10/12): **Đúng** – hiển thị `--` là lỗi | ✅ |
| 23 | "Số Góp Ý" đếm từ đâu (CSDL không có bảng góp ý)? (srs-review #135) | BA/PO (10/12): **Không test** "Số Góp Ý" | ✅ |
| 24 | (#3) Tên các mục menu lấy theo SRS hay theo màn hình (VD "Quản lý sản phẩm hoa" hay "Hoa")? (srs-review #138) | BA/PO (23/12, rà soát): theo đề xuất QA – theo **SRS**: "Quản lý loại hoa", "Quản lý sản phẩm hoa", "Quản lý đơn đặt hàng", "Quản lý thành viên", "Quản lý tin tức khuyến mãi" | ✅ |
