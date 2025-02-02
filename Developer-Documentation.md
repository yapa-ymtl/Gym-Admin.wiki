# Database Schema
The database stores information about gym members, payments, attendance, and reports.

### **1️⃣ `members` Table**
| Column Name | Data Type | Constraints | Description |
| :---: | :---: | :---: | :---: |
| `id` | INTEGER | PRIMARY KEY AUTOINCREMENT | Unique ID for each member |
| `name` | TEXT | NOT NULL | Full name of the member |
| `email` | TEXT | UNIQUE, NOT NULL | Member's email address |
| `phone` | TEXT | UNIQUE, NOT NULL | Contact number |
| `start_date` | DATE | NOT NULL | Membership start date |

### **2️⃣ `payments` Table**
| Column Name | Data Type | Constraints | Description |
| :---: | :---: | :---: | :---: |
| `id` | INTEGER | PRIMARY KEY AUTOINCREMENT | Unique payment ID |
| `member_id` | INTEGER | FOREIGN KEY (members.id) | ID of the member who made the payment |
| `amount` | DECIMAL(10,2) | NOT NULL | Payment amount |
| `date` | DATE | NOT NULL | Payment date |

