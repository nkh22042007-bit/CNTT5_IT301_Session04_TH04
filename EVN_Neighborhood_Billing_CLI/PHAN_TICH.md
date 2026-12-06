# PHÂN TÍCH VÀ THIẾT KẾ

## EVN Neighborhood Billing CLI – IT301 Session 04 TH04

### 1. Mô hình dữ liệu

- Mỗi hộ: `[mã khách hàng, tên chủ hộ, chỉ số cũ, chỉ số mới]`.
- `customers`: danh sách các hộ. `make_customers()` tạo bản sao dữ liệu mẫu.
- Điện tiêu thụ: `usage(customer) = customer[3] - customer[2]` (kWh).
- Bảng `TIERS`: `[(50, 1893), (50, 1956), (100, 2271), (100, 2860), (100, 3197), (None, 3302)]`. Mỗi bộ gồm số kWh tối đa của bậc và đơn giá (đồng/kWh); `None` nghĩa là không giới hạn. Giá minh họa chưa có VAT.
- `money(amount)` định dạng tiền bằng dấu chấm phân cách hàng nghìn và chữ `đ`.

| Mã | Chủ hộ | Cũ | Mới | kWh | Tiền |
|---|---|---:|---:|---:|---:|
| PE001 | Nguyễn Văn Hòa | 1200 | 1430 | 230 | 505.350đ |
| PE002 | Trần Thị Lan | 880 | 920 | 40 | 75.720đ |
| PE003 | Lê Minh Tâm | 5040 | 5440 | 400 | 1.025.250đ |
| PE004 | Đỗ Khánh Vy | 300 | 300 | 0 | 0đ |

### 2. Input/Output và các bẫy dữ liệu

| Chức năng | Input | Output thông thường | Bẫy và cách xử lý |
|---|---|---|---|
| 1.1. Xem mọi hộ | Chọn `1` trong menu phụ | Mỗi hộ một dòng: `<mã> \| <tên> \| <kWh> kWh \| <tiền>` | Ranh giới 50, 51, 400, 401 kWh tính đúng bậc; 0 kWh in `0đ`. |
| 1.2. Xem chi tiết | Chọn `2`, nhập mã khách hàng | `Bậc <i>: <kWh> kWh = <tiền>` cho từng bậc có sử dụng | Chuẩn hóa mã bằng `strip().upper()`; nếu 0 kWh in `Tháng này không dùng điện.`; mã không tồn tại in `Lỗi: Không có khách hàng <MÃ>`. |
| 2. Ghi chỉ số mới | Mã khách hàng, chuỗi chỉ số mới | Ví dụ PE004, 350: `Đã ghi PE004: 50 kWh, 94.650đ.` | Không tìm thấy mã, không phải số nguyên không âm hoặc chỉ số mới nhỏ hơn chỉ số cũ: báo lỗi tương ứng, không thay đổi dữ liệu. Bằng chỉ số cũ được phép. |
| 3. Tổng tiền cả tổ | Chọn `3` | `Tổng tiền điện cả tổ: 1.606.320đ` lúc khởi tạo | Danh sách rỗng trả 0, in `0đ`; hộ không dùng điện đóng góp 0. Tổng được tính lại sau khi cập nhật. |
| 4. Hộ dùng nhiều điện nhất | Chọn `4` | `Dùng nhiều nhất: PE003 - Lê Minh Tâm (400 kWh)` lúc khởi tạo | Nếu bằng nhau lấy hộ đứng trước. Nếu rỗng, hàm trả `None`, menu in `Chưa có khách hàng.` |
| 5. Thoát | Chọn `5` | `Đã chốt sổ ghi điện. Tạm biệt!` | Kết thúc vòng lặp chính. |

**Thông báo lỗi chính xác**

| Tình huống | Thông báo trên CLI |
|---|---|
| Mã không tồn tại, ví dụ `pe009` | `Lỗi: Không có khách hàng PE009` |
| Chỉ số là `1o0`, `-5`, `2.5` hoặc rỗng | `Lỗi: Chỉ số phải là số nguyên không âm` |
| PE002 nhập 879 | `Lỗi: Chỉ số mới không được nhỏ hơn chỉ số cũ (880)` |
| Menu phụ nhập `5`, chữ hoặc rỗng | `Lựa chọn không hợp lệ.` |
| Menu chính nhập `x`, `0`, `6` hoặc rỗng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

Hàm nghiệp vụ `update_reading` ném `ValueError` với nội dung không có tiền tố `Lỗi: `. `main.py` bắt ngoại lệ, thêm tiền tố, sau đó quay lại menu. Hàm tìm mã chạy trước khi chuyển chỉ số sang `int`; dữ liệu chỉ được cập nhật khi tất cả điều kiện đúng. Chỉ số nhập được phân tích theo cú pháp số nguyên của Python, cho phép khoảng trắng ở hai đầu.

