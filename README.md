# Online Bookstore SQL Analysis

## Project Overview

This project focuses on analyzing an Online Bookstore database using PostgreSQL. It explores book inventory, customer information, and order records through SQL queries.

The project includes basic and advanced SQL questions with their corresponding solutions to demonstrate practical SQL skills and data analysis techniques.

## Tools & Technologies

- **Database:** PostgreSQL
- **SQL Editor:** pgAdmin 4
- **Language:** SQL
- **Data Format:** CSV

## Database Structure

The database consists of three relational tables:

| Table | Description |
|---|---|
| Books | Contains book details, authors, genres, prices, and stock information |
| Customers | Contains customer details, email addresses, cities, and countries |
| Orders | Contains order details, customer IDs, book IDs, quantities, and total amounts |

The tables are connected using Primary Keys and Foreign Keys.

## Dataset

The project uses three CSV files:

- `Books.csv`
- `Customers.csv`
- `Orders.csv`

Each CSV file contains 500 records.

## SQL Concepts Covered

### Basic SQL
- SELECT
- WHERE
- BETWEEN
- ORDER BY
- LIMIT
- DISTINCT
- Aggregate Functions (SUM)

### Advanced SQL
- INNER JOIN
- LEFT JOIN
- GROUP BY
- HAVING
- SUM, AVG, COUNT
- COALESCE
- Data aggregation and analysis

## Project Questions & Analysis

The project includes 20 SQL questions divided into two sections.

### Basic Questions

1. Retrieve all books in the Fiction genre.
2. Find books published after 1950.
3. List customers from Canada.
4. Show orders placed in November 2023.
5. Calculate the total stock of available books.
6. Find the most expensive book.
7. Show customers who ordered more than one copy of a book.
8. Retrieve orders with a total amount exceeding $20.
9. List all available book genres.
10. Find the book with the lowest stock.
11. Calculate total revenue generated from all orders.

### Advanced Questions

1. Calculate total books sold for each genre.
2. Find the average price of Fantasy books.
3. List customers who have placed at least two orders.
4. Find the most frequently ordered book.
5. Show the top three most expensive Fantasy books.
6. Calculate total books sold by each author.
7. Identify cities of customers with individual orders above $30.
8. Find the customer who spent the most.
9. Calculate remaining book stock after fulfilling recorded orders.

## How to Run This Project

1. Install PostgreSQL and pgAdmin 4.
2. Download or clone this repository.
3. Open pgAdmin 4 and connect to your PostgreSQL server.
4. Create a database named `OnlineBookstore`.
5. Open the SQL script in the Query Tool connected to this database.
6. Create the database tables by executing the relevant SQL section.
7. Import the three CSV files into their respective tables using pgAdmin's Import/Export Data option.
8. Execute the SERIAL sequence reset commands after importing the data.
9. Run the SQL queries to explore the analysis.

**Note:** Run the `CREATE DATABASE` statement separately before connecting to the newly created database.

## Repository Structure

```text
online-bookstore-sql-project/
│
├── data/
│   ├── Books.csv
│   ├── Customers.csv
│   └── Orders.csv
│
├── sql/
│   └── Online_Bookstore_Project_SQL.sql
│
└── README.md
```

## Project Files

- `data/Books.csv` – Books dataset
- `data/Customers.csv` – Customers dataset
- `data/Orders.csv` – Orders dataset
- `sql/Online_Bookstore_Project_SQL.sql` – SQL queries and solutions
- `README.md` – Project documentation
## Key Learning Outcomes

- Understanding relational database design.
- Working with Primary Keys and Foreign Keys.
- Writing basic and advanced SQL queries.
- Combining multiple tables using JOINs.
- Performing data aggregation and analysis.
- Solving practical business-related questions using SQL.

---

**Project Type:** SQL Data Analysis  
**Database:** PostgreSQL  
**Tool:** pgAdmin 4

## Data Verification

Successfully imported and verified all three datasets
in PostgreSQL.

| Table | Total Records |
|---|---:|
| Books | 500 |
| Customers | 500 |
| Orders | 500 |
| Total | 1500 |

## SQL Analysis

The project covers:

- Basic SQL queries
- Filtering using WHERE
- Sorting using ORDER BY
- Aggregate functions
- INNER JOIN and LEFT JOIN
- GROUP BY and HAVING
- Data analysis using multiple tables
- Revenue and inventory analysis
