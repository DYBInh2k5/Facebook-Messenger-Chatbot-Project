# Hướng Dẫn Setup Facebook App và Lấy API Credentials

## Mục Lục

1. [Tạo Facebook Developer Account](#1-tạo-facebook-developer-account)
2. [Tạo Facebook App](#2-tạo-facebook-app)
3. [Thêm sản phẩm Messenger](#3-thêm-sản-phẩm-messenger)
4. [Liên kết Fanpage và lấy Access Token](#4-liên-kết-fanpage-và-lấy-access-token)
5. [Các Credentials cần lưu trữ](#5-các-credentials-cần-lưu-trữ)
6. [Setup Webhook với ngrok](#6-setup-webhook-với-ngrok)
7. [Xử lý lỗi thường gặp](#7-xử-lý-lỗi-thường-gặp)

---

## 1. Tạo Facebook Developer Account

### Bước 1.1: Truy cập Facebook Developers

Mở trình duyệt và truy cập: **https://developers.facebook.com/**

### Bước 1.2: Đăng nhập

- Sử dụng tài khoản Facebook cá nhân của bạn
- Click nút **"Log In"** ở góc phải trên cùng
- Điền thông tin đăng nhập

### Bước 1.3: Xác minh danh tính (nếu cần)

- Facebook có thể yêu cầu xác minh bằng:
  - Số điện thoại
  - Thẻ căn cước công dân
  - Hoặc thẻ tín dụng (không bị trừ tiền)

### Bước 1.4: Hoàn tất đăng ký

- Click **"Get Started"** / **"Bắt đầu"**
- Đồng ý với các điều khoản của Facebook Developer
- Hoàn tất quá trình đăng ký

---

## 2. Tạo Facebook App

### Bước 2.1: Truy cập App Dashboard

Đi đến: **https://developers.facebook.com/apps/**

### Bước 2.2: Tạo App mới

1. Click **"Create App"** / **"Tạo Ứng Dụng"**
2. Một modal sẽ hiện ra với các loại app:
   - **Business** - Dành cho ứng dụng kinh doanh
   - **Consumer** - Dành cho ứng dụng người tiêu dùng
   - **None** - Loại khác

3. Chọn **"Business"** (phù hợp với chatbot fanpage)

### Bước 2.3: Điền thông tin App

| Trường | Mô tả | Ví dụ |
|--------|-------|-------|
| **Display Name** | Tên hiển thị của App | My Chatbot |
| **App Contact Email** | Email liên hệ | your-email@example.com |
| **App Purpose** | Mục đích sử dụng | Yourself or your own business |

### Bước 2.4: Xác minh

- Hoàn tất captcha nếu được yêu cầu
- Click **"Create App ID"**

---

## 3. Thêm sản phẩm Messenger

### Bước 3.1: Truy cập App Dashboard

Sau khi tạo App, bạn sẽ được chuyển đến App Dashboard.

### Bước 3.2: Thêm Messenger Product

1. Trong App Dashboard, tìm phần **"Add Products"**
2. Tìm sản phẩm **"Messenger"**
3. Click **"Set Up"**

### Bước 3.3: Configure Messenger

- **App Type**: Để mặc định
- **Apple Business Chat**: Có thể bỏ qua
- **Customer Chat Plugin**: Có thể bỏ qua nếu không cần

---

## 4. Liên kết Fanpage và lấy Access Token

### Bước 4.1: Truy cập Messenger Settings

Trong App Dashboard, chọn **Messenger** → **Settings**

### Bước 4.2: Liên kết Fanpage

1. Tìm phần **"Access Tokens"**
2. Click **"Add or Remove Pages"**
3. Một popup sẽ hiện ra:
   - Chọn các Fanpage bạn muốn kết nối
   - Click **"Next"**
4. Cấp quyền cho App truy cập Fanpage:
   - ✅ **manage_page** - Quản lý trang
   - ✅ **pages_messaging** - Nhắn tin trang
5. Click **"Done"**

### Bước 4.3: Generate Page Access Token

1. Trong danh sách Fanpage đã liên kết
2. Tìm Fanpage bạn muốn lấy token
3. Click **"Generate Token"**
4. **QUAN TRỌNG**: Một token dạng `EAAxxxxxxxxxxxx...` sẽ hiện ra

### Bước 4.4: Lưu trữ Token

> ⚠️ **CẢNH BÁO**: Page Access Token là thông tin nhạy cảm. Không chia sẻ công khai!

**Cách lưu trữ an toàn**:
- Lưu vào file `.env` (không commit lên git)
- Sử dụng Secret Manager service
- Không lưu trong source code

---

## 5. Các Credentials cần lưu trữ

### 5.1 Danh sách Credentials

| Credential | Nơi lấy | Mục đích |
|------------|---------|----------|
| **App ID** | App Dashboard → Basic | Nhận diện App |
| **App Secret** | App Dashboard → Basic → Show | Xác thực App |
| **Page Access Token** | Messenger Settings | Gửi/nhận tin nhắn |
| **Verify Token** | Tự tạo | Verify webhook callback |

### 5.2 Cách lấy App ID và App Secret

1. Trong App Dashboard, chọn **Settings** → **Basic**
2. Scroll xuống phần **App Credentials**
3. Copy **App ID** và **App Secret**

### 5.3 Tạo Verify Token

Verify Token là chuỗi string tự tạo, dùng để xác thực webhook callback.

**Yêu cầu**:
- Đủ dài và phức tạp
- Không có khoảng trắng
- Ví dụ: `my_super_secret_verify_token_12345`

### 5.4 File .env mẫu

```bash
# Facebook App Credentials
APP_ID=1234567890123456
APP_SECRET=abcdef1234567890abcdef1234567890
PAGE_ACCESS_TOKEN=EAAxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# Webhook Verification
VERIFY_TOKEN=your_custom_verify_token_here

# Server
PORT=3000
```

---

## 6. Setup Webhook với ngrok

### 6.1 Giới thiệu ngrok

ngrok tạo một public URL từ local server, cho phép Facebook gửi webhook events đến máy tính của bạn.

### 6.2 Cài đặt ngrok

#### Windows:

1. Truy cập: **https://ngrok.com/download**
2. Download phiên bản Windows
3. Extract file `.zip`
4. (Tùy chọn) Thêm ngrok vào PATH environment variable

#### Hoặc sử dụng npm:

```bash
npm install -g ngrok
```

### 6.3 Chạy ngrok

1. **Khởi động webhook server của bạn** (xem hướng dẫn WEBHOOK-SERVER.md):

```bash
npm start
# Server running on port 3000
```

2. **Mở terminal mới**, chạy ngrok:

```bash
ngrok http 3000
```

3. **Kết quả**:

```
Session Status                online
Account                       your-email@example.com
Forwarding                    https://abc123.ngrok.io -> http://localhost:3000
```

4. **Copy URL**: `https://abc123.ngrok.io`

### 6.4 Setup Webhook URL trong Facebook Developer

1. Truy cập **Messenger** → **Settings** → **Webhooks**
2. Click **"Edit Callback URL"**
3. Điền thông tin:

| Trường | Giá trị |
|--------|---------|
| **Callback URL** | `https://abc123.ngrok.io/webhook` |
| **Verify Token** | Token bạn đã tạo ở bước 5.3 |

4. Click **"Verify and Save"**

### 6.5 Subscribe to Page

Sau khi verify thành công:

1. Trong phần **Webhooks** → **"Subscribe to this page"**
2. Click **"Subscribe"**
3. Chọn Fanpage bạn muốn subscribe

---

## 7. Xử lý lỗi thường gặp

### Lỗi 1: Webhook Verification Failed

**Nguyên nhân**: Verify token không khớp

**Cách sửa**:
- Kiểm tra `VERIFY_TOKEN` trong code khớp với token đã nhập
- Restart server sau khi thay đổi .env

### Lỗi 2: Cannot find Page in token generation

**Nguyên nhân**: Chưa cấp quyền đầy đủ cho App

**Cách sửa**:
1. Đi đến Fanpage Settings
2. Tìm phần **"Facebook App"**
3. Thêm App với quyền **manage_page** và **pages_messaging**

### Lỗi 3: App not approved / in development mode

**Nguyên nhân**: App đang ở chế độ Development

**Cách sửa**:
- Với tài khoản Admin/Developer: Test trực tiếp được
- Với người dùng khác: Cần submit app review hoặc thêm role trong App Dashboard

### Lỗi 4: Token expired

**Nguyên nhân**: Page Access Token có thời hạn

**Cách sửa**:
- Long-lived token có thể kéo dài đến 60 ngày
- Tham khảo: https://developers.facebook.com/docs/facebook-login/guides/access-token/get-long-lived/

### Lỗi 5: ngrok connection refused

**Nguyên nhân**:
- Server chưa chạy
- Port không đúng

**Cách sửa**:
- Đảm bảo server đang chạy trên port 3000
- Kiểm tra ngrok đang forward đúng port

---

## Tài Liệu Tham Khảo

- Facebook Developer Documentation: https://developers.facebook.com/docs/messenger-platform/
- ngrok Documentation: https://ngrok.com/docs
- Facebook Access Token Guide: https://developers.facebook.com/docs/facebook-login/guides/access-tokens/

---

## Bước Tiếp Theo

Sau khi hoàn tất setup, tiếp tục với:

1. **[WEBHOOK-SERVER.md](./WEBHOOK-SERVER.md)** - Code webhook server
2. **[NLP-TOOLS-COMPARISON.md](./NLP-TOOLS-COMPARISON.md)** - So sánh NLP tools
