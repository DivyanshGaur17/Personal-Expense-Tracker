# 💰 Personal Expense Tracker

A desktop-based Personal Expense Tracker developed using Java, JDBC, MySQL, and Swing. The application helps users manage daily expenses efficiently by allowing them to add, update, view, and delete expense records while organizing them into categories.

## 🚀 Features

- Add new expenses
- View all recorded expenses
- Update existing expense details
- Delete expense records
- Manage expense categories
- Store data securely in MySQL database
- User-friendly graphical interface using Java Swing
- DAO-based architecture for better code organization

## 🛠️ Tech Stack

- Java
- JDBC
- MySQL
- Java Swing
- Maven
- DAO Design Pattern

## 📂 Project Structure

```
src
├── main
│   ├── java
│   │   ├── dao
│   │   ├── gui
│   │   ├── model
│   │   ├── util
│   │   └── Main.java
```

## 🗄️ Database Design

### Category Table

| Column Name | Type |
|------------|------|
| id | INT |
| category_name | VARCHAR |

### Expense Table

| Column Name | Type |
|------------|------|
| id | INT |
| amount | DOUBLE |
| description | VARCHAR |
| category_id | INT |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

## ⚙️ How It Works

1. User enters expense details.
2. Application validates the input.
3. JDBC establishes a connection with MySQL.
4. Expense data is stored in the database.
5. Users can retrieve, update, or delete records through the GUI.

## 🎯 Learning Outcomes

Through this project, I gained hands-on experience with:

- JDBC Connectivity
- CRUD Operations
- MySQL Database Integration
- Java Swing GUI Development
- DAO Design Pattern
- Exception Handling
- Object-Oriented Programming (OOP)

## 📸 Application Modules

### Expense Management
- Add Expense
- View Expense
- Update Expense
- Delete Expense

### Category Management
- Create Category
- View Categories
- Update Categories
- Delete Categories

## 🔮 Future Enhancements

- Monthly Expense Reports
- Budget Tracking
- Expense Analytics Dashboard
- Export Data to Excel/PDF
- User Authentication
- Charts and Graphs

## 👨‍💻 Author

**Divyansh Gaur**

GitHub: https://github.com/DivyanshGaur17

---

⭐ If you found this project useful, feel free to star the repository.
