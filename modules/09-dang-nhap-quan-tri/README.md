# 09 – Đăng nhập quản trị (`/quan-tri/dang-nhap`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Quản trị viên nhập Tên đăng nhập và Mật khẩu để vào phân hệ Quản trị. Hệ thống đối chiếu bảng `adm`, tạo cookie `admin_token` (HttpOnly, role `admin`) rồi chuyển đến `/quan-tri/tong-quan`. Để trống → FC_14; sai thông tin → FC_15. (SRS v3 4.2.1 Đăng nhập quản trị; lỗi cố ý số 8)

- **Tác nhân:** Quản trị viên
- **Phạm vi:** trang `/quan-tri/dang-nhap`, khóa khi sai 5 lần, Đăng xuất quản trị, hết phiên, API quản trị khi không có quyền (qa-log #2, #3, #8, #33). Không test lỗi cố ý số 8 và tài khoản cài cứng (#11)
- **Chức năng liên quan:** Thống kê tổng quan (10) và các chức năng quản trị 11 – 15

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Quản trị viên. Khách vãng lai, Thành viên bị chặn vào `/quan-tri/*` (chuyển về `/quan-tri/dang-nhap`) · Dev phụ trách: không theo dõi | SRS ma trận quyền · qa-log #1 |
| What | Đăng nhập quản trị; đầu vào: `ten_dn`, `mat_khau`; đầu ra: cookie `admin_token`, chuyển `/quan-tri/tong-quan`; lỗi FC_14, FC_15; dữ liệu test: tài khoản quản trị, tài khoản Thành viên | SRS v3 4.2.1 |
| Where | Web Chrome desktop – https://training-web-flower-sale.vercel.app/quan-tri/dang-nhap; tablet 768px, mobile 375px | docs/test-plan.md |
| When | Build test / go-live: không theo dõi | qa-log #1 |
| Why | Cửa vào của toàn bộ phân hệ Quản trị (10 – 15) → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW | SRS, docs/test-plan.md |
| How | Nhập form, kiểm tra thông báo, URL sau đăng nhập, cookie (DevTools → Application); query `SELECT ma_adm, ten_dn FROM adm WHERE ten_dn = '<ten_dn>';` | SRS v3 4.2.1, bảng `adm` |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Luồng | Bấm "Đăng nhập" → `POST /api/admin/login` → đối chiếu bảng `adm` (Bcrypt) → cookie `admin_token` (HttpOnly, role `admin`) → `/quan-tri/tong-quan` (SRS v3 4.2.1) |
| Trường bắt buộc | Tên đăng nhập, Mật khẩu; kiểm tra khi bấm gửi (SRS v3 4.2.1) |
| Để trống / chỉ khoảng trắng | FC_14 "Vui lòng nhập đầy đủ thông tin" dưới ô trống (SRS v3 4.2.1; #9, #18, #23) |
| Sai thông tin | FC_15 "Tên đăng nhập hoặc mật khẩu không đúng" trên form, xóa 2 ô (#10, #19, #24); tài khoản Thành viên cũng FC_15 (#7) |
| Hai ô nhập | Cắt khoảng trắng đầu / cuối, phân biệt hoa / thường (#16, #17, #21, #22) |
| Độ dài | Tên đăng nhập tối đa 50, chặn gõ và dán quá 50; Mật khẩu không giới hạn (#15, #20, #27) |
| Khóa | FC_15 kèm số lần sai (x/5); sai 5 lần → popup khóa 15 phút (#8, #28). Đăng nhập đúng → bộ đếm về 0; đếm theo tài khoản, cả tên không tồn tại và để trống Mật khẩu (#29 – #31); để trống Tên đăng nhập không tính (#35) |
| Phiên | 30 ngày tính từ lần đăng nhập, không gia hạn (#3, #36); hết phiên → `/quan-tri/dang-nhap` (SRS v3 4.2.2) |
| Chuyển trang | Đăng nhập xong luôn về `/quan-tri/tong-quan`; đã đăng nhập mở trang đăng nhập → `/quan-tri/tong-quan` (#4, #5) |
| Chưa đăng nhập quản trị | Mở `/quan-tri/*` → `/quan-tri/dang-nhap` (SRS ma trận quyền); không hiện menu, thống kê, tên quản trị viên (#12) |
| Thành viên mở trang đăng nhập quản trị | Hiện form (#6) |
| Đăng xuất | Nút ở cuối sidebar, có hộp thoại xác nhận → `/quan-tri/dang-nhap` (#2, #26) |
| Phiên quản trị / Thành viên | Lấy theo lần đăng nhập cuối: đăng nhập quản trị thì Thành viên bị đăng xuất (#32), và ngược lại – đăng nhập Thành viên bằng ô đăng nhập ở trang chủ, cố ý cho phép (#34, #37) |
| API quản trị | Không có `admin_token` → 401 (#33) |
| Giao diện | Nhãn, gợi ý, nút theo SRS (#13); có nút hiện / ẩn mật khẩu (#25) |
| Quản trị viên mở `/dang-ky`, `/dang-nhap` | Popup, về trang chủ `/` (qa-log 05 #60, qa-log 06 #10) |
| Tài khoản quản trị nhập ở `/dang-nhap` | FC_15 (qa-log 06 #23) |
| Phiên quản trị hết hạn khi đang nhập liệu | Chuyển về trang đăng nhập, mất dữ liệu đã nhập (qa-log 12 #41) |

**Trạng thái Q&A:** 37 câu – 37 ✅. Chi tiết: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
| --- | --- | --- |
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [09 Đăng nhập quản trị](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1299121613#gid=1299121613) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Kịch bản chính | Số TC |
|---|---|
| FUNCTION – Vào màn hình Đăng nhập quản trị | 2 |
| FUNCTION – Đăng nhập quản trị thành công | 4 |
| FUNCTION – Đăng nhập thất bại khi thiếu thông tin | 3 |
| FUNCTION – Đăng nhập thất bại khi sai thông tin | 6 |
| FUNCTION – Khóa tài khoản 15 phút khi đăng nhập sai 5 lần | 10 |
| FUNCTION – Đăng xuất quản trị | 3 |
| FUNCTION – Hết phiên quản trị | 3 |
| VALIDATION – Tên đăng nhập · Mật khẩu | 7 · 5 |
| UI – Giao diện mặc định · Behavior · Responsive | 6 · 11 · 2 |
| PHÂN QUYỀN – Truy cập trang quản trị và trang đăng nhập quản trị theo từng tác nhân | 8 |
| ẢNH HƯỞNG – Chức năng liên quan sau khi đăng nhập / đăng xuất quản trị | 8 |
| **Tổng** | **78** (HIGH 47 · MEDIUM 12 · LOW 19) |

Test Design sinh cùng nguồn với Test Case (1 node ↔ 1 TC, ID ghi trong node). Mật khẩu chỉ ghi theo vai trò, không ghi giá trị. Dự kiến Failed khi thực thi: nhãn / tên nút khác SRS (#13), trang đăng nhập hiện menu và tên quản trị viên khi chưa đăng nhập (#12).

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 78 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
