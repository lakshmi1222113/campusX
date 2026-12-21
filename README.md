# CampusX: Student-to-Student Marketplace

A full-stack marketplace where college students can buy, sell, and request campus essentials such as books, cycles, electronics, and hostel items.

## Screenshots

### Home Page
![CampusX Home Page](./screenshots/home.png)

### Marketplace
![CampusX Marketplace](./screenshots/marketplace.png)

### User Profile
![CampusX User Profile](./screenshots/profile.png)

## Features

- User registration and login with [JWT / sessions: write what you used]
- Create, edit, and delete item listings with images
- Search and filter listings by [category / price: write what you built]
- "Wanted items": post a request for something you need
- Offers: make and respond to offers on listings
- Wishlist and cart
- Order placement and order history
- [Add any other feature: admin panel, notifications, chat]

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js (REST APIs) |
| Database | PostgreSQL with Prisma ORM |
| Auth | [JWT / bcrypt: write what you used] |
| Tools | Git, GitHub, Postman |

## Project Structure

```
CampusX/
├── client/      # React frontend
├── server/      # Express backend
│   ├── prisma/  # Schema and migrations
│   └── ...
└── README.md
```

## Run Locally

**Prerequisites:** Node.js 18+, PostgreSQL (or a free Neon database)

```bash
# 1. Clone
git clone [YOUR REPO URL]
cd CampusX

# 2. Backend
cd server
npm install
cp .env.example .env        # then fill in the values below
npx prisma migrate dev
npm run dev

# 3. Frontend (new terminal)
cd client
npm install
npm run dev
```

**Environment variables (`server/.env`):**

```
DATABASE_URL=postgresql://user:password@host:5432/dbname
JWT_SECRET=your_secret_here
PORT=5000
```

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/auth/register | Create an account |
| POST | /api/auth/login | Log in |
| GET | /api/listings | Get all listings (supports search) |
| POST | /api/listings | Create a listing (auth required) |
| POST | /api/offers | Make an offer on a listing |
| POST | /api/orders | Place an order |

*(Replace with your real routes.)*

## What I Learned

- Designing a relational schema with Prisma and handling relations between users, listings, offers, and orders
- Building protected REST APIs and handling auth on the frontend
- [Add 1 or 2 real challenges you solved, such as image uploads or search]

## Future Improvements

- Payment integration (Razorpay test mode)
- Real-time chat between buyer and seller
- Email notifications

## Author

**Gayam Venkatalakshmi**: [LinkedIn] | [GitHub] | lakshmi1222113@gmail.com
