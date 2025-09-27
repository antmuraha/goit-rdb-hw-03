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
