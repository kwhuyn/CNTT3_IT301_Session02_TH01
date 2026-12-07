# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | ko có | hiển thị danh sách đơn và tổng tiền thu hộ | ko có |
| 2 | Mã đơn(str) , tên(str) , địa chỉ (str), tiền thu hộ(number) |
[mã đơn, người nhận, quận, tiền thu hộ (đồng)]|  Ném `ValueError` khi mã trống, mã trùng (kể cả chữ thường như `gh1001`), người nhận trống, quận trống, hoặc tiền không phải số nguyên không âm (`-5000`, `12.5`, `abc`). In `Lỗi: <thông báo>`, danh sách giữ nguyên. |
| 3 | ko có |in đơn tìm thấy hoặc `Không tìm thấy đơn <mã>`  | **Mã tra cứu gõ không chuẩn hoặc không có.** `gh1003` vẫn tìm thấy `GH1003`; mã không có thì số lần so sánh bằng số đơn. |
| 4 | str | `Quận <tên> có <k> đơn.` | ko phân biệt hoa thường, khoảng trắng|
| Menu | str từ 1-5 | chạy chức năng tương ứng| `abc`, `7`, `2.5`, bấm Enter không nhập gì: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại, chương trình không dừng. |

## 2. Luồng chương trình
- khời tạo danh sách mẫu 
- chuỗi vòng lặp while true
    hiển thị 5 cnang
    đọc chuỗi lựa chọn từ 1-5
    phân nhánh bằng match choice
    case 1: hiển thị 
    case 2: thêm mới
    case 3: tra cứu
    case 4: đếm đơn theo địa chỉ
    case 5: thoát
    case _:lựa chọn k hợp lệ 
## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu (`GH1001`) | 1 | 1 (tốt nhất) |
| Mã ở cuối (`GH1005`) | 5 | n (xấu nhất khi tìm thấy) |
| Mã không có (`GH9999`) | 5 | n (xấu nhất) |

## 4. Big-O


|            Chức năng           | Big-O time   |                                                    Lý do                                                           |
| 1. Xem danh sách & tổng thu hộ | O(n)         | Phải duyệt qua toàn bộ `n` đơn trong danh sách để in từng dòng và cộng dồn tiền thu hộ.                            |
| 2. Thêm đơn mới                | O(n)         | Trước khi thêm vào cuối danh sách (`append` tốn O(1) khấu hao),
                                          phải duyệt qua tối đa `n` đơn hiện có để kiểm tra trùng     mã.                                                    |
| 3. Tra cứu đơn theo mã         | O(n)         | Tìm kiếm tuần tự từ đầu danh sách; trường hợp xấu nhất (mã ở cuối hoặc không tồn tại) phải so sánh đủ `n` phần tử. |
| 4. Đếm đơn theo quận           | O(n)         | Phải duyệt qua hết tất cả `n` đơn để so sánh tên quận và tăng biến đếm.                                            |