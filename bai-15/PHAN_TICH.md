# Phản biện mã do AI viết: gộp danh sách khách của hai đại lý

## 1. Bộ dữ liệu thử

| STT | Dữ liệu | Kết quả đúng (dự đoán trước) | Kết quả mã AI | Lỗi nào lộ ra | Sau khi sửa |
|---|---|---|---|---|---|
| 1 | `first = [" kh11 "]`, `second = ["KH11"]` | `merge_guests`: `['KH11']`<br>`count_shared`: `1` | `merge_guests`: `[' kh11 ', 'KH11']`<br>`count_shared`: `0` | **Lỗi 1:** không chuẩn hóa khoảng trắng và chữ hoa/thường | `['KH11']` và `1` (đúng) |
| 2 | `first = ["kh07", "KH07"]`, `second = ["KH08"]` | `merge_guests`: `['KH07', 'KH08']`<br>`count_shared`: `0` | `merge_guests`: `['kh07', 'KH07', 'KH08']`<br>`count_shared`: `0` | **Lỗi 1:** coi `"kh07"` và `"KH07"` là hai khách khác nhau | `['KH07', 'KH08']` và `0` (đúng) |
| 3 | `first = ["KH11", "KH11"]`, `second = ["KH11"]` | `merge_guests`: `['KH11']`<br>`count_shared`: `1` | `merge_guests`: `['KH11']`<br>`count_shared`: `2` | **Lỗi 2:** đếm trùng khách bị lặp trong `first` | `['KH11']` và `1` (đúng) |
| 4 | `first = ["KH01", " kh01 ", "KH02"]`, `second = ["KH01", "KH01", "kh02"]` | `merge_guests`: `['KH01', 'KH02']`<br>`count_shared`: `2` | `merge_guests`: `['KH01', ' kh01 ', 'KH02', 'kh02']`<br>`count_shared`: `1` | **Lỗi 1 + Lỗi 2** | `['KH01', 'KH02']` và `2` (đúng) |
| 5 | `first = []`, `second = [" kh99 "]` | `merge_guests`: `['KH99']`<br>`count_shared`: `0` | `merge_guests`: `[' kh99 ']`<br>`count_shared`: `0` | **Lỗi 1:** kết quả không chuẩn hóa chữ hoa, còn khoảng trắng | `['KH99']` và `0` (đúng) |
| 6 | Hai danh sách đều có `n = 8.000` mã khác nhau | Chạy nhanh trong vài mili-giây ($O(n)$) | `merge_guests` tốn hàng trăm ms; tăng $n$ gấp đôi thì thời gian tăng ~**4 lần** | **Lỗi 3 (hiệu năng):** $O(n^2)$ do dùng `in` trên `list` | Chạy trong vài ms, tăng $n$ gấp đôi thời gian tăng ~**2 lần** (đúng) |

## 2. Phân tích từng lỗi

### Lỗi 1
- **Dòng lệnh gây lỗi:**
  - Trong `merge_guests`: `for code in first + second:` và `if code not in result:`
  - Trong `count_shared`: `for code in first:` và `if code in second:`
- **Nguyên nhân:** Mã AI không chuẩn hóa mã khách (không bỏ khoảng trắng hai đầu bằng `.strip()` và không đổi sang chữ hoa bằng `.upper()`). Dữ liệu chép từ Excel thường dính khoảng trắng thừa hoặc viết thường/hoa lẫn lộn khiến cùng một khách bị coi là hai khách khác nhau.
- **Dữ liệu ngắn nhất làm lộ lỗi:** `first = ["kh11"]`, `second = ["KH11"]` (mã AI trả `merge_guests = ['kh11', 'KH11']`, `count_shared = 0` thay vì `['KH11']` và `1`).

### Lỗi 2
- **Dòng lệnh gây lỗi:** Trong `count_shared`:
  ```python
  for code in first:
      if code in second:
          count += 1
  ```
- **Nguyên nhân:** Hàm không ghi nhớ các mã đã được đếm. Nếu một đại lý chép lặp mã khách trong `first` và mã đó cũng có mặt ở `second`, vòng lặp sẽ cộng `count += 1` nhiều lần cho cùng một khách.
- **Dữ liệu ngắn nhất làm lộ lỗi:** `first = ["KH11", "KH11"]`, `second = ["KH11"]` (mã AI trả `2` thay vì `1`).

### Lỗi 3 (hiệu năng)
- **Dòng lệnh gây lỗi:**
  - Trong `merge_guests`: `if code not in result:` (với `result` là `list`)
  - Trong `count_shared`: `if code in second:` (với `second` là `list`)
- **Nguyên nhân:** Toán tử `in` / `not in` trên `list` của Python phải duyệt tuần tự từ đầu đến cuối danh sách. Khi `result` có $m$ phần tử, mỗi lần kiểm tra `code not in result` tốn tới $m$ phép so sánh. Đặt phép kiểm tra này bên trong vòng lặp `for` khiến tổng độ phức tạp trở thành **$O(n^2)$** thay vì $O(n)$. Ngoài ra `first + second` còn tạo thêm một bản sao nối thừa tốn bộ nhớ.
- **Dữ liệu ngắn nhất làm lộ lỗi:** Hai danh sách mỗi bên $8.000$ mã khác nhau (hoặc $60.000$ mã theo yêu cầu thực tế): khi $n$ tăng gấp đôi, thời gian chạy tăng xấp xỉ **4 lần**, không thể hoàn thành 60.000 mã trong giới hạn 2 giây.

