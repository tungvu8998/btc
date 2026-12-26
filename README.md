Phát triển phần mềm hướng dịch vụ
Báo cáo thực hành • Phân tích, thiết kế và kiểm thử
Họ và tên ......................................................................    Mã sinh viên ................................
Lớp ...........................................    Nhóm ........................    Giảng viên ....................................
Nội dung báo cáo
Phần	Nội dung	Sản phẩm
2.1–2.3	Thiết kế, lập trình và kiểm thử	Phân tích, ví dụ và minh chứng
Bài 1–2	Đặt phòng khách sạn	Sơ đồ, phân công dữ liệu và ba API
Bài 3	Quản lý danh sách sinh viên	XSD, XML, trình kiểm tra Java
Bài 4–5	Đổi nhiệt độ và tra cứu phòng	Hai máy chủ Java và thông điệp mẫu
Bài 6	Báo cáo thực hành	Kết quả, nhận xét và hạn chế
Mục 6.1	Đăng ký học phần	Kiến trúc, API và quy tắc giữ chỗ
Mục 6.2–6.3	Cho thuê xe	XSD, SOAP, REST và báo cáo
Phụ lục	Tái hiện kiểm thử	A–C. Hướng dẫn và kết quả
D–F. Tệp thực hành và nhật ký
Kết quả chính
Bộ kiểm thử tự động đối chiếu 33 trường hợp với kết quả mong đợi. Trong đó, 12 trường hợp kiểm tra lược đồ XML, 13 trường hợp gọi SOAP và 8 trường hợp gọi REST. Cả 33 trường hợp đều đạt, bao gồm các yêu cầu phải bị từ chối.
Phần đặt phòng và đăng ký học phần trình bày thiết kế hệ thống. Mã chạy thực tế gồm hai dịch vụ SOAP, hai dịch vụ REST chỉ đọc và chương trình kiểm tra XML. Các ví dụ tạo mới bằng POST thuộc phần thiết kế.
2.1. Phân tích và thiết kế dịch vụ
Từ quy trình nghiệp vụ đến dịch vụ
Kiến trúc hướng dịch vụ (SOA) tổ chức hệ thống thành các năng lực có hợp đồng công khai. Một ứng dụng có thể kết hợp tra cứu, giữ chỗ và xác nhận thành quy trình đặt phòng. Nhờ hợp đồng ổn định, cả website và ứng dụng di động dùng được cùng nghiệp vụ.
Trong kiến trúc vi dịch vụ, mỗi nhóm có thể phát hành và mở rộng dịch vụ của mình độc lập. Dịch vụ sở hữu quy tắc và dữ liệu trong phạm vi trách nhiệm của nó. Đổi lại, nhóm phát triển phải xử lý lỗi mạng, yêu cầu lặp và độ trễ giữa các lần cập nhật.
Xác định ranh giới bằng tình huống cụ thể
Bước 1. Liệt kê các hành động của khách từ lúc tìm phòng đến khi nhận xác nhận. Gạch dưới những quyết định có thể khiến yêu cầu bị từ chối, chẳng hạn tài khoản bị khóa hoặc lịch đã kín.
Bước 2. Gom các thao tác cần nhất quán. Dịch vụ Phòng quản lý mã phòng, giá và lịch giữ chỗ. Dịch vụ Đặt phòng lưu mã đơn, khách, khoảng ngày và giá đã chốt. Việc thay đổi giá niêm yết sau đó không làm thay đổi đơn cũ.
Bước 3. Xác định dữ liệu trao đổi. Yêu cầu giữ chỗ mang mã đơn, mã phòng, ngày đến và ngày đi. Phản hồi thành công có mã giữ chỗ. Nếu lịch trùng, bên gọi nhận lỗi và có thể đề nghị khách chọn ngày khác.
Chọn cách giao tiếp
API Gateway xác thực người gọi, định tuyến và chuyển mã theo dõi yêu cầu. Dịch vụ Đặt phòng gọi đồng bộ đến dịch vụ Phòng vì cần biết kết quả giữ chỗ trước khi xác nhận. Khi hết thời gian chờ, hệ thống tra cứu theo mã đơn trước khi thử lại.
Sau khi xác nhận, hệ thống phát sự kiện BookingConfirmed. Dịch vụ Thông báo xử lý sau và lưu mã sự kiện đã nhận để tránh gửi trùng. Nếu máy chủ thư tạm ngừng, khách vẫn tra cứu được đơn đã xác nhận.
2.1. Hợp đồng REST và SOAP
Ví dụ thiết kế vòng đời phòng P03
URI /phong đại diện cho tập hợp phòng. URI /phong/P03 định danh một phòng cụ thể. Các thao tác ghi dưới đây minh họa hợp đồng đề xuất. Máy chủ thực hành ở bài 5 chỉ hỗ trợ đọc.
POST /phong với {"maPhong":"P03","donGia":650000} tạo phòng và trả 201 Created cùng Location: /phong/P03. Nếu mã đã tồn tại, trả 409 Conflict. Giá bằng 0 hoặc thiếu mã dẫn đến 400 Bad Request.
GET /phong trả 200 OK và một mảng JSON, kể cả khi mảng rỗng. GET /phong/P03 trả 200 và đối tượng phòng nếu tìm thấy, hoặc 404 nếu mã chưa tồn tại.
PUT /phong/P03 với {"maPhong":"P03","donGia":700000} thay thế thông tin phòng và trả 200 kèm dữ liệu mới. Gửi lại cùng nội dung vẫn để giá ở mức 700.000 đồng. Ví dụ này chỉ cho phép cập nhật phòng đã có.
DELETE /phong/P03 trả 204 No Content khi xóa thành công và không gửi thân phản hồi. Nếu còn đơn hiệu lực, trả 409 để bảo vệ lịch đặt. Sau khi xóa, GET theo mã phải trả 404.
So sánh và lựa chọn
SOAP là giao thức trao đổi thông điệp XML. Envelope bao bọc Header tùy chọn và Body chứa nội dung hoặc Fault. Với JAX-WS, WSDL mô tả thao tác, kiểu dữ liệu, cách đóng gói và địa chỉ dịch vụ. SOAP thường chạy trên HTTP và có thể dùng cơ chế vận chuyển khác.
REST là phong cách kiến trúc. Trong API HTTP, máy khách thao tác trên tài nguyên bằng phương thức chuẩn. Mỗi yêu cầu mang đủ thông tin để xử lý độc lập. JSON và XML đều dùng được. Có thể mô tả hợp đồng bằng OpenAPI.
Tra cứu phòng phù hợp với REST vì mỗi phòng có địa chỉ riêng và ứng dụng web đọc trực tiếp JSON. Bài đổi nhiệt độ dùng SOAP để minh họa cách công bố phép tính qua WSDL và biểu diễn lỗi đầu vào bằng Fault.
2.2. Phát triển và kiểm thử dịch vụ
Kiểm tra dữ liệu trước khi xử lý
XML lưu dữ liệu theo cây phần tử. XSD mô tả cấu trúc được chấp nhận. xs:sequence quy định thứ tự, minOccurs và maxOccurs giới hạn số lần xuất hiện. Nếu không khai báo, mỗi giới hạn mặc định bằng 1. maxOccurs="unbounded" cho phép nhiều bản ghi.
Với sinh viên, mã là chuỗi dài đúng 8 ký tự để giữ được số 0 ở đầu. xs:date loại ngày 30/02. Điểm dùng xs:decimal với minInclusive bằng 0 và maxInclusive bằng 10. Cả 0 và 10 đều hợp lệ. Đơn giá xe dùng minExclusive bằng 0 nên giá 0 bị loại.
Nếu bổ sung trạng thái phòng, có thể giới hạn bằng hai phần tử xs:enumeration mang giá trị TRONG và BAO_TRI trong cùng xs:restriction. Khi đó, giá trị KHAC sẽ bị loại. Đây là ví dụ mở rộng ngoài lược đồ sinh viên và xe.
Đặt sv.xml cạnh sv.xsd. Khai báo xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" ở phần tử gốc và trỏ xsi:noNamespaceSchemaLocation đến sv.xsd. Chạy java KiemTraXML sv.xsd sv.xml. Đổi tệp cuối thành sv_loi.xml để kiểm tra lỗi. Chỉ mở XML trên trình duyệt chưa chứng minh dữ liệu đạt XSD.
Công bố và gọi dịch vụ SOAP
@WebService đánh dấu lớp triển khai. Với lớp không khai báo package trong bài, đặt targetNamespace="http://service.ontap/". @WebMethod công bố thao tác và @WebParam đặt tên tham số. Endpoint.publish gắn đối tượng Java với địa chỉ HTTP.
Trong SoapUI, tạo SOAP Project và nhập http://localhost:8090/nhietdo?wsdl. Mở CsangF, thay giá trị c bằng 0 rồi gửi. Đối chiếu phần tử return với 32.0. Gửi lại với −274 bằng dấu trừ ASCII để kiểm tra HTTP 500 và nội dung Fault. Nếu không kết nối được, kiểm tra tiến trình Java và cổng trước khi kết luận lỗi nghiệp vụ.
2.2. Kiểm thử REST và đối chiếu kết quả
Từ yêu cầu HTTP đến JSON
HttpServer chuyển yêu cầu tới bộ xử lý theo đường dẫn. Đọc getRequestMethod() trước khi tra cứu. Với GET, lấy getRequestURI().getPath() để tách đường dẫn khỏi chuỗi truy vấn. So khớp /phong trước, sau đó mới tách mã sau /phong/.
Nếu tìm thấy P01, máy chủ lấy đối tượng tương ứng trong Map và trả 200. Nếu không có mã Z, phản hồi là 404 với thân {}. Máy chủ mã hóa JSON thành UTF-8, đặt Content-Type, gửi độ dài theo số byte và đóng luồng sau khi ghi.
Thực hiện trong Postman
Khởi động PhongRest. Trong Postman chọn Import và mở ketqua/PMTDV.postman_collection.json. Chọn từng yêu cầu bên dưới, nhấn Send và xem cả Status lẫn Body. Khởi động đủ bốn dịch vụ trước khi chạy toàn bộ collection.
01   GET http://127.0.0.1:8091/phong  →  200. Mảng phải có hai phần tử P01 và P02. Kiểm tra đơn giá lần lượt là 500000 và 750000.
02   GET http://127.0.0.1:8091/phong/P01  →  200. Thân là một đối tượng có maPhong bằng P01 và donGia bằng 500000.
03   GET http://127.0.0.1:8091/phong/Z  →  404. Đường dẫn đúng nhưng không tồn tại phòng Z. Kiểm tra thân phản hồi bằng {}.
04   POST http://127.0.0.1:8091/phong  →  405. Máy chủ chỉ đọc từ chối phương thức này. Gọi lại GET để xác nhận danh sách giữ nguyên.
Cách quyết định đạt hoặc không đạt
Collection kiểm tra tự động mã HTTP. Bộ kiểm thử Python kiểm tra thêm nội dung. Ví dụ, nếu GET theo mã trả 200 nhưng đưa về cả danh sách, ca kiểm thử vẫn thất bại. Với SOAP, cần kiểm tra giá trị trả về hoặc Fault. Với XML, cần đối chiếu kết luận hợp lệ của trình xác thực với từng dữ liệu đầu vào.
2.3. Trình bày kết quả kiểm thử
Ví dụ cho thuê xe dưới đây dùng ảnh chụp trang kết quả kiểm thử tự động. Mỗi dòng là một ca riêng. Các hình ở bài 6 và mục 6.3 trình bày kết quả theo từng nhóm bài.
 
