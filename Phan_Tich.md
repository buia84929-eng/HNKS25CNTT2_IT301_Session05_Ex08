Phân tích lỗi: ước lượng chi phí thao tác

1. Các tham chiếu phải dịch
- Thao tác : pop(0)	
Tham chiếu phải dịch : B, C, D, E, F sang trái
Số lượng : 5
Mã hiện tại : 6 

- Thao tác : pop(5)			
Tham chiếu phải dịch : Không có
Số lượng : 0
Mã hiện tại : 1

- Thao tác : insert(0, x)	
Tham chiếu phải dịch : A, B, C, D, E, F sang phải
Số lượng : 6
Mã hiện tại : 5

- Thao tác : insert(6, x)
Tham chiếu phải dịch : Không có
Số lượng : 0
Mã hiện tại : -1

2. pop(-1)
- Mã hiện tại: 6 - (-1) = 7
- Chuẩn hóa chỉ số: -1 + 6 = 5
- Kết quả đúng: 6 - 5 - 1 = 0

3. insert(99, x)
- Kẹp chỉ số 99 về 6
- Mã hiện tại: 6 - 6 - 1 = -1
- Kết quả đúng: 6 - 6 = 0

4. queue_cost: vì sao gấp đôi; công thức đóng
- Do không giảm kích thước hàng sau mỗi lần pop và tính thừa một tham chiếu
- Công thức khi k = n: n(n - 1)/2

5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()
- pop(0): dịch 19.999.900.000 tham chiếu, O(n²)
- Đảo hàng: 100.000 cặp hoán đổi (200.000 lượt ghi tham chiếu), sau đó pop() không dịch, O(n)
- Chọn cách thứ hai vì nhanh hơn

6. Bộ dữ liệu thử
- Dữ liệu: shift_cost("pop", 0, 0)
Kết quả mong đợi: ValueError
Sau khi sửa: ValueError

- Dữ liệu: shift_cost("pop", 6, -6)
Kết quả mong đợi: 5
Sau khi sửa: 5

- Dữ liệu: shift_cost("insert", 6, -99)
Kết quả mong đợi: 6
Sau khi sửa: 6

- Dữ liệu: queue_cost(5, 9)
Kết quả mong đợi: 10
Sau khi sửa: 10