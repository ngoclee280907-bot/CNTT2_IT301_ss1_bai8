# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: (n_orders + size - 1) // size

## 2. start của trang 1 và công thức đúng
Code cũ tính start = 1 * 3 = 3
Đơn mới nhất trong newest_first nằm ở vị trí 0
Công thức đúng: start = (page - 1) * size

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
Vì trang 0 có start = 0 nên lấy ba đơn đầu tiên trong danh sách đã đảo ngược
Cần kiểm tra page < 1 hoặc page > total_pages

## 4. Bộ nhớ phụ của orders[::-1]

Với 50.000 đơn, lát cắt tạo thêm 50.000 phần tử
Bộ nhớ phụ là O(n)

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2
Công thức:
start = len(orders) - 1 - (page - 1) * size

Với trang 2: start = 7 - 1 - (2 - 1) * 3 = 3.

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 0 | DH8004 |
| 2 | 1 | DH8003 |
| 3 | 2 | DH8002 |

Kết quả: ['DH8004', 'DH8003', 'DH8002']

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |

Sau khi sửa chỉ lấy các đơn thuộc trang cần xem, không cần sao chép toàn bộ danh sách