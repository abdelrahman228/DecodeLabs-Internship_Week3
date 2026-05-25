# 🔒 Secure Authentication System — DecodeLabs Backend Project
 
A backend authentication system built during the **Industrial Training Program (Batch: 2026)** powered by **DecodeLabs**. The project implements user registration, login with JWT tokens, protected routes, and full user CRUD operations using Node.js, Express, and MongoDB.
 
---
 
## 📖 Table of Contents
 
- [Tech Stack](#-tech-stack)
- [Core Features](#-core-features)
- [How It Works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Installation & Setup](#-installation--setup)
- [Environment Variables](#-environment-variables)
- [API Endpoints](#-api-endpoints)
- [Notes](#-notes)
---
 
## 🛠️ Tech Stack
 
| Technology | Purpose |
|------------|---------|
| Node.js | Runtime environment |
| Express.js | Web framework & routing |
| MongoDB | Database |
| Mongoose | ODM for MongoDB |
| bcrypt | Password hashing |
| jsonwebtoken | JWT generation & verification |
| dotenv | Environment variable management |
 
---
 
## 🎯 Core Features
 
- **Password Hashing** — Passwords are hashed using `bcrypt` with a salt before being saved to the database. Plaintext passwords are never stored.
- **JWT Authentication** — Successful login returns a signed JWT token used for accessing protected routes.
- **Protected Routes (Middleware)** — A middleware function validates the JWT token on every protected request before allowing access.
- **User CRUD** — Full Create, Read, Update, Delete operations for users, all protected by authentication.
- **Safe Password Update** — Updating a user's password re-triggers the bcrypt pre-save hook, ensuring the new password is always hashed.
---
 
## 🧠 How It Works
 
1. **Register** — User sends email, password, and age. The password is hashed automatically via a Mongoose pre-save hook before being stored in MongoDB.
2. **Login** — User sends credentials. The server finds the user, compares the password hash using `bcrypt`, and returns a signed JWT token valid for 1 hour.
3. **Protected Routes** — The client sends the JWT token in the `Authorization` header. The `protectRoute` middleware verifies the token and attaches the user's info to `req.user` before passing to the route handler.
---
 
## 📁 Project Structure
 
```
decodelabs-backend-project1/
├── config/
│   └── db.js              # MongoDB connection handler
├── middleware/
│   └── auth.js            # JWT protection middleware (The Bouncer)
├── models/
│   └── User.js            # Mongoose schema with pre-save hashing hook
├── .env                   # Environment variables (not committed to Git)
├── .gitignore             # Ignores node_modules, .env, etc.
├── index.js               # Main server file — Express app & all routes
├── package.json           # Project metadata & dependencies
├── package-lock.json      # Locked dependency versions
└── README.md              # Project documentation
```
 
---
 
## ⚙️ Installation & Setup
 
### 1. Clone the repository
```bash
git clone <https://github.com/abdelrahman228/DecodeLabs-Internship_Week3.git>
cd decodelabs-backend-project1
```
 
### 2. Install dependencies
```bash
npm install express mongoose bcrypt jsonwebtoken dotenv
```
 
### 3. Set up environment variables
 
Create a `.env` file in the root directory (see [Environment Variables](#-environment-variables) below).
 
### 4. Make sure MongoDB is running
 
Ensure your local MongoDB instance is running at `mongodb://localhost:27017`, or update `MONGO_URI` in your `.env` file.
 
### 5. Start the server
```bash
node index.js
```
 
The server will start at `http://localhost:3000`.
 
---
 
## 🔐 Environment Variables
 
Create a `.env` file in the project root with the following:
 
```env
PORT=3000
JWT_SECRET=your_super_secret_master_key_123
MONGO_URI=mongodb://localhost:27017/decodelabs
```
 
> ⚠️ Never commit your `.env` file to Git. It is already included in `.gitignore`.
 
---
 
## 📡 API Endpoints
 
### 🔓 Public Routes
 
| Method | Endpoint | Description | Request Body |
|--------|----------|-------------|--------------|
| GET | `/` | Welcome message | — |
| POST | `/api/auth/register` | Register a new user | `{ "email", "password", "age" }` |
| POST | `/api/auth/login` | Login and receive JWT token | `{ "email", "password" }` |
 
#### Register — Example Request
```json
{
  "email": "user@example.com",
  "password": "securePass123",
  "age": 22
}
```
 
#### Login — Example Response
```json
{
  "success": true,
  "message": "Login successful",
  "token": "Bearer eyJhbGciOiJIUzI1NiIs..."
}
```
 
---
 
### 🔒 Protected Routes
 
All protected routes require the following header:
 
```
Authorization: Bearer <your_jwt_token>
```
 
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/products` | Get all products |
| POST | `/products` | Add a new product |
| GET | `/api/users` | Get all registered users |
| PUT | `/api/users/:id` | Update a user's info |
| DELETE | `/api/users/:id` | Delete a user |
 
#### Add Product — Example Request
```json
{
  "name": "Keyboard",
  "price": 75
}
```
 
#### Update User — Example Request
```json
{
  "age": 25,
  "password": "newSecurePass456"
}
```
 
> 🔑 Updating the password via `PUT /api/users/:id` will automatically re-hash the new password before saving.
 
---
 
## 📝 Notes
 
- **Products data is stored in-memory only** and will reset on every server restart. This is intentional for demo purposes.
- JWT tokens expire after **1 hour**. After expiry, the user must log in again to get a new token.
- The `is_active` field defaults to `true` for all new users.
---
 
*Powered by DecodeLabs Engineering Standards. Batch 2026 🚀*