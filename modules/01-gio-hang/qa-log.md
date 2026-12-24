# Q&A – Giỏ hàng (`/gio-hang`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm

## 1. Số lượng sản phẩm

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Có giới hạn số lượng tối đa cho 1 sản phẩm trong giỏ không? | Có, tối đa **99**. Khi đạt 99 thì nút (+) bị disable | ✅ |
| 2 | Có cho nhập trực tiếp số lượng từ bàn phím không? | Có | ✅ |
| 3 | Spam thêm vào giỏ nhiều lần thì hệ thống cho tăng hay chặn? | Tăng bình thường tới max (99) thì dừng | ✅ |
| 4 | Thêm cùng sản phẩm (cộng dồn) vượt max thì xử lý thế nào? | BA/PO (23/12, rà soát): theo đề xuất QA – **không thêm**, hiện thông báo vượt số lượng tối đa (nội dung không cố định), số lượng giữ 99 – thống nhất với qa-log 04 #35 (trước đó: vẫn báo thành công nhưng không tăng) | ✅ |
| 5 | Số lượng đang là 1, bấm (−) thì disable nút hay xóa sản phẩm? | Cập nhật số lượng = 0 rồi tự động xóa sản phẩm khỏi giỏ | ✅ |
| 6 | SRS cho giảm về 0 và số âm, nhưng web chặn cứng ở 1? | Theo SRS và câu trả lời số 5 | ✅ |
| 7 | Nhập số lượng 0, số âm, trên 99, để trống, chữ, số thập phân thì xử lý thế nào? | BA/PO (23/12): theo đề xuất QA – 0, số âm, chữ, ký tự đặc biệt, số thập phân, khoảng trắng → **không nhập được**; để trống → về **1**; trên 99 → về **1** (như qa-log 04 #11 – #15) | ✅ |

## 2. Danh sách sản phẩm trong giỏ

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 8 | Có giới hạn tổng số sản phẩm khác nhau trong 1 giỏ không? | Có, tối đa **20** sản phẩm, phân trang **10 sản phẩm/trang** | ✅ |
| 9 | Khi xóa sản phẩm có popup xác nhận không? | Không có | ✅ |
| 10 | Có xem được chi tiết sản phẩm từ giỏ hàng không? | Không cho xem | ✅ |
| 11 | Thêm sản phẩm thứ 21 thì xử lý thế nào? | BA/PO (23/12): theo đề xuất QA – không thêm, báo "Giỏ hàng đã đầy. Vui lòng xoá bớt sản phẩm để tiếp tục." (như qa-log 04 #20) | ✅ |
| 12 | Xóa sản phẩm duy nhất ở trang 2 thì có tự quay về trang 1 không? | BA/PO (23/12): theo đề xuất QA – tự về **trang 1** | ✅ |

## 3. Giá và trạng thái sản phẩm

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 13 | Nút (+)/(−) đã tự tính lại tiền, vậy nút "Cập nhật giỏ hàng" dùng để làm gì? | Cập nhật lại giá khi giá thay đổi mà người dùng không biết (ví dụ khuyến mãi bất chợt). BA/PO (23/12, rà soát): dùng khi trang giỏ **đang mở sẵn**; mở / tải lại giỏ thì đã thấy giá mới | ✅ |
| 14 | Sản phẩm đã trong giỏ bị ẩn thì xử lý thế nào? | BA/PO (10/12, sửa câu trả lời cũ "ẩn khỏi giỏ"; khớp qa-log 07 #25): **vẫn hiện nhưng làm mờ**, không tính vào tổng tiền; bấm thanh toán → **yêu cầu xóa sản phẩm khỏi giỏ** | ✅ |
| 15 | Giá đã đổi nhưng chưa bấm "Cập nhật giỏ hàng" thì giỏ và trang thanh toán dùng giá nào? | BA/PO (10/12, theo qa-log 07 #24, #33): hiện popup **"Giá đã được cập nhật"** và dùng **giá mới**. BA/PO (23/12, rà soát): áp dụng khi trang giỏ đang mở sẵn lúc giá đổi | ✅ |
| 16 | Sản phẩm bị ẩn rồi hiện lại, hoặc bị Admin xóa, thì giỏ xử lý thế nào? | Hiện lại – BA/PO (10/12, theo qa-log 12 #79): sản phẩm dùng lại bình thường trong giỏ (hết làm mờ, tính tiền lại). Bị xóa – BA/PO (10/12, theo qa-log 12 #64, 07 #25): khi thanh toán **yêu cầu xóa sản phẩm khỏi giỏ** | ✅ |

## 4. Lưu giỏ hàng và đăng nhập

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 17 | Giỏ hàng lưu theo tài khoản hay theo trình duyệt? | Theo tài khoản (tài khoản B không thấy giỏ của tài khoản A) | ✅ |
| 18 | Guest đang ở trang giỏ hàng rồi đăng nhập thì ở lại giỏ hay về trang chủ? | Giữ nguyên ở trang giỏ hàng | ✅ |
| 19 | Guest thêm sản phẩm rồi đăng nhập thì giỏ được gộp, bỏ hay thay? | BA/PO (23/12): theo đề xuất QA – **gộp** giỏ khách vào giỏ tài khoản (như qa-log 04 #23) | ✅ |
| 20 | Mở giỏ ở 2 tab, thay đổi ở 1 tab thì tab kia có đồng bộ không? | BA/PO (23/12): theo đề xuất QA – **không** tự đồng bộ, tải lại trang mới thấy | ✅ |

## 5. Khác

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 21 | Tên nút trên màn hình khác SRS ("Tiến hành thanh toán" / "Thêm vào giỏ") – kiểm tra theo đâu? | Theo SRS: "Thực hiện thanh toán", "Thêm vào giỏ hàng" | ✅ |
| 22 | SRS ghi chọn số lượng ở trang chi tiết, nhưng màn hình không có ô số lượng? | Bug của màn hình chi tiết sản phẩm; ảnh hưởng một số case thêm vào giỏ | ✅ |
| 23 | Popup "đã thêm vào giỏ hàng" có thuộc phạm vi giỏ hàng không? | Không, thuộc chức năng thêm vào giỏ | ✅ |
| 24 | Badge trên icon giỏ hàng đếm tổng số lượng hay số sản phẩm khác nhau? | Số sản phẩm khác nhau (VD: SP1 SL 5 + SP2 SL 2 → badge 2) | ✅ |
| 25 | Nội dung khung giỏ hàng trống? | Icon giỏ hàng, text "Giỏ hàng của bạn đang trống...", nút "THÊM SẢN PHẨM VÀO GIỎ" | ✅ |

## Bổ sung (11/11) – Behavior

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 26 | Đang nhập số lượng (chưa rời ô, chưa nhấn Enter) mà nhấn F5 thì số lượng sau khi tải lại là giá trị cũ hay giá trị đang nhập? | BA/PO (23/12): theo đề xuất QA – giữ **giá trị cũ** | ✅ |

## Bổ sung (23/12) – Khi chốt các câu còn mở

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 27 | Khi nhập số lượng, thành tiền và tổng tiền tính lại lúc nào (đang gõ / rời ô / nhấn Enter)? | BA/PO (23/12): theo đề xuất QA – khi **rời ô hoặc nhấn Enter** | ✅ |
| 28 | Quản trị viên sửa tên / hình ảnh hoa đang có trong giỏ thì giỏ có đổi theo không? | BA/PO (23/12): theo đề xuất QA – có, **sau khi tải lại trang** | ✅ |
| 29 | Thành viên A gọi API xem / sửa giỏ hàng của Thành viên B thì xử lý thế nào? | BA/PO (23/12): theo đề xuất QA – **từ chối**, giỏ của B không đổi | ✅ |
| 30 | Phân trang giỏ hàng gồm những nút nào? | BA/PO (23/12): theo đề xuất QA – dạng `< 1 2 >`; `<` disable ở trang đầu, `>` disable ở trang cuối | ✅ |
| 31 | Giỏ hàng trống thì nút "Thực hiện thanh toán" ẩn hay disable? | BA/PO (23/12): theo đề xuất QA – **ẩn** | ✅ |

## Bổ sung (23/12) – Rà soát mâu thuẫn toàn dự án

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 32 | (#19) Đăng nhập gộp giỏ, cùng 1 sản phẩm cộng lại **vượt 99** (VD 60 + 50) thì số lượng là bao nhiêu? | BA/PO (23/12, rà soát): theo đề xuất QA – lấy **99**, hiện thông báo vượt số lượng tối đa | ✅ |
| 33 | (#8, #19) Đăng nhập gộp giỏ, tổng **vượt 20 sản phẩm** khác nhau thì giữ sản phẩm nào? | BA/PO (23/12, rà soát): theo đề xuất QA – giữ toàn bộ giỏ tài khoản, thêm sản phẩm từ giỏ khách đến **đủ 20**, hiện thông báo giỏ đầy | ✅ |
