# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Với size = 3:

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên bằng phép tính số nguyên: `(n_orders + size - 1) // size`, với size > 0.

Kiểm tra: (6 + 2) // 3 = 2; (7 + 2) // 3 = 3; (0 + 2) // 3 = 0.

## 2. start của trang 1 và công thức đúng

Mã cũ tính start = page * size = 1 * 3 = 3. Trong newest_first, đơn mới nhất nằm ở chỉ số 0. Công thức đúng cho vị trí trong danh sách đã đảo là `start = (page - 1) * size`.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

Mã cũ không kiểm tra số trang. Khi page = 0, start = 0 nên lấy ba đơn mới nhất. Phải trả về list rỗng nếu page < 1 hoặc page > total_pages(len(orders), size).

## 4. Bộ nhớ phụ của orders[::-1]

Với 50.000 đơn, lát cắt này tạo list mới gồm 50.000 phần tử. Bộ nhớ phụ của get_page hiện tại là O(n).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

Vì orders xếp từ cũ đến mới, vị trí bắt đầu là `i = len(orders) - 1 - (page - 1) * size`. Duyệt chỉ số giảm dần, lấy tối đa size đơn và dừng khi hết danh sách.

Trang 2: i = 7 - 1 - (2 - 1) * 3 = 3.

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

Kết quả: ['DH8004', 'DH8003', 'DH8002'].

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |

Mã cũ sao chép toàn bộ n phần tử rồi mới lấy trang. Mã mới truy cập trực tiếp theo chỉ số và chỉ tạo list chứa các đơn của trang. Chính xác hơn, với k đơn thực tế trong trang hợp lệ, thời gian và bộ nhớ là O(k), k không vượt quá min(n, size). Với trang không hợp lệ, hàm trả về list rỗng trong O(1).