A. Bộ xác thực chấp nhận X01 với giá 150000 và loại mã X1, giá 0 hoặc giá âm.
 
B. TinhTien trả 945000.0 cho 7 ngày và trả Fault khi số ngày bằng 0.
 
C. GET /xe/X01 trả đúng xe X01, còn GET /xe/Z trả 404 vì không có mã Z.
Thuyết minh giải pháp
Tệp xe.xml được kiểm tra theo xe.xsd trước khi đối chiếu dữ liệu mẫu. Khi nhận GET /xe/X01, máy chủ tách mã X01 và tra cứu trong bộ nhớ. Máy chủ trả JSON chứa đơn giá 150.000 đồng. Người kiểm thử truyền đơn giá này và 7 ngày vào TinhTien. Dịch vụ giảm 10% trên 1.050.000 đồng nên còn 945.000 đồng. Việc tách phép tính giúp kiểm tra riêng ngưỡng giảm giá. Hiện người gọi tự nhập đơn giá nên có thể nhập sai. Có thể khắc phục bằng cách để dịch vụ tính tiền lấy giá theo mã xe từ nguồn dữ liệu chung có thẩm quyền.
Cách phân tích một dịch vụ
Từ yêu cầu đến ranh giới nghiệp vụ
Khi khách yêu cầu “đặt P01 từ ngày 10 đến ngày 12”, hệ thống phải trả lời ba câu hỏi riêng. Khách có đủ điều kiện đặt hay không? Phòng có còn trống trong cả hai đêm hay không? Đơn đặt đã được ghi nhận hay chưa? Mỗi câu hỏi gắn với một nhóm dữ liệu và một nơi chịu trách nhiệm quyết định.
Bước	Cách thực hiện	Áp dụng vào khách sạn
1. Tìm tác nhân	Xác định người gửi và mục tiêu	Khách tìm phòng, nhân viên thêm phòng
2. Tìm thao tác	Tách động từ khỏi đối tượng	Tra cứu phòng, giữ chỗ, xác nhận đơn
3. Xác định chủ dữ liệu	Chỉ định dịch vụ có quyền cập nhật	Phòng quản lý lịch, Đặt phòng quản lý đơn
4. Viết hợp đồng	Ghi đầu vào, kết quả và lỗi	GET /phong/P01 trả 200 hoặc 404
5. Chọn giao tiếp	Xác định thông tin cần ngay	Chờ giữ chỗ, gửi thư sau
6. Chọn phép thử	Thử thành công, biên, lỗi và đồng thời	Hai khách đặt cùng phòng trùng ngày
Các nguyên tắc thiết kế
Hợp đồng rõ ràng giúp bên gọi biết cần truyền gì và cách xử lý lỗi. Dịch vụ có tính tự chủ khi có thể thay đổi cách lưu dữ liệu mà không buộc ứng dụng sửa cách gọi. Liên kết lỏng đòi hỏi bên gọi chỉ dựa vào hợp đồng đã công bố.
Một dịch vụ có tính gắn kết cao khi các thao tác của nó cùng phục vụ một mục tiêu. Ví dụ, kiểm tra lịch và giữ phòng nên ở cùng nơi để tránh hai dịch vụ đưa ra hai kết luận trái ngược về một phòng.
Tiêu chí kiểm chứng
Một phép thử cần ghi trạng thái ban đầu, yêu cầu, kết quả dự kiến và kết quả quan sát. Với thao tác ghi, cần kiểm tra cả dữ liệu sau khi gọi. Ví dụ, khi thêm phòng trùng mã, bản ghi cũ phải giữ nguyên đơn giá.
Bài 1  |  Hệ thống đặt phòng khách sạn
Khách tra cứu phòng theo ngày, chọn phòng và gửi yêu cầu đặt. Hệ thống chỉ xác nhận khi giữ được phòng trong toàn bộ thời gian lưu trú. Khi khách hủy, phòng được mở lại cho lượt đặt tiếp theo.
Phân chia theo nghiệp vụ
Vi dịch vụ	Thao tác	Dữ liệu sở hữu
Khách hàng	Tra cứu, kiểm tra khách	Mã khách, họ tên, email
Phòng	Tra cứu, thêm phòng, giữ và giải phóng phòng	Mã phòng, giá đêm, lịch giữ phòng
Đặt phòng	Tạo, xác nhận, hủy đơn	Mã đơn, mã khách, mã phòng, ngày đến và đi, trạng thái
Thông báo	Gửi xác nhận, thử lại khi gửi lỗi	Mã sự kiện, địa chỉ nhận, lịch sử gửi
Sơ đồ giao tiếp
 
