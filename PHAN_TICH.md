# Phân tích và thiết kế: tốc độ bốc dỡ Gemadept

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ cập bến | Không nhập | Mỗi dòng `"<mã> \| <số container> container"` | — |
| 2. Thêm tàu | `code: str`, `count_text: str` | `"Đã thêm <mã>"` | Mã sai → `"Lỗi: Mã tàu phải có dạng GMD và 2 chữ số"`; trùng → `"Lỗi: Mã tàu đã có: <mã>"`; container ngoài `1..5000` → `"Lỗi: Số container phải là số nguyên từ 1 đến 5000"` |
| 3. Chọn giải pháp | `which: str` (`"1"` hoặc `"2"`) | `"Đang dùng giải pháp <1/2>"` | Khác `"1"`, `"2"` → `"Lỗi: Giải pháp phải là 1 hoặc 2"` |
| 4. Tìm tốc độ nhỏ nhất | `hours_text: str` (`1..10000`) | Giờ từng tàu + `"Tốc độ nhỏ nhất: <s> container/giờ, tổng <h>/<T> giờ"` + `"Giải pháp <g>: <k> lần kiểm tra"` | Giờ sai → `"Lỗi: Số giờ phải là số nguyên từ 1 đến 10000"`; `T < n` → `"Lỗi: Không thể xong <n> tàu trong <T> giờ"`; rỗng → `"Lỗi: Chưa có tàu nào"` (Bẫy 3); `T == n` → trả tàu lớn nhất (Bẫy 2) |
| 5. Đo so sánh hai giải pháp | Không nhập (`sizes=(100, 200, 400)`, `hours=3n`) | Bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms) \| kiểm tra 1 \| kiểm tra 2` | GP2 với `100.000` tàu `< 3s` và `<= 13` lần kiểm tra (Bẫy 5) |
| 6. Thoát | Không nhập | `"Tạm biệt!"` | Lựa chọn ngoài `1–6` → `"Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6."` |

## 2. Luồng chương trình

```text
1. Khởi tạo ships = make_ships(), algo_num = "2", finder = choose("2")
2. Lặp vô hạn:
   - Gọi show_menu(), đọc choice (1-6)
   - Bọc xử lý trong try ... except ValueError as error -> in "Lỗi: <error>"
   - 1: in "<mã> | <count> container" cho từng tàu
   - 2: nhập mã, số container -> add_ship(...) -> in "Đã thêm <mã>"
   - 3: in menu phụ (1, 2) -> finder = choose(option), cập nhật algo_num
   - 4: hours = check_hours(...) -> speed, checks = finder(ships, hours)
        in chi tiết từng tàu, dòng tổng kết và số lần kiểm tra
   - 5: in tiêu đề và chạy benchmark((100, 200, 400))
   - 6: in "Tạm biệt!" rồi break
   - khác: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6."
