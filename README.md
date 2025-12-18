# Digital Library Management System

A comprehensive web-based Library Management System built with PHP and MySQL that provides automated and digital management of library operations. This system facilitates efficient book management, student enrollment, librarian operations, borrowing/returning books, and fine management.

![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-5.7+-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4.6-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

## ✨ Features

### 🏠 Public Features
- **Landing Page**: Attractive homepage with book browsing
- **Book Search**: Search books by name, author, or publisher
- **Book Categories**: Browse books by categories
- **Book Details**: View detailed information about books

### 👨‍💼 Administrator Features
- **Dashboard**: Comprehensive dashboard with statistics
  - Total enrolled students
  - Total librarians
  - Book categories count
  - Total books in library
  - Library operations chart
- **Student Management**: Add, view, update, and manage students
- **Librarian Management**: Add, view, update, and manage librarians
- **Book Categories**: Create and manage book categories
- **Books Management**: Add, update, and manage books with categories
- **Library Operations**: 
  - Borrow books
  - Return books
  - Track lost books
  - Track damaged books
  - View all operations
- **Charges/Fines Management**: Set and manage charges for books
- **Reports**: Generate reports for:
  - Librarians
  - Students
  - Book categories
  - Books
  - Library operations
  - Fines
- **Profile Management**: Update profile and change password

### 📚 Librarian Features
- **Dashboard**: Librarian-specific dashboard
- **Book Management**: Manage books and categories
- **Student Management**: View and manage student information
- **Library Operations**: 
  - Process book borrowing
  - Handle book returns
  - Manage lost books
  - Track damaged books
- **Student Operations**: Manage student-specific operations
- **Fines Management**: View and manage fines
- **Reports**: Access library operation reports

### 🎓 Student Features
- **Dashboard**: Student dashboard with personal information
- **Browse Books**: View available books
- **Book Categories**: Browse books by categories
- **Library Operations**: 
  - Request book borrowing
  - Return borrowed books
  - Report lost books
  - Report damaged books
- **View Operations**: Track personal borrowing history
- **Fines**: View personal fines
- **Profile**: Update personal information and change password

## 🛠 Technology Stack

### Backend
- **PHP**: Server-side scripting language
- **MySQL**: Relational database management system
- **MySQLi**: MySQL improved extension for PHP
- **PDO**: PHP Data Objects for database access

### Frontend
- **HTML5**: Markup language
- **CSS3**: Styling
- **JavaScript**: Client-side scripting
- **Bootstrap 4**: CSS framework for responsive design
- **jQuery**: JavaScript library

### Libraries & Plugins
- **DataTables**: Advanced tables with sorting, searching, and pagination
- **ApexCharts**: Modern charting library
- **SweetAlert2**: Beautiful alert dialogs
- **Select2**: Enhanced select boxes
- **Flatpickr**: Date picker
- **Feather Icons**: Icon library
- **Font Awesome**: Icon library

## 👥 User Roles

The system supports three user roles with different permission levels:

### 1. Administrator (Permission Level: 1)
- Full system access
- Can manage all users (students and librarians)
- Can manage all books and categories
- Can access all reports and analytics
- Can configure system settings

**Login URL:** `http://localhost/php-crud-master/login.php`

### 2. Librarian (Permission Level: 0)
- Can manage books and categories
- Can process book borrowing and returns
- Can manage student records
- Can track lost and damaged books
- Can view library operations and fines

**Login URL:** `http://localhost/php-crud-master/librarian/`

### 3. Student (Permission Level: empty string)
- Can browse and search books
- Can request book borrowing
- Can return borrowed books
- Can view personal borrowing history
- Can view personal fines
- Can update personal profile

**Login URL:** `http://localhost/php-crud-master/student/`

## 💡 Usage

### First Time Setup

1. **Create Admin Account**
   - Access the database directly or use the admin panel
   - Create a login entry in the `login` table with:
     - `login_user_permission = 1`
     - Valid username and password (double encrypted with SHA1(MD5()))

2. **Access Admin Dashboard**
   - Login with admin credentials
   - Add librarians and students
   - Create book categories
   - Add books to the system

3. **Set Up Librarians**
   - Create librarian accounts through admin panel
   - Librarians can then manage daily operations

4. **Enroll Students**
   - Add student records through admin or librarian panel
   - Students receive login credentials to access their portal

### Common Workflows

**Borrowing a Book:**
1. Student or Librarian selects a book
2. System checks book availability
3. Borrowing transaction is recorded
4. Due date is automatically calculated
5. Book status is updated

**Returning a Book:**
1. Student or Librarian initiates return
2. System checks for overdue status
3. If overdue, fine is calculated
4. Book status is updated to available
5. Transaction is recorded

**Managing Fines:**
1. System automatically calculates fines for overdue books
2. Administrators/Librarians can view and manage fines
3. Fines can be updated or cleared

## 🗄 Database Schema

The system uses the following main database tables:

- `login` - User authentication (admin, librarian, student)
- `students` - Student information
- `librarians` - Librarian information
- `book_categories` - Book category classification
- `books` - Book inventory
- `library_operations` - Book borrowing/returning transactions
- `charges` - Fine/charge configurations
- `fines` - Student fines records

## 🔒 Security Features

- **Password Encryption**: Double encryption using SHA1(MD5())
- **Session Management**: PHP sessions for user authentication
- **SQL Injection Prevention**: Prepared statements with MySQLi and PDO
- **Access Control**: Role-based access control (RBAC)
- **Login Protection**: Session validation on protected pages
- **Input Validation**: Server-side validation for user inputs

**Made with ❤️ for educational institutions and libraries**

