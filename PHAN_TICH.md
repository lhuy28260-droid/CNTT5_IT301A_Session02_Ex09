# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | `text`: `str` | `int` từ `0` đến `23` (vd `"20:15"` -> `20`, `" 09:05 "` -> `9`) | `None` nếu sai định dạng, ngoài khoảng (`"24:10"`, `"07:60"`, `"9:05"`, `"ab:cd"`, `""`) hoặc không phải chuỗi |
| `count_by_hour(times)` | `times`: `list[str]` | `(counts, invalid_count)` gồm list 24 `int` và số dòng lỗi (`int`) | Chuỗi thừa khoảng trắng vẫn đếm vào giờ tương ứng; chuỗi lỗi tăng `invalid_count`; list rỗng trả về 24 số `0` và `invalid_count = 0` |
| `peak_hour_message(times)` | `times`: `list[str]` | Chuỗi `"Giờ cao điểm: HH:00 - HH:59 (k đơn). Bỏ qua m dòng lỗi."` | Giờ 1 chữ số thêm `0` ở đầu (`00`, `08`); bằng nhau chọn giờ nhỏ hơn; không có đơn hợp lệ trả về `"Chưa có đơn hàng hợp lệ. Bỏ qua m dòng lỗi."` |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Một ngày chỉ có cố định 24 khung giờ từ 0 đến 23. Bài toán chỉ cần biết tổng số đơn theo từng giờ chứ không cần giữ lại danh sách từng đơn hàng, nên dùng một list `counts` gồm 24 phần tử tương ứng với 24 giờ là đủ để tìm ra giờ có nhiều đơn nhất.

Các ô khác 0 sau khi chạy kịch bản thử (`times` có 8 đơn hợp lệ và 3 dòng lỗi `"24:10"`, `"07:60"`, `"9:05"`):

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour

Thứ tự kiểm tra một chuỗi `text`:
1. Kiểm tra `text` có phải kiểu `str` không; nếu không thì trả về `None`.
2. Cắt khoảng trắng hai đầu bằng `strip()`.
3. Kiểm tra độ dài chuỗi sau khi cắt có đúng bằng `5` và ký tự tại vị trí `2` có phải `':'` không.
4. Kiểm tra 2 ký tự trước dấu `':'` và 2 ký tự sau dấu `':'` có phải đều là chữ số từ `'0'` đến `'9'` không.
5. Chuyển 2 phần thành số nguyên `hour` và `minute`, kiểm tra `0 <= hour <= 23` và `0 <= minute <= 59`. Đúng thì trả về `hour`, sai thì trả về `None`.

Phải kiểm tra độ dài, dấu `:` và ký tự số trước khi gọi `int()` vì nếu ép kiểu trực tiếp trên dữ liệu bẩn như `""`, `"ab:cd"`, `"9:05"` hay `"12-30"`, Python sẽ báo lỗi `IndexError` hoặc `ValueError` làm chương trình bị dừng giữa chừng.

## 4. Mã giả của peak_hour_message

```text
hàm peak_hour_message(times):
    counts, invalid_count = count_by_hour(times)
    best_hour = -1
    max_orders = 0

    cho hour chạy từ 0 đến 23:
        nếu counts[hour] > max_orders:
            max_orders = counts[hour]
            best_hour = hour

    nếu best_hour == -1:
        trả về "Chưa có đơn hàng hợp lệ. Bỏ qua {invalid_count} dòng lỗi."
    trả về "Giờ cao điểm: {best_hour:02d}:00 - {best_hour:02d}:59 ({max_orders} đơn). Bỏ qua {invalid_count} dòng lỗi."
```

Chỗ bảo đảm chọn khung giờ sớm hơn khi bằng nhau: vòng lặp duyệt `hour` tăng dần từ `0` đến `23` và dùng điều kiện so sánh chặt `counts[hour] > max_orders` (không dùng `>=`). Khi gặp giờ phía sau có số đơn bằng `max_orders`, điều kiện sai nên `best_hour` vẫn giữ giờ nhỏ hơn đã ghi nhận trước đó.

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

So với cách lưu tất cả các giờ rồi sắp xếp:
- Cách lưu vào list rồi sắp xếp tốn `O(n log n)` thời gian và `O(n)` bộ nhớ phụ vì phải chứa toàn bộ `n` đơn.
- Cách 24 ô đếm chỉ duyệt qua `times` một lần rồi duyệt 24 ô cố định nên thời gian là `O(n)` và bộ nhớ phụ luôn là `O(1)`, không tăng khi số đơn lên tới hàng trăm nghìn.

## 6. Thêm khung giờ vắng nhất

Không cần thêm mảng hay cấu trúc dữ liệu mới, chỉ dùng lại list `counts` 24 ô đếm sẵn có. Trong vòng lặp `hour` từ `0` đến `23`, thêm biến `quiet_hour = -1` và `min_orders`: chỉ xét các giờ có ít nhất một đơn (`counts[hour] > 0`), nếu `quiet_hour == -1` hoặc `counts[hour] < min_orders` thì cập nhật `min_orders = counts[hour]` và `quiet_hour = hour`.

Độ phức tạp không thay đổi: thời gian vẫn là `O(n)` (vì chỉ xử lý thêm trên 24 ô cố định mất `O(1)`) và bộ nhớ phụ vẫn là `O(1)`.
