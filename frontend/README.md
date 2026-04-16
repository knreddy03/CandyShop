# 📱 Candy Shop Frontend (Client Application)

A feature-rich **client application** built to interact with a FastAPI backend, providing a seamless user experience for browsing products, authentication, image uploads, and location-based features.

This project demonstrates **modern frontend engineering practices**, including component-based architecture, custom hooks, error boundaries, and full-stack API integration.

---

## 🚀 Overview

The frontend serves as the user-facing layer of the Candy Shop platform, enabling users to:

* Browse and search candy products
* Register and log in securely
* Upload images
* Share and utilize location data
* Interact with multiple application screens

---

## 🧠 Architecture

```
           ┌────────────────────┐
           │   Frontend (UI)    │
           │  React / Expo App  │
           └─────────┬──────────┘
                     │ API Calls
                     ▼
           ┌────────────────────┐
           │   FastAPI Backend  │
           └─────────┬──────────┘
                     ▼
               ┌───────────┐
               │ MongoDB   │
               └───────────┘
```

---

## ✨ Key Features

### 🔐 Authentication Flow

* User Registration & Login screens
* Integrated with backend authentication APIs
* Form handling and validation

---

### 🛍️ Product Browsing & Search

* Home page displaying products
* Dedicated search experience
* Category and query-based filtering

---

### 📍 Location-Based Features (Advanced)

* Capture user location
* Compute distances using **Haversine formula**
* Integrated with backend geospatial APIs

---

### 🖼️ Image Upload System

* Upload images directly from the app
* Permission handling using custom hooks
* Backend integration for storage and retrieval

---

### ⚛️ Modern React Patterns

#### 🔹 Component-Based Architecture

* Modular screen-based structure
* Reusable UI components

#### 🔹 Custom Hooks

* `useImagePermissions` → Handles device permissions
* `useLoading` → Centralized loading state management

#### 🔹 Error Handling

* Global error boundary using `ErrorBoundary`
* Prevents full app crashes

---

### 💬 Multi-Screen Experience

The application includes multiple functional screens:

* `HomePage` → Product listing
* `SearchingPage` → Search functionality
* `LoginPage` / `RegistrationPage` → Auth flow
* `ImageUpload` → Media handling
* `LocationScreen` → Location features
* `ChatScreen` → Interactive UI (extensible feature)

---

## 📂 Project Structure

```id="x7lp2p"
frontend/
│
├── assets/                # Static assets (icons, splash screens)
│
├── src/
│   ├── screens/          # Application screens
│   │   ├── HomePage.jsx
│   │   ├── LoginPage.jsx
│   │   ├── RegistrationPage.jsx
│   │   ├── SearchingPage.jsx
│   │   ├── ImageUpload.jsx
│   │   ├── LocationScreen.jsx
│   │   ├── ChatScreen.jsx
│   │   └── ErrorBoundary.js
│   │
│   ├── hooks/ (implicit)
│   │   ├── useImagePermissions.js
│   │   └── useLoading.js
│   │
│   └── utils/
│       └── haversineDistance.js
│
├── App.jsx               # Root component
├── index.html            # Entry point (if web)
├── app.json              # App configuration
├── package.json          # Dependencies
└── README.md
```

---

## 🔌 Backend Integration

The frontend communicates with a FastAPI backend to:

* Fetch product data
* Authenticate users
* Upload and retrieve images
* Store and query user locations

This demonstrates a **fully integrated full-stack system**.

---

## ⚙️ Installation & Setup

### 1. Navigate to frontend

```bash id="kz8f3l"
cd frontend
```

### 2. Install dependencies

```bash id="b3h1ks"
npm install
```

### 3. Start application

```bash id="u9xw1p"
npm start
```

---

## 🛠️ Tech Stack

* **Frontend Framework:** React / React Native (Expo-style structure)
* **State Management:** React Hooks
* **API Communication:** Fetch / REST APIs
* **Styling:** CSS
* **Utilities:** Custom JS functions (Haversine distance)

---

## 📌 Highlights

* Built a multi-screen client application with real-world features
* Integrated seamlessly with backend APIs
* Implemented geolocation-based logic on the client side
* Designed reusable hooks for cleaner state and permission handling
* Applied error boundaries for improved application stability

---

## 🔮 Future Improvements

* Add global state management (Redux / Context API)
* Implement real-time chat using WebSockets
* Enhance UI/UX with component libraries
* Add caching and performance optimizations

---

## 👨‍💻 Author

Full-stack developer focused on building scalable backend systems and modern frontend applications.

---
