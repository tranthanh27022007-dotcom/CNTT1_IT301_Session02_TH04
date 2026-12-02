# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

Mỗi nhân viên là `[mã, họ tên, doanh số tháng]`; doanh số và ngưỡng KPI được nhập dưới dạng chuỗi số nguyên dương.

| Chức năng | Input | Output thường | Bẫy và xử lý |
|---|---|---|---|
| 1. Xem bảng | Lựa chọn `1` xem thứ tự gốc hoặc `2` xem xếp hạng | In từng nhân viên, có số thứ tự và định dạng `MÃ \| Tên \| n triệu`. Xếp hạng giảm dần, hòa điểm giữ thứ tự bảng. | Bảng rỗng: `Chưa có nhân viên nào.`; chọn menu phụ khác: `Lựa chọn không hợp lệ.` |
| 2. Cập nhật | Chọn cộng doanh số hoặc xóa, rồi nhập mã; thao tác cộng nhận thêm doanh số | Cộng: `Đã cập nhật: <nhân viên đã cập nhật>`. Xóa: `Đã xóa <mã> - <tên>. Còn <n> nhân viên.` | Mã không tồn tại: `Lỗi: Không có nhân viên <MÃ>`; doanh số sai (rỗng, chữ, 0, âm, thập phân): `Lỗi: Doanh số phải là số nguyên dương`. Bảng giữ nguyên khi lỗi. Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 3. Cao nhất / thấp nhất | Không cần input | In `Cao nhất: ...` và `Thấp nhất: ...`; nếu hòa, lấy nhân viên xuất hiện trước trong bảng. | Bảng rỗng: `Chưa có nhân viên nào.` |
| 4. Thống kê | Chọn đếm KPI và nhập ngưỡng, hoặc chọn trung bình | KPI: `Đạt KPI <ngưỡng> triệu: <đạt>/<tổng> nhân viên.` (đạt nếu doanh số `>=` ngưỡng). Trung bình in một chữ số thập phân, dùng dấu phẩy, ví dụ `Doanh số trung bình: 104,0 triệu.` | Ngưỡng sai: `Lỗi: Ngưỡng KPI phải là số nguyên dương`; bảng rỗng: `Chưa có nhân viên nào.`; menu phụ sai: `Lựa chọn không hợp lệ.` |
| Menu chính | Chuỗi lựa chọn `1`–`5` | Gọi chức năng; `5` in `Đã chốt bảng doanh số. Tạm biệt!` và thoát. | Lựa chọn khác, kể cả rỗng/chữ: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại. |

Mã được bỏ khoảng trắng hai đầu và so sánh không phân biệt hoa thường; mã trong bảng mẫu được giữ nguyên. Các thao tác nghiệp vụ chỉ nhận tham số và trả dữ liệu hoặc báo `ValueError`, không đọc/in trực tiếp.

## 2. Luồng chương trình

1. Tạo bản sao bảng mẫu rồi lặp menu chính đến khi người dùng chọn thoát.
2. Khi xem bảng, nếu rỗng in thông báo; nếu không, chọn in bảng gốc hoặc một bản xếp hạng mới.
3. Khi cập nhật, chuẩn hóa và tìm mã. Chỉ cộng sau khi doanh số hợp lệ; chỉ xóa khi tìm thấy nhân viên. Lỗi được in ở menu và quay lại vòng lặp chính, không kết thúc chương trình.
4. Khi tìm cao nhất/thấp nhất, nếu rỗng in thông báo; nếu không, quét bảng một lượt và chỉ thay người đang giữ kết quả khi gặp doanh số lớn hơn/nhỏ hơn nghiêm ngặt để giữ người đầu tiên khi hòa.
5. Khi thống kê, nếu bảng rỗng in thông báo. Nếu đếm KPI thì kiểm tra ngưỡng trước khi đếm; nếu tính trung bình thì định dạng một chữ số thập phân và đổi dấu chấm thành dấu phẩy.
6. Lựa chọn sai ở menu phụ kết thúc thao tác hiện tại; lựa chọn sai ở menu chính in lỗi rồi tiếp tục hỏi.

## 3. Xếp hạng: `sort()` hay `sorted()`

`list.sort()` sắp xếp ngay trên danh sách, thay đổi thứ tự bảng gốc và có bộ nhớ phụ tạm thời tối đa `O(n)` trong trường hợp xấu. `sorted(staff, key=...)` trả về danh sách mới, không đổi bảng gốc, cũng cần `O(n)` bộ nhớ để tạo danh sách kết quả. Cả hai ổn định nên các nhân viên bằng doanh số giữ thứ tự tương đối.

Chọn `sorted()` vì thứ tự bảng gốc phải được bảo toàn. Hàm `ranking` sắp xếp giảm dần; tính ổn định bảo đảm NV02 đứng trước NV04 khi bằng doanh số.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---:|---:|
| Một lượt duyệt, lưu hai tham chiếu tốt nhất/tệ nhất | `O(n)` | `O(1)` |
| Sắp xếp rồi lấy đầu/cuối | `O(n log n)` | `O(n)` nếu cần tạo bản sao để không đổi bảng gốc |

Một lượt duyệt vừa tìm được cả hai kết quả, không sắp xếp và không tạo danh sách phụ. Với bảng lớn, cách này nhanh hơn sắp xếp; cập nhật kết quả bằng so sánh nghiêm ngặt cũng bảo đảm khi bằng điểm sẽ giữ nhân viên đứng trước.
