# 06 – Đăng nhập khách hàng (`/dang-nhap`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Khách hàng đã có tài khoản nhập Tên đăng nhập, Mật khẩu để đăng nhập phân hệ Khách hàng; đăng nhập thành công thì hệ thống lưu mã xác thực vào cookie và chuyển về trang chủ hoặc trang đang xem trước đó. (SRS v3 – 4.1.7 Đăng nhập khách hàng; Phụ lục: FC_14, FC_15, lỗi cố ý số 3 và số 8)

- **Tác nhân:** Khách vãng lai đã có tài khoản (SRS v3 4.1.7); Thành viên đã đăng nhập → chuyển về `/`, Quản trị viên → popup, về trang chủ `/` (qa-log #9, #10)
- **Chức năng liên quan:** Đăng ký tài khoản (05), Thanh toán và đặt hàng (07) (SRS v3 4.1.7); ảnh hưởng: Giỏ hàng (01), khung tài khoản trang khách (02), Thanh toán (07), Cập nhật thông tin cá nhân (08), Quản lý thành viên (14) (qa-log #13)
- **Phạm vi:** trang `/dang-nhap`, ô đăng nhập ở khung Thành viên (`/`, `/hoa`), 👤 trên header, Quên mật khẩu, Đăng xuất (`/thanh-vien` và khung tài khoản), khóa tài khoản khi sai 5 lần (qa-log #2 – #4, #7, #8). Không test lỗi cố ý số 8 (#12)

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Khách vãng lai có tài khoản Thành viên; Thành viên đã đăng nhập (Đăng xuất). Thành viên đã đăng nhập mở `/dang-nhap` → `/`; Quản trị viên → popup, về trang chủ `/`; tài khoản quản trị (bảng `adm`) nhập ở `/dang-nhap` → FC_15 · Dev phụ trách: không theo dõi | SRS v3 ma trận quyền "Đăng nhập thành viên" · qa-log #1, #9, #10, #23 |
| What | Đăng nhập; đầu vào: Tên đăng nhập, Mật khẩu (bắt buộc, kiểm tra khi bấm "Đăng nhập"); đầu ra: JWT `{id, ten_dn, role: 'customer'}` trong cookie `token` (HttpOnly) và cookie `session_expiry` (30 ngày), chuyển về trang trước (`/thanh-vien`, `/hoa/[id]`, `/gio-hang`; bị chuyển từ `/thanh-toan` → `/gio-hang`) hoặc trang chủ (mở `/dang-nhap` trực tiếp), khung tài khoản "Chào, <tên>!", "Quản lý tài khoản", "Đăng xuất"; lỗi: trống → FC_14 "Vui lòng nhập đầy đủ thông tin", sai → 401, FC_15 "Tên đăng nhập hoặc mật khẩu không đúng" (alert trên form, đếm số lần sai), sai 5 lần → popup khóa 15 phút; dữ liệu test: Thành viên đăng ký mới, Thành viên để test khóa, Thành viên bị Quản trị viên xóa, tài khoản quản trị | SRS v3 4.1.7, Phụ lục · qa-log 02 #15 · qa-log #4 – #8 |
| Where | Web; Chrome desktop – https://training-web-flower-sale.vercel.app/dang-nhap; tablet 768px, mobile 375px (DevTools) | docs/test-plan.md |
| When | Có build test, go-live: không theo dõi | qa-log #1 |
| Why | Điều kiện bắt buộc của Thanh toán, Tài khoản; quyết định giỏ hàng theo tài khoản → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW | SRS v3 4.1.7 · docs/test-plan.md |
| How | Nhập form → bấm "Đăng nhập" → kiểm tra thông báo, URL sau đăng nhập, cookie `token` / `session_expiry` (DevTools → Application → Cookies; `token` có HttpOnly), khung tài khoản; chuẩn bị dữ liệu: `SELECT ma_kh, ten_dn, mat_khau FROM khach_hang WHERE ten_dn = '<ten_dn>';` | SRS v3 4.1.7 B3 – B5 · test-design.md |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Luồng | Bấm "Đăng nhập" → `POST /api/auth/login` → tìm `khach_hang`, đối chiếu mật khẩu → JWT `{id, ten_dn, role: 'customer'}` vào cookie `token` (HttpOnly) + `session_expiry` → chuyển trang (SRS v3 4.1.7 B2 – B5) |
| Trường bắt buộc | Tên đăng nhập, Mật khẩu; kiểm tra khi bấm "Đăng nhập" (SRS v3 4.1.7) |
| Thông báo | Thiếu Tên đăng nhập / Mật khẩu → FC_14 "Vui lòng nhập đầy đủ thông tin"; sai → 401, FC_15 "Tên đăng nhập hoặc mật khẩu không đúng" (SRS v3 4.1.7) |
| Phân quyền | Thành viên đã đăng nhập mở `/dang-nhap` → `/`; Quản trị viên → popup, về trang chủ `/` (#9, #10; qa-log 05 #59, #60) |
| Chuyển trang sau đăng nhập | Bị chuyển sang đăng nhập từ `/thanh-vien` (SRS `/tai-khoan`), `/hoa/[id]` → quay lại trang đó; bị chuyển từ `/thanh-toan` → `/gio-hang`; đang ở `/gio-hang` → ở lại; mở `/dang-nhap` trực tiếp → `/` (#5; qa-log 01 #18; qa-log 07 #36). App luôn về `/` → đối chiếu lỗi cố ý số 3 |
| Phiên | 30 ngày tính từ lần đăng nhập, không gia hạn (#6, #48); hết phiên: đang mở trang mà thao tác (đặt hàng, cập nhật) → popup (nội dung không cố định) → `/dang-nhap`; tải lại / mở trang cần đăng nhập → chuyển thẳng `/dang-nhap`; trang khác hiển thị như khách vãng lai (#29, #40, #49, #51) |
| Sai tài khoản / mật khẩu | Alert FC_15 trên form kèm số lần sai (VD "(1/5)"); đếm theo **tài khoản**; đăng nhập đúng → về 0; sai **5** lần → popup **khóa tạm thời 15 phút** (nội dung không cố định); sai thì **xóa cả 2 ô** (#7, #8, #30 – #32, #35; srs-review #100). Đang khóa nhập đúng vẫn khóa; khóa cả trình duyệt khác; để trống Mật khẩu (FC_14 dưới ô) và Tên đăng nhập không tồn tại cũng tính (#41 – #45); để trống Tên đăng nhập, sai độ dài FC_02 không tính (#46, #47) |
| Tên đăng nhập | 11 – 30 ký tự, ngoài khoảng cho nhập → FC_02; tự cắt khoảng trắng đầu / cuối; phân biệt hoa / thường; chỉ khoảng trắng → FC_14 (#14 – #18; qa-log 05 #17 – #19) |
| Mật khẩu | Phân biệt hoa / thường; cắt khoảng trắng đầu / cuối rồi đối chiếu; chỉ khoảng trắng → FC_14; có nút hiện / ẩn mật khẩu (#19 – #22) |
| Tài khoản quản trị ở `/dang-nhap` | FC_15 (#23) |
| Thiếu thông tin | FC_14 hiển thị dưới ô để trống (#43) |
| Đăng xuất | Nút ở khung tài khoản (trang khách và `/thanh-vien`); có hộp thoại xác nhận; xong → `/dang-nhap`, xóa cookie `token`, `session_expiry`, không còn hiển thị giỏ hàng của tài khoản (#4, #26, #27) |
| Trang `/thanh-vien` | 👤 / "Quản lý tài khoản" khi đã đăng nhập → "Thông Tin Thành Viên" (Tên Tài Khoản, Mật Khẩu ••••, Họ Và Tên, Địa Chỉ, Số Điện Thoại, Email, Giới Tính), nút "Thay đổi thông tin" (thuộc 08) (#28) |
| Quên mật khẩu | Form Email, Mật khẩu cũ, Mật khẩu mới, Nhập lại mật khẩu mới; Mật khẩu mới theo quy tắc Đăng ký (11 – 30, FC_04, trim), không được trùng Mật khẩu cũ; nhập sai Mật khẩu cũ không giới hạn số lần (#50); lỗi → popup nội dung không cố định; thành công → popup → `/dang-nhap` (#24, #25, #37 – #39); đang bị khóa mà đổi mật khẩu → vẫn khóa đủ 15 phút (#53); đã đăng nhập mở `/quen-mat-khau` → Thành viên về `/`, Quản trị viên popup rồi về `/` (#52) |
| Tài khoản bị xóa khi đang đăng nhập | Đăng xuất ngay, popup (nội dung không cố định), 5 giây sau tự chuyển `/dang-nhap` (#11, #36) |
| Lỗi cố ý số 8 | Không test (#12) |

**Trạng thái Q&A:** 53 câu – 51 ✅ · 2 ⤵.

Chi tiết câu hỏi và trả lời: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
| --- | --- | --- |
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [06 Đăng nhập khách hàng](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1211070409#gid=1211070409) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Kịch bản chính | Số TC |
|---|---|
| FUNCTION – Vào màn hình Đăng nhập | 4 |
| FUNCTION – Đăng nhập thành công | 4 |
| FUNCTION – Chuyển trang sau khi đăng nhập | 4 |
| FUNCTION – Đăng nhập thất bại khi thiếu thông tin | 3 |
| FUNCTION – Đăng nhập thất bại khi sai thông tin | 5 |
| FUNCTION – Khóa tài khoản tạm thời 15 phút khi đăng nhập sai 5 lần | 12 |
| FUNCTION – Đăng xuất | 5 |
| FUNCTION – Trang Thông tin thành viên (/thanh-vien) | 2 |
| FUNCTION – Hết phiên và tài khoản bị xóa khi đang đăng nhập | 5 |
| FUNCTION – Quên mật khẩu | 11 |
| VALIDATION – Tên đăng nhập · Mật khẩu · form Quên mật khẩu | 6 · 3 · 8 |
| UI – Giao diện mặc định · Behavior · Responsive | 7 · 9 · 2 |
| PHÂN QUYỀN – Truy cập màn hình Đăng nhập theo từng tác nhân | 6 |
| ẢNH HƯỞNG – Chức năng liên quan sau khi đăng nhập / đăng xuất | 6 |
| **Tổng** | **102** (HIGH 67 · MEDIUM 17 · LOW 18) |

Test Design sinh cùng nguồn với Test Case (1 node ↔ 1 TC, ID ghi trong node). Mật khẩu chỉ ghi theo vai trò (P1, P2, "mật khẩu đúng của TV_B"), không ghi giá trị. Dự kiến Failed khi thực thi: app luôn về `/` sau đăng nhập (lỗi cố ý số 3), không có nút hiện / ẩn mật khẩu (#22).

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 102 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
