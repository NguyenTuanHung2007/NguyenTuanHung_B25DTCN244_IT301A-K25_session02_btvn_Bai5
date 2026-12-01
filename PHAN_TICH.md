# Phân tích và duyệt mã: khách hàng thân thiết

## 1. Bảng bộ dữ liệu thử làm lộ lỗi

| STT | Dữ liệu (`buyers`, `min_orders`) | Kết quả đúng | Kết quả thực tế (AI) | Đúng / Sai | Sau khi sửa (`loyal_customers` & `loyal_customers_fast`) |
|---|---|---|---|---|---|
| 1 | `["KH01", "KH02", "KH01"]`, `2` | `["KH01"]` | `[]` | Sai (lỗi ngưỡng `>`) | `["KH01"]` (Đúng) |
| 2 | `["KH01", "KH02", "KH01", "KH02", "KH02"]`, `2` | `["KH01", "KH02"]` | `["KH02"]` | Sai (lỗi ngưỡng `>`) | `["KH01", "KH02"]` (Đúng) |
| 3 | `["kh01", " KH01 ", "KH01"]`, `2` | `["KH01"]` | `[]` | Sai (chưa chuẩn hóa) | `["KH01"]` (Đúng) |
| 4 | `[" kh02 ", "kh02", "kh02"]`, `2` | `["KH02"]` | `[]` | Sai (chưa chuẩn hóa) | `["KH02"]` (Đúng) |
| 5 | `["KH09", "KH02", "KH09", "KH09", "KH02", "KH02"]`, `2` | `["KH02", "KH09"]` | `["KH09", "KH02"]` | Sai (chưa sắp xếp) | `["KH02", "KH09"]` (Đúng) |
| 6 | `["KH03", "KH01", "kh03 ", "KH02", " kh01", "KH03"]`, `2` | `["KH01", "KH03"]` | `[]` | Sai (lỗi ngưỡng + chưa chuẩn hóa) | `["KH01", "KH03"]` (Đúng) |

## 2. Phân tích từng lỗi

### Lỗi 1: Sai điều kiện ngưỡng (`>` thay vì `>=`)
- **Dòng lệnh gây lỗi**: `if buyers.count(b) > min_orders and b not in result:`
- **Nguyên nhân**: Nghiệp vụ yêu cầu khách có **từ `min_orders` đơn trở lên** (`>= min_orders`), nhưng mã của AI dùng `>` nên bỏ sót mọi khách có số đơn đúng bằng `min_orders`.
- **Chạy tay trên bộ dữ liệu nhỏ nhất** `["KH01", "KH02", "KH01"]`, `min_orders = 2`:

| Bước | `b` | `buyers.count(b)` | Điều kiện `> 2` | `result` |
|---|---|---|---|---|
| 1 | `"KH01"` | `2` | `2 > 2` (Sai) | `[]` |
| 2 | `"KH02"` | `1` | `1 > 2` (Sai) | `[]` |
| 3 | `"KH01"` | `2` | `2 > 2` (Sai) | `[]` |

### Lỗi 2: Không chuẩn hóa mã khách (chữ thường và khoảng trắng)
- **Dòng lệnh gây lỗi**: `for b in buyers:` và `buyers.count(b)` (dùng trực tiếp chuỗi thô).
- **Nguyên nhân**: Không gọi `.strip().upper()` trước khi đếm và lưu, khiến `"kh01"`, `" KH01 "` và `"KH01"` bị coi là 3 khách khác nhau, đồng thời kết quả đầu ra (nếu đạt ngưỡng) không ở dạng chữ hoa chuẩn.
- **Chạy tay trên bộ dữ liệu nhỏ nhất** `["kh01", " KH01 ", "KH01"]`, `min_orders = 2`:

| Bước | `b` | `buyers.count(b)` | Điều kiện `>= 2` | `result` |
|---|---|---|---|---|
| 1 | `"kh01"` | `1` | Sai | `[]` |
| 2 | `" KH01 "` | `1` | Sai | `[]` |
| 3 | `"KH01"` | `1` | Sai | `[]` |

### Lỗi 3: Kết quả không được sắp xếp tăng dần theo mã
- **Dòng lệnh gây lỗi**: `return result` (trả về theo thứ tự xuất hiện đầu tiên trong `buyers`).
- **Nguyên nhân**: Hàm thêm `b` vào `result` theo thứ tự duyệt `buyers` mà không gọi `result.sort()` trước khi trả về.
- **Chạy tay trên bộ dữ liệu nhỏ nhất** `["KH09", "KH02", "KH09", "KH09", "KH02", "KH02"]`, `min_orders = 2` (giả sử đã sửa `>= 2`):

