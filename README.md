🏋️ GYM Management System (PHP + MySQL)

A web-based Gym Management System built with PHP and MySQL. This system allows admins to manage gym packages, categories, bookings, and members, while users can register, book packages, and manage their profiles.

📂 Project Structure

gym/ – Main project folder

index.php – Homepage

login.php / registration.php – User login & registration

profile.php – User profile management

booking-details.php, Booking-History.php – Booking management

admin/ – Admin panel with options to add/edit packages, categories, posts, and view bookings

Readme.txt – Original project instructions (if any)

🚀 Features

User registration & login system

Manage gym packages and categories

Book gym sessions and view booking history

Admin dashboard for managing:

Categories

Packages

Posts

Users & Bookings

Password change & secure logout functionality

⚙️ Requirements

XAMPP/WAMP/LAMP server with:

PHP 7.4+

MySQL/MariaDB

Web browser (Chrome/Firefox recommended)

🖥️ How to Open & Access
Step 1: Setup Project Files

Extract the ZIP file.

Copy the folder GYM-Management-System-using-PHP/gym into your local server directory:

For XAMPP: htdocs/

For WAMP: www/

Step 2: Setup Database

Open phpMyAdmin (http://localhost/phpmyadmin
).

Create a new database, e.g., gym_db.

Import the SQL file if provided (check inside the project folder for a .sql file).

Step 3: Configure Database Connection

Open gym/includes/config.php (or similar file).

Update the database credentials:

$host = "localhost";
$user = "root";
$password = "";
$database = "gym_db";
$con = mysqli_connect($host, $user, $password, $database);


Save the file.

Step 4: Run the Project

Start Apache and MySQL from XAMPP/WAMP.

Open your browser and go to:

http://localhost/gym/


Use the system as:

User → Register/Login to manage bookings.

Admin → Access the admin panel at:

http://localhost/gym/admin/


(Default credentials may be provided in the database or project files.)

📖 Notes

Make sure Apache and MySQL services are running before accessing the project.

You can customize packages, categories, and posts via the admin panel.

If database import file (.sql) is missing, you may need to create tables manually from PHP code.
