Danh sách trong today có 4 đơn, vì là mảng nên nó được đánh các ID cho từng đơn bắt đầu bằng số 0, lần lượt là: 0,1,2,3
Hiện tại len(orders)=4 nên khi viết len(orders)-1 thì là 4-1=3
Suy ra điều kiện vòng lặp while i < len(orders)-1 ( tức là 3) là 0,1,2 nên điều đó khiến cho đơn thứ 4 hoàn toàn bị bỏ xót
Nên là nếu muốn đúng thì để len(orders) nguyên thôi, không cần phải trừ 1

Danh sách week có 3 đơn, nên cái i ban đầu cũng bị ảnh hưởng nên while i<2 vì len(orders)-1 ( tức là 3-1=2)
Check1: i=0
Kiểm tra 0 < 2  Đúng vào vòng lặp
Đơn đang xét: week[0] là DH0901 (Đã giao).
Không phải "Đã hủy", nên đi tiếp xuống dưới: checked tăng từ 0 lên 1
Mã "DH0901" không khớp "DH0903"
Sau đó i tăng từ 0 lên 1
Check2:i=1
Kiểm tra 1 < 2. Đúng, vào vòng lặp.
Đơn đang xét: week[1] là DH0902 (Đã hủy).
Gặp điều kiện status == "Đã hủy" Đúng
Sau đó code chạy lệnh continue, kết thúc chương trình mà bỏ qua các dòng code bên dưới luôn
Check3: (đầu lượt i = 1):

Vì i=1, điều kiện 1 < 2 lại đúng, chương trình lại xét week[1] (DH0902 - Đã hủy), lại gặp continue và lại quay lên đầu. 
Nên kết luận từ lượt 2 chở đi, giá trị mãi ở i=1, i không chạm được đến ngưỡng i=2 nên vòng lặp không bao giờ dừng

Dòng lệnh gây kẹt là dùng Continue nằm trong If 
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy":
        if orders[i]["code"] == code:
            return i, checked
    i += 1

Đơn đã hủy không được cộng vào checked

Trường hợp tốt nhất là O(1)
Trường hợp xấu nhất là 0(n)

Bộ kiểm thử 
Trường hợp 1: Mã có trong danh sách (và không bị hủy)
Đầu vào: orders = [{"code": "DH01", "status": "Đã giao"}, {"code": "DH02", "status": "Đang giao"}], code = "DH02"
Kết quả mong đợi: (1, 2) (Tìm thấy ở vị trí 1 sau khi xét 2 đơn).

Trường hợp 2: Mã không có trong danh sách (hoặc bị hủy)
Đầu vào: orders = [{"code": "DH01", "status": "Đã hủy"}, {"code": "DH02", "status": "Đã giao"}], code = "DH01"
Kết quả mong đợi: (None, 2) (Không bị treo vòng lặp ở đơn hủy, duyệt hết 2 đơn và trả về None).

Trường hợp 3: Danh sách rỗng
Đầu vào: orders = [], code = "DH01"
Kết quả mong đợi: (None, 0) (Không vào vòng lặp, không lỗi index, trả về None và 0 đơn đã xét).