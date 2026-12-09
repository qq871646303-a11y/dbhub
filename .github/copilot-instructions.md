## 数据库访问

本项目提供一个 MCP 服务器（DBHub），用于安全地对开发数据库执行 SQL。

AI agent 用 `search_objects` 探索 schema，用 `execute_sql` 运行 SQL。使用只读工具配置时（生产环境推荐）：

- `SELECT * FROM users LIMIT 5;`
- `SHOW TABLES;`
- `DESCRIBE table_name;`

使用可写工具配置时（开发/测试）：

- `INSERT INTO users (name, email) VALUES ('John', 'john@example.com');`
- `UPDATE users SET status = 'active' WHERE id = 1;`
- `CREATE TABLE test_table (id INT PRIMARY KEY);`

只读模式按工具配置在 TOML 文件中设置，并通过 `--config` 加载（没有 `--readonly` 参数）：

```toml
[[sources]]
id = "default"
dsn = "postgres://user:password@localhost:5432/dbname"

[[tools]]
name = "execute_sql"
source = "default"
readonly = true
```

各数据库如何强制执行只读，参见[只读模式](https://dbhub.ai/config/read-only-mode)。
