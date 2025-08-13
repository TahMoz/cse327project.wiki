# Title: User Registration
As a new customer
I want to create an account on Stepnwear
So that I can browse products, add them to my cart, and place orders.

Acceptance Criteria:

* Registration form must include name, email, password, and password confirmation.

* Email must be unique.

* Password must be securely hashed before saving.

* On successful registration, show a confirmation message and redirect to the login page.

* On failure, display error messages (e.g., email already exists).

# Title: User Login
As a registered customer
I want to log into my Stepnwear account
So that I can view my profile, browse products, and place orders.

Acceptance Criteria:

* Login form must accept email and password.

* If credentials are correct, generate and store a JWT token in the session.

* Redirect the user to the homepage or dashboard.

* If credentials are incorrect, display an error message.

# Title: Admin Login
As an administrator
I want to log into the Stepnwear admin panel
So that I can manage products and view all orders.

Acceptance Criteria:

* Admin login form must accept email and password.

* Only users with isAdmin = true can access the admin dashboard.

* Successful login should redirect to the admin dashboard.

* Unauthorized users should see an error message if they try to log in as admin.







# Title: Add to Cart

As a customer, I want to add products to my shopping cart and remove them if needed, So that I can manage the items I want to purchase before placing an order.

Acceptance Criteria:

- When I click "Add Product", it should automatically add that product to the cart.
- I can view the cart and see the list of added products.
- The cart should display product name, price, subtotal, and total.
- I can remove any product from the cart if I change my mind.
- The cart updates automatically when a product is removed.

# Title: Checkout and place an order

As a customer, I want to review my cart and place an order with my address and payment details, so that I can complete the purchase of my selected items.

Acceptance Criteria:

- I can navigate to the cart and review my selected products.
- I must enter shipping address and payment method before placing the order.
- On confirming the order, the system saves order data to the database.
- I receive an order confirmation page.
- The cart is cleared after the order is placed successfully.

# Title:  Product Listing and Product Search

**As an admin:**

 *  I want to add, edit, and delete products so that I can keep the catalog up to date.
 *   I want to view all customer orders so that I can manage and fulfill them.

**As a customer:**

* I want to browse the product catalog so that I can explore available items.

* I want to filter and search for products so that I can quickly find what I’m looking for.

* I want to view detailed product information so that I can decide whether to buy it.

* I want to add products to my cart so that I can purchase multiple items in one order.

* I want to checkout and place an order so that I can complete my purchase.

* I want to receive confirmation of my order so that I know it was placed successfully.



# Title: Admin – View All Orders
As an admin, I want to view a list of all customer orders, so that I can monitor sales, track deliveries, and handle customer inquiries.

Acceptance Criteria:

* I can log in as an admin and navigate to the “All Orders” page.

* I can see an order list with Order ID, Customer Name, Date, Total Amount, Order Status.

* I can click on any order to see its detailed products, quantities, and prices.

* Orders should be sorted by most recent first by default.

* I can search/filter orders by customer name, date, or status.

# Title: Product Review and Rating System
As a customer, I want to leave reviews and ratings for products I purchased, so that I can share my feedback and help other customers make informed decisions.

Acceptance Criteria:

* I can only review products that I have purchased.

* I can leave a text review and a rating (1 to 5 stars) for a product.

* I can edit or delete my review later.

* Product pages display an average rating based on all reviews.

* Reviews should show customer name, date, rating, and review text.

* Admin can remove inappropriate reviews.

