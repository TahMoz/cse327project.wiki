**Project:** Online Shopping Store

**Team Members:** [Fk,SSD,MM,TM,AA]

**Tools:** Sphinx, MkDocs, Swagger

**Standards:** PEP 8 (code style), PEP 257 (docstrings)

# 1. Introduction : 
## 1.1 Purpose
This document defines the software design for an online shopping platform. It describes the system’s components, architecture, class design, and database structure, guiding developers and reviewers throughout the implementation lifecycle.

## 1.2 Scope
Covers user registration/login, product browsing, cart functionality, order placement, and admin operations (product management, order viewing). Focuses on web-based client and server using Python (Django) and MySQL.
## 1.3 Audience
* Developers

* Testers

* Project Managers

* Instructors/Evaluators

## 1.4 Document Conventions

* Code uses Python 3.x

* **Class names:** PascalCase

* **Methods:** snake_case()

* **Database fields:** snake_case

* **Types:** int, str, float, bool

* Diagrams follow UML standards

# 2. System Overview

The Online Shopping Store allows users to register, log in, browse and filter products, add them to a cart, and place orders. Admin users manage products and view customer orders.

## 2.1 System Block Diagram


# 3. Architecture Design

## 3.1 Architecture Style

* Client-Server Model

* MVC (Model-View-Controller) Backend Structure

## 3.2 Technologies Used

* **Frontend:** HTML5, CSS3, JavaScript

* **Backend:** Python (Flask)

* **Database:** MySQL

* **API Documentation:** Swagger

* **Security:** JWT, bcrypt

* **Documentation:** MkDocs, Sphinx

## 3.3 Component Interaction Diagram



# 4. Description of Design Components

## 4.1 Server-Side (Flask )

* RESTful API

* Handles auth, business logic, cart/order flow

## 4.2 Client-Side (Web)
* HTML/CSS/JS

* UI for browsing products, cart, checkout

## 4.3 Third-Party Services

* JWT for user sessions

* bcrypt for password hashing

* Swagger for API exploration

* MySQL for relational data storage

# 5. High-Level Component Design

* Component Dependencies
* Frontend depends on Flask API for data

* Flask API depends on MySQL for data storage

* Auth components depend on JWT and bcrypt

# 6. Class Diagrams

## 6.1 UML Diagram
<img width="1100" height="850" alt="Untitled (7)" src="https://github.com/user-attachments/assets/98e298ab-320f-4946-8ed9-cd0cd46f676a" />

## 7. Detailed Class Descriptions

---

### Class: `User`

- **Purpose:** Represents system users (customers or admins)

### Attributes
<html>
<body>
<!--StartFragment-->
Name | Type | Purpose
-- | -- | --
id | int | Primary Key
name | string | Full name
email | string | Unique login credential
password | string | Hashed password
role | string | 'user' or 'admin'


<!-- notionvc: 444b8db7-c0ad-453d-b384-f2de8fc5aabf --><!--EndFragment-->
</body>
</html>
Methods
<html>
<body>
<!--StartFragment-->
Name | Params | Purpose
-- | -- | --
register | name, email, password | Creates new user
login | email, password | Authenticates user


<!-- notionvc: 028b3a70-8a33-4803-bcd9-beed569b494c --><!--EndFragment-->
</body>
</html>
---

### Class: `Product`

- **Purpose:** Products available in the store

### Attributes
<html>
<body>
<!--StartFragment-->
Name | Type | Purpose
-- | -- | --
id | int | Primary Key
name | string | Product title
price | float | Cost per unit
stock | int | Available quantity
description | string | Textual details


<!-- notionvc: 8d4ee0ec-9654-4d6e-a486-6080a91c2018 --><!--EndFragment-->
</body>
</html>
Methods
<html>
<body>
<!--StartFragment-->
Name | Params | Purpose
-- | -- | --
add_product | name, price, stock, desc | Adds product to database
update_product | id, name, price, stock, desc | Updates product info


<!-- notionvc: edeb8165-a7e2-4d25-82ba-b8615a503d58 --><!--EndFragment-->
</body>
</html>
---

### Class: `CartItem`

- **Purpose:** Temporarily stores user’s selected items

### Attributes
<html>
<body>
<!--StartFragment-->
Name | Type | Purpose
-- | -- | --
id | int | Primary Key
user_id | int | FK to users
product_id | int | FK to products
quantity | int | Quantity selected


<!-- notionvc: bd19c4c4-cbf5-4ca8-9f97-b714a6bb4e6c --><!--EndFragment-->
</body>
</html>
### Methods
<html>
<body>
<!--StartFragment-->
Name | Params | Purpose
-- | -- | --
add_to_cart | user_id, product_id, qty | Adds item to user cart


