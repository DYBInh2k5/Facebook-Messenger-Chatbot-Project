# Facebook Messenger Chatbot Project

Dự án này cung cấp hướng dẫn đầy đủ và mã nguồn mẫu để xây dựng một Chatbot chuyên nghiệp cho Fanpage Facebook, tích hợp các công cụ NLP (Xử lý ngôn ngữ tự nhiên).

## 🚀 Bắt đầu

Để xây dựng chatbot của bạn, hãy làm theo các bước hướng dẫn chi tiết dưới đây:

1.  **[Thiết lập Facebook App](./SETUP-FACEBOOK-APP.md)**: Hướng dẫn từng bước cách tạo App trên Facebook Developer, liên kết Fanpage và lấy các API credentials cần thiết.
2.  **[Xây dựng Webhook Server](./WEBHOOK-SERVER.md)**: Mã nguồn mẫu Node.js cho webhook server, xử lý tin nhắn, postback và các tính năng nâng cao như Quick Replies, Carousel.
3.  **[So sánh và Tích hợp NLP](./NLP-TOOLS-COMPARISON.md)**: Phân tích các công cụ NLP miễn phí (Wit.ai, Dialogflow, Rasa,...) và hướng dẫn tích hợp chúng để bot hiểu ý định của người dùng.

## 🛠️ Công nghệ sử dụng

- **Backend**: Node.js, Express.js
- **API**: Facebook Graph API
- **NLP**: Wit.ai / Dialogflow
- **Tools**: ngrok (cho môi trường phát triển local)

## 📁 Cấu trúc thư mục gợi ý

```text
my-chatbot/
├── .env                # Lưu trữ API keys (không commit lên git)
├── .gitignore          # Các file cần bỏ qua khi commit
├── index.js            # File chạy chính của server
├── package.json        # Quản lý thư viện
└── README.md           # Hướng dẫn tổng quan
```

## 📝 Lưu ý quan trọng

- Luôn bảo mật `PAGE_ACCESS_TOKEN` và `APP_SECRET`.
- Sử dụng HTTPS cho Webhook URL (ngrok là lựa chọn tốt khi dev).
- Tham khảo [Checklist trước khi Production](./NLP-TOOLS-COMPARISON.md#13-checklist-trước-khi-production) để đảm bảo bot hoạt động ổn định.

---
Chúc bạn xây dựng được một chatbot tuyệt vời! 🤖
