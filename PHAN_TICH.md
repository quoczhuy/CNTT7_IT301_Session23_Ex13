# Phân tích và thiết kế: đo độ mạnh của bảng test

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `killed_by(case, mutants)` | `case`: `((quantity, price), expected)`; `mutants`: `list[callable]` | `list[int]` số thứ tự (từ 1) các bản lỗi trả khác `expected` hoặc báo lỗi | Bản lỗi ném ngoại lệ (vd `ZeroDivisionError`): vẫn tính là bị bắt; `mutants` rỗng: `[]` |
| `survivors(cases, mutants)` | `cases`: `list`; `mutants`: `list[callable]` | `list[int]` số thứ tự các bản lỗi không bị dòng nào bắt | `cases` rỗng: `[1..len(mutants)]`; `mutants` rỗng: `[]` |
| `score_line(cases, mutants)` | `cases`: `list`; `mutants`: `list[callable]` | `"điểm đột biến <k>/<m> (<p>%), lọt: ..."` | `mutants` rỗng: `"điểm đột biến 0/0 (100%), lọt: không"` (không chia cho 0) |
| `useless_rows(cases, mutants)` | `cases`: `list`; `mutants`: `list[callable]` | `list[int]` số thứ tự các dòng không bắt được bản lỗi nào | `cases` rỗng: `[]`; `mutants` rỗng: `[1..len(cases)]` |
| `minimize(cases, mutants)` | `cases`: `list`; `mutants`: `list[callable]` | `list[int]` số thứ tự các dòng chọn theo tham lam | `cases` rỗng hoặc `mutants` rỗng hoặc mọi dòng bắt 0 bản: `[]` |

## 2. Năm bản lỗi

| Bản lỗi | Chỗ sai | Một dòng bắt được (tính tay) | Vì sao bảng của đồng nghiệp để lọt |
|---|---|---|---|
| 1 | Nhầm `>=` thành `>` ở mốc 10 (`q > 10`) | `((10, 20), 190)` -> bản 1 trả `200 != 190` | `WEAK` chỉ có `q = 5, 9, 1, 60`, không có `q = 10` |
| 2 | Nhầm `>=` thành `>` ở mốc 50 (`q > 50`) | `((50, 20), 900)` -> bản 2 trả `950 != 900` | `WEAK` chỉ có `q = 60` (> 50), không có `q = 50` |
| 3 | Mốc 10 giảm nhầm 10% (`percent1 = 10`) | `((10, 20), 190)` -> bản 3 trả `180 != 190` | `WEAK` không có dòng nào nằm trong `[10, 49]` |
| 4 | Mốc 50 chỉ giảm 5% (`percent2 = 5`) | `((50, 20), 900)` -> bản 4 trả `950 != 900` | `WEAK` có `((60, 10), 540)` nên bắt được bản 4 |
| 5 | Số lượng 0 bị tính thành 1 (`floor = 1`) | `((0, 20), 0)` -> bản 5 trả `20 != 0` | `WEAK` không có dòng `quantity = 0` |

## 3. Giải thuật minimize, lưu đồ và chạy tay

- **Các bước:**
  - B1: Tính tập bản lỗi bị bắt `row_kills[i]` cho từng dòng; khởi tạo `remaining = {1, ..., m}` và `chosen = []`.
  - B2: Khi `remaining` còn phần tử, tìm dòng `best_idx` có `gain = len(row_kills[i] & remaining)` lớn nhất (hòa thì giữ dòng đứng trước).
  - B3: Nếu `best_gain == 0`, dừng. Ngược lại, thêm `best_idx + 1` vào `chosen`, loại `row_kills[best_idx]` khỏi `remaining`, quay lại B2.

```mermaid
flowchart TD
    A["Tính row_kills cho từng dòng; remaining = {1..m}"] --> B{"remaining rỗng?"}
    B -- "Có" --> C["Trả về chosen"]
    B -- "Không" --> D["Tìm dòng có gain = |row_kills[i] & remaining| lớn nhất"]
    D --> E{"best_gain == 0?"}
    E -- "Có" --> C
    E -- "Không" --> F["Thêm best_idx + 1 vào chosen; remaining -= row_kills[best_idx]"]
    F --> B
```

- **Chạy tay trên bảng 8 dòng (`TABLE`)**:

| Lượt | Lợi ích còn lại của từng dòng (1..8) | Dòng được chọn | Bản lỗi đã bị bắt |
|---|---|---|---|
| 1 | `0, 2, 0, 2, 1, 1, 1, 0` (hòa dòng 2 và 4 -> chọn dòng 2) | `2` | `{1, 3}` |
| 2 | `0, 0, 0, 2, 0, 1, 1, 0` | `4` | `{1, 2, 3, 4}` |
| 3 | `0, 0, 0, 0, 0, 1, 0, 0` | `6` | `{1, 2, 3, 4, 5}` |

Kết quả: `[2, 4, 6]`.

## 4. Bảng rút gọn có thay được bảng đầy đủ không

- **Không nên thay hoàn toàn bảng tám dòng.** Bảng rút gọn `[2, 4, 6]` chỉ đạt 100% trước **5 bản lỗi đã biết**, nhưng lại bỏ mất các dòng thuộc nhóm "một phần tử" (`(1, 7)`) và "dưới mốc" (`(9, 20)`, `(49, 20)`).
- **Ví dụ bản lỗi thứ 6** mà bảng rút gọn để lọt nhưng bảng tám dòng bắt được: hàm `bulk_price` bị sửa nhầm `elif quantity >= 9:` (thay vì `>= 10`). Bảng rút gọn (`q = 10, 50, 0`) vẫn cho kết quả đúng nên để lọt, còn bảng tám dòng có dòng 3 `((9, 20), 180)` sẽ bắt được ngay.

## 5. Độ phức tạp

Gọi $r$ là số dòng (`len(cases)`) và $m$ là số bản lỗi (`len(mutants)`):
- Tính `row_kills`: $O(r \cdot m)$.
- Vòng lặp tham lam chạy tối đa $\min(r, m)$ lượt, mỗi lượt duyệt $r$ dòng và giao hai tập kích thước tối đa $m$: $O(\min(r, m) \cdot r \cdot m)$.
- Bộ nhớ phụ: $O(r \cdot m)$.
