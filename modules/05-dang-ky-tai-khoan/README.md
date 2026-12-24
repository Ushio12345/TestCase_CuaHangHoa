# 05 – Đăng ký tài khoản (`/dang-ky`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Khách vãng lai nhập thông tin cá nhân, tên đăng nhập, mật khẩu và mã xác nhận để tạo tài khoản Thành viên; đăng ký thành công thì hiển thị hộp thoại thông báo và tự chuyển sang trang đăng nhập. (SRS v3 – 4.1.6 Đăng ký tài khoản thành viên; Phụ lục: Danh sách thông báo FC_01 – FC_13, Bảng quy tắc kiểm tra từng trường, lỗi cố ý số 4)

- **Tác nhân:** Khách vãng lai (SRS v3 4.1.6); Thành viên → chuyển về `/`, Quản trị viên → popup, về trang chủ `/` (qa-log #59, #60)
- **Chức năng liên quan:** Đăng nhập khách hàng (SRS v3 4.1.6); ảnh hưởng: Đăng nhập khách hàng, Quản lý thành viên, Thống kê tổng quan (và khối "Thống kê" trang khách), Cập nhật thông tin cá nhân, Thanh toán (qa-log #13)
- **Ngoài phạm vi:** link "Đăng ký" ở thanh đầu trang (qa-log #2)

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Khách vãng lai; tài khoản tạo ra luôn là Thành viên (role `customer`). Thành viên đã đăng nhập → chuyển về `/`; Quản trị viên → popup, về trang chủ `/` · Dev phụ trách: không theo dõi | SRS v3 ma trận quyền "Đăng ký tài khoản mới" · qa-log #1, #11, #59, #60 |
| What | Đăng ký Thành viên; đầu vào 9 trường bắt buộc: Tên đăng nhập (11 – 30, chữ có dấu + số), Mật khẩu (11 – 30), Họ, Tên (≤ 50, không chữ số, không ký tự đặc biệt), Số điện thoại (9 – 12 số, bắt đầu 0, không trùng), Email (5 – 50, đúng định dạng), Địa chỉ (≤ 200, không xuống dòng), Giới tính (Nam / Nữ, mặc định Nam), Captcha (khớp mã đang hiển thị, ban đầu `KS72W`); đầu ra: bản ghi `khach_hang` (mật khẩu mã hóa Bcrypt), hộp thoại thành công, sau 5 giây chuyển `/dang-nhap`; lỗi dưới ô, hiện cùng lúc; dữ liệu test: tài khoản có sẵn để test trùng Tên đăng nhập / Email / Số điện thoại, chuỗi biên từng trường | SRS v3 4.1.6, Phụ lục · qa-log #3 – #63 |
| Where | Web; Chrome desktop – https://training-web-flower-sale.vercel.app/dang-ky; tablet 768px, mobile 375px (DevTools) | docs/test-plan.md · qa-log #2 |
| When | Có build test, go-live: không theo dõi | qa-log #1 |
| Why | Cửa vào mọi chức năng của Thành viên (Đăng nhập, Thanh toán, Tài khoản) → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW | SRS v3 4.1.6 · docs/test-plan.md |
| How | Nhập form → bấm "Đăng ký" → kiểm tra thông báo lỗi / hộp thoại thành công, chuyển `/dang-nhap`; query: `SELECT ma_kh, ten_dn, ho_kh, ten_kh, sdt, email, dia_chi, gioi_tinh, mat_khau FROM khach_hang WHERE ten_dn = '<ten_dn>';` (`mat_khau` dạng Bcrypt `$2…`, không phải chuỗi đã nhập); gọi trực tiếp `POST /api/auth/register` để kiểm tra phía máy chủ (lỗi cố ý số 4) | SRS v3 4.1.6 B4 – B6 · test-design.md |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Vào trang | URL `/dang-ky` (#2) |
| Luồng | Bấm "Đăng ký" → `POST /api/auth/register` → kiểm tra trường → captcha → trùng → mã hóa Bcrypt → `INSERT INTO khach_hang` → 201 → hộp thoại thành công → **5 giây** sau tự chuyển `/dang-nhap`; bấm nút trên hộp thoại → chuyển ngay (SRS v3 4.1.6 B3 – B6; #3, #53) |
| Trường bắt buộc | Cả 9 trường (SRS v3 4.1.6) |
| Hiển thị lỗi | Dưới ô nhập của **tất cả** trường sai, **cùng lúc** (kể cả sai captcha, trùng) (#4, #5); cuộn đến ô lỗi đầu tiên (#54) |
| Gửi thất bại | Xóa giá trị **tất cả** các ô (kể cả ô đúng), Giới tính về Nam; lỗi vẫn hiện dưới ô sai (#7, #55) |
| Khoảng trắng | Tự cắt đầu / cuối rồi mới kiểm tra: Tên đăng nhập, Mật khẩu, Họ, Tên, Email, Địa chỉ (#17, #22, #32, #44, #47, #62); Captcha **không** cắt (#52). Chỉ khoảng trắng = trống |
| Độ dài | Cho nhập quá giới hạn rồi báo lỗi: Tên đăng nhập > 30 (FC_02), Mật khẩu > 30 (FC_04), Họ / Tên > 50, Email < 5 / > 50, Địa chỉ > 200 (FC_12). Riêng Số điện thoại **chặn gõ** ở 12 (#19, #23, #28, #33, #38, #42, #46) |
| Mã lỗi | Tên đăng nhập: trống FC_01, sai độ dài FC_02, trùng FC_03 · Mật khẩu: trống / sai độ dài FC_04 · Họ, Tên: trống FC_05, chữ số / ký tự đặc biệt FC_06 · Số điện thoại: trống / sai định dạng FC_07 · Email: trống / sai định dạng FC_09, trùng FC_10 · Địa chỉ: trống FC_11, > 200 FC_12 · Captcha: FC_13 (#14 – #52) |
| Lỗi chưa có mã | Thông báo phù hợp dưới ô, nội dung không cố định: Tên đăng nhập có khoảng trắng / ký tự đặc biệt, Họ / Tên > 50, Email ngoài 5 – 50, trùng Số điện thoại (#15, #28, #33, #42, #63) |
| Định dạng | Tên đăng nhập: chữ (kể cả có dấu) + số (#16) · Số điện thoại: chỉ số, bắt đầu 0; `+84`, dấu cách, chấm, gạch ngang → FC_07 (#35, #36) · Email: `…@tenmien.duoi`, mọi tên miền; `a@b`, có dấu, nhiều `@`, khoảng trắng giữa, `..` → FC_09 (#41) · Địa chỉ: không xuống dòng (#48); chữ, số, `, . / - #` hợp lệ, ký tự đặc biệt khác / emoji / HTML bị loại bỏ, không báo lỗi (#64) |
| Trùng | Kiểm tra khi rời ô và khi bấm "Đăng ký" (theo SRS – srs-review #93); **phân biệt** hoa / thường: Tên đăng nhập → FC_03, Email → FC_10; Số điện thoại không cho trùng (#6, #18, #37, #43, #63) |
| Giới tính | Nút chọn Nam (1, mặc định) / Nữ (0); không có "Khác" (SRS v3 4.1.6; #49, #50) |
| Captcha | Mở trang: `KS72W`; bấm làm mới → mã đổi, chỉ mã mới hợp lệ; phân biệt hoa / thường; sai → FC_13 "Mã xác nhận (Captcha) không chính xác" (#9, #51, #52, #58) |
| Làm trắng form | Ô nhập về trống, Giới tính về Nam, xóa thông báo lỗi; không hỏi xác nhận (#8, #56, #57) |
| Mật khẩu | Lưu dạng mã hóa Bcrypt (SRS v3 4.1.6 B5) |
| Phân quyền | Tài khoản tạo ra luôn role `customer`; Thành viên mở `/dang-ky` → `/`; Quản trị viên → popup, về trang chủ `/` (#11, #59, #60) |
| Lỗi cố ý số 4 | Để trống Tên đăng nhập → Expected FC_01 dưới ô, không đăng ký; app hiện lỗi máy chủ không rõ ràng → Fail (SRS v3 Phụ lục; #12) |

**Trạng thái Q&A:** 64 câu – 64 ✅.

Chi tiết câu hỏi và trả lời: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
| --- | --- | --- |
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [05 Đăng ký tài khoản](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1165221858#gid=1165221858) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Kịch bản chính | Số TC |
|---|---|
| FUNCTION – Vào màn hình Đăng ký | 1 |
| FUNCTION – Đăng ký thành công khi nhập hợp lệ tất cả các trường | 7 |
| FUNCTION – Đăng ký thất bại khi thiếu 1 trường bắt buộc | 8 |
| FUNCTION – Đăng ký thất bại khi 1 trường không hợp lệ | 8 |
| FUNCTION – Đăng ký thất bại khi nhiều trường không hợp lệ cùng lúc | 1 |
| FUNCTION – Kiểm tra trùng Tên đăng nhập, Email, Số điện thoại | 9 |
| FUNCTION – Mã xác nhận (Captcha) khi bấm làm mới | 2 |
| FUNCTION – Trạng thái form khi gửi thất bại và khi bấm "Làm trắng form" | 3 |
| FUNCTION – Hộp thoại đăng ký thành công | 1 |
| VALIDATION – Tên đăng nhập · Mật khẩu · Họ · Tên | 10 · 7 · 6 · 5 |
| VALIDATION – Số điện thoại · Email · Địa chỉ · Captcha | 10 · 11 · 6 · 4 |
| UI – Giao diện mặc định · Behavior · Responsive | 6 · 9 · 2 |
| PHÂN QUYỀN – Truy cập theo tác nhân · Tài khoản tạo ra và kiểm tra phía máy chủ | 3 · 3 |
| ẢNH HƯỞNG – Dữ liệu tài khoản vừa đăng ký ở các chức năng liên quan | 6 |
| **Tổng** | **128** (HIGH 52 · MEDIUM 59 · LOW 17) |

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 128 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