```

## 3. Hai giải pháp: ý tưởng, tính đơn điệu, mã giả

- **Bảng `hours_needed(ships, speed)` trên dữ liệu mẫu `[340, 125, 610, 90, 455]`:**

  | `speed` | 1 | 30 | 60 | 89 | 90 | 120 | 610 |
  |---|---|---|---|---|---|---|---|
  | `hours_needed` | 1620 | 57 | 30 | 21 | **20** | 16 | 5 |

  → **Tính đơn điệu:** khi `speed` tăng thì `hours_needed` luôn **giảm hoặc giữ nguyên** (không bao giờ tăng).
- **Vì sao đoạn tìm là `[1, max_container]`?**
  - Cận dưới là `1` (tốc độ tối thiểu nguyên dương).
  - Cận trên là `max_container` (`610` với dữ liệu mẫu): ở tốc độ này mỗi tàu chỉ tốn đúng `1` giờ nên tổng giờ đúng bằng số tàu `n` (đã đảm bảo `hours >= n`). Mọi tốc độ lớn hơn `max_container` vẫn tốn `n` giờ nên không bao giờ tối ưu hơn.
- **Giải pháp 1 (`min_speed_v1` — thử lần lượt):**
  - Ý tưởng: thử `speed = 1, 2, 3, ...` cho tới khi `hours_needed(ships, speed) <= hours`.
  - Mã giả:
    ```text
    check_feasible(ships, hours)
    speed = 1; checks = 0
    while True:
        checks += 1
        if hours_needed(ships, speed) <= hours: return (speed, checks)
        speed += 1
    ```
- **Giải pháp 2 (`min_speed_v2` — tìm nhị phân trên đáp án):**
  - Ý tưởng: tận dụng tính đơn điệu, tìm nhị phân trên đoạn `[1, max_container]` để tìm **tốc độ nhỏ nhất** thoả `hours_needed(ships, speed) <= hours`.
  - Mã giả:
    ```text
    check_feasible(ships, hours)
    lo = 1; hi = max(count); best = hi; checks = 0
    while lo <= hi:
        mid = (lo + hi) // 2; checks += 1
        if hours_needed(ships, mid) <= hours:
            best = mid; hi = mid - 1
        else:
            lo = mid + 1
    return (best, checks)
    ```

## 4. Giải pháp 2: bất biến, chạy tay 20 giờ

- **Câu bất biến vòng lặp:** Sau mỗi bước, **`best` luôn là một tốc độ đã kiểm chứng kịp (`hours_needed(ships, best) <= hours`)**, và mọi tốc độ lớn hơn `hi` đều đã được xét (nếu kịp thì không nhỏ hơn `best`), còn mọi tốc độ nhỏ hơn `lo` đều **không kịp**. Do đó khi `lo > hi`, `best` chắc chắn là tốc độ nhỏ nhất.
- **Chạy tay trên `make_ships()` với `hours = 20` (`[lo, hi] = [1, 610]`):**

  | Bước | `lo` | `hi` | `mid` | `hours_needed` | Kịp (`<= 20`)? | `best` mới | Đoạn tiếp theo |
  |---|---|---|---|---|---|---|---|
  | 1 | 1 | 610 | 305 | 8 | Có | 305 | `[1, 304]` |
  | 2 | 1 | 304 | 152 | 13 | Có | 152 | `[1, 151]` |
  | 3 | 1 | 151 | 76 | 24 | Không | 152 | `[77, 151]` |
  | 4 | 77 | 151 | 114 | 16 | Có | 114 | `[77, 113]` |
  | 5 | 77 | 113 | 95 | 19 | Có | 95 | `[77, 94]` |
  | 6 | 77 | 94 | 85 | 22 | Không | 95 | `[86, 94]` |
  | 7 | 86 | 94 | 90 | 20 | Có | **90** | `[86, 89]` |
  | 8 | 86 | 89 | 87 | 22 | Không | 90 | `[88, 89]` |
  | 9 | 88 | 89 | 88 | 21 | Không | 90 | `[89, 89]` |
  | 10 | 89 | 89 | 89 | 21 | Không | 90 | `[90, 89]` (dừng) |

  → Kết quả: **`90` container/giờ** sau đúng **`10` lần kiểm tra** (`hours_needed(90) = 20 <= 20 < 21 = hours_needed(89)`).

## 5. So sánh 5 tiêu chí và số đo

Phiên bản Python, máy đo: Python 3.13.12, Windows 11 (NT 10.0.26200), hạt giống `random.Random(20)`, `hours = 3n`.

| n | giải pháp 1 (ms) | giải pháp 2 (ms) | kiểm tra 1 | kiểm tra 2 |
|---|---|---|---|---|
| 100 | 9.3 | 0.1 | 894 | 13 |
| 200 | 19.3 | 0.3 | 934 | 12 |
| 400 | 36.7 | 0.5 | 962 | 12 |

| Tiêu chí | Giải pháp 1 (`min_speed_v1`) | Giải pháp 2 (`min_speed_v2`) |
|---|---|---|
| Thời gian (Big-O) | `O(n × M)` (`M = max_container`) | **`O(n × log M)`** |
| Bộ nhớ phụ | `O(1)` | `O(1)` |
| Kết quả đo (`n = 400`) | `36.7 ms` (`962` lần kiểm tra) | **`0.5 ms` (`12` lần kiểm tra — nhanh hơn ~73×)** |
| Độ dễ đọc, dễ bảo trì | Rất ngắn, dễ hiểu | Rõ ràng với bất biến `best`, chỉ dài hơn vài dòng |
| Phù hợp bối cảnh | Chậm khi `M` lớn (`5.000`) và `n` lớn (`100.000`) | Đáp ứng tức thì `100.000` tàu với tối đa `13` lần kiểm tra |

## 6. Lựa chọn

Chọn **Giải pháp 2 (`min_speed_v2`)** làm giải pháp mặc định cho cảng Gemadept vì cùng bộ nhớ phụ `O(1)` nhưng giảm số lần gọi `hours_needed` từ tuyến tính `M` (gần `1.000` lần) xuống lôgarit `log₂(M)` (tối đa **`13` lần** dù có `100.000` tàu), giúp điều độ viên nhận kết quả gần như tức thì.
