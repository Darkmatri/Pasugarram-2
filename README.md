<div align="center">

# 🌿 Pasugarram — Freshly Yours, Farm-to-Table

**A redesigned, full-stack organic e-commerce platform bridging ethical South Indian partner farms directly with urban households.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2ea44f?style=for-the-badge&logo=github)](https://darkmatri.github.io/Pasugarram-2/)
[![Node.js](https://img.shields.io/badge/Node.js-v18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-v4.18-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](https://opensource.org/licenses/MIT)

[Explore Live Demo](https://darkmatri.github.io/Pasugarram-2/) · [Features](#-key-features) · [API Docs](#-api-documentation) · [Setup](#-getting-started)

</div>

---

## 📖 Overview

**Pasugarram** (*"Freshly Yours, Farm-to-Table"*) is a modern, responsive organic grocery e-commerce web application designed for **100% pesticide-free, farm-direct living**. Harvested before dawn and delivered fresh every morning (6:00 AM – 9:00 AM) across Chennai, Coimbatore, and Bengaluru, the platform connects conscious consumers with certified local partner farms offering native A2 cow dairy, heirloom vegetables, seasonal fruits, wild forest honey, organic staples, and cold-pressed juices.

---

## ✨ Key Features

### 🎨 Redesigned Editorial UI & UX
- **Refined Brand Identity**: Warm cream surfaces paired with deep forest-green accents, editorial serif headings, script wordmark (`Pasugarram`), and crisp card elevation.
- **Dual Navigation Architecture**:
  - Clean top navbar on the landing page with location selector (`Chennai, 600001`), live cart counter badge, and quick auth CTAs.
  - Persistent **app-style sidebar layout** on inner pages (`About`, `Categories`, `Products`, `Orders & Cart`, `Account`, `Help & Support`) featuring a sticky first-order promo card (`Up to 20% OFF`).
- **Interactive Shop-by-Categories**: Visual category cards covering *Fresh Vegetables*, *Farm-Fresh Dairy*, *Fruits & Eggs*, *Raw Forest Honey*, *Staples & Spices*, and *Beverages*.
- **Filterable Harvest Catalog**: Category filter pills (`All`, `Vegetables`, `Dairy`, `Fruits`, `Honey`, `Juices`) paired with a live search bar, star ratings, unit pricing, and quick *Order Now* / add-to-cart controls.
- **Partner Farmer Spotlights**: *"From Soil to Table"* showcase highlighting dedicated growers across South India practicing regenerative farming (e.g., Kanchipuram Organic Collective, Nilgiri Foothill Farms, Coimbatore Partner Farms).
- **Newsletter & Morning Harvest Alerts**: High-contrast subscription banner for weekly discount vouchers and harvest updates.
- **Tabbed Authentication Portal**: Minimal, card-based **Sign In / Create Account** switcher with mobile/email login support.
- **Searchable Help & FAQ Center**: Expandable accordion covering NPOP/PGS-India certification, pesticide lab testing, morning delivery slots, cancellation policies, and A2 milk subscriptions.

### 🛒 E-Commerce & Backend Capabilities
- **Reactive Shopping Cart**: Real-time cart badge updates, GST calculations, coupon validation (`FRESH20` for 20% off first order, `ORGANIC10` for 10% off), and `localStorage` persistence.
- **Secure REST API & Auth**: Built with **Node.js**, **Express.js**, `bcryptjs` password hashing, and **JWT** session authentication.
- **End-to-End Checkout**: Address validation, delivery slot confirmation, and order history tracking via JSON persistence (`products.json`, `users.json`, `orders.json`).

---

## 🛠️ Tech Stack

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (Custom Properties, Grid, Flexbox, Keyframe Animations), Vanilla JavaScript (ES6+), Font Awesome v6 |
| **Backend** | Node.js (v18+), Express.js (v4.18) |
| **Security & Utils** | `bcryptjs` (Password Hashing), `jsonwebtoken` (JWT Auth), `uuid` (Unique IDs), `cors` |
| **Data Store** | Local JSON Database (`products.json`, `users.json`, `orders.json`) |

---

## 📂 Project Structure

```text
Pasugarram-2/
├── data/                       # Local JSON database files
│   ├── products.json           # Organic product catalog
│   ├── users.json              # Hashed user accounts
│   └── orders.json             # Placed order logs
├── images/                     # Product photography & brand assets
├── screenshot/                 # UI showcase captures (01.jpg – 12.jpg)
├── index.html                  # Landing page (Hero, Categories, Harvest Grid, Farmers)
├── about.html                  # The Organic Evolution story & philosophy
├── milkproducts.html           # Dedicated Native Cow A2 Dairy aisle
├── fruits.html                 # Dedicated Fruits & Eggs aisle
├── login.html                  # Tabbed Sign In / Create Account portal
├── profile.html                # User account dashboard & order history
├── cart.html                   # Shopping cart, GST & coupon summary
├── checkout.html               # Order placement & delivery checkout
├── faq.html                    # Searchable Help & FAQ accordion
├── policy.html                 # Privacy policy
├── terms&conditions.html       # Terms of Service
├── style.css                   # Editorial design system & responsive styles
├── script.js                   # Frontend controllers, search/filter & cart logic
├── server.js                   # Express.js REST API entry point
└── package.json                # Dependencies & NPM scripts
```

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher)

### Installation & Local Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/Darkmatri/Pasugarram-2.git
   cd Pasugarram-2
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the server**
   ```bash
   # Production mode
   npm start

   # Development mode (auto-reload)
   npm run dev
   ```

4. **Open in browser**
   Visit **`https://github.com/Darkmatri/Pasugarram-2.git`** to explore the application locally.

---

## 📡 API Documentation

All endpoints accept and return `application/json`. Protected routes require:  
`Authorization: Bearer <JWT_TOKEN>`

### Authentication
| Method | Endpoint | Description | Request Body |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register a new user | `{ name, email, password, phone }` |
| `POST` | `/api/auth/login` | Authenticate & return JWT | `{ email, password }` |
| `GET` | `/api/auth/me` | Fetch current user profile *(Auth)* | — |

### Products
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/products` | Retrieve full organic catalog |
| `GET` | `/api/products/:category` | Filter by category (`fruits`, `vegetables`, `honey`, `milk`, `spices`, `sauce`, `juice`, `fertilizer`) |
| `GET` | `/api/product/:id` | Retrieve single product details |

### Orders & Coupons
| Method | Endpoint | Description | Request Body |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/orders` | Submit a new order *(Auth)* | `{ items, address, paymentMethod, coupon }` |
| `GET` | `/api/orders/my` | Get current user's order history *(Auth)* | — |
| `POST` | `/api/coupon/validate` | Validate promo code (`FRESH20`, `ORGANIC10`) | `{ code }` |

---

## 🖼️ Interface Gallery

### Landing Page & Hero
<p align="center">
  <img width="850" src="./screenshot/01.png" alt="Pasugarram Hero Section">
</p>

### Shop by Categories & Filterable Harvest Grid
<p align="center">
  <img width="420" src="./screenshot/04.png" alt="Shop by Categories">
  &nbsp;
  <img width="420" src="./screenshot/12.png" alt="Our Fresh Organic Harvest Product Grid">
</p>

### Dedicated Dairy Aisle & Partner Farmers
<p align="center">
  <img width="420" src="./screenshot/08.png" alt="Native Cow A2 Dairy Page">
  &nbsp;
  <img width="420" src="./screenshot/05.png" alt="Meet Our Partner Farmers">
</p>

### About Us & Help Center (FAQ)
<p align="center">
  <img width="420" src="./screenshot/07.png" alt="About Us — The Organic Evolution">
  &nbsp;
  <img width="420" src="./screenshot/09.png" alt="Help & Frequently Asked Questions">
</p>

### Order & Cart
<p align="center">
  <img width="420" src="./screenshot/11.png" alt="Cart">
</p>

### Categories List
<p align="center">
  <img width="420" src="./screenshot/12.png" alt="Help & Frequently Asked Questions">
</p>

### Authentication Portal & Footer
<p align="center">
  <img width="420" src="./screenshot/02.png" alt="Sign In Screen">
  &nbsp;
  <img width="420" src="./screenshot/03.png" alt="Create Account Screen">
</p>
<p align="center">
  <img width="850" src="./screenshot/06.png" alt="Newsletter Banner and Footer">
</p>


---

## 👨‍💻 Author & Acknowledgments

- **Lead Developer & Designer**: **Kannan G**
- **Acknowledgments**: Built with inspiration from traditional organic farming cooperatives across South India and the open-source developer community.

---

<div align="center">
  <sub>🌿 Freshly Yours, Farm-to-Table. Harvested with love for healthy living.</sub>
</div>