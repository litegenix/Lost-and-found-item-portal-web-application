# 🔍 FindIt — Lost & Found Portal

> A community-powered web platform to report, discover, and reclaim lost and found items.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Demo](#-demo)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Data Model](#-data-model)
- [Item Categories](#-item-categories)
- [Future Enhancements](#-future-enhancements)
- [License](#-license)

---

## 🌐 Overview

**FindIt** is a browser-based Lost & Found portal that helps individuals report and discover lost or found items. The platform connects people who have lost belongings with those who found them — through a searchable post feed, category filters, and a built-in messaging system.

No server or installation required. The entire application runs as a **single HTML file** in any modern browser.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 **User Auth** | Register and log in with email & password |
| 📢 **Report Lost Items** | Post details, location, date, image, and contact info |
| 🎁 **Post Found Items** | Same form toggled to "Found" mode |
| 🔎 **Search & Filter** | Filter by keyword, type, category, location, and date |
| 💬 **Messaging** | Send messages to posters directly from item detail view |
| 🛠️ **Admin Panel** | Manage users, posts, and messages with full CRUD |
| 📱 **Responsive** | Works on desktop and mobile browsers |
| 💾 **Persistent Storage** | Data saved to `localStorage` across page refreshes |

---

## 🎮 Demo

### Default Accounts

| Role | Email | Password |
|---|---|---|
| Admin | `admin@findit.com` | `admin123` |
| User | `demo@findit.com` | `demo123` |

The app ships with 6 sample posts and 2 sample messages pre-loaded so you can explore immediately.

---

## 🚀 Getting Started

### Option 1 — Open directly in browser

```bash
# Clone the repo
git clone https://github.com/your-username/findit-lost-found.git

# Open the app
open lost-found-portal.html
```

### Option 2 — Serve locally

```bash
# Using Python
python -m http.server 8000

# Using Node.js (npx)
npx serve .
```

Then visit `http://localhost:8000` in your browser.

> ✅ No dependencies, no build step, no backend required.

---

## 📁 Project Structure

```
findit-lost-found/
├── lost-found-portal.html   # Complete single-file application
├── README.md                # This file
└── FindIt_README.docx       # Full project documentation
```

### Inside the HTML file

```
lost-found-portal.html
├── <style>              CSS variables, layouts, animations
├── <nav>                Sticky navigation with auth-aware links
├── Views
│   ├── view-home        Hero section + recent posts grid
│   ├── view-browse      Search bar + filterable post grid
│   ├── view-login       Login form
│   ├── view-register    Registration form
│   ├── view-profile     User profile + own posts
│   ├── view-messages    Inbox for received messages
│   └── view-admin       Admin dashboard with data tables
├── Modals
│   ├── post-modal       Create post form (lost/found toggle)
│   ├── detail-modal     Item detail + contact/message form
│   └── confirm-modal    Delete confirmation
└── <script>
    ├── Data store       db object + localStorage sync
    ├── Navigation       View routing functions
    ├── Auth             Login, register, logout
    ├── Render           Home, browse, profile, admin
    ├── Messaging        Send & display messages
    └── Utilities        Toast notifications, helpers
```

---

## 🗄️ Data Model

All data is stored in a single `db` object and persisted via `localStorage`.

### Users
```js
{
  id: 1,
  email: "user@example.com",
  password: "password123",
  name: "Jane Doe",
  phone: "+1 555 0000",       // optional
  role: "user",               // "user" | "admin"
  created: "2026-02-20"
}
```

### Posts
```js
{
  id: 1,
  userId: 1,
  type: "lost",               // "lost" | "found"
  name: "Blue Backpack",
  category: "Bags & Wallets",
  date: "2026-02-15",
  location: "Central Station",
  desc: "Medium-sized blue backpack with red zipper...",
  contact: "user@example.com",
  img: "data:image/png;base64,...",  // base64 or ""
  status: "active",           // "active" | "resolved"
  created: "2026-02-20"
}
```

### Messages
```js
{
  id: 1,
  fromUserId: 2,
  toUserId: 1,
  postId: 1,
  text: "I think I found your bag!",
  created: "2026-02-20",
  read: false
}
```

---

## 📦 Item Categories

| Icon | Category |
|---|---|
| 📱 | Electronics |
| 🎒 | Bags & Wallets |
| 🔑 | Keys |
| 💍 | Jewelry |
| 📄 | Documents |
| 👕 | Clothing |
| 🐾 | Pets |
| 🚗 | Vehicles |
| 📦 | Other |

---

## 🔮 Future Enhancements

### Backend Integration
- [ ] REST API with Python (Flask / Django) or Node.js (Express)
- [ ] Real database — SQLite for development, MySQL/PostgreSQL for production
- [ ] Secure password hashing with `bcrypt`
- [ ] JWT session authentication

### New Features
- [ ] Email notifications on new messages
- [ ] Map view with pinned item locations (Google Maps / Leaflet)
- [ ] Cloud image storage (Cloudinary / AWS S3)
- [ ] Item claim verification workflow
- [ ] Social sharing buttons
- [ ] Multi-language support
- [ ] Mobile app (React Native / Flutter)

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Storage:** Browser `localStorage`
- **Fonts:** [Google Fonts](https://fonts.google.com) — Syne, DM Sans
- **Icons:** Unicode Emoji
- **Deployment:** Any static host (GitHub Pages, Netlify, Vercel)

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute it.

---

<p align="center">
  Made with ❤️ — <em>Reuniting people with their belongings</em>
</p>
