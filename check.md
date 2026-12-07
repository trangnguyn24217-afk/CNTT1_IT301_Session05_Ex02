# PHÂN TÍCH LỖI – `nhat_ky.py`

Môi trường đo: Python 3.13 (CPython 64-bit). Thời gian là thời gian thực đo bằng `time.perf_counter()`, có thể dao động tuỳ máy nhưng **tỉ lệ tăng** thì ổn định.

---

## 1. `simulate_append` – đếm sai số tham chiếu đã chép

### Bảng các lần mở rộng khi mô phỏng 10 lần append (capacity ban đầu = 1)

| Lần mở rộng | Xảy ra ở lần append thứ | size lúc đầy | capacity cũ → mới | Số tham chiếu phải chép | Tổng dồn |
|---|---|---|---|---|---|
| 1 | 2 | 1 | 1 → 2 | 1 | 1 |
| 2 | 3 | 2 | 2 → 4 | 2 | 3 |
| 3 | 5 | 4 | 4 → 8 | 4 | 7 |
| 4 | 9 | 8 | 8 → 16 | 8 | **15** |

Lần append thứ 10 vẫn còn chỗ (size 9 < capacity 16), nên kết quả đúng là **(16, 15)**.

### Dòng đếm sai

```python
if size == capacity:
    copies += 1        # SAI: chỉ đếm SỐ LẦN mở rộng
    capacity *= 2
```

Mỗi lần mở rộng phải chép **toàn bộ `size` tham chiếu đang có** sang vùng mới, nhưng mã cũ chỉ cộng 1. Vì thế nó đếm số lần mở rộng thay vì số tham chiếu đã chép: 10 lần append ra 4, 1.000 lần append ra 10 (vì 2¹⁰ = 1024). Đây chính là con số "quá đẹp" mà nhóm hạ tầng thấy.

**Sửa:** `copies += size`.

### Với n = 2ᵏ lần append

Các lần mở rộng xảy ra khi size = 1, 2, 4, …, 2ᵏ⁻¹, nên tổng số tham chiếu đã chép là

  1 + 2 + 4 + … + 2ᵏ⁻¹ = 2ᵏ − 1 = **n − 1**

(capacity cuối = 2ᵏ = n). Ví dụ n = 8 → 7, n = 1024 → 1023.

Với n bất kỳ, tổng số lần chép luôn **< 2n**, vì đó là tổng cấp số nhân có số hạng lớn nhất < n.

### Giải thích "O(1) khấu hao"

n lần append tốn tổng cộng n lần ghi phần tử mới cộng với < n lần chép khi mở rộng, tức **< 2n thao tác**. Chia đều cho n lần append thì mỗi lần tốn **< 2 thao tác, là hằng số**. Có lần append riêng lẻ tốn O(n) (đúng lúc phải mở rộng), nhưng những lần đó hiếm dần theo cấp số nhân, nên chi phí trung bình mỗi lần vẫn là O(1). Đó là ý nghĩa của **O(1) khấu hao**.

(CPython thực tế tăng khoảng 1,125 lần chứ không gấp đôi, nhưng vẫn là tăng theo cấp số nhân nên kết luận không đổi.)

---

## 2. `build_log` – `log = log + [event]` là O(n²)

### Mỗi lần lặp chép bao nhiêu?

`log + [event]` **không sửa `log` tại chỗ**. Nó tạo một list **mới** dài i + 1 rồi chép toàn bộ i tham chiếu cũ cộng 1 tham chiếu mới vào đó. List cũ sau đó bị bỏ đi.

- Lần lặp thứ i (log đang có i phần tử): chép **i + 1 tham chiếu**.
- Tổng cho n sự kiện: 1 + 2 + … + n = n(n + 1)/2.
- Với n = 100.000: 100.000 × 100.001 / 2 ≈ **5 × 10⁹ (5 tỉ) lần chép tham chiếu**, chưa kể 100.000 lần cấp phát và giải phóng list.

**Big-O: O(n²).** So với `log.append(event)`: tổng < 2n ≈ 200.000 lần chép, **O(n)**.

### Đo thời gian `build_log` (mã cũ)

| n sự kiện | Thời gian (mã cũ) | So với dòng trước |
|---|---|---|
| 5.000 | 0,020 s | – |
| 10.000 | 0,084 s | × 4,2 |
| 20.000 | 0,342 s | × 4,1 |
| 40.000 (đo thêm) | 1,523 s | × 4,5 |

**Khi n gấp đôi, thời gian tăng khoảng 4 lần (= 2²)**, đúng dấu hiệu của O(n²). Ngoại suy lên 100.000 (gấp 2,5 lần 40.000): khoảng 1,5 s × 2,5² ≈ **10 giây trở lên**, và thực tế còn chậm hơn vì list lớn không còn nằm gọn trong cache. Vì vậy tác vụ tối "chạy mãi không xong", trong khi 1.000 chuyến (chỉ khoảng 0,5 triệu lần chép) thì rất nhanh.

