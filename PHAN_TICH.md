# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `remove_cancelled(orders)` | `orders`: list các tuple `(mã đơn, trạng thái)` | Trả về số đơn đã hủy và xóa các đơn hủy khỏi list | Không có đơn hủy: trả về 0, list giữ nguyên. Tất cả đơn bị hủy: trả về số đơn ban đầu, list rỗng. Đơn hủy đứng liền nhau vẫn được xóa hết. |
| `keep_last(orders, k)` | `orders`: list đơn hàng; `k`: số nguyên | Giữ lại k đơn cuối theo đúng thứ tự, trả về số đơn đã bỏ | Nếu `k >= len(orders)`: trả về 0, list giữ nguyên. Nếu `k <= 0`: xóa toàn bộ list và trả về số đơn ban đầu. List rỗng: trả về 0. |
| `cleanup_message(orders, k)` | `orders`: list đơn hàng; `k`: số nguyên | Dọn đơn hủy, giữ k đơn mới nhất và trả về chuỗi thông báo | Không có đơn hủy thì số đơn hủy bằng 0. Nếu k bằng 0 hoặc âm thì list cuối cùng rỗng. Nếu không có đơn nào thì trả về thông báo có 0 đơn. |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch
Bản cũ sử dụng vòng lặp duyệt list và gọi `remove()` khi gặp đơn hủy.
Ví dụ:
```python
orders = [
    ("GF1", "DONE"),
    ("GF2", "CANCELLED"),
    ("GF3", "CANCELLED"),
    ("GF4", "DONE")
]
```
Chạy tay:
- Lần 1: gặp GF1, không xóa.
- Lần 2: gặp GF2, gọi `remove()`, GF2 bị xóa.
- GF3 được dịch lên vị trí của GF2, nhưng chỉ số vòng lặp tiếp tục tăng nên GF3 bị bỏ qua.
- Lần tiếp theo gặp GF4, không xóa.
Kết quả sai:
```python
[
    ("GF1", "DONE"),
    ("GF3", "CANCELLED"),
    ("GF4", "DONE")
]
```
**Số tham chiếu phải dịch:**
Khi xóa một phần tử ở vị trí i, tất cả phần tử phía sau phải dịch sang trái một vị trí.
Nếu list có n phần tử và xóa ở vị trí i thì có `n - i - 1` tham chiếu phải dịch.
Ví dụ xóa GF2 ở vị trí 1 trong list có 4 phần tử:
`4 - 1 - 1 = 2` tham chiếu phải dịch.
Nếu liên tục gọi `remove()`, chương trình vừa phải tìm phần tử cần xóa, vừa phải dịch các phần tử phía sau. Vì vậy cách này chậm khi có nhiều đơn hàng.

## 3. Cách dọn một lượt; chạy tay ví dụ
Sử dụng hai biến chỉ số:
- `read`: vị trí đang đọc đơn hàng.
- `write`: vị trí ghi đơn hàng hợp lệ tiếp theo.

Cách thực hiện:
1. Duyệt từng đơn bằng `read`.
2. Nếu đơn không bị hủy, ghi đơn đó vào vị trí `write`.
3. Tăng `write` sau khi ghi.
4. Luôn tăng `read` để xét đơn tiếp theo.
5. Sau khi duyệt xong, dùng `del orders[write:]` để xóa phần tử thừa ở cuối list.

Ví dụ:
```python
orders = [
    ("GF1", "DONE"),
    ("GF2", "CANCELLED"),
    ("GF3", " cancelled "),
    ("GF4", "DONE"),
    ("GF5", "PENDING"),
    ("GF6", "Cancelled"),
    ("GF7", "DONE")
]
```
Bảng chạy tay:
| Bước | Chỉ số đọc | Chỉ số ghi | List |
|---|---:|---:|---|
| Ban đầu | 0 | 0 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| Đọc GF1 | 0 | 1 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| Đọc GF2 | 1 | 1 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| Đọc GF3 | 2 | 1 | GF1, GF2, GF3, GF4, GF5, GF6, GF7 |
| Đọc GF4 | 3 | 2 | GF1, GF4, GF3, GF4, GF5, GF6, GF7 |
| Đọc GF5 | 4 | 3 | GF1, GF4, GF5, GF4, GF5, GF6, GF7 |
| Đọc GF6 | 5 | 3 | GF1, GF4, GF5, GF4, GF5, GF6, GF7 |
| Đọc GF7 | 6 | 4 | GF1, GF4, GF5, GF7, GF5, GF6, GF7 |
Sau khi duyệt xong:
- `write = 4`
- `n = 7`
- Số đơn bị xóa = `7 - 4 = 3`
Thực hiện:
```python
del orders[4:]
```

