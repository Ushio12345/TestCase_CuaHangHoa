# Q&A – Quản lý loại hoa (`/quan-tri/loai-hoa`)

Câu hỏi làm rõ yêu cầu gửi BA/PO trong quá trình phân tích SRS và câu trả lời đã nhận. Các câu trả lời này là căn cứ cho Expected Result trong Test Design và Test Case.

**Trạng thái:** ✅ Đã confirm · ❓ Cần xác nhận thêm

<!-- Số # chỉ tăng, không chèn giữa, không đánh lại. Câu mới thêm ở cuối (mục "Bổ sung …" nếu cần). -->

> Nguồn: SRS v3 – Thêm loại hoa mới, Sửa loại hoa, Xóa loại hoa (kèm ảnh màn hình), ma trận phân quyền, bảng `loai_hoa`, Danh sách thông báo.
> BA/PO (11/12) đồng ý toàn bộ đề xuất của QA cho #2 – #36, sau đó trả lời #37 – #40.

## A. Chung

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 1 | Dev phụ trách chức năng Quản lý loại hoa là ai? Ngày có build test và ngày go-live? | BA/PO (02/12, qa-log 05 #1): không theo dõi Dev, ngày build test, go-live | ✅ |
| 2 | Nhãn, gợi ý nhập, tên nút lấy theo SRS hay theo màn hình? (srs-review #139, #140) | BA/PO (11/12): Theo **SRS** | ✅ |
| 3 | Phạm vi ảnh hưởng gồm Trang chủ & lọc hoa (02), Tìm kiếm nâng cao (03), Chi tiết sản phẩm (04), Thống kê (10), Sản phẩm hoa (12). Đúng / thiếu? | BA/PO (11/12): **Đúng** | ✅ |

## B. Danh sách loại hoa

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 4 | Mỗi thẻ loại hoa hiển thị những gì? (srs-review #143) | BA/PO (11/12): Mã `#n`, tên loại, `ID: #n`, nút sửa, nút xóa | ✅ |
| 5 | Danh sách sắp xếp theo thứ tự nào? | BA/PO (11/12): `ma_loai` **tăng dần** | ✅ |
| 6 | Danh sách có phân trang không? | BA/PO (11/12): **Không** phân trang, hiện tất cả, cuộn trang | ✅ |
| 7 | Chưa có loại hoa nào thì hiển thị gì? | BA/PO (11/12): Một **dòng báo trống** (nội dung không cố định) | ✅ |

## C. Thêm loại hoa mới

### Tên loại hoa (`ten_loai`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 8 | Có cắt khoảng trắng đầu / cuối không? | BA/PO (11/12): **Có** cắt | ✅ |
| 9 | Chỉ nhập khoảng trắng → báo gì? | BA/PO (11/12): **FC_27** "Tên loại không được để trống" | ✅ |
| 10 | Độ dài tối thiểu? | BA/PO (11/12): **1** ký tự | ✅ |
| 11 | Quá 100 ký tự: chặn gõ / dán hay báo lỗi? (srs-review #142) | BA/PO (11/12): **Chặn** ở 100 ký tự | ✅ |
| 12 | Ký tự nào được phép? | BA/PO (11/12): Chữ (có dấu), số, khoảng trắng, `.` `_` `;` `-` `,` `:` `(` `)` `/` `'` | ✅ |
| 13 | Nhập ký tự không được phép hoặc emoji → xử lý thế nào? (srs-review #142) | BA/PO (11/12): Không lưu, báo **"Tên loại hoa không hợp lệ"** | ✅ |
| 14 | Trùng tên có phân biệt hoa / thường không (`hoa cưới` và `Hoa Cưới`)? (srs-review #141) | BA/PO (11/12): **Không** phân biệt → trùng, báo FC_28 | ✅ |
| 15 | Tên chỉ khác dấu (`Hoa Cuoi` và `Hoa Cưới`) có coi là trùng không? | BA/PO (11/12): **Không** trùng | ✅ |
| 16 | Thông báo lỗi hiển thị ở đâu? | BA/PO (11/12): **Dưới ô** nhập | ✅ |
| 17 | Lưu thất bại: ô có giữ giá trị vừa nhập không? | BA/PO (11/12): **Giữ** | ✅ |

### Thao tác

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 18 | Thêm thành công: thông báo dạng nào, nội dung gì? | BA/PO (11/12): Có thông báo thành công, nội dung không cố định | ✅ |
| 19 | Sau khi lưu, form đóng hay giữ mở? Loại mới hiện ở đâu? | BA/PO (11/12): Form **đóng**, loại mới hiện **cuối** danh sách | ✅ |
| 20 | Bấm "Hủy bỏ" thì sao? Mở lại form còn dữ liệu cũ không? (srs-review #139) | BA/PO (11/12): Đóng form, không lưu; mở lại ô **trống** | ✅ |
| 21 | Lỗi hệ thống (500, mất mạng) khi lưu hiển thị gì? (srs-review #141) | BA/PO (11/12): **FC_28** "Loại hoa này đã tồn tại hoặc lỗi hệ thống" | ✅ |

## D. Sửa loại hoa

### Tên loại hoa (`ten_loai`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 22 | Sửa thành tên trùng loại khác → có báo FC_28 không? (srs-review #39) | BA/PO (11/12): **Có**, báo FC_28 | ✅ |
| 23 | Giới hạn 100 ký tự và cách xử lý khi quá giới hạn giống Thêm? (srs-review #39) | BA/PO (11/12): **Giống** Thêm (#11) | ✅ |
| 24 | Cắt khoảng trắng đầu / cuối giống Thêm? | BA/PO (11/12): **Giống** Thêm (#8, #9) | ✅ |
| 25 | Ký tự được phép và thông báo lỗi giống Thêm? | BA/PO (11/12): **Giống** Thêm (#12, #13) | ✅ |
| 26 | Giữ nguyên tên, hoặc chỉ đổi hoa / thường tên của chính loại đó rồi bấm "Cập nhật"? | BA/PO (11/12): **Thành công**, không báo trùng | ✅ |

### Thao tác

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 27 | Form sửa dạng nào, có điền sẵn tên cũ không, có những nút gì? (srs-review #144) | BA/PO (11/12): Sửa **ngay trên thẻ**, điền sẵn tên cũ, nút "Cập nhật" và "Hủy" | ✅ |
| 28 | Sửa thành công: thông báo dạng nào, nội dung gì? | BA/PO (11/12): Có thông báo thành công, nội dung không cố định | ✅ |
| 29 | Loại đã bị xóa ở tab khác rồi mới bấm "Cập nhật" → xử lý thế nào? | BA/PO (11/12): Báo lỗi, **không tạo lại** | ✅ |

## E. Xóa loại hoa

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 30 | Hộp thoại xác nhận: tên nút hủy? Esc / bấm ra ngoài có đóng hộp thoại không? (srs-review #144) | BA/PO (11/12): Nút "Xác nhận xóa" và "Hủy"; Esc / bấm ra ngoài **không** đóng | ✅ |
| 31 | Loại chỉ còn hoa **Ẩn** (chưa xóa) có xóa được không? (qa-log 12 #76 ý 2) | BA/PO (11/12): **Không**, báo "Loại đang có hoa. Không được xoá" (FC_29) | ✅ |
| 32 | Loại chỉ còn hoa **đã xóa** thì xóa được (qa-log 12 #75). `ma_loai` của các hoa đó xử lý thế nào? (srs-review #145) | BA/PO (11/12): Đặt `ma_loai = NULL` | ✅ |
| 33 | FC_29 hiển thị dạng nào? | BA/PO (11/12): Popup / thông báo, loại vẫn còn. Nội dung: **"Loại đang có hoa. Không được xoá"** (thay câu FC_29 trong SRS – srs-review #146) | ✅ |
| 34 | Xóa thành công: thông báo dạng nào, nội dung gì? | BA/PO (11/12): **"Đã xoá thành công"** | ✅ |
| 35 | Xóa loại đã bị xóa ở tab khác → xử lý thế nào? | BA/PO (11/12): Báo lỗi, tải lại danh sách | ✅ |
| 36 | Xóa loại "Hoa Chia Buồn" thì nút "Làm lại" ở form hoa (qa-log 12 #28) chọn loại nào? | BA/PO (11/12): Loại **đầu tiên** trong danh sách | ✅ |

## Bổ sung (11/12) – phát sinh khi viết Test Design

### Tên loại hoa (`ten_loai`)

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 37 | Tên có nhiều khoảng trắng liên tiếp ở giữa (`Hoa  Cưới`): giữ nguyên, gộp thành 1, hay coi là trùng `Hoa Cưới`? | BA/PO (11/12): **Giữ nguyên** khoảng trắng → lưu được, không coi là trùng `Hoa Cưới` | ✅ |

### Thao tác

| # | Câu hỏi | Trả lời | Trạng thái |
|---|---|---|---|
| 38 | Hoa đã xóa (mềm) và hoa Ẩn cùng `trang_thai = 0`. Hệ thống phân biệt bằng gì để chặn xóa loại còn hoa Ẩn (#31) nhưng cho xóa loại chỉ còn hoa đã xóa (#32)? (qa-log 12 #76; srs-review #65, #145) | BA/PO (11/12): Phân biệt bằng cột **`isDelete`**: hoa Ẩn `trang_thai = 0`, `isDelete = 0`; hoa đã xóa `isDelete = 1`. Quy tắc xóa loại: xóa hết hoa thì loại **vẫn còn**, chỉ mất khi bấm xóa loại; loại còn hoa (Hiển thị / Ẩn) → không xóa được; loại đã xóa hết hoa hoặc chưa có hoa → xóa được | ✅ |
| 39 | Lỗi hệ thống (500, mất mạng) khi bấm "Cập nhật" hiển thị gì? (#21 chỉ chốt cho Thêm) | BA/PO (11/12): Hiển thị **thông báo lỗi phù hợp** (nội dung không cố định), không cập nhật | ✅ |
| 40 | Lỗi hệ thống (500, mất mạng) khi bấm "Xác nhận xóa" hiển thị gì? | BA/PO (11/12): Hiển thị **popup** với nội dung phù hợp (không cố định), không xóa | ✅ |
