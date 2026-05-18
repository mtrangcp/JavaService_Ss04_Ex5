Phần 1 – Thiết kế API Spec
HTTP Method: GET
Endpoint URL: /api/v1/trips
Mô tả: Lấy danh sách tất cả chuyến xe có sẵn
Request Body/Param: Query params (tùy chọn): from (String) - điểm đi, to (String) - điểm đến, date (String) - ngày khởi hành, 
page (int) - phân trang, size (int) - số lượng mỗi trang
Response: 200 OK, trả về mảng các đối tượng trip bao gồm tripId, from, to, departureTime, price, availableSeats

HTTP Method: GET
Endpoint URL: /api/v1/trips/{tripId}
Mô tả: Lấy thông tin chi tiết một chuyến xe theo ID
Request Body/Param: Path variable: tripId (String) - ID chuyến xe
Response: 200 OK, trả về đối tượng trip chi tiết bao gồm tripId, from, to, departureTime, arrivalTime, price, totalSeats, availableSeats, operator

HTTP Method: GET
Endpoint URL: /api/v1/trips/search
Mô tả: Tìm chuyến xe theo tuyến đường
Request Body/Param: Query params (bắt buộc): from (String) - điểm đi, to (String) - điểm đến; (tùy chọn): date (String) - ngày đi
Response: 200 OK, trả về mảng các chuyến xe phù hợp với tuyến đường tìm kiếm

HTTP Method: POST
Endpoint URL: /api/v1/bookings
Mô tả: Đặt vé mới cho một chuyến xe cụ thể
Request Body/Param: Request body JSON bao gồm: tripId (String), passengerName (String), phoneNumber (String), seatNumbers (String[])
Response: 201 CREATED, trả về đối tượng booking đã tạo bao gồm bookingId, tripId, passengerName, phoneNumber, seatNumbers, status, bookingTime

HTTP Method: DELETE
Endpoint URL: /api/v1/bookings/{bookingId}
Mô tả: Hủy vé đã đặt
Request Body/Param: Path variable: bookingId (String) - ID vé cần hủy
Response: 200 OK, trả về thông báo xác nhận hủy thành công

HTTP Method: PUT
Endpoint URL: /api/v1/bookings/{bookingId}
Mô tả: Cập nhật thông tin hành khách trên vé (họ tên, số điện thoại)
Request Body/Param: Path variable: bookingId (String) - ID vé cần cập nhật; Request body JSON bao gồm: passengerName (String), phoneNumber (String)
Response: 200 OK, trả về đối tượng booking đã được cập nhật

Phần 2 – Giải thích quyết định thiết kế
1. GET /api/v1/trips – Lấy danh sách chuyến xe
   Chọn GET: Đây là thao tác đọc dữ liệu, không làm thay đổi trạng thái server. GET là phương thức chuẩn cho việc truy xuất tài nguyên.
Lý do cụ thể: Client chỉ muốn xem danh sách các chuyến xe đang có, không gửi dữ liệu lên server, không tạo mới hay thay đổi gì. 
GET phù hợp vì nó idempotent (gọi nhiều lần cùng kết quả) và safe (không ảnh hưởng dữ liệu).

Thiết kế query params: Thêm các param tùy chọn như from, to, date để hỗ trợ lọc ngay từ endpoint danh sách, giúp client linh hoạt hơn 
mà không cần gọi endpoint riêng.

2. GET /api/v1/trips/{tripId} – Chi tiết một chuyến xe
   Chọn GET: Lấy một tài nguyên cụ thể theo định danh. RESTful yêu cầu dùng path variable để định danh tài nguyên duy nhất.

Lý do cụ thể: Client đã biết tripId (ví dụ sau khi xem danh sách), cần lấy đầy đủ thông tin chi tiết của chuyến đó. 
ID nằm trên URL là chuẩn REST, thể hiện rõ ràng "tôi muốn lấy tài nguyên có ID này".
So sánh với POST: Không thể dùng POST vì POST dùng để tạo mới, không phải để lấy chi tiết.

3. GET /api/v1/trips/search – Tìm theo tuyến đường
   Chọn GET: Vẫn là thao tác đọc dữ liệu, tìm kiếm là một dạng đọc có điều kiện.

Lý do cụ thể: Client muốn tìm chuyến xe từ Hà Nội vào TP.HCM. from và to là các tiêu chí lọc, không phải định danh tài nguyên. 
Dùng query params là chuẩn cho tìm kiếm và lọc. Endpoint riêng /search giúp phân biệt rõ với danh sách toàn bộ.

4. POST /api/v1/bookings – Đặt vé mới
   Chọn POST: Tạo mới một tài nguyên (vé/booking) trên server.

Lý do cụ thể: Client gửi thông tin hành khách và chọn chuyến xe. Server sẽ tự sinh bookingId, không phải client tự đặt ID trước. 
Đúng với chuẩn REST: POST đến collection /bookings để tạo mới.
So sánh với PUT: PUT yêu cầu client phải biết trước ID vé. Trong thực tế, client không thể tự đặt ID vé hợp lệ (tránh trùng, đảm bảo duy nhất). 
Vì vậy POST là lựa chọn đúng duy nhất.

--> Endpoint này sẽ kích hoạt nghiệp vụ quan trọng như kiểm tra ghế trống, giảm số ghế khả dụng, v.v. dù API spec không yêu cầu thể hiện chi tiết.

5. DELETE /api/v1/bookings/{bookingId} – Hủy vé
   Chọn DELETE: Xóa hoặc hủy bỏ một tài nguyên đã tồn tại.

Lý do cụ thể: Client có bookingId (sau khi đặt vé thành công) và muốn hủy vé đó. DELETE là phương thức chuẩn cho hành động "xóa". 
ID được đặt trên URL để chỉ rõ tài nguyên cần xóa.

Quyết định: Chọn DELETE vì nó idempotent (hủy vé 1 lần hay 10 lần đều ra kết quả vé đã hủy), phù hợp với "xóa khỏi danh sách vé có hiệu lực".

6. PUT /api/v1/bookings/{bookingId} – Cập nhật thông tin hành khách
   Chọn PUT: Cập nhật toàn bộ thông tin của một tài nguyên theo ID.

Lý do cụ thể: Client muốn thay đổi họ tên và số điện thoại trên vé đã đặt. Client biết trước bookingId, gửi lên toàn bộ thông tin mới 
(hoặc các trường cần cập nhật). PUT thể hiện ý đồ "thay thế toàn bộ" nội dung tài nguyên tại vị trí đó.

PUT và PATCH: PATCH dùng để cập nhật một phần, PUT dùng để cập nhật toàn bộ. Trong nghiệp vụ này, client chỉ cập nhật 2 trường 
(họ tên, số điện thoại) – lẽ ra PATCH sẽ chính xác hơn. Tuy nhiên, đề bài yêu cầu "cập nhật thông tin hành khách" và nhiều junior dev dùng PUT 
vì đơn giản. Nếu nghiêm túc với REST chuẩn, nên dùng PATCH. Nhưng trong khuôn khổ bài tập, PUT được chấp nhận.
--> Dùng PUT theo đúng yêu cầu của đề bài. Trong thực tế, tôi sẽ chọn PATCH cho cập nhật một phần.


