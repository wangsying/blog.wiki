## command *sqlparser.Set not supported now
### error 1:
SQLSTATE[HY000]: General error: 1105 command *sqlparser.Set not supported now (SQL: select * from `sessions` where `id` = bG92LtKwFBs7QhvbX1IjGZxAF0VXnAS81bdArk37 limit 1)

### error 2:
SQLSTATE[HY000]: General error: 1105 parse sql "set session sql_mode='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION'" error (SQL: select * from `sessions` where `id` = bG92LtKwFBs7QhvbX1IjGZxAF0VXnAS81bdArk37 limit 1)

**modify config\database.php:**<br>
remove set: charset, collation, strict
```
'mysql' => [
            'driver' => 'mysql',
            'url' => env('DATABASE_URL'),
            'host' => env('DB_HOST', '127.0.0.1'),
            'port' => env('DB_PORT', '3306'),
            'database' => env('DB_DATABASE', 'forge'),
            'username' => env('DB_USERNAME', 'forge'),
            'password' => env('DB_PASSWORD', ''),
            'unix_socket' => env('DB_SOCKET', ''),
            // 'charset' => 'utf8mb4',
            // 'collation' => 'utf8mb4_unicode_ci',
            'prefix' => '',
            'prefix_indexes' => true,
            // 'strict' => true,
            'engine' => null,
            'options' => extension_loaded('pdo_mysql') ? array_filter([
                PDO::MYSQL_ATTR_SSL_CA => env('MYSQL_ATTR_SSL_CA'),
            ]) : [],
        ],
```