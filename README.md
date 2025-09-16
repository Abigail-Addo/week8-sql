# Library Management System - Database README

## Overview

This project implements a **relational database management system** for a library. It manages **members, authors, books, borrowing transactions, and library sections**. The database is designed and implemented in **MySQL** with proper constraints and relationships to ensure data integrity.

---

## Database Name

The database is called `LibraryDB`:

```sql
CREATE DATABASE IF NOT EXISTS LibraryDB;
USE LibraryDB;
```

---

## Tables and Description

### 1. Members

Stores information about library members.

```sql
CREATE TABLE Members (
    member_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(15) UNIQUE NOT NULL,
    membership_date DATE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2. Authors

Stores information about book authors.

```sql
CREATE TABLE Authors (
    author_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    bio TEXT
);
```

### 3. Books

Stores information about library books.

```sql
CREATE TABLE Books (
    book_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    isbn VARCHAR(20) UNIQUE NOT NULL,
    published_year YEAR,
    copies_available INT DEFAULT 1 NOT NULL,
    author_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES Authors(author_id) ON DELETE CASCADE
);
```

**Relationship:** One-to-Many — One author can write many books.

### 4. Borrowing

Stores records of books borrowed by members.

```sql
CREATE TABLE Borrowing (
    borrow_id INT AUTO_INCREMENT PRIMARY KEY,
    member_id INT NOT NULL,
    book_id INT NOT NULL,
    borrow_date DATE NOT NULL,
    return_date DATE,
    status ENUM('Borrowed','Returned','Overdue') DEFAULT 'Borrowed',
    FOREIGN KEY (member_id) REFERENCES Members(member_id) ON DELETE CASCADE,
    FOREIGN KEY (book_id) REFERENCES Books(book_id) ON DELETE CASCADE,
    UNIQUE (member_id, book_id, borrow_date)
);
```

**Relationship:** Many-to-Many — Members can borrow multiple books, and a book can be borrowed by multiple members.

### 5. Sections

Represents library sections and the staff responsible for them.

```sql
CREATE TABLE Sections (
    section_id INT AUTO_INCREMENT PRIMARY KEY,
    section_name VARCHAR(50) NOT NULL UNIQUE,
    staff_id INT UNIQUE,
    FOREIGN KEY (staff_id) REFERENCES Members(member_id) ON DELETE SET NULL
);
```

**Relationship:** One-to-One — One staff member manages one section.

---

## Relationships Summary

| Relationship Type | Tables Involved               | Description                                                                  |
| ----------------- | ----------------------------- | ---------------------------------------------------------------------------- |
| One-to-Many       | Authors → Books               | An author can write many books                                               |
| Many-to-Many      | Members ↔ Books via Borrowing | Members can borrow multiple books; books can be borrowed by multiple members |
| One-to-One        | Members → Sections            | One staff member manages one section                                         |

---

## Constraints Used

- **PRIMARY KEY:** Ensures unique identifiers for each table.
- **FOREIGN KEY:** Enforces relationships between tables.
- **NOT NULL:** Ensures essential fields are always filled.
- **UNIQUE:** Prevents duplicate values in fields like email, phone, and ISBN.
- **ENUM:** Restricts the borrowing status to predefined values.

---

## Notes

- All `FOREIGN KEY` constraints include `ON DELETE CASCADE` or `ON DELETE SET NULL` to maintain referential integrity.
- The design allows future enhancements such as adding multiple staff per section, tracking overdue fines, or supporting multiple editions of a book.
