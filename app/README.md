# 🍬 Candy Store Backend API

A production-oriented **FastAPI backend system** for a full-stack e-commerce application that manages candy products, user authentication, geolocation tracking, and media handling using MongoDB.

This project demonstrates real-world backend engineering concepts including **REST API design, data ingestion pipelines, geospatial queries, and database abstraction layers**.

---

## 🚀 Overview

This backend powers a candy store application by providing APIs for:

* Product catalog management
* Category-based filtering and search
* User authentication (register/login)
* Image upload and retrieval
* User geolocation tracking
* Bulk data ingestion into MongoDB

---

## 🧠 Architecture

```
                ┌──────────────┐
                │ Frontend App │
                └──────┬───────┘
                       │ HTTP Requests
                       ▼
                ┌──────────────┐
                │   FastAPI    │
                │   (api.py)   │
                └──────┬───────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
 ┌───────────┐  ┌────────────┐  ┌────────────┐
 │ MongoDB   │  │ Image Store│  │ Location DB│
 │ (Candies) │  │(Filesystem)│  │ (GeoJSON)  │
 └───────────┘  └────────────┘  └────────────┘
```

---

## ✨ Key Features

### 🔹 RESTful API System

* Full CRUD operations for candies
* Category-based filtering
* Price range queries
* ID-based lookup

### 🔹 Data Ingestion Pipeline

* Bulk loading of product data from JSON files
* Automatic category assignment
* Transformation and normalization of raw data
* Script: `load_mongo.py`

### 🔹 Authentication System

* User registration and login
* Secure password hashing using `bcrypt`
* Email-based user lookup

### 🔹 Geolocation Tracking (Advanced)

* Store user locations using GeoJSON
* Query users within a radius
* Uses MongoDB geospatial indexing

### 🔹 Image Upload & Retrieval

* Upload images via API
* Store metadata in MongoDB
* Serve images from filesystem

### 🔹 Custom Database Abstraction Layer

* `MongoManager` class handles:

  * CRUD operations
  * Authentication logic
  * Geospatial queries
  * Image storage
* Promotes reusable and clean DB interactions

---

## 📂 Project Structure

```
app/
│
├── api.py                # FastAPI application (main entry point)
├── mongo_manager.py      # MongoDB abstraction layer
├── load_mongo.py         # Data ingestion pipeline
├── fix_categories.py     # Data preprocessing script
├── gunicorn_conf.py      # Production server configuration
├── category_data/        # Raw product datasets
└── requirements.txt      # Dependencies
```

---

## 📊 Data Pipeline

The system includes a **custom ingestion pipeline** that:

1. Reads structured JSON files from `category_data/`
2. Extracts product data
3. Assigns categories dynamically
4. Inserts data into MongoDB collections:

   * `candies`
   * `categories`

Run:

```bash
python load_mongo.py
```

---

## 🔌 API Endpoints

### 🛍️ Products

* `GET /candies` → List all candies
* `GET /candies/id/{id}` → Get candy by ID
* `GET /candies/category/{category}` → Filter by category
* `GET /candies/price?min_price=&max_price=` → Price filter
* `POST /candies` → Add new candy
* `PUT /candies/{id}` → Update candy
* `DELETE /candies/{id}` → Delete candy

### 📦 Categories

* `GET /categories` → List all categories

### 👤 Users

* `POST /register` → Register user
* `POST /login` → Login user
* `GET /users` → Get all users
* `GET /user/{email}` → Get user details

### 📍 Location (Geospatial)

* `POST /post-location` → Save user location
* `GET /location/{email}` → Get user location
* `GET /locations/within-radius` → Radius-based query

### 🖼️ Images

* `POST /upload-image` → Upload image
* `GET /images/{image_id}` → Fetch image
* `GET /images` → List all images

---

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone <your-repo-url>
cd app
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Start MongoDB

Make sure MongoDB is running locally:

```bash
mongod
```

### 4. Load Data

```bash
python load_mongo.py
```

### 5. Run Server

```bash
uvicorn api:app --reload
```

Visit:

```
http://127.0.0.1:8000/docs
```

---

## 🚀 Production Setup

Using Gunicorn:

```bash
gunicorn -c gunicorn_conf.py api:app
```

---

## 🛠️ Tech Stack

* **Backend Framework:** FastAPI
* **Database:** MongoDB
* **ORM/Driver:** PyMongo
* **Authentication:** bcrypt (passlib)
* **Server:** Uvicorn + Gunicorn
* **Image Processing:** Pillow
* **Data Handling:** JSON, Python scripts

---

## 📌 Highlights

* Designed a modular backend with reusable database abstraction
* Implemented geospatial querying using MongoDB
* Built a data ingestion pipeline for structured datasets
* Developed production-ready APIs with authentication and media handling

---

## 🔮 Future Improvements

* Add JWT-based authentication
* Introduce pagination & caching
* Dockerize the application
* Add CI/CD pipeline
* Improve API validation and error handling

---

## 📄 License

This project is licensed under the Apache 2.0 License.

---

## 👨‍💻 Author

Backend Engineer focused on building scalable APIs, data pipelines, and distributed systems using Python.

---
