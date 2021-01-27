Add the directory where the file you want to replace is located in the classmap under autoload in the composer.json file. It is recommended to specify a dedicated directory. For example, create an overrides directory under the project root, and place the files you want to replace in this directory. They will be loaded first, and conflicting files will be ignored and not loaded. Thereby replacing a certain PHP file in the vendor relatively elegantly, achieving the purpose of replacing the files under the vendor without changing it.

## For example

old file(ignore loading): 
```
src\sso\vendor\laravel\framework\src\Illuminate\Database\Connectors\MySqlConnector.php
```
new file(will be loaded): 
```
src\threat\overrides\vendor\laravel\ramework\src\Illuminate\Database\Connectors\MySqlConnector.php
```

composer.json:
```
"autoload": {
        "psr-4": {
            "App\\": "app/"
        },
        "classmap": [
            "overrides",
            "database/seeds",
            "database/factories"
        ]
    },
```