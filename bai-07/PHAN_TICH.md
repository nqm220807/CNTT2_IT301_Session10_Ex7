# Phân tích lỗi: hàng yêu cầu hỗ trợ dùng deque

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | `waiting` (trái → phải) | Trả về |
|---|---|---|
| Khởi tạo `SupportDesk()` | `[]` | — |
| `add("YC01")` (`append`) | `['YC01']` | — |
| `add("YC02")` (`append`) | `['YC01', 'YC02']` | — |
| `add("YC03")` (`append`) | `['YC01', 'YC02', 'YC03']` | — |
| `add_urgent("GAP1")` (`append`) | `['YC01', 'YC02', 'YC03', 'GAP1']` | — |
| `serve()` lần 1 (`pop()`) | `['YC01', 'YC02', 'YC03']` | `'GAP1'` |
| `serve()` lần 2 (`pop()`) | `['YC01', 'YC02']` | `'YC03'` |
| `serve()` lần 3 (`pop()`) | `['YC01']` | `'YC02'` |
| `add("YC04")` (`append`) | `['YC01', 'YC04']` | — |
| `serve()` lần 4 (`pop()`) | `['YC01']` | `'YC04'` |
| `serve()` lần 5 (`pop()`) | `[]` | `'YC01'` |
| `serve()` lần 6 (`pop()`) | `[]` | **Lỗi `IndexError: pop from an empty deque`** |

**ADT đang hoạt động:** **Ngăn xếp (Stack — LIFO: Last-In, First-Out)**, vì cả thêm (`append`) và lấy (`pop`) đều thực hiện ở **cùng một đầu (bên phải)** của `deque`.

## 2. Vì sao GAP1 vẫn ra đầu tiên

- Với mã hiện tại, `add_urgent("GAP1")` cũng gọi `append`, nên `"GAP1"` nằm ở tận cùng **bên phải** (`['YC01', 'YC02', 'YC03', 'GAP1']`).
- Vì `serve()` lại gọi `pop()` (lấy ở bên phải — LIFO), `"GAP1"` chỉ **tình cờ** được phục vụ đầu tiên do nó được thêm sau cùng ngay trước khi gọi `serve()`.
- **Nếu thêm một yêu cầu thường (ví dụ `add("YC04")`) sau `add_urgent("GAP1")`:** hàng trở thành `['YC01', 'YC02', 'YC03', 'GAP1', 'YC04']`. Khi gọi `serve()`, `"YC04"` sẽ bị lấy ra trước, còn yêu cầu gấp `"GAP1"` lại phải **chờ sau** yêu cầu thường mới đến.

## 3. Sửa serve, add_urgent; hai yêu cầu gấp

- **Sửa `add_urgent(code)`:** đổi `self.waiting.append(code)` thành `self.waiting.appendleft(code)` (đưa yêu cầu gấp lên đầu hàng bên trái).
- **Sửa `serve()`:** kiểm tra `if not self.waiting: return None`, sau đó đổi `self.waiting.pop()` thành `self.waiting.popleft()` (lấy ở đầu hàng bên trái — đúng FIFO với `add`).
- **Với hai yêu cầu gấp `G1` rồi `G2`:**
  1. `add_urgent("G1")` → `waiting = ['G1', ...]`
  2. `add_urgent("G2")` → `waiting = ['G2', 'G1', ...]`
  3. Khi `serve()` dùng `popleft()`, **`G2` được phục vụ trước `G1`**.
  - **Đúng đặc tả**, vì đề quy định: *"nhiều yêu cầu gấp thì cái đến sau đứng trước"*.

## 4. Hàng rỗng

- Trong `serve()`, thêm kiểm tra trước khi lấy:
  ```python
  if not self.waiting:
      return None
  ```
- **Không được ghi `None` vào danh sách `recent`!** Lý do: `recent` chỉ lưu mã các yêu cầu **thực sự đã được phục vụ** để trưởng ca kiểm tra lại. Nếu ghi `None` vào `recent`, các mã yêu cầu thật gần nhất sẽ bị đẩy trôi mất (vì `maxlen=3`) và màn hình hiển thị sai (ví dụ `[None, 'YC04', 'YC03']` thay vì `['YC04', 'YC03', 'YC02']`).

## 5. recent với maxlen

- Với `self.recent = deque(maxlen=3)` và thao tác `appendleft(code)`:
  - Phần tử mới nhất luôn nằm bên **trái** (`recent[0]`), phần tử cũ nhất trong 3 yêu cầu gần nhất nằm bên **phải** (`recent[-1]`).
  - Khi đã đủ 3 mã mà gọi `appendleft` thêm mã mới, **mã nằm ở tận cùng bên phải (tức mã cũ nhất trong 3 mã)** sẽ tự động bị đẩy ra bỏ đi.
- **Nếu đổi sang dùng `append(code)`:** mã mới nhất sẽ nằm ở bên phải và mã cũ nhất (bên trái) sẽ tự bị bỏ khi quá 3 phần tử. Khi đó, để `recent_list()` vẫn trả về theo thứ tự **mới nhất trước**, ta phải đảo ngược khi trả về: `return list(reversed(self.recent))` (hoặc `return list(self.recent)[::-1]`).

## 6. Bộ dữ liệu thử

| Chuỗi thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| **Hàng rỗng:** `d = SupportDesk(); d.serve(); d.recent_list()` | `serve()` trả `None`, `recent_list()` trả `[]` | Đạt (`None`, `[]`) |
| **Chỉ có yêu cầu gấp:** `add_urgent("G1")`, `add_urgent("G2")`, phục vụ 2 lượt | `['G2', 'G1']`, `recent_list()` là `['G1', 'G2']` | Đạt (`['G2', 'G1']`, `['G1', 'G2']`) |
| **Phục vụ 5 lượt rồi xem gần nhất:** thêm `"A".."E"`, `serve()` 5 lần | Phục vụ theo đúng FIFO `['A','B','C','D','E']`, `recent_list()` là `['E', 'D', 'C']` | Đạt (`['E', 'D', 'C']`) |
| **Xen kẽ thêm và phục vụ:** `add("YC01".."YC03")`, `add_urgent("GAP1")`, `serve()` ×3, `add("YC04")`, `serve()` ×3 | Lượt 1–3: `['GAP1', 'YC01', 'YC02']`; lượt 4–6: `'YC03'`, `'YC04'`, `None`; `recent_list()`: `['YC04', 'YC03', 'YC02']` | Đạt (khớp hoàn toàn cả 3 dòng) |

## 7. Big-O của bốn thao tác sau khi sửa

| Phương thức | Big-O thời gian | Giải thích |
|---|---|---|
| `add(code)` | **$O(1)$** | `deque.append()` thêm ở đầu phải không cần dịch phần tử. |
| `add_urgent(code)` | **$O(1)$** | `deque.appendleft()` thêm ở đầu trái không cần dịch phần tử. |
| `serve()` | **$O(1)$** | Kiểm tra rỗng, `deque.popleft()` và `recent.appendleft()` đều là thao tác hai đầu của `deque`. |
| `recent_list()` | **$O(1)$** | `self.recent` bị giới hạn cố định tối đa `maxlen = 3` phần tử, nên `list(self.recent)` sao chép tối đa 3 phần tử (hằng số). |
