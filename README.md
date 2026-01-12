
# GETIT PostgreSQL User Database

This project contains a relational PostgreSQL database schema designed for the **GETIT E-commerce Website**.
It handles core user information, authentication data, addresses, and role-based access control.

## Database Name
`getit_db`

## Tables Overview

### 1. users
Stores core user profile information.

| Column | Type | Description |
|------|------|------------|
| id | UUID | Primary key |
| first_name | VARCHAR | User first name |
| last_name | VARCHAR | User last name |
| email | VARCHAR | Unique email |
| phone | VARCHAR | Phone number |
| is_active | BOOLEAN | Account status |
| created_at | TIMESTAMP | Creation time |
| updated_at | TIMESTAMP | Last update |

### 2. user_logins
Handles authentication and login security.

| Column | Type | Description |
|------|------|------------|
| id | UUID | Primary key |
| user_id | UUID | FK → users |
| password_hash | TEXT | Encrypted password |
| last_login | TIMESTAMP | Last login |
| failed_login_attempts | INT | Security counter |

### 3. user_addresses
Stores multiple user delivery addresses.

### 4. user_roles
Defines system roles (Admin, Customer, Vendor).

### 5. user_role_map
Maps users to roles (Many-to-Many).

## How to Use

1. Create database:
```sql
CREATE DATABASE getit_db;
```

2. Connect to database:
```sql
\c getit_db;
```

3. Run schema:
```bash
psql -U postgres -d getit_db -f schema.sql
```

## Designed For
- Scalable E-commerce systems
- Secure authentication
- Role-based access
- Clean relational structure

## Author
James Stephen
