# 💼 Job Cards — React Job Listing UI

A sleek, modern **job listing cards** interface built with **React** and **Vite**. Browse job openings from top tech companies like Google, Amazon, Meta, Apple, and more — all rendered as beautiful, responsive cards.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## ✨ Features

- 🏢 **Company Logos** — Dynamic brand logos fetched via Clearbit API
- 🏷️ **Job Tags** — Visual tags for job type (Full Time / Part Time) and level (Junior / Mid / Senior)
- 💰 **Salary Display** — Hourly pay rates shown at a glance
- 📍 **Location Info** — City-based job locations across India
- 🔖 **Save Jobs** — Bookmark button with Lucide icons
- 📱 **Responsive Layout** — Flexbox-based card grid that wraps naturally

---

## 🖼️ Preview

| Feature | Description |
|---------|-------------|
| **Cards Grid** | Clean dark-themed layout with white cards |
| **Company Branding** | Circular logos from Amazon, Google, Meta, Apple, Netflix, Microsoft, Adobe, Tesla, Uber, Airbnb |
| **Interactive Buttons** | "Apply Now" and "Save" actions on each card |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/Codewithpriyam/cards-project.git

# Navigate to the project
cd cards-project

# Install dependencies
npm install

# Start the development server
npm run dev
```

The app will be running at `http://localhost:5173`

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **React 19** | UI library for component-based architecture |
| **Vite 8** | Lightning-fast build tool & dev server |
| **Lucide React** | Beautiful icon library (Bookmark icon) |
| **Vanilla CSS** | Custom styling with Flexbox layout |

---

## 📁 Project Structure

```
cards-project/
├── public/
│   ├── favicon.svg
│   └── icons.svg
├── src/
│   ├── assets/
│   │   └── hero.png
│   ├── components/
│   │   └── Card.jsx          # Reusable job card component
│   ├── App.jsx                # Main app with job data
│   ├── App.css
│   ├── index.css              # Global styles & card styling
│   └── main.jsx               # Entry point
├── index.html
├── package.json
└── vite.config.js
```

---

## 🧩 Key Concepts Demonstrated

- ⚛️ **React Components** — Reusable `Card` component with props
- 📦 **Props & Data Mapping** — Rendering dynamic lists with `.map()`
- 🎨 **CSS Flexbox** — Responsive card grid layout
- 🖼️ **External APIs** — Clearbit logo API for brand images

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙌 Author

**Priyam Singh**  
GitHub: [@Codewithpriyam](https://github.com/Codewithpriyam)

---

> ⭐ If you found this project helpful, give it a star on GitHub!
