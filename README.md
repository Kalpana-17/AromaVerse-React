# ☕️ AromaVerse - where every Blend tells a Story

AromaVerse is a coffee shop e-commerce website built with **React** and **Vite**. It was created as a **solo project submission for [Chingu](https://chingu.io/)**, and it shows my understanding of building a multi-page, component-based frontend with modern tooling.

The project implements core features commonly seen in e-commerce websites: a home page, login and registration, a store, a cart with billing, and a contact page. It helped me practice how real businesses structure these flows on the frontend.

## 🛠️ Tech Stack

- **React 19**: component-based UI
- **Vite**: fast development server and optimized production builds
- **React Router**: client-side routing between pages
- **Bootstrap 5**: responsive layout and styling
- **html2pdf.js**: generates the downloadable invoice
- **Browser Local Storage**: stores user data (no backend)
- **Vercel**: hosting and automatic deployments

## 🚀 Features

The website has the following pages:

- 🏠 **Home**: A quick glimpse into the website and the world of coffee.
- ☕ **AV's Coffee Store**: Showcases coffees and croissants, with space for customization on order.
- 📩 **Contact Us**: Provides contact details and a form for queries.
- 🔐 **Login / Register**: User authentication and registration handled via browser local storage (no backend integration).
- 🛒 **Cart**: Displays selected items with a bill summary and a "Proceed to Pay" feature that leads to the order page, which generates a mock invoice to download after a successful order placement.

## 🎯 Goals of this project

- To build a responsive, user-friendly website using React, Vite, and Bootstrap.
- To practice component-based architecture, with reusable components and separate pages.
- To implement multi-page navigation with React Router.
- To create an engaging coffee store experience with a variety of coffees and croissants.
- To provide customization options so users can personalize their coffee choices.
- To implement basic user authentication (login/register) using browser local storage.
- To integrate a cart and billing system with a mock invoice generation feature.
- To deploy the finished project with a continuous deployment workflow (GitHub → Vercel).

## 🌐 Live Demo

[https://aroma-verse-react.vercel.app](https://aroma-verse-react.vercel.app/)

## ⚡ Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- npm (comes with Node.js)

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Kalpana-17/AromaVerse-React.git
   ```
2. Go into the project folder:
   ```bash
   cd AromaVerse-React
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
5. Open the local URL shown in the terminal (usually `http://localhost:5173`).

### Build for Production

```bash
npm run build
npm run preview
```

The production files are generated in the `dist` folder.

## ☁️ Deploy on Vercel

1. Push your project to a GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Vercel auto-detects Vite. Confirm these settings:
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Click **Deploy**. Every push to `main` will redeploy automatically.

> Make sure `base` in `vite.config.js` is set to `'/'` when deploying to Vercel.

## 📸 Screenshots

<img width="958" height="538" alt="Screenshot 2026-12-08 133511" src="https://github.com/user-attachments/assets/52964246-948c-4351-8c15-2bb9eedccbdd" />

## 👩‍💻 Author

**Kalpana** - [GitHub](https://github.com/Kalpana-17)
