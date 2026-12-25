# Phân tích lỗi: màn hình "Đơn ưu tiên" của khách VIP

## 1. Chạy tay `find_phone(vip, "0988888888")`

Với `vip = ["0901112233", "0912345678", "0938765432", "0977001122"]` (`len(vip) = 4`), `lo = 0`, `hi = 4`:

| Vòng | lo | hi | mid | phones[mid] | Quyết định |
| ----- | -- | -- | --- | ----------- | ------------- |
| 1 | 0 | 4 | 2 | `"0938765432"` | `"0938765432" < "0988888888"` -> `lo = 3` |
| 2 | 3 | 4 | 3 | `"0977001122"` | `"0977001122" < "0988888888"` -> `lo = 4` |
| 3 | 4 | 4 | 4 | **IndexError** | `phones[4]` vượt quá chỉ số hợp lệ (`0..3`) |

## 2. Dòng gây IndexError và câu hỏi soát lỗi

- **Dòng gây lỗi:** `hi = len(phones)` ở hàm `find_phone` (kéo theo lỗi khi truy cập `phones[mid]` ở vòng 3).
- **Câu hỏi soát lỗi:** Câu hỏi 1 ("`lo`, `hi`, `mid` còn nằm trong `0` đến `len(a) - 1` không?") trả lời **"không"** ngay từ đầu ở `hi = 4` (và `mid = 4` ở vòng 3).
- **Vì sao tra số có trong list không bị lỗi:** Khi số cần tìm nằm trong list (chỉ số `0..3`), thuật toán luôn thu hẹp dần về đúng vị trí đó và `return mid` trước khi `lo` và `hi` cùng tiến tới `4`.

## 3. List rỗng

Khi `phones = []` (`len(phones) = 0`), mã cũ khởi tạo `lo = 0`, `hi = 0`.
- Điều kiện `while lo <= hi` (`0 <= 0`) đúng nên chương trình đi vào vòng lặp.
- `mid = (0 + 0) // 2 = 0`.
- Truy cập `phones[0]` trên list rỗng lập tức gây `IndexError: list index out of range`.

## 4. Kịch bản sau khi sửa dòng khởi tạo

Sau khi sửa `hi = len(phones) - 1` (nhưng chưa sửa `priority_orders`), chạy lại kịch bản sẽ in:
- `Đơn ưu tiên: ['GH10052', 'GH10088']`
- **Đơn bị thiếu:** `'GH10021'` (của khách `"0901112233"`).

## 5. Lỗi làm mất khách ở vị trí 0

- **Dòng gây lỗi:** `if find_phone(vip_phones, phone):` trong hàm `priority_orders`.
- **Giải thích:** Với khách `"0901112233"`, `find_phone` tìm thấy ở đầu list nên trả về `0`. Trong Python, `0` có giá trị chân lý (truthiness) là `False` trong câu lệnh `if`, tương tự như `None`. Do đó `if 0:` không thực thi nhánh `result.append(code)` và đơn bị bỏ sót.

## 6. Điều kiện đúng

- Viết lại cho đúng:
  ```python
  if find_phone(vip_phones, phone) is not None:
  ```
- **Vì sao `if find_phone(...) >= 0` cũng sai:** Khi không tìm thấy, `find_phone` trả về `None`. Trong Python 3, phép so sánh `None >= 0` sẽ ném ra ngoại lệ `TypeError: '>=' not supported between instances of 'NoneType' and 'int'`.

## 7. Độ phức tạp

- Với `m` đơn hàng và `n` số VIP:
  - Mỗi đơn gọi `find_phone` mất $O(\log n)$ thời gian.
  - Tổng thời gian của `priority_orders`: **$O(m \log n)$**.
  - Bộ nhớ phụ của `find_phone` là $O(1)$; của `priority_orders` là $O(m)$ để lưu danh sách kết quả.
- **So với tìm tuần tự:** Nếu tìm tuần tự cho mỗi đơn, mỗi lần tra mất $O(n)$ nên tổng thời gian là $O(m \cdot n)$. Khi `n` lớn, $O(m \log n)$ nhanh hơn đáng kể so với $O(m \cdot n)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
| --------- | -------------------- | ---------------------- |
| `vip = []`, `phone = "0901112233"` | `None` | `None` |
| `vip = ["0901112233", "0912345678", "0938765432", "0977001122"]`, `phone = "0800000000"` (nhỏ hơn mọi số) | `None` | `None` |
| `vip = ["0901112233", "0912345678", "0938765432", "0977001122"]`, `phone = "0999999999"` (lớn hơn mọi số) | `None` | `None` |
| `vip = ["0901112233", "0912345678", "0938765432", "0977001122"]`, `phone = "0901112233"` (vị trí 0) | `0` | `0` |
| `vip = ["0901112233", "0912345678", "0938765432", "0977001122"]`, `phone = "0977001122"` (vị trí cuối) | `3` | `3` |
