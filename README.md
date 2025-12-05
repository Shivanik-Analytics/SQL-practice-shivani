# SQL-practice-shivani
This repository contains my SQL practice queries and assignments for data analytics 
#### topics covered
1. DISTINCT : (used to remove duplicate values from a column)

      SELECT
      DISTINCT column_name
      FROM  table_name

3. LENGTH() : (number of character in string)

    SELECT
    LENGTH(Column_name)
    FROM  table_name

4. MAX(): Finds the hights value in a comlumn

   SELECT
   MAX(price)
   FROM  PRODUCT
   
5. MIN() : Finds the lowest value in a comlumn

   SELECT
   MIN(PRICE)
   FROM  PRODUCT

6. TRIM() : Used to remove unwanted space from the begining and end of text.

   SELECT
   TRIM(column_name)
   FROM table name

7. UPDATE : Used to modify existing rows in table.

   UPDATE table_name
   SET column_name = new_value
   WHERE condi....

8. SET : Used inside the UODATE statement to assign a new value to a column.

   SET column_name = 'updated value'

9. CAST : Converting data from one type to another.

   SELECT
   CAST(purchase_price as float64)
   FROM table name

10. COALESCE : Can be used to return non-null values in a list

11. CONCAT : Adds strings together to create new text strings that can be used as unique keys.
    
   
   
   
