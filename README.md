# Childhood Diagnosis System

Lets a parent or carer answer questions about a child's symptoms and receive a suggested assessment.

## Features

- Diagnose a child by name, age and symptoms
- Saved diagnosis reports
- Suggestions from users
- Admin management of users, reports and suggestions

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/childhood_diagnosis.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `user/extract_here.zip`.
4. Create a MySQL database named `childhood` and import `sql/childhood.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `config.php`.
6. Start Apache and MySQL, then open `http://localhost/childhood_diagnosis/`.

## Database tables

`admin_login`, `diagnose`, `suggestion`, `user_login`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `sql/` | Database file |
| `user/` | User pages |

## Notes

- The assessment rules are written in `user/diagnose.php`.
- This is an educational project. It is not medical advice and must not replace a health professional.
