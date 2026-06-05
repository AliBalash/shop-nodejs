# Shop Node.js API

Shop Node.js API is a learning-oriented e-commerce backend built with Express, MongoDB, and JWT authentication. It provides user registration and login flows, refresh-token handling, and protected product management endpoints that can be extended into a larger commerce service.

## Highlights

- Express-based REST API structure
- MongoDB models with Mongoose
- JWT access tokens and refresh-token cookie flow
- Admin-protected product management routes
- Centralized authentication and error-handling middleware
- Slug generation for product records

## Tech Stack

- Node.js
- Express
- MongoDB
- Mongoose
- JWT
- bcryptjs
- cookie-parser
- dotenv

## Project Structure

- `index.js`: application bootstrap and route registration
- `config/`: MongoDB connection and token helpers
- `controller/`: user and product controller logic
- `middlewares/`: authentication, admin authorization, and error handlers
- `models/`: Mongoose models for users and products
- `routes/`: API route definitions
- `utils/`: helper utilities such as slug generation and Mongo ID validation

## Features

- User registration
- User login with JWT token response
- Refresh-token cookie flow
- User listing, lookup, update, and delete endpoints
- Admin-only product create, read, update, and delete operations

## Getting Started

### Prerequisites

- Node.js
- MongoDB

### Setup

1. Clone the repository.
2. Install dependencies:

```bash
npm install
```

3. Copy the environment template:

```bash
cp .env.example .env
```

4. Start the API in development mode:

```bash
npm run dev
```

The API listens on `PORT` from the environment, or `2020` by default.

## Environment Variables

Required local variables:

- `PORT`
- `MONGO_URL`
- `JWT_SECRET`

See `.env.example` for placeholder values.

## API Overview

### User Routes

- `POST /api/user/register`
- `POST /api/user/login`
- `GET /api/user/all`
- `GET /api/user/:id`
- `PUT /api/user/:id`
- `DELETE /api/user/:id`
- `GET /api/user/refresh`
- `POST /api/user/logout`

### Product Routes

- `GET /api/product/all`
- `GET /api/product/:id`
- `POST /api/product/create`
- `PUT /api/product/:id`
- `DELETE /api/product/:id`

## Development

```bash
npm run dev
```

## Testing

No automated test suite has been added yet.

Current validation is primarily done through local API checks and manual endpoint testing. Adding integration tests for authentication and product workflows would be the next recommended improvement.

## Security Notes

- Do not commit real `.env` files
- Use a strong `JWT_SECRET`
- Restrict product management routes to authenticated admin users only

## Roadmap

- Add request validation for all write endpoints
- Add automated tests for auth and product routes
- Introduce categories, orders, and cart workflows
- Improve refresh-token revocation and session management

## License

No license has been specified yet.

## Author

Developed by Ali Balash.
