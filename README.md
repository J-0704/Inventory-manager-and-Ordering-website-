## About The Project

West Lake Performance Tyres – Limbang is an e-commerce website developed as a Diploma Final Year Project. The project focuses on creating an online platform for a tyre business to showcase its products and provide customers with easier access to tyre information.

The website is designed to help customers browse available tyre products, view product details and prices, and explore the products offered by the business.

The project also aims to improve the business's online presence by providing a digital platform where customers can conveniently access product information without having to visit the physical store.

### Project Objectives

- Develop an online platform for West Lake Performance Tyres.
- Display tyre products with their descriptions and pricing.
- Provide customers with an easier way to browse available products.
- Improve the business's online presence.
- Apply web development knowledge and practical programming skills in a real-world business scenario.

### Main Purpose

To provide a simple and accessible online platform for West Lake Performance Tyres in Limbang, making it easier for customers to discover and learn about the tyre products offered by the business.

## Technologies Used

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** PHP
- **Mobile Application:** Flutter & Dart
- **Database:** MySQL
- **Local Server:** XAMPP
- **Database Management:** phpMyAdmin
- **Development Tools:** Visual Studio Code, Android Studio

## Project Structure

```text
westlake_mobile/
│
├── Flutter Mobile Application
│   ├── lib/
│   ├── android/
│   ├── assets/
│   └── pubspec.yaml
│
├── Backend / Website
│   ├── PHP files
│   ├── API files
│   └── Database files
│
└── README.md
```

*Note: Update the folder structure above to match the actual project.*

## Requirements

Before starting, make sure you have installed:

1. [Flutter SDK](https://docs.flutter.dev/get-started/install)
2. [Dart SDK](https://dart.dev/get-dart)
3. [Android Studio](https://developer.android.com/studio)
4. [Visual Studio Code](https://code.visualstudio.com/)
5. [XAMPP](https://www.apachefriends.org/)

## Getting Started

### 1. Clone the Repository

Open your terminal and run:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project folder:

```bash
cd westlake_mobile
```

### 2. Set Up XAMPP

1. Open the XAMPP Control Panel.
2. Start Apache.
3. Start MySQL.
4. Place the backend project files inside the XAMPP `htdocs` directory.

Example:

```text
C:\xampp\htdocs\westlake_mobile
```

### 3. Set Up the Database

1. Open your browser.
2. Navigate to `http://localhost/phpmyadmin`.
3. Create the required database.
4. Import the provided SQL database file if available.
5. Update the database connection settings in the PHP configuration file.

Example database configuration:

```php
$host = "localhost";
$username = "root";
$password = "";
$database = "your_database_name";

$conn = mysqli_connect($host, $username, $password, $database);
```

### 4. Configure Flutter

Open a new terminal in the Flutter project directory.

Download the required dependencies:

```bash
flutter pub get
```

Check your Flutter environment:

```bash
flutter doctor
```

### 5. Configure API Connection

Make sure the API URL in the Flutter application points to your local backend.

For Android Emulator, the local computer's localhost can usually be accessed using:

```text
http://10.0.2.2/
```

For a physical Android device, use your computer's local IP address instead.

Update the API URL according to your backend folder and API configuration.

### 6. Run the Application

Connect an Android device or start an Android emulator.

Run:

```bash
flutter run
```

The Flutter application should now launch on your selected device.

## Running the Website

Make sure Apache and MySQL are running in XAMPP.

Open your browser and access:

```text
http://localhost/westlake_mobile/
```

Adjust the URL according to your actual backend folder structure.

## Troubleshooting

**Flutter dependencies issue**

```bash
flutter clean
flutter pub get
```

**Database connection issue**

- Check whether MySQL is running.
- Verify the database name and connection credentials.
- Make sure the required database has been imported.

**API connection issue**

- Check whether Apache is running.
- Verify the API URL.
- Ensure the emulator or mobile device can access the local server.

## Project Information

| Details | Description |
|---|---|
| Project | West Lake Performance Tyres – Limbang |
| Project Type | Final Year Project |
| Application | Web & Mobile E-Commerce |
| Mobile Framework | Flutter |
| Backend | PHP |
| Database | MySQL |

## Author

Developed as part of a Diploma Final Year Project.

## License

This project was developed for academic purposes.
