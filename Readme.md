# Store Rating System

A fullstack web application for managing stores and user ratings, featuring role-based dashboards for Admin, User, and Owner. Built with Node.js, Express, PostgreSQL (backend), and React, Vite, Tailwind CSS (frontend).

---

## Table of Contents
- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Setup & Installation](#setup--installation)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [API Overview](#api-overview)
- [Frontend Overview](#frontend-overview)
- [Database Schema](#database-schema)
- [Troubleshooting](#troubleshooting)

---

## Features
- User authentication (JWT-based)
- Role-based access: Admin, User, Owner
- Store management and ratings
- Responsive dashboards for each role
- PostgreSQL database (Hosted on Render)
- Modern UI with React, Vite, and Tailwind CSS

---

## Architecture
- **Backend:** Node.js, Express, PostgreSQL
- **Frontend:** React, Vite, Tailwind CSS
- **Database:** PostgreSQL (Hosted on Render)
- **API:** RESTful endpoints for authentication, user, admin, and owner operations

---

## Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- A free PostgreSQL database on [Render](https://render.com/) or a similar cloud provider

---

## Setup & Installation

### 1. Clone the Repository
```sh
git clone https://github.com/gopalmehtre/Store-Rating-Platform.git
cd Store-Rating-Platform
```

### 2. Set Up PostgreSQL Database
1. Create a free PostgreSQL database on [Render](https://render.com/).
2. Under your Render database settings, find the **External Database URL** and credentials (Hostname, Port, Database Name, User, Password).
3. **Important:** In Render's Access Control settings, ensure you click **Add My IP** to allow your local machine to connect.
4. Run the SQL initialization script found in `backend/src/config/init.sql` on your Render database (using Render's built-in SQL shell or pgAdmin) to create tables and seed mock data.

### 3. Configure Environment Variables
Create a `.env` file in the `backend/` directory based on your Render database:
```env
PORT=5000
NODE_ENV=development
JWT_SECRET=your_super_secret_key_here

# Render PostgreSQL Database Configuration
DB_HOST=your_external_render_hostname
DB_PORT=5432
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
```

### 4. Install Dependencies
#### Backend
```sh
cd backend
npm install
```
#### Frontend
```sh
cd ../frontend
npm install
```

---

## Running the Application

### 1. Start Backend
```sh
cd backend
npm start
```
- Runs on [http://localhost:5000](http://localhost:5000)

### 2. Start Frontend
```sh
cd frontend
npm run dev
```
- Runs on [http://localhost:3000](http://localhost:3000)
- Vite proxy is set up for API calls to backend

---

## Project Structure

```
Store-Rating-Platform/
│
├── backend/
│   ├── src/
│   │   ├── app.js           # Express app setup
│   │   ├── server.js        # Server entry, DB check
│   │   ├── config/
│   │   │   ├── db.js        # PostgreSQL connection (SSL enabled for Render)
│   │   │   └── init.sql     # DB schema
│   │   ├── controllers/     # Route handlers (admin, auth, owner, user)
│   │   ├── middlewares/     # Auth & role middlewares
│   │   ├── routes/          # Express routers
│   │   └── utils/           # Hashing, validation
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── context/         # Auth context
│   │   ├── pages/           # Dashboard & auth pages
│   │   ├── services/        # API service (axios)
│   │   ├── App.jsx, main.jsx
│   │   └── index.css
│   ├── public/              # Static assets
│   └── package.json
│
└── Readme.md
```

---

## API Overview

- **Auth:** `/api/auth/register`, `/api/auth/login`
- **Admin:** `/api/admin/dashboard`, `/api/admin/users`, `/api/admin/stores`
- **User:** `/api/user/stores`, `/api/user/ratings`, `/api/user/password`
- **Owner:** `/api/owner/my-store/ratings`, `/api/owner/password`

All protected routes require JWT in `Authorization: Bearer <token>` header.

---

## Frontend Overview
- Built with React, Vite, Tailwind CSS
- Role-based dashboards: Admin, User, Owner
- AuthContext for global authentication state
- API service with axios and interceptors for auth
- Modern, responsive UI components

---

## Database Schema
- See `backend/src/config/init.sql` for full schema
- Main tables: `users`, `stores`, `ratings`
- Roles: `ADMIN`, `USER`, `OWNER`

---

## Troubleshooting
- Ensure your IP is whitelisted in Render if you are getting `ECONNRESET` or connection timeouts.
- Ensure you use Render's **External Database Hostname** for local development.
- Check backend console logs to ensure the database connected successfully.

---

## Author
Gopal Mehtre.
(This project is an assesment for Roxiler Systems).