Nét liền biểu thị lời gọi đồng bộ. Nét đứt biểu thị sự kiện bất đồng bộ.
Xử lý hai yêu cầu trùng lịch
API Gateway xác thực yêu cầu và chuyển đến dịch vụ Đặt phòng. Dịch vụ Phòng kiểm tra lịch và ghi nhận giữ chỗ trong cùng một giao dịch. Nếu hai khách cùng chọn P01 vào cùng ngày, chỉ một yêu cầu được giữ chỗ. Yêu cầu còn lại nhận 409 Conflict.
Nếu lưu đơn thất bại, dịch vụ Đặt phòng yêu cầu trả chỗ. Sau khi lưu thành công, hệ thống phát sự kiện để gửi thư. Lỗi gửi thư không làm mất đơn đã xác nhận.
Bài 1  |  Luồng đặt và hủy phòng
Tình huống đặt hai đêm
Giả sử khách KH01 đặt P01 từ ngày 10/01/2027 đến 12/01/2027. Ngày trả phòng không tính tiền. Với đơn giá 500.000 đồng một đêm, tổng tiền dự kiến là 2 × 500.000 = 1.000.000 đồng.
Thứ tự	Trao đổi	Kết quả cần ghi nhận
1	Khách gửi mã phòng, ngày đến và ngày đi qua Gateway	Lấy mã khách từ phiên đăng nhập
2	Đặt phòng kiểm tra khách và hai ngày	Ngày đi phải sau ngày đến
3	Phòng khóa phần lịch liên quan và kiểm tra trùng	Cấp mã giữ chỗ hoặc từ chối
4	Đặt phòng lưu đơn cùng đơn giá đã chốt	Có mã đơn và trạng thái xác nhận
5	Đặt phòng phát sự kiện xác nhận	Thông báo gửi thư đúng một lần theo mã sự kiện
6	Khách hủy một đơn còn được hủy	Trả chỗ, lưu trạng thái hủy và gửi kết quả
Điều kiện trùng lịch
Hai khoảng lưu trú giao nhau khi ngày đến mới nhỏ hơn ngày đi cũ và ngày đi mới lớn hơn ngày đến cũ. Chỉ xét các lượt giữ chỗ còn hiệu lực hoặc đơn đã xác nhận.
Lịch mới trong tháng 1	So với đơn 10–12	Quyết định dự kiến
09–10	Trả đúng lúc đơn cũ bắt đầu	Cho phép
11–13	Trùng đêm ngày 11	Từ chối với 409
12–14	Đến đúng ngày trả phòng	Cho phép
12–12	Không có đêm lưu trú	Từ chối với 400
Xử lý mất phản hồi
Nếu lệnh giữ phòng hết thời gian chờ, bên gọi chưa biết kết quả. Hệ thống cần tra cứu theo mã yêu cầu trước khi gửi lại. Có thể đặt thời hạn cho lượt giữ chỗ để tự trả phòng khi việc tạo đơn bị gián đoạn. Đây là phương án thiết kế cần kiểm thử khi triển khai dịch vụ đặt phòng.
Bài 2  |  Thiết kế REST API cho phòng
Tài nguyên /phong biểu diễn danh mục phòng. Đơn giá tính bằng đồng cho một đêm. Việc phòng có trong danh mục chưa đủ để kết luận phòng còn trống vào ngày khách chọn.
Phương thức và URI	Dữ liệu vào	Phản hồi
GET /phong	Không có thân yêu cầu	200 và mảng phòng, trả [] khi rỗng
GET /phong/{ma}	Mã trên đường dẫn, ví dụ P01	200 và một phòng hoặc 404 nếu thiếu
POST /phong	JSON gồm maPhong và donGia	201 nếu tạo mới, 400 nếu sai dữ liệu, 409 nếu trùng mã
Ví dụ thêm phòng
POST /phong HTTP/1.1
Content-Type: application/json

{"maPhong":"P03","donGia":650000}

HTTP/1.1 201 Created
Location: /phong/P03
Content-Type: application/json

{"maPhong":"P03","donGia":650000}
Quy ước đề xuất cho POST là mã phòng không rỗng và đơn giá lớn hơn 0. Ví dụ, đơn giá −1 bị từ chối với 400. Gửi lại P03 sau khi đã tạo thành công dẫn đến 409.
Hai lý do chọn REST
1. Mỗi phòng có URI riêng. Ứng dụng web hoặc di động có thể dùng GET để đọc và POST để thêm phòng bằng thư viện HTTP sẵn có.
2. JSON biểu diễn trực tiếp danh sách và từng phòng. Với hai trường dữ liệu, ứng dụng có thể đọc kết quả mà không cần xử lý lớp bao XML của SOAP.
Phạm vi triển khai
POST thuộc hợp đồng thiết kế ở bài 2. Bài 5 chỉ yêu cầu hai thao tác GET nên máy chủ thử nghiệm trả 405 và tiêu đề Allow: GET khi nhận POST.
Bài 2  |  Hợp đồng và tiêu chí nghiệm thu
Cấu trúc dữ liệu đề xuất
Trường	Ràng buộc	Ví dụ và cách xử lý
maPhong	Chuỗi bắt buộc, duy nhất sau khi bỏ khoảng trắng hai đầu	P03 hợp lệ, mã trắng trả 400
donGia	Số nguyên dương tính bằng đồng mỗi đêm	650000 hợp lệ, 0 hoặc số âm trả 400
Đọc danh sách và đọc chi tiết
GET /phong
200 OK
[{"maPhong":"P01","donGia":500000},{"maPhong":"P02","donGia":750000}]

GET /phong/P01
200 OK
{"maPhong":"P01","donGia":500000}

GET /phong/Z
404 Not Found
{}
Một danh sách rỗng vẫn là một tài nguyên hợp lệ nên GET /phong trả 200 và []. Với GET /phong/Z, bên gọi yêu cầu một phòng cụ thể. Khi không có mã Z, 404 cho phép ứng dụng thông báo phòng không tồn tại.
Kiểm thử thiết kế thêm phòng
Điều kiện ban đầu	Yêu cầu POST /phong	Kết quả mong đợi
Chưa có P03	Mã P03, giá 650000	201, Location /phong/P03, đọc lại đúng giá
Đã có P03	Mã P03, giá 720000	409, giữ giá 650000
Chưa có P04	Mã P04, giá 0	400, không tạo P04
Hai người thêm P05	Hai yêu cầu hợp lệ đồng thời	Một 201 và một 409, chỉ một bản ghi
Để thực thi điều kiện duy nhất khi có nhiều yêu cầu đồng thời, đặt ràng buộc duy nhất trên mã phòng trong cơ sở dữ liệu. Ánh xạ lỗi trùng khóa sang 409. Các ca POST trên là tiêu chí nghiệm thu cho phần mở rộng.
Bài 3  |  Danh sách sinh viên
sv.xsd
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
 <xs:element name="DanhSachSinhVien">
  <xs:complexType>
   <xs:sequence>
    <xs:element name="SinhVien" maxOccurs="unbounded">
     <xs:complexType>
      <xs:sequence>
       <xs:element name="MaSV">
        <xs:simpleType>
         <xs:restriction base="xs:string">
          <xs:length value="8"/>
         </xs:restriction>
        </xs:simpleType>
       </xs:element>
       <xs:element name="HoTen">
        <xs:simpleType>
         <xs:restriction base="xs:token">
          <xs:minLength value="1"/>
         </xs:restriction>
        </xs:simpleType>
       </xs:element>
       <xs:element name="NgaySinh" type="xs:date"/>
       <xs:element name="Diem">
        <xs:simpleType>
         <xs:restriction base="xs:decimal">
          <xs:minInclusive value="0"/>
          <xs:maxInclusive value="10"/>
         </xs:restriction>
        </xs:simpleType>
       </xs:element>
      </xs:sequence>
     </xs:complexType>
    </xs:element>
   </xs:sequence>
  </xs:complexType>
 </xs:element>
</xs:schema>
sv.xml
<DanhSachSinhVien xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:noNamespaceSchemaLocation="sv.xsd">
  <SinhVien>
    <MaSV>B23DC001</MaSV><HoTen>Trần Hà</HoTen>
    <NgaySinh>2005-10-18</NgaySinh><Diem>8.5</Diem>
  </SinhVien>
</DanhSachSinhVien>
Đặt hai tệp cùng thư mục. Thuộc tính xsi:noNamespaceSchemaLocation tham chiếu đến lược đồ. Chạy Validate XML để kiểm tra cấu trúc và từng giá trị theo XSD.
Bài 3  |  Giải thích lược đồ sinh viên
Phân biệt đúng cú pháp và hợp lệ
Một XML có thẻ đóng mở khớp nhau và một phần tử gốc có thể vẫn sai nghiệp vụ. Ví dụ, <Diem>10.1</Diem> đúng cú pháp nhưng vượt giới hạn của sv.xsd. Trình phân tích cú pháp đọc được tài liệu, còn trình kiểm tra XSD sẽ từ chối nó.
Khai báo	Ý nghĩa	Ví dụ kiểm tra
xs:sequence	Các phần tử con xuất hiện theo thứ tự khai báo	Đặt Diem trước NgaySinh sẽ sai
maxOccurs="unbounded"	Không đặt giới hạn trên cho số sinh viên	Mặc định minOccurs là 1, danh sách rỗng sai
xs:length	Đúng số ký tự quy định	B23DC001 đủ 8 ký tự
xs:token và minLength	Chuẩn hóa khoảng trắng rồi kiểm tra độ dài	Tên chỉ có dấu cách bị loại
xs:date	Kiểm tra định dạng và ngày thực	2005-02-30 không tồn tại
xs:decimal	Số thập phân dùng dấu chấm	8.5 hợp lệ, 8,5 sai
minInclusive, maxInclusive	Bao gồm hai giá trị biên	0 và 10 đều hợp lệ
Ràng buộc danh sách giá trị
Nếu mở rộng hồ sơ để thêm trạng thái học, có thể giới hạn giá trị bằng xs:enumeration. Đoạn dưới đây là ví dụ bổ sung đặt trực tiếp trong xs:schema, chưa thêm vào cấu trúc bắt buộc của sinh viên.
<xs:simpleType name="TrangThaiHoc">
  <xs:restriction base="xs:string">
    <xs:enumeration value="DANG_HOC"/>
    <xs:enumeration value="BAO_LUU"/>
  </xs:restriction>
