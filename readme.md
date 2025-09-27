# GoIT RDB Homework 03

## 📋 Overview

This project is part of the GoIT Relational Database course, focusing on MySQL database.

## 🎯 Objectives

-   Set up MySQL database in Docker environment
-   Import mydb_03 sample database from CSV files
-   Practice database management and data manipulation
-   Work with relational data including foreign key relationships

## 🚀 Quick Start with Docker

For detailed setup instructions, including Docker container configuration, database creation, and data import procedures, please refer to the [MySQL Setup Guide](mysql-setup.md).

### Quick Setup Summary

1. **Start MySQL Container** - Run MySQL 8 in Docker with persistent storage
2. **Copy Files** - Transfer CSV dataset and SQL scripts to container
3. **Create Database** - Execute schema creation script
4. **Import Data** - Load all CSV files into database tables
5. **Manage Container** - Start, stop, and maintain your MySQL instance

For complete step-by-step instructions with all commands, see [mysql-setup.md](mysql-setup.md).

## 📊 Dataset Information

This project includes a database with the following structure:

| Table         | Description          | Key Fields                                      |
| ------------- | -------------------- | ----------------------------------------------- |
| categories    | Product categories   | id, name, description                           |
| customers     | Customer information | id, name, contact, address, city, country       |
| employees     | Employee records     | employee_id, first_name, last_name, birthdate   |
| order_details | Order line items     | id, order_id, product_id, quantity              |
| orders        | Order headers        | id, customer_id, employee_id, date, shipper_id  |
| products      | Product catalog      | id, name, supplier_id, category_id, unit, price |
| shippers      | Shipping companies   | id, name, phone                                 |
| suppliers     | Supplier information | id, name, contact, address, city, country       |

## Tasks

1. Write an SQL command that allows you to:

1.1 select all columns (using the wildcard "\*") from the products table;

```sql
SELECT * FROM mydb_03.products;
```

**Result:**
![Task 1.1 Result](images/1.1_result.jpg)

1.2 select only the columns name and phone from the shippers table.

```sql
SELECT name, phone FROM mydb_03.shippers;
```

**Result:**
![Task 1.2 Result](images/1.2_result.jpg)

2. Write an SQL command that allows you to find the average, maximum, and minimum values of the price column in the products table.

```sql
SELECT
	AVG(price) AS average_price,
	MAX(price) AS max_price,
	MIN(price) AS min_price
FROM
	products;
```

**Result:**
![Task 2 Result](images/2_result.jpg)

3. Write an SQL command that selects unique values of the columns category_id and price from the products table. Sort the output in descending order by the price value and select only 10 rows.

```sql
SELECT DISTINCT category_id, price
FROM products
ORDER BY price DESC
LIMIT 10;
```

**Result:**
![Task 3 Result](images/3_result.jpg)

4. Write an SQL command that finds the number of products (rows) whose prices are between 20 and 100.

```sql
SELECT COUNT(*) AS product_count
FROM products
WHERE price BETWEEN 20 AND 100;
-- or
WHERE price >= 20 AND price <= 100;
```

**Result:**
![Task 4 Result](images/4_result.jpg)

5. Write an SQL command that finds the number of products (rows) and the average price (price) for each supplier (supplier_id).

```sql
SELECT
    supplier_id,
    COUNT(*) AS product_count,
    AVG(price) AS average_price
FROM
    products
GROUP BY
    supplier_id;
```

**Result:**
![Task 5 Result](images/5_result.jpg)
