# Identity Issuing Service (IIS)

A PHP + MySQL web application for handling identity-related services (NIC, Driving License, Passport), with user and admin dashboards.

## Project Summary

This system allows:
- Public users to browse services, register, log in, contact the organization, and submit identity applications.
- Registered users to manage profile details, submit/edit/delete applications, and manage one feedback entry.
- Admin users to review applications, manage service packages, and reply to contact submissions.

## Technology Stack

- Backend: PHP (procedural style)
- Database: MySQL / MariaDB
- Frontend: HTML, CSS, JavaScript
- Runtime environment: XAMPP/WAMP/LAMP compatible

## Main Modules

### 1. Public website
- Home, about, contact, service listing, service details
- Registration and login pages
- Files:
  - `index.php`
  - `abouts.php`
  - `contacts.php`
  - `services.php`
  - `service_view.php`
  - `signin.php`
  - `signup.php`

### 2. Authentication and shared handlers
- User registration and login processing
- Contact form processing
- DB connection include
- Files:
  - `include/db_conn.php`
  - `include/signup.inc.php`
  - `include/signin.inc.php`
  - `include/contacts.inc.php`

### 3. User dashboard
- Session-protected dashboard
- Profile update and password change
- Identity application CRUD
- Feedback create/edit/delete
- Account deletion
- Files:
  - `user/header_session.php`
  - `user/index.php`
  - `user/profile.php`
  - `user/update.php`
  - `user/apply.php`
  - `user/submit_application.php`
  - `user/process_identity.php`
  - `user/feedback.php`
  - `user/feedback.inc.php`
  - `user/edit_feedback.php`
  - `user/delete_feedback.php`
  - `user/delete.php`
  - `user/delete.inc.php`
  - `user/logout.php`

### 4. Admin dashboard
- Application approval/rejection/deletion
- Contact message management and replies
- Service/package CRUD with image upload
- Files:
  - `admin/index.php`
  - `admin/applications.php`
  - `admin/contact.php`
  - `admin/reply.php`
  - `admin/viewform.php`
  - `admin/action.inc.php`
  - `admin/packages.php`
  - `admin/package.inc.php`
  - `admin/editpackage.php`
  - `admin/deletepackage.php`
  - `admin/viewinquiry.php`
  - `admin/replyinquiry.php`
  - `admin/inquiry.inc.php`
  - `admin/logout.php`

### 5. Database and assets
- DB config and SQL dump
- Shared CSS/JS and uploaded images
- Files/folders:
  - `db/db.php`
  - `db/iis_db_2024.sql`
  - `content/css/`
  - `content/js/script.js`
  - `content/uploads/`
  - `admin/css/`
  - `user/css/`

## Database Overview

From `db/iis_db_2024.sql`, key tables:
- `users`
- `applications`
- `feedback`
- `packages`
- `contacts`
- `quotation`

Main relationship:
- `applications.user_id` references `users.id` (ON DELETE CASCADE)

## Request Flow

### 1. Registration flow
- Form submits from `signup.php` to `include/signup.inc.php`
- Password hashed with `password_hash`
- Auto-login is attempted after account creation

### 2. Login flow
- Form submits from `signin.php` to `include/signin.inc.php`
- Password verified with `password_verify`
- Redirects customer to user dashboard and admin to admin dashboard

### 3. Identity application flow
- Submit in `user/apply.php`
- Processed in `user/submit_application.php`
- Edit/delete handled in `user/process_identity.php`
- Admin approves/rejects in `admin/applications.php`

### 4. Contact flow
- Submit in `contacts.php`
- Stored by `include/contacts.inc.php`
- Admin replies via `admin/reply.php` and `admin/action.inc.php`

### 5. Package/service flow
- Public list in `services.php`
- Public detail in `service_view.php`
- Admin CRUD in `admin/packages.php` and `admin/package.inc.php`

## Setup Instructions

1. Put the project folder inside your web root (for example `htdocs`).
2. Create a MySQL database named `iis_db_2024`.
3. Import `db/iis_db_2024.sql`.
4. Configure DB credentials in:
   - `db/db.php`
   - `include/db_conn.php`
5. Start Apache and MySQL.
6. Open `index.php` in browser.

## Default Roles

- Customer users: `post = customer` in users table.
- Admin users: `post = admin` in users table.

You can manually set an account as admin in the users table.

## Important Notes and Known Issues

- Several links point to `.html` pages that do not exist in this PHP project.
- Frontend script in `content/js/script.js` redirects to `apply.php` at root, but the implemented page is `user/apply.php`.
- Admin inquiry files use an `inquiry` table/route flow, but SQL dump defines `quotation`.
- Some SQL queries use direct variable interpolation (SQL injection risk).
- Some pages perform redirect after output/echo, which can trigger header warnings.
- Password logic in `include/signup.inc.php` mixes hashed-password verification with a query that also checks raw password.

## Suggested Improvements

1. Convert SQL operations to prepared statements.
2. Fix broken `.html` links to `.php` equivalents.
3. Normalize inquiry/quotation module to one table and one route set.
4. Add CSRF protection for all POST actions.
5. Add input validation and escaping consistently on server side.
6. Add role/session middleware for all admin pages.

# Project Date 
# Update on 2026/03/13