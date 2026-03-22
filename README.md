# Jeevan Rakshak — Rural Health Monitoring Website

A professional React + Tailwind CSS landing page for the Jeevan Rakshak rural health monitoring platform.

## 🚀 Tech Stack

- **React 18** — Component-based UI
- **Vite** — Lightning-fast dev server & build tool
- **Tailwind CSS v3** — Utility-first styling
- **Lucide React** — Beautiful icon library
- **Express + Sequelize + MySQL** — Backend API with SQL database

---

## 📁 Project Structure

```
jeevan-rakshak/
├── index.html                  # HTML entry point
├── vite.config.js              # Vite configuration
├── tailwind.config.js          # Tailwind theme config
├── postcss.config.js           # PostCSS config
├── package.json
└── src/
    ├── main.jsx                # React entry point
    ├── App.jsx                 # Root component
    ├── index.css               # Global styles + Tailwind directives
    ├── data/
    │   └── siteData.js         # All static content (nav, features, services, stats)
    ├── hooks/
    │   └── useScrollReveal.js  # Custom scroll animation hook
    └── components/
        ├── Navbar.jsx          # Sticky nav with mobile menu
        ├── Hero.jsx            # Hero section with vitals card
        ├── Features.jsx        # 6-feature grid
        ├── Services.jsx        # 4-service grid
        ├── Stats.jsx           # Animated stats counter
        └── Footer.jsx          # Footer with contact info
├── server/
│   ├── index.js               # Express server entry point
│   ├── config/
│   │   └── db.js              # MySQL connection via Sequelize
│   ├── models/
│   │   └── User.js            # User model
│   ├── routes/
│   │   └── authRoutes.js      # Sign up / sign in endpoints
│   └── sql/
│       └── init.sql           # Optional SQL bootstrap script
└── .env.example               # Backend environment template
```

---

## ⚡ Getting Started

### Prerequisites
- Node.js 18+ installed
- MySQL Server running on localhost

### Installation

```bash
# 1. Navigate to the project folder
cd jeevan-rakshak

# 2. Install dependencies
npm install

# 3. Add backend env file
Copy-Item .env.example .env

# 4. Update .env with your MySQL credentials
# Example values:
# DB_HOST=127.0.0.1
# DB_PORT=3306
# DB_NAME=jeevan_rakshak
# DB_USER=root
# DB_PASSWORD=your_mysql_password

# 5. Start frontend and backend together
npm run dev:full

# 6. Or run only frontend
npm run dev
```

Then open **http://localhost:5173** in your browser.

Backend API runs on **http://localhost:5000** by default and includes:

- `POST /api/auth/signup`
- `POST /api/auth/signin`
- `GET /api/health`

To bootstrap SQL manually, run the script in **`server/sql/init.sql`** in your MySQL client.

### Build for Production

```bash
npm run build
```

The optimized output will be in the `dist/` folder, ready to deploy on Vercel, Netlify, or any static host.

---

## 🎨 Customization

All text content is centralized in **`src/data/siteData.js`** — edit feature titles, descriptions, service cards, stats, and contact info there without touching component files.

Colors and fonts are defined in **`tailwind.config.js`** under the `brand` color palette.
# jeevan-rakshak
