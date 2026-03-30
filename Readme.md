# 🛒 E-Commerce Product Catalog API

## 📌 Overview

This project implements an advanced **E-commerce Product Catalog API** using **Node.js, Express, and MongoDB (Mongoose)**.
It demonstrates nested schemas, aggregation pipelines, indexing, and stock management.

---

## 🚀 Features

* ✅ Nested Schemas (Variants & Reviews)
* ✅ Product Creation API
* ✅ Add Reviews to Products
* ✅ Aggregation (Ratings & Stock Summary)
* ✅ MongoDB Indexing for Performance
* ✅ Stock Management Utility
* ✅ REST API Architecture

---

## 🏗️ Project Structure

```
├── config/
│   └── db.js
├── controllers/
│   └── productController.js
├── models/
│   └── Product.js
├── routes/
│   └── productRoutes.js
├── utils/
│   └── stockManager.js
├── server.js
├── .env
├── package.json
└── readme.md
```

---

## ⚙️ Installation & Setup

### 1. Clone Repository

```
git clone <your-repo-link>
cd project-folder
```

### 2. Install Dependencies

```
npm install
```

### 3. Setup Environment Variables

Create `.env` file:

```
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/ecommerce_db?retryWrites=true&w=majority
PORT=3000
```

---

## ▶️ Run Server

```
node server.js
```

Server will run on:

```
http://localhost:3000
```

---

## 📡 API Endpoints

### ➤ Create Product

```
POST /api/products
```

### ➤ Add Review

```
POST /api/products/:id/review
```

### ➤ Get Product Stats (Aggregation)

```
GET /api/products/stats
```

### ➤ Get Stock Summary

```
GET /api/products/stock
```

---

## 📊 Sample Data

```json
{
  "name": "Premium Headphones",
  "category": "Electronics",
  "price": 199.99,
  "variants": [
    {
      "size": "Standard",
      "color": "Black",
      "stock": 15
    }
  ],
  "reviews": [
    {
      "user": "User1",
      "rating": 5,
      "comment": "Excellent sound quality"
    }
  ]
}
```

---

## 🔍 Aggregation Features

### 1. Product Stats

* Average Rating
* Total Reviews

### 2. Stock Summary

* Total Stock per Product

---

## ⚡ Technologies Used

* Node.js
* Express.js
* MongoDB Atlas
* Mongoose
* dotenv

---

## 🔐 Security Considerations

* Environment variables used for sensitive data
* MongoDB Atlas IP Whitelisting
* Input validation recommended for production

---

## 🚀 Deployment

You can deploy this project using:

* Render
* Railway
* Vercel (Backend via serverless)

---

## 🧠 Learning Outcomes

* Schema Design using Mongoose
* Aggregation Pipelines
* REST API Development
* Database Indexing
* Backend Deployment


---

## 📜 License

This project is for educational purposes.
