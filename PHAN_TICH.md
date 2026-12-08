# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem danh sách) | Không cần nhập thêm | In từng đơn `<i>. <MÃ> \| <TRẠNG THÁI> \| <tiền>` và `Tổng: <n> đơn` | Danh sách rỗng `[]`: in `Chưa có đơn nào.` |
| 2 (Nhận đơn) | - Mã đơn: `str` (`PC` + 4 chữ số, không phân biệt hoa/thường)<br>- Số tiền: `str` chuyển thành `int` dương | Thêm `[MÃ, "MOI", tiền]` vào cuối danh sách và in `Đã nhận đơn <MÃ> (<tiền>).` | - Mã sai dạng (`PC12`, `AB1001`, `""`): `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`<br>- Tiền `<= 0` hoặc không phải số nguyên: `Lỗi: Số tiền phải là số nguyên dương` |
| 3 (Hủy đơn) | Mã đơn: `str` (gõ thường/thừa khoảng trắng được) | Chuyển mọi đơn `"MOI"` trùng mã sang `"HUY"` và in `Đã hủy <k> đơn.` | Mã không có hoặc toàn bộ đã `"HUY"`: `Lỗi: Không có đơn <MÃ> đang chờ` |
| 4 (Dọn danh sách) | Thao tác: `str` (`"1"`, `"2"`, `"3"`) | - `1`: `Đã bỏ <k> đơn hủy. Còn <n> đơn.`<br>- `2`: `Đã gộp <k> đơn trùng. Còn <n> đơn.`<br>- `3`: `Đã đảo thứ tự danh sách.` | - Danh sách rỗng hoặc 1 đơn: không lỗi (`0` đơn bỏ, đảo 1 đơn giữ nguyên)<br>- Trùng không liền nhau (`A, B, A`): không gộp gì<br>- 200.000 đơn: xong trong 2 giây<br>- Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 5 & Menu chính | Lựa chọn: `str` (`"1"`..`"5"`) | Chọn `5`: `Đã chốt danh sách đơn. Tạm biệt!` và thoát | Menu chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
1. Khởi tạo orders = make_orders() (bản sao 9 đơn mẫu).
2. Lặp vô hạn:
   a. Gọi show_menu() in menu chính (1..5).
   b. Đọc lựa chọn choice.
   c. choice == "1": gọi show_orders(orders).
   d. choice == "2": đọc mã và tiền, gọi add_order(...) trong try/except ValueError.
   e. choice == "3": đọc mã, gọi cancel_order(...) trong try/except ValueError.
   f. choice == "4": gọi clean_menu(orders) in menu phụ (1: drop_cancelled, 2: merge_duplicates, 3: reverse_in_place, khác: báo không hợp lệ).
   g. choice == "5": in "Đã chốt danh sách đơn. Tạm biệt!" và thoát vòng lặp.
   h. Khác: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Chạy tay compact

Với 9 đơn mẫu ban đầu:
`[PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI), PC1005(MOI), PC1005(MOI), PC1006(MOI)]`

*(Ký hiệu trạng thái trong bảng: đơn có `(H)` là `"HUY"`, còn lại là `"MOI"`.)*

| Chỉ số đọc | Chỉ số ghi (sau bước) | Danh sách mã sau bước | Số lần gán (tích lũy) |
|---|---|---|---|
| `0` (`PC1001`) | `1` | `[PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `0` (`read == write`) |
| `1` (`PC1002(H)`) | `1` | `[PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `0` |
| `2` (`PC1003`) | `2` | `[PC1001, PC1003, PC1002(H), PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `2` (đổi `1 <-> 2`) |
| `3` (`PC1003`) | `3` | `[PC1001, PC1003, PC1003, PC1002(H), PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `4` (đổi `2 <-> 3`) |
| `4` (`PC1004(H)`) | `3` | `[PC1001, PC1003, PC1003, PC1002(H), PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `4` |
| `5` (`PC1005`) | `4` | `[PC1001, PC1003, PC1003, PC1005, PC1004(H), PC1002(H), PC1005, PC1005, PC1006]` | `6` (đổi `3 <-> 5`) |
| `6` (`PC1005`) | `5` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1002(H), PC1004(H), PC1005, PC1006]` | `8` (đổi `4 <-> 6`) |
| `7` (`PC1005`) | `6` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004(H), PC1002(H), PC1006]` | `10` (đổi `5 <-> 7`) |
| `8` (`PC1006`) | `7` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002(H), PC1004(H)]` | `12` (đổi `6 <-> 8`) |

Kết quả trả về: `(7, 12)` (7 đơn `"MOI"` giữ đúng thứ tự ở đầu, 2 đơn `"HUY"` nằm ở cuối, tổng `12` lần gán).

## 4. remove trong vòng lặp và dồn tại chỗ

Giả sử danh sách có `n` đơn, trong đó có `n / 2` đơn `"HUY"` nằm xen kẽ:

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` trong vòng lặp | Mỗi lần xóa ở giữa phải dịch toàn bộ phần sau sang trái ($\approx \frac{n^2}{8}$ lượt dịch, chưa kể tìm tuyến tính và lỗi nhảy cóc phần tử) | $O(n^2)$ |
| Dồn tại chỗ (`compact` + `del`) | Mỗi phần tử `"MOI"` hoán đổi/ghi tối đa 1 lần ($\le 2n$ phép gán, không có vòng dịch dây chuyền) | $O(n)$ |

**Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?**
- Lệnh `del orders[k:]` chỉ xóa đoạn liên tiếp ở **tận cùng bên phải** (từ chỉ số `k` đến `n - 1`). Không có phần tử nào đứng sau cần phải dịch sang trái; Python chỉ giải phóng tham chiếu của `n - k` phần tử đuôi và cập nhật kích thước `list` xuống `k` đúng **1 lần duy nhất** với chi phí $O(n - k) \le O(n)$, giúp toàn bộ `drop_cancelled` đạt $O(n)$ thời gian và $O(1)$ bộ nhớ phụ.
