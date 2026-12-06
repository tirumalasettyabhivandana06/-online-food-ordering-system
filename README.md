 Online Food Ordering System

📌 Project Overview

The Online Food Ordering System is a web-based application designed to simplify the process of ordering food online. It provides a convenient platform where customers can browse food items, explore menus, view prices, add their favourite dishes to the cart, and place orders without visiting restaurants physically.

The system also allows administrators to manage food items, update menu details, monitor customer orders, and maintain order information.

The main aim of this project is to reduce manual work, save time, improve restaurant management, and provide customers with a smooth and user-friendly food-ordering experience.

---

🎯 Project Objectives

- To develop a simple and user-friendly food-ordering platform.
- To provide customers with an online food menu.
- To allow customers to select food items and add them to the cart.
- To simplify the process of placing and managing orders.
- To help administrators manage food items and customer orders.
- To reduce manual ordering activities.
- To improve efficiency and customer convenience.

---

✨ Key Features

1. Customer Module

- Customer registration and login.
- Browse available food items.
- View food descriptions and prices.
- Select food items.
- Add or remove items from the cart.
- Place food orders.
- View order details.

2. Admin Module

- Admin login.
- Add new food items.
- Update food information.
- Delete unavailable food items.
- View customer orders.
- Manage order status.

3. Food Menu Module

- Display different food categories.
- Show food names and prices.
- Display food images and descriptions.
- Allow customers to select their preferred dishes.

4. Shopping Cart Module

- Add food items to the cart.
- Update item quantities.
- Remove unwanted items.
- Calculate the total price.

5. Order Management Module

- Confirm customer orders.
- Generate order details.
- Maintain order information.
- Update order status.

---

🛠️ Technologies Used

Technology| Purpose
HTML| Structure of the website
CSS| Styling and layout
JavaScript| Interactive functionality
Backend| Depends on implementation
Database| Depends on implementation
GitHub| Source code management

---

🏗️ System Architecture

The Online Food Ordering System follows a basic three-layer architecture.

1. Presentation Layer: Provides the user interface for customers and administrators.
2. Application Layer: Handles food selection, cart operations, order processing, and administration.
3. Data Layer: Stores customer details, food information, cart details, and order records.

Architecture Diagram

flowchart TD
    A[Online Food Ordering System]
    A --> B[Customer]
    A --> C[Administrator]

    B --> D[Browse Food Menu]
    B --> E[Manage Cart]
    B --> F[Place Order]
    B --> G[View Orders]

    C --> H[Manage Food Items]
    C --> I[Manage Customer Orders]

    D --> J[Application Layer]
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J

    J --> K[(Database)]

---

📊 UML CLASS DIAGRAM

A class diagram represents the static structure of a system. It describes the classes, their attributes, methods, and relationships.

1. Main Class Diagram

classDiagram

class User {
  +int userId
  +String name
  +String email
  +String password
  +login()
  +logout()
}

class Customer {
  +String address
  +String phone
  +register()
  +browseFood()
  +placeOrder()
  +viewOrders()
}

class Admin {
  +addFood()
  +updateFood()
  +deleteFood()
  +manageOrders()
}

class FoodItem {
  +int foodId
  +String foodName
  +String description
  +double price
  +String category
  +displayFood()
  +updateDetails()
}

class Cart {
  +int cartId
  +double totalAmount
  +addItem()
  +removeItem()
  +calculateTotal()
  +clearCart()
}

class CartItem {
  +int quantity
  +double subtotal
  +updateQuantity()
  +calculateSubtotal()
}

class Order {
  +int orderId
  +String orderDate
  +double totalAmount
  +String orderStatus
  +placeOrder()
  +cancelOrder()
  +updateStatus()
}

class OrderItem {
  +int quantity
  +double price
  +calculateSubtotal()
}

class Payment {
  +int paymentId
  +double amount
  +String paymentMethod
  +String paymentStatus
  +processPayment()
  +verifyPayment()
}

