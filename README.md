# PHP Login & Route Protection Demo

## Overview  
**PHP Login & Route Protection Demo** is a PHP web application that demonstrates secure user authentication and route access control.  
It builds on a router-based application skeleton (`fhooe/router-skeleton`) and integrates with a database to validate user credentials.

Only authenticated users can access the protected `/main` route, while unauthenticated visitors are redirected to the login page.

## Why this project exists  
This project was developed to:  
- Showcase **secure login implementation** in PHP.  
- Demonstrate **route guarding** to restrict access to certain pages.  
- Integrate **database-backed authentication**.  

## Features  
- **User Login** — Validates credentials against database records.  
- **Protected Route** — `/main` route accessible only after successful login.  
- **Session Management** — Maintains user authentication status between requests.  
- **Router Integration** — Clean URL handling using `fhooe/router-skeleton`.  
- **Database Connection** — Reads credentials from `ue04_05_login` database.

## Technologies used  
- **Backend:** PHP 8+  
- **Routing:** `fhooe/router-skeleton`  
- **Database:** MySQL/MariaDB  
- **Authentication:** PHP sessions and password verification

## How to run the project  
```bash
# 1) Place the project into your PHP environment (XAMPP, Laragon, MAMP, etc.)
# Example:
# /htdocs/php-login-protection

# 2) Import the provided database schema into MySQL/MariaDB
mysql -u <username> -p < ue04_05_login.sql

# 3) Adjust the base path in public/index.php (line 54)

# 4) Start your PHP server
php -S localhost:8000 -t public

# 5) Open in your browser
http://localhost:8000
```

## Dependencies & requirements  
- PHP 8+  
- MySQL/MariaDB  
- Local development server (e.g., XAMPP, MAMP, WAMP, PHP built-in server)  

## How to contribute  
1. Fork the repository and create a feature branch.  
2. Maintain secure password handling (`password_hash` / `password_verify`).  
3. Test changes with valid and invalid credentials.  
4. Submit a pull request with a clear explanation.

## What powers the core functionality?  
- **Router Skeleton** — Provides a clean routing structure.  
- **PHP Sessions** — Handles authentication persistence.  
- **MySQL Database** — Stores user login data.
