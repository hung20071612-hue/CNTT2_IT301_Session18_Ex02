# Phân tích và thiết kế: hợp nhất đơn flash sale Shopee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem đơn của hai máy chủ | Lựa chọn `"1"` (`str`) | `Máy chủ A:` và `Máy chủ B:` kèm danh sách đơn `<stt>. <HH:MM:SS> \| <mã> \| <sl> sp` | Bẫy 3: dữ liệu gốc luôn giữ nguyên |
| 2. Chọn giải pháp hợp nhất | `"1"` hoặc `"2"` (`str`) | `Đang dùng giải pháp <1\|2>` | Sai giá trị: `Lỗi: Giải pháp phải là 1 hoặc 2` (giữ nguyên giải pháp đang dùng) |
| 3. Xem danh sách hợp nhất | Lựa chọn `"3"` (`str`) | Danh sách đơn hợp nhất + dòng `Giải pháp <g>: <n> đơn, <c> phép so sánh` | Bẫy 1: `10:00:03` → `SP10004`, `SP10005` (A) trước `SP10003` (B). Bẫy 2: hai giải pháp cùng kết quả. Bẫy 3: trả list mới kể cả khi một máy chủ rỗng (`merge_v2` đếm `0` phép so sánh). Bẫy 5: `merge_v2` chạy 200.000 đơn < 2s |
| 4. Phân bổ hàng | Số hàng trong kho (`str`) | Từng dòng `<mã> nhận <k> sp` và `Giao cho <n> đơn` | Bẫy 4: hết hàng giữa đơn → đơn cuối nhận phần còn lại, bỏ các đơn sau. Số hàng sai (`"0"`, `"100001"`, `"2.5"`, `"x"`, `""`): `Lỗi: Số hàng phải là số nguyên từ 1 đến 100000` |
| 5. Đo so sánh hai giải pháp | Lựa chọn `"5"` (`str`) | Bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms) \| so sánh 1 \| so sánh 2` với `n = 2000, 4000, 8000` | Hạt giống `18`, mỗi máy chủ `n/2` đơn |
| 6. Thoát / nhập sai | `"6"` hoặc khác (`str`) | `Tạm biệt!` và thoát | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

1. Khởi tạo `server_a, server_b = make_servers()`, đặt mặc định `solution = "2"`, `merger = choose("2")`.
2. Lặp vô hạn: gọi `show_menu()`, đọc `choice = input("Chọn chức năng (1-6): ").strip()`.
3. Trong khối `try ... except ValueError as error:` (nếu lỗi in `Lỗi: {error}`):
   - Nhánh `"1"`: in đơn của `server_a` và `server_b`.
   - Nhánh `"2"`: in menu phụ, đọc `new_solution`, gọi `choose(new_solution)`; hợp lệ mới cập nhật `solution, merger`.
   - Nhánh `"3"`: gọi `merger(server_a, server_b)`, in danh sách và số phép so sánh.
   - Nhánh `"4"`: hợp nhất theo giải pháp hiện tại, nhập số hàng, gọi `allocate`, in từng đơn nhận và tổng số đơn giao.
   - Nhánh `"5"`: gọi `benchmark()` và in bảng so sánh.
   - Nhánh `"6"`: in `Tạm biệt!` rồi `break`.
   - Nhánh khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`.

## 3. Hai giải pháp: ý tưởng, hình, mã giả

- **Giải pháp 1 (`merge_v1`):** nối hai danh sách `server_a + server_b` (A đứng trước) rồi chạy lại Merge sort tự viết, ổn định (dùng `<=` khi trộn), đếm số phép so sánh thời điểm.
- **Giải pháp 2 (`merge_v2`):** tận dụng hai danh sách đã xếp sẵn, dùng hai con trỏ `i`, `j` đi một lượt để trộn trực tiếp vào list mới (không xếp lại).

**Hình hợp nhất 8 đơn mẫu (mỗi bước GP2 chọn đơn có thời điểm `<=`):**
```text
A: [01:SP10001, 03:SP10004, 03:SP10005, 07:SP10008]
B: [02:SP10002, 03:SP10003, 05:SP10006, 06:SP10007]

1) 01 <= 02 -> SP10001 (A)    5) 07 > 03  -> SP10003 (B)
2) 03 > 02  -> SP10002 (B)    6) 07 > 05  -> SP10006 (B)
3) 03 <= 03 -> SP10004 (A)    7) 07 > 06  -> SP10007 (B)
4) 03 <= 03 -> SP10005 (A)    +) Còn dư A -> SP10008 (A)

Kết quả: [SP10001, SP10002, SP10004, SP10005, SP10003, SP10006, SP10007, SP10008]
```

