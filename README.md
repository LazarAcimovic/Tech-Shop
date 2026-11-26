# Tech-Shop — Computer Hardware E-Commerce Platform

> A full-stack online store for computer components, featuring secure authentication, Stripe-powered checkout, verified product reviews, and a complete administrative back office.

Tech-Shop is a production-style e-commerce application built to address shortcomings common to local online retailers — most notably the absence of trustworthy customer reviews and weak handling of sensitive user data. The backend is a stateless REST API running on an asynchronous Node.js / Express stack; the frontend is a single-page React application with centralized state management, delivering a fast and fluid shopping experience.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 18, Vite, Redux Toolkit (RTK Query), React Router 6, React Bootstrap, React Toastify |
| **Backend** | Node.js, Express 5, MySQL2 (promise-based driver) |
| **Database** | MySQL |
| **Authentication** | JSON Web Tokens (JWT) stored in `httpOnly` cookies, password hashing with bcrypt |
| **Payments** | Stripe Checkout Sessions with signed webhooks |
| **File Uploads** | Multer (product image uploads) |

---

## Architecture

The application is split into two independently runnable workspaces:

- **`backend/`** — A REST API organized into routes, controllers, middleware, and configuration. It talks to MySQL through the `mysql2/promise` driver using parameterized queries, issues JWTs as `httpOnly` cookies, and protects privileged routes with `protect` (authenticated) and `admin` (role-based) middleware. A centralized error handler normalizes failures, and an `asyncHandler` wrapper removes repetitive `try/catch` boilerplate.
- **`frontend/`** — A React SPA bootstrapped with Vite. Server state is handled by Redux Toolkit's RTK Query (`apiSlice`), while cart and auth state are persisted client-side. During development, Vite proxies API, checkout, webhook, and upload requests to the backend.

### Payment Flow

Checkout is fully delegated to Stripe for PCI compliance — no card data ever touches the application servers:

1. The client requests a Stripe Checkout Session (`POST /create-checkout-session`); the server builds line items from the cart, including shipping and tax.
2. The user completes payment on Stripe's hosted checkout page.
3. Stripe calls back to the `POST /my-webhook` endpoint. The server verifies the webhook signature, records the transaction, marks the order as paid, and decrements product stock atomically.

---

## Features

### Customer

- **Registration & Login** — Secure authentication with bcrypt-hashed passwords and JWT session management via `httpOnly` cookies.
- **Product Catalog & Search** — Browse the catalog, search by keyword, and paginate through results.
- **Shopping Cart** — Add items, adjust quantities, and review automatically calculated subtotals, tax, and shipping.
- **Checkout** — Guided multi-step flow for entering shipping details and reviewing the order before payment.
- **Online Payment** — Secure card processing through Stripe Checkout.
- **Reviews & Ratings** — Leave a 1–5 star rating and written feedback on purchased products.
- **Profile** — View order history and update personal account details.

### Administrator

- **Product Management (CRUD)** — Full control over the catalog, including image uploads.
- **User Management** — View all registered users, grant or revoke administrative privileges, and remove accounts.
- **Order Management** — Inspect every order in the system and update delivery status.

---

## API Reference

All endpoints are prefixed with `/api`. Protected routes require a valid JWT cookie; admin routes additionally require administrator privileges.

### Products

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `GET` | `/products` | Public | List products (supports keyword search & pagination) |
| `GET` | `/products/top` | Public | Top-rated products |
| `GET` | `/products/:id` | Public | Single product details |
| `POST` | `/products` | Admin | Create a product |
| `PUT` | `/products/:id` | Admin | Update a product |
| `DELETE` | `/products/:id` | Admin | Delete a product |
| `POST` | `/products/:id/reviews` | Private | Create a review |
| `PUT` | `/products/:id/reviews` | Private | Update a review |
| `DELETE` | `/products/:id/reviews` | Private | Delete a review |

### Users

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/users` | Public | Register a new user |
| `POST` | `/users/auth` | Public | Authenticate and issue a session cookie |
| `POST` | `/users/logout` | Public | Clear the session cookie |
| `GET` | `/users/profile` | Private | Get the current user's profile |
| `PUT` | `/users/profile` | Private | Update the current user's profile |
| `GET` | `/users` | Admin | List all users |
| `GET` | `/users/:id` | Admin | Get a user by ID |
| `PUT` | `/users/:id` | Admin | Update a user |
| `DELETE` | `/users/:id` | Admin | Delete a user |

### Orders

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/orders` | Private | Create an order |
| `GET` | `/orders/mine` | Private | List the current user's orders |
| `GET` | `/orders/:id` | Private | Get an order by ID |
| `PUT` | `/orders/:id/pay` | Private | Mark an order as paid |
| `PUT` | `/orders/:id/deliver` | Admin | Mark an order as delivered |
| `GET` | `/orders` | Admin | List all orders |

