# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: Với `n_orders > 0` và `size > 0`, dùng `(n_orders + size - 1) // size`; nếu `n_orders <= 0` (hoặc `size <= 0`) thì trả về `0`. Kiểm tra lại: 6 đơn cho `(6 + 2) // 3 = 2`, 7 đơn cho `(7 + 2) // 3 = 3`, 0 đơn cho `0`.

## 2. start của trang 1 và công thức đúng

- Với trang 1 và `size = 3`, mã hiện tại tính `start = page * size = 1 * 3 = 3`, làm bỏ qua 3 đơn mới nhất ở đầu danh sách.
- Đơn mới nhất nằm ở vị trí `0` trong `newest_first` (và nằm ở vị trí `len(orders) - 1` trong `orders`).
- Sửa công thức: trên danh sách đảo ngược thì `start = (page - 1) * size`; còn khi truy cập trực tiếp trên `orders` để không tạo bản sao, vị trí bắt đầu của trang `page` là `start = len(orders) - 1 - (page - 1) * size`.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- Khi `page = 0`, mã cũ tính `start = 0 * 3 = 0` nên `newest_first[0:3]` trả về đúng 3 đơn của trang 1.
- Trước khi lấy đơn, cần kiểm tra điều kiện biên: nếu `size <= 0` hoặc `page < 1` hoặc `page > total_pages(len(orders), size)` thì trả về ngay danh sách rỗng `[]`.

## 4. Bộ nhớ phụ của orders[::-1]

- Với khách có `50.000` đơn, lát cắt `orders[::-1]` tạo thêm một list mới gồm **50.000 phần tử**.
- Bộ nhớ phụ của `get_page` hiện tại là **`O(n)`** (tỷ lệ thuận với tổng số đơn `n` của khách).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- Với danh sách `orders` xếp từ cũ đến mới có độ dài `n = len(orders)`, đơn mới nhất của trang `page` nằm ở vị trí `start = n - 1 - (page - 1) * size`. Từ đó duyệt lùi về trước tối đa `size` phần tử (dừng khi chạm chỉ số `-1`).
- Chạy tay trang 2 (`n = 7`, `size = 3` → `start = 7 - 1 - (2 - 1) * 3 = 3`, dừng trước `-1` tại `end = max(-1, 3 - 3) = 0`):

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | `'DH8004'` |
| 2 | 2 | `'DH8003'` |
| 3 | 1 | `'DH8002'` |

Kết quả trả về: `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | `O(n)` (do `orders[::-1]` sao chép toàn bộ `n` đơn) | `O(n)` |
| Sau khi sửa | `O(size)` (hoặc `O(1)` nếu trang không hợp lệ) | `O(size)` |
