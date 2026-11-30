### 数据库操作
```
show databases;
create databases 数据库名;
use 数据库名;
select database();
drop database 数据库民;
```
### 表操作
```
show tables;
create table 表名(
    字段 字段类型,
);
desc 表名;//显示内容
```
## 添加 
```
ALTER TABLE 表名 ADD 字段名 类型(长度) comment 约束;
```
## 修改
```
ALTER TABLE 表明 MODIFY 字段名 新数据类型(长度);//修改数据类型
ALTER TABLE 表明 CHANGE 旧字段名 新字段名 类型(长度) comment 约束;//修改字段名和字段类型
```
## 删除
```
ALTER TABLE 表明 DROP 字段名;
```
## 修改表名
```
ALTER TABLE 表名 RENAME TO 新名;
```
## 删除表
```
DROP TABLE [if exists] 表名;//直接删除
TRUNCATE TABLE 表名;//重置表
```