**Kiểm tra ranh giới bậc:**

| kWh | Phân bố theo bậc | Tiền |
|---:|---|---:|
| 0 | Không có bậc | 0đ |
| 50 | 50 | 94.650đ |
| 51 | 50 + 1 | 96.606đ |
| 100 | 50 + 50 | 192.450đ |
| 200 | 50 + 50 + 100 | 419.550đ |
| 230 | 50 + 50 + 100 + 30 | 505.350đ |
| 400 | 50 + 50 + 100 + 100 + 100 | 1.025.250đ |
| 401 | 50 + 50 + 100 + 100 + 100 + 1 | 1.028.552đ |

### 3. Luồng chương trình

```text
Bắt đầu
    customers = make_customers()
    Lặp menu chính:
        In menu, đọc lựa chọn
        Nếu 1:
            In menu phụ, đọc cách xem
            Nếu 1: hiển thị từng hộ bằng đệ quy
            Nếu 2: nhập mã, tìm hộ, tính breakdown
                   nếu rỗng: thông báo không dùng điện
                   nếu có: in từng bậc bằng đệ quy
            Ngược lại: báo lỗi menu phụ
        Nếu 2:
            Đọc mã và chỉ số mới
            Tìm hộ, kiểm tra, cập nhật chỉ số
            Tính kWh, tiền và in kết quả
        Nếu 3: tính total_bill và in tổng tiền
        Nếu 4: gọi top_user và in hộ đứng đầu
        Nếu 5: in lời chào và kết thúc vòng lặp
        Ngược lại: báo lỗi menu chính
        Nếu gặp ValueError: in Lỗi: ... rồi quay lại menu
        Nếu gặp RecursionError: báo vượt giới hạn đệ quy rồi quay lại menu
        Nếu kết thúc đầu vào hoặc Ctrl+C: thoát an toàn
Kết thúc
```

`main.py` phụ trách giao diện; `tien_dien.py` chỉ xử lý dữ liệu, không gọi `input()` hay `print()`. Vòng lặp duy nhất trong phần triển khai mới là vòng lặp điều khiển menu; các thao tác duyệt danh sách nghiệp vụ đều dùng đệ quy. Các hàm có sẵn được giữ nguyên, kể cả list comprehension trong `make_customers`.

### 4. Thiết kế đệ quy

#### 4.1. `bill(kwh, tiers)`

- Cơ sở: `kwh <= 0` hoặc danh sách bậc rỗng thì trả 0. Nếu bậc hiện tại không giới hạn, trả `kwh * price`.
- Bước đệ quy: lấy `limit, price = tiers[0]`, tính `used = min(kwh, limit)` rồi trả `used * price + bill(kwh - used, tiers[1:])`.
- Vì sao dừng: mỗi lần gọi bỏ một bậc, đồng thời lượng điện còn lại giảm đối với bậc hữu hạn có hạn mức dương. Khi hết điện hoặc đến bậc cuối thì dừng.
- Hàm không sửa `tiers`.

#### 4.2. `breakdown(kwh, tiers, level=1)`

- Cơ sở: hết điện hoặc hết bậc trả `[]`. Bậc không giới hạn trả `[(level, kwh, kwh * price)]`.
- Bước đệ quy: tính `used` giống `bill`; nối `[(level, used, used * price)]` với `breakdown(kwh - used, tiers[1:], level + 1)`.
- Vì sao dừng: mỗi lần gọi giảm một bậc và giảm kWh còn lại. Khi vừa đủ một bậc thì lời gọi tiếp nhận 0 kWh, không tạo dòng bậc rỗng.
- Danh sách kết quả mới giữ thứ tự bậc và không sửa bảng giá.

#### 4.3. `total_bill(customers, tiers)`

- Cơ sở: danh sách rỗng trả 0.
- Bước đệ quy: trả `bill(usage(customers[0]), tiers) + total_bill(customers[1:], tiers)`.
- Vì sao dừng: mỗi lần gọi giảm một hộ, đến khi danh sách rỗng.
- Chỉ đọc dữ liệu, không thay đổi chỉ số.

#### 4.4. `top_user(customers)`

- Cơ sở: danh sách rỗng trả `None`, danh sách một hộ trả chính hộ đó.
- Bước đệ quy: gọi `best = top_user(customers[1:])`; so sánh mức tiêu thụ của hộ đầu với `best`. Nếu hộ đầu có mức tiêu thụ lớn hơn hoặc bằng, trả hộ đầu; nếu không, trả `best`.
- Vì sao dừng: danh sách giảm một hộ ở mỗi lời gọi.
- Dùng `>=` để chọn hộ đứng trước khi hòa. Chỉ gọi đệ quy một lần mỗi tầng, không sử dụng `max()` và không thay đổi dữ liệu.