User <|-- Customer
User <|-- Admin
Customer "1" --> "1" Cart
Cart "1" *-- "*" CartItem
CartItem "*" --> "1" FoodItem
Customer "1" --> "*" Order
Order "1" *-- "*" OrderItem
OrderItem "*" --> "1" FoodItem
Order "1" --> "0..1" Payment
Admin ..> FoodItem : manages
Admin ..> Order : manages

2. Explanation of Classes

User Class: Stores common user information such as user ID, name, email, and password. It provides login and logout functionality.

Customer Class: Represents customers who can browse food items, add products to the cart, and place orders.

Admin Class: Represents the administrator who manages food items and customer orders.

FoodItem Class: Stores food information such as food ID, name, description, category, and price.

Cart Class: Maintains the food items selected by a customer and calculates the total amount.

CartItem Class: Represents an individual food item inside the shopping cart along with its quantity and subtotal.

Order Class: Stores order information such as order ID, order date, total amount, and order status.

OrderItem Class: Stores the individual food items included in a particular order.

Payment Class: Maintains payment details such as payment ID, amount, payment method, and payment status.

---

🔄 System Workflow

The following steps explain how the system works:

1. Customer opens the Online Food Ordering System.
2. Customer registers or logs into the application.
3. Customer browses the available food menu.
4. Customer selects the required food items.
5. Selected items are added to the shopping cart.
6. Customer reviews the cart and total amount.
7. Customer confirms the order.
8. The system stores the order details.
9. Administrator views and manages customer orders.
10. Customer can check the order information.

Workflow Diagram

flowchart TD
    A([Start]) --> B[Open Website]
    B --> C{Login or Register}
    C -->|New User| D[Register Account]
    D --> E[Login]
    C -->|Existing User| E
    E --> F[Browse Food Menu]
    F --> G[Select Food Items]
    G --> H[Add Items to Cart]
    H --> I[Calculate Total]
    I --> J{Confirm Order?}
    J -->|No| F
    J -->|Yes| K[Place Order]
    K --> L[Save Order Details]
    L --> M[Admin Manages Order]
    M --> N[View Order Details]
    N --> O([End])

---

📁 Project Folder Structure

Online-Food-Ordering-System/
│
├── Documentation/
│   └── Project-Report.pdf
│
├── Presentation/
│   └── Project-Presentation.pptx
│
├── Source-Code/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── APIs/
│   └── API-Documentation.md
│
├── Diagrams/
│   ├── Class-Diagram.md
│   └── Workflow-Diagram.md
│
└── README.md

This is a suggested structure. Modify the filenames and folders according to your actual implementation.

---

🔐 Advantages

- Saves customers' time.
- Provides convenient food selection.
- Reduces manual ordering processes.
- Improves order management.
- Makes food information easily accessible.
- Provides a centralized platform for managing orders.

---

🚀 Future Enhancements

- Online payment gateway integration.
- Real-time order tracking.
- Food delivery tracking.
- Customer feedback and rating system.
- Discount coupons and promotional offers.
- Mobile application development.
- AI-based food recommendations.

---

🧪 Testing

The following testing activities can be performed:

- Login Testing: Verify customer and admin login functionality.
- Registration Testing: Check whether customer details are validated.
- Menu Testing: Verify food items and prices.
- Cart Testing: Check adding, removing, and updating food quantities.
- Order Testing: Verify order placement and order details.
- Admin Testing: Check food and order management functionality.

---

👥 Project Team

Project Title: Online Food Ordering System

Subject: Software Engineering – Project-Based Learning (PBL)

Team Members:

1. T. Abhivandana
2. T. Polamma
3. Sri Ramula Prasanthi
4. T. Guna Srinidhi

---

📌 Conclusion

The Online Food Ordering System provides a digital solution for simplifying food ordering and restaurant management. It enables customers to browse menus, select food items, and place orders conveniently. It also helps administrators manage food details and customer orders efficiently.

This project demonstrates the practical application of Software Engineering concepts, including object-oriented design, UML diagrams, system architecture, workflow modeling, and software testing.

---

📜 License

This project is developed for academic purposes as part of the Software Engineering Project-Based Learning (PBL) activity.