### Uploads & Payments

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/upload` | Private | Upload a product image |
| `POST` | `/create-checkout-session` | Private | Create a Stripe Checkout Session |
| `POST` | `/my-webhook` | Stripe | Stripe payment webhook (signature-verified) |

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+
- [MySQL](https://www.mysql.com/) 8+
- A [Stripe](https://stripe.com/) account with API keys (test mode is sufficient)

### 1. Clone & install dependencies

```bash
git clone <repository-url>
cd Tech-Shop

# Backend dependencies (from the project root)
npm install

# Frontend dependencies
npm install --prefix frontend
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=5000
NODE_ENV=development
JWT_SECRET=your_jwt_secret
STRIPE_SECRET=sk_test_your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_signing_secret
```

### 3. Set up the database

Create a MySQL database named `tech_shop`. Connection settings live in [`backend/config/db.js`](backend/config/db.js) (defaults: host `localhost`, user `root`, port `3306`). After creating the schema, seed sample users and products:

```bash
node backend/seeder.js
```

### 4. Run the application

```bash
# Run backend and frontend concurrently
npm run dev

# …or run them individually
npm run server   # backend on http://localhost:5000
npm run client   # frontend on http://localhost:5173
```

> **Stripe webhooks (local):** forward events to the backend with the [Stripe CLI](https://stripe.com/docs/stripe-cli):
> `stripe listen --forward-to localhost:5000/my-webhook`

---

## Project Structure

```
Tech-Shop/
├── backend/
│   ├── config/         # MySQL connection
│   ├── controllers/    # Route handlers (products, users, orders)
│   ├── data/           # Seed data
│   ├── middleware/     # Auth, error handling, async wrapper
│   ├── routes/         # API route definitions
│   ├── utils/          # JWT generation helpers
│   ├── seeder.js       # Database seeding script
│   └── server.js       # Express app entry point
├── frontend/
│   └── src/
│       ├── components/  # Reusable UI components
│       ├── screens/     # Page-level components (incl. admin)
│       ├── slices/      # Redux Toolkit / RTK Query slices
│       └── store.js     # Redux store configuration
└── uploads/            # Uploaded product images
```

---

## Screenshots
<img width="1839" height="872" alt="image" src="https://github.com/user-attachments/assets/60a7c673-38b6-45d6-b8b4-f9bde301fdc2" />
<img width="1919" height="868" alt="image" src="https://github.com/user-attachments/assets/df5af827-0265-40c0-9a39-2cda5c13c014" />
<img width="1917" height="757" alt="image" src="https://github.com/user-attachments/assets/63e1c3c0-ba3f-4bdd-9394-7117efd32ee7" />
<img width="1898" height="702" alt="image" src="https://github.com/user-attachments/assets/10ef0cc8-0887-4683-9a2a-d1f5435ad544" />
<img width="1887" height="842" alt="image" src="https://github.com/user-attachments/assets/3591a891-8334-437f-8f91-b6e7002a67a6" />
<img width="1683" height="846" alt="image" src="https://github.com/user-attachments/assets/f557b5be-e711-44a8-b1c8-28f53fe1db1a" />
<img width="1849" height="785" alt="image" src="https://github.com/user-attachments/assets/5e054e92-48a7-4a36-a1f9-6c884e7b1453" />
<img width="1919" height="486" alt="image" src="https://github.com/user-attachments/assets/9124b479-cb44-4344-9fcc-086c8de42428" />
<img width="1904" height="796" alt="image" src="https://github.com/user-attachments/assets/45bb03d1-e0fc-4776-9dd3-7d948bbd7a7a" />
<img width="1878" height="656" alt="image" src="https://github.com/user-attachments/assets/bf27ab26-fbb9-48d3-953a-39fff5008da2" />
<img width="1870" height="754" alt="image" src="https://github.com/user-attachments/assets/dfd50c01-3f83-47ae-98da-085b1e88beb3" />
<img width="1771" height="860" alt="image" src="https://github.com/user-attachments/assets/888c67cb-8f35-4b1e-80b0-15f5b272f38b" />
<img width="1487" height="637" alt="image" src="https://github.com/user-attachments/assets/b7ca1c52-7df4-41b9-8cce-96cf64a54428" />

---

## License

Released under the [MIT License](LICENSE).
