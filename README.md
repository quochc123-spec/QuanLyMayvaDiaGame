# Hướng dẫn sử dụng hệ thống quản lý cho thuê máy và đĩa game
## Trước khi chạy chương trình, vui lòng chạy file DbConnection trong thư mục DAO để kiểm tra chương trình kết nối với Database hay chưa
## Link SQL của QLGameDb
https://drive.google.com/file/d/1u5S5hgOCsERItBxt0aSvOeD3E_9N3UXK/view?usp=drive_link

Sau khi khởi động chương trình, màn hình Trang chủ hiển thị các chức năng: quản lý phiếu thuê, quản lý thiết bị, quản lý khách hàng và doanh thu.

## Quản lý khách hàng
Chọn Quản lý khách hàng để xem danh sách khách hàng. Người dùng có thể nhập mã khách hàng, họ tên, số điện thoại và CCCD để thêm khách hàng mới. Chọn một dòng trong bảng để sửa thông tin hoặc xóa khách hàng. Nút làm mới dùng để xóa dữ liệu đang nhập trên form và tải lại danh sách.

### Khi nhập dữ liệu cần lưu ý:
Mã khách hàng không được trùng.
Họ tên và mã khách hàng không được để trống.
Số điện thoại và CCCD nên nhập đúng định dạng và không trùng với khách hàng khác.
## Quản lý máy và đĩa
Chọn Quản lý thiết bị, sau đó chọn Quản lý máy hoặc Quản lý đĩa.

Đối với máy game, nhập mã máy, tên máy, loại máy, giá thuê theo giờ và trạng thái. Các thao tác gồm thêm, sửa, xóa, làm mới và quay lại. Máy có thể có trạng thái như “Sẵn sàng”, “Đang thuê” hoặc “Bảo trì”.

Đối với đĩa game, nhập mã đĩa, tên game, thể loại, giá thuê theo ngày và số lượng tồn. Người dùng có thể thêm, sửa, xóa đĩa hoặc làm mới form. Số lượng tồn cần là số không âm.

## Quản lý phiếu thuê
Chọn Quản lý phiếu thuê để xem danh sách phiếu thuê.

Khi tạo phiếu thuê, người dùng nhập hoặc chọn mã khách hàng, ngày thuê, ngày trả dự kiến và trạng thái phiếu. Sau đó có thể thêm chi tiết thuê máy hoặc đĩa.

Nếu thuê máy: nhập mã máy và số giờ thuê.
Nếu thuê đĩa: nhập mã đĩa và số lượng ngày hoặc số lượng đĩa tùy theo cách xử lý của form.
Thành tiền được tính từ đơn giá nhân với số lượng hoặc số giờ.
Tổng tiền của phiếu là tổng thành tiền của các chi tiết.
Sau khi thanh toán, người dùng có thể cập nhật ngày trả thực tế, trạng thái phiếu và tổng tiền.

## Quản lý doanh thu
Chọn Doanh thu để xem tổng tiền và thông tin liên quan đến các phiếu thuê. Dữ liệu doanh thu được lấy từ các phiếu thuê và chi tiết phiếu thuê trong CSDL.

Link SQL của QLGameDb
https://drive.google.com/file/d/1u5S5hgOCsERItBxt0aSvOeD3E_9N3UXK/view?usp=drive_link
