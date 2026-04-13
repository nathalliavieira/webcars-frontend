# WebCars — Frontend

> A marketplace for buying and selling new and used cars — browse listings, search by name, view full details and contact sellers directly via WhatsApp.

This is the **Frontend** of the WebCars platform. The backend API is available at [webcars-backend](https://github.com/nathalliavieira/webcars-backend).

---

## 📸 Screenshots

| Home — Car Listing | Car Details |
|--------------------|-------------|
| ![Home](.github/images/home.png) | ![Car Details](.github/images/detailsCar.png) |

| Login | Sign Up |
|-------|---------|
| ![Login](.github/images/login.png) | ![Sign Up](.github/images/signup.png) |

| Seller Dashboard | Register a Car |
|------------------|----------------|
| ![Dashboard](.github/images/dashboard.png) | ![Car Register](.github/images/carRegister.png) |

---

## ✨ Features

- 🔐 Authentication — sign up and login with JWT
- 🚗 Car listing — browse new and used cars with photo, price, year, km and city
- 🔍 Search — find cars by name in real time
- 📋 Car details — full listing page with photo carousel, description and seller info
- 📱 WhatsApp integration — contact the seller directly from the detail page
- ➕ Car registration — authenticated users can list their own cars with photos, price, km, year, city and description
- 🗑️ Delete listing — sellers can remove their own cars from the dashboard
- 🖥️ Seller dashboard — manage all your active car listings in one place

---

## 🛠️ Tech Stack

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

---

## 🔗 Related Repositories

This project is part of the **WebCars** platform:

| Repository | Description |
|---|---|
| **webcars-frontend** (this repo) | Public marketplace UI |
| [webcars-backend](https://github.com/nathalliavieira/webcars-backend) | REST API with database |

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- The [webcars-backend](https://github.com/nathalliavieira/webcars-backend) running locally or deployed

### Installation

```bash
# Clone the repository
git clone https://github.com/nathalliavieira/webcars-frontend.git
cd webcars-frontend

# Install dependencies
npm install

# Set up environment variables
cp copia.env .env.local
# Edit .env.local with your API URL
```

### Environment Variables

```env
NEXT_PUBLIC_API_URL=your_backend_api_url
```

### Running locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🌐 Live Demo

👉 [web-api-cars.vercel.app](https://web-api-cars.vercel.app)
