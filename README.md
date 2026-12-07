# BOOYAH! MAX Online — Hướng dẫn tạo Link & Cài đặt

Bộ mã nguồn này gồm **Server Node.js + Socket.IO** để bạn và bạn bè vào chung một đường link, đăng nhập và bắn nhau thời gian thực.

---

## 1. Cách tạo Link chơi Online miễn phí (Render.com)

1. Tạo một tài khoản miễn phí tại **GitHub.com** và tạo một Repository mới (ví dụ: `booyah-online`).
2. Giải nén file `booyah-online.zip` và tải toàn bộ các file (`package.json`, `server.js`, thư mục `public/`, `README.md`) lên Repository vừa tạo.
3. Đăng nhập **Render.com** (bằng GitHub) -> chọn **New +** -> **Web Service**.
4. Chọn Repository `booyah-online`, điền cấu hình:
   - **Runtime:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** `Free`
5. Bấm **Create Web Service**. Đợi khoảng 1-2 phút, Render sẽ cấp cho bạn một đường link dạng `https://booyah-online-xxxx.onrender.com`.
6. Gửi đường link đó cho bạn bè mở trên điện thoại hoặc máy tính là vào cùng phòng bắn nhau được ngay!

---

## 2. Cách bật Đăng nhập Facebook & Email thật (Firebase Auth)

Mặc định game đã có sẵn khung nhập Tên / Email / Facebook nhanh để vào chơi ngay. Nếu muốn xác thực tài khoản thật:

1. Vào **https://console.firebase.google.com** -> **Add project** (tạo dự án mới).
2. Vào mục **Authentication** -> **Get started** -> tab **Sign-in method**:
   - Bật **Email/Password**.
   - Bật **Facebook**: nhập **App ID** và **App Secret** lấy từ **developers.facebook.com** (nhớ copy link OAuth Redirect URI từ Firebase dán ngược lại vào cài đặt Facebook Login).
3. Vào tab **Settings** (trong Authentication) -> **Authorized domains** -> **Add domain** -> dán tên miền Render của bạn (ví dụ: `booyah-online-xxxx.onrender.com`).
4. Vào **Project Settings** -> **Your apps** -> chọn biểu tượng Web (`</>`) để lấy `firebaseConfig`.
5. Mở file `public/firebase-config.js`, dán `apiKey`, `authDomain`, `projectId`, `appId` vào và cập nhật lại lên GitHub (Render sẽ tự động deploy lại).

---

## 3. Chạy thử trên máy tính cá nhân

Yêu cầu máy đã cài **Node.js** (https://nodejs.org):

```bash
npm install
npm start
```

Sau đó mở trình duyệt vào `http://localhost:3000`.
