# Recipe Sharing App

This project is a full-stack web application for sharing and managing recipes. It allows users to register, log in, create recipes, and manage their own content with secure access and user-based permissions.

---

## What this project does

* Allows users to create an account and log in securely
* Creates, updates, and deletes recipes (CRUD operations)
* Stores recipes in a database and links them to individual users
* Protects routes using JWT authentication
* Ensures users can only edit or delete their own recipes
* Allows all users to view available recipes
* Filters recipes based on categories (e.g. Breakfast, Lunch, Snack)

---

## Project structure

### Backend (`backend/`)

* `server.js` → main server entry point
* `config/db.js` → MongoDB connection setup
* `models/` → database schemas (User, Recipe)
* `routes/` → API endpoints (`auth.js`, `recipes.js`)
* `middleware/auth.js` → authentication middleware (JWT verification)

---

### Frontend (`frontend/`)

* `src/pages/` → application pages (Home, Login, Register, AddRecipe, EditRecipe, RecipeDetail)
* `src/components/` → reusable UI components (Navbar)
* `src/context/AuthContext.jsx` → authentication state management
* `App.jsx` → main application component
* `main.jsx` → React entry point
* `assets/` → static assets

---

## Technologies Used

### Backend:

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT (Authentication)
* bcrypt (Password hashing)

### Frontend:

* React (Vite)
* React Router
* Axios
* Tailwind CSS

---

## How to run

### Backend:

```bash
cd backend
npm install
npm run dev
```

### Frontend:

```bash
cd frontend
npm install
npm run dev
```

---

## Notes

* This project was built as a full-stack MERN application
* It demonstrates authentication, authorization, and user-based access control
* JWT is used for secure authentication and protected routes
* MongoDB is used for storing users and recipes
* The application focuses on CRUD operations and resource ownership management
