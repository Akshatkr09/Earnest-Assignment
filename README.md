# TaskFlow: A Simple & Clean Task Manager

Welcome to **TaskFlow**! This is a simple, no-nonsense full-stack application designed to help you keep track of your daily goals without any unnecessary clutter or distractions. 

Whether you need to remember to buy groceries or track a larger project, TaskFlow has your back. We specifically kept the design incredibly clean—relying on standard, highly-readable HTML and basic layout rules—so that you can focus purely on your tasks.

## 🛠️ What’s Under the Hood?

This project is split into two halves that talk to each other seamlessly:

1. **The Backend API (`/backend`)**
   - Built with **Node.js** and **Express**.
   - Uses **SQLite** via **Prisma ORM**, meaning your database lives in a local file (`dev.db`). You don't need to install any heavy database software on your computer!
   - Securely handles user accounts and authentication using **JSON Web Tokens (JWT)**. Passwords are safely hashed before they are ever saved.

2. **The Frontend (`/frontend`)**
   - Built on the modern **Next.js (App Router)** framework using **TypeScript**.
   - Features a custom Axios client that smartly handles your session—if your access token expires, it will automatically refresh it in the background without logging you out or disrupting your workflow.
   - Designed to be hyper-minimalist and extremely fast.

---

## 🚀 How to Run It Locally

Getting the app running on your machine is super easy. You'll just need two terminal windows.

### Step 1: Start the Backend (The Brains)
Open a terminal, head into the `backend` folder, and start the server:

```bash
cd backend
npm install
npm run dev
```
*The backend will boot up and listen on `http://localhost:3001`.*

### Step 2: Start the Frontend (The Face)
Open a second terminal, enter the `frontend` folder, and start the website:

```bash
cd frontend
npm install
npm run dev
```
*The website will boot up on `http://localhost:3000`.*

### Step 3: Enjoy!
Open your favorite web browser and navigate to **`http://localhost:3000`**. You can register a new account safely, and start adding, completing, and managing your tasks immediately.

---

*Built cleanly, organized logically, and ready to use! Enjoy your free time or add a new task!*