</xs:simpleType>
Muốn sử dụng kiểu này, khai báo một phần tử có type="TrangThaiHoc" trong sequence. Khi đó giá trị ngoài danh sách sẽ không hợp lệ. Nếu trường là tùy chọn, cần đặt minOccurs="0" để tài liệu cũ vẫn dùng được.
Bài 3  |  Kiểm tra XML bằng Java
Tệp KiemTraXML.java nhận hai đối số theo thứ tự XSD rồi XML. Chương trình nạp lược đồ cục bộ và chặn việc đọc DTD hoặc lược đồ ngoài. Cùng một lớp có thể kiểm tra cả danh sách sinh viên và danh sách xe.
import java.io.File;
import javax.xml.XMLConstants;
import javax.xml.transform.stream.StreamSource;
import javax.xml.validation.Schema;
import javax.xml.validation.SchemaFactory;
import org.xml.sax.SAXException;

public class KiemTraXML {
    public static void main(String[] args) throws Exception {
        if (args.length != 2) {
            System.err.println("java KiemTraXML schema.xsd data.xml");
            System.exit(2);
        }
        SchemaFactory factory = SchemaFactory.newInstance(
            XMLConstants.W3C_XML_SCHEMA_NS_URI);
        factory.setProperty(XMLConstants.ACCESS_EXTERNAL_DTD, "");
        factory.setProperty(XMLConstants.ACCESS_EXTERNAL_SCHEMA, "");
        Schema schema = factory.newSchema(new File(args[0]));
        try {
            schema.newValidator().validate(new StreamSource(new File(args[1])));
            System.out.println(args[1] + " VALID");
        } catch (SAXException e) {
            System.err.println("INVALID: " + e.getMessage());
            System.exit(1);
        }
    }
}

Thực hành trên hai tệp sinh viên
javac -encoding UTF-8 KiemTraXML.java
java KiemTraXML sv.xsd sv.xml
java KiemTraXML sv.xsd sv_loi.xml
Lần thứ nhất in sv.xml VALID. Lần thứ hai trả mã thoát 1 và báo cvc-maxInclusive-valid vì 10.1 vượt 10. Để sửa, thay 10.1 bằng 10 rồi chạy lại lệnh thứ hai. Không cần sửa lược đồ.
Liên kết với XSD
Thuộc tính xsi:noNamespaceSchemaLocation cung cấp đường dẫn gợi ý cho công cụ đọc XML khi dữ liệu không có không gian tên đích. Trong chương trình trên, chính đối số thứ nhất xác định lược đồ được dùng để kiểm tra.
Bài 4  |  SOAP chuyển đổi nhiệt độ
Công thức đổi từ Celsius sang Fahrenheit là F = C × 9/5 + 32. Chiều ngược lại dùng C = (F − 32) × 5/9. Hai ngưỡng −273,15 °C và −459,67 °F đều được chấp nhận.
NhietDo.java
import javax.jws.*;
import javax.xml.ws.Endpoint;

@WebService(targetNamespace = "http://service.ontap/")
public class NhietDo {
    @WebMethod
    public double CsangF(@WebParam(name="c") double c) {
        if (!Double.isFinite(c) || c < -273.15)
            throw new IllegalArgumentException("C phai >= -273.15");
        return c * 9 / 5 + 32;
    }
    @WebMethod
    public double FsangC(@WebParam(name="f") double f) {
        if (!Double.isFinite(f) || f < -459.67)
            throw new IllegalArgumentException("F phai >= -459.67");
        return (f - 32) * 5 / 9;
    }
    public static void main(String[] args) {
        Endpoint.publish("http://localhost:8090/nhietdo", new NhietDo());
    }
}

Ví dụ gọi CsangF trong SoapUI
Tạo dự án SOAP từ http://localhost:8090/nhietdo?wsdl. Chọn CsangF, nhập giá trị c rồi gửi yêu cầu sau đến địa chỉ dịch vụ.
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/"
            xmlns:m="http://service.ontap/">
  <s:Body>
    <m:CsangF><c>100</c></m:CsangF>
  </s:Body>
</s:Envelope>
Kết quả nằm trong phần tử return và có giá trị 212.0. Đổi c thành −274 để kiểm tra SOAP Fault. Với FsangC, thay tên thao tác và dùng phần tử f.
Công bố dịch vụ
Lớp không khai báo package nên @WebService chỉ rõ targetNamespace. @WebMethod công bố từng thao tác, @WebParam đặt tên tham số và Endpoint.publish mở địa chỉ nhận yêu cầu.
Bài 4  |  Từ WSDL đến SOAP Fault
Đọc hợp đồng
WSDL mô tả thao tác, cấu trúc thông điệp, cách truyền và địa chỉ dịch vụ. Khi SoapUI nhập WSDL, công cụ dùng thông tin này để sinh yêu cầu mẫu. Đường dẫn có ?wsdl dùng để đọc hợp đồng. Yêu cầu tính toán được gửi bằng POST tới đường dẫn không có ?wsdl.
Thành phần	Vai trò	Ứng dụng trong bài
types và schema	Mô tả kiểu đầu vào, đầu ra	c, f và return có kiểu double
portType	Khai báo thao tác	CsangF và FsangC
binding	Quy định cách đóng gói thông điệp	SOAP 1.1 trên HTTP
service và port	Cung cấp địa chỉ gọi	http://localhost:8090/nhietdo
Gọi chiều Fahrenheit sang Celsius
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/"
            xmlns:m="http://service.ontap/">
  <s:Body>
    <m:FsangC><f>212</f></m:FsangC>
  </s:Body>
</s:Envelope>
Với 212 °F, giá trị tính được là (212 − 32) × 5/9 = 100 °C. Khi kiểm thử bằng số thực, chương trình dùng dung sai để tránh đánh trượt một kết quả chỉ lệch do biểu diễn nhị phân.
Phân tích lỗi thực tế với −274 °C
<S:Fault xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
  <faultcode>S:Server</faultcode>
  <faultstring>C phai &gt;= -273.15</faultstring>
</S:Fault>
Đây là phần Fault rút gọn từ phản hồi HTTP 500. JAX-WS chuyển ngoại lệ Java chưa được ánh xạ thành lỗi Server. Để bên gọi nhận biết rõ dữ liệu sai, bản triển khai mở rộng có thể khai báo lỗi nghiệp vụ kiểu @WebFault và đưa ngưỡng cho phép vào detail.
Bài 5  |  Tra cứu phòng bằng Java
PhongRest.java
import com.sun.net.httpserver.HttpServer;
import java.io.*;
import java.net.InetSocketAddress;
import java.util.*;

public class PhongRest {
    public static void main(String[] args) throws IOException {
        Map<String, String> ds = new LinkedHashMap<>();
        ds.put("P01", "{\"maPhong\":\"P01\",\"donGia\":500000}");
        ds.put("P02", "{\"maPhong\":\"P02\",\"donGia\":750000}");
        HttpServer sv = HttpServer.create(new InetSocketAddress("127.0.0.1", 8091), 0);
        sv.createContext("/phong", ex -> {
            String path = ex.getRequestURI().getPath();
            int code = 404;
            String out = "{}";
            if (!"GET".equals(ex.getRequestMethod())) {
                ex.getResponseHeaders().set("Allow", "GET");
                code = 405;
            } else if (path.equals("/phong")) {
                code = 200;
                out = "[" + String.join(",", ds.values()) + "]";
            } else if (path.startsWith("/phong/")) {
                String phong = ds.get(path.substring("/phong/".length()));
                if (phong != null) { code = 200; out = phong; }
            }
            byte[] res = out.getBytes("UTF-8");
            ex.getResponseHeaders().set("Content-Type", "application/json; charset=utf-8");
            ex.sendResponseHeaders(code, res.length);
            try (OutputStream os = ex.getResponseBody()) { os.write(res); }
        });
        sv.start();
    }
}
HttpServer xác định phương thức trước khi đọc tài nguyên. LinkedHashMap giữ thứ tự thêm bản ghi. Độ dài phản hồi được tính theo số byte UTF-8 để khớp với dữ liệu gửi đi.
Kiểm tra bằng Postman
Chọn GET, nhập http://127.0.0.1:8091/phong rồi nhấn Send. Thêm /P01 để xem một phòng và thay bằng /Z để kiểm tra mã 404. Chuyển sang POST trên /phong để kiểm tra mã 405.
Bài 5  |  Cách máy chủ xử lý GET
Lần theo yêu cầu GET /phong/P01
Bước	Biểu thức hoặc thao tác	Giá trị quan sát được
1	Đọc getRequestMethod()	GET
2	Đọc getRequestURI().getPath()	/phong/P01
3	Bỏ tiền tố /phong/	P01
4	Tra ds.get("P01")	Đối tượng JSON của P01
5	Đặt Content-Type	application/json với UTF-8
6	Gửi mã và ghi thân phản hồi	200, giá 500000
Vì sao khởi tạo code = 404?
Máy chủ đặt mặc định 404 và thân phản hồi {}. Khi đường dẫn là danh sách hoặc tìm được bản ghi, nhánh tương ứng thay mã thành 200 và điền JSON. Trường hợp sai phương thức có nhánh riêng trả 405 trước khi tra cứu.
Ghi phản hồi an toàn
byte[] res = out.getBytes("UTF-8");
ex.getResponseHeaders().set("Content-Type",
    "application/json; charset=utf-8");
