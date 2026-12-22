# Pharmacy Management System (`PharmacyApp`)

A desktop Database Management System built with **C# Windows Forms (.NET 10)** and **Microsoft SQL Server (SSMS)**.

## Project Structure

```text
PharmacyApp/
├── main1.sql                # Database schema (5 tables, constraints) & sample data
├── main2.sql                # Reporting & verification SQL queries
├── PharmacyApp.slnx         # Visual Studio solution file
└── PharmacyApp/
    ├── PharmacyApp.csproj   # .NET 10 WinForms project (net10.0-windows)
    ├── Program.cs           # Application entry point
    ├── Db.cs                # SQL Server connection & database helper
    ├── Theme.cs             # Shared UI theme & styling helpers
    ├── LoginForm.cs         # User authentication screen
    ├── Form1.cs             # Main dashboard / workspace
    ├── Form1.Designer.cs    # Main form layout definitions
    ├── Form1.resx           # Main form resources
    ├── SalesForm.cs         # Sales & billing form
    ├── SalesForm.resx       # Sales form resources
    ├── ReportsForm.cs       # Reports & summaries view
    └── ContactForm.cs       # Contacts / supplier & customer management
```
## Database Overview (`PharmacyDB`)

Defined in `main1.sql`:

* **Tables (5):** `Users`, `Suppliers`, `Medicines`, `Customers`, `Sales`
* **Constraints:** Primary keys, foreign keys (`Medicines → Suppliers`, `Sales → Customers` & `Medicines`), unique constraints (`Username`, `Suppliers.Phone`, `Medicines.Name`), and `CHECK` constraints (`Role IN ('Admin', 'Cashier')`, `Price > 0`, `Stock >= 0`, `Quantity > 0`).
* **Seed Data:** 2 staff accounts, 3 suppliers, 10 medicines, 4 customers (including Walk-in), and 5 sample sales records.

Queries in `main2.sql`:

1. Sales history (multi-table `JOIN` with line totals, newest first)
2. Stock status (`CASE` flagging `Stock < 10` as `'Low'`)
3. Best sellers (`GROUP BY` / `HAVING` ordered by units sold)
4. Never-sold medicines (`NOT IN` subquery)
5. Expired or expiring within 30 days (`DATEADD` & `GETDATE()`)

## Quick Setup

### 1. Create the Database in SSMS

1. Open **SQL Server Management Studio (SSMS)** and connect to your local SQL Server instance (e.g., `localhost\SQLEXPRESS`).
2. Open `main1.sql` and press **F5** to create `PharmacyDB`, build all tables, and insert seed data.
3. *(Optional)* Open `main2.sql` and press **F5** to run the reporting queries.

### 2. Run the Application

1. Open `PharmacyApp.slnx` in **Visual Studio** (with the **.NET desktop development** workload and **.NET 10 SDK**).
2. Update the connection string in `PharmacyApp/Db.cs` if your SQL Server instance name differs.
3. Press **F5** to build and run (`Microsoft.Data.SqlClient` restores automatically).

## Default Accounts

* **Admin:** `admin` / `admin123`
* **Cashier:** `cashier` / `cash123`

```[cite: 1, 5, 6, 7]

```