### 5. Chạy tay `bill(230, TIERS)`

| Tầng | kWh còn lại khi vào | Bậc | kWh tính tại bậc | Đơn giá | Tiền tại bậc | kWh truyền tiếp |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 230 | 1 | 50 | 1.893 | 94.650 | 180 |
| 2 | 180 | 2 | 50 | 1.956 | 97.800 | 130 |
| 3 | 130 | 3 | 100 | 2.271 | 227.100 | 30 |
| 4 | 30 | 4 | 30 | 2.860 | 85.800 | 0 |
| 5 | 0 | — | 0 | — | 0 | Dừng |

Các giá trị khi quay lui:

```text
Tầng 5: 0
Tầng 4: 85.800 + 0       = 85.800
Tầng 3: 227.100 + 85.800 = 312.900
Tầng 2: 97.800 + 312.900 = 410.700
Tầng 1: 94.650 + 410.700 = 505.350
```

Kết quả: `505.350đ`.

### 6. Độ sâu đệ quy và độ phức tạp

Gọi `b` là số bậc, `n` là số hộ.

- `bill` và `breakdown`: độ sâu phụ thuộc vào số bậc thực sự đi qua (tối đa O(b)), không tỷ lệ thuận với số kWh. Với 6 bậc đã cho, tối đa 6 lời gọi, kể cả trường hợp dừng do hết điện ngay trước bậc cuối; 100.000 kWh vẫn chỉ cần tối đa 6 lời gọi. Nếu xét bảng giá có kích thước biến đổi, mỗi lát cắt `tiers[1:]` sao chép tham chiếu, tổng chi phí O(b²) trong trường hợp đi hết các bậc. `breakdown` còn nối list kết quả, cũng có chi phí O(b²) trong trường hợp xấu nhất. Với bảng 6 bậc cố định, cả hai là O(1) theo số kWh (coi phép toán số nguyên có chi phí hằng số).
- `total_bill`: có n + 1 lời gọi của chính nó, độ sâu O(n), cộng thêm tối đa O(b) tầng của `bill` trong lúc tính tiền một hộ. Với `customers[1:]`, tổng số tham chiếu hộ được sao chép là n(n-1)/2. Thời gian O(n² + n*b²), với b cố định là O(n²); bộ nhớ phụ do các lát cắt đang tồn tại trên ngăn xếp có thể là O(n²) (với b cố định).
- `top_user`: độ sâu O(n); mỗi tầng chỉ so sánh một lần nhưng cắt list làm thời gian và bộ nhớ phụ O(n²). Nếu truyền chỉ số thay vì cắt list, thời gian giảm còn O(n) và bộ nhớ ngăn xếp O(n).

**Nếu tổ có 2.000 hộ:**

Python thường có giới hạn đệ quy khoảng 1.000 (kiểm tra bằng `sys.getrecursionlimit()`). Đệ quy tuyến tính hiện tại sẽ phát sinh `RecursionError` trước khi xử lý đủ 2.000 hộ. Việc tăng giới hạn bằng `sys.setrecursionlimit()` có thể giúp với kích thước đã biết nhưng không giải quyết chi phí sao chép và có rủi ro tài nguyên; không nên coi đây là giải pháp mở rộng lâu dài.

Giải pháp vẫn giữ đệ quy: chia để trị theo khoảng chỉ số `[left, right)`, xử lý hai nửa rồi cộng tổng hoặc chọn hộ tiêu thụ nhiều hơn (nếu hòa, chọn kết quả bên trái). Không cần cắt list. Độ sâu giảm còn O(log n), khoảng 12 tầng xử lý hộ với 2.000 hộ; thời gian O(n) khi bảng giá cố định. Bài làm chọn đệ quy tuyến tính để minh họa trực tiếp công thức trong đề, không tự tăng giới hạn toàn cục. Menu bắt `RecursionError` để không dừng đột ngột nếu dữ liệu sau này quá lớn. Dữ liệu mẫu 4 hộ và kiểm thử 400 hộ nằm trong giới hạn.

### 7. Kết quả kiểm thử

Chạy `python kiem_tra.py` trong thư mục bài. Kết quả thực tế:

```text
ĐẠT      | tiền điện bậc thang (đệ quy)
ĐẠT      | chi tiết từng bậc (đệ quy)
ĐẠT      | tổng cả tổ, hộ dùng nhiều nhất (đệ quy)
ĐẠT      | ghi chỉ số mới và dữ liệu sai
ĐẠT      | 400 hộ
ĐẠT      | chạy thử main.py với các thao tác mẫu
Kết quả: 6/6 mục đạt
```

Nguồn mã khởi đầu: https://github.com/cuongtm191221/it301-bai-tap-ve-nha/tree/main/session-04-thuc-hanh-cli/bai-04
