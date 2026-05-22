# Hướng Dẫn Code Webhook Server cho Chatbot Facebook

## Mục Lục

1. [Giới thiệu](#1-giới-thiệu)
2. [Cấu trúc Project](#2-cấu-trúc-project)
3. [Tạo Project và cài đặt Dependencies](#3-tạo-project-và-cài-đặt-dependencies)
4. [Code chi tiết](#4-code-chi-tiết)
5. [Chạy và Test Server](#5-chạy-và-test-server)
6. [Các tính năng nâng cao](#6-các-tính-năng-nâng-cao)
7. [Xử lý lỗi thường gặp](#7-xử-lý-lỗi-thường-gặp)

---

## 1. Giới thiệu

### 1.1 Webhook là gì?

Webhook là cơ chế để Facebook gửi tin nhắn đến server của bạn khi có sự kiện (tin nhắn mới, postback, etc.).

### 1.2 Luồng hoạt động

```
User gửi tin nhắn đến Fanpage
        ↓
Facebook nhận tin nhắn
        ↓
Facebook gửi HTTP POST đến Webhook URL của bạn
        ↓
Server xử lý và gửi reply
        ↓
User nhận được reply trên Messenger
```

### 1.3 Yêu cầu

- Node.js >= 14.x
- npm hoặc yarn
- Public URL (sử dụng ngrok để test local)
- Facebook Page Access Token

---

## 2. Cấu trúc Project

```
my-chatbot/
├── .env                    # Environment variables (credentials)
├── .gitignore              # Git ignore file
├── package.json            # Project dependencies
├── index.js                # Main server file
├── handlers/
│   ├── messageHandler.js   # Xử lý tin nhắn
│   └── postbackHandler.js  # Xử lý postback
├── utils/
│   └── facebookApi.js      # Các hàm gọi Facebook API
└── README.md
```

---

## 3. Tạo Project và cài đặt Dependencies

### Bước 3.1: Khởi tạo Project

```bash
# Tạo thư mục project
mkdir my-chatbot
cd my-chatbot

# Khởi tạo npm project
npm init -y
```

### Bước 3.2: Cài đặt Dependencies

```bash
# Dependencies chính
npm install express dotenv axios

# Dev dependencies (tùy chọn)
npm install --save-dev nodemon
```

### Bước 3.3: File package.json hoàn chỉnh

```json
{
  "name": "my-chatbot",
  "version": "1.0.0",
  "description": "Facebook Messenger Chatbot",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js"
  },
  "keywords": ["chatbot", "facebook", "messenger"],
  "author": "Your Name",
  "license": "MIT",
  "dependencies": {
    "axios": "^1.6.0",
    "dotenv": "^16.3.1",
    "express": "^4.18.2"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

### Bước 3.4: File .env

```bash
# Facebook App Credentials
PAGE_ACCESS_TOKEN=EAAxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
VERIFY_TOKEN=your_custom_verify_token_here

# Server Configuration
PORT=3000
```

### Bước 3.5: File .gitignore

```bash
# Dependencies
node_modules/

# Environment files
.env
.env.local
.env.*.local

# Logs
logs
*.log
npm-debug.log*

# OS files
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
```

---

## 4. Code chi tiết

### 4.1 File: `index.js` (Main Server)

```javascript
require('dotenv').config();
const express = require('express');
const axios = require('axios');

const app = express();
app.use(express.json());

const PAGE_ACCESS_TOKEN = process.env.PAGE_ACCESS_TOKEN;
const VERIFY_TOKEN = process.env.VERIFY_TOKEN;

app.get('/webhook', (req, res) => {
    const mode = req.query['hub.mode'];
    const token = req.query['hub.verify_token'];
    const challenge = req.query['hub.challenge'];

    if (mode === 'subscribe' && token === VERIFY_TOKEN) {
        console.log('Webhook verified successfully!');
        res.status(200).send(challenge);
    } else {
        console.log('Webhook verification failed');
        res.sendStatus(403);
    }
});

app.post('/webhook', async (req, res) => {
    const body = req.body;

    if (body.object === 'page') {
        body.entry.forEach(async (entry) => {
            const webhookEvent = entry.messaging[0];
            const senderId = webhookEvent.sender.id;

            console.log('Received event from sender:', senderId);

            if (webhookEvent.message) {
                await handleMessage(senderId, webhookEvent.message);
            } else if (webhookEvent.postback) {
                await handlePostback(senderId, webhookEvent.postback);
            }
        });

        res.status(200).send('EVENT_RECEIVED');
    } else {
        res.sendStatus(404);
    }
});

async function handleMessage(senderId, receivedMessage) {
    let response;

    if (receivedMessage.text) {
        const messageText = receivedMessage.text.toLowerCase();

        if (messageText.includes('xin chào') ||
            messageText.includes('hello') ||
            messageText.includes('hi') ||
            messageText.includes('chào')) {
            response = {
                text: "Xin chào! 👋 Mình là chatbot của fanpage. Mình có thể giúp gì cho bạn?"
            };
        } else if (messageText.includes('giờ làm việc')) {
            response = {
                text: "🕐 Giờ làm việc: Thứ 2 - Thứ 6, 8:00 - 17:30"
            };
        } else if (messageText.includes('liên hệ') ||
                   messageText.includes('số điện thoại') ||
                   messageText.includes('phone')) {
            response = {
                text: "📞 Bạn có thể liên hệ: 0123-456-789"
            };
        } else if (messageText.includes('địa chỉ') ||
                   messageText.includes('ở đâu')) {
            response = {
                text: "📍 Địa chỉ: 123 Đường ABC, Quận 1, TP.HCM"
            };
        } else if (messageText.includes('giá') ||
                   messageText.includes('bao nhiêu')) {
            response = {
                text: "💰 Về giá cả, bạn vui lòng truy cập website của chúng tôi hoặc inbox trực tiếp để được báo giá chính xác nhất!"
            };
        } else {
            response = {
                text: "Cảm ơn bạn đã nhắn tin! 👋 Mình chưa hiểu ý bạn lắm. Bạn có thể hỏi về:\n• Giờ làm việc\n• Liên hệ\n• Địa chỉ\n• Giá cả"
            };
        }
    } else if (receivedMessage.attachments) {
        response = {
            text: "Cảm ơn bạn đã gửi file! 📎 Hiện tại mình chưa hỗ trợ xử lý file. Bạn có thể mô tả bằng text nhé!"
        };
    } else if (receivedMessage.quick_reply) {
        const payload = receivedMessage.quick_reply.payload;
        response = await handleQuickReply(senderId, payload);
    }

    if (response) {
        await sendMessage(senderId, response);
    }
}

async function handlePostback(senderId, receivedPostback) {
    const payload = receivedPostback.payload;
    let response;

    switch (payload) {
        case 'GET_STARTED':
            response = {
                text: "Chào mừng bạn đã đến với fanpage! 🎉\n\nMình có thể giúp bạn:\n• Xem thông tin sản phẩm\n• Liên hệ với chúng tôi\n• Đặt lịch hẹn\n\nBạn cần hỗ trợ gì?"
            };
            break;

        case 'MENU_INFO':
            response = {
                text: "📋 **Menu thông tin:**\n\n" +
                      "1️⃣ Giờ làm việc\n" +
                      "2️⃣ Liên hệ\n" +
                      "3️⃣ Địa chỉ\n" +
                      "4️⃣ Sản phẩm"
            };
            break;

        case 'MENU_PRODUCTS':
            response = {
                text: "🛍️ **Danh sách sản phẩm:**\n\n" +
                      "• Sản phẩm A - 100,000đ\n" +
                      "• Sản phẩm B - 200,000đ\n" +
                      "• Sản phẩm C - 300,000đ\n\n" +
                      "Bạn muốn đặt sản phẩm nào?"
            };
            break;

        case 'MENU_CONTACT':
            response = {
                text: "📞 **Thông tin liên hệ:**\n\n" +
                      "• Phone: 0123-456-789\n" +
                      "• Email: contact@example.com\n" +
                      "• Website: www.example.com"
            };
            break;

        case 'GET_STARTED_PAYLOAD':
            response = {
                text: "👋 Xin chào! Rất vui được hỗ trợ bạn!"
            };
            break;

        default:
            response = {
                text: "Cảm ơn bạn đã tương tác!"
            };
    }

    await sendMessage(senderId, response);
}

async function handleQuickReply(senderId, payload) {
    let response;

    switch (payload) {
        case 'QUICK_INFO':
            response = { text: "📋 Bạn muốn xem thông tin gì?" };
            break;
        case 'QUICK_PRODUCT':
            response = { text: "🛍️ Xem sản phẩm của chúng tôi tại: www.example.com/products" };
            break;
        case 'QUICK_SUPPORT':
            response = { text: "🤝 Đội ngũ hỗ trợ sẽ liên hệ bạn trong giây lát!" };
            break;
        default:
            response = { text: "Cảm ơn bạn!" };
    }

    return response;
}

async function sendMessage(senderId, response) {
    try {
        await axios.post(`https://graph.facebook.com/v18.0/me/messages`, {
            recipient: { id: senderId },
            message: response
        }, {
            params: { access_token: PAGE_ACCESS_TOKEN },
            headers: { 'Content-Type': 'application/json' }
        });
        console.log('Message sent successfully to:', senderId);
    } catch (error) {
        console.error('Error sending message:', error.response?.data || error.message);
    }
}

app.get('/', (req, res) => {
    res.send('🤖 Chatbot Server is running!');
});

app.get('/health', (req, res) => {
    res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
    console.log(`Webhook URL: http://localhost:${PORT}/webhook`);
    console.log(`Health check: http://localhost:${PORT}/health`);
});
```

---

### 4.2 File: `utils/facebookApi.js` (Facebook API Helper)

```javascript
const axios = require('axios');

const PAGE_ACCESS_TOKEN = process.env.PAGE_ACCESS_TOKEN;
const API_VERSION = 'v18.0';

const facebookApi = {
    async sendMessage(senderId, message) {
        try {
            const response = await axios.post(
                `https://graph.facebook.com/${API_VERSION}/me/messages`,
                {
                    recipient: { id: senderId },
                    message: message
                },
                {
                    params: { access_token: PAGE_ACCESS_TOKEN },
                    headers: { 'Content-Type': 'application/json' }
                }
            );
            return response.data;
        } catch (error) {
            console.error('Facebook API Error:', error.response?.data || error.message);
            throw error;
        }
    },

    async sendTextMessage(senderId, text) {
        return this.sendMessage(senderId, { text });
    },

    async sendQuickReply(senderId, text, quickReplies) {
        return this.sendMessage(senderId, {
            text: text,
            quick_replies: quickReplies.map(reply => ({
                content_type: 'text',
                title: reply.title,
                payload: reply.payload
            }))
        });
    },

    async sendImage(senderId, imageUrl) {
        return this.sendMessage(senderId, {
            attachment: {
                type: 'image',
                payload: { url: imageUrl }
            }
        });
    },

    async sendTemplate(senderId, template) {
        return this.sendMessage(senderId, {
            attachment: {
                type: 'template',
                payload: template
            }
        });
    },

    async sendGenericTemplate(senderId, elements) {
        return this.sendTemplate(senderId, {
            template_type: 'generic',
            elements: elements
        });
    },

    async sendButtonTemplate(senderId, text, buttons) {
        return this.sendTemplate(senderId, {
            template_type: 'button',
            text: text,
            buttons: buttons
        });
    },

    async getUserProfile(senderId) {
        try {
            const response = await axios.get(
                `https://graph.facebook.com/${API_VERSION}/${senderId}`,
                {
                    params: {
                        fields: 'first_name,last_name,profile_pic,locale,timezone,gender',
                        access_token: PAGE_ACCESS_TOKEN
                    }
                }
            );
            return response.data;
        } catch (error) {
            console.error('Error getting user profile:', error.message);
            return null;
        }
    },

    async setMessengerProfile(settings) {
        try {
            const response = await axios.post(
                `https://graph.facebook.com/${API_VERSION}/me/messenger_profile`,
                settings,
                {
                    params: { access_token: PAGE_ACCESS_TOKEN }
                }
            );
            console.log('Messenger Profile set successfully');
            return response.data;
        } catch (error) {
            console.error('Error setting Messenger Profile:', error.response?.data || error.message);
            throw error;
        }
    },

    async setupGetStartedButton(payload = 'GET_STARTED') {
        return this.setMessengerProfile({
            get_started: { payload },
            greeting: [
                {
                    locale: 'default',
                    text: 'Xin chào {{user_first_name}}! Rất vui được hỗ trợ bạn!'
                }
            ]
        });
    },

    async setupPersistentMenu(actions) {
        return this.setMessengerProfile({
            persistent_menu: [
                {
                    locale: 'default',
                    composer_input_disabled: false,
                    call_to_actions: actions
                }
            ]
        });
    },

    async uploadAttachment(fileUrl, type = 'image') {
        try {
            const response = await axios.post(
                `https://graph.facebook.com/${API_VERSION}/me/message_attachments`,
                {
                    message: {
                        attachment: {
                            type: type,
                            payload: { url: fileUrl, is_reusable: true }
                        }
                    }
                },
                {
                    params: { access_token: PAGE_ACCESS_TOKEN },
                    headers: { 'Content-Type': 'application/json' }
                }
            );
            return response.data;
        } catch (error) {
            console.error('Error uploading attachment:', error.message);
            throw error;
        }
    }
};

module.exports = facebookApi;
```

---

### 4.3 File: `utils/keywordResponses.js` (Keyword-based Responses)

```javascript
const responses = {
    greetings: {
        keywords: ['xin chào', 'hello', 'hi', 'chào', 'hey', 'alo'],
        response: {
            text: "Xin chào! 👋 Mình là chatbot của fanpage. Mình có thể giúp gì cho bạn?"
        }
    },

    workingHours: {
        keywords: ['giờ làm việc', 'giờ mở cửa', 'mấy giờ', 'khi nào'],
        response: {
            text: "🕐 Giờ làm việc:\n• Thứ 2 - Thứ 6: 8:00 - 17:30\n• Thứ 7: 8:00 - 12:00\n• Chủ nhật: Nghỉ"
        }
    },

    contact: {
        keywords: ['liên hệ', 'số điện thoại', 'phone', 'tel', 'hotline', 'email'],
        response: {
            text: "📞 Thông tin liên hệ:\n• Phone: 0123-456-789\n• Email: contact@example.com\n• Website: www.example.com"
        }
    },

    address: {
        keywords: ['địa chỉ', 'ở đâu', 'chỗ', 'location'],
        response: {
            text: "📍 Địa chỉ: 123 Đường ABC, Quận 1, TP.HCM\n\nBạn có thể đến trong giờ làm việc!"
        }
    },

    price: {
        keywords: ['giá', 'bao nhiêu', 'chi phí', 'price', 'cost'],
        response: {
            text: "💰 Về giá cả, bạn vui lòng truy cập website hoặc inbox trực tiếp để được báo giá chính xác nhất!"
        }
    },

    product: {
        keywords: ['sản phẩm', 'product', 'mua', 'bán', 'hàng'],
        response: {
            text: "🛍️ Danh sách sản phẩm:\n• Sản phẩm A - 100,000đ\n• Sản phẩm B - 200,000đ\n• Sản phẩm C - 300,000đ\n\nBạn muốn đặt sản phẩm nào?"
        }
    },

    order: {
        keywords: ['đặt hàng', 'order', 'mua hàng', 'đặt mua'],
        response: {
            text: "🛒 Để đặt hàng, bạn vui lòng:\n1️⃣ Chọn sản phẩm\n2️⃣ Cung cấp số lượng\n3️⃣ Địa chỉ giao hàng\n\nChúng tôi sẽ liên hệ xác nhận trong 24h!"
        }
    },

    support: {
        keywords: ['hỗ trợ', 'help', 'trợ giúp', 'giúp', 'tư vấn'],
        response: {
            text: "🤝 Đội ngũ hỗ trợ của chúng tôi sẵn sàng giúp bạn!\n\n• Tư vấn sản phẩm\n• Hỗ trợ đặt hàng\n• Giải đáp thắc mắc\n\nBạn cần hỗ trợ gì?"
        }
    },

    thanks: {
        keywords: ['cảm ơn', 'thank', 'thanks', 'tks'],
        response: {
            text: "Cảm ơn bạn! 😊 Rất vui được hỗ trợ bạn. Nếu cần thêm thông tin, đừng ngần ngại hỏi nhé!"
        }
    },

    goodbye: {
        keywords: ['tạm biệt', 'bye', '再见', 'goodbye'],
        response: {
            text: "Tạm biệt bạn! 👋 Chúc bạn một ngày tốt lành. Hẹn gặp lại!"
        }
    }
};

function findResponse(messageText) {
    const lowerText = messageText.toLowerCase();

    for (const [key, data] of Object.entries(responses)) {
        for (const keyword of data.keywords) {
            if (lowerText.includes(keyword)) {
                return data.response;
            }
        }
    }

    return null;
}

function getDefaultResponse() {
    return {
        text: "Cảm ơn bạn đã nhắn tin! 👋\n\nMình chưa hiểu ý bạn lắm. Bạn có thể hỏi về:\n" +
              "• Giờ làm việc\n" +
              "• Liên hệ\n" +
              "• Địa chỉ\n" +
              "• Sản phẩm & Giá cả\n" +
              "• Hỗ trợ đặt hàng"
    };
}

module.exports = {
    responses,
    findResponse,
    getDefaultResponse
};
```

---

### 4.4 File: `setup-messenger.js` (Setup Messenger Features)

```javascript
require('dotenv').config();
const facebookApi = require('./utils/facebookApi');

async function setupMessengerFeatures() {
    console.log('Setting up Messenger features...');

    try {
        await facebookApi.setupGetStartedButton('GET_STARTED');
        console.log('✅ Get Started button set up');

        await facebookApi.setupPersistentMenu([
            {
                title: '📋 Thông tin',
                type: 'nested',
                call_to_actions: [
                    {
                        title: 'Giờ làm việc',
                        type: 'postback',
                        payload: 'MENU_HOURS'
                    },
                    {
                        title: 'Liên hệ',
                        type: 'postback',
                        payload: 'MENU_CONTACT'
                    },
                    {
                        title: 'Địa chỉ',
                        type: 'postback',
                        payload: 'MENU_ADDRESS'
                    }
                ]
            },
            {
                title: '🛍️ Sản phẩm',
                type: 'postback',
                payload: 'MENU_PRODUCTS'
            },
            {
                title: '🛒 Đặt hàng',
                type: 'postback',
                payload: 'MENU_ORDER'
            },
            {
                title: '🤝 Hỗ trợ',
                type: 'postback',
                payload: 'MENU_SUPPORT'
            }
        ]);
        console.log('✅ Persistent menu set up');

        console.log('🎉 All Messenger features set up successfully!');
    } catch (error) {
        console.error('Error setting up Messenger features:', error);
    }
}

setupMessengerFeatures();
```

---

## 5. Chạy và Test Server

### Bước 5.1: Cài đặt và chạy

```bash
# Cài đặt dependencies
npm install

# Chạy server (development mode với auto-restart)
npm run dev

# Hoặc chạy server (production mode)
npm start
```

### Bước 5.2: Kiểm tra server

Mở trình duyệt và truy cập:

```
http://localhost:3000/
# Response: 🤖 Chatbot Server is running!

http://localhost:3000/health
# Response: {"status":"ok","timestamp":"2024-01-01T00:00:00.000Z"}
```

### Bước 5.3: Setup ngrok

```bash
# Mở terminal mới
ngrok http 3000
```

Copy URL từ ngrok: `https://abc123.ngrok.io`

### Bước 5.4: Setup Webhook URL

1. Truy cập Facebook Developer Console
2. Đi đến Messenger → Settings → Webhooks
3. Nhập:
   - Callback URL: `https://abc123.ngrok.io/webhook`
   - Verify Token: (token bạn đã tạo trong .env)
4. Click "Verify and Save"
5. Subscribe to your page

### Bước 5.5: Test Chatbot

1. Mở Facebook Messenger
2. Tìm và nhắn tin đến Fanpage của bạn
3. Gửi tin nhắn "Xin chào" hoặc "Hello"
4. Bot sẽ reply tự động!

---

## 6. Các tính năng nâng cao

### 6.1 Gửi Quick Reply

```javascript
async function handleMessage(senderId, receivedMessage) {
    if (receivedMessage.text && receivedMessage.text.toLowerCase() === 'menu') {
        const response = {
            text: "Bạn muốn làm gì?",
            quick_replies: [
                { title: "📋 Thông tin", payload: "QUICK_INFO" },
                { title: "🛍️ Sản phẩm", payload: "QUICK_PRODUCT" },
                { title: "🤝 Hỗ trợ", payload: "QUICK_SUPPORT" }
            ]
        };
        await sendMessage(senderId, response);
    }
}
```

### 6.2 Gửi Generic Template (Carousel)

```javascript
async function sendProductCarousel(senderId) {
    const elements = [
        {
            title: "Sản phẩm A",
            subtitle: "Mô tả sản phẩm A",
            image_url: "https://example.com/product-a.jpg",
            buttons: [
                {
                    title: "Xem chi tiết",
                    type: "web_url",
                    url: "https://example.com/product-a"
                },
                {
                    title: "Mua ngay",
                    type: "postback",
                    payload: "BUY_PRODUCT_A"
                }
            ]
        },
        {
            title: "Sản phẩm B",
            subtitle: "Mô tả sản phẩm B",
            image_url: "https://example.com/product-b.jpg",
            buttons: [
                {
                    title: "Xem chi tiết",
                    type: "web_url",
                    url: "https://example.com/product-b"
                },
                {
                    title: "Mua ngay",
                    type: "postback",
                    payload: "BUY_PRODUCT_B"
                }
            ]
        }
    ];

    await facebookApi.sendGenericTemplate(senderId, elements);
}
```

### 6.3 Gửi Button Template

```javascript
async function sendContactButtons(senderId) {
    const buttons = [
        {
            title: "📞 Gọi điện",
            type: "phone_number",
            payload: "+84123456789"
        },
        {
            title: "💬 Nhắn tin",
            type: "web_url",
            url: "https://m.me/yourpage"
        },
        {
            title: "🌐 Website",
            type: "web_url",
            url: "https://example.com"
        }
    ];

    await facebookApi.sendButtonTemplate(
        senderId,
        "Liên hệ với chúng tôi qua:",
        buttons
    );
}
```

### 6.4 Lưu trữ Conversation History (với MongoDB)

```bash
npm install mongoose
```

```javascript
const mongoose = require('mongoose');

const conversationSchema = new mongoose.Schema({
    senderId: String,
    message: String,
    response: String,
    timestamp: { type: Date, default: Date.now }
});

const Conversation = mongoose.model('Conversation', conversationSchema);

async function handleMessage(senderId, receivedMessage) {
    // ... xử lý message ...

    // Lưu vào database
    const conversation = new Conversation({
        senderId: senderId,
        message: receivedMessage.text,
        response: response.text
    });
    await conversation.save();
}
```

---

## 7. Xử lý lỗi thường gặp

### Lỗi 1: `Cannot find module 'express'`

**Nguyên nhân**: Chưa cài đặt dependencies

**Cách sửa**:
```bash
npm install
```

### Lỗi 2: `ECONNREFUSED`

**Nguyên nhân**: Server chưa chạy hoặc port bị chiếm

**Cách sửa**:
```bash
# Kiểm tra port 3000 có đang được sử dụng
netstat -ano | findstr :3000

# Hoặc đổi sang port khác trong .env
PORT=3001
```

### Lỗi 3: Webhook returns 403

**Nguyên nhân**: Verify token không khớp

**Cách sửa**:
- Kiểm tra `VERIFY_TOKEN` trong .env
- Đảm bảo token trong code và Facebook Developer Console giống nhau
- Restart server sau khi thay đổi

### Lỗi 4: Message not sent

**Nguyên nhân**: Page Access Token hết hạn hoặc sai

**Cách sửa**:
- Lấy lại Page Access Token từ Facebook Developer Console
- Cập nhật `PAGE_ACCESS_TOKEN` trong .env

### Lỗi 5: ngrok gives 502 Bad Gateway

**Nguyên nhân**: Server không chạy hoặc ngrok không forward đúng

**Cách sửa**:
- Đảm bảo server đang chạy trên port 3000
- Kiểm tra ngrok đang forward đúng port
- Restart ngrok nếu cần

---

## Tài Liệu Tham Khảo

- Messenger Platform Documentation: https://developers.facebook.com/docs/messenger-platform/
- Send API Reference: https://developers.facebook.com/docs/messenger-platform/reference/send-api/
- Webhook Reference: https://developers.facebook.com/docs/messenger-platform/webhook/

---

## Bước Tiếp Theo

Sau khi hoàn thành webhook server cơ bản:

1. **[SETUP-FACEBOOK-APP.md](./SETUP-FACEBOOK-APP.md)** - Setup Facebook App
2. **[NLP-TOOLS-COMPARISON.md](./NLP-TOOLS-COMPARISON.md)** - So sánh NLP tools để nâng cấp chatbot
