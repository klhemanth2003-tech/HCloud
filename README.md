# HCloud — Space-First Cloud Storage Platform

> Your data, orbiting the future.

HCloud is a full-stack cloud storage web application with space-based primary storage (simulated) and Earth-based backup. Built as a final year project to demonstrate modern full-stack web development skills.

---

## 🛰 Features

- **Space-First Architecture** — Primary storage on space-based nodes, Earth backup
- **15 GB Free Storage** — Every new user gets 15 GB at no cost
- **Authentication** — Email/password, Google, Apple, GitHub, Microsoft login
- **File Management** — Upload, browse, delete, search, sort, grid/list view
- **Storage Analytics** — Usage charts, node status, file type breakdown
- **Payment Gateway** — UPI (Google Pay, PhonePe, Paytm), Net Banking, Debit/Credit Card
- **Settings** — Profile, security, node config, notification preferences
- **Responsive Design** — Dark space theme with orbital UI

---

## 🚀 Getting Started

### Prerequisites
- Node.js v18+ ([download](https://nodejs.org))
- npm v9+

### Install & Run

```bash
# 1. Navigate to project folder
cd hcloud

# 2. Install dependencies
npm install

# 3. Start development server
npm start
```

The app will open at **http://localhost:3000**

### Build for Production

```bash
npm run build
```

Output goes to `/build`. Deploy to any static host (Vercel, Netlify, Firebase Hosting).

---

## 🗂 Project Structure

```
hcloud/
├── public/
│   └── index.html              # HTML shell
├── src/
│   ├── App.js                  # Routes & providers
│   ├── index.js                # React entry point
│   ├── index.css               # Global styles & CSS variables
│   ├── components/
│   │   └── Layout.js           # Sidebar navigation layout
│   ├── pages/
│   │   ├── LandingPage.js      # Marketing homepage
│   │   ├── LoginPage.js        # Login + social auth
│   │   ├── RegisterPage.js     # Registration + social auth
│   │   ├── Dashboard.js        # Main dashboard
│   │   ├── FilesPage.js        # File upload & management
│   │   ├── StoragePage.js      # Storage analytics
│   │   ├── PaymentPage.js      # Payment gateway (UPI/card/bank)
│   │   └── SettingsPage.js     # Account settings
│   └── utils/
│       ├── AuthContext.js      # Authentication context & hooks
│       └── storage.js          # LocalStorage utilities & constants
├── package.json
└── README.md
```

---

## 💳 Payment Gateway

Supports:
- **UPI** — Google Pay, PhonePe, Paytm, BHIM, Amazon Pay + manual UPI ID
- **Net Banking** — SBI, HDFC, ICICI, Axis, Kotak, Yes Bank, PNB, Bank of Baroda
- **Debit Card** — Visa, Mastercard, RuPay
- **Credit Card** — Visa, Mastercard, Amex

> **Note:** This is a frontend simulation. For production, integrate Razorpay, Paytm, or Stripe payment APIs.

---

## 🔧 Storage Plans

| Plan       | Storage  | Price (INR) |
|-----------|----------|-------------|
| Free       | 15 GB    | ₹0          |
| Basic      | +50 GB   | ₹99/month   |
| Pro        | +200 GB  | ₹299/month  |
| Ultra      | +1 TB    | ₹699/month  |
| Enterprise | +5 TB    | ₹1999/month |

---

## 🌐 Tech Stack

| Layer       | Technology                    |
|-------------|-------------------------------|
| Frontend    | React 18, React Router v6     |
| Styling     | Custom CSS, CSS Variables     |
| State       | React Context API             |
| Storage     | localStorage (client-side DB) |
| Fonts       | Syne (display), DM Sans (body)|
| Auth        | Simulated (localStorage)      |
| Payment     | UI simulation (Razorpay-ready)|

---

## 🔮 Future Enhancements (Production)

- **Backend**: Node.js + Express / Django REST
- **Database**: PostgreSQL + S3/R2 for actual file storage
- **Auth**: Firebase Auth / AWS Cognito / Auth0
- **Payment**: Razorpay or Stripe integration
- **Real Space**: Partner with orbital storage providers
- **Mobile App**: React Native or Flutter

---

## 📸 App Screenshots

1. **Landing** — Hero with orbital animation, features, pricing
2. **Login** — Social login + email/password form
3. **Register** — Full registration with social options
4. **Dashboard** — Stats, storage overview, quick actions, recent files
5. **Files** — Drag-drop upload, grid/list view, file detail panel
6. **Storage** — Node status, usage charts, activity log
7. **Payment** — Plan selection → UPI/banking/card checkout → success
8. **Settings** — Profile, security, nodes, notifications

---

Made with ❤️ as a Final Year Project | HCloud © 2025
