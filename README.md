# CampusX: Student-to-Student Marketplace

A full-stack marketplace where college students can buy, sell, and request campus essentials such as books, cycles, electronics, and hostel items.

## Screenshots

### Home Page
![CampusX Home](./home.png)

### Marketplace
![CampusX Marketplace](./marketplace.png)

### User Profile
![CampusX Profile](./profile.png)

## Features

- User registration and login
- Create, edit, and delete item listings with images
- Search and filter listings
- Wanted Items: Post a request for something you need
- Wishlist and cart management
- Order placement and order history
- Buyer and seller order management
- User profile management
- Password management
- Notifications

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js (REST APIs) |
| Database | PostgreSQL with Prisma ORM |
| Authentication | Authentication middleware |
| Tools | Git, GitHub, Postman |

## Project Structure

```text
CampusX/
├── backend/       # Express backend
├── frontend/      # React frontend
├── home.png
├── marketplace.png
├── profile.png
└── README.md
```

## Run Locally

**Prerequisites:** Node.js, npm, and PostgreSQL.

```bash
# 1. Clone the repository
git clone https://github.com/lakshmi1222113/campusX.git
cd campusX

# 2. Backend
cd backend
npm install
```

Create a `.env` file inside the backend folder and configure the required environment variables.

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE"
JWT_SECRET=your_secret_here
PORT=5000
```

Run database migrations if required by your project setup:

```bash
npx prisma migrate dev
```

Start the backend using your configured npm script.

```bash
npm run dev
```

Open a new terminal for the frontend:

```bash
cd frontend
npm install
npm run dev
```

## API Overview

Base URL: `/api`

### Authentication — `/api/auth`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/register` | Public | Register a user |
| POST | `/login` | Public | Log in |
| GET | `/me` | Protected | Get the logged-in user's details |
| PATCH | `/profile` | Protected | Update the user's profile |
| PATCH | `/change-password` | Protected | Change the user's password |

### Categories — `/api/categories`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/` | Public | Get categories |
| POST | `/` | Protected, admin only | Create a category |

### Listings — `/api/listings`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/` | Public; optional authentication | Get listings |
| GET | `/mine` | Protected | Get the logged-in user's listings |
| GET | `/:id` | Public | Get a listing by ID |
| POST | `/` | Protected | Create a listing (image upload supported) |
| PATCH | `/:id` | Protected | Update a listing |
| DELETE | `/:id` | Protected | Delete a listing |

### Wanted Items — `/api/wanted-items`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/` | Public | Get wanted-item requests |
| GET | `/?mine=true` | Protected | Get the logged-in user's requests |
| POST | `/` | Protected | Create a wanted-item request |
| PATCH | `/:id` | Protected | Update a wanted-item request |
| DELETE | `/:id` | Protected | Delete a wanted-item request |

### Cart — `/api/cart`

All cart endpoints require authentication.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Get the user's cart |
| POST | `/` | Add an item to the cart |
| PATCH | `/:id` | Update a cart item |
| DELETE | `/:id` | Remove an item from the cart |

### Wishlist — `/api/wishlist`

All wishlist endpoints require authentication.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Get the user's wishlist |
| POST | `/` | Add an item to the wishlist |
| DELETE | `/:id` | Remove an item from the wishlist |

### Orders — `/api/orders`

All order endpoints require authentication.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/mine` | Get the buyer's orders |
| POST | `/` | Create an order |
| PATCH | `/:id/cancel` | Cancel an order |
| PATCH | `/:id/confirm-pickup` | Confirm a pickup schedule |
| PATCH | `/:id/request-reschedule` | Request a pickup reschedule |
| GET | `/seller` | Get the seller's orders |
| PATCH | `/:id/status` | Update an order's status |
| PATCH | `/:id/pickup-schedule` | Propose a pickup schedule |
| PATCH | `/:id/ready` | Mark an order ready for pickup |
| PATCH | `/:id/collected` | Mark an order as collected |

## What I Learned

- Building REST APIs using Node.js and Express.js
- Working with PostgreSQL through Prisma ORM
- Implementing protected routes and authentication
- Managing marketplace workflows such as listings, cart, wishlist, and orders
- Handling image uploads for listings
- Managing buyer and seller order workflows

## Future Improvements

- Payment integration
- Real-time chat between buyers and sellers
- Email notifications

## Author

**Gayam Venkatalakshmi**

GitHub: [lakshmi1222113](https://github.com/lakshmi1222113)
