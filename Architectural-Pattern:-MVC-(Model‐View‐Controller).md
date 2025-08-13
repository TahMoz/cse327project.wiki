The Model–View–Controller (MVC) pattern is a software architectural design that separates an application into three interconnected components model, view, controller.

### **Model**

Represents the **data layer**, primarily defined in **SQLite tables** and accessed through **Flask backend code**.

Implemented using SQLite database tables and queries.
**Examples in our project:**

- `models/user.py` – Defines the `User` model for registration/login.
- `models/product.py` – Defines product schema for listing and search.
- `models/order.py` – Table for checkout and order information.
- `models/review.py` – Manages product reviews and ratings

### **View**

- Handles the **presentation layer** of the application.
- Implemented using **Flask templates** for HTML/CSS/JS rendering and static files for styling.
- Responsible for rendering data retrieved from the Model in a user-friendly format.

**Examples in our project:**

- `templates/products_list.html` – Displays all available products.
- `templates/cart.html` – Shows cart contents to the user.
- `templates/checkout.html` – Displays checkout form for placing an order.
- `templates/orders_history.html` – Displays previous orders.

### **Controller**

Acts as the **logic and interaction layer** between the Model and View.

Handles user requests and connects Models with Views.

**Examples in our project:**

- `controllers/auth_controller.py` – Handles registration and login logic.
- `controllers/product_controller.py` – Manages product listing, search, and filtering.
- `controllers/cart_controller.py` – Processes add-to-cart and checkout requests.

### **Benefits of MVC Usage**

- **Separation of Concerns:** Each component focuses on a single responsibility.
- **Scalability:** Easy to add new features or switch views without rewriting logic.
- **Maintainability:** Easier to debug and test individual components.

