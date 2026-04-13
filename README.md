# Snack Bite - Food Ordering Platform

A full-featured food ordering web application built with PHP and MySQL, featuring both customer and admin interfaces for seamless food ordering and management.

## Features

### Customer Features
- **User Authentication**: Secure registration and login system
- **Product Browsing**: Browse food items by category
- **Search Functionality**: Search for specific food items
- **Shopping Cart**: Add/remove items from cart
- **Checkout**: Complete order placement process
- **Order Management**: View and track placed orders
- **User Profile**: Manage personal information and addresses
- **Quick View**: Quick product preview without leaving page
- **Responsive Design**: Mobile-friendly interface

### Admin Features
- **Admin Dashboard**: Comprehensive overview of business metrics
- **Product Management**: Add, update, and delete food items
- **Order Tracking**: Monitor all placed orders
- **User Management**: View and manage customer accounts
- **Account Management**: Admin profile management
- **Admin Registration**: Add new administrator accounts
- **Messaging System**: Communicate with customers

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: PHP 8.0+
- **Database**: MySQL/MariaDB
- **ORM/Database Access**: PDO (PHP Data Objects)
- **UI Libraries**: 
  - Swiper.js (carousels)
  - Font Awesome (icons)
- **Styling**: Custom CSS with responsive design

## Project Structure

```
snack-bite/
├── admin/                          # Admin panel pages
│   ├── admin_login.php            # Admin login page
│   ├── admin_accounts.php         # Manage admin accounts
│   ├── dashboard.php              # Admin dashboard
│   ├── products.php               # Manage food products
│   ├── update_product.php         # Update product details
│   ├── placed_orders.php          # View customer orders
│   ├── users_accounts.php         # Manage user accounts
│   ├── messages.php               # Admin messaging
│   ├── register_admin.php         # Register new admin
│   └── update_profile.php         # Admin profile update
├── components/                     # Reusable components
│   ├── connect.php                # Database connection
│   ├── user_header.php            # User navigation header
│   ├── admin_header.php           # Admin navigation header
│   ├── user_logout.php            # User logout handler
│   ├── admin_logout.php           # Admin logout handler
│   ├── add_cart.php               # Shopping cart logic
│   └── footer.php                 # Footer component
├── css/                           # Stylesheets
│   ├── style.css                  # Main user stylesheet
│   └── admin_style.css            # Admin panel stylesheet
├── js/                            # JavaScript files
│   ├── script.js                  # Main user scripts
│   └── admin_script.js            # Admin panel scripts
├── images/                        # Image assets
├── home.php                       # Homepage
├── menu.php                       # Menu/products listing
├── category.php                   # Browse by category
├── search.php                     # Search results
├── quick_view.php                 # Quick product view
├── cart.php                       # Shopping cart page
├── checkout.php                   # Checkout page
├── orders.php                     # Order history
├── login.php                      # User login page
├── register.php                   # User registration
├── profile.php                    # User profile page
├── update_profile.php             # Update profile information
├── update_address.php             # Update delivery address
├── contact.php                    # Contact page
├── about.php                      # About page
├── food_db.sql                    # Database schema
└── README.md                      # This file
```

## Installation & Setup

### Prerequisites
- PHP 8.0 or higher
- MySQL/MariaDB database
- Web server (Apache, Nginx, etc.)
- Composer (optional, for dependency management)

### Step 1: Database Setup
1. Create a new MySQL database named `food_db`
2. Import the database schema:
   ```bash
   mysql -u root -p food_db < food_db.sql
   ```
3. The default admin account will be created:
   - **Username**: admin
   - **Password**: 6216f8a75fd5bb3d5f22b6f9958cdede3fc086c2 (SHA1 hash)

### Step 2: Configure Database Connection
Edit [components/connect.php](components/connect.php):
```php
$db_name = 'mysql:host=localhost;dbname=food_db';
$user_name = 'root';
$user_password = '';  // Add your database password if needed
```

### Step 3: Deploy Application
1. Copy the project files to your web server's document root (e.g., `htdocs` for Apache)
2. Ensure proper file permissions are set
3. Access the application via your web server

### Step 4: Access Application
- **User Interface**: `http://localhost/snack-bite/home.php`
- **Admin Panel**: `http://localhost/snack-bite/admin/admin_login.php`

## Usage Guide

### For Customers
1. **Register** a new account or **Login** with existing credentials
2. **Browse** products by category or use the search feature
3. **Add items** to shopping cart
4. **Checkout** and place an order
5. **Track orders** from your profile
6. **Manage profile** and delivery addresses

### For Administrators
1. **Login** to admin panel
2. **Dashboard**: View business overview and metrics
3. **Products**: Add new items or update existing products
4. **Orders**: Monitor and manage customer orders
5. **Users**: View and manage customer accounts
6. **Messages**: Communicate with customers

## Database Schema

The `food_db` database includes tables for:
- `admin` - Administrator accounts
- `cart` - Shopping cart items
- `users` - Customer accounts
- `products` - Food items catalog
- `orders` - Customer orders (structure in SQL file)
- And additional supporting tables

## Security Considerations

- Passwords are hashed using SHA1 (consider upgrading to more secure algorithms like bcrypt)
- Implement prepared statements to prevent SQL injection
- Add input validation and sanitization
- Use HTTPS in production
- Implement CSRF tokens for form submissions
- Set appropriate session timeouts

## Future Enhancements

- Payment gateway integration (Stripe, PayPal)
- Email notifications for orders
- Advanced analytics dashboard
- Restaurant/vendor multi-tenant support
- Mobile app development
- Real-time order tracking
- Rating and review system
- Promotional codes/discounts

## File Descriptions

| File | Purpose |
|------|---------|
| `home.php` | Main landing page with featured products |
| `menu.php` | Display all available food items |
| `category.php` | Filter products by category |
| `search.php` | Search results page |
| `cart.php` | Shopping cart management |
| `checkout.php` | Order placement and payment |
| `orders.php` | User order history |
| `profile.php` | User account information |
| `login.php` | User authentication page |
| `register.php` | New user registration |

## Troubleshooting

### Database Connection Issues
- Verify MySQL service is running
- Check database credentials in `components/connect.php`
- Ensure `food_db` database exists

### Session Issues
- Clear browser cookies
- Verify PHP sessions are enabled
- Check server session timeout settings

### File Upload Issues
- Verify image directory has write permissions
- Check file size limits in PHP configuration

## License

This project is provided as-is for educational and commercial use.

## Support

For issues or questions, please review the code comments in individual files or refer to the admin documentation.

---

**Last Updated**: April 2026
