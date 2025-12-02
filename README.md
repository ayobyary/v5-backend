# Backend API

Node.js backend API with Express and JWT authentication.

**Standalone Backend Repository** - Can be deployed independently.

---

# API بک‌اند

API بک‌اند Node.js با Express و احراز هویت JWT.

**Repository مستقل بک‌اند** - می‌تواند به صورت مستقل deploy شود.

---

## 🚀 Quick Start | شروع سریع

### Installation | نصب

```bash
npm install
```

### Development | توسعه

```bash
npm run dev
```

Server runs on: `http://localhost:3000`

### Production | تولید

```bash
npm start
```

---

## 📦 Prerequisites | پیش‌نیازها

- Node.js (v14 or higher | نسخه 14 یا بالاتر)
- npm (v6 or higher | نسخه 6 یا بالاتر)

---

## ⚙️ Configuration | پیکربندی

### Environment Variables | متغیرهای محیطی

Create a `.env` file in the root directory:

```env
PORT=3000
JWT_SECRET=your-secret-key-here
NODE_ENV=production
FRONTEND_URL=https://your-frontend.vercel.app
```

Or set them in your deployment platform (Railway, Render, etc.)

---

## 🌐 API Endpoints | نقاط اتصال API

### Base URL
```
http://localhost:3000/api
```

### Authentication | احراز هویت

#### Register | ثبت‌نام
- **POST** `/api/auth/register`

```json
{
  "email": "user@example.com",
  "password": "password123",
  "role": "user",
  "phone": "1234567890"
}
```

#### Login | ورود
- **POST** `/api/auth/login`

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

### User Dashboard | داشبورد کاربر
- **GET** `/api/user/dashboard`
- **Headers:** `Authorization: Bearer <token>`

### Admin Dashboard | داشبورد مدیر
- **GET** `/api/admin/dashboard`
- **Headers:** `Authorization: Bearer <token>`

---

## 👤 Default Users | کاربران پیش‌فرض

### Admin | مدیر:
- **Email:** `admin@example.com`
- **Password:** `admin123`

### Users | کاربران:
- **User 1:**
  - Email: `user1@example.com`
  - Password: `user123`

- **User 2:**
  - Email: `user2@example.com`
  - Password: `user223`

---

## 🚢 Deployment | استقرار

### Railway (Recommended | پیشنهاد می‌شود)

1. Create account at [railway.app](https://railway.app)
2. New Project → Deploy from GitHub
3. Select this repository
4. Set Environment Variables:
   - `JWT_SECRET`
   - `FRONTEND_URL`
   - `NODE_ENV=production`
5. Railway will auto-deploy

### Render

1. Create account at [render.com](https://render.com)
2. New → Web Service
3. Connect GitHub repository
4. Build Command: `npm install`
5. Start Command: `npm start`
6. Set Environment Variables

### Other Platforms

This backend can be deployed on:
- Railway
- Render
- Heroku
- DigitalOcean App Platform
- AWS
- Google Cloud
- Any Node.js hosting service

---

## 📁 Project Structure | ساختار پروژه

```
backend/
├── app.js                 # Main server file
├── package.json           # Dependencies
├── .gitignore            # Git ignore file
├── README.md             # This file
├── models/
│   └── user.js           # User model
├── routes/
│   ├── auth.js           # Authentication routes
│   ├── user.js           # User routes
│   └── admin.js          # Admin routes
└── middleware/
    └── auth.js           # Authentication middleware
```

---

## 🔧 Technologies | تکنولوژی‌ها

- **Node.js** - Runtime environment
- **Express.js** 4.18.2 - Web framework
- **JSON Web Token (JWT)** 9.0.2 - Authentication
- **bcrypt** 5.1.1 - Password hashing
- **CORS** 2.8.5 - Cross-Origin Resource Sharing

---

## 🔒 Security Features | ویژگی‌های امنیتی

- ✅ Password hashing with bcrypt
- ✅ JWT token authentication
- ✅ CORS enabled and configurable
- ✅ Environment variable support
- ✅ Input validation

---

## 🌐 CORS Configuration | پیکربندی CORS

CORS is configured to allow requests from:
- Frontend URL (from `FRONTEND_URL` env variable)
- Localhost (for development)
- Vercel deployments (`*.vercel.app`)

To customize, edit `app.js`:

```javascript
const allowedOrigins = [
  process.env.FRONTEND_URL || '*',
  'http://localhost:4200'
];
```

---

## 📝 Environment Variables | متغیرهای محیطی

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | `3000` |
| `JWT_SECRET` | Secret key for JWT | `SECRET_KEY` |
| `NODE_ENV` | Environment mode | `development` |
| `FRONTEND_URL` | Frontend URL for CORS | `*` |

---

## 🧪 Testing | تست

### Health Check

```bash
curl http://localhost:3000/api
```

### Login Test

```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@example.com","password":"admin123"}'
```

---

## 📚 Documentation | مستندات

For detailed deployment instructions, see:
- [BACKEND_DEPLOYMENT.md](../BACKEND_DEPLOYMENT.md)
- [SEPARATE_BACKEND.md](../SEPARATE_BACKEND.md)

---

## 🤝 Contributing | مشارکت

This is a standalone backend repository. For issues or questions:
1. Check the documentation
2. Review environment variables
3. Check deployment logs

---

## 📄 License | مجوز

This project is open source | این پروژه متن‌باز است.

---

## 🔗 Related | مرتبط

- Frontend: [Angular Frontend Repository]
- Deployment Guide: [BACKEND_DEPLOYMENT.md](../BACKEND_DEPLOYMENT.md)

---
