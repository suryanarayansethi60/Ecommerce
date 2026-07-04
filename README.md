# 🚀 AI-Powered E-Commerce Website (MERN Stack)

A fully functional, AI-powered E-Commerce application built using the **MERN Stack** (MongoDB, Express.js, React.js, Node.js). This project features a built-in AI Voice Assistant for hands-free navigation, a secure Razorpay payment gateway, Google Authentication, and a comprehensive Admin Panel to manage products and track orders.

---

## ✨ Key Features

### 🛍️ User Features
* **AI Voice Assistant:** Navigate the website using voice commands (e.g., "Open collection page", "Open cart").
* **Authentication:** Secure Login/Signup using Email & Password (JWT + bcryptjs) and **Google OAuth** via Firebase.
* **Product Catalog:** View products, image galleries, and select product sizes.
* **Search & Filters:** Real-time search and filter products by Category (Men, Women, Kids) and Sub-category (Topwear, Bottomwear, Winterwear).
* **Cart Management:** Add to cart, adjust quantities, view subtotal, shipping fees, and delete items.
* **Seamless Checkout:** Place orders and make payments securely using **Razorpay**.
* **Order Tracking:** Users can view their order history and current delivery status.

### 🛡️ Admin Features
* **Admin Dashboard:** Overview of total products and total orders.
* **Add Products:** Upload multiple product images, set names, descriptions, categories, sizes, and prices.
* **List & Delete:** View all listed items and remove discontinued products.
* **Order Management:** Track customer orders and update their statuses (e.g., Order Placed, Packing, Shipped, Out for Delivery).

---

## 💻 Tech Stack

**Frontend:**
* React.js (Bootstrapped with Vite)
* Tailwind CSS (Styling & Responsiveness)
* React Router DOM (Navigation)
* Context API (State Management)
* React Icons

**Backend:**
* Node.js & Express.js
* MongoDB Atlas & Mongoose
* JSON Web Tokens (JWT) & Cookie Parser (Authentication)
* bcryptjs (Password Hashing)

**Services & Tools:**
* **Razorpay API:** Payment Gateway integration
* **Firebase:** Google Authentication
* **Cloudinary & Multer:** Image storage and upload handling

---

## 📂 Project Structure

The repository is divided into three main directories:

* `/frontend` - Contains the React code for the customer-facing application.
* `/backend` - Contains the Node.js/Express server and MongoDB models/controllers.
* `/admin` - Contains the React code for the Admin Dashboard.

---

## ⚙️ Installation & Setup

### Prerequisites
* Node.js installed on your machine
* MongoDB Atlas account (or local MongoDB)
* Cloudinary Account
* Razorpay Account
* Firebase Account (for Google Auth)
