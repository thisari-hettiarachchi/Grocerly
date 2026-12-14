# 🛒 Grocerly – Online Grocery Shopping & Delivery Platform

Grocerly is a responsive web-based grocery shopping and delivery application built with PHP and MySQL, designed to make online grocery shopping simple, convenient, and accessible.

Customers can explore grocery products, browse categories, manage shopping carts and wishlists, and place orders online. Sellers have access to a dedicated administration panel to manage products, customers, sellers, orders, and customer inquiries.

With separate customer and seller experiences, Grocerly provides a convenient platform for managing online grocery shopping and store operations. 🥬

## ✨ Key Features

### 🛍️ Customer Shopping Experience
- Browse available grocery products.
- Explore products by category.
- View product information and images.
- Search and discover grocery items.
- Enjoy a responsive shopping interface.

### 🛒 Shopping Cart & Wishlist
- Add products to the shopping cart.
- Update and manage cart items.
- Save favourite products to a wishlist.
- Review selected products before checkout.

### 📦 Order Management
- Place grocery orders online.
- Complete the checkout process.
- View previous orders.
- Track order statuses.
- Access order history through the customer account.

### 👤 Customer Account Management
- Register and sign in.
- Manage customer profile information.
- Update personal details.
- Access shopping and order information.

### 🏪 Seller & Admin Panel
- Dedicated seller registration and login.
- Dashboard with store statistics.
- Add, edit, view, and deactivate products.
- Manage customer accounts.
- Manage seller accounts.
- View and update customer orders.
- Read and manage customer messages.

### 📩 Communication & Engagement
- Contact form for customer inquiries.
- Newsletter subscription functionality.
- Customer message management through the seller panel.

### 📱 Responsive User Interface
- Responsive customer-facing pages.
- Organized product listings and categories.
- Shared PHP components.
- Interactive browser-side functionality.
- Consistent styling across the application.

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| PHP | Server-side development and application logic |
| MySQL / MariaDB | Relational database management |
| PDO | Database connectivity and queries |
| HTML5 | Web page structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Client-side interactions |
| SweetAlert2 | Interactive alerts and notifications |
| Font Awesome | Interface icons |
| Boxicons | Additional UI icons |
| XAMPP | Local development environment |

## 📋 Prerequisites

Before running Grocerly, make sure you have:

- XAMPP or another Apache/PHP/MySQL environment.
- PHP 8.0 or newer.
- MySQL or MariaDB.
- PHP PDO MySQL extension enabled.
- A modern web browser.

## 📁 Project Structure

Grocerly follows a simple PHP project structure that separates customer pages, seller/admin functionality, reusable components, frontend resources, and uploaded media.

```text
Grocerly/
│
├── admin panel/              # Seller and admin management pages
│
├── components/               # Shared PHP components
│   │                          # Database connection
│   │                          # Headers, footer and alerts
│
├── css/                      # Application stylesheets
│
├── images/                   # Banners, categories and UI images
│
├── js/                       # Frontend JavaScript files
│
├── uploaded_files/           # Product and profile images
│
├── videos/                   # Demonstration media
│
├── home.php                  # Customer landing page
├── shop.php                  # Product listing and browsing
├── cart.php                  # Shopping cart
├── checkout.php              # Checkout process
├── order.php                 # Customer order history
│
├── grocelry.sql              # Database schema and sample data
│
└── README.md                 # Project documentation
```

## 🚀 Getting Started

Follow these steps to run Grocerly on your local machine.

### 1. Set Up the Project

Clone or download the repository into your XAMPP `htdocs` directory.

```bash
git clone <repository-url>
```

Place the project inside:

```text
C:\xampp\htdocs\Grocerly
```

Open the XAMPP Control Panel and start:

- Apache
- MySQL

### 2. Create the Database

1. Open phpMyAdmin: http://localhost/phpmyadmin
2. Create a new database named:

```text
Grocerly
```

3. Select the database.
4. Navigate to the **Import** tab.
5. Upload `grocelry.sql`.
6. Execute the import.

