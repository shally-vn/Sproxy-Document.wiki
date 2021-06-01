# Sau đây là cách Fix những lỗi thường gặp 
## Cách tìm IP thiết bị Sproxy
* Sử dụng phần mềm [IP Scanner](https://download.advanced-ip-scanner.com/download/files/Advanced_IP_Scanner_2.5.3850.exe) để dò IP Sproxy , địa chỉ MAC của Sproxy được bắt đầu với `08:68:79:::`
* Nếu không tìm thấy IP Sproxy , bạn cần cần cắm dây cáp mạng trực tiếp vào modem gốc , không nên cắm vào switch , vì 1 số switch DHCP không chính xác , kiếm tra dây cáp mạng bấm chính xác hay chưa , và cần sử dụng dây cáp mạng chuẩn Cat 5e trở lên. Sau đó khởi động lại xem kết quả.
* **Rất nhiều Modem hỗ trợ tính năng `Bind Mac IP`, bạn nên sử dụng tính năng đó để đặt IP tĩnh cho thiết bị Sproxy**
## Đã cắm USB vào Hub, kết nối tới thiết bị Sproxy nhưng không thấy USB trên bảng điều khiển.
* `Nguồn điện không đủ ` mỗi USB có thể sử dụng điện 5V-0,5A , nếu bạn cắm nhiều USB thì thiết bị không cung cấp đủ nguồn điện dẫn tới USB không thể hoạt động , **Bạn cần cung cấp nguồn điện ngoài cho HUB USB ** có điện áp 5V - (1A->3A)
* `Thiết bị nhận sai thông tin phần cứng USB ` Bạn cần rút tất cả USB trên hub sau đó cắm lại chắc chắn vào HUB, và sau đó `Khởi động lại thiết bị`
## Các PORT proxy bị trùng IP lẫn nhau.
* `nguyên nhân các USB bị trùng Gateway` bạn cần thay đổi `IP Gateway` các USB không được trùng nhau
## Proxy tự động thay đổi IP
* `Đây là 1 tính năng` bạn cần vào mục Settings -> General tắt tính năng luôn luôn duy trì kết nối proxy . bởi vì hệ thống sẽ luôn kiểm tra Proxy còn có kết nối internet hay không , nhưng các trang web đôi khi trả về dữ liệu không chính xác, dẫn tới USB reset lại dữ liệu kết nối .
