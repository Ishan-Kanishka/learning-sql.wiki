**## This can be only applied to a column that set as a key**

```
CREATE TABLE transactions (
   transaction_id INT, PRIMARY KEY AUTO_INCREMENT = 1000,
   amount DECIMAL(5,2)
);
```

How to add the auto increment feature later on

```
ALTER TABLE your_table_name
MODIFY your_column_name INT NOT NULL AUTO_INCREMENT,
ADD PRIMARY KEY (your_column_name); 
```