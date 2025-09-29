## 🧪 Test với Postman (Passport Local)

### 1. Đăng ký
```http
POST http://localhost:3000/auth/register
Content-Type: application/json

{
  "username": "admin",
  "password": "12345"
}
```
Kết quả: User được tạo trong MongoDB (collection users).  
![Register](public/results/register.png)

---

### 2. Đăng nhập
```http
POST http://localhost:3000/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "12345"
}
```
Kết quả: `"Login successful"` (hoặc redirect tuỳ implement) và cookie session `connect.sid` được tạo.  
![Login](public/results/login.png)
![cookie session](public/results/connect_sid.png)
![checkdatabase](public/results/checkdatabase.png)

---

### 3. Truy cập Profile (route bảo vệ bằng Passport)
```http
GET http://localhost:3000/auth/profile
```
- Nếu đã đăng nhập (session + Passport deserializeUser hợp lệ) → Trả về thông tin user.  
- Nếu chưa đăng nhập/hết hạn → `401 Unauthorized` (hoặc redirect tuỳ implement).  
![Profile](public/results/profile.png)
![Profile failed](public/results/profile-fail.png)

---

### 4. Đăng xuất
```http
GET http://localhost:3000/auth/logout
```
Kết quả: `"Logout successful"` (hoặc redirect), session bị hủy, cookie `connect.sid` hết hiệu lực.  
![Logout](public/results/logout.png)

---

### 5. Trường hợp đăng nhập sai
```http
POST http://localhost:3000/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "sai_mat_khau"
}
```
Kết quả: `{ "error": "Invalid username or password" }` (tuỳ theo cách bạn xử lý `passport.authenticate`).  
![Login Failed](public/results/login-fail.png)