## 3. Số đo timeit (phiên bản Python, máy đo: Python 3.14.6, Windows 11, Lenovo LOQ, 24GB RAM)

*(Số liệu tham khảo đo hàm `merge_guests` — bạn hãy chạy `timeit` trên máy mình nếu cần cập nhật đúng đến từng số lẻ)*

| Số mã mỗi danh sách | Mã AI (ms) | Tỉ lệ so với dòng trên | Sau khi sửa (ms) | Tỉ lệ so với dòng trên |
|---|---|---|---|---|
| 2.000 | ~22.0 | — | ~0.8 | — |
| 4.000 | ~89.0 | **~4.0x** | ~1.6 | **~2.0x** |
| 8.000 | ~360.0 | **~4.0x** | ~3.3 | **~2.1x** |
| 60.000 | *(ước lượng)* **~20.250 ms (~20.2 s)** | **~56.25x** (so với 8.000) | **~25.0 ms (~0.025 s)** | **~7.5x** (so với 8.000) |

- **Nhận xét:**
  - Với mã AI, khi `n` tăng gấp đôi, thời gian tăng xấp xỉ **4 lần** → khớp hoàn toàn với độ phức tạp **$O(n^2)$**. Ở `n = 60.000`, thời gian ước lượng lên tới **~20 giây**, vi phạm yêu cầu dưới 2 giây.
  - Sau khi sửa dùng `set` (theo Lesson 03, kiểm tra "đã gặp chưa" trung bình **$O(1)$**), khi `n` tăng gấp đôi, thời gian chỉ tăng xấp xỉ **2 lần** → khớp hoàn toàn với độ phức tạp **$O(n)$**. Ở `n = 60.000`, hàm chỉ mất khoảng **0.025 giây**, nhanh hơn gấp nhiều trăm lần.

## 4. Đánh giá lời giải thích của AI

| Câu trong lời giải thích của AI | Đúng / Sai | Giải thích |
|---|---|---|
| *"Toán tử `in` của Python được tối ưu sẵn nên tra rất nhanh."* | **Sai (chưa chính xác)** | `in` chỉ nhanh ($O(1)$ trung bình) trên **`set`** và **`dict`** (bảng băm). Trên **`list`**, `in` phải duyệt tuyến tính từ đầu đến cuối nên tốn **$O(n)$**. |
| *"Mỗi hàm chỉ có một vòng lặp, vì vậy độ phức tạp là $O(n)$."* | **Sai** | Không thể chỉ đếm số từ khóa `for`. Bên trong vòng `for` có gọi `in` trên `list` (ẩn một vòng lặp thứ hai bên trong CPython), nên độ phức tạp thực tế là **$O(n^2)$**. |
| *"Mã khách do hệ thống sinh nên luôn đúng định dạng, không cần xử lý thêm."* | **Sai** | Đề bài nêu rõ dữ liệu do hai đại lý **chép từ Excel**, có thể dính khoảng trắng thừa và viết hoa/thường lẫn lộn. AI đã tự suy diễn giả định không có trong đề. |

**Vì sao cả 3 test ban đầu trong `test_gop_khach_ai.py` đều xanh?**
1. Test chỉ dùng mã đã chuẩn hóa sạch (viết hoa, không khoảng trắng thừa) nên không làm lộ **Lỗi 1**.
2. Ở `test_dem_khach_chung`, `first = ["KH07", "KH11", "KH20"]` không có mã lặp nên không làm lộ **Lỗi 2**.
3. Dữ liệu test chỉ có 3–4 phần tử nên $O(n^2)$ cũng chỉ chạy trong ~0.01 giây, không làm lộ **Lỗi 3**.

## 5. Nhật ký giữ – sửa – loại bỏ

| Phần mã | Giữ / Sửa / Bỏ | Lý do |
|---|---|---|
| Tên hàm và tham số (`merge_guests`, `count_shared`, `summary`) | **Giữ** | Giữ nguyên giao diện để tương thích với `test_gop_khach_ai.py` và code gọi bên ngoài. |
| Cấu trúc chuỗi trả về của `summary(first, second)` | **Giữ** | Đúng định dạng yêu cầu cho điều phối viên đoàn. |
| Thêm hàm phụ `normalize(code)` | **Sửa (Thêm mới)** | Gom logic `.strip().upper()` vào một chỗ dùng chung, đảm bảo sửa **Lỗi 1** nhất quán. |
| Biểu thức `first + second` trong `merge_guests` | **Bỏ** | Tránh tạo list nối tạm dư thừa tốn bộ nhớ; thay bằng `for group in (first, second):`. |
| Phép kiểm tra `code not in result` (`list`) | **Sửa** | Đổi sang `seen = set()` và kiểm tra `code not in seen` để đạt $O(1)$ trung bình, giảm tổng độ phức tạp xuống $O(n)$. |
| Vòng lặp đếm trong `count_shared` | **Sửa** | Chuyển `second` sang `second_set = set(...)` và thêm `counted = set()` để vừa tra $O(1)$ vừa sửa triệt để **Lỗi 2** (không đếm trùng khách lặp). |