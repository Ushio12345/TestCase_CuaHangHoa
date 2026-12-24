# 08 – Cập nhật thông tin cá nhân (`/thanh-vien`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Thành viên đã đăng nhập bấm biểu tượng 👤 trên header để mở `/thanh-vien` (khung "Thông Tin Thành Viên"), bấm "THAY ĐỔI THÔNG TIN" để mở form sửa `/thanh-vien?edit=true`, sửa Họ, Tên, Số điện thoại, Email, Địa chỉ, Giới tính và / hoặc Mật khẩu mới rồi bấm "CẬP NHẬT THÔNG TIN" → xác nhận Mật khẩu cũ trong popup → hệ thống cập nhật `khach_hang`, hiển thị "CẬP NHẬT THÀNH CÔNG!" và sau 3 giây quay lại `/thanh-vien` (đổi mật khẩu → đăng xuất, chuyển `/dang-nhap`). (SRS v3 – Cập nhật thông tin cá nhân `/tai-khoan`, mục Thành viên; qa-log #2, #7, #20, #57)

- **Tác nhân:** Thành viên. Khách vãng lai bị chuyển về `/dang-nhap`; Quản trị viên → popup, về trang chủ `/` (SRS v3 ma trận quyền; qa-log #14, #15)
- **Chức năng liên quan:** Đăng nhập khách hàng (06, SRS v3); ảnh hưởng: Đăng ký (05), Đăng nhập, Quên mật khẩu (06), Thanh toán (07), Quản lý thành viên (14), header / khung tài khoản (qa-log #17)

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Thành viên xem / sửa thông tin của chính mình; Khách vãng lai → `/dang-nhap`, đăng nhập xong → quay lại trang đó; Quản trị viên → popup, về trang chủ `/` · Dev phụ trách: không theo dõi | SRS v3 ma trận quyền · qa-log #1, #14, #15, #54 |
| What | Xem và cập nhật thông tin tài khoản; đầu vào: Mật khẩu mới (không sửa → giữ cũ), Họ, Tên, SĐT, Email, Địa chỉ, Giới tính (Tên đăng nhập chỉ xem), Mật khẩu cũ (popup xác nhận); đầu ra: `khach_hang` cập nhật, màn hình "CẬP NHẬT THÀNH CÔNG!" → `/thanh-vien` dữ liệu mới (đổi mật khẩu → đăng xuất), lỗi dưới ô FC_05 / FC_06 / FC_07 / FC_09 / FC_10 / FC_11 / FC_12 / FC_38 / FC_39 / FC_40 / FC_41; dữ liệu test: Thành viên A (sửa), B (kiểm tra trùng), C (bị xóa), tài khoản quản trị | SRS v3, bảng `khach_hang`, Phụ lục · qa-log #2 – #61 |
| Where | Web; Chrome desktop – https://training-web-flower-sale.vercel.app/thanh-vien (SRS ghi `/tai-khoan`); tablet 768px, mobile 375px (DevTools) | docs/test-plan.md · qa-log #2 |
| When | Có build test, go-live: không theo dõi | qa-log #1 |
| Why | Dữ liệu tài khoản dùng cho Đăng nhập (mật khẩu), Thanh toán (địa chỉ, người nhận), Quản lý thành viên → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW | SRS v3 · docs/test-plan.md |
| How | Sửa → cập nhật → kiểm tra màn hình thành công, `/thanh-vien` sau 3 giây, F5 / trình duyệt khác (lỗi cố ý số 5) · `SELECT ho_kh, ten_kh, sdt, email, dia_chi, gioi_tinh, mat_khau FROM khach_hang WHERE ten_dn = '<ten_dn>';` (mật khẩu: chuỗi Bcrypt, đăng nhập bằng mật khẩu mới – lỗi cố ý số 8) · lỗi: thông báo dưới ô, bản ghi không đổi | SRS v3 B4 · test-design.md |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Vào trang | 👤 trên header → `/thanh-vien`; "THAY ĐỔI THÔNG TIN" hoặc gõ URL → `/thanh-vien?edit=true`; form điền sẵn dữ liệu hiện có (#2 – #4) |
| Tên đăng nhập | Chỉ xem; hiển thị đúng hoa / thường như lưu (app in hoa → ghi lỗi khi thực thi) (#5) |
| Trường sửa được | Họ, Tên, SĐT, Email, Địa chỉ, Giới tính (danh sách Nam / Nữ), Mật khẩu mới; sửa 1 trường hoặc kết hợp nhiều trường (#6, #52, #53, #57) |
| Thành công | ✓ "CẬP NHẬT THÀNH CÔNG!" – "Đang quay lại trang cá nhân..." → sau 3 giây `/thanh-vien` dữ liệu mới; không đổi gì vẫn thành công (#7, #8) |
| Hủy bỏ | → `/thanh-vien`, không lưu, không hỏi xác nhận (#9) |
| Lỗi | Dưới từng ô, cuộn đến ô lỗi đầu tiên; kiểm tra khi rời ô và khi bấm cập nhật; bấm cập nhật khi có ô sai → lỗi dưới ô, sau 3 giây các ô hiện dữ liệu cũ, xóa lỗi (#10 – #12, #58, #63, #64) |
| Mật khẩu mới | Không sửa → giữ cũ; xóa trống / < 11 → FC_41; 11 – 30, chặn gõ quá 30; cắt khoảng trắng; không trùng mật khẩu hiện tại; không có ô nhập lại; nút ẩn / hiện; trang xem chấm tượng trưng (#18, #21 – #24, #26, #55, #56) |
| Xác nhận Mật khẩu cũ | Chỉ khi đổi Mật khẩu mới: bấm cập nhật → popup ô "Mật khẩu cũ" + xác nhận; sai → lỗi, không lưu, không khóa; Hủy / đóng → ở lại form, giữ dữ liệu đang nhập (#19, #20, #60 – #62); không đổi mật khẩu → lưu ngay, không popup |
| Đổi mật khẩu | Thành công → đăng xuất → `/dang-nhap`, đăng nhập lại bằng mật khẩu mới (#25, #57) |
| Họ / Tên | Trống / chỉ khoảng trắng FC_05; chữ số: Họ FC_38, Tên FC_39; ký tự đặc biệt FC_06; cắt khoảng trắng; chặn / cắt ở 50 (#27 – #36) |
| Số điện thoại | 9 – 12 số, bắt đầu 0; trống / sai FC_07; chặn ở 12; trùng tài khoản khác → lỗi dưới ô; của mình không báo (#37 – #41) |
| Email | Trống FC_09; sai định dạng / < 5 ký tự FC_40 (quy tắc như qa-log 05 #41); chặn ở 50; trùng FC_10, phân biệt hoa / thường; của mình không báo; cắt khoảng trắng (#42 – #47, #59) |
| Địa chỉ | 1 – 200; trống / khoảng trắng FC_11; > 200 FC_12; cắt khoảng trắng; không xuống dòng; chữ, số, `, . / - #` hợp lệ, ký tự đặc biệt khác bị loại bỏ, không báo lỗi (#48 – #51, #65) |
| Ngoại lệ | Hết phiên → popup → `/dang-nhap`, không lưu, đăng nhập xong → quay lại form sửa `/thanh-vien?edit=true`; tài khoản bị xóa → popup, 5 giây → `/dang-nhap`, không lưu (#13, #16, #54, #66) |

**Trạng thái Q&A:** 66 câu – 65 ✅ · 1 ⤵.

Chi tiết câu hỏi và trả lời: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
|---|---|---|
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [Cập nhật thông tin cá nhân](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1634433075#gid=1634433075) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Kịch bản chính | Số TC |
|---|---|
| FUNCTION – Xem thông tin thành viên và mở form cập nhật | 5 |
| FUNCTION – Cập nhật thông tin thành công khi dữ liệu hợp lệ | 16 |
| FUNCTION – Xác nhận Mật khẩu cũ khi cập nhật thông tin | 6 |
| FUNCTION – Cập nhật thông tin thất bại khi dữ liệu không hợp lệ | 14 |
| FUNCTION – Hủy bỏ cập nhật thông tin | 1 |
| FUNCTION – Xử lý hết phiên và tài khoản bị xóa khi đang cập nhật | 2 |
| VALIDATION – Kiểm tra ô Họ | 6 |
| VALIDATION – Kiểm tra ô Tên | 6 |
| VALIDATION – Kiểm tra ô Số điện thoại | 7 |
| VALIDATION – Kiểm tra ô Email | 8 |
| VALIDATION – Kiểm tra ô Địa chỉ | 6 |
| VALIDATION – Kiểm tra ô Mật khẩu mới | 7 |
| VALIDATION – Kiểm tra thời điểm hiển thị lỗi | 1 |
| UI – Giao diện mặc định | 6 |
| UI – Behavior | 9 |
| UI – Responsive | 2 |
| PHÂN QUYỀN – Truy cập trang thông tin thành viên theo từng tác nhân | 7 |
| ẢNH HƯỞNG – Chức năng liên quan sau khi cập nhật thông tin cá nhân | 8 |
| **Tổng** | **117** (HIGH 59 · MEDIUM 41 · LOW 17) |

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 117 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
