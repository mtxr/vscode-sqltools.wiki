Open your user (or workspace) settings and add the following option:

```javascript
{
  ...
   "sqltools.connections": [
        {
            "name": "Your connection name",
            "server": "Server address (IP or hostname)",
            "port": PORT,
            "database": "Database name",
            "username": "Username",
            "password": "You password",
            "dialect": "Conncetion dialect",
			"previewLimit": 20 // introduced in version v0.15.1
        },
        // example for MySQL
        {
            "name": "MySQL DB",
            "server": "127.0.0.1",
            "port": 3306,
            "database": "db_test",
            "username": "db_username",
            "dialect": "MySQL"
        },
        // example for MSSQL
        {
            "name": "MSSQL DB",
            "server": "127.0.0.1",
            "port": 1433,
            "database": "db_test",
            "username": "db_username",
            "dialect": "MSSQL"
        }
    ],
    ...
}
```