### Sau khi sửa (`log.append(event)`)

| n | Thời gian |
|---|---|
| 5.000 | ~0,2 ms |
| 10.000 | ~0,2 ms |
| 20.000 | ~0,5 ms |
| 100.000 | **~2,3 ms** (yêu cầu < 1 s) |

Thời gian giờ tăng tuyến tính theo n.

---

## 3. `log_bytes` – `sys.getsizeof` chỉ đo vỏ list

`sys.getsizeof(log)` chỉ đo **đối tượng list**: phần header (56 byte trên CPython 64-bit) cộng với vùng chứa tham chiếu (8 byte mỗi ô). Hàm này **không đi theo các tham chiếu** để cộng dung lượng các chuỗi mà list trỏ tới.

Vì list chỉ lưu **con trỏ 8 byte** tới bản ghi chứ không lưu nội dung bản ghi, nên dù bản ghi dài 1.000 ký tự hay 1 ký tự, ô trong list vẫn chỉ tốn 8 byte:

| Biểu thức | Kết quả |
|---|---|
| `sys.getsizeof([])` | 56 |
| `sys.getsizeof(["x" * 1000])` | **64** (56 + 8) |
| `sys.getsizeof("x" * 1000)` | 1.041 |
| `sys.getsizeof([record])` với bản ghi 444 ký tự trong kịch bản | **64** (< 400, nên in `False`) |
| `sys.getsizeof(record)` | 946 (chuỗi có dấu tiếng Việt nên mỗi ký tự tốn 2 byte) |

**Sửa:** cộng thêm kích thước từng bản ghi:

```python
return sys.getsizeof(log) + sum(sys.getsizeof(record) for record in log)
```

Với kịch bản: 64 + 946 = 1.010 byte > 400, nên in `True`.

*Lưu ý:* nếu cùng một đối tượng chuỗi xuất hiện nhiều lần trong list, cách cộng này đếm lặp, tức là ước lượng trên của bộ nhớ. Bản ghi nhật ký trong thực tế là các chuỗi riêng biệt, nên con số này phù hợp cho việc dự trù máy chủ.

---

## 4. Bộ dữ liệu thử

### `simulate_append(n)` (capacity mặc định = 1)

| # | Dữ liệu | Kết quả mong đợi | Lý do chọn |
|---|---|---|---|
| 1 | n = 1 | (1, 0) | Biên: chưa đầy nên không chép |
| 2 | n = 5 | (8, 7) | Ví dụ trong đề: 1 + 2 + 4 |
| 3 | n = 1000 | (1024, 1023) | Lớn; kiểm tra công thức tổng = 2ᵏ − 1 (mã cũ ra 10) |

Ngoài ra test còn kiểm tra n = 10 → (16, 15), n = 0 → (1, 0), và mọi n = 2ᵏ với k = 1…14 → (2ᵏ, 2ᵏ − 1).

### `log_bytes(log)`

| # | Dữ liệu | Kết quả mong đợi | Lý do chọn |
|---|---|---|---|
| 1 | `[]` | = `sys.getsizeof([])` = 56 | Biên: list rỗng, không có bản ghi |
| 2 | `["x" * 1000]` | 64 + 1.041 = 1.105 (> 1.000) | Bản ghi dài: mã cũ chỉ ra 64 |
| 3 | `[record]` (bản ghi dài trong kịch bản) | 64 + 946 = 1.010 (> 400) | Đúng tình huống nhóm hạ tầng phản ánh |

### `build_log` (bổ sung)

- `["GB2000", …, "GB2004"]` cho ra cùng thứ tự, và là list mới (`is not events`).
- `[]` cho ra `[]`.
- 100.000 sự kiện cho ra 100.000 dòng, đúng phần tử đầu và cuối, chạy < 1 giây.

---

## 5. Kết quả sau khi sửa

`python nhat_ky.py`:

```
1 lần append: (capacity, số tham chiếu đã chép) = (1, 0)
5 lần append: (capacity, số tham chiếu đã chép) = (8, 7)
10 lần append: (capacity, số tham chiếu đã chép) = (16, 15)
1000 lần append: (capacity, số tham chiếu đã chép) = (1024, 1023)
Nhật ký 5 chuyến: ['GB2000', 'GB2001', 'GB2002', 'GB2003', 'GB2004']
Byte của nhật ký 1 bản ghi dài lớn hơn 400: True
Nhật ký 100.000 chuyến: 100000 dòng
```

`pytest -q`: `4 passed`.

Kịch bản chạy thử được bọc trong `if __name__ == "__main__":`. Nhờ vậy khi pytest import `nhat_ky` thì kịch bản không chạy lại, còn `python nhat_ky.py` vẫn in như trên.