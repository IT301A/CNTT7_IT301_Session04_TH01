# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Không cần nhập thêm (list số nguyên) | In từng hóa đơn theo số thứ tự, tổng điểm và hạng thẻ | Nếu lịch sử rỗng: `Chưa có hóa đơn nào.` |
| 2. Thêm hóa đơn | Số tiền (str, chuyển thành int) | `Đã thêm hóa đơn 95.000đ. Điểm mới: 60.` | Nếu không phải số nguyên hoặc ngoài khoảng 1.000–5.000.000: `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000` |
| 3. Đếm hóa đơn lớn | Ngưỡng (str, chuyển thành int) | `Có 4 hóa đơn từ 60.000đ trở lên.` | Nếu ngưỡng không phải số nguyên dương: `Lỗi: Ngưỡng phải là số nguyên dương` |
| 4. Hóa đơn lớn nhất | Không cần nhập thêm (list số nguyên) | `Hóa đơn lớn nhất: 210.000đ` | Nếu lịch sử rỗng: `Chưa có hóa đơn nào.` |
| 5. Thoát | Lựa chọn menu (str) | `Cảm ơn quý khách. Hẹn gặp lại!` | Không có |
| Menu | Lựa chọn từ 1 đến 5 (str) | Thực hiện chức năng tương ứng | Nếu lựa chọn sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

### Các trường hợp dữ liệu đặc biệt

- Lịch sử rỗng: Tổng điểm bằng 0, số hóa đơn lớn bằng 0, hóa đơn lớn nhất trả về `None`.
- Hóa đơn dưới 10.000đ: Được 0 điểm.
- Hóa đơn đúng 10.000đ: Được 1 điểm.
- Hóa đơn bằng ngưỡng: Vẫn được tính là hóa đơn lớn.
- Hóa đơn 1.000đ và 5.000.000đ: Được chấp nhận.
- Hóa đơn nhỏ hơn 1.000đ hoặc lớn hơn 5.000.000đ: Không được chấp nhận.
- Dữ liệu nhập không phải số nguyên: Thông báo lỗi tương ứng và không làm thay đổi lịch sử.

## 2. Luồng chương trình

1. Khởi tạo danh sách hóa đơn bằng hàm `make_bills()`.
2. Hiển thị menu gồm 5 chức năng.
3. Nhận lựa chọn của người dùng.
4. Kiểm tra lựa chọn:
   - Nếu chọn 1: Gọi `show_history(bills)` để hiển thị lịch sử, tổng điểm và hạng thẻ.
   - Nếu chọn 2: Nhập số tiền, gọi `add_bill()` để kiểm tra và thêm hóa đơn. Nếu hợp lệ, tính lại tổng điểm và thông báo.
   - Nếu chọn 3: Gọi `count_menu(bills)`, nhập ngưỡng và sử dụng `count_big()` để đếm hóa đơn đạt ngưỡng.
   - Nếu chọn 4: Gọi `largest()` để tìm hóa đơn lớn nhất. Nếu danh sách rỗng thì thông báo chưa có hóa đơn.
   - Nếu chọn 5: In lời chào và kết thúc chương trình.
   - Nếu lựa chọn không hợp lệ: In thông báo lỗi và quay lại menu.
5. Sau khi thực hiện chức năng 1, 2, 3 hoặc 4, chương trình quay lại menu chính.
6. Chương trình chỉ kết thúc khi người dùng chọn chức năng 5.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `total_points(bills)` | Danh sách rỗng trả về 0 | Lấy điểm của hóa đơn đầu tiên cộng với kết quả tính trên phần còn lại: `bills[0] // 10000 + total_points(bills[1:])` | Mỗi lần gọi, danh sách giảm một phần tử. Khi danh sách rỗng, hàm trả về 0 và kết thúc. |
| `count_big(bills, threshold)` | Danh sách rỗng trả về 0 | Kiểm tra hóa đơn đầu tiên. Nếu lớn hơn hoặc bằng ngưỡng thì cộng 1, sau đó tiếp tục với phần còn lại. Nếu nhỏ hơn thì chỉ tiếp tục với phần còn lại. | Mỗi lần gọi, danh sách giảm một phần tử. Khi danh sách rỗng, hàm trả về 0. |
| `largest(bills)` | Danh sách rỗng trả về `None`; danh sách có một phần tử trả về chính phần tử đó | Tìm giá trị lớn nhất của phần còn lại, sau đó so sánh với phần tử đầu tiên và trả về giá trị lớn hơn. | Mỗi lần gọi, danh sách giảm một phần tử. Khi còn một phần tử, hàm trả về kết quả và các lời gọi trước đó lần lượt so sánh để tìm giá trị lớn nhất. |

### Chuỗi lời gọi của `total_points([45000, 120000, 59000])`

**Giai đoạn gọi đệ quy:**

```python
total_points([45000, 120000