ex.sendResponseHeaders(code, res.length);
try (OutputStream os = ex.getResponseBody()) {
    os.write(res);
}
Một ký tự tiếng Việt có thể chiếm nhiều byte. Vì vậy Content-Length phải tính theo mảng byte đã mã hóa. Khối try-with-resources đóng luồng sau khi ghi kể cả khi phát sinh lỗi.
Hạn chế và hướng mở rộng
Chương trình chỉ đọc các chuỗi JSON cố định nên cách ghép mảng hiện tại đủ cho hai bản ghi mẫu. Khi cho phép nhập tên phòng từ người dùng, nên dùng thư viện chuyển đối tượng thành JSON để xử lý dấu ngoặc kép và ký tự xuống dòng. Nếu triển khai cập nhật đồng thời, chuyển phần lưu trữ sang cơ sở dữ liệu có giao dịch.
Bài 6  |  Báo cáo kiểm thử bài 3 và 4
Bài 3. Kiểm tra ràng buộc sinh viên
 
Hình 1. Mỗi dòng ghi giá trị gốc và giá trị thay thế trong một lần kiểm tra độc lập.
Bộ kiểm tra nạp sv.xsd rồi đọc sv.xml. Mỗi sinh viên phải có bốn trường đúng thứ tự. Mã B23DC001 có đủ tám ký tự, còn SV1 bị loại. Hai điểm biên 0 và 10 đều hợp lệ. Kiểu xs:date loại ngày 30 tháng 2 và xs:token giúp phát hiện tên chỉ có khoảng trắng. Lược đồ chưa chặn mã trùng nhau. Có thể bổ sung xs:unique cho MaSV trong danh sách.
Bài 4. Kiểm tra hai chiều chuyển đổi
 
Hình 2. Dịch vụ đổi đúng hai mốc đông và sôi của nước, đồng thời trả Fault khi đầu vào dưới giới hạn.
JAX-WS đọc phần tử trong SOAP Body và gọi phương thức tương ứng. Phương thức kiểm tra ngưỡng trước khi tính. Với 100 °C, máy chủ trả 212 °F. Giá trị −460 °F bị từ chối bằng SOAP Fault để bên gọi phân biệt lỗi với kết quả số. Kiểu double tạo sai số nhỏ tại −273,15 °C. Khi hiển thị, có thể làm tròn kết quả đến hai chữ số thập phân để nhận −459,67 °F.
Bài 6  |  Báo cáo kiểm thử bài 5
 
Hình 3. GET trả hai phòng, một phòng hoặc 404 tùy đường dẫn, còn POST trả 405.
Máy chủ tiếp nhận GET /phong/P01 và tách mã P01 khỏi đường dẫn. Chương trình tra mã trong bảng ánh xạ để lấy thông tin phòng. Khi tìm thấy, máy chủ trả HTTP 200 cùng đơn giá 500.000 đồng. Với mã Z, máy chủ trả 404 để ứng dụng biết tài nguyên không tồn tại. Truy vấn cả danh sách trả về mảng JSON để giao diện có thể duyệt từng phòng. Dữ liệu trong bộ nhớ không lưu được các thay đổi sau khi khởi động lại. Có thể khắc phục bằng cách lưu phòng vào cơ sở dữ liệu có khóa chính là mã phòng.
Cách chạy lại các bài Java
Lưu từng lớp vào tệp cùng tên theo mã trong báo cáo. Với JDK 8, mở terminal tại thư mục chứa tệp và chạy các lệnh dưới đây. Mỗi máy chủ cần một cửa sổ riêng.
javac -encoding UTF-8 NhietDo.java PhongRest.java ThueXe.java XeRest.java
java NhietDo
java PhongRest
java ThueXe
java XeRest
Môi trường kiểm thử dùng OpenJDK 21 và JAX-WS RI 2.3.7. Nếu dùng cấu hình này, giải nén jaxws-ri cạnh các tệp Java và thêm thư viện khi biên dịch, chạy. Ví dụ trên Windows dùng các lệnh sau.
javac -encoding UTF-8 -cp ".;jaxws-ri/lib/*" *.java
java -cp ".;jaxws-ri/lib/*" NhietDo
Trên Linux, thay dấu chấm phẩy trong classpath bằng dấu hai chấm. Các ảnh trong báo cáo chụp trang kết quả của chương trình kiểm thử cục bộ dùng lxml và HTTP, không phải giao diện SoapUI hoặc Postman.
6.1  |  Hệ thống đăng ký học phần
Dịch vụ	Trách nhiệm	Dữ liệu sở hữu
Sinh viên	Kiểm tra tư cách và học phần đã đạt	Mã sinh viên, trạng thái, kết quả học
Lớp học phần	Tra cứu, tạo lớp, giữ và trả chỗ	Mã lớp, môn, lịch, sĩ số tối đa, chỗ đã giữ
Đăng ký	Đăng ký, kiểm tra trùng lịch, hủy	Mã đăng ký, mã lớp, mã sinh viên, trạng thái
Thông báo	Gửi kết quả và thử lại	Mã sự kiện, kênh, trạng thái gửi
Luồng đăng ký và hủy
 
Nét liền biểu thị lời gọi đồng bộ. Nét đứt biểu thị sự kiện bất đồng bộ.
Đăng ký kiểm tra điều kiện học và lịch của sinh viên trước khi yêu cầu giữ chỗ. Nếu lớp hết chỗ, hệ thống trả 409. Khi hủy, hệ thống cập nhật bản ghi và trả chỗ đúng một lần. Thông báo được gửi sau khi thay đổi đã được ghi nhận.
Hợp đồng dịch vụ Lớp học phần
Phương thức và URI	Đầu vào	Kết quả
GET /lophocphan	Không bắt buộc tham số	200 và danh sách lớp
GET /lophocphan/{maLop}	Ví dụ CT01	200 và chi tiết hoặc 404
POST /lophocphan	Mã lớp, mã môn, lịch, sức chứa	201 tạo lớp, 400 dữ liệu sai, 409 trùng mã
{"maLop":"CT01","maMon":"INT01","lich":"T2-07:00","sucChua":40}
Chọn REST vì ứng dụng web có thể tra cứu lớp trực tiếp bằng HTTP GET. Ngoài ra, JSON cho phép dùng cùng cấu trúc dữ liệu lớp trên web và ứng dụng di động.
6.1  |  Đăng ký và hủy học phần
Dữ liệu và điều kiện
Giả sử SV01 đã đạt học phần tiên quyết và chưa đăng ký CT01. Lớp có 40 chỗ, 39 chỗ đã được sử dụng. SV01 và SV02 gửi yêu cầu cùng lúc. Cả hai có thể cùng nhìn thấy một chỗ trống trên màn hình.
Quyết định tại dịch vụ Lớp học phần
UPDATE lop_hoc_phan
SET da_giu = da_giu + 1
WHERE ma_lop = 'CT01' AND da_giu < suc_chua;
Đây là mã SQL minh họa. Câu cập nhật có điều kiện được thực hiện trong giao dịch cùng thao tác ghi mã giữ chỗ. Nếu một dòng thay đổi, yêu cầu được cấp chỗ. Nếu không có dòng nào thay đổi, cần phân biệt mã lớp không tồn tại với lớp đã đầy.
Tình huống	Hành vi cần kiểm tra	Kết quả dự kiến
Còn một chỗ	Hai sinh viên cùng đăng ký	Một thành công, một bị từ chối, sĩ số 40
Đăng ký trùng	SV01 gửi lại cùng mã yêu cầu	Trả lại kết quả cũ, không trừ thêm chỗ
Trùng giờ học	SV01 đã có lớp cùng giờ	Từ chối trước khi giữ chỗ
Hủy hai lần	Gửi lại lệnh hủy cùng đơn	Chỉ trả một chỗ
Gửi thư lỗi	Đã xác nhận đăng ký	Giữ nguyên đơn, gửi lại thông báo
Hủy đăng ký
Dịch vụ Đăng ký kiểm tra người yêu cầu có sở hữu bản ghi và còn thời hạn hủy. Nếu hợp lệ, dịch vụ chuyển đơn sang trạng thái chờ hủy rồi gọi trả chỗ theo mã giữ chỗ. Khi nhận xác nhận, hệ thống ghi trạng thái đã hủy và phát sự kiện. Nếu mất phản hồi, hệ thống tra cứu trạng thái theo mã giữ chỗ để tránh cộng thêm một chỗ.
Ví dụ sự kiện
{"eventId":"E01","type":"DangKyThanhCong",
 "maDangKy":"DK01","maLop":"CT01","maSV":"SV01"}
