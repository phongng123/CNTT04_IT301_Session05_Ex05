# Phân tích lỗi: bộ đệm điểm GPS

## 1. _size và _capacity sau 6 lần append (mã hiện tại)

| Lần append | _size | _capacity | Số tham chiếu chép thêm |
|---|---|---|---|
| 1 |1 |1 |0 |
| 2 |2 |3 |1 |
| 3 |3 |3 |0 |
| 4 |4 |5 |3 |
| 5 |5 |5 |0 |
| 6 |6 |7 |5 |

Vì sao len ra 7:len trả về capacity, mà sau 6 lần append dung lượng là 7

## 2. Chỉ số _normalize_index cho qua; chỉ số trỏ vào ô dự phòng
Với 6 điểm, code hiện tại cho qua các chỉ số -6 đến 6. Chỉ số 6 trỏ vào ô dự phòng, vì chỉ số phần tử thật là 0 đến 5

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O
Với 10.000 lần append, số tham chiếu chép là 1 + 3 + 5 + ... + 9999 = 25.000.000
Tổng chi phí tăng theo n^2 nên append trung bình là O(n)

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383
Append lần 2: capacity 1 → 2, chép 1 tham chiếu
Append lần 3: capacity 2 → 4, chép 2 tham chiếu
Append lần 5: capacity 4 → 8, chép 4 tham chiếu
Append lần 9: capacity 8 → 16, chép 8 tham chiếu
Tổng số tham chiếu đã chép: 15
Với 10.000 điểm, các lần mở rộng chép 1 + 2 + 4 + ... + 8192 = 16.383 tham chiếu

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi
Ngay sau khi mở rộng, số ô trống gần bằng số điểm đang có nhưng ít hơn một ô, ta dùng thêm bộ nhớ để append trung bình đạt O(1)

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|Mảng rỗng, len(points) |0 |Đạt |
|Có 3 điểm, đọc points[3] |Báo Chỉ số ngoài phạm vi phần tử |Đạt |
|Có 3 điểm, đọc points[-3] |Trả về điểm đầu tiên |Đạt |
|Append 8 điểm |_size=8, _capacity=8, copies=7 |Đạt |
