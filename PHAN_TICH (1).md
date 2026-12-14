# Phân tích lỗi: đếm và tìm bài hát trong danh sách phát

## 1. Chạy tay count() trên danh sách bốn bài

| Vòng lặp | current trước vòng | total sau vòng | current sau vòng |
|---|---|---|---|
| 1 | ZM001 | 1 | ZM002 |
| 2 | ZM002 | 2 | ZM003 |
| 3 | ZM003 | 3 | ZM004 |

Vòng lặp dừng khi current ở node nào? Node đó đã được đếm chưa?
- Vòng lặp dừng khi `current` đang ở node cuối cùng là **ZM004** (vì lúc này `current.next` là `None`, điều kiện `current.next is not None` sai ngay trước khi vào thân vòng lặp lần 4).
- Node **ZM004** **chưa được đếm**, dẫn đến tổng số bài trả về là `3` thay vì `4`.

## 2. Điều kiện đúng của vòng while trong count

Đổi điều kiện vòng `while` thành:

```python
while current is not None:
```

## 3. Vì sao empty.count() báo AttributeError? Sau khi sửa còn lỗi không?

- Với danh sách rỗng `empty`, `self.head` là `None` nên `current` mang giá trị `None`. Khi kiểm tra điều kiện `current.next is not None`, Python cố truy cập thuộc tính `.next` trên đối tượng `None` (`NoneType`), gây ra lỗi `AttributeError: 'NoneType' object has no attribute 'next'`.
- Sau khi sửa thành `while current is not None:`, **lỗi này không còn nữa**. Nếu `current` là `None`, điều kiện sai ngay lập tức, vòng lặp không chạy và hàm trả về `0`.

## 4. Trong find, biến nào bị dời đi? Sau find("ZM003"), head trỏ tới node nào?

- Trong `find`, biến **`self.head`** (thuộc tính `head` của đối tượng `Playlist`) bị dời đi trực tiếp qua câu lệnh `self.head = self.head.next`.
- Sau khi gọi `find("ZM003")`, hàm dừng và `return 2` ngay khi gặp `ZM003`, nên **`self.head` đang trỏ tới node `ZM003`**.

## 5. Các node ZM001, ZM002 còn trong bộ nhớ không? Còn đi tới được không?

- Các node `ZM001`, `ZM002` vẫn còn tạm thời nằm trong bộ nhớ (heap) của Python cho đến khi bộ thu gom rác (Garbage Collector) giải phóng (và `ZM001.next` vẫn trỏ tới `ZM002`, `ZM002.next` vẫn trỏ tới `ZM003`).
- Tuy nhiên, từ đối tượng `playlist` **không còn cách nào đi tới chúng được nữa**, vì danh sách liên kết đơn chỉ duyệt một chiều từ `head` về `tail`, trong khi `self.head` đã bị dịch sang `ZM003`.

## 6. Vì sao find("ZM999") trả về 2? Khi không tìm thấy phải trả về gì?

- Trước lệnh `find("ZM999")`, `self.head` đã bị đẩy tới `ZM003` nên danh sách chỉ còn 2 phần tử (`ZM003 -> ZM004`). Vòng lặp duyệt qua 2 phần tử này làm `position` tăng từ `0` lên `2`, sau đó `self.head` thành `None` và thoát vòng lặp. Do dòng cuối viết nhầm `return position` nên hàm trả về `2` (số bước đã đếm được) thay vì báo không tìm thấy.
- Khi không tìm thấy, `find` phải trả về **`None`**.

## 7. Vòng lặp của find viết lại với biến current

```python
current = self.head
position = 0
while current is not None:
    if current.value == code:
        return position
    current = current.next
    position += 1
return None
```

## 8. Big-O thời gian của count và find, kèm lý do

- **`count()` có độ phức tạp thời gian là $O(n)$:** Để đếm tổng số bài hát, con trỏ `current` luôn phải đi tuần tự từ `head` qua toàn bộ $n$ node của danh sách cho đến khi gặp `None`.
- **`find()` có độ phức tạp thời gian là $O(n)$:** Ở trường hợp xấu nhất (bài hát nằm ở cuối danh sách tại `tail` hoặc không tồn tại trong danh sách), con trỏ `current` phải duyệt qua tất cả $n$ node từ đầu đến cuối để kiểm tra.