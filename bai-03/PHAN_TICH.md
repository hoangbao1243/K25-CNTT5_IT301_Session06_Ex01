# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | Nội dung hàng sau thao tác | Kết quả trả về |
|---|---|---|
| join YC01..YC04 | `['YC01', 'YC02', 'YC03', 'YC04']` | Không trả về |
| serve() lần 1 | `['YC01', 'YC02', 'YC03']` | `'YC04'` |
| serve() lần 2 | `['YC01', 'YC02']` | `'YC03'` |
| position("YC04") | `['YC01', 'YC02']` | Lỗi `ValueError: 'YC04' is not in list` |

Thao tác làm sai thứ tự: `serve` gọi `self._items.pop()` nên lấy người ở **cuối hàng** (đến sau cùng) ra phục vụ trước thay vì người ở đầu hàng.

## 2. serve đúng; Big-O; hàng 300 và 200.000 người

```python
def serve(self):
    if not self._items:
        return None
    return self._items.pop(0)
```

- Thao tác `pop(0)` có độ phức tạp **O(n)** vì phải dồn `n - 1` phần tử còn lại sang trái một vị trí.
- Với hàng `300` người: mỗi lần phục vụ chỉ dồn tối đa vài trăm tham chiếu, chạy rất nhanh nên không làm lag màn hình.
- Với hàng `200.000` người: mỗi lần `pop(0)` dồn gần `200.000` phần tử, phục vụ liên tục sẽ chậm rõ rệt (tổng `O(n²)`), lúc này cần đổi sang `collections.deque` dùng `popleft()` (`O(1)`).

## 3. position: vì sao nhỏ hơn một; mã không có

- `index(code)` trả về chỉ số trong list bắt đầu từ `0`, còn số thứ tự báo cho hành khách đếm từ `1`, nên kết quả bị hụt 1 đơn vị (phải cộng thêm `1`).
- Khi mã không có trong hàng, `index(code)` ném `ValueError`; cần bắt `ValueError` (hoặc kiểm tra trước) để trả về `None`.

## 4. cancel

- `cancel(code)` báo lỗi `ValueError` khi `code` không tồn tại trong `self._items` (mã sai hoặc đã được phục vụ/hủy trước đó).
- Cách sửa: bọc `self._items.remove(code)` trong khối `try ... except ValueError:` để trả về `False` khi không tìm thấy.

## 5. Số phần tử phải xét trong trường hợp xấu nhất

- Với cả `position` và `cancel`, trường hợp xấu nhất (mã nằm ở cuối hàng hoặc không có trong hàng) đều phải xét tối đa **n phần tử** (`O(n)`). Riêng `cancel` nếu xóa ở đầu hàng còn tốn thêm bước dồn `n - 1` phần tử sang trái.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng `RideQueue()`: `serve()`, `position("YC01")` | `None`, `None` | `None`, `None` |
| `["YC01", "YC02", "YC03"]`: `cancel("YC09")` | `False` | `False` |
| `["YC01", "YC02", "YC03"]`: `position("YC01")`, `serve()` | `1`, `"YC01"` | `1`, `"YC01"` |
| `["YC01", "YC02", "YC03"]`: `position("YC03")`, `cancel("YC03")` | `3`, `True` | `3`, `True` |
