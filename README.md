# Pharmacy Point of Sale

A desktop point-of-sale system for a pharmacy ("Gulz Pharmacy"), written in **Java Swing** with a **MySQL** database over JDBC. It covers stock, sales, purchase orders, suppliers and staff.

## Features

| Window | What you can do |
|---|---|
| **Login** | Sign in as Admin or Cashier |
| **Inventory** | List products, search by code or name, add, update and remove them (14 pharmacy categories) |
| **Cart** | Add products by code or name, change quantity, remove items, take payment and show a receipt. Payment is recorded and stock is reduced |
| **Order** | Place a purchase order with a supplier: product, unit, minimum and maximum quantity. The order ID is generated automatically |
| **Supply** | View orders together with supplier details, search them and sort them |
| **Employee** | Add, update and delete admins and cashiers |
| **Supplier** | Add, update and delete suppliers (contact format `+92-xxxxxxxxxx`) |

## Screenshots

| Login | Dashboard | New order |
|---|---|---|
| ![Login](1.png) | ![Dashboard](2.png) | ![New order](3.png) |

## Reports

Three JasperReports designs are in [`MyReports/`](MyReports/). Open them in Jaspersoft Studio with a MySQL data adapter; the application itself does not launch them.

| File | Report |
|---|---|
| `posReport.jrxml` | Today's payments: invoice number, total, cashier |
| `supply.jrxml` | Orders with supplier details, grouped by supplier |
| `Supply2.jrxml` | 3D bar chart of the total maximum quantity ordered per supplier |

`Blank_A4.jrxml` is an empty template.

## Database

![Entity relationship diagram](poserd.png)

[`posDB.sql`](posDB.sql) creates the tables and loads sample data. The editable model is `POS_ERD.mwb` (MySQL Workbench).

The application reads and writes `Admin`, `Cashier`, `Inventory`, `Order`, `Payment` and `Supplier`. The other tables in the diagram (`Sales`, `Supply`, `Purchase` and the link tables) are part of the design but are not used by the code yet.

## Getting started

**You need:** JDK 22 (the project's target), NetBeans, MySQL 8 and [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/) 8.3.

1. Create the database and import the data:
   ```bash
   mysql -u root -p -e "CREATE DATABASE posdb"
   mysql -u root -p posdb < posDB.sql
   ```
2. Set your MySQL user and password in [`DatabaseConfig.java`](POS/src/dataBase/DatabaseConfig.java). The default is `root` with an empty password on `localhost:3306`.
3. Open the `POS` folder in NetBeans. The project lists library paths from the original machine, so remove the broken references and add the Connector/J jar.
4. Run the project (main class `POS.main`).

Sign in with any account from the `Admin` or `Cashier` table in `posDB.sql`. Open **Inventory** before **Cart**, because the cart works from the inventory table.

## Project structure

```
POS/src/
├── POS/main.java     Entry point
├── view/             Swing windows (NetBeans GUI builder, .java + .form)
├── controlllor/      Event handling for each window
├── model/            Data classes and SQL queries
└── dataBase/         Database connection
MyReports/            JasperReports designs and compiled .jasper files
posDB.sql             Schema and sample data
```

## Known limitations

- Admins and cashiers see the same dashboard; there are no role restrictions.
- Payments are linked to a cashier. A sale made after an admin login reduces stock but the payment is not saved.
- Passwords are stored and shown as plain text.
- When updating a supplier, re-enter all three fields. Blank fields are not kept.
- Press **Refresh** after removing a product to update the list.
- Some queries write `inventory` and others `Inventory`, which matters on a MySQL server with case-sensitive table names.

## Author

**Muhammad Hasnain Saleem** · [@hasnainsaleem18](https://github.com/hasnainsaleem18)
