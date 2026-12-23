
# Phân tích và thiết kế: sổ tài xế

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ                           | Trả về trong các bẫy                                                                                                                     |
| --------------------- | ---------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| is_valid_code         | code: str (đã chuẩn hóa) | True (dạng TX kèm 4 hoặc 5 chữ số)         | False với chuỗi rỗng, TX, TX123, TX123456, TX12A4, AB1234                                                                                 |
| register              | code: str, name: str         | Đã đăng ký TX1001: Nguyễn Văn An         | Mã không hợp lệ: TX12A4; Mã đã tồn tại: TX1001 (kể cả viết khác kiểu, giữ nguyên tên cũ)                                   |
| set_status            | code: str, status: str       | TX1001: Sẵn sàng                              | Trạng thái không hợp lệ: Bay (kiểm tra trước); Không có tài xế TX9999; không đổi bộ đếm khi bị từ chối hoặc đặt lặp |
| lookup                | code: str                    | TX1002 \| Trần Thị Bình \| Đang chở khách | Không có tài xế TX7777; viết khác kiểu như tx1002 vẫn tìm đúng TX1002                                                            |
| count_available       | Không có                   | int (số tài xế đang Sẵn sàng)             | Trả về ngay biến đếm nội bộ, không duyệt bảng                                                                                      |

## 2. Chạy tay set_status của kịch bản

Ban đầu sau khi đăng ký TX1001 và TX1002: cả hai ở trạng thái Nghỉ, Bộ đếm = 0.

| Lệnh                                     | Trạng thái TX1001 | Trạng thái TX1002 | Bộ đếm |
| ----------------------------------------- | ------------------- | ------------------- | --------- |
| set_status("TX1001", "Sẵn sàng")        | Sẵn sàng          | Nghỉ               | 1         |
| set_status(" tx1002 ", "Sẵn sàng")      | Sẵn sàng          | Sẵn sàng          | 2         |
| set_status("TX1002", "Đang chở khách") | Sẵn sàng          | Đang chở khách   | 1         |
| set_status("TX1001", "Sẵn sàng")        | Sẵn sàng          | Đang chở khách   | 1         |
| set_status("TX9999", "Sẵn sàng")        | Sẵn sàng          | Đang chở khách   | 1         |
| set_status("TX1001", "Bay")               | Sẵn sàng          | Đang chở khách   | 1         |

## 3. Giá trị lưu trong HashTable

Lưu một list gồm 2 phần tử có thể thay đổi trực tiếp là [name, status] cho mỗi mã đã chuẩn hóa. Khi gọi set_status, chỉ cần gọi get lấy tham chiếu tới list rồi sửa trực tiếp record[1] mà không cần gọi put lại.

Minh họa các ô trong bảng sau khi đăng ký TX1001 và TX1002:
Ô i: ("TX1001", ["Nguyễn Văn An", "Nghỉ"])
Ô j: ("TX1002", ["Trần Thị Bình", "Nghỉ"])

## 4. Vì sao count_available là O(1)

Vì lớp duy trì sẵn biến nguyên available_count, tự động tăng/giảm khi set_status thực sự đổi trạng thái sang hoặc rời khỏi Sẵn sàng. Khi gọi count_available chỉ cần trả về giá trị biến này (1 thao tác). Nếu duyệt cả bảng, với 100.000 tài xế và 100.000 lần gọi sẽ tốn 100.000 x 100.000 = 10^10 (10 tỷ) phép so sánh, không thể xong trong 3 giây.

## 5. Kiểm tra mã đã tồn tại

Trong register, gọi table.get(norm_code) để kiểm tra xem khóa đã có trong bảng băm chưa với chi phí trung bình O(1) nhờ HashTable tự mở rộng giữ hệ số tải thấp. Phải chuẩn hóa bằng normalize trước khi kiểm tra vì hàm băm phụ thuộc từng ký tự; các chuỗi như " tx1001 ", "Tx1001", "TX1001" sẽ băm ra các ô khác nhau nếu không chuẩn hóa, làm lọt mã trùng và sai lệch tra cứu.

## 6. Bộ dữ liệu thử

| Đầu vào                                                                               | Kết quả mong đợi                                       | Kết quả chạy thật                    |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------- |
| register(" tx1002 ", "Trần Thị Bình")                                                 | Đã đăng ký TX1002: Trần Thị Bình                   | Đã đăng ký TX1002: Trần Thị Bình |
| register("Tx1001", "Tên Khác") (đã có TX1001)                                       | Mã đã tồn tại: TX1001 (tên cũ giữ nguyên)         | Mã đã tồn tại: TX1001               |
| register("TX12A4", "Lỗi")                                                               | Mã không hợp lệ: TX12A4                                | Mã không hợp lệ: TX12A4              |
| is_valid_code("TX123"), is_valid_code("")                                                | False, False                                               | False, False                             |
| set_status("TX1001", "Sẵn sàng") gọi 2 lần liên tiếp                               | Bộ đếm chỉ tăng lên 1                                | 1                                        |
| set_status("TX1001", "Bay")                                                              | Trạng thái không hợp lệ: Bay (bộ đếm giữ nguyên) | Trạng thái không hợp lệ: Bay        |
| Đăng ký 100.000 mã, đổi trạng thái 50.000 mã, gọi count_available 100.000 lần | Xong trong 3 giây                                         | Đạt (< 3 giây)                        |

## 7. Độ phức tạp

| Hàm            | Thời gian                                                                       | Bộ nhớ phụ    |
| --------------- | -------------------------------------------------------------------------------- | ---------------- |
| normalize       | O(1) (độ dài mã nhỏ cố định)                                             | O(1)             |
| is_valid_code   | O(1) (tối đa 7 ký tự)                                                        | O(1)             |
| register        | O(1) trung bình (amortized) do bảng tự mở rộng; O(N) khi rehash             | O(1) trung bình |
| set_status      | O(1) trung bình (tra cứu bảng và sửa trực tiếp record[1]); O(N) tệ nhất | O(1)             |
| lookup          | O(1) trung bình (tra cứu bảng băm); O(N) tệ nhất                           | O(1)             |
| count_available | O(1) (đọc trực tiếp biến đếm)                                             | O(1)             |
