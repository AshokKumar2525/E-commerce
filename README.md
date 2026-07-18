# 🛒 Friends Cart – E-commerce Application 

Friends Cart is a full-stack e-commerce web application designed to provide a smooth and secure online shopping experience. The project focuses on core e-commerce functionalities such as product management, cart operations, coupon handling, and user feedback, along with secure authentication and optimized database interactions.

---
## 🚀 Live Demo
👉 https://friendscart.onrender.com/ 

## ✨ Features

- 📦 **Product Catalog**
  - Browse and view available products with details
- 🛍️ **Cart Management**
  - Add, remove, and update products in the shopping cart
- 🎟️ **Coupon System**
  - Apply discount coupons with validation logic
- ⭐ **User Reviews & Ratings**
  - Users can review products and give ratings
- 🔐 **User Authentication**
  - Secure login and registration system
- ⚡ **Optimized Database Operations**
  - Efficient data handling and queries for better performance

---

## 🛠️ Tech Stack

**Backend**
- Node.js  
- Express.js  
- MongoDB  

**Frontend**
- EJS
- HTML  
- CSS  
- JavaScript  

---

## 📂 Project Structure (High Level)

Friends-Cart/                                                                   
│                                                                   
├── backend/                                                                   
│ ├── routes/                                                                   
│ ├── controllers/                                                                   
│ ├── models/                                                                   
│ └── config/                                                                   
│                                                                   
├── frontend/                                                                   
│ ├── css/                                                                   
│ ├── js/                                                                   
│ └── index.html                                                                   
│                                                                   
├── package.json                                                                   
└── README.md                                                                   
                                                                   

---

## 🚀 Getting Started

### Prerequisites
- Node.js
- npm
- MongoDB

### Installation
1. Clone the repository
   ```bash
   git clone https://github.com/AshokKumar2525/E-commerce.git
   ```
2. Navigate to the project folder
   ```bash
   cd friends-cart
   ```
3. Install dependencies
   ```bash
   npm install
   ```
4. Create a `.env` file with the required values
   ```env
   MONGODB_URI=your-mongodb-uri
   SESSION_SECRET=your-session-secret
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASS=your-email-password-or-app-password
   ```
   If you are using Gmail, use an app password rather than your normal Gmail password.

5. Start the server
   ```bash
   npm start
   ```

### Email configuration
The application supports both Gmail and generic SMTP settings.

- For Gmail, set:
  ```env
  EMAIL_USER=your-email@gmail.com
  EMAIL_PASS=your-gmail-app-password
  ```
- For generic SMTP, set:
  ```env
  SMTP_HOST=smtp.example.com
  SMTP_PORT=587
  SMTP_SECURE=false
  SMTP_USER=your-smtp-user
  SMTP_PASS=your-smtp-password
  ```

> If you are using Gmail, make sure the account is configured with an app password and SMTP access is enabled.

🎯 Project Purpose
This project was built to strengthen full-stack development skills by implementing real-world e-commerce features such as authentication, cart logic, coupon validation, and user-generated reviews.

🔮 Future Enhancements
Payment gateway integration

Order history and tracking
Improved UI/UX design

Wishlist functionality

👨‍💻 Author: 
Shaik Mahammad Sajid
