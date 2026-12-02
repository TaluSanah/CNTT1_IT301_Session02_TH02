``# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output


| Chức năng | Input                        | Output                        | Lỗi                                          |
| ----------- | ---------------------------- | ----------------------------- | --------------------------------------------- |
| Xem kho     | books(list)                  | Danh sách và thống kê kho | Kho trống                                    |
| Thêm sách | Mã, tên, giá, số lượng | Thêm thành công            | Mã trùng, thiếu tên, giá/số lượng sai |
| Nhập thêm | Mã sách, số lượng       | Số tồn mới                 | Số lượng không hợp lệ                   |
| Bán sách  | Mã sách, số lượng       | Số lượng còn lại         | Không tìm thấy sách, không đủ hàng    |
| Menu        | Lựa chọn                   | Thực hiện chức năng       | Lựa chọn sai                                |

## 2. Luồng chương trình

* Khởi tạo kho sách bằng <span>make_books().
* Hiển thị menu.
* Người dùng chọn chức năng.
* Thực hiện xem kho, thêm sách, nhập thêm, bán sách hoặc xem Top 3.
* Nếu có lỗi, hiển thị thông báo.
* Quay lại menu, chọn 0 để thoát.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

* Dùng top_stock để lấy 3 sách tồn nhiều nhất.
* Sắp xếp giảm dần theo số lượng.
* Nếu bằng nhau, giữ thứ tự ban đầu.
* Dùng sorted() tạo list mới, không thay đổi kho gốc.

## 4. Big-O


| Chức năng    | Big-O      | Lý do                      |
| -------------- | ---------- | --------------------------- |
| stock\_summary | O(n)       | Duyệt toàn bộ kho        |
| find\_book     | O(n)       | Tìm kiếm từng sách      |
| add\_stock     | O(1)       | Cộng số lượng           |
| add\_book      | O(n)       | Kiểm tra mã trùng        |
| sell\_book     | O(n)       | Tìm sách trước khi bán |
| top\_stock     | O(n log n) | Sắp xếp danh sách        |