Dịch vụ Thông báo lưu mã sự kiện đã xử lý để tránh gửi thư trùng khi cùng sự kiện được chuyển lại.
6.2a  |  Danh sách xe cho thuê
xe.xsd
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
 <xs:element name="DanhSachXe">
  <xs:complexType>
   <xs:sequence>
    <xs:element name="Xe" maxOccurs="unbounded">
     <xs:complexType>
      <xs:sequence>
       <xs:element name="MaXe">
        <xs:simpleType>
         <xs:restriction base="xs:string">
          <xs:length value="3"/>
         </xs:restriction>
        </xs:simpleType>
       </xs:element>
       <xs:element name="DonGia">
        <xs:simpleType>
         <xs:restriction base="xs:decimal">
          <xs:minExclusive value="0"/>
         </xs:restriction>
        </xs:simpleType>
       </xs:element>
      </xs:sequence>
     </xs:complexType>
    </xs:element>
   </xs:sequence>
  </xs:complexType>
 </xs:element>
</xs:schema>
xe.xml
<DanhSachXe xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:noNamespaceSchemaLocation="xe.xsd">
  <Xe><MaXe>X01</MaXe><DonGia>150000</DonGia></Xe>
</DanhSachXe>
Đặt hai tệp cùng thư mục. Thuộc tính xsi:noNamespaceSchemaLocation tham chiếu đến lược đồ. Chạy Validate XML để kiểm tra cấu trúc và từng giá trị theo XSD.
6.2b  |  SOAP tính tiền thuê xe
ThueXe.java
import javax.jws.WebMethod;
import javax.jws.WebService;
import javax.xml.ws.Endpoint;

@WebService(targetNamespace = "http://service.ontap/")
public class ThueXe {
    @WebMethod
    public double TinhTien(int soNgay, double donGia) {
        if (soNgay <= 0 || !Double.isFinite(donGia) || donGia <= 0)
            throw new IllegalArgumentException("So ngay va don gia phai > 0");
        double tien = soNgay * donGia;
        return soNgay >= 7 ? tien * 0.9 : tien;
    }

    public static void main(String[] args) {
        Endpoint.publish("http://localhost:8080/thuexe", new ThueXe());
        System.out.println("WSDL: http://localhost:8080/thuexe?wsdl");
    }
}
Quy tắc tính tiền
Số ngày phải là số nguyên dương và đơn giá phải lớn hơn 0. Từ ngày thuê thứ bảy, mức giảm 10% áp dụng cho toàn bộ kỳ thuê. Với 7 ngày, tiền gốc là 7 × 150.000 = 1.050.000 đồng. Trừ 105.000 đồng, khách thanh toán 945.000 đồng.
Số ngày	Đơn giá (đồng/ngày)	Kết quả
3	150.000	450.000 đồng
6	150.000	900.000 đồng
7	150.000	945.000 đồng
0	150.000	SOAP Fault
2	0	SOAP Fault
Yêu cầu mẫu
Nhập http://localhost:8080/thuexe?wsdl vào SoapUI. Trong SOAP Body, arg0 là số ngày và arg1 là đơn giá.
<m:TinhTien xmlns:m="http://service.ontap/">
  <arg0>7</arg0><arg1>150000</arg1>
</m:TinhTien>
6.2c  |  REST tra cứu xe
XeRest.java
import com.sun.net.httpserver.HttpServer;
import java.io.*;
import java.net.InetSocketAddress;
import java.util.*;

public class XeRest {
    public static void main(String[] args) throws IOException {
        Map<String, String> ds = new LinkedHashMap<>();
        ds.put("X01", "{\"maXe\":\"X01\",\"donGia\":150000}");
        HttpServer sv = HttpServer.create(new InetSocketAddress("127.0.0.1", 8081), 0);
        sv.createContext("/xe", ex -> {
            String path = ex.getRequestURI().getPath();
            int code = 404;
            String out = "{}";
            if (!"GET".equals(ex.getRequestMethod())) {
                ex.getResponseHeaders().set("Allow", "GET");
                code = 405;
            } else if (path.equals("/xe")) {
                code = 200;
                out = "[" + String.join(",", ds.values()) + "]";
            } else if (path.startsWith("/xe/")) {
                String xe = ds.get(path.substring("/xe/".length()));
                if (xe != null) { code = 200; out = xe; }
            }
            byte[] res = out.getBytes("UTF-8");
            ex.getResponseHeaders().set("Content-Type", "application/json; charset=utf-8");
            ex.sendResponseHeaders(code, res.length);
            try (OutputStream os = ex.getResponseBody()) { os.write(res); }
        });
        sv.start();
    }
}
HttpServer xác định phương thức trước khi đọc tài nguyên. LinkedHashMap giữ thứ tự thêm bản ghi. Độ dài phản hồi được tính theo số byte UTF-8 để khớp với dữ liệu gửi đi.
Kiểm tra kết quả
Gọi GET http://127.0.0.1:8081/xe để xem danh sách. Với /xe/X01, phản hồi là một đối tượng có đơn giá 150000. Với /xe/Z, phản hồi là {} kèm mã 404. Dữ liệu mẫu được khởi tạo trong Java và trùng với bản ghi trong xe.xml.
6.2  |  Đối chiếu dữ liệu thuê xe
Kiểm tra từ XML đến kết quả tính tiền
Ba thành phần trong đề chạy độc lập. Quy trình dưới đây mô tả cách người kiểm thử chuyển dữ liệu giữa chúng. Máy chủ REST khởi tạo sẵn X01 trong bộ nhớ và dịch vụ tính tiền nhận đơn giá qua tham số.
Bước	Đầu vào	Kết quả cần đối chiếu
1. Kiểm tra XML	xe.xsd và xe.xml	Mã X01 dài 3 ký tự, đơn giá 150000 lớn hơn 0
2. Tra cứu xe	GET /xe/X01	Đối tượng có maXe X01 và donGia 150000
3. Tính tiền	arg0 = 7, arg1 = 150000	SOAP trả 945000.0
4. Kiểm tra chéo	7 × 150000 × 0,9	945000 đồng, khớp phản hồi
Thông điệp SOAP đầy đủ
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/"
            xmlns:m="http://service.ontap/">
  <s:Body>
    <m:TinhTien>
      <arg0>7</arg0>
      <arg1>150000</arg1>
    </m:TinhTien>
  </s:Body>
</s:Envelope>
Phản hồi thực tế đã căn dòng
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
  <S:Body>
    <ns2:TinhTienResponse xmlns:ns2="http://service.ontap/">
      <return>945000.0</return>
    </ns2:TinhTienResponse>
  </S:Body>
</S:Envelope>
Vì sao phải thử cả 6 và 7 ngày?
Nếu lập trình nhầm điều kiện thành soNgay > 7, ca 6 ngày vẫn đúng nhưng ca 7 ngày trả 1.050.000 đồng. Nếu giảm giá riêng ngày thứ bảy, kết quả là 1.035.000 đồng. Cả hai sai lệch đều được phát hiện khi so với giá trị chuẩn 945.000 đồng.
6.3  |  Kết quả kiểm thử thuê xe
 
Hình 4. Xe X01 hợp lệ, còn mã hai ký tự và đơn giá không dương đều bị loại.
 
Hình 5. Thuê 7 ngày được giảm 10% trên tổng tiền, trong khi thuê 6 ngày vẫn tính đủ giá.
 
