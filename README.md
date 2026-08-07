# 🏦 Bank Management System Using OOP

A **console-based Bank Management System** developed in **C++** to demonstrate the practical use of **Object-Oriented Programming (OOP)**, file handling, and the Standard Template Library (STL).

The system simulates basic banking operations through a **menu-driven console interface**. It supports multiple user roles and provides functionality for managing customers, accounts, transactions, cheque books, bank cards, and other banking services.

> 🎓 **Academic Project:** Developed for learning and demonstrating OOP concepts, file handling, and C++ programming fundamentals.

---

## 📌 Project Overview

The **Bank Management System** simulates the core operations of a simple banking environment.

The application uses **Object-Oriented Programming principles** to organize different banking entities into modules/classes. Data is stored in **text files**, allowing records to remain available even after the program is closed.

The entire project is implemented in a **single C++ source file** for simplicity and academic demonstration.

---

## ✨ Features

### 👤 Role-Based Access

* 🔐 Admin
* 👨‍💼 Employee
* 👤 Account Holder

### 🏦 Banking Operations

Users can:

* Add new records
* View existing records
* Search for records
* Update information
* Delete records
* Manage bank accounts
* Manage transactions
* Manage cheque books
* Manage bank cards
* Manage banking services

### 💾 File Handling

The system uses C++ file handling to store data in text files.

This provides **persistent storage**, meaning records remain available even after the application is closed.

### 🖥️ Console Interface

The application uses a simple **menu-driven console interface** for navigating through different banking operations.

---

## 🧩 System Modules

| Module                | Description                         |
| --------------------- | ----------------------------------- |
| 🔐 **Admin**          | Manage and control system records   |
| 👨‍💼 **Employee**    | Perform employee-related operations |
| 👤 **Account Holder** | Manage customer information         |
| 🏦 **Account**        | Create and manage bank accounts     |
| 💸 **Transactions**   | Manage banking transactions         |
| 📄 **Cheque Book**    | Manage cheque book records          |
| 💳 **Bank Card**      | Manage bank card information        |
| 🛎️ **Services**      | Manage available banking services   |

Most modules support basic **CRUD operations**:

> **C**reate → **R**ead → **U**pdate → **D**elete

---

## 🛠️ Technologies Used

* **C++**
* **Object-Oriented Programming (OOP)**
* **File Handling**
* **STL**

  * `vector`
  * `string`
  * `fstream`
* Console-based interface

---

## 🧠 OOP Concepts Demonstrated

This project demonstrates fundamental Object-Oriented Programming concepts, including:

* Classes and Objects
* Encapsulation
* Inheritance
* Polymorphism
* Abstraction
* Constructors
* Member Functions
* Access Specifiers

These concepts are used to model real-world banking entities and organize the system's functionality.

---

## 💾 Data Storage

The application uses **text files** for persistent data storage.

The system may maintain separate files for different types of records, such as:

```text
Admin Records
Employee Records
Account Holder Records
Account Records
Transaction Records
Cheque Book Records
Bank Card Records
Service Records
```

This provides a simple storage solution without requiring an external database.

---

## 🚀 Getting Started

### Prerequisites

Make sure you have a C++ compiler installed.

Recommended options include:

* GCC / MinGW
* G++
* Visual Studio
* VS Code
* Code::Blocks
* Dev-C++

---

## ▶️ How to Run

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd bank_management_system_using_oop
```

### 3. Compile the Program

```bash
g++ bank_management_system.cpp -o bank
```

### 4. Run the Program

**Windows:**

```bash
bank.exe
```

**Linux/macOS:**

```bash
./bank
```

---

## 🖥️ Example Workflow

```text
Start Program
      │
      ▼
 Select User Role
      │
 ┌────┼───────────────┐
 ▼    ▼               ▼
Admin Employee   Account Holder
 │       │              │
 ▼       ▼              ▼
Manage  Manage       Manage
Records Records      Accounts
 │       │              │
 └───────┼──────────────┘
         ▼
  Perform Operation
         │
         ▼
   Save Data to Files
         │
         ▼
        Exit
```

---

## ⚠️ Limitations

This project is primarily intended for **academic and educational purposes**.

Some limitations include:

* The complete system is implemented in a single `.cpp` file.
* Data is stored using text files instead of a database.
* The console interface is relatively simple.
* Commands such as `system("cls")` may be platform-dependent.
* The system is not intended for real banking or financial use.
* Advanced security features used by real banking systems are not implemented.

---

## 🔮 Future Improvements

Possible improvements include:

* 🗄️ Integrate MySQL or SQLite
* 🔐 Add stronger authentication and password protection
* 🧩 Separate classes into `.h` and `.cpp` files
* 🖥️ Develop a graphical user interface (GUI)
* 📊 Add transaction reports and account statements
* 🔒 Improve data validation and security
* 🧪 Add automated testing
* 🌐 Develop a web-based version
* 📱 Develop a mobile application
* 📋 Add detailed transaction history

---

## 📂 Project Structure

```text
bank_management_system_using_oop/
│
├── bank_management_system.cpp
├── README.md
└── data files/
```

> The exact data files may vary depending on the implementation and records generated while running the program.

---

## 🎯 Learning Objectives

This project demonstrates how C++ and OOP concepts can be applied to a real-world-inspired system.

### Concepts Practiced

* Designing classes for real-world entities
* Applying OOP principles
* Working with file streams
* Using STL containers
* Implementing CRUD operations
* Building menu-driven applications
* Managing persistent data
* Developing a larger C++ program

---

## 👨‍💻 Author

**Amna Afzal**

Developed as an academic C++ project focused on **Object-Oriented Programming and File Handling**.

---

## ⭐ Support

If you find this project useful for learning **C++ or OOP**, consider giving the repository a ⭐.

---

## 📜 License

This project is intended for **educational and academic purposes**. You are welcome to study, modify, and improve the code for learning.
