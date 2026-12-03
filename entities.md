# Sokoni Retail System - Analysis

## Task 1: Entities

1. **Category** - "Products are grouped into **categories**"
2. **Product** - "The comapny sells a variety of **products**"
3. **Customer** - "Sokoni keeps records of its **customers**"
4. **Orders** - "Every **order** has an unique order number"
5. **Staff** -"sokoni employs **staff members**"

## Task 2 : Attributes

Pk = Primary key, FK= Foreign key

### Category
- CategoryName (PK)
- Description

### Product
- Productcode (PK)
- Name
- Description
- Unitprice (KES)
- QuantityinStock
- CategoryName (FK)

### Customer
- Customerid (PK0
- Fullname
- email
- Phonenumber (07xx xxx xxx)

### Order
- Ordernumber (PJ)
- Orderdate
- Satus
_ Quatityordered
- CustonerID (FK)
- Productcode (FK)
- StaffID (FK)

## Staff
- staffID (Pk)
- Name
- Role)

## Task 3: Relatiionships

| Relationship | Cardinlity |
|---|---|
| Category contains product | One-to-Many |
| customer places order | One-to-Many |
| Product appears on order | One-to-Many |
| Staff processes order | One-to-Many |
| Customer and product | Many-to-Many|
