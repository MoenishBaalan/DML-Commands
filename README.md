# DML-Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```

**Question 1**
--
Write a SQL statement to Increase the selling price by 15% in the products table where quantity in stock is less than 50 and supplier ID is 10.

Products Table 

name          type       
----------    ---------- 
product_id     INT PRIMARY KEY        
product_name   VARCHAR(10) 
category       VARCHAR(50) 
cost_price     DECIMAL(10) 
sell_price     DECIMAL(10) 
reorder_lv     INT        
quantity       INT        
supplier_id    INT         

```sql
UPDATE Products
SET sell_price = sell_price * 1.15
WHERE quantity < 50
AND supplier_id = 10;

```

**Output:**

<img width="1230" height="592" alt="image" src="https://github.com/user-attachments/assets/2a397704-d0b9-438d-b72d-509bcfb5ac93" />

**Question 2**
---
Write a SQL statement to change the EMAIL and COMMISSION_PCT column of the following EMPLOYEES table with 'not available' and 0.55 for those employees whose DEPARTMENT_ID is 110.

Employees table

---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id

```sql
UPDATE Employees
SET email = 'not available',
    commission_pct = 0.55
WHERE department_id = 110;
```

**Output:**

<img width="1235" height="475" alt="image" src="https://github.com/user-attachments/assets/a0c167bb-d8ea-4156-8005-c67e45e7f53d" />

**Question 3**
---
Decrease the reorder level by 30 percent where the product name contains 'cream' and quantity in stock is higher than reorder level in the products table.

PRODUCTS TABLE

name               type
-----------------  ---------------
product_id         INT
product_name       VARCHAR(100)
category           VARCHAR(50)
cost_price         DECIMAL(10,2)
sell_price         DECIMAL(10,2)
reorder_lvl        INT
quantity           INT
supplier_id        INT

```sql
UPDATE Products
SET reorder_lvl = reorder_lvl * 0.70
WHERE product_name LIKE '%cream%'
AND quantity > reorder_lvl;
```

**Output:**

<img width="1190" height="592" alt="image" src="https://github.com/user-attachments/assets/adcf2a0d-77f7-4a9f-b53e-a9b7ffdf73d3" />

**Question 4**
---
For  Increase the selling price per unit by 3 for all products supplied by supplier ID 4 in the sales table.

PRODUCTS TABLE

name               type
-----------------  ---------------
product_id         INT
product_name       VARCHAR(100)
category           VARCHAR(50)
cost_price         DECIMAL(10,2)
sell_price         DECIMAL(10,2)
reorder_lvl        INT
quantity           INT
supplier_id        INT

SALES TABLE
name               type
-----------------  ---------------
sale_id            INT
sale_date          DATE
product_id         INT
quantity           INT
sell_price         DECIMAL(10,2)
total_sell_price   DECIMAL(10,2)

```sql
UPDATE Sales
SET sell_price = sell_price + 3
WHERE product_id IN (
    SELECT product_id
    FROM Products
    WHERE supplier_id = 4
);
```

**Output:**

<img width="1226" height="467" alt="image" src="https://github.com/user-attachments/assets/7c13e228-ea02-4b01-b3ee-711637491908" />

**Question 5**
---
Write a SQL statement to Update the per_unit_price to 25 and total_price accordingly in purchases table where purchase_date is '2022-08-15' and product_id is 12.

```sql
UPDATE purchases
SET per_unit_price = 25,
    total_price = 25 * quantity
WHERE purchase_date = '2022-08-15'
AND product_id = 12;
```

**Output:**

<img width="1236" height="627" alt="image" src="https://github.com/user-attachments/assets/e79c5386-ecda-47a0-b06f-f878553ff5c8" />

**Question 6**
---
Write a SQL query to Delete customers with 'GRADE' 3 and whose 'CUST_NAME' contains the substring 'BBB', and 'PAYMENT_AMT' is greater than 2000

Sample table: Customer

+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+  
|CUST_CODE  | CUST_NAME   | CUST_CITY   | WORKING_AREA | CUST_COUNTRY | GRADE | OPENING_AMT | RECEIVE_AMT | PAYMENT_AMT |OUTSTANDING_AMT| PHONE_NO     | AGENT_CODE |
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+
| C00013    | Holmes      | London      | London       | UK           |     2 |     6000.00 |     5000.00 |     7000.00 |       4000.00 | BBBBBBB      | A003       |
| C00001    | Micheal     | New York    | New York     | USA          |     2 |     3000.00 |     5000.00 |     2000.00 |       6000.00 | CCCCCCC      | A008       |
| C00020    | Albert      | New York    | New York     | USA          |     3 |     5000.00 |     7000.00 |     6000.00 |       6000.00 | BBBBSBB      | A008       |

```sql
DELETE FROM Customer
WHERE GRADE = 3
AND CUST_NAME LIKE '%BBB%'
AND PAYMENT_AMT > 2000;

```

**Output:**

<img width="1225" height="616" alt="image" src="https://github.com/user-attachments/assets/e338ca12-636a-4b72-a62c-6c41510b747a" />

**Question 7**
---
Write a SQL query to Delete customers from 'customer' table where 'GRADE' is exactly 2.

 
Sample table: Customer

+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+  
|CUST_CODE  | CUST_NAME   | CUST_CITY   | WORKING_AREA | CUST_COUNTRY | GRADE | OPENING_AMT | RECEIVE_AMT | PAYMENT_AMT |OUTSTANDING_AMT| PHONE_NO     | AGENT_CODE |
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+
| C00013    | Holmes      | London      | London       | UK           |     2 |     6000.00 |     5000.00 |     7000.00 |       4000.00 | BBBBBBB      | A003       |
| C00001    | Micheal     | New York    | New York     | USA          |     2 |     3000.00 |     5000.00 |     2000.00 |       6000.00 | CCCCCCC      | A008       |
| C00020    | Albert      | New York    | New York     | USA          |     3 |     5000.00 |     7000.00 |     6000.00 |       6000.00 | BBBBSBB      | A008       |

```sql
DELETE FROM customer
WHERE GRADE = 2;

```

**Output:**

<img width="772" height="685" alt="image" src="https://github.com/user-attachments/assets/c0f47117-212a-451a-93ac-318c2f83c783" />

**Question 8**
---
Write a SQL query to Delete a Specific Surgery whose ID is 3 or surgeon ID is 4.


```sql
DELETE FROM Surgeries
WHERE surgery_id = 3
OR surgeon_id = 4;
```

**Output:**

<img width="1242" height="987" alt="image" src="https://github.com/user-attachments/assets/014a3116-accf-471b-ba29-9c608b03b263" />

**Question 9**
---
Write a SQL query to Delete customers from 'customer' table where 'CUST_COUNTRY' is neither 'India' nor 'USA'.

```sql
DELETE FROM customer
WHERE CUST_COUNTRY NOT IN ('India', 'USA');
```

**Output:**

<img width="1255" height="646" alt="image" src="https://github.com/user-attachments/assets/7f04d1f8-3c24-4e2d-9c6c-7d19d5911f4a" />

**Question 10**
---
Write a SQL query to Delete All Doctors with a NULL Last Name

```sql
DELETE FROM doctors
WHERE last_name IS NULL;
```

**Output:**

<img width="1258" height="767" alt="image" src="https://github.com/user-attachments/assets/d74984cf-6ed0-4d57-9984-27b3981f6365" />

## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
