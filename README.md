# E-Commerce Database System (Access & SQL)

This project presents a relational database design for a simple e-commerce platform.  
The system was implemented using Microsoft Access and SQL and aims to manage core e-commerce operations such as user accounts, product listings, orders, payments and product reviews.

The database structure models the relationships between users, sellers, products and transactions in an online marketplace environment.

---

# Technologies Used

- Microsoft Access
- SQL
- Relational Database Design
- Entity Relationship Modeling

---

# System Entities

The database consists of six main entities.

### User
Represents customers who use the system. Users can create accounts, manage profiles, place orders and write product reviews.

### Seller
Represents individuals or companies who sell products on the platform. Sellers can create stores and list products.

### Product
Represents items offered for sale by sellers. Each product belongs to a seller and contains detailed product information.

### Order
Represents purchase transactions made by users. Orders contain payment status, delivery information and order details.

### Payment
Represents payment transactions associated with orders. The system supports multiple payments for a single order (for example installment payments).

### Review
Represents user feedback and ratings about products.

---

# Entity Attributes

## User
- UserID
- FirstName
- LastName
- Email
- Password
- Address
- PhoneNumber
- MembershipDate
- Gender
- BirthDate
- CreditCardInformation

## Seller
- SellerID
- StoreName
- Email
- PhoneNumber
- Address
- ProductCount
- RegistrationDate

## Product
- ProductID
- ProductName
- Description
- Price
- StockQuantity
- SellerID
- ProductImage

## Order
- OrderID
- UserID
- TotalAmount
- OrderStatus
- PaymentStatus
- DeliveryStatus
- OrderDate
- DeliveryDate
- DeliveryAddress

---

# Entity Relationships

The relationships between entities are defined as follows:

### User – Order
A user can place multiple orders, but each order belongs to only one user.

Relationship:
1 User → N Orders

### Order – Product
An order can contain multiple products, and a product can appear in multiple orders.

Relationship:
N Orders ↔ M Products

### User – Review
A user can write multiple reviews, but each review belongs to only one user.

Relationship:
1 User → N Reviews

### Product – Review
A product can receive multiple reviews, but each review belongs to only one product.

Relationship:
1 Product → N Reviews

### Seller – Product
A seller can list multiple products, but each product belongs to only one seller.

Relationship:
1 Seller → N Products

### Payment – Order
Each payment belongs to one order, but an order may have multiple payments (for example installment payments).

Relationship:
1 Order → N Payments

---

# Project Purpose

The purpose of this project is to demonstrate the design of a relational database for an e-commerce system. The database structure supports core marketplace operations including product management, order tracking, payment processing and customer feedback.

---

# Learning Outcomes

Through this project I gained experience in:

- relational database design
- entity-relationship modeling
- implementing database structures in Microsoft Access
- writing SQL queries for data management
- designing systems for real-world business scenarios

---

# Future Improvements

Possible improvements include:

- integrating the database with a web-based interface
- implementing advanced SQL queries and reporting tools
- adding product category management
- implementing recommendation systems

<img width="822" height="759" alt="image" src="https://github.com/user-attachments/assets/7c38a9b6-e512-43bf-8717-4434c5128cec" />
<img width="727" height="566" alt="image" src="https://github.com/user-attachments/assets/1abb4f83-cbe5-4d8a-b774-10187290ff73" />

