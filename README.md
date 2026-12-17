# Library Management System

## Aim
To create a Library Management System using Node.js and PostgreSQL to store and manage book details.

## Technologies Used
- Node.js
- PostgreSQL
- JavaScript
- dotenv
- pg (PostgreSQL package)

## Database Name
library_db

## Table Name
books

## Table Structure

| Column Name | Data Type |
|---|---|
| id | SERIAL PRIMARY KEY |
| title | VARCHAR(100) |
| author | VARCHAR(100) |
| available_copies | INTEGER |

## Project Files

1. `.env` – Stores database configuration.
2. `table.sql` – Creates the books table.
3. `app.js` – Connects to PostgreSQL and inserts book details.
4. `README.md` – Project documentation.

## Installation

Install required packages:

```bash
npm init -y
npm install pg dotenv
```

## Database Configuration

Create a `.env` file:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_password
DB_NAME=library_db
```

## Run Project

```bash
node app.js
```

## Test Function

```javascript
addBook('The C++ Programming Language', 'Bjarne Stroustrup', 5);
```

## Expected Output

```text
Book added successfully!
```

## Conclusion

Successfully created a Library Management System using Node.js and PostgreSQL. The program establishes a connection pool and inserts book details using a secure parameterized query.