Kết quả:
```python
[
    ("GF1", "DONE"),
    ("GF4", "DONE"),
    ("GF5", "PENDING"),
    ("GF7", "DONE")
]
```
Cách này chỉ duyệt mỗi đơn một lần và không cần tạo list mới.

## 4. keep_last có ghi đè không
Hàm `keep_last` cần giữ lại k đơn cuối list.
Ví dụ:
```python
orders = ["A", "B", "C", "D"]
k = 2
```
Ta tính:
```python
start = len(orders) - k
start = 4 - 2
start = 2
```
Sau đó dời các đơn cuối lên đầu:
```python
orders[0] = orders[2]
orders[1] = orders[3]
```

Kết quả:
```python
["C", "D", "C", "D"]
```
Cuối cùng xóa phần thừa:
```python
del orders[2:]
```
Kết quả:
```python
["C", "D"]
```
**Không bị ghi đè đơn chưa kịp dời** vì vị trí đích luôn nhỏ hơn vị trí nguồn khi `0 < k < n`.
Khi ghi phần tử đầu tiên, các phần tử nguồn vẫn nằm ở phía sau nên vẫn có thể đọc được.
Ngoài ra, hàm không thay đổi đối tượng list ban đầu mà chỉ thay đổi các phần tử bên trong nó.

## 5. Bộ dữ liệu thử
| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| 7 đơn trong ví dụ, có 3 đơn hủy liên tiếp một phần | Xóa 3 đơn, còn GF1, GF4, GF5, GF7 | Đạt |
| List không có đơn hủy | Trả về 0, list giữ nguyên | Đạt |
| Tất cả đơn đều bị hủy | Trả về 2, list rỗng | Đạt |
| List rỗng | Trả về 0, list rỗng | Đạt |
| `keep_last(orders, 5)` với 3 đơn | Trả về 0, giữ nguyên 3 đơn | Đạt |
| `keep_last(orders, 0)` với 3 đơn | Trả về 3, list rỗng | Đạt |
| `keep_last(orders, -4)` với 2 đơn | Trả về 2, list rỗng | Đạt |
| Kiểm tra cùng tham chiếu list bằng `is` | Kết quả True | Đạt |
| 200.000 đơn, giữ 1.000 đơn cuối | Xóa 66.667 đơn hủy, bỏ 132.333 đơn cũ, còn 1.000 đơn | Đạt |
Kết quả hạy chương trình:
```text
Xóa đơn hủy: 3 | [('GF1', 'DONE'), ('GF4', 'DONE'), ('GF5', 'PENDING'), ('GF7', 'DONE')]
Giữ 3 đơn mới nhất: 1 | [('GF4', 'DONE'), ('GF5', 'PENDING'), ('GF7', 'DONE')]
Vẫn là cùng một list: True
Đã xóa 66667 đơn hủy, bỏ 132333 đơn cũ, còn 1000 đơn. | đơn đầu: GF198500
```
Kết quả kiểm thử:
```text
....... [100%]
7 passed
```

## 6. Độ phức tạp
Gọi n là số đơn hàng ban đầu và k là số đơn cần giữ lại.
| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ dùng vòng lặp và `remove()` | O(n²) trong trường hợp xấu nhất | O(1) |
| `remove_cancelled` | O(n) | O(1) |
| `keep_last` | O(k) | O(1) |

**Giải thích:**
- Bản cũ có thể phải tìm kiếm và dịch chuyển nhiều lần khi xóa đơn, nên trường hợp xấu nhất là O(n²).
- `remove_cancelled` duyệt mỗi đơn đúng một lần, mỗi lần chỉ kiểm tra và ghi dữ liệu nên là O(n).
- `keep_last` chỉ duyệt k đơn cuối để chuyển lên đầu nên là O(k).
- Hai hàm đều sửa trực tiếp list ban đầu, không tạo list phụ có kích thước phụ thuộc n.
Lệnh `del orders[write:]` hoặc `del orders[k:]` có thể giải phóng nhiều phần tử, nhưng tối đa chỉ xử lý n phần tử. Vì vậy nó vẫn nằm trong O(n), không làm thay đổi độ phức tạp tổng thể của hàm.