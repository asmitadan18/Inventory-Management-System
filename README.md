# Inventory Management System

A console-based **Inventory Management System** developed in **C++** that allows users to efficiently manage product records and inventory through a simple menu-driven interface.

## Features

- ➕ Add new products to the inventory
- 📋 View all available products
- 🔍 Search products by name
- ✏️ Update product stock quantities
- ❌ Delete products from the inventory
- 💾 Save inventory data to a CSV file (`inventory.csv`)
- 🖥️ Easy-to-use console interface

## Technologies Used

- C++
- Standard Template Library (STL) - `vector`
- File Handling (`fstream`)
- String Processing
- Functions
- Loops & Conditional Statements
- Formatted Output (`iomanip`)

## Project Structure

```
Inventory-Management-System/
│── main.cpp
│── inventory.csv      # Generated after saving inventory
└── README.md
```

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/Inventory-Management-System.git
   ```

2. Compile the program:
   ```bash
   g++ main.cpp -o inventory
   ```

3. Run the executable:
   ```bash
   ./inventory
   ```

   On Windows:
   ```bash
   inventory.exe
   ```

## Learning Outcomes

This project demonstrates practical use of:

- Dynamic data storage using vectors
- Modular programming with functions
- File handling for data persistence
- User input validation and processing
- CRUD (Create, Read, Update, Delete) operations
- Menu-driven application development

## Future Enhancements

- Load inventory automatically from a CSV file at startup
- Unique Product ID support
- Category-based product management
- Low-stock alerts
- Sales and billing module
- Login authentication
- Database integration (MySQL/SQLite)
- Graphical User Interface (GUI)

## License

This project is created for educational and learning purposes.