Hình 6. Máy chủ trả 200 cho X01 và 404 cho mã Z không có trong danh sách.
Thuyết minh
Khi nhận GET /xe/X01, máy chủ tách mã X01 từ URI. Dịch vụ tra cứu bản ghi và trả JSON chứa đơn giá 150.000 đồng. Ứng dụng có thể gửi đơn giá này cùng số ngày thuê đến TinhTien. Dịch vụ SOAP kiểm tra hai tham số trước khi áp dụng mức giảm. Tách thao tác tính tiền giúp nhiều ứng dụng dùng chung quy tắc giảm giá. Tuy nhiên, bên gọi có thể truyền đơn giá khác giá niêm yết. Khi triển khai thực tế, dịch vụ nên nhận mã xe và tự lấy giá từ nguồn quản lý xe.
Phụ lục A  |  Chạy lại trên Windows
1. Chuẩn bị thư mục
Lấy gói mã nguồn theo hướng dẫn tại phụ lục D rồi giải nén. Mở thư mục chứa NhietDo.java và kiểm tra bằng java -version và javac -version. Cần JDK để biên dịch. Các tệp có khai báo javax.jws và javax.xml.ws nên lựa chọn đơn giản cho bài tập này là JDK 8 theo hướng dẫn môn học.
2. Biên dịch và kiểm tra dữ liệu
javac -encoding UTF-8 *.java
java KiemTraXML sv.xsd sv.xml
java KiemTraXML sv.xsd sv_loi.xml
java KiemTraXML xe.xsd xe.xml
java KiemTraXML xe.xsd xe_loi.xml
Hai tệp có hậu tố _loi phải bị từ chối. Nếu dùng JDK 17 hoặc 21, dùng JAX-WS RI 2.3.7 và lệnh có -cp đã nêu ở bài 6 cho các lớp SOAP. Gói mã nguồn không kèm bộ JDK hoặc thư viện JAX-WS.
3. Khởi động bốn tiến trình
Lệnh với JDK 8	Địa chỉ kiểm tra	Dấu hiệu hoạt động
java NhietDo	localhost:8090/nhietdo?wsdl	Có mô tả CsangF và FsangC
java PhongRest	127.0.0.1:8091/phong	Mảng có P01, P02
java ThueXe	localhost:8080/thuexe?wsdl	Có thao tác TinhTien
java XeRest	127.0.0.1:8081/xe	Mảng có X01
Giữ bốn cửa sổ mở trong lúc kiểm thử. Dùng tiền tố http:// khi nhập địa chỉ. Sau khi hoàn tất, nhấn Ctrl+C trong mỗi cửa sổ để dừng tiến trình.
4. Chạy kiểm thử tự động
py -m pip install lxml
py kiemthu.py
Chạy bằng Python 3 trong thư mục mã nguồn. Chương trình kiểm tra từng phản hồi và dừng khi gặp sai lệch. Dòng 33/33 PASS xuất hiện sau khi tất cả phép so sánh đạt. Thư mục ketqua chứa các trang kết quả và thông điệp SOAP trả về.
Phụ lục B  |  SoapUI và Postman
Nhập hợp đồng vào SoapUI
1. Chọn File → New SOAP Project. Nhập tên NhietDo. Tại Initial WSDL, nhập http://localhost:8090/nhietdo?wsdl và chọn tạo yêu cầu mẫu.
2. Mở CsangF → Request 1. Thay dấu hỏi trong phần tử c bằng 100, kiểm tra địa chỉ gửi kết thúc bằng /nhietdo rồi bấm nút gửi. Trong cửa sổ XML, tìm return bằng 212.0.
3. Thay 100 bằng -274. Kiểm tra Fault và thông báo giới hạn. Mở FsangC để thử lần lượt 32 và -460. Khi nhập XML, dùng dấu trừ ASCII và dấu chấm cho phần thập phân.
4. Tạo dự án ThueXe với http://localhost:8080/thuexe?wsdl. Mở TinhTien, nhập arg0 bằng 7, arg1 bằng 150000. Sau đó thay arg0 bằng 0 để kiểm tra Fault.
Chạy bộ yêu cầu trong Postman
1. Chọn Import và mở PMTDV.postman_collection.json trong thư mục ketqua. Bộ sưu tập có 21 yêu cầu HTTP, gồm 13 yêu cầu SOAP và 8 yêu cầu REST.
2. Chọn GET /phong/P01 rồi Send. Kiểm tra mã 200 và hai trường maPhong, donGia. Chọn GET /xe/Z và xác nhận mã 404, thân phản hồi {}.
3. Dùng Run collection để chạy lần lượt các yêu cầu. Mỗi yêu cầu có phép kiểm tra mã HTTP. Để đối chiếu thêm giá trị trong thân phản hồi, chạy kiemthu.py. Mười hai phép thử XML chỉ chạy trong chương trình kiểm thử cục bộ.
Xử lý sự cố
Hiện tượng	Nguyên nhân thường gặp	Cách xử lý
Connection refused	Dịch vụ chưa chạy hoặc sai cổng	Kiểm tra cửa sổ Java và URL
Address already in use	Cổng đã được sử dụng	Dừng bản chạy cũ của chính bài tập
Thiếu javax.xml.ws	JDK mới chưa có thư viện bổ sung	Kiểm tra phiên bản RI và classpath
Không thấy thao tác SOAP	Sai URL WSDL	Mở URL có ?wsdl rồi nhập lại
Nếu giảng viên yêu cầu ảnh từ máy cá nhân, chụp cửa sổ có đủ URL, đầu vào, mã HTTP và kết quả. Các hình 1–6 trong bài là ảnh trang kết quả do bộ kiểm thử cục bộ tạo.
Phụ lục C  |  Tổng hợp 33 ca kiểm thử
XML Schema • 12 ca
Mã ca	Dữ liệu thay đổi	Mong đợi và thực tế
SV01–03	Điểm 8.5, 0, 10	Cả ba hợp lệ
SV04–05	Điểm 10.1 và −1	Cả hai bị từ chối
SV06–08	Mã SV1, ngày 2005-02-30, tên chỉ có khoảng trắng	Từng trường hợp bị từ chối
XE01–04	Giá 150000, 0, −1 và mã X1	Chỉ trường hợp đầu hợp lệ
SOAP • 13 ca
Mã ca	Dữ liệu đầu vào	Mong đợi và thực tế
C01–04	0, 100, −273.15, −274 °C	32, 212, xấp xỉ −459.67 °F và Fault
F01–04	32, 212, −459.67, −460 °F	0, 100, −273.15 °C và Fault
T01–03	3, 6, 7 ngày với giá 150000	450000, 900000, 945000
T04–05	0 ngày hoặc giá 0	Cả hai trả HTTP 500 và Fault
REST • 8 ca
Mã ca	Thao tác	Mong đợi và thực tế
P01–02	GET /phong và /phong/P01	200, mảng hai phòng và đối tượng P01
P03–04	GET /phong/Z và POST /phong	404 và 405, cùng trả {}
R01–02	GET /xe và /xe/X01	200, mảng một xe và đối tượng X01
R03–04	GET /xe/Z và POST /xe	404 và 405, cùng trả {}
Phạm vi kết luận
Các kết quả xác nhận hành vi của mã mẫu trên dữ liệu đã nêu. Bộ kiểm thử chưa đo tải đồng thời, chưa kiểm tra lưu trữ sau khởi động lại và chưa triển khai các giao dịch đặt phòng hoặc đăng ký học phần. Vì vậy, bảng trên chỉ tính các ca đã thực thi.
Đối chiếu kiến thức và tài liệu
Kiến trúc hướng dịch vụ và vi dịch vụ
SOA tổ chức các năng lực nghiệp vụ thành dịch vụ có hợp đồng rõ ràng, liên kết lỏng và có thể kết hợp thành quy trình. Kiến trúc vi dịch vụ nhấn mạnh phạm vi nghiệp vụ hẹp, khả năng triển khai độc lập và quyền sở hữu dữ liệu của từng dịch vụ.
Khi giữ chỗ, bên gọi cần kết quả ngay nên dùng giao tiếp đồng bộ. Khi gửi thông báo, bên xử lý có thể nhận sự kiện sau. API Gateway cung cấp điểm vào chung để xác thực và định tuyến.
Phân biệt SOAP và REST
Tiêu chí	SOAP	REST
Bản chất	Giao thức trao đổi thông điệp	Phong cách kiến trúc dựa trên tài nguyên
Hợp đồng	Thường mô tả bằng WSDL và XSD	URI, phương thức, biểu diễn và mã phản hồi, có thể dùng OpenAPI
Dữ liệu	Thông điệp XML có Envelope và Body	Thường là JSON, cũng có thể dùng XML
Truyền tải	Thường qua HTTP, có thể dùng giao thức khác	Trong các bài này dùng HTTP
Phương thức và mã trạng thái
GET đọc tài nguyên. POST thường tạo mới trong tập hợp. PUT thay thế biểu diễn tại URI xác định. DELETE xóa tài nguyên. Có thể trả 200 khi có kết quả, 201 khi tạo mới và 204 khi thành công nhưng không có nội dung phản hồi.
400 biểu thị yêu cầu không hợp lệ, 404 là không tìm thấy tài nguyên, 405 là phương thức không được hỗ trợ và 409 biểu thị xung đột với trạng thái hiện tại.
Tài liệu sử dụng
Đề bài Phát triển phần mềm hướng dịch vụ V1, các mục 2–4 và 6.1–6.3. Bài giảng PTIT chương 1–5 về kiến trúc, phân tích, thiết kế và triển khai dịch vụ. Hướng dẫn cài đặt công cụ phần mềm thực hành học phần, mục I.1.1.
Phụ lục D  |  Bộ tệp thực hành
Cách lấy toàn bộ 33 tệp từ bản Word
Tạo một bản sao của tệp Word gốc. Đổi phần mở rộng của bản sao từ .docx sang .zip rồi mở bằng trình giải nén. Vào thư mục word, mở embeddings và lấy PMPTDV_Thuc_hanh.zip. Giải nén gói này vào một thư mục riêng trước khi chạy các lệnh ở phụ lục A.
Giữ nguyên bản Word gốc để có thể lấy lại các tệp sau này. Một số trình soạn thảo có thể loại bỏ tệp đính kèm khi lưu lại văn bản.
Tra cứu nội dung
Bài 3–5 và mục 6.2 trình bày đầy đủ năm tệp Java, hai lược đồ XSD và hai mẫu XML hợp lệ. Hai mẫu sai bên dưới dùng để kiểm tra khả năng phát hiện lỗi.
Phụ lục E chứa chương trình kiemthu.py. Khi chạy, chương trình tạo lại các trang kết quả HTML, phản hồi SOAP dạng XML và bộ yêu cầu Postman trong thư mục ketqua.
Phụ lục F ghi nhật ký của 33 ca kiểm thử. Để chạy riêng các yêu cầu HTTP, nhập ketqua/PMTDV.postman_collection.json vào Postman.
sv_loi.xml
<DanhSachSinhVien xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:noNamespaceSchemaLocation="sv.xsd">
  <SinhVien>
    <MaSV>B23DC001</MaSV><HoTen>Trần Hà</HoTen>
    <NgaySinh>2005-10-18</NgaySinh><Diem>10.1</Diem>
  </SinhVien>
