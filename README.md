
# GETIT PostgreSQL User Database

This project contains a **relational PostgreSQL database design** for the **GETIT E-commerce platform**, focused on storing user information, authentication data, and addresses.

## Features
- Secure user authentication structure
- Role-based access control
- Support for multiple addresses per user
- UUID-based primary keys
- Optimized indexes

## Database Tables
- `users` – Core user profile information
- `user_auth` – Login and authentication data
- `addresses` – User shipping/billing addresses
- `roles` – User roles (admin, customer, vendor, etc.)
- `user_roles` – Many-to-many relationship between users and roles

## Requirements
- PostgreSQL 12+
- UUID extension enabled

## Setup Instructions

1. Create a database:
```sql
CREATE DATABASE getit_db;
```

2. Connect to the database:
```bash
psql -d getit_db
```

3. Run the schema:
```bash
\i schema.sql
```

## Example Role Insert
```sql
INSERT INTO roles (role_name) VALUES ('customer'), ('admin');
```

## Author
James Stephen

## License
MIT
