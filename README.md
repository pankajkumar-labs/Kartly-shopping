# 🛒 Kartly — Full-Stack Shopping Website

A complete e-commerce web app built as a college project.

**🔗 Live demo:** https://YOUR-VERCEL-LINK.vercel.app  
**Demo login:** click **"Try Demo Account"** on the login box (no sign-up needed).

> ⏳ The backend runs on a free server that sleeps when idle. The first load can take 30–60 seconds — the page loads by itself after that.

## ✨ Features
- Register / Login (JWT + bcrypt password hashing), Google sign-in (optional)
- Forgot password with a 6-digit code sent by email
- Product search & categories, cart, wishlist
- Checkout (login required), saved addresses, coupons, gift wrap, delivery slots
- Order tracking, cancel order, returns & refunds
- Customer support tickets
- Admin panel (products, orders, coupons, users, support)

## 🧰 Tech Stack
- **Frontend:** React, Vite, Tailwind CSS (hosted on Vercel)
- **Backend:** Node.js, Express (hosted on Render)
- **Database:** MongoDB Atlas
- **Email:** Brevo API / Nodemailer

## 🚀 Run locally
```bash
# backend
cd kartly-backend
cp .env.example .env     # fill JWT_SECRET and ADMIN_KEY
npm install
npm start                # http://localhost:4000

# frontend (new terminal)
cd kartly-frontend
npm install
npm run dev              # http://localhost:5173
```

## 🔐 Environment variables
See `kartly-backend/.env.example` and `kartly-frontend/.env.example`. Never commit real `.env` files.

## 👤 Author
**Pankaj** — add your LinkedIn / GitHub link here.