</DanhSachSinhVien>
xe_loi.xml
<DanhSachXe xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:noNamespaceSchemaLocation="xe.xsd">
  <Xe><MaXe>X01</MaXe><DonGia>0</DonGia></Xe>
</DanhSachXe>
Phụ lục E  |  kiemthu.py  •  1/2
Lưu hai đoạn mã liên tiếp vào cùng tệp UTF-8, giữ nguyên thụt dòng. Có thể dùng trực tiếp tệp trong gói ở phụ lục D.
from lxml import etree as E
import urllib.request as u,html,types
import math,json,pathlib,sys
folder=pathlib.Path("ketqua")
folder.mkdir(exist_ok=True)
items=[]
def record(method,url,status,data=None):
 req=dict(method=method,url=url)
 if data:
  req.update(header=[dict(key="Content-Type",value="text/xml; charset=utf-8")],body=dict(mode="raw",raw=data))
 items.append(dict(name=f"{len(items)+1} {method} {url} [{status}]",request=req,event=[dict(listen="test",script=dict(type="text/javascript",exec=['pm.test("HTTP '+str(status)+'", function () { pm.response.to.have.status('+str(status)+'); });']))]))

class Session:
 def request(self,m,url,data=None,headers={}):
  try:r=u.build_opener(u.ProxyHandler({})).open(u.Request(url,data.encode() if data else None,headers,method=m))
  except u.HTTPError as e:r=e
  x=r.read();return types.SimpleNamespace(content=x,text=x.decode(),status_code=r.code,ok=r.code<400)
s=Session()
if True:
 def shot(n,t,L):
  print(n,L)
  open(folder/(n+".html") ,"w",encoding="utf-8").write('<style>body{margin:0;background:#eef4f8;color:#143252;font:20px monospace}div{padding:13px 20px;border-bottom:2px solid white;white-space:pre-wrap}header{background:#153958;color:white;padding:16px;font:bold 21px Arial}</style><header>'+t+'</header>'+''.join('<div>'+html.escape(i)+'</div>' for i in L))
 for n,tests in [('sv',[('8.5',v) for v in ['8.5','0','10','10.1','-1']]+[('B23DC001','SV1'),('2005-10-18','2005-02-30'),('Trần Hà',' ')]),('xe',[('150000',v) for v in ['150000','0','-1']]+[('X01','X1')])]:
  schema=E.XMLSchema(E.parse(n+'.xsd'));L=[]
  for a,v in tests:
   ok=schema.validate(E.fromstring(open(n+'.xml',encoding='utf-8').read().replace(a,v).encode()))
   assert ok == (v in ['8.5','0','10','150000'] and not (n=='xe' and v=='0')),v
   L.append(('VALID    ' if ok else 'INVALID  ')+a+' → '+repr(v))
  shot(n+"x",'XML Schema   /   '+n+'.xml   →   '+n+'.xsd',L)
Phụ lục E  |  kiemthu.py  •  2/2
 for n,port,ops in [('nhietdo',8090,[('CsangF',{'c':v}) for v in [0,100,-273.15,-274]]+[('FsangC',{'f':v}) for v in [32,212,-459.67,-460]]),('thuexe',8080,[('TinhTien',{'arg0':d,'arg1':g}) for d,g in [(3,150000),(6,150000),(7,150000),(0,150000),(2,0)]])]:
  url=f'http://localhost:{port}/'+n;L=[]
  for op,args in ops:
   data=''.join(f'<{k}>{v}</{k}>' for k,v in args.items())
   r=s.request("POST",url,data=f'<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/"><s:Body><m:{op} xmlns:m="http://service.ontap/">{data}</m:{op}></s:Body></s:Envelope>',headers={'Content-Type':'text/xml; charset=utf-8'})
   record("POST",url,r.status_code,f'<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/"><s:Body><m:{op} xmlns:m="http://service.ontap/">{data}</m:{op}></s:Body></s:Envelope>')
   (folder/(n+str(len(L)+1)+'.xml')).write_bytes(r.content)
   val=E.fromstring(r.content).xpath('string(//return|//faultstring)')
   expected=([32,212,-459.67,None,0,100,-273.15,None] if n=='nhietdo' else [450000,900000,945000,None,None])[len(L)]
   if expected is None: assert r.status_code==500 and E.fromstring(r.content).xpath('//faultstring') and val
   else: assert r.status_code==200 and math.isclose(float(val),expected,abs_tol=1e-8)
   L.append(op+'('+', '.join(map(str,args.values()))+')  →  '+str(r.status_code)+'  '+('Fault  ' if not r.ok else '')+val)
  shot(n,'SOAP 1.1   /   POST '+url,L)
 for n,port,key in [('phong',8091,'P01'),('xe',8081,'X01')]:
  url=f'http://127.0.0.1:{port}/'+n;L=[]
  for m,k in [('GET',''),('GET','/'+key),('GET','/Z'),('POST','')]:
   r=s.request(m,url+k)
   status=[200,200,404,405][len(L)]
   rows=[dict(maPhong='P01',donGia=500000),dict(maPhong='P02',donGia=750000)] if n=='phong' else [dict(maXe='X01',donGia=150000)]
   assert r.status_code==status and json.loads(r.text)==[rows,rows[0],{},{}][len(L)]
   record(m,url+k,status)
   L.append(f'{m} /{n}{k}   →   HTTP {r.status_code}\n'+r.text)
  shot(n,'REST   /   '+url,L)

(folder/'PMTDV.postman_collection.json').write_text(json.dumps(dict(info=dict(name="PMTDV",schema="https://schema.getpostman.com/json/collection/v2.1.0/collection.json"),item=items),indent=2),encoding='utf-8')
print('33/33 PASS')
Phụ lục F  |  Nhật ký kiểm thử
VALID và INVALID là kết luận của bộ kiểm tra XML. Một ca thử dữ liệu sai đạt yêu cầu khi hệ thống từ chối đúng như dự kiến. Các mã 404, 405 và lỗi SOAP cũng được đối chiếu theo nguyên tắc này.
svx ["VALID    8.5 → '8.5'" ,
"VALID    8.5 → '0'" ,
"VALID    8.5 → '10'" ,
"INVALID  8.5 → '10.1'" ,
"INVALID  8.5 → '-1'" ,
"INVALID  B23DC001 → 'SV1'" ,
"INVALID  2005-10-18 → '2005-02-30'" ,
"INVALID  Trần Hà → ' '"]
xex ["VALID    150000 → '150000'" ,
"INVALID  150000 → '0'" ,
"INVALID  150000 → '-1'" ,
"INVALID  X01 → 'X1'"]
nhietdo ['CsangF(0)  →  200  32.0',
'CsangF(100)  →  200  212.0',
'CsangF(-273.15)  →  200  -459.66999999999996',
'CsangF(-274)  →  500  Fault  C phai >= -273.15',
'FsangC(32)  →  200  0.0',
'FsangC(212)  →  200  100.0',
'FsangC(-459.67)  →  200  -273.15',
'FsangC(-460)  →  500  Fault  F phai >= -459.67']
thuexe ['TinhTien(3, 150000)  →  200  450000.0',
'TinhTien(6, 150000)  →  200  900000.0',
'TinhTien(7, 150000)  →  200  945000.0',
'TinhTien(0, 150000)  →  500  Fault  So ngay va don gia phai > 0',
'TinhTien(2, 0)  →  500  Fault  So ngay va don gia phai > 0']
phong ['GET /phong   →   HTTP 200
[{"maPhong":"P01","donGia":500000},{"maPhong":"P02","donGia":750000}]',
'GET /phong/P01   →   HTTP 200
{"maPhong":"P01","donGia":500000}',
'GET /phong/Z   →   HTTP 404
{}',
'POST /phong   →   HTTP 405
{}']
xe ['GET /xe   →   HTTP 200
[{"maXe":"X01","donGia":150000}]',
'GET /xe/X01   →   HTTP 200
{"maXe":"X01","donGia":150000}',
'GET /xe/Z   →   HTTP 404
{}',
'POST /xe   →   HTTP 405
{}']
33/33 PASS
