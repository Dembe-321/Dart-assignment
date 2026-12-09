# SmartMart Retail Inventory Management App

**Course:** Technical Programming IIA (TPG226C)  
**Institution:** Central University of Technology (CUT)  
**Qualification:** Diploma in Information Technology  
**Project Due Date:** 14 October 2026  

## 📝 Project Overview
This project is a Flutter-based mobile application designed for **SmartMart Retailers**, a small retail store. The app replaces their manual stock recording system by allowing staff to view, add, edit, and delete product information easily. 

The application implements local data persistence using `dart:io` to read and write product data to a simple text file (`products.txt`), completely bypassing the need for a database.

## 👥 Group Members
*Below is the list of the development team members:*

| Student Name | Student Number |
 Kamohelo Nthoesane - 223065504
 Oratiloe Monyamane - 224007459
 Kamohelo Thabane - 225010391
 Koketso Moroane - 225012938
 Reneilwe Daluxolo - 225033516
 Lawrence Koma - 225072789
 Katleho Maga - 225059841


## ✨ Features Implemented
- **Home Screen:** Displays a dynamic list of products using `ListView.builder` with custom `Card` widgets. Includes a FloatingActionButton (FAB) to add new products.
- **Product Detail Screen:** Shows full product information (image, code, name, price, quantity, and status) with options to Edit or Delete.
- **Add/Edit Screen:** A comprehensive form with validation for adding new items or modifying existing ones.
- **Form Validation:** Ensures that product codes and names are not empty, prices are valid numbers greater than zero, and quantities are valid non-negative integers.
- **Delete Confirmation:** Uses an `AlertDialog` to prevent accidental deletion of products from both the Home and Detail screens.
- **Local File I/O:** Automatically reads from and writes to a `products.txt` file to ensure data is saved even after the app is closed.

## 🛠️ Tech Stack & Architecture
- **Framework:** Flutter
- **Language:** Dart
- **Data Persistence:** `dart:io` (Local File System)
- **UI Components:** `ListView`, `Card`, `CircleAvatar`, `Form`, `DropdownButtonFormField`, `TextFormField`.

## 📁 Project Structure
```text
lib/
│
├── models/
│   └── product.dart          # The Product data model class
│
├── screens/
│   ├── product_list_screen.dart    # Home Screen
│   ├── product_detail_screen.dart  # Detail View
│   └── add_edit_product_screen.dart # Form for CRUD operations
│
└── main.dart                 # Application entry point
assets/
└── images/                   # Local product images (e.g., coke.png, bread.png)
data/
└── products.txt              # Local text file for data storage

How to Run the Application
1. Ensure you have Flutter installed and configured on your machine.
2. Clone this repository or extract the ZIP file.
3. Open the terminal and navigate to the project directory.
4. Run flutter pub get to install dependencies.
5. Run flutter run to launch the app on your emulator or physical device.
