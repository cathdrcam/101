# Repairatory

**A Console-Based Repair Shop Service and Job Order Management System**

## Project Overview

Repairatory is a C++ console-based program designed to help repair shops organize customer records and repair job orders. It provides a centralized way to manage customer information, record repair requests, monitor job order statuses, and generate summary reports.

This project was developed as the final project for **CC 101 – Computer Programming** at Batangas State University – The National Engineering University, JPLPC-Malvar Campus.

## System Features

### 1. Customer Management
- Add new customer records.
- View the list of registered customers.
- Edit existing customer information.
- Delete customer records.
- Automatically generate unique Customer IDs.

### 2. Job Order Management
- Create new job orders for registered customers.
- View all recorded job orders.
- Update the status of existing job orders.
- Delete job orders.
- Automatically generate unique Job Order Numbers.

Each job order contains the customer's ID, device type, brand or model, and reported issue.

### 3. Search and Sorting
- Search for customers using their Customer ID or name.
- View job orders associated with a selected customer.
- Search for job orders using their Job Order Number.
- Sort or group job orders according to repair status or device type.

### 4. Summary Reports
- Display the total number of job orders.
- Show the number and percentage of job orders under each repair status.
- Present open and finished job order counts.
- Display job order summaries based on device type.
- Provide customer-related statistics.

### 5. File Handling
- Automatically save customer and job order records whenever changes are made.
- Load previously saved records when the program starts.
- Store records in separate text files: `customers.txt` and `joborders.txt`.

## Repair Status

Every job order follows these statuses:

- **Pending** – The job order has been created and is awaiting repair.
- **In Progress** – The repair work is currently ongoing.
- **Completed** – The repair work has been finished.
- **Released** – The repaired device has been returned to the customer.

## Device Categories

Repairatory supports the following device types:

- Phone
- Laptop
- Tablet
- Other

## System Requirements

- C++ compiler (GCC or compatible compiler)
- Windows, Linux, or macOS
- Terminal or command-line environment

## How to Compile and Run

Compile the source file using a C++ compiler:

```bash
g++ "FINALS FINAL.cpp" -o repairatory
```

Run the compiled program:

**Windows**
```bash
repairatory.exe
```

**Linux/macOS**
```bash
./repairatory
```

## How to Use the Program

1. Run the program.
2. Press Enter on the welcome screen.
3. Select an option from the main menu by entering its corresponding number.
4. Add a customer before creating a job order.
5. Follow the prompts to manage customer records and job orders.
6. Use the search, sorting, and summary report features as needed.
7. Select the Exit option to save the records and close the program.

## Data Storage

The program uses text files to store records locally.

- `customers.txt` – Stores customer IDs, names, and telephone numbers.
- `joborders.txt` – Stores job order numbers, customer IDs, repair statuses, device types, models, and reported issues.

The program does not require an internet connection or an external database.

## Program Concepts Used

The system applies fundamental C++ programming concepts, including:

- Variables and data types
- Operators
- Conditional statements
- Loops
- Functions
- One-dimensional and two-dimensional arrays
- Linear searching
- Bubble sorting
- File handling using `ifstream` and `ofstream`
- Input validation

## System Limitations

- Supports a maximum of 100 customer records and 200 job orders.
- Text entries have a maximum character limit of 40.
- Customers with existing job orders cannot be deleted until their associated job orders are removed.
- Records are stored locally on the computer where the program is running.
- The system is limited to a console-based interface.
- It does not include automatic verification of entered information.

## Possible Future Improvements

Future versions of Repairatory may include:

- Database integration for more organized data storage.
- A graphical user interface.
- Multi-device access.
- Inventory and spare parts management.
- Billing and payment management.
- More detailed reports and analytics.

## Project Developers

**BSIT 1112**

- Alvarez, Hannah Mae T.
- Del Rosario, Cathryn Angel M.
- Dela Cruz, Shane Kimberly O.
- Olazo, Katrine Anne V.
- Tocino, Raniel L.

**Batangas State University – The National Engineering University**  
JPLPC-Malvar Campus

**CC 101 – Computer Programming**
