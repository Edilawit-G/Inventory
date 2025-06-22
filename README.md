# Inventory App

A simple inventory management system with a Rails API backend and a Vite-powered vanilla JavaScript frontend.

## Features
- Rails 8 API backend
- Vite + Vanilla JS frontend (in `/frontend`)
- Full CRUD for products
- CORS enabled for local development
- No authentication (default user_id = 1)
- Modern, responsive UI

---

## Prerequisites
- Ruby (compatible with Rails 8)
- Node.js & npm
- SQLite3 (default DB)

---

## Backend Setup (Rails API)

1. **Install dependencies:**
   ```sh
   bundle install
   ```
2. **Set up the database:**
   ```sh
   rails db:setup
   # or, if you already have a db
   rails db:migrate
   ```
3. **Start the Rails server:**
   ```sh
   rails server -p 3000
   ```
   The API will be available at `http://localhost:3000`.

### CORS
CORS is enabled for Vite dev servers on ports 5173, 5174, 4173, and 4174. If you use a different port, add it to `config/initializers/cors.rb`.

---

## Frontend Setup (Vite + Vanilla JS)

1. **Navigate to the frontend directory:**
   ```sh
   cd frontend
   ```
2. **Install dependencies:**
   ```sh
   npm install
   ```
3. **Start the Vite dev server:**
   ```sh
   npm run dev
   ```
   The frontend will be available at the URL shown in the terminal (e.g., `http://localhost:5173`).

---

## Usage
- The dashboard loads all products and allows you to add, edit, or delete products.
- All products are associated with `user_id = 1` by default.
- Editing a product pre-fills the form; you can update or cancel.
- Deleting a product removes it from the list.

---

## Project Structure
```
.
├── app/                # Rails backend code
├── config/             # Rails config (CORS in initializers/cors.rb)
├── db/                 # Database schema and migrations
├── frontend/           # Vite + Vanilla JS frontend
│   ├── src/
│   │   ├── main.js     # Main JS logic (CRUD, UI)
│   │   └── style.css   # Modern responsive styles
│   └── index.html
├── Gemfile             # Rails dependencies
└── README.md           # This file
```

---

## Troubleshooting
- **CORS errors:** Ensure the frontend port is allowed in `config/initializers/cors.rb` and restart the Rails server after changes.
- **Database errors:** Run `rails db:migrate` or `rails db:setup`.
- **Frontend not updating:** Restart the Vite dev server after code changes.

---


