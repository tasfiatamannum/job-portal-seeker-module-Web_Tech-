# Job Portal - Job Seeker Module

## Overview
This project is a Job Portal web application developed using PHP and MySQL following the MVC architecture pattern. The system allows job seekers to create profiles, browse jobs, apply for positions, manage applications, and receive job alerts.

---

## Technologies Used

- PHP
- MySQL
- HTML
- CSS
- JavaScript
- AJAX
- XAMPP

---

## Features Implemented

### Authentication
- User Registration
- User Login
- User Logout
- Session Management

### Job Seeker Profile
- Edit professional profile
- Add headline and summary
- Add skills and experience
- Add salary expectations
- Upload resume (PDF)
- Upload profile picture

### Jobs
- Browse active jobs
- View detailed job information
- AJAX-based job search and filters
- Save and unsave jobs

### Applications
- Apply to jobs
- Duplicate application prevention
- View all applications
- Withdraw submitted applications

### Job Alerts
- Create job alerts
- Delete job alerts

---

## Project Structure

```text
job_portal/
├── app/
├── config/
├── public/
├── index.php
├── database.sql
└── README.md
```

---

## Database Setup

1. Open phpMyAdmin
2. Create database named:

```sql
job_portal
```

3. Import:

```text
database.sql
```

---

## Running the Project

1. Copy the project folder into:

```text
xampp/htdocs/
```

2. Start Apache and MySQL in XAMPP

3. Open browser:

```text
http://localhost/job_portal/
```

---

## AJAX Feature

AJAX was implemented for dynamic job search and filtering without page reload.

---

## Author

Job Seeker Module Developer
