# 🧩 MySQL Subqueries Practice – Little Lemon

## 📌 Project Overview
This project demonstrates the use of **subqueries in SQL** to solve advanced database queries.  
The practice uses the **Little Lemon restaurant** database with menu items, menus, bookings, and table orders.  

The exercises cover:
- **Subqueries with comparison operators** (`>`, `=`, `ALL`)
- **Correlated subqueries** with `EXISTS` / `NOT EXISTS`
- **Real-world scenarios**: filtering bookings, menu items, and guest orders

---

## 🏢 Industry Context
**Little Lemon** is a family-owned Mediterranean restaurant expanding its digital systems.  
The restaurant needs efficient database queries to:
- Track and filter bookings by time.  
- Identify higher-priced items compared to menu categories.  
- Find items associated with specific cuisines.  
- Detect menu items never ordered by customers.  

---

## 🎯 Why Does This Matter?
Subqueries are a **powerful tool in SQL** because they allow you to solve problems that cannot be handled with a single straightforward query.  

For Little Lemon, subqueries make it possible to:  
- **Compare guest bookings dynamically** (e.g., who booked after a specific customer).  
- **Analyze menu pricing** relative to categories like Starters and Desserts.  
- **Connect cuisine-specific items** to broader menu strategies.  
- **Detect unused or unpurchased items**, helping the business optimize menu offerings.  

In real-world applications, these techniques improve **decision-making**, **operational efficiency**, and **business insights**, turning raw data into actionable intelligence.  

---

## 🖼 Tables Created

### **1. MenuItems Table**
Stores menu item details with type and price.

| Column Name | Data Type    | Constraints          |
|-------------|-------------|----------------------|
| ItemID      | INT         | PRIMARY KEY, NOT NULL|
| Name        | VARCHAR(200)| NOT NULL             |
| Type        | VARCHAR(100)| NOT NULL             |
| Price       | INT         | NOT NULL             |

---

### **2. Menus Table**
Links menu items with cuisines.

| Column Name | Data Type    | Constraints                     |
|-------------|-------------|---------------------------------|
| MenuID      | INT         | PRIMARY KEY (MenuID, ItemID)    |
| ItemID      | INT         | FOREIGN KEY → MenuItems(ItemID) |
| Cuisine     | VARCHAR(100)| NOT NULL                        |

---

### **3. Bookings Table**
Stores guest reservations.

| Column Name     | Data Type     | Constraints          |
|-----------------|--------------|----------------------|
| BookingID       | INT          | PRIMARY KEY, NOT NULL|
| TableNo         | INT          | NOT NULL             |
| GuestFirstName  | VARCHAR(100) | NOT NULL             |
| GuestLastName   | VARCHAR(100) | NOT NULL             |
| BookingSlot     | TIME         | NOT NULL             |
| EmployeeID      | INT          | NOT NULL             |

---

### **4. TableOrders Table**
Tracks guest orders and billing.

| Column Name | Data Type | Constraints                       |
|-------------|----------|-----------------------------------|
| OrderID     | INT      | PRIMARY KEY (OrderID, TableNo)    |
| TableNo     | INT      | NOT NULL                          |
| MenuID      | INT      | FOREIGN KEY → Menus(MenuID)       |
| BookingID   | INT      | FOREIGN KEY → Bookings(BookingID) |
| BillAmount  | INT      | NOT NULL                          |
| Quantity    | INT      | NOT NULL                          |

