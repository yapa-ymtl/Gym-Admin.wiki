# Database Schema
The database stores information about gym members, payments, attendance, and reports.
Let's focus on **database schema design** for the app. Here’s an **initial outline** based on  app’s features:  

---

## **🏋️ Gym Management Database Schema**  
### **📌 Main Tables & Relationships**  

### 1️⃣ **`members`** (Stores member details)  
| Column Name     | Data Type      | Constraints             | Description |
|----------------|---------------|-------------------------|-------------|
| `id`          | `INTEGER`      | `PRIMARY KEY AUTOINCREMENT` | Unique ID for each member |
| `first_name`  | `TEXT`         | `NOT NULL`              | First name of member |
| `last_name`   | `TEXT`         | `NOT NULL`              | Last name of member |
| `phone`       | `TEXT`         | `UNIQUE`                | Contact number |
| `email`       | `TEXT`         | `UNIQUE` (Optional)     | Email address |
| `dob`         | `DATE`         | `NULLABLE`              | Date of birth |
| `join_date`   | `DATE`         | `DEFAULT CURRENT_DATE`  | Date of membership start |
| `membership_type` | `TEXT`      | `NOT NULL`              | (Monthly/Annual) |
| `status`      | `TEXT`         | `DEFAULT 'active'`      | Active/Inactive |

---

### 2️⃣ **`payments`** (Tracks member payments)  
| Column Name     | Data Type  | Constraints               | Description |
|----------------|-----------|---------------------------|-------------|
| `id`          | `INTEGER`  | `PRIMARY KEY AUTOINCREMENT` | Unique payment ID |
| `member_id`   | `INTEGER`  | `FOREIGN KEY` (`members.id`) | Member who made the payment |
| `amount`      | `REAL`     | `NOT NULL`                | Payment amount |
| `payment_date` | `DATE`    | `DEFAULT CURRENT_DATE`    | Date of payment |
| `next_due_date` | `DATE`   | `NOT NULL`                | Next payment due date |

---

### 3️⃣ **`attendance`** (Tracks gym attendance)  
| Column Name    | Data Type  | Constraints               | Description |
|---------------|-----------|---------------------------|-------------|
| `id`         | `INTEGER`  | `PRIMARY KEY AUTOINCREMENT` | Unique entry ID |
| `member_id`  | `INTEGER`  | `FOREIGN KEY` (`members.id`) | Member attending |
| `check_in`   | `DATETIME` | `DEFAULT CURRENT_TIMESTAMP` | Check-in time |
| `check_out`  | `DATETIME` | `NULLABLE`                 | Check-out time |

---

### 4️⃣ **`settings`** (Stores app settings like database location)  
| Column Name  | Data Type | Constraints | Description |
|-------------|----------|-------------|-------------|
| `key`       | `TEXT`   | `PRIMARY KEY` | Setting name (e.g., "database_path") |
| `value`     | `TEXT`   | `NOT NULL`    | Setting value |

---

### **🔄 Relationships**
- `payments.member_id` → `members.id` (1-to-Many)
- `attendance.member_id` → `members.id` (1-to-Many)

