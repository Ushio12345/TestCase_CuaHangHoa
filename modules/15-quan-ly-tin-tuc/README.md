# 15 – Quản lý tin tức (`/quan-tri/tin-tuc`)

[← Về trang chính](../../README.md)

## Mô tả chức năng

Quản trị viên xem danh sách tin tức và đăng tin mới (tiêu đề, ảnh đại diện, nội dung); tin đã đăng hiển thị ở trang tin tức phía khách và trang chi tiết tin. (SRS v3 – Quản lý tin tức khuyến mãi: Đăng tin tức; danh sách và trang khách: theo ảnh màn hình trong SRS, qa-log #4, #5)

| Chức năng con | Sheet | ID |
|---|---|---|
| Danh sách tin tức | `15.1 Danh sách` | `DS_` |
| Đăng tin tức | `15.2 Đăng tin tức` | `DANG_` |
| Trang tin tức phía khách hàng (`/tin-tuc`, chi tiết tin) | `15.3 Trang khách` | `KH_` |

- **Tác nhân:** Quản trị viên (quản lý) · Khách vãng lai, Thành viên (xem tin)
- **Chức năng liên quan:** Trang chủ (02), Đăng nhập quản trị (09), Thống kê tổng quan (10) (qa-log #3)
- **Ngoài phạm vi (BA/PO 23/12, #4):** Tìm kiếm, Sửa, Xóa tin – chỉ kiểm tra ô tìm, nút "SỬA", "XÓA" có hiển thị

## Phân tích 5W1H

| Câu hỏi | Nội dung | Nguồn |
|---|---|---|
| Who | Người dùng: Quản trị viên; Khách vãng lai, Thành viên xem tin và bị chặn ở trang quản trị (về `/quan-tri/dang-nhap`; gọi `addNews`: lỗi 401); Quản trị viên không vào được trang tin tức phía khách · Dev phụ trách: không theo dõi | SRS ma trận quyền · qa-log #1, #63, #64 |
| What | Xem danh sách; đăng tin (`INSERT INTO tin_tuc`); hiển thị ở `/tin-tuc` và trang chi tiết. Dữ liệu test: tin đủ trường / không ảnh / ảnh lỗi / tiêu đề 200 ký tự / nhiều dòng; 0 / 1 / 19 / 20 / 21 / 60 / 101 tin; link ảnh các định dạng | SRS v3 · ảnh màn hình |
| Where | Web Chrome desktop – https://training-web-flower-sale.vercel.app/quan-tri/tin-tuc và `/tin-tuc`; tablet 768px, mobile 375px | docs/test-plan.md |
| When | Build test / go-live: không theo dõi | qa-log #1 |
| Why | Nội dung công khai cho khách hàng xem; đăng tin ảnh hưởng trang khách và số liệu thống kê → Function, Phân quyền, Ảnh hưởng HIGH · Validation MEDIUM · UI LOW | SRS, docs/test-plan.md |
| How | Đối chiếu màn hình với `SELECT * FROM tin_tuc ORDER BY ngay_dang DESC, ma_tt DESC`; gọi trực tiếp `addNews` bằng DevTools / Postman | SRS thiết kế CSDL, test-design.md |

## Quy tắc nghiệp vụ chính (đã confirm)

| Quy tắc | Giá trị |
|---|---|
| Nhãn, tên nút | Theo SRS: "Quản lý tin tức khuyến mãi", "Đăng tin tức", "Ảnh đại diện"; phần SRS không có theo ảnh màn hình (#2) |
| Danh sách | 4 cột STT, Mã tin tức `#ma_tt`, Tiêu đề, Thao tác; `ngay_dang` giảm dần, trùng thì `ma_tt` giảm dần; 20 tin / trang, trang giữa `< 1 ... 4 5 6 ... 10 >` (#65), ≤ 20 ẩn thanh phân trang, STT liên tục; trống → một dòng báo trống; không real time (#6 – #13) |
| Tiêu đề | Bắt buộc, 1 – 200 ký tự (chặn gõ, dán thì cắt); tự cắt khoảng trắng; ký tự đặc biệt, emoji được nhận; cho phép trùng (#14 – #18) |
| Ảnh đại diện | Không bắt buộc; **chỉ kiểm tra link, không upload file**; mọi link ảnh hợp lệ; tối đa 500 ký tự; không xem trước, không giới hạn pixel (#19 – #22, #28 – #31) |
| Link ảnh lỗi | Không phải link → không lưu, "Đường dẫn ảnh không hợp lệ"; 404 / không phải ảnh / quá 10 giây → bấm "UPLOAD" báo lỗi, không bấm mà đăng → vẫn lưu, trang khách hiện alt (#23 – #27) |
| Nội dung | Bắt buộc, không giới hạn độ dài; **lưu dạng text**, chỉ giữ chữ và xuống dòng, không giữ định dạng từ thanh công cụ (#32 – #36) |
| Báo lỗi | FC_35 "Tiêu đề và nội dung không được để trống" dưới ô bị trống, khi rời ô và khi bấm đăng; báo tất cả lỗi; giữ giá trị đã nhập (#37 – #40) |
| Đăng thành công | Có thông báo, về danh sách, tin mới ở đầu; khóa nút khi xử lý, chỉ 1 tin (#41, #42, #46) |
| Làm lại, rời form | "LÀM LẠI" xóa trắng, không hỏi; quay lại / Back trình duyệt / F5 / đóng tab khi nhập dở → popup hỏi có muốn thoát không, đồng ý → không lưu (#43 – #45, #66) |
| Lỗi hệ thống, hết phiên | Không lưu; 500 / mất mạng → thông báo lỗi, giữ dữ liệu; hết phiên → `/quan-tri/dang-nhap`; gọi `addNews` với dữ liệu sai → máy chủ chặn (#47 – #49) |
| Trang khách | Thẻ: ảnh, ngày `dd/MM/yyyy`, tiêu đề, đoạn trích 3 dòng, "ĐỌC TIẾP →"; mới nhất trước; không phân trang; ảnh trống / lỗi → alt = tiêu đề (#50 – #59) |
| Chi tiết tin | "ĐỌC TIẾP →" → `/tin-tuc/[ma_tt]`: tiêu đề, ngày đăng, ảnh, toàn bộ nội dung; không tồn tại / đã xóa / sai mã → 404 (#60 – #62) |
| Phân quyền | Không có quyền quản trị gọi `addNews` → 401 (#63); Quản trị viên mở `/tin-tuc`, chi tiết tin → popup, về trang chủ `/` (#64, nhóm Ảnh hưởng) |

**Trạng thái Q&A:** 66 câu – 66 ✅ · 0 ❓. Chi tiết: [qa-log.md](qa-log.md)

## Tài liệu

| Tài liệu | Xem online | File |
| --- | --- | --- |
| Test Design (mindmap) | [test-design.md](test-design.md) | – |
| Test Case | Google Sheets: [15.1 Danh sách](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1811785227#gid=1811785227) · [15.2 Đăng tin tức](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1930187725#gid=1930187725) · [15.3 Trang khách](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1804339692#gid=1804339692) | [test-cases.xlsx](test-cases.xlsx) |

## Thống kê Test Case

| Chức năng con | Function | Validation | UI | Phân quyền | Ảnh hưởng | Tổng |
|---|---|---|---|---|---|---|
| 15.1 Danh sách | 28 | – | 19 | 6 | 1 | 54 |
| 15.2 Đăng tin tức | 38 | 35 | 31 | 5 | 5 | 114 |
| 15.3 Trang khách | 31 | – | 19 | 5 | 5 | 60 |
| **Tổng** | **97** | **35** | **69** | **16** | **11** | **228** (HIGH 124 · MEDIUM 35 · LOW 69) |

- Test Design sinh cùng nguồn với Test Case (1 node ↔ 1 TC, ID ghi trong node); không có node `[Cần xác nhận BA/PO]`.
- TC trùng module khác vẫn viết để phủ đủ case: 09 TC_28, TC_61, TC_62, TC_69, TC_70 · 10 TC_04, TC_41, TC_77.
- Dự kiến Failed khi thực thi (10 TC): nhãn, tên nút khác SRS (DS_28, DS_29, DANG_75, DANG_77); "Số Tin Tức" hiển thị `--` (DS_53); gọi `addNews` không có quyền quản trị – lỗi cố ý số 7 (DANG_106, DANG_107); ngày đăng, thứ tự tin cùng ngày ở trang khách (KH_04, KH_14); "ĐỌC TIẾP →" không bấm được (KH_17).
- Module 02, 04 vẫn ghi Quản trị viên xem được `/`, `/hoa`, `/hoa/[id]` (srs-review #172); quy tắc #64 chỉ áp dụng cho trang tin tức.

## Kết quả thực thi

| Lần chạy | Ngày | Pass | Fail | Untested | Ghi chú |
|---|---|---|---|---|---|
| R1 | – | – | – | 228 | Chưa thực thi |

## Bug phát hiện

| Bug ID | Tiêu đề | Mức độ | TC liên quan |
|---|---|---|---|
| – | – | – | – |
