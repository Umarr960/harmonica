# 🎸 Harmonica – MERN Stack Music Instruments Store

A full-stack MERN (MongoDB, Express, React, Node.js) e-commerce website for musical instruments with vibrant colorful theme.

---

## 📁 Project Structure

```
harmonica/
├── backend/                 # Node.js + Express API
│   ├── models/              # Mongoose models (User, Instrument, Order)
│   ├── routes/              # API routes (auth, instruments, cart, orders, admin)
│   ├── middleware/          # JWT auth middleware
│   ├── seed/                # Database seed data (10 instruments × 6 types)
│   └── server.js            # Entry point
│
└── frontend/                # React app
    └── src/
        ├── components/
        │   ├── layout/      # Navbar, Footer
        │   └── common/      # InstrumentCard, TypeCard
        ├── context/         # AuthContext, CartContext
        ├── pages/           # Home, Instruments, InstrumentDetail, Cart, Auth, Profile, Admin
        ├── App.js           # Routes
        └── api.js           # Axios instance
```

---

## 🚀 Setup & Run

### Prerequisites
- Node.js v18+
- MongoDB (local or MongoDB Atlas)

---

### 1. Clone & Install

```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install
```

---

### 2. Configure Environment

Edit `backend/.env`:
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/harmonica
JWT_SECRET=harmonica_super_secret_key_2024
NODE_ENV=development
```

> For MongoDB Atlas, replace MONGO_URI with your Atlas connection string.

---

### 3. Seed the Database

```bash
cd backend
npm run seed
```

This creates:
- **10 instruments** (Acoustic Guitar, Electric Guitar, Violin, Cello, Harp, Ukulele, Banjo, Sitar, Mandolin, Double Bass)
- **6 types per instrument** with images, prices, descriptions
- **Admin user**: admin@harmonica.com / admin123
- **Test user**: john@example.com / john123

---

### 4. Run the App

**Terminal 1 – Backend:**
```bash
cd backend
npm run dev
# Server runs on http://localhost:5000
```

**Terminal 2 – Frontend:**
```bash
cd frontend
npm start
# App runs on http://localhost:3000
```

---

## 🌐 Pages

| Page | URL | Description |
|------|-----|-------------|
| Home | `/` | Hero, featured instruments, all instruments, why us |
| All Instruments | `/instruments` | Search + filter, 10 instrument cards |
| Instrument Detail | `/instruments/:slug` | Hero image, info, all 6 types with images & add to cart |
| Cart | `/cart` | Cart items, qty controls, checkout form |
| Login | `/login` | JWT auth |
| Register | `/register` | Create account |
| My Orders | `/profile` | Order history |
| Admin Panel | `/admin` | Stats, manage instruments/orders/users (admin only) |

---

## 🎨 Features

- ✅ Vibrant colorful theme (dark background + per-instrument accent colors)
- ✅ Placeholder images via Unsplash for each instrument and type
- ✅ JWT Authentication (login / register / protected routes)
- ✅ Shopping Cart (localStorage, qty controls)
- ✅ Order placement with shipping address
- ✅ Admin panel (stats, orders status update, user management)
- ✅ Fully responsive (mobile + desktop)
- ✅ Search & filter on instruments page
- ✅ Toast notifications
- ✅ Smooth hover animations

---

## 🔑 API Endpoints

```
POST  /api/auth/register     – Register
POST  /api/auth/login        – Login
GET   /api/auth/me           – Profile (protected)

GET   /api/instruments       – All instruments
GET   /api/instruments/:slug – Single instrument with all types
POST  /api/instruments       – Create (admin)
PUT   /api/instruments/:id   – Update (admin)
DELETE/api/instruments/:id   – Delete (admin)

POST  /api/orders            – Place order (protected)
GET   /api/orders/myorders   – My orders (protected)
GET   /api/orders            – All orders (admin)
PUT   /api/orders/:id/status – Update status (admin)

GET   /api/admin/stats       – Dashboard stats (admin)
GET   /api/admin/users       – All users (admin)
DELETE/api/admin/users/:id   – Delete user (admin)
```

---

## 📦 Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React 18, React Router v6, Axios, React Hot Toast, React Icons |
| Backend | Node.js, Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT + bcryptjs |
| Images | Unsplash placeholder URLs |
| Styling | Pure CSS-in-JS (inline styles) |
