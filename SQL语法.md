# 数据库

配置位置一般都是bash_profile中或者bashrc中

~~~bash
export PATH=$PATH:/usr/local/mysql/bin
export PATH=$PATH:/usr/local/mysql/support-files
~~~

配置之后，执行source ~/.bash_profile即可激活

连接mysql的指令：mysql -h IP -u用户名 -p密码

~~~sql
# 修改密码
alter user 'root'@'localhost' identified by 'root123456';
~~~



## 数据库操作

~~~sql
# 创建数据库
CREATE {DATABASE|SCHEMA} [IF NOT EXISTS] 数据库名
[
    CHARACTER SET [=]  字符集
];
create database if not exists test_db2 character set utf8;
# 查看所有数据库
show databases;
# 选择数据库
use databases;
# 查看数据库的定义信息
show create database name;
# 修改数据库
ALTER {DATABASE} [数据库名] CHARACTER SET [=] 字符集;
alter database db1 character set utf8;
# 删除数据库
DROP DATABASE [IF EXISTS] 数据库名;
drop database if exists db1;

~~~



# SQL语法

## 数据类型

数字类型：tintint，smallint，mediumint，int，bigint，float，double，boolean

字符串类型：char，varchar，text，tinytext，mediumtext，longtext

日期和时间数据类型：date，time，datetime，timestamp，year



## 常规操作

~~~sql
'创建'
create table table_name(
	col1 datatype not null,
    col2 datatype null,
    col3 datatype default "hello",
    colN datatype auto_increment,
    primary key (col1)
);

create table website (
    id      INT              NOT NULL   AUTO_INCREMENT,	# auto_increment表示自动增长
    name    VARCHAR(20)      NOT NULL,	# NOT NULL表示插入时不能为空
    url     VARCHAR(30)                 DEFAULT '',	# 表示设置默认字段
    age     TINYINT UNSIGNED NOT NULL,
    alexa   INT UNSIGNED     NOT NULL,
    uv      FLOAT                       DEFAULT '0',
    country CHAR(3)          NOT NULL   DEFAULT '',
    PRIMARY KEY (`id`)	# 主键
);

'复制表'
create table s2 like student;

'查看表'
show tables;
describle db1;
desc db2;

'修改表列'
alter table website add url varchar(30);
alter table website modify age int;
alter table website change url IP varchar(30);
alter table website drop uv;
alter table website rename as webSite;
alter table webSite to Hello;

'删除表'
drop table table_name;

'清空记录'
truncate table if exists table_name;

'重命名表'
alter table old_name rename to new_name;
rename old_name to new_name;

'插入数据'
insert into table_name (col1, col2, .. colN) values (val1, val2, .. valN);
insert into website(name, url, age, alexa, uv, country) 
values('Yandex', 'http://www.yandex.ru/', 11, 53, 591.82, 'RU');
insert into website values(8, 'VK', 'https://vk.com/', 23, 23, 1206, 'RU');
insert into user (id,name)values (4,"Jamin"), (3,"Hel");

'修改'
update student set sex='女' where id=5;

'删除'
delete from student where id=10;

'从另一个表填充'
insert into first_table_name [(column1, column2, ... columnN)]
    select column1, column2, ...columnN
    from second_table_name
    [where condition];

'创建索引'
create unique index index_name
on table_name(col1, col2, .. colN);

'删除索引'
alter table table_name
drop index index_name;

'查询'
select dept_name as '名字' from departments;
select distinct title from titles;	# 去重
select emp_no, salary + 1000 
from salaries 
where between 70000 and 70003 or hire_date in ('1995-01-27', '1995-03-20') 
or not age is null and first_name like '%fa_';	# %匹配任意多个字符；_匹配一个字符
select * from salaries order by salary desc;	# desc表示降序排序
select emp_no, hire_date from employees orber by hire_date desc, emp_no desc;
select count(*) from titles where title="senior engineer";	# 计数
select sum(salary) as money from works;	# 总和
select min(salary) from works;	# 最小值
select avg(salary) from works;	# 平均值

# 分组，having对分组结果再次过滤
select emp_no, sum(salary) from salaries
where emp_no < 100010 group by emp_no
having sum(salary)<40000;

# 限制查询结果的数量
select emp_no from salaries limit 0, 10
~~~

## 合表

用join子句将两个或者多个表联合起来进行查询

~~~sql
select table1.col1, table2.col2...
from table1
join table2
on table1.col1 = table2.col2;	# 该为连接条件

# 内联(交集)
select table1.column1, table2.column2...
from table1
inner join table2
on table1.common_column1 = table2.common_column2;

# table1全集，而table2中匹配的则有值
SELECT table1.column1, table2.column2...
FROM table1
LEFT JOIN table2
ON table1.common_column1 = table2.common_column2;

# 和上面的相反
SELECT table1.column1, table2.column2...
FROM table1
RIGHT JOIN table2
ON table1.common_column1 = table2.common_column2;

# 全连接
SELECT table1.column1, table2.column2...
FROM table1
FULL JOIN table2
ON table1.common_column1 = table2.common_column2;

# 自联接
select a.col1, b.col2
from table1 as a, table2 as b
where a.common_column < b.common_column;

# 交叉连接[慎用]
SELECT table1.column1, table2.column2...
FROM table1 CROSS JOIN table2;
SELECT table1.column1, table2.column2...
FROM  table1, table2;

'
默认地，UNION 运算符会过滤掉两个结果集中重复的记录，只保留其中一条，也就是对两个结果集进行并集操作；此外，UNION 还会按照默认规则对结果集进行排序。
如果您希望保留原始结果，请使用 UNION ALL。UNION ALL 只是对结果集进行简单粗暴的合并，不会过滤重复的记录，也不会进行排序。
'
SELECT  ID, NAME, AMOUNT, DATE
   FROM CUSTOMERS
   LEFT JOIN ORDERS
   ON CUSTOMERS.ID = ORDERS.CUSTOMER_ID
UNION
   SELECT  ID, NAME, AMOUNT, DATE
   FROM CUSTOMERS
   RIGHT JOIN ORDERS
   ON CUSTOMERS.ID = ORDERS.CUSTOMER_ID;
~~~

## 视图

视图（View）是一个由 SELECT 查询所定义出来的虚拟表

视图和表的主要区别在于：

- 表占用物理存储空间，也包含真正的数据；
- 视图不需要物理存储空间（除非您为视图添加索引），也不包含真正的数据，它只是从表中引用数据。

~~~sql
create view view_name as 
select col1, col2, ...
from table_name
where condition;

# 删除视图
drop view view_name;
~~~

# 事务

与事务控制有关的 SQL 命令包括：

- BEGIN 或者 START TRANSACTION：开始事务；
- COMMIT：提交事务；【在提交以前，所有修改都不会生效】
- ROLLBACK：回滚事务；
- SAVEPOINT：在事务内部设置回滚标记点；
- RELEASE SAVEPOINT：删除回滚标记点；
- ROLLBACK TO：将事务回滚到标记点（ROLLBACK 命令的一种变形写法）。



# 约束



~~~sql
# 外键约束
constraint emp_dept foreign key(dept_id) references dept(id);	# 这个是在创建表的时候，用的
alter table emp_part add constraint emp_dept foreign key dept_id references dept(id);
# 删除外键
alter table emp_part drop foreign key emp_dept;
# 在外键设置中，加上这个，那么主表删除时，这边也会删除
on delete cascade

~~~





































