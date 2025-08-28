# 🛍️ Store API

A fully functional RESTful API for an e-commerce store built using **Node.js**, **Express**, and **MongoDB**.

This project includes advanced features like filtering, sorting, pagination, and field selection — all commonly required in production-grade APIs.

---

## 🚀 Features

- Get all products
- Search by name using **regex**
- Filter by:
  - **Company**
  - **Featured** products
  - **Price** and **Rating** (numeric filters)
- Sort results by any field
- Select specific fields in the response
- Pagination with `page` and `limit` query params
- Centralized error handling
- MongoDB connection using **Mongoose**
- Data seeding via JSON

---

## 🛠️ Tech Stack

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- dotenv
- express-async-errors
- Postman (for API testing)

---

## 📁 Folder Structure
── controllers/
│ └── products.js
├── db/
│ └── connect.js
├── middleware/
│ ├── error-handler.js
│ └── not-found.js
├── models/
│ └── product.js
├── routes/
│ └── products.js
├── products.json
├── populate.js
├── app.js
└── .env


---

## 🔧 Setup & Installation

1. **Clone the repository**

```bash
git clone https://github.com/your-username/store-api.git
cd store-api

2. Install dependencies
npm install

3. Create a .env file
MONGO_URI=your_mongodb_connection_string
PORT=3000

Seed the database (optional)
node populate.js


4. Start the server
npm start

🔎 Sample API Endpoints
GET /api/v1/products
GET /api/v1/products?name=chair
GET /api/v1/products?company=ikea
GET /api/v1/products?featured=true
GET /api/v1/products?sort=price
GET /api/v1/products?fields=name,price
GET /api/v1/products?numericFilters=price>30,rating>=4
GET /api/v1/products?page=2&limit=5

📌 To Do Next
Add authentication (JWT)
Integrate with frontend (React or Next.js)
Add cart, orders, and user models

🙌 Acknowledgements

This project was inspired by learning backend development with Node.js and exploring real-world API features. Huge thanks to the community and docs.

📫 Connect with me
https://www.linkedin.com/in/muhammadte26/
https://github.com/tehami326
