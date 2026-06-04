**Mô tả vấn đề**:
Hệ thống thương mại điện tử sử dụng JWT (JSON Web Token) để xác thực người dùng khi truy cập các tài nguyên được bảo vệ như 
thông tin cá nhân, giỏ hàng và đơn hàng.
Theo yêu cầu nghiệp vụ, Access Token cần có thời hạn 15 phút nhằm:
* Đảm bảo tính bảo mật của hệ thống.
* Giảm thiểu rủi ro khi token bị đánh cắp.
* Đảm bảo trải nghiệm người dùng liền mạch trong quá trình sử dụng ứng dụng.
Tuy nhiên, người dùng liên tục phải đăng nhập lại chỉ sau một khoảng thời gian rất ngắn.

**Phân tích nguyên nhân**:
Trong lớp TokenService, thời gian sống của Access Token được cấu hình như sau:
private final long ACCESS_TOKEN_EXPIRATION_MS =
TimeUnit.SECONDS.toMillis(30);
Giá trị trên có nghĩa là: 30 giây = 30.000 mili giây
Khi phương thức generateAccessToken() được gọi: Date now = new Date();
Date expiryDate = new Date(now.getTime() + ACCESS_TOKEN_EXPIRATION_MS);
Hệ thống tạo thời điểm hết hạn bằng: Thời điểm hiện tại + 30 giây
Sau 30 giây kể từ khi token được tạo, trường exp (Expiration Time) bên trong JWT sẽ hết hiệu lực.
Khi người dùng tiếp tục gửi request, phương thức: validateToken(token)
sẽ thực hiện:
Jwts.parser()
.setSigningKey(SECRET_KEY)
.parseClaimsJws(token);
Nếu token đã hết hạn, thư viện JWT sẽ phát sinh ngoại lệ (ExpiredJwtException). Ngoại lệ này bị bắt bởi khối catch, khiến phương
thức trả về: return false;
Kết quả là hệ thống xem token không hợp lệ và yêu cầu người dùng đăng nhập lại.