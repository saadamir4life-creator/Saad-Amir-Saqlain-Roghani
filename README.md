# Saad-Amir-Saqlain-Roghani

##📌 Description of the Store Management System Code

This Python program is a simple but professional Store Management System designed to manage basic retail shop operations such as adding products, managing stock, processing sales, and generating reports. It uses file handling (JSON) to store data permanently, making it more realistic like a small database system.

🧠 How the System Works

The program maintains two main data structures:

products → stores all item details (name, cost price, selling price, stock quantity)
sales → stores all completed sales records (for profit and history tracking)

All data is saved in a file named store.json, so information is not lost after closing the program.

⚙️ Working of the Code
1. Add Product

This function allows the user to add a new product by entering:

Product ID
Name
Cost Price
Selling Price
Stock Quantity

The product is stored in the inventory system.

2. Stock IN

This function increases the stock of an existing product when new inventory arrives.

3. Sell Product

This is the main operational function. It:

Reduces product stock
Calculates total bill (selling price × quantity)
Calculates profit
Stores the sale record with timestamp
Generates a simple bill output
4. Show Inventory

Displays all available products with:

Product ID
Name
Current stock
Selling price

This helps in tracking available items in the store.

5. Sales Report

Shows complete sales history including:

Date & time of sale
Product name
Quantity sold
Total sales amount
Profit earned

It also calculates total profit of the store.

6. Data Persistence

The system uses a JSON file (store.json) to save:

Product data
Sales history

This makes the system persistent like a real database.
