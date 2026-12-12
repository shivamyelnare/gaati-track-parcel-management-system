# 📦 GaatiTrack – Parcel Tracking Management System

A web-based parcel tracking and management application developed using PHP and database technologies. GaatiTrack is designed to simplify parcel handling by bringing parcel records, branch information, staff details, user management, and shipment status updates into one centralized platform.

## 📌 About the Project

Managing parcels involves multiple activities, including registering shipments, maintaining branch information, coordinating staff, and keeping track of delivery progress.

**GaatiTrack** aims to make these activities easier through a centralized web application. It provides dedicated modules for managing parcels, branches, staff, and users, helping organize day-to-day parcel management operations.

The project focuses on making parcel-related information easier to maintain, access, and update.

## 🎯 Project Objectives

- Develop a centralized platform for parcel management.
- Simplify parcel registration and record maintenance.
- Organize branch and staff information.
- Provide functionality to manage users.
- Support parcel status updates and tracking-related operations.
- Reduce manual effort involved in maintaining parcel records.

## ✨ Key Features

Based on the available application modules:

- **Parcel Management:** Create and manage parcel records.
- **Parcel Status Management:** Update and manage parcel delivery statuses.
- **Branch Management:** Add, edit, and view branch information.
- **Staff Management:** Maintain staff records.
- **User Management:** Manage application users.
- **Administrative Operations:** Organize management activities through dedicated PHP modules.
- **Database Connectivity:** Connect the application to its database for storing and retrieving information.
- **AJAX Functionality:** Includes an AJAX module for asynchronous application operations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| PHP | Backend development |
| Database | Data storage and management |
| HTML5 | Web page structure |
| CSS3 | Styling and layout |
| JavaScript | Frontend interactions |
| AJAX | Asynchronous requests |
| XAMPP | Local development environment |

*Note: Confirm the exact database engine and frontend libraries from the source files before publishing this list.*

## 📂 Project Structure

```text
gaati-track/
│
├── assets/                 # Application assets
├── Credentials/            # Credential-related files (inspect before publishing)
├── Database/              # Database files
│
├── admin_class.php        # Administrative operations
├── ajax.php               # AJAX request handling
├── branch_list.php        # Branch listing
├── classes.php            # Application classes
├── db_connect.php         # Database connection
├── edit_branch.php        # Branch editing
├── edit_parcel.php        # Parcel editing
├── edit_result.php        # Result editing
├── edit_staff.php         # Staff editing
├── edit_user.php          # User editing
├── footer.php             # Common footer
├── header.php             # Common header
├── home.php               # Home page
├── index.php              # Application entry point
├── login.php               # Login module
├── manage_parcel_status.php # Parcel status management
├── manage_user.php        # User management
├── new_branch.php         # Branch creation
├── new_parcel.php         # Parcel registration
└── new_staff.php          # Staff creation
```

## ⚙️ Installation and Setup

Follow these steps to run GaatiTrack on your local machine.

### Prerequisites

- XAMPP or a compatible PHP development environment.
- PHP.
- A compatible database server.
- A modern web browser.

### Step 1: Clone the Repository

```bash
git clone https://github.com/shivamyelnare/gaati-track-parcel-management-system.git
```

### Step 2: Move the Project

Copy the project folder into your XAMPP `htdocs` directory.

```text
C:/xampp/htdocs/gaati-track/
```

### Step 3: Start the Local Server

Open XAMPP Control Panel and start the required services:

- Apache
- MySQL (if the application uses MySQL)

### Step 4: Configure the Database

1. Open phpMyAdmin at `http://localhost/phpmyadmin/`.
2. Create the database using the name expected by the application.
3. Import the database SQL file available in the `Database/` directory.
4. Configure the database connection in `db_connect.php`.

### Step 5: Run the Application

Open your browser and visit:

```text
http://localhost/gaati-track/
```

Follow the application's login process to access its available modules.

## 🔒 Security Considerations

- Do not upload database passwords or private credentials.
- Never publish real customer, parcel, or staff information.
- Keep sensitive configuration files out of the public repository.
- Use sample data when demonstrating the application.
- Review authentication and access-control logic before deployment.

## 🚀 Future Enhancements

Some improvements that could make the application more useful:

- Real-time parcel tracking updates.
- Unique tracking ID generation.
- Customer-facing shipment tracking.
- Email and SMS delivery notifications.
- Estimated delivery date calculation.
- Interactive branch and shipment dashboards.
- Improved mobile responsiveness.
- Enhanced authentication and role-based access control.

## 👨‍💻 Developer

**Shivam Yelnare**

B.Tech – Computer Science and Engineering

Interested in Software Development, Data Science, Data Analytics, Python, SQL, and Machine Learning.

- GitHub: https://github.com/shivamyelnare

## 📄 Project Purpose

This project is part of my practical learning and software development portfolio. It demonstrates my experience working with PHP-based web applications, database connectivity, and management-oriented application modules.

Thank you for visiting this repository! ⭐
