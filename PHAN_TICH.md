# Phân tích và thiết kế: quầy thu ngân Co.opmart

## 1. Input / Output

| Chức năng | Input | Output khi hợp lệ | Trường hợp biên / dữ liệu sai |
|---|---|---|---|
| Xem hai quầy | Không | In từng quầy theo thứ tự số, kết thúc `None` | Quầy rỗng in `None` |
| Khách vào quầy | Số quầy dạng chuỗi `"1"` hoặc `"2"` | Cấp `next_number`, nối vào cuối quầy, in `Khách số <số> vào quầy <quầy>.` | Quầy sai: `Lỗi: Quầy phải là 1 hoặc 2`; sai không làm tăng số kế tiếp |
| Đóng quầy 2 | Giải pháp `"1"` hoặc `"2"` | Gộp tăng dần, in `Đã chuyển <k> khách sang quầy 1.` | Lựa chọn phụ khác: `Lựa chọn không hợp lệ.`; quầy 2 rỗng cho kết quả 0; quầy 1 rỗng nhận nguyên danh sách quầy 2 |
| Phục vụ khách | Số quầy `"1"` hoặc `"2"` | Lấy khách đầu hàng, in `Quầy <quầy> phục vụ khách số <số>.` | Quầy sai báo cùng lỗi kiểm tra quầy; quầy hợp lệ nhưng rỗng báo `Quầy <k> không có khách` |
| Đo | Không | Bảng thời gian cho 500, 1.000, 2.000 khách/quầy | Không thay đổi hàng chờ nghiệp vụ |
| Thoát | `"6"` | `Co.opmart cảm ơn quý khách!` | Lựa chọn chính sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

Khi đóng quầy, các node được nối lại trực tiếp; tham chiếu node đang được màn hình gọi số giữ nguyên. Nếu gộp xong, `head` và `tail` của quầy 2 đều là `None`, nên quầy đó có thể nhận khách mới.

## 2. Luồng chương trình

1. Tạo cửa hàng mẫu với hai hàng đợi tăng dần và số tiếp theo là 111.
2. In menu, đọc lựa chọn, thực hiện một chức năng, rồi quay lại menu (trừ khi chọn thoát).
3. Với dữ liệu nghiệp vụ, gọi hàm không giao tiếp I/O; bắt `ValueError` ở CLI và in tiền tố `Lỗi:`.
4. Khi đo, tạo lại hai hàng cho mỗi lần chạy bên ngoài khoảng thời gian được đo.

## 3. Hai giải pháp

### Giải pháp 1 — Lấy node quầy 2 và chèn có thứ tự

Lặp từng node đầu của quầy 2: tháo node khỏi quầy 2, tìm vị trí thích hợp bằng cách dò từ đầu quầy 1, rồi nối node vào đầu, giữa hoặc cuối. Không cấp phát node mới. Xử lý riêng đầu/cuối giúp cập nhật chính xác `head`, `tail`.

Mã giả:

```text
moved = 0
while b.head tồn tại:
    node = tháo b.head; tách node khỏi chuỗi cũ
    nếu a rỗng: node là head và tail
    nếu node nhỏ hơn a.head: chèn đầu
    nếu node lớn hơn hoặc bằng a.tail: nối cuối
    còn lại: dò vị trí rồi chèn giữa
    moved += 1
```

Mẫu ban đầu:

```text
a: 101 -> 104 -> 105 -> 109 -> None
b: 103 -> 106 -> 107 -> 108 -> 110 -> None
```

Lần lượt chèn `103` giữa 101/104, `106` giữa 105/109, `107`, `108` cùng khoảng đó, rồi nối `110` sau tail:

```text
a: 101 -> 103 -> 104 -> 105 -> 106 -> 107 -> 108 -> 109 -> 110 -> None
b: None
```

Với n node ở a và m node ở b, mỗi node b có thể dò qua tối đa n+m node. Tổng tối đa `m(n+m)` lượt dò, tức `O(m(n+m))`; bộ nhớ phụ `O(1)`.

### Giải pháp 2 — Trộn hai chuỗi đã sắp xếp

Giữ một con trỏ ở mỗi hàng. Mỗi bước chọn node có số nhỏ hơn, nối node đó vào đuôi chuỗi kết quả, rồi tiến con trỏ của hàng vừa chọn. Khi một hàng hết, nối nguyên chuỗi còn lại và dùng tail cũ của chuỗi đó làm tail kết quả. Đếm số node b trước khi gộp để trả số khách chuyển. Không tạo node hay danh sách phụ.

Mẫu con trỏ:

```text
a: 101 -> 104 -> 105 -> 109
     ^a
b: 103 -> 106 -> 107 -> 108 -> 110
     ^b
chọn 101, 103, 104, 105, 106, 107, 108, 109; nối phần b còn lại 110
```

Mỗi con trỏ chỉ đi qua mỗi node tối đa một lần; cộng lượt đếm m node b nên thời gian `O(n+m)`, bộ nhớ phụ `O(1)`. Nếu một quầy rỗng, chuỗi còn lại được nhận nguyên trạng. Nếu cả hai rỗng, cả hai head/tail kết quả là `None`.

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ | `O(m(n+m))`; số đo tăng gần bậc hai | `O(n+m)`; số đo tăng tuyến tính |
| Bộ nhớ phụ | `O(1)`, không tạo node/danh sách | `O(1)`, không tạo node/danh sách |
| Độ dễ đọc | Ý tưởng chèn từng node gần với thao tác danh sách thông thường; nhiều nhánh vị trí | Cần hiểu hai con trỏ và đuôi chuỗi; quy tắc trộn ngắn gọn |
| Dễ bảo trì | Phải giữ đúng nhiều trường hợp đầu/giữa/cuối | Một quy tắc chọn node; vẫn phải cập nhật đúng head/tail khi một chuỗi hết |
| Phù hợp ngày đông khách | Không phù hợp do dò lặp lại | Phù hợp, quét tuyến tính và đáp ứng giới hạn 100.000 node mỗi quầy |

Đo trên máy này (Python 3.14, Windows; đơn vị ms, thời gian tạo hàng không tính):

| n mỗi quầy | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---:|---:|---:|
| 500 | 7.46 | 0.05 |
| 1.000 | 36.46 | 0.19 |
| 2.000 | 144.82 | 0.23 |

Chọn giải pháp 2 cho thao tác đóng quầy: kết quả vẫn tăng dần và giữ nguyên node, trong khi độ phức tạp tuyến tính đáp ứng dữ liệu lớn. Số đo nhỏ chịu ảnh hưởng của độ phân giải đồng hồ và tải máy; Big-O cùng kiểm tra 100.000 khách là căn cứ quan trọng hơn một lần đo nhỏ.
