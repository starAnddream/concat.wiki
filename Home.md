# concat项目文档
### 数据库结构修改记录
1. users表增加status字段，用来控制用户的账号状态
2. user表中对telephone添加主键，使得telephone唯一
```sql
ALTER TABLE `sb_users` ADD PRIMARY KEY(` telephone `)
```