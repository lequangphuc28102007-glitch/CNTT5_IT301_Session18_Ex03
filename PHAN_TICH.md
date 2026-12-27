# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch theo tiêu chí | Tiêu chí `str` (`"1"`, `"2"`, `"3"`) | Danh sách 6 suất chiếu đánh số theo thứ tự của tiêu chí đã chọn, không làm thay đổi lịch gốc | `Lỗi: Tiêu chí phải là 1, 2 hoặc 3` |
| 2. Đặt vé | Mã suất `str` (không phân biệt hoa/thường), số vé `str` | `Đã đặt vé suất <mã>, còn <n> ghế` | `Lỗi: Không có suất <mã>`, `Lỗi: Suất <mã> đã hết vé`, `Lỗi: Số vé phải từ 1 đến <ghế trống>` |
| 3. Xem suất còn vé | Không có | Danh sách các suất có `ghế trống > 0`, xếp theo tiêu chí 1 (giờ tăng, cùng giờ phòng tăng) | Suất đã về 0 ghế sẽ không còn xuất hiện trong danh sách |
| 4. Thoát | `"4"` | `Tạm biệt!` | Lựa chọn ngoài 1-4 in: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách `shows = make_shows()`.
2. Lặp vô hạn:
   - Gọi `show_menu()` và đọc `choice = input(...).strip()`.
   - Nếu `choice == "1"`: in menu phụ tiêu chí, đọc tiêu chí, gọi `sort_shows(shows, criterion)` trong khối `try...except ValueError` rồi in bằng `show_rows()`.
   - Nếu `choice == "2"`: đọc mã suất và số vé, gọi `book(shows, code, seats_text)` trong khối `try...except ValueError`, thành công thì in xác nhận.
   - Nếu `choice == "3"`: gọi `still_open(shows)` và in bằng `show_rows()`.
   - Nếu `choice == "4"`: in `Tạm biệt!` và thoát vòng lặp (`break`).
   - Các trường hợp khác: in thông báo lựa chọn không hợp lệ.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

- **Tiêu chí 1 (theo giờ chiếu):** `(s[2], s[3])` → `(giờ, phòng)`.
- **Tiêu chí 2 (nhiều ghế trống nhất):** `(-s[4], s[2], s[3])` → `(-ghế trống, giờ, phòng)`.
- **Tiêu chí 3 (theo tên phim):** `(s[1], s[2])` → `(tên phim, giờ)`.

Python so sánh hai tuple theo thứ tự từ điển (từng phần tử từ trái sang phải). Nếu phần tử thứ nhất khác nhau thì kết luận ngay; nếu bằng nhau thì tiếp tục so sánh phần tử thứ hai, cứ thế cho đến khi phân định được.

**Chạy tay tiêu chí 2 trên 6 suất mẫu:**
- `S01`: `(-42, "19:30", 3)`
- `S02`: `(-120, "09:15", 1)`
- `S03`: `(-42, "09:15", 2)`
- `S04`: `(0, "21:50", 1)`
- `S05`: `(-80, "14:00", 2)`
- `S06`: `(-42, "19:30", 1)`

Sắp xếp tăng dần theo tuple khóa ta được:
1. `S02`: `(-120, "09:15", 1)` — 120 ghế
2. `S05`: `(-80, "14:00", 2)` — 80 ghế
3. `S03`: `(-42, "09:15", 2)` — 42 ghế, sớm hơn 19:30
4. `S06`: `(-42, "19:30", 1)` — 42 ghế, 19:30, phòng 1 < phòng 3
5. `S01`: `(-42, "19:30", 3)` — 42 ghế, 19:30, phòng 3
6. `S04`: `(0, "21:50", 1)` — 0 ghế

## 4. Vì sao `reverse=True` sai

Nếu dùng khóa `(ghế trống, giờ, phòng)` kết hợp `reverse=True`, Python sẽ đảo chiều toàn bộ các phần tử trong tuple (cả số ghế, giờ chiếu lẫn số phòng). Ở nhóm cùng 42 ghế, thứ tự sẽ bị đảo ngược thành:
- `S01 | 19:30 | P3 | 42 ghế`
- `S06 | 19:30 | P1 | 42 ghế`
- `S03 | 09:15 | P2 | 42 ghế`

Thứ tự này sai yêu cầu vì suất chiếu muộn (19:30) lại hiện trước suất sớm (09:15), và phòng 3 lại hiện trước phòng 1.

## 5. Big-O, `sorted` và `list.sort()`

- **Độ phức tạp của `sort_shows`:** $O(n \log n)$ nhờ thuật toán Timsort của Python, đủ nhanh để xếp 20.000 suất chiếu trong chưa đầy 2 giây.
- **Sự khác biệt:** `sorted(shows, ...)` tạo và trả về một `list` mới, giữ nguyên thứ tự gốc của `shows`; còn `shows.sort(...)` sắp xếp tại chỗ (in-place) làm thay đổi trực tiếp list gốc và trả về `None`.