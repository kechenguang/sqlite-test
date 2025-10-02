# SQLite 测试组件

一个功能完整的SQLite数据库操作组件，提供数据库连接、表管理、CRUD操作等功能。

## 功能特性

- 🔗 **数据库连接管理**: 自动连接管理，支持上下文管理器
- 📊 **表操作**: 创建、删除、查询表结构和表信息
- 👤 **用户模型**: 完整的用户CRUD操作
- 🔍 **高级查询**: 支持复杂查询和搜索功能
- 🧪 **完整测试**: 包含全面的单元测试用例
- 📝 **事务支持**: 支持事务操作和批量处理
- 🛡️ **错误处理**: 完善的异常处理和日志记录

## 文件结构

```
sqlite-test/
├── database.py          # 核心数据库操作类
├── test_database.py     # 测试用例
├── example.py          # 使用示例
├── requirements.txt    # 依赖管理
└── README.md          # 项目说明
```

## 快速开始

### 1. 基本使用

```python
from database import SQLiteDatabase, UserModel

# 创建数据库实例
db = SQLiteDatabase("my_database.db")

# 创建用户模型
user_model = UserModel(db)

# 创建用户
user_id = user_model.create_user("张三", "zhangsan@example.com", 25)

# 查询用户
user = user_model.get_user(user_id)
print(f"用户: {user['username']} - {user['email']}")

# 更新用户
user_model.update_user(user_id, age=26)

# 删除用户
user_model.delete_user(user_id)
```

### 2. 运行示例

```bash
# 运行完整示例
python example.py

# 运行测试用例
python test_database.py
```

## API 文档

### SQLiteDatabase 类

#### 初始化
```python
db = SQLiteDatabase(db_path="test.db")
```

#### 主要方法

- `connect()`: 建立数据库连接
- `disconnect()`: 关闭数据库连接
- `get_connection()`: 上下文管理器，自动管理连接
- `execute_query(query, params)`: 执行查询语句
- `execute_update(query, params)`: 执行更新语句
- `create_table(table_name, columns)`: 创建表
- `drop_table(table_name)`: 删除表
- `table_exists(table_name)`: 检查表是否存在
- `get_table_info(table_name)`: 获取表结构信息
- `get_all_tables()`: 获取所有表名

### UserModel 类

#### 初始化
```python
user_model = UserModel(db)
```

#### 主要方法

- `create_user(username, email, age)`: 创建用户
- `get_user(user_id)`: 根据ID获取用户
- `get_user_by_username(username)`: 根据用户名获取用户
- `get_all_users()`: 获取所有用户
- `update_user(user_id, **kwargs)`: 更新用户信息
- `delete_user(user_id)`: 删除用户
- `search_users(keyword)`: 搜索用户
- `get_user_count()`: 获取用户总数

## 数据库表结构

### users 表

| 字段名 | 类型 | 约束 | 说明 |
|--------|------|------|------|
| id | INTEGER | PRIMARY KEY AUTOINCREMENT | 用户ID |
| username | TEXT | UNIQUE NOT NULL | 用户名 |
| email | TEXT | UNIQUE NOT NULL | 邮箱 |
| age | INTEGER | | 年龄 |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 |

## 高级用法

### 事务操作

```python
with db.get_connection() as conn:
    cursor = conn.cursor()
    try:
        # 执行多个操作
        cursor.execute("INSERT INTO users ...")
        cursor.execute("UPDATE users ...")
        conn.commit()  # 提交事务
    except Exception as e:
        conn.rollback()  # 回滚事务
        raise
```

### 自定义查询

```python
# 复杂查询
query = """
SELECT u.*, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.age > ?
GROUP BY u.id
ORDER BY order_count DESC
"""
results = db.execute_query(query, (25,))
```

### 批量操作

```python
# 批量插入
users_data = [
    ("用户1", "user1@example.com", 20),
    ("用户2", "user2@example.com", 25),
    ("用户3", "user3@example.com", 30)
]

with db.get_connection() as conn:
    cursor = conn.cursor()
    cursor.executemany(
        "INSERT INTO users (username, email, age) VALUES (?, ?, ?)",
        users_data
    )
    conn.commit()
```

## 测试

项目包含完整的单元测试，覆盖所有主要功能：

```bash
# 运行所有测试
python test_database.py

# 使用unittest模块运行
python -m unittest test_database

# 使用pytest运行（需要安装pytest）
pytest test_database.py -v
```

### 测试覆盖

- ✅ 数据库连接管理
- ✅ 表创建和删除
- ✅ 查询和更新操作
- ✅ 用户CRUD操作
- ✅ 搜索功能
- ✅ 唯一性约束
- ✅ 错误处理

## 错误处理

组件包含完善的错误处理机制：

- 数据库连接错误
- SQL语法错误
- 约束违反错误
- 事务回滚处理

## 日志记录

组件使用Python标准logging模块记录操作日志：

```python
import logging
logging.basicConfig(level=logging.INFO)
```

## 性能优化建议

1. **使用连接池**: 对于高并发应用，考虑使用连接池
2. **索引优化**: 为经常查询的字段添加索引
3. **批量操作**: 使用事务进行批量操作
4. **查询优化**: 避免N+1查询问题

## 扩展功能

可以基于此组件扩展更多功能：

- 分页查询
- 缓存机制
- 数据迁移
- 备份恢复
- 性能监控

## 许可证

MIT License

## 贡献

欢迎提交Issue和Pull Request来改进这个组件。
