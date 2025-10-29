# 🎟️ Multi-Framework Ticket Management Web App

This repository contains a **multi-framework implementation** of a complete **Ticket Management Web Application**, built using **React**, **Vue.js**, and **Twig (PHP)**.  
Each version delivers the same design, structure, and core functionality — only the frontend framework differs.

## 📦 Repository Structure

ticket-app/
│
├── react-version/ → React implementation
├── vue-version/ → Vue.js implementation
├── twig-version/ → Twig (PHP) implementation
└── assets/ → Shared SVG wave + decorative circle shapes

## 🌐 Live Implementations

| Framework | Hosted Link | Folder |
|------------|--------------|---------|
| **React** | [https://dan-iell.github.io/ticket-app-react/](https://dan-iell.github.io/ticket-app-react/) | `/react-version` |
| **Vue.js** | [https://dan-iell.github.io/ticket-app-vue/](https://dan-iell.github.io/ticket-app-vue/) | `/vue-version` |
| **Twig (PHP)** | [https://ticket-app-twig-1-l45x.onrender.com](https://ticket-app-twig-1-l45x.onrender.com) | `/twig-version` |



## 🧩 Core Features (Shared Across All Frameworks)

### ✅ Landing Page
- Hero section with wavy SVG background  
- Decorative circles + card-style feature boxes  
- Responsive layout (max-width **1440px**, centered)

### 🔐 Authentication
- Login & Signup forms with inline validation  
- LocalStorage-based mock auth (`ticketapp_session`)  
- Inline error feedback + toast/snackbar alerts  
- Redirects unauthorized users to the login screen

### 📊 Dashboard
- Displays **Total**, **Open**, and **Resolved** ticket counts  
- Link to ticket management view  
- Logout clears session and redirects to landing page

### 🧾 Ticket Management (CRUD)
- Create, Read, Update, Delete tickets  
- Validation for required fields (`title`, `status`)  
- Allowed statuses: `open`, `in_progress`, `closed`  
- Toast + inline success/error feedback  
- Real-time UI updates

## ⚙️ Local Setup

### 🧱 React
```bash
cd react-version
npm install
npm run dev
🧱 Vue
cd vue-version
npm install
npm run dev
🧱 Twig (PHP)
cd twig-version
php -S localhost:8080 -t public
Then open http://localhost:8080

🔒 Session Rules
Session key: ticketapp_session

Unauthorized access → redirects to /auth/login (Twig uses ?page=login)

Logout clears session and returns user to landing page

🧠 Example Test Credentials
json
Copy code
{
  "email": "test@user.com",
  "password": "123456"
}
♿ Accessibility
Semantic HTML structure

Visible focus states

High contrast color palette

Responsive design for mobile and desktop

🖊️ Author
Daniel (@Dan-iell)
