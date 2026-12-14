# Polyglot Database Shopping System

A production-oriented full-stack shopping platform built with a strong focus on backend engineering, database integration, data consistency, payment security, and real-world application architecture.

## Live Demo

- **Frontend:** https://christian-ecommerce.vercel.app/
- **Backend API:** https://christian-ecommerce.onrender.com

**Status:** Live and functional

---

## Overview

This project goes beyond a traditional CRUD application by implementing real-world backend workflows, secure transactions, and multiple database technologies.

Key engineering highlights include:

- Polyglot database architecture using MongoDB and PostgreSQL.
- Atomic inventory management to prevent overselling during concurrent purchases.
- Secure Razorpay payment integration with webhook verification.
- Real-time order notifications using Socket.IO.
- Complete order lifecycle management, including refunds.
- Role-based authentication and protected routes.
- Cloudinary integration for image uploads and management.

## Features

### Product Management
- Product listing with pagination.
- Advanced filtering by size, color, and price.
- Dynamic product detail pages.
- Optimized API fetching.
- Cloudinary image uploads and management.

### Authentication & User Management
- JWT-based authentication.
- Protected routes and role-based authorization.
- User profile management.
- Address CRUD operations.
- Secure authentication workflows.

### Cart & Checkout
- Add and remove products from the cart.
- Backend-synchronized cart state.
- Persistent cart functionality.
- Secure checkout with order review.
- Authentication-protected checkout process.

### Order Management
- Complete order lifecycle tracking.
- User order history.
- Admin order monitoring.
- Detailed order information.
- Admin-controlled order status updates.
- Refund management.

### Payment Integration
- Razorpay payment gateway.
- Webhook-based payment verification.
- Backend-side payment validation.
- Secure payment success and failure handling.
- Admin refund processing.

### Inventory Management
- Atomic stock updates during checkout.
- Prevents overselling during concurrent purchases.
- Inventory consistency across checkout and payment workflows.

### Admin Dashboard
- Dashboard statistics:
  - Total orders
  - Revenue
  - Active products
  - Low-stock alerts
- Live order monitoring.
- Order status management.
- Refund processing.
- Skeleton loading states.

### Real-Time Notifications
- Socket.IO integration.
- Instant notifications when new orders are placed.
- Real-time admin order updates.
- Toast notifications using React Toastify.

---

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| State Management | Redux Toolkit |
| Backend | Node.js, Express.js |
| Databases | MongoDB, PostgreSQL (Supabase) |
| Authentication | JWT |
| Payments | Razorpay |
| Real-Time Communication | Socket.IO |
| File Management | Multer, Cloudinary |
| Containerization | Docker, Docker Compose |
| Deployment | Vercel, Render |
| API Testing | Postman |

## System Architecture

The application follows a separated frontend and backend architecture with multiple database services.

```text
             CLIENT
               |
               v
       React + Vite Frontend
          (Vercel)
               |
               v
       Node.js + Express API
           (Render)
               |
       +-------+--------+
       |                |
       v                v
   MongoDB Atlas    Supabase
   (MongoDB)        (PostgreSQL)
       |
       v
   Product, Cart,
   Order Data

External Integrations:
- Razorpay (Payments and Webhooks)
- Cloudinary (Image Management)
- Socket.IO (Real-Time Notifications)
```

## Engineering Challenges Solved

### 1. Atomic Inventory Management
Implemented atomic stock updates to maintain inventory consistency and prevent overselling when multiple customers attempt to purchase the same product.

### 2. Secure Payment Verification
Integrated Razorpay with server-side payment verification and webhook signature validation instead of relying solely on frontend payment responses.

### 3. Polyglot Database Integration
Used MongoDB and PostgreSQL for different application data requirements, integrating multiple database systems within one backend application.

### 4. Real-Time Order Notifications
Implemented Socket.IO to notify administrators immediately when new orders are placed.

### 5. Production Deployment
Worked through production-specific challenges involving environment variables, CORS configuration, database connectivity, URI encoding, and deployment platform behavior.

---

## Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB database
- Supabase project
- Docker and Docker Compose (if using containerized setup)

### 1. Clone the Repository

```bash
git clone https://github.com/ASHJAX-CMD/Christian_ecommerce.git

cd Christian_ecommerce
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```env
PORT=5000

# Database
MONGO_URI=your_mongodb_connection_string

# Supabase / PostgreSQL
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key

# Authentication
JWT_SECRET=your_jwt_secret

# Razorpay
RAZORPAY_KEY=your_razorpay_key
RAZORPAY_SECRET=your_razorpay_secret
RAZORPAY_WEBHOOK_SECRET=your_webhook_secret

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Add any additional environment variables required by your backend configuration.

Start the backend:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Configure the frontend API base URL to point to your local backend.

### 4. Docker Setup

If your backend includes the Docker Compose configuration:

```bash
cd backend
docker compose up --build
```

---

## Testing

API testing and manual validation were performed for:

- Authentication workflows.
- Product listing and filtering.
- Cart and checkout operations.
- Razorpay payment workflows.
- Order lifecycle management.
- Admin operations.
- Inventory updates.

Postman was used for API testing.

## Future Improvements

- Automated testing using Jest and Supertest.
- Redis caching.
- Advanced product search.
- Wishlist functionality.
- Product reviews and ratings.
- AWS deployment.
- CI/CD pipeline.
- Further performance and scalability improvements.

## Contributing

Contributions, issues, and feature requests are welcome.

Feel free to fork the repository and submit a pull request.

## License

This project is licensed under the MIT License.

---

**Built with a focus on learning and implementing production-grade full-stack engineering practices.**