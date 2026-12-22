# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng dem += 1 đang đếm gì

| Hàm | Vị trí bộ đếm | Thực ra đếm |
|---|---|---|
| `selection_sort_dem` | Ngoài vòng `for j`, cuối mỗi lượt của vòng `for i` | Số lượt của vòng ngoài (`n - 1` lần đổi chỗ cuối lượt) |
| `bubble_sort_dem` | Bên trong khối `if a[j] > a[j + 1]:` | Số lần đổi chỗ hai phần tử kề nhau |
| `insertion_sort_dem` | Bên trong thân vòng `while j >= 0 and a[j] > key:` | Số lần dịch phần tử sang phải (`a[j + 1] = a[j]`) |

## 2. Selection trên list đã xếp

Với `[12, 18, 25, 31, 40]` (`n = 5`), số lần vòng trong `for j` chạy ở từng lượt là:
- `i = 0`: `j` chạy từ `1` đến `4` (4 lần)
- `i = 1`: `j` chạy từ `2` đến `4` (3 lần)
- `i = 2`: `j` chạy từ `3` đến `4` (2 lần)
- `i = 3`: `j` chạy tại `4` (1 lần)

Tổng số phép so sánh thật là `4 + 3 + 2 + 1 = 10` (mã cũ chỉ báo `4` vì đặt bộ đếm ở vòng ngoài).

## 3. Bubble trên list gần xếp xong

Chạy trên `[12, 25, 18, 31, 40]`:
- Lượt `i = 0`: so `(12, 25)` không đổi; so `(25, 18)` đổi chỗ thành `[12, 18, 25, 31, 40]` (`swapped = True`); so `(25, 31)` không đổi; so `(31, 40)` không đổi (4 lần so, 1 lần đổi).
- Lượt `i = 1`: so `(12, 18)` không đổi; so `(18, 25)` không đổi; so `(25, 31)` không đổi. Cuối lượt `swapped = False` nên `break` dừng sớm (3 lần so, 0 lần đổi).

Số phép so sánh thật là `4 + 3 = 7`, còn mã hiện tại báo `1`.

## 4. Insertion trên list gần xếp xong

Chạy mã hiện tại trên `[12, 25, 18, 31, 40]`:
- `i = 1` (`key = 25`): `j = 0` so `12 > 25` sai -> dừng do điều kiện `a[j] > key` sai.
- `i = 2` (`key = 18`): `j = 1` so `25 > 18` đúng (dịch `25`, `dem = 1`), `j = 0` so `12 > 18` sai -> dừng do `a[j] > key` sai.
- `i = 3` (`key = 31`): `j = 2` so `25 > 31` sai -> dừng do `a[j] > key` sai.
- `i = 4` (`key = 40`): `j = 3` so `31 > 40` sai -> dừng do `a[j] > key` sai.

Cả 4 lượt đều thoát vòng `while` ở lối ra `a[j] > key` sai. Vì `dem += 1` nằm trong thân vòng lặp nên lần so làm vòng dừng không được đếm (so thật `5` lần nhưng mã cũ chỉ báo `1`).

## 5. Vì sao dòng xếp ngược trùng số đúng

Trên list xếp ngược `[40, 31, 25, 18, 12]`:
- Với Bubble sort, mọi cặp đem ra so đều thỏa `a[j] > a[j + 1]` nên lần so nào cũng đổi chỗ; số lần đổi chỗ bằng đúng số lần so (`10`).
- Với Insertion sort, ở mỗi lượt `key` nhỏ hơn mọi phần tử đứng trước nên `a[j] > key` luôn đúng cho tới hết mảng bên trái, vòng `while` chỉ dừng khi `j = -1` (do `j >= 0` sai, không còn so `a[j] > key`); không có lần so phần tử nào trả về `False` nên số lần dịch bằng đúng số lần so (`10`).

## 6. Bảng sau khi sửa và thuật toán nên dùng

| Dữ liệu | Selection | Bubble | Insertion |
|---|---|---|---|
| đã xếp | 10 | 4 | 4 |
| gần xếp xong | 10 | 7 | 5 |
| xáo trộn | 10 | 9 | 8 |
| xếp ngược | 10 | 10 | 10 |

- Đã xếp: dùng Insertion sort (hoặc Bubble sort có cờ) vì chỉ mất `n - 1` phép so sánh; ưu tiên Insertion sort vì gọn hơn.
- Gần xếp xong: dùng Insertion sort vì tốn ít phép so sánh nhất, chỉ dịch vài phần tử lệch chỗ.
- Xáo trộn: nên dùng Insertion sort vì trung bình dừng vòng dịch sớm ở từng lượt, ít phép so sánh hơn hai hàm kia.
- Xếp ngược: cả ba đều tốn `n(n - 1) / 2` phép so sánh, nhưng Selection sort tốn ít thao tác ghi/đổi chỗ nhất (tối đa `n - 1` lần đổi chỗ thay vì `n(n - 1) / 2` lần đổi chỗ hoặc dịch).

## 7. Đếm thêm j >= 0

Nếu đếm cả điều kiện `j >= 0` trong Insertion sort, mỗi lần so `a[j] > key` đều có 1 lần kiểm tra `j >= 0` đúng ngay trước đó, và lượt nào dịch lùi hết về đầu mảng (`j = -1`) sẽ cộng thêm 1 lần kiểm tra `j >= 0` sai nữa. Tổng số đếm tăng lên xấp xỉ gấp đôi: list đã xếp tăng từ `n - 1` lên `2(n - 1)`, list xếp ngược tăng từ `n(n - 1) / 2` lên `n(n - 1) + (n - 1) = n^2 - 1`.

Kết luận "gấp đôi `n` thì số đếm gấp bao nhiêu lần" không đổi: khi đã xếp vẫn bậc `O(n)` (gấp đôi `n` thì số đếm gấp khoảng 2 lần), khi xếp ngược và trung bình vẫn bậc `O(n^2)` (gấp đôi `n` thì số đếm gấp khoảng 4 lần), vì hệ số hằng triệt tiêu khi lập tỉ số.

## 8. Bộ dữ liệu thử

| Dữ liệu | Selection | Bubble | Insertion |
|---|---|---|---|
| List rỗng `[]` | 0 | 0 | 0 |
| Một phần tử `[7]` | 0 | 0 | 0 |
| 100 phần tử đã xếp `list(range(100))` | 4950 | 99 | 99 |
| 100 phần tử xếp ngược `list(range(100, 0, -1))` | 4950 | 4950 | 4950 |
