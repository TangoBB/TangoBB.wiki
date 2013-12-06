For information on how to use the MySQL Library, please visit the repository [here](https://github.com/jtpox/PHP-MySQLi-Database-Class).

# Important Information
Every table in the MySQL database has a prefix. In order to run a query using that prefix, you can use the tag `{prefix}`.
### Example Usage
```sql
SELECT * FROM {prefix}users WHERE id = 1
```