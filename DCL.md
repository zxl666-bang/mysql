### 创建用户
```
creat user '用户名'@'主机名' identifide by '密码'
```
```
create user 'heima'@'%' identified  by '123456';//用%表示任意主机
```
### 修改用户密码
```
ALTER USER '用户名'@'主机名' INDENTIFIED WITH mysql_native_password BY '新密码';
```

### 删除用户
```
drop user '用户名'@'主机名;
```
### 权限控制
## 权限类型
- ALL 所有权限
- SELECT 查询数据
- INSER 插入数据
- UPDATE 修改数据
- DELETE 删除数据
- ALTER 修改表
- DROP 删除表/数据库/视图
- CREATE 传建数据库/表  
  
## 查询权限
```
show create for '用户名'@'主机名';
```
## 授予权限
```
grant 权限列表 on 数据库名.表名 to '用户名'@‘主机名';
```
## 撤销权限
```
revoke 权限列表 on 数据库.表名 from '用户名'@'主机名';
```