**Mã giả:**
```text
_merge_lists(left, right):
  result = []; i = 0; j = 0; count = 0
  while i < len(left) and j < len(right):
    count += 1
    if left[i].time <= right[j].time:
      result.append(left[i]); i += 1
    else:
      result.append(right[j]); j += 1
  result.extend(left[i:]); result.extend(right[j:])
  return result, count

merge_v1(A, B): return _merge_sort_count(A + B)
merge_v2(A, B): return _merge_lists(A, B)
```

## 4. Số phép so sánh; tính ổn định của giải pháp 1

- **Dữ liệu mẫu 8 đơn:**
  - **Giải pháp 1 (`15` phép so sánh):** chia thành `[SP10001, SP10004, SP10005, SP10008]` và `[SP10002, SP10003, SP10006, SP10007]`. Tầng lá: 4 lần trộn 1+1 = 4 phép (`1+1+1+1`). Tầng giữa: 2 lần trộn 2+2 = 4 phép (`2+2`). Tầng gốc: 1 lần trộn 4+4 = 7 phép. Tổng = `4 + 4 + 7 = 15`.
  - **Giải pháp 2 (`7` phép so sánh):** thực hiện đúng 7 lần so sánh ở bước 1–7, phần dư `SP10008` nối thẳng không cần so.
- **Theo tổng số đơn $n$:**
  - Giải pháp 1: $O(n \log n)$ phép so sánh (xấp xỉ $n \log_2 n$).
  - Giải pháp 2: $O(n)$ phép so sánh (tối đa $n - 1$, tối thiểu $n/2$ khi hai danh sách đều dài $n/2$).
- **Vì sao giải pháp 1 vẫn giữ quy định "cùng thời điểm thì máy chủ A trước":** vì ta nối `server_a + server_b` nên mọi đơn của A luôn đứng trước mọi đơn của B trong danh sách đầu vào; kết hợp với Merge sort **ổn định** (trong `_merge_lists` dùng dấu `<=`, khi hai phần tử bằng thời điểm luôn ưu tiên phần tử ở nửa trái tức đứng trước trong danh sách gốc), các đơn của A (`SP10004`, `SP10005`) chắc chắn luôn đứng trước đơn của B (`SP10003`).

## 5. So sánh 5 tiêu chí và số đo

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ | Chậm hơn: $O(n \log n)$ (55,451 phép so, 36.6 ms ở `n=8000`) | Nhanh hơn nhiều: $O(n)$ (7,995 phép so, 4.0 ms ở `n=8000`; 200,000 đơn chỉ **79.7 ms**) |
| Bộ nhớ | $O(n)$ (thêm bộ nhớ tạo các list con khi đệ quy + ngăn xếp $O(\log n)$) | $O(n)$ (chỉ cấp phát đúng 1 list kết quả) |
| Độ dễ đọc | Khó đọc hơn (cần đệ quy chia đôi + trộn) | Rất dễ đọc (một vòng `while` hai con trỏ) |
| Dễ bảo trì | Tốt (tách hàm `_merge_sort_count` và `_merge_lists`) | Tốt nhất (logic ngắn gọn, ít nhánh) |
| Phù hợp bối cảnh | Thừa công khi hai máy chủ đã xếp sẵn | Tối ưu cho flash sale lượng đơn lớn từ máy chủ đã xếp theo thời gian |

| n | giải pháp 1 (ms) | giải pháp 2 (ms) | so sánh 1 | so sánh 2 |
|---|---|---|---|---|
| 2000 | 7.1 | 0.6 | 11795 | 1931 |
| 4000 | 16.8 | 2.0 | 25699 | 3971 |
| 8000 | 36.6 | 4.0 | 55451 | 7995 |

Phiên bản Python, máy đo: Python 3.10.16, Linux x86_64 (có thể chạy lại chức năng 5 trên máy cá nhân để cập nhật số ms máy bạn).

## 6. Lựa chọn

- Chọn **Giải pháp 2 (`merge_v2`)** vì tận dụng đúng tính chất đã xếp sẵn của hai máy chủ: cùng kết quả nhưng ở `n = 8000` số phép so sánh giảm **6.94 lần** (`55,451` → `7,995`) và tốc độ nhanh hơn **9.15 lần** (`36.6 ms` → `4.0 ms`), đồng thời hợp nhất `200,000` đơn chỉ mất `79.7 ms` (`199,294` phép so sánh, đạt `< 2s`).
- **Khi nào giải pháp 1 vẫn cần:** khi một hoặc cả hai máy chủ gửi dữ liệu **chưa được sắp xếp** theo thời điểm (ví dụ lỗi đồng bộ log hoặc ghi lệch thứ tự), vì `merge_v2` chỉ cho kết quả đúng khi cả hai đầu vào đã có thứ tự tăng dần.
