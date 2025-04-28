Welcome to the General_Mysql-MariaDB wiki!

-- Total DB Size in GB:[Actual Logical]
 SELECT ROUND(SUM(data_length + index_length) / 1024 / 1024 / 1024, 2) "DB Size in GB" FROM information_schema.tables;