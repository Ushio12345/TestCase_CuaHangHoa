# 🌸 Floral Charm – Manual Testing Portfolio

> Dự án thực hành kiểm thử phần mềm thủ công trên hệ thống bán hoa trực tuyến **Floral Charm**: phân tích SRS, đặt câu hỏi làm rõ yêu cầu, thiết kế Test Design (mindmap), viết Test Case, thực thi và báo cáo lỗi.

![Status](https://img.shields.io/badge/status-in%20progress-yellow) ![Type](https://img.shields.io/badge/testing-manual-blue) ![Modules](https://img.shields.io/badge/modules-16%2F16%20done-green) ![Test Cases](https://img.shields.io/badge/test%20cases-2245-blue)

---

## Giới thiệu dự án

| Hạng mục           | Nội dung                                                                 |
| ------------------ | ------------------------------------------------------------------------ |
| Hệ thống           | Floral Charm – website thương mại điện tử bán hoa tươi                   |
| Phân hệ            | Khách hàng (cửa hàng) · Quản trị                                         |
| Vai trò người dùng | Khách vãng lai · Thành viên · Quản trị viên                              |
| Môi trường test    | Web Chrome (desktop) – https://training-web-flower-sale.vercel.app       |
| Tài liệu đầu vào   | SRS Floral Charm v3.0 (tài liệu đào tạo, không đính kèm trong repo)      |
| Vai trò của tôi    | Manual QA – thực hiện toàn bộ quy trình từ phân tích yêu cầu đến báo cáo |

> Đây là ứng dụng phục vụ đào tạo kiểm thử, được cài sẵn một số lỗi có chủ đích.

---

## Kỹ năng thể hiện

- **Phân tích yêu cầu:** đọc SRS, phát hiện điểm mâu thuẫn / thiếu, lập danh sách câu hỏi Q&A gửi BA/PO
- **Test Design:** mindmap theo nhóm Function · Validation · UI · Phân quyền · Ảnh hưởng (XMind / Markdown)
- **Kỹ thuật thiết kế test:** Equivalence Partitioning, Boundary Value Analysis, State Transition, Decision Table, Error Guessing
- **Viết Test Case:** Pre-conditions, Test Steps, Test Data, Expected Result theo từng step, Priority
- **Kiểm tra dữ liệu:** câu lệnh SQL (PostgreSQL) verify dữ liệu sau thao tác
- **Bug Report:** mô tả lỗi, bước tái hiện, mức độ nghiêm trọng, bằng chứng

---

## 📊 Tiến độ theo chức năng

**Chú thích:** ✅ Hoàn thành · 🟡 Đang làm · ⬜ Chưa bắt đầu

### Phân hệ Khách hàng

| #   | Chức năng                                               | Test Design                                   | Test Case                                                                                                                             | Số TC | Trạng thái |
| --- | ------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ----- | ---------- |
| 01  | [Giỏ hàng](modules/01-gio-hang/README.md) (`/gio-hang`) | [Mindmap](modules/01-gio-hang/test-design.md) | [Google Sheets](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1998051205#gid=1998051205) · [Excel](modules/01-gio-hang/test-cases.xlsx) | 112   | ✅         |
| 02  | [Xem trang chủ & lọc hoa](modules/02-xem-trang-chu-loc-hoa/README.md) – Trang chủ (`/`) · Danh sách & lọc hoa (`/hoa`) | [Mindmap](modules/02-xem-trang-chu-loc-hoa/test-design.md) | Google Sheets: [02.1](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=132696980#gid=132696980) · [02.2](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=111630357#gid=111630357) · [Excel](modules/02-xem-trang-chu-loc-hoa/test-cases.xlsx) | 138   | ✅         |
| 03  | [Tìm kiếm nâng cao](modules/03-tim-kiem-nang-cao/README.md) (`/tim-kiem-nang-cao`) | [Mindmap](modules/03-tim-kiem-nang-cao/test-design.md) | [Google Sheets](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1466891570#gid=1466891570) · [Excel](modules/03-tim-kiem-nang-cao/test-cases.xlsx) | 120   | ✅         |
| 04  | [Chi tiết sản phẩm & thêm vào giỏ](modules/04-chi-tiet-san-pham-them-vao-gio/README.md) (`/hoa/[id]`) | [Mindmap](modules/04-chi-tiet-san-pham-them-vao-gio/test-design.md) | [Google Sheets](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=2132113913#gid=2132113913) · [Excel](modules/04-chi-tiet-san-pham-them-vao-gio/test-cases.xlsx) | 85    | ✅         |
| 05  | [Đăng ký tài khoản](modules/05-dang-ky-tai-khoan/README.md) (`/dang-ky`) | [Mindmap](modules/05-dang-ky-tai-khoan/test-design.md) | [Google Sheets](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1165221858#gid=1165221858) · [Excel](modules/05-dang-ky-tai-khoan/test-cases.xlsx) | 128   | ✅         |
| 06  | [Đăng nhập khách hàng](modules/06-dang-nhap-khach-hang/README.md) (`/dang-nhap`) | [Mindmap](modules/06-dang-nhap-khach-hang/test-design.md) | [Google Sheets](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1211070409#gid=1211070409) · [Excel](modules/06-dang-nhap-khach-hang/test-cases.xlsx) | 102   | ✅         |
| 07  | [Thanh toán & đặt hàng](modules/07-thanh-toan-dat-hang/README.md) (`/thanh-toan`) | [Mindmap](modules/07-thanh-toan-dat-hang/test-design.md) | [Google Sheets](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=30028786#gid=30028786) · [Excel](modules/07-thanh-toan-dat-hang/test-cases.xlsx) | 94    | ✅         |
| 08  | [Cập nhật thông tin cá nhân](modules/08-cap-nhat-thong-tin-ca-nhan/README.md) (`/thanh-vien`; SRS `/tai-khoan`) | [Mindmap](modules/08-cap-nhat-thong-tin-ca-nhan/test-design.md) | [Google Sheets](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=785162524#gid=785162524) · [Excel](modules/08-cap-nhat-thong-tin-ca-nhan/test-cases.xlsx) | 117   | ✅         |
| 16  | [Tìm kiếm sản phẩm hoa](modules/16-tim-kiem-san-pham/README.md) (`/tim-kiem`) | [Mindmap](modules/16-tim-kiem-san-pham/test-design.md) | [Google Sheets](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=117380134#gid=117380134) · [Excel](modules/16-tim-kiem-san-pham/test-cases.xlsx) | 109   | ✅         |

### Phân hệ Quản trị

| #   | Chức năng                                                                                          | Test Design                                               | Test Case                                                                                                                       | Số TC | Trạng thái |
| --- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ----- | ---------- |
| 09  | [Đăng nhập quản trị](modules/09-dang-nhap-quan-tri/README.md) (`/quan-tri/dang-nhap`) | [Mindmap](modules/09-dang-nhap-quan-tri/test-design.md) | [Google Sheets](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1299121613#gid=1299121613) · [Excel](modules/09-dang-nhap-quan-tri/test-cases.xlsx) | 78    | ✅ |
| 10  | [Thống kê tổng quan](modules/10-thong-ke-tong-quan/README.md) (`/quan-tri/tong-quan`) | [Mindmap](modules/10-thong-ke-tong-quan/test-design.md) | [Google Sheets](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1270559254#gid=1270559254) · [Excel](modules/10-thong-ke-tong-quan/test-cases.xlsx) | 77    | ✅         |
| 11  | [Quản lý loại hoa](modules/11-quan-ly-loai-hoa/README.md) (`/quan-tri/loai-hoa`) – Danh sách · Thêm · Sửa · Xóa | [Mindmap](modules/11-quan-ly-loai-hoa/test-design.md) | Google Sheets: [11.1](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1748198579#gid=1748198579) · [11.2](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=607874887#gid=607874887) · [11.3](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=403594896#gid=403594896) · [11.4](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=992192858#gid=992192858) · [Excel](modules/11-quan-ly-loai-hoa/test-cases.xlsx) | 158   | ✅         |
| 12  | [Quản lý sản phẩm hoa](modules/12-quan-ly-san-pham-hoa/README.md) (`/quan-tri/hoa`) – Danh sách · Thêm · Sửa · Xóa | [Mindmap](modules/12-quan-ly-san-pham-hoa/test-design.md) | Google Sheets: [12.1](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=2079526398#gid=2079526398) · [12.2](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1628022735#gid=1628022735) · [12.3](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1491028095#gid=1491028095) · [12.4](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1556299824#gid=1556299824) · [Excel](modules/12-quan-ly-san-pham-hoa/test-cases.xlsx) | 295   | ✅         |
| 13  | [Quản lý đơn đặt hàng](modules/13-quan-ly-don-dat-hang/README.md) (`/quan-tri/don-hang`) – Danh sách · Xác nhận giao · Xóa · Chi tiết | [Mindmap](modules/13-quan-ly-don-dat-hang/test-design.md) | Google Sheets: [13.1](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=369879460#gid=369879460) · [13.2](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=987881464#gid=987881464) · [13.3](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1422109148#gid=1422109148) · [13.4](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=32952702#gid=32952702) · [Excel](modules/13-quan-ly-don-dat-hang/test-cases.xlsx) | 192   | ✅         |
| 14  | [Quản lý thành viên](modules/14-quan-ly-thanh-vien/README.md) (`/quan-tri/thanh-vien`) – Danh sách · Tìm kiếm · Xem chi tiết · Xóa | [Mindmap](modules/14-quan-ly-thanh-vien/test-design.md) | Google Sheets: [14.1](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=566829866#gid=566829866) · [14.2](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1180608973#gid=1180608973) · [14.3](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1222428504#gid=1222428504) · [14.4](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=143095201#gid=143095201) · [Excel](modules/14-quan-ly-thanh-vien/test-cases.xlsx) | 212   | ✅         |
| 15  | [Quản lý tin tức](modules/15-quan-ly-tin-tuc/README.md) (`/quan-tri/tin-tuc`) – Danh sách · Đăng tin tức · Trang khách (`/tin-tuc`) | [Mindmap](modules/15-quan-ly-tin-tuc/test-design.md) | Google Sheets: [15.1](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1811785227#gid=1811785227) · [15.2](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1930187725#gid=1930187725) · [15.3](https://docs.google.com/spreadsheets/d/1KgZI0jVNESa4P1WYLJnznRT4CGR7Mzlww-tiGYN7k_E/edit?gid=1804339692#gid=1804339692) · [Excel](modules/15-quan-ly-tin-tuc/test-cases.xlsx) | 228   | ✅         |

---

## Quy trình làm việc

```
SRS  →  Phân tích & Q&A với BA/PO  →  Test Design (mindmap: XMind / Markdown)  →  Test Case (Excel)  →  Thực thi  →  Bug Report
```

1. **Phân tích SRS:** xác định luồng nghiệp vụ, quy tắc dữ liệu, phân quyền, điểm chưa rõ
2. **Q&A:** ghi nhận câu hỏi và câu trả lời đã confirm → làm căn cứ cho Expected Result
3. **Test Design:** mindmap phân cấp, bao phủ Positive / Negative / Boundary / Exception
4. **Test Case:** triển khai từ mindmap, gom theo kịch bản chính, gán Priority
5. **Thực thi & báo cáo:** ghi Actual Result, Pass/Fail, liên kết Bug ID

---

## Tài liệu chung

- [Test Plan](docs/test-plan.md) – phạm vi, phương pháp, môi trường, tiêu chí
- [SRS Review](docs/srs-review.md) – các điểm mâu thuẫn / thiếu phát hiện trong SRS
- [Bug List](bug-reports/bug-list.xlsx) – danh sách lỗi phát hiện
- [Test Summary](reports/test-summary.xlsx) – dashboard tổng hợp kết quả toàn dự án (tự lấy số từ tab từng chức năng qua cột "Sheet nguồn"; dùng trên Google Sheets / Excel Online)

---

## Cấu trúc repository

```
floral-charm-qa/
├── README.md
├── docs/
│   ├── test-plan.md            # Phạm vi, môi trường, tiêu chí bắt đầu/kết thúc
│   └── srs-review.md           # Các điểm mâu thuẫn / thiếu phát hiện trong SRS
├── modules/
│   ├── 01-gio-hang/
│   │   ├── README.md           # Tóm tắt chức năng, quy tắc đã confirm, kết quả
│   │   ├── qa-log.md           # Câu hỏi & câu trả lời BA/PO
│   │   ├── test-design.xmind   # File gốc (riêng 01 còn giữ XMind)
│   │   ├── test-design.md      # Outline dạng text
│   │   └── test-cases.xlsx     # Bản tải về (bản xem online: Google Sheets)
│   ├── 02-xem-trang-chu-loc-hoa/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 03-tim-kiem-nang-cao/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 04-chi-tiet-san-pham-them-vao-gio/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 05-dang-ky-tai-khoan/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 06-dang-nhap-khach-hang/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 07-thanh-toan-dat-hang/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 08-cap-nhat-thong-tin-ca-nhan/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 09-dang-nhap-quan-tri/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 10-thong-ke-tong-quan/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 11-quan-ly-loai-hoa/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 12-quan-ly-san-pham-hoa/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md      # Mindmap dạng text (module mới chỉ dùng file này)
│   │   └── test-cases.xlsx
│   ├── 13-quan-ly-don-dat-hang/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 14-quan-ly-thanh-vien/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   ├── 15-quan-ly-tin-tuc/
│   │   ├── README.md
│   │   ├── qa-log.md
│   │   ├── test-design.md
│   │   └── test-cases.xlsx
│   └── 16-tim-kiem-san-pham/
│       ├── README.md
│       ├── qa-log.md
│       ├── test-design.md
│       └── test-cases.xlsx
├── bug-reports/
│   └── bug-list.xlsx
└── reports/
    └── test-summary.xlsx       # Dashboard tổng hợp toàn dự án
```

---

## Tổng hợp kết quả

| Chỉ số            | Giá trị                                                             |
| ----------------- | ------------------------------------------------------------------- |
| Module            | 16 hoàn thành / 16                                                   |
| Tổng số Test Case | 2245 (01: 112 · 02: 138 · 03: 120 · 04: 85 · 05: 128 · 06: 102 · 07: 94 · 08: 117 · 09: 78 · 10: 77 · 11: 158 · 12: 295 · 13: 192 · 14: 212 · 15: 228 · 16: 109) |
| Theo Priority     | HIGH 1279 · MEDIUM 433 · LOW 533 (01: 70 / 19 / 23 · 02: 92 / 11 / 35 · 03: 62 / 38 / 20 · 04: 51 / 16 / 18 · 05: 52 / 59 / 17 · 06: 67 / 17 / 18 · 07: 51 / 23 / 20 · 08: 59 / 41 / 17 · 09: 47 / 12 / 19 · 10: 61 / 0 / 16 · 11: 80 / 29 / 49 · 12: 151 / 69 / 75 · 13: 122 / 14 / 56 · 14: 130 / 24 / 58 · 15: 124 / 35 / 69 · 16: 60 / 26 / 23) |
| Câu hỏi Q&A       | 802 (01: 33 – 33 ✅ · 02: 48 – 48 ✅ · 03: 51 – 47 ✅ · 4 ⤵ · 04: 39 – 37 ✅ · 2 ⤵ · 05: 64 – 64 ✅ · 06: 53 – 51 ✅ · 2 ⤵ · 07: 42 – 42 ✅ · 08: 66 – 65 ✅ · 1 ⤵ · 09: 37 – 37 ✅ · 10: 24 – 24 ✅ · 11: 40 – 40 ✅ · 12: 101 – 101 ✅ · 13: 52 – 52 ✅ · 14: 54 – 54 ✅ · 15: 66 – 66 ✅ · 16: 32 – 32 ✅) |
| Điểm SRS review   | 196 ([SRS Review](docs/srs-review.md))                               |
| Đã thực thi       | –                                                                   |
| Pass / Fail       | – / –                                                               |
| Số bug phát hiện  | –                                                                   |

_(Cập nhật sau mỗi đợt chạy test)_

---

## Công cụ

XMind · Microsoft Excel / Google Sheets · Chrome DevTools · Postman

---

## 👤 Tác giả

**[Huynh Thi Que Anh]** – Manual Tester
📧 [anhqueht1100@gmail.com]
