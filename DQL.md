```
select * from  user;# 查询返回所有字段
select name from user;
select  name as '姓名' from user;
select distinct name from user;# 去重查询
```
### 条件查询
```
select 字段名 from 表名 where 条件;
```
条件
```
>
<
between...and...
in(...)
like 占位符:
select * from user where name like '___';# 模糊查询,用_表示一个字符，查询name为3位字符的成员信息
select * from user where name like '%e';# 模糊查询，用%表示前n位字符，查询name最后一个为e的成
is null
and/&&
or/||
not/!
```
### 聚合函数
```
select 聚合函数（字段列表） from 表名;
```
## 常见聚合函数
- count 统计数量
- max
- min
- avg
- sum

### 分组查询
```
select 字段列表 from 表名 [where 条件] group by 分组字段名 [having 分组过滤后的条件];
```
where 不能对聚合函数进行判断
```

select gender,count(*) from user group by gender;#在前面加上性别
select gender,count(*) from user where data<'2026-11-29' group by gender;
select gender,count(*) from user where data<'2026-11-29' group by gender having count(*)>=4;#根据性别分组，统计data<2026-11-29的数量并且输出数量大于4的情况
```

### 排序查询
```
select 字段列表 from 表名 order by 字段1 排序方式1,字段2,排序方式2；
```
## 排序方式
- ASC 升序
- DESC 降序
```
select * from user order by data asc;
select * from user order by data desc;

select * from user order by data desc,age asc;#根据年龄对前一个排序相同的进行降序排序
```

### 分页查询
```
select 字段列表 from 表名 limit 起始索引【(查询页码-1)*每页返回记录数】,查询记录数;
```
```
select * from user limit 0,2;# 从第0/2+1页开始，每页记录数是2
```
也可以用limit 限制数来限定输出数量
```

select name from user where data<'2026-11-29' order by age limit 1;#输出data<2026-11-29的前1位的姓名
```

