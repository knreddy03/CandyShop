<<<<<<< HEAD
# CandyShop
=======
# 🍬 Candy Shop – Full-Stack E-Commerce Platform

A full-stack application designed to simulate a real-world e-commerce system, featuring a **FastAPI backend**, **MongoDB database**, and a modern **React-based frontend**.

This project demonstrates strong backend engineering skills, including **API design, data pipelines, geospatial queries, and authentication systems**, combined with a feature-rich frontend client.

---

## 🚀 Overview

Candy Shop is a complete end-to-end system that allows users to:

* Browse and search products
* Register and authenticate securely
* Upload and retrieve images
* Share and query location data
* Interact with a multi-screen frontend interface

---

## 🧠 System Architecture

```
              ┌────────────────────┐
              │   Frontend (UI)    │
              │  React / Expo App  │
              └─────────┬──────────┘
                        │ REST APIs
                        ▼
              ┌────────────────────┐
              │   FastAPI Backend  │
              │      (Python)      │
              └─────────┬──────────┘
                        │
        ┌───────────────┼────────────────┐
        ▼               ▼                ▼
 ┌────────────┐  ┌──────────────┐  ┌──────────────┐
 │   MongoDB  │  │ File Storage │  │ Geo Queries  │
 │ (Products) │  │  (Images)    │  │ (Locations)  │
 └────────────┘  └──────────────┘  └──────────────┘
```

---

## ✨ Key Features

### 🔹 Backend (FastAPI)

* RESTful API design (CRUD operations)
* Category and price-based filtering
* Secure user authentication (bcrypt hashing)
* Image upload and retrieval system
* Geospatial queries using MongoDB
* Custom database abstraction layer (`MongoManager`)

---

### 🔹 Data Engineering Component

* Bulk ingestion of product data from JSON files
* Automated category assignment
* Data transformation and normalization
* Script-driven pipeline (`load_mongo.py`)

---

### 🔹 Frontend (React / Expo)

* Multi-screen application architecture
* Authentication flow (login/register)
* Product browsing and search
* Image upload interface
* Location-based features
* Custom hooks and error boundaries

---

### 🔹 Advanced Features (Standout)

* 📍 **Geospatial Queries**

  * Find users within a radius using MongoDB GeoJSON

* 🖼️ **Media Handling**

  * Upload and serve images via API

* ⚙️ **Custom DB Layer**

  * Encapsulates MongoDB operations for scalability

* 📊 **Data Pipeline**

  * Converts raw datasets into structured database entries

---

## 📂 Project Structure

```
CandyShop/
│
├── app/                  # FastAPI backend
│   ├── api.py
│   ├── mongo_manager.py
│   ├── load_mongo.py
│   └── ...
│
├── frontend/             # React / Expo frontend
│   ├── src/
│   ├── assets/
│   └── ...
│
└── README.md             # Main documentation
```

---

## ⚙️ Setup Instructions

### 🔧 Backend

```bash id="d8p1qs"
cd app
pip install -r requirements.txt
mongod
python load_mongo.py
uvicorn api:app --reload
```

---

### 💻 Frontend

```bash id="p3x7nm"
cd frontend
npm install
npm start
```

---

## 🔌 API Documentation

Once the backend is running:

```id="n1v4sk"
http://127.0.0.1:8000/docs
```

Interactive Swagger UI provides full API exploration.

---

## 🛠️ Tech Stack

### Backend

* FastAPI
* MongoDB (PyMongo)
* Uvicorn + Gunicorn
* Passlib (bcrypt)

### Frontend

* React / React Native (Expo-style)
* JavaScript (ES6+)
* Custom Hooks

---

## 📌 Highlights

* Built a full-stack application with real-world system design concepts
* Implemented geospatial querying using MongoDB
* Designed a reusable database abstraction layer
* Developed a data ingestion pipeline for structured datasets
* Created a multi-screen frontend with modern React patterns

---

## 🔮 Future Improvements

* JWT-based authentication & authorization
* Docker containerization
* CI/CD pipeline integration
* Caching layer (Redis)
* Pagination and performance optimization

---

## 👨‍💻 Author

Backend-focused engineer with experience in building scalable APIs, data pipelines, and distributed systems using Python.

---
>>>>>>> ee227dd (Initial commit - CandyShop full-stack project)