This will create the database tables and insert the included sample data.

### 3. Configure the Database Connection

Open the following file:

```text
components/connect.php
```

The default XAMPP database configuration is:

```php
$db_name = 'mysql:host=localhost;dbname=Grocerly';
$user_name = 'root';
$user_password = '';
```

Update the database host, name, username, and password if your local MySQL configuration is different.

### 4. Run the Application

Open the customer-facing application:

```text
http://localhost/Grocerly/home.php
```

To access the seller/admin panel:

```text
http://localhost/Grocerly/admin%20panel/login.php
```

The `%20` represents the space in the `admin panel` directory name.

## 🔑 Sample Login Credentials

The included SQL database contains sample accounts for demonstration purposes.

| Role | Email | Password |
|---|---|---|
| Customer | `testuser@gmail.com` | `test` |
| Seller | `testadmin@gmail.com` | `admin` |

You can also register new customer or seller accounts through the corresponding registration pages.

> ⚠️ **Security Note:** These credentials are intended for local development and demonstration only. Replace or remove sample accounts before deploying the application.

## 🗄️ Database Structure

Grocerly uses MySQL/MariaDB to store customer, seller, product, shopping, and order information.

The database includes the following tables:

| Table | Purpose |
|---|---|
| `users` | Customer account information |
| `sellers` | Seller account information |
| `product` | Grocery product details |
| `cart` | Customer shopping cart items |
| `wishlist` | Saved customer products |
| `orders` | Customer order information |
| `message` | Customer inquiries and messages |
| `newsletter` | Newsletter subscriptions |

The database can be initialized using the included `grocelry.sql` file.

## ⚙️ Development Notes

- 🔐 PHP sessions are used to identify authenticated customers and sellers.
- 🖼️ Product images are stored and accessed through `uploaded_files/`.
- 🏪 Seller management pages are located inside `admin panel/`.
- 🗄️ PDO is used for MySQL database connectivity.
- 🧩 Shared application components are maintained inside `components/`.
- 💻 The application is primarily intended for local development and educational use.

## 🔧 Troubleshooting

### Database Connection Failed

- Confirm that MySQL is running in XAMPP.
- Verify that the `Grocerly` database exists.
- Ensure `grocelry.sql` was imported successfully.
- Check the database credentials in `components/connect.php`.
- Ensure the PDO MySQL extension is enabled.

### Images or Styles Are Not Loading

- Confirm that the project folder is named `Grocerly`.
- Ensure the project is inside XAMPP's `htdocs` directory.
- Verify the image and stylesheet paths.
- Access the application through `localhost`, not by opening PHP files directly.

### Admin Panel Returns a 404 Error

Use the correct URL with the encoded space:

```text
http://localhost/Grocerly/admin%20panel/login.php
```

Also verify that the `admin panel` directory exists in the project root.

## 👥 Contributors

This project was collaboratively developed by:

- [Thisari Hettiarachchi](https://github.com/thisari-hettiarachchi)
- [Pramila Shanuka](https://github.com/Shanu200)
- [Umesh Wickramaarachchi](https://github.com/umeshwickramaarachchi)
- [Malindi Ruprabha](https://github.com/malindiruprabha)
- [Chanchala Jeewanthi](https://github.com/chanchala0112)

## 💬 Feedback & Contributions

Suggestions, feedback, and contributions are always welcome!

Feel free to open an issue or submit a pull request to improve Grocerly.

🤝 Contributing

Contributions, suggestions, and improvements are welcome!

Fork the repository.

Create a feature branch.

Implement your changes.

Commit and push your changes.

Open a Pull Request.

⭐ If you find Melody Masters interesting, consider giving the repository a star!

<div align="center">

### 🥦 Fresh Choices. Easy Shopping. Happy Living.

**Your everyday grocery shopping, made simpler!** 💚

Built with ❤️ using PHP, MySQL, HTML, CSS and JavaScript.

</div>
