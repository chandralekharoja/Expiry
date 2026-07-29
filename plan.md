# Smart Expiry Tracker - Project Plan

## Project Overview

Smart Expiry Tracker is a web application that helps users manage household supermarket products, track expiry dates, maintain product stock status, and receive notifications before products expire.

The application allows users to store product details using expiry dates or shelf life information. It automatically calculates expiry dates based on shelf life and helps users maintain a smart shopping list based on expired and out-of-stock products.

---

# Supported Product Categories

## Food Products

- Rice
- Flour
- Sugar
- Salt
- Spices
- Masala Products
- Pickles
- Snacks
- Biscuits
- Instant Foods
- Sauces
- Jam
- Honey
- Cooking Oil
- Ghee

## Dairy Products

- Milk Products
- Cheese
- Butter
- Paneer
- Milk Powder
- Other Packaged Dairy Items

## Frozen Products

- Frozen Meat
- Frozen Seafood
- Frozen Snacks
- Other Frozen Items

## Medicine Products

- Tablets
- Capsules
- Syrups
- Vitamins
- Supplements
- First Aid Products

## Personal Care Products

- Shampoo
- Soap
- Toothpaste
- Face Care Products
- Hair Care Products
- Cosmetics

## Cleaning Products

- Detergents
- Dish Wash Products
- Floor Cleaners
- Toilet Cleaners
- Disinfectants

## Pet Products

- Pet Food
- Pet Treats
- Pet Medicines
- Pet Care Products

## Home Consumable Products

- Water Filter
- Refrigerator Consumables
- Batteries
- Other Home Maintenance Items

---

# Core Features

## User Management

- User Registration
- User Login
- JWT Authentication
- User Profile Management

---

# Product Management

## Add Product

Users can add products with:

- Product Name
- Quantity
- Unit
- Package Size
- Package Unit
- Manufacture Date
- Expiry Date
- Shelf Life
- Shelf Life Unit
- Product Category

---

## Expiry Date Management

The system supports:

- Manual expiry date entry
- Automatic expiry date calculation using shelf life
- Automatic shelf life calculation using manufacture date and expiry date
- Validation for required fields

---

# Product Operations

Users can:

- View all products
- Search products
- Filter products by category
- Edit product details
- Delete products
- Track product availability

---

# Stock Management

Features:

- Mark products as stock out
- Maintain available and unavailable product status
- Move stock-out products into shopping list

---

# Expiry Management

The system will:

- Identify expired products
- Identify products nearing expiry
- Display expiry alerts
- Add expired products to shopping planning

---

# Shopping Planner

Features:

- Automatic shopping list generation
- Add stock-out products
- Add expiry-based products
- Mark products as purchased
- Remove purchased items
- Manage shopping status

---

# Notification System

## Browser Notification

- Notify users about upcoming expiry products
- Send expiry reminders through browser notifications

## Mobile Notification

- Support push notifications using notification services
- Notify users even when application is not open

---

# Dashboard

Dashboard contains:

- Total Products
- Available Products
- Stock Out Products
- Expiring Products
- Expired Products
- Shopping List Count

---

# Technology Stack

## Frontend

- React.js
- Vite
- React Router
- Axios
- CSS / Bootstrap

## Backend

- Node.js
- Express.js
- JWT Authentication
- REST API

## Database

- MongoDB
- Mongoose

## Notification

- Browser Notification API
- Firebase Cloud Messaging (Future Enhancement)

---

# Project Development Plan

## Day 1 - Backend Development

Tasks:

- Setup Node.js and Express project
- Configure MongoDB connection
- Create user authentication
- Create product schema
- Create product APIs
- Implement CRUD operations
- Implement expiry calculation logic

---

## Day 2 - Frontend Development

Tasks:

- Setup React application
- Create authentication pages
- Create dashboard
- Create product management pages
- Create add/edit product forms
- Connect frontend with backend APIs
- Implement product listing and filtering

---

## Day 3 - Advanced Features and Testing

Tasks:

- Implement stock management
- Create shopping planner
- Add expiry detection
- Add browser notifications
- Improve UI design
- Perform testing
- Deploy application

---

# Project Folder Structure
