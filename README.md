# GymShop - E-Commerce Gym Equipment Store

## Overview

GymShop is a simple **ASP.NET Core MVC** web application that provides an online shopping platform for gym equipment and supplements. The application features **product browsing**, **shopping cart management**, and **order processing**.

---

## Screenshots

<img width="956" height="611" alt="GymShop" src="https://github.com/user-attachments/assets/7987fc23-9456-443b-a4ce-0db4667b7ad3" />

<img width="956" height="552" alt="GymShop2" src="https://github.com/user-attachments/assets/58c597d9-8be0-4611-a55d-615d4a8c5efe" />

---

## Features

- **Product Catalog**: Browse a variety of gym equipment and supplements  
- **Shopping Cart**: Add/remove products with session-based persistence  
- **Inventory Management**: Real-time stock tracking and updates  
- **Purchase Processing**: Finalize orders with automatic inventory deduction  
- **Responsive Design**: Bootstrap-based UI with a clean layout

---

## Tech Stack

- **Framework**: ASP.NET Core 8.0  
- **Database**: SQL Server (LocalDB)  
- **ORM**: Entity Framework Core 9.0.5  
- **Frontend**: Razor Views, Bootstrap, jQuery  
- **Session Management**: ASP.NET Core Session State

---

## Project Structure
```
GymShop/
├── Controllers/ # MVC Controllers (ProductController, CartController)
├── Models/ # Data models (Product, ErrorViewModel)
├── Data/ # Database context (ProductContext)
├── Repositories/ # Business logic (ProductManager)
├── Migrations/ # EF Core database migrations
├── Views/ # Razor views for UI
├── wwwroot/ # Static files (CSS, JS, libraries)
└── Properties/ # Configuration files
```

---

## Database

The application uses **SQL Server LocalDB** with pre-seeded products, including:

- Whey Protein  
- Yoga Mat  
- Dumbbell Set  
- Resistance Bands  
- Kettlebell 16kg  
- Foam Roller  
- Jump Rope  
- Creatine Monohydrate  

---

## Key Components

- **ProductContext**: Entity Framework DbContext for data access  
- **ProductManager**: Business logic for product operations  
- **ProductController**: Handles product listing  
- **CartController**: Manages shopping cart operations  

