在composer.json文件中autoload下的classmap中添加你要替换的文件所在的目录，建议指定一个专有目录。例如在项目根下建立一个overrides目录，将你要替代的文件放在该目录中，会被优先加载，同时冲突的文件会被忽略而不加载。从而相对优雅的替换vendor中的某个PHP文件，达到不更改vendor下文件又能替换的目的。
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
`