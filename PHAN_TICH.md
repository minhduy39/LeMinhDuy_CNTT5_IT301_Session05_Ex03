# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | Nội dung hàng sau thao tác | Kết quả trả về |
|---|---|---|
| join YC01..YC04 | [YC01, YC02, YC03, YC04] | không |
| serve (lần 1) | [YC01, YC02, YC03] | YC04 |
| serve (lần 2) | [YC01, YC02] | YC03 |
| position("YC04") | [YC01, YC02] | `ValueError`: YC04 không còn trong list |

Thao tác làm sai thứ tự: `serve`, vì dùng `pop()` lấy phần tử **cuối** (người đến sau cùng) thay vì phần tử đầu.

## 2. serve đúng; Big-O; hàng 300 và 200.000 người

Bản đúng: nếu hàng rỗng thì trả `None`, ngược lại `return self._items.pop(0)`. `pop(0)` lấy phần tử đầu rồi dồn n − 1 tham chiếu sang trái nên là **O(n)**.

- Hàng 300 người: mỗi lần dồn tối đa 299 tham chiếu, nhanh đến mức không cảm nhận được, chấp nhận được.
- Hàng 200.000 người: mỗi lần `serve` dồn khoảng 200.000 tham chiếu, phục vụ cả hàng tốn cỡ n² = 4×10¹⁰ phép dồn, rất chậm. Khi đó nên dùng `collections.deque` với `popleft()` là O(1). Giờ cao điểm chỉ vài trăm người nên `pop(0)` là đủ.

## 3. position: vì sao nhỏ hơn một; mã không có

`index` trả chỉ số đếm từ 0, còn số thứ tự nói với hành khách đếm từ 1 (người đứng đầu là 1), nên phải cộng 1: `index(code) + 1`. Khi mã không có trong hàng, `index` báo `ValueError` làm màn hình lỗi. Cần kiểm tra `code not in self._items` trước và trả `None`.

## 4. cancel

Mã cũ gọi `remove` thẳng nên báo `ValueError` khi mã không có trong hàng (ví dụ mã đã được phục vụ hoặc gõ sai), và luôn trả `True` nếu không lỗi. Sửa: kiểm tra `code not in self._items` trước, không có thì `return False`; có thì `remove` rồi `return True`.

## 5. Số phần tử phải xét trong trường hợp xấu nhất

- `position`: `in` duyệt tối đa n phần tử, rồi `index` duyệt thêm tối đa n phần tử, tổng khoảng 2n, vẫn **O(n)**.
- `cancel`: `in` duyệt tối đa n, `remove` duyệt tối đa n để tìm rồi dồn các phần tử phía sau, vẫn **O(n)**.
- Trường hợp xấu nhất xảy ra khi mã đứng cuối hàng hoặc không có trong hàng.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hàng rỗng: `serve()`, `size()` | `None`, 0 | `None`, 0 |
| Hàng `[YC01, YC02, YC03]`, `cancel("YC09")` (mã không có) | `False`, hàng giữ nguyên 3 người | `False`, 3 người |
| Mã đứng đầu: `position("YC01")` | 1 | 1 |
| Mã đứng cuối: `position("YC03")` | 3 | 3 |