<!-- notionvc: 806e4044-04d6-4ce0-bd6e-84fe2a713de0 --><!--EndFragment-->
</body>
</html>
---

### Class: `Order`

- **Purpose:** Represents a placed order

### Attributes
<html>
<body>
<!--StartFragment-->
Name | Type | Purpose
-- | -- | --
id | int | Primary Key
user_id | int | FK to users
total | float | Total cost
date | date | Timestamp


<!-- notionvc: c878fda0-8fa7-4f40-93a4-0834bf8b983d --><!--EndFragment-->
</body>
</html>
Methods
<html>
<body>
<!--StartFragment-->
Name | Params | Return | Purpose
-- | -- | -- | --
create_order | user_id | bool | Confirms a new order


<!-- notionvc: dcff6bd6-f01f-41d9-9734-a1a55bf7f160 --><!--EndFragment-->
</body>
</html>
---

## 8. Database Design

---

### 8.1 ER Diagram

---
<img width="1100" height="850" alt="Untitled (6)" src="https://github.com/user-attachments/assets/0acc4de3-c202-491c-b530-5748c4e0b151" />
---

### 8.2 Tables

---

### `users`

- **Purpose:** Store customer/admin data
<html>
<body>
<!--StartFragment-->
Attribute | Type | Purpose
-- | -- | --
id | int(pk) | unique id
name | varchar | full name
email | varchar | unique login email
password | varchar | hashed password
role | enum | 'user', 'admin'


<!-- notionvc: a7ab3b8a-aa32-4410-850a-49cbb1b9ab63 --><!--EndFragment-->
</body>
</html>

### `products`

- **Purpose:** Store product info
<html>
<body>
<!--StartFragment-->
Attribute | Type | Purpose
-- | -- | --
id | int(pk) | product id
name | varchar | product name
price | float | cost
stock | int | inventory count
description | text | details


<!-- notionvc: 2ad75104-6530-4e43-9cce-660ba0939aca --><!--EndFragment-->
</body>
</html>
### `cart_items`

- **Purpose:** Temporary items in user's cart
<html>
<body>
<!--StartFragment-->
Attribute | Type | Purpose
-- | -- | --
id | int(pk) | cart item id
user_id | int(fk) | fk to user
product_id | int(fk) | fk to product
quantity | int | item quantity


<!-- notionvc: 1d75fc40-b9a3-4440-bdb9-315a59a85965 --><!--EndFragment-->
</body>
</html>
### `orders`

- **Purpose:** Finalized transactions
<html>
<body>
<!--StartFragment-->
Attribute | Type | Purpose
-- | -- | --
id | int(pk) | order id
user_id | int(fk) | buyer id
total_price | float | order cost
date | date | timestamp


<!-- notionvc: f4104cb6-fa1a-4317-a03c-707381045e49 --><!--EndFragment-->
</body>
</html>
### `order_items`

- **Purpose:** Items within each order
<html>
<body>
<!--StartFragment-->
Attribute | Type | Purpose
-- | -- | --
id | int(pk) | unique line item
order_id | int(fk) | fk to user
product_id | int(fk) | fk to product
quantity | int | quantity purchased


<!-- notionvc: 8f9e7e38-6a1d-4515-bbab-a8a1b49c6978 --><!--EndFragment-->
</body>
</html>
---

## 9. Security Design

---

- **Authentication**: Uses **JWT** for secure user sessions (via Django REST Framework + JWT).
- **Password Protection**: Passwords are **hashed using Django’s built-in `PBKDF2`** (or bcrypt if manually configured).
- **Role Access**: Users have roles (e.g., `admin`, `user`) with restricted access using Django permissions.
- **Validation**: Inputs are validated on both **client and server side** using Django forms/serializers.
- **Transport Security**: **HTTPS** is recommended for secure communication.
- **Coding Standards**: Follows **PEP 8** (code style) and **PEP 257** (docstrings).
- **Documentation**:
    - **Swagger**: Documents API endpoints and security settings
    - **Sphinx & MkDocs**: Explain the authentication, roles, and data protection methods

---

## 10. Error Handling & Logging

---

- **Common Errors**: Invalid login, out-of-stock items, form validation errors
- **Logging**: Uses **Django’s built-in logging system** to track backend errors
- **User Feedback**: Friendly, clear messages shown on the UI
- **Internal Errors**: Full error tracebacks are stored in logs (hidden from users)
- **Coding Standards**: PEP 8 and PEP 257 followed for consistency and clarity
- **Documentation**:
    - **Swagger**: Lists possible API errors
    - **Sphinx & MkDocs**: Describe error handling and logging approach

---