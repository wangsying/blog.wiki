在composer.json文件中autoload下的classmap中添加你要替换的文件所在的目录，建议指定一个专有目录。例如在项目根下建立一个overrides目录，将你要替代的文件放在该目录中，会被优先加载，同时冲突的文件会被忽略而不加载。从而相对优雅的替换vendor中的某个PHP文件，达到不更改vendor下文件又能替换的目的。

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