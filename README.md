# BloodLink - Blood Donation Management System

A comprehensive web-based blood donation management system that connects blood donors with those in need. BloodLink facilitates the process of finding blood donors, managing blood requests, and streamlining blood bank operations.

## 🩸 Overview

BloodLink is designed to save lives by creating an efficient platform for blood donation management. The system supports three types of users:
- **Admins**: Manage the system, approve/decline donors, and oversee blood requests
- **Donors**: Register to donate blood and maintain their availability status
- **Finders**: Search for blood donors and create blood requests for patients in need

## ✨ Features

### For Admins
- Dashboard to manage all system operations
- Approve or decline donor registrations
- View and manage blood requests
- Monitor user activities and system statistics
- Manage blood group availability

### For Donors
- Register with health screening information
- Profile management
- Track donation history
- Update availability status

### For Finders
- Search for blood donors by blood group and location
- Create urgent blood requests
- Contact donors directly
- Track request status

## 🛠️ Technologies Used

- **Frontend**:
  - HTML5
  - CSS3 
  - JavaScrip
  - Google Fonts
  - Material Symbols Icons

- **Backend**:
  - PHP 7.x+
  - MySQL Database

- **Server**:
  - XAMPP (Apache + MySQL)

## 📁 Project Structure

```
wbt/php/
├── index.html              # Landing page
├── css/
│   └── style.css          # Custom styles
├── html/
│   ├── About.html         # About page
│   ├── Admin.html         # Admin dashboard
│   ├── Contact.html       # Contact page
│   ├── CreateAccount.html # User registration
│   ├── Finder.html        # Blood finder interface
│   ├── ForgotPassword.html# Password recovery
│   └── login.html         # Login page
├── js/
│   ├── Admin.js           # Admin functionality
│   ├── CreateAccount.js   # Registration logic
│   ├── Finder.js          # Finder functionality
│   ├── ForgotPassword.js  # Password recovery logic
│   ├── landing.js         # Landing page interactions
│   └── login.js           # Login logic
├── php/
│   ├── add_blood_group.php       # Add blood group data
│   ├── admin_dashboard.php       # Admin backend
│   ├── blood_requests.php        # Blood request management
│   ├── create_requests_table.php # Database table creation
│   ├── db_connect.php            # Database connection
│   ├── fix_db.php                # Database utilities
│   ├── get_donors.php            # Fetch donor information
│   ├── hash.php                  # Password hashing utilities
│   ├── login.php                 # Authentication
│   ├── register.php              # User registration
│   └── update_user_status.php    # Update user approval status
├── sql/
│   └── database.sql       # Database schema and sample data
└── data/                  # Data storage directory
```

## 🚀 Installation & Setup

### Prerequisites
- XAMPP (or any Apache + MySQL server)
- Web browser (Chrome, Firefox, Safari, Edge)
- PHP 7.x or higher
- MySQL 5.7 or higher

### Installation Steps

1. **Install XAMPP**
   - Download and install XAMPP from [https://www.apachefriends.org/](https://www.apachefriends.org/)
   - Start Apache and MySQL services from XAMPP Control Panel

2. **Clone/Copy Project**
   ```bash
   # Copy the project to your XAMPP htdocs directory
   # Example: d:\xammp\htdocs\wbt\php
   ```

3. **Create Database**
   - Open phpMyAdmin: `http://localhost/phpmyadmin`
   - Create a new database named `bloodlink_db`
   - Import the SQL file:
     - Click on the `bloodlink_db` database
     - Go to "Import" tab
     - Select `sql/database.sql` file
     - Click "Go" to execute

4. **Configure Database Connection**
   - Open `php/db_connect.php`
   - Update database credentials if needed:
     ```php
     $host = "localhost";
     $username = "root";
     $password = "";
     $database = "bloodlink_db";
     ```

5. **Access the Application**
   - Open your browser and navigate to:
     ```
     http://localhost/wbt/php/index.html
     ```

## 👤 Default Login Credentials

### Admin Account
- **Email**: admin@bloodlink.com
- **Password**: admin123

> ⚠️ **Security Note**: Change the default admin password immediately after first login in a production environment.

## 📖 Usage Guide

### For New Donors
1. Click "Create Account" on the homepage
2. Select "Donor" as your role
3. Fill in personal information and health screening questions
4. Submit the form and wait for admin approval
5. Once approved, log in to manage your profile

### For Blood Finders
1. Create an account with "Finder" role
2. Log in to the system
3. Use the Finder interface to search for donors by blood group
4. Create blood requests for patients in need
5. Contact donors directly using provided information

### For Administrators
1. Log in with admin credentials
2. Review pending donor registrations
3. Approve or decline donor applications
4. Monitor blood requests
5. Manage system data and user statuses

## 🔐 Security Features

- Password hashing for secure authentication
- Role-based access control (Admin, Donor, Finder)
- User approval system for donors
- Input validation and sanitization
- Session management

## 📊 Database Schema

### Users Table
Stores all user information including admins, donors, and finders with health screening data.

### Blood Requests Table
Manages blood request submissions with status tracking (pending, fulfilled, cancelled).

## 🤝 Contributing

Contributions are welcome! If you'd like to improve BloodLink:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📝 Future Enhancements

- [ ] Email notifications for blood requests
- [ ] SMS integration for urgent requests
- [ ] Geolocation-based donor search
- [ ] Donation history tracking
- [ ] Blood inventory management
- [ ] Mobile application
- [ ] Multi-language support
- [ ] Advanced analytics dashboard

## 🐛 Troubleshooting

### Database Connection Issues
- Ensure MySQL service is running in XAMPP
- Verify database credentials in `db_connect.php`
- Check if `bloodlink_db` database exists

### Login Issues
- Clear browser cache and cookies
- Verify user account is approved (for donors)
- Check database for user records

### Page Not Loading
- Ensure Apache service is running
- Check file paths and permissions
- Verify correct URL structure

## 📞 Support

For issues, questions, or suggestions, please contact the development team or create an issue in the project repository.

## 📄 License

This project is developed for educational purposes. Feel free to use and modify as needed.

---

**Made with ❤️ for saving lives through blood donation**