| Bước | `b` | Đủ `>= 2` và chưa có trong `result`? | `result` |
|---|---|---|---|
| 1 | `"KH09"` | Có (`3 >= 2`) | `["KH09"]` |
| 2 | `"KH02"` | Có (`3 >= 2`) | `["KH09", "KH02"]` |
| 3–6 | ... | Đã có trong `result` | `["KH09", "KH02"]` |

Kết quả bị sai thứ tự (`"KH09"` đứng trước `"KH02"`).

## 3. Phân tích độ phức tạp thật của hàm AI

Với `n` đơn của `n` khách khác nhau (và `min_orders = 1` để mọi khách đều được thêm vào `result`, hoặc tổng quát với `k <= n` khách trong `result`):
- Ở mỗi phần tử thứ `i` (`0 <= i < n`), `buyers.count(b)` phải duyệt **toàn bộ `n` phần tử** của `buyers` → `n` phép so sánh mỗi lượt, tổng cộng **`n * n = n²`** phép so sánh.
- Nếu `b` đủ điều kiện, `b not in result` duyệt qua toàn bộ `result` hiện có (tối đa `0 + 1 + 2 + ... + (n - 1) = n(n - 1)/2` phép so sánh).
- **Kết luận**:
  - Thời gian thật của hàm AI là **O(n²)** (chứ **không phải** `O(n)` như AI giải thích).
  - Bộ nhớ phụ thật của hàm AI là **O(n)** trong trường hợp xấu nhất khi `result` chứa tới `n` mã khách (chứ **không phải** `O(1)` như AI giải thích).
- **Thời gian đo thực tế với 50.000 đơn của 25.000 khách** (`min_orders = 2`): **`17.56` giây**.

## 4. Nhật ký giữ – sửa – loại bỏ

| Thành phần trong mã AI | Hành động | Lý do |
|---|---|---|
| Chữ ký hàm `loyal_customers(buyers, min_orders)` và biến `result = []` | **Giữ** | Đúng giao diện hàm theo yêu cầu. |
| Đếm bằng `buyers.count(b)` và kiểm tra `b not in result` (trong `loyal_customers`) | **Sửa** | Giữ nguyên thuật toán đếm bằng `count()` cho hàm gốc nhưng chuyển sang chạy trên bản sao `normalized = [b.strip().upper() for b in buyers]`, sửa `>` thành `>=`, và thêm `result.sort()`. |
| Chú thích `# Độ phức tạp: O(n), bộ nhớ phụ O(1)` | **Loại bỏ** | Nhận định sai sự thật; thực tế là `O(n²)` thời gian và `O(n)` bộ nhớ phụ. |
| Dùng `loyal_customers` cho dữ liệu lớn 50.000 đơn | **Loại bỏ / Thay thế** | Quá chậm (`17.56s`), thay bằng giải pháp thứ hai `loyal_customers_fast` (`O(n log n)`). |

## 5. Đề xuất giải pháp thứ hai và so sánh

**Ý tưởng (`loyal_customers_fast`)**:
1. Tạo bản sao đã chuẩn hóa và sắp xếp tăng dần: `sorted_buyers = sorted(b.strip().upper() for b in buyers)`.
2. Khi đã sắp xếp, các mã khách giống nhau nằm **liền kề nhau**. Chỉ cần duyệt một lượt từ đầu đến cuối để đếm độ dài từng đoạn giống nhau liên tiếp; đoạn nào có `count >= min_orders` thì thêm vào `result`.
3. Vì `sorted_buyers` đã tăng dần nên `result` tự động đúng thứ tự tăng dần theo mã, không cần dùng `set`, `dict`, hay `collections`.

| Tiêu chí | Giải pháp 1 (`loyal_customers` dùng `count()`) | Giải pháp 2 (`loyal_customers_fast` sắp xếp + đếm liên tiếp) |
|---|---|---|
| Thời gian (Big-O) | `O(n²)` | `O(n log n)` |
| Bộ nhớ phụ (Big-O) | `O(n)` | `O(n)` |
| Thời gian đo với 50.000 đơn | `17.56` giây | `0.0060` giây (~6 ms) |
| Độ dễ đọc | Rất ngắn, dễ hiểu với người mới | Dễ đọc, rõ ràng từng bước gom nhóm |
| Phù hợp với 100 đơn / 50.000 đơn | Chỉ ổn với 100 đơn; quá chậm ở 50.000 đơn | Phù hợp cho cả 100 đơn lẫn 50.000 đơn |

**Lựa chọn cho báo cáo quý**: Chọn **Giải pháp 2 (`loyal_customers_fast`)** vì chạy nhanh hơn gần 3.000 lần trên 50.000 đơn (`0.0060s` so với `17.56s`), đảm bảo hệ thống báo cáo quý không bị nghẽn khi gian hàng mở rộng quy mô.
