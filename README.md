# Face Authenticated Billing System

## Overview

This project aims to provide a comprehensive billing system with advanced authentication features. Authentication is done using facial recognition technology, allowing users to log in to the dashboard as either an admin or an operator. Once logged in, users can perform their respective tasks, such as managing invoices, processing payments, and accessing other billing-related features.


## Technologies Used
# Automate Billing System (MERN) — Face-authenticated Billing

Concise README tuned to this repository. It documents how to run the Express backend, the React frontend (in `billing-system/`), and the optional Python face-auth microservice. It also lists the most important API endpoints and environment variables.

---

## What this repo contains

- Root: Node/Express backend (API + static serving of the frontend). Entry: `index.js`.
- `billing-system/`: React frontend (Create React App).
- `pythonServer/`: optional Flask service that handles face-encoding registration and login (uses face-recognition).
- `controllers/`, `route/`, `models/`: backend MVC structure for categories, products, orders and users.

## Quick start (development)

1) Install server deps and start backend

```cmd
npm install
npm run start
```

This starts `node index.js` (see `package.json`). The server listens on `PORT` (defaults to 5000).

2) Install and run the React frontend (optional, for local development)

```cmd
cd billing-system
npm install
npm start
```

Frontend dev server runs on port 3000 by default and expects the backend API available via `REACT_APP_BASE_URL`.

3) (Optional) Python face-auth microservice

The Flask service provides endpoints to register and login users via face images. It relies on heavy native dependencies (dlib, face-recognition).

```cmd
cd pythonServer
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

It runs on port 8000 by default.

---

## Required environment variables

Create a `.env` at repo root for the Node server. Minimal vars used by the code:

- MONGO_URL — MongoDB connection string (eg. mongodb+srv://...)
- MONGO_DATABASE — DB name
- JWT_SECRET — token secret for `loginController`
- RAZORPAY_KEY_ID — Razorpay key id (online payments)
- RAZORPAY_SECRET_KEY — Razorpay secret (used server-side)
- EMAIL — email account used by Nodemailer in `Email/bill.js`
- EMAIL_PASSWORD — password (or app-password) for the email account

Python service environment variables (inside `pythonServer`'s `.env`):

- MONGODB_URL — MongoDB connection string used by Python service
- MONGODB_DATABASE — DB name used by Python service
- AUTH_SECRET — secret key for JWT in Flask
- EXPRESS_SERVER — optional URL of the Express server to call from Python

Frontend (React) env vars (add to `billing-system/.env`):

- REACT_APP_BASE_URL — API base (e.g. http://localhost:5000)
- REACT_APP_RAZORPAY_KEY_ID — frontend Razorpay key
- Other Firebase or Face API keys used in the UI (names appear in the existing README)

Security note: never commit real secrets — use `.env` and add it to `.gitignore`.

---

## Important API endpoints (server)

Base: {REACT_APP_BASE_URL} or http://localhost:5000

Auth / User
- POST /api/user/email — check if email exists (body: { email })
- POST /api/user/login — login with email/password (body: { email, password }) -> returns JWT
- GET /api/user/data — protected route (requires `authMiddleware`) — returns user profile
- GET /api/user/opertatos/:type — list operators (type = "admin" or other)

Categories
- POST /api/category/create — protected, create category (body: { category, userId })
- GET /api/category/get — protected, list categories
- DELETE /api/category/delete/:categoryId — protected

Products
- POST /api/product/create — protected, create product (body includes p_name, p_category, p_price, p_stock)
- GET /api/product/get/all — protected, list all products
- GET /api/product/category/:category — protected, products by category
- POST /api/product/scan — scanner lookup (body: { id })

Orders (cash/online)
- POST /api/order/cash/create — protected, create cash order — body: { userId, customerName, customerMobileNumber, customerEmail, orderDetails }
- POST /api/order/online/create — protected, create order and return Razorpay order session
- POST /api/order/payment/success — protected, verify payment and mark order success
- GET /api/order/single/:orderId — get a single order
- GET /api/order/details/:mode/:status — get orders filtered by paymentMode and status
- GET /api/order/orderCounts — aggregated order counts
- POST /api/order/operator/order — fetch orders by a list of ids

Email
- The server automatically calls `EmailBill(order)` (in `Email/bill.js`) after successful order creation to send an invoice.

---

## Running in production / Build

1) Build frontend

```cmd
cd billing-system
npm run build
```

2) Ensure the build output is in `billing-system/build` (the Express server serves that folder in `index.js`).

3) Start the server (set env vars appropriately)

```cmd
set MONGO_URL=<your-connection-string>
set MONGO_DATABASE=<db-name>
set JWT_SECRET=<secret>
set RAZORPAY_KEY_ID=<id>
set RAZORPAY_SECRET_KEY=<secret>
set EMAIL=<email>
set EMAIL_PASSWORD=<pass>
node index.js
```

On Windows `cmd` you can use `set` as shown; on PowerShell use `$env:VAR = 'value'` or a process manager as needed.

---

## Notes, caveats and troubleshooting

- The Python face-recognition service requires native libraries and is resource-heavy (dlib). Use a Linux environment or a properly configured Windows build environment to install it. Consider using a prebuilt Docker image for the Python service.
- The Python service stores face encodings as lists in Mongo and compares them during registration/login — keep in mind storage size.
- Razorpay integration: amounts are multiplied by 100 (paise) when creating orders.
- Email sending uses Gmail with username/password in env — it is recommended to use an app password or a dedicated SMTP service.
- `authMiddleware` is used on protected endpoints — ensure the client sends the JWT in Authorization header as `Bearer <token>`.

---

## Small follow-ups I suggest (I can add these)

- Add `billing-system/.env.example` and `pythonServer/.env.example` to document required vars.
- Add a `Dockerfile` for the Node app and one for the Python service (optional: docker-compose) to simplify local dev.
- Add basic API examples (curl/postman collection) and a tiny `CONTRIBUTING.md`.
- Add unit tests for a few controllers and a `lint` script.

---

If you want, I can commit this README now (I will overwrite `README.md`) and then add `.env.example` and a `Dockerfile` draft. Which should I do next?