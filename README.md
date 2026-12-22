# MySQL 面试八股笔记（基于 MySQL 8.0 资料整理）

> 资料范围说明：本路径实际资料为 MySQL 8.0 实战内容（PPT、SQL 脚本、思维导图总结），与 Linux 面试主题明显不符，下文按 MySQL 面试考点整理。
> 内容边界：仅提炼本路径内可核实信息，不扩展到外部资料；配图以相对路径内嵌，需将 images 目录与本文放在同一层级才能正常显示。

## 目录

- 一、MySQL 基础与数据类型
- 二、DML 与约束
- 三、DQL 查询与执行顺序
- 四、多表操作与子查询
- 五、函数与窗口函数
- 六、视图
- 七、存储过程（重点）
- 八、触发器（重点）
- 九、存储引擎
- 十、索引（高频）
- 十一、事务（高频）
- 十二、锁机制
- 十三、日志
- 十四、SQL 优化与执行计划（高频）
- 十五、其他考点
- 十六、面试高频问答速记
- 十七、配图清单

## 一、MySQL 基础与数据类型

**核心概念**

- MySQL 8.0 默认存储引擎为 InnoDB，支持事务、行级锁定和外键；MyISAM 是 MySQL 5.5 之前的默认引擎。
- 资料中按用途涉及 DDL、DML、DQL、DCL；其中 DML 主要对数据进行增删改，DQL 负责查询。
- 数据类型原则：够用就行，尽量使用取值范围小的，节省存储空间。

**命令用法与参数说明**

| 类型 | 要点 |
|---|---|
| 数值 | TINYINT 1 byte、SMALLINT 2 bytes、MEDIUMINT 3 bytes、INT 4 bytes、BIGINT 8 bytes；FLOAT 单精度、DOUBLE 双精度；DECIMAL 大小与范围依赖 M 和 D |
| 日期和时间 | 日期和时间类型 |
| 字符串 | 字符串类型 |

**易错点**

| 易错点 | 说明 |
|---|---|
| NULL 与空串 | 真正的空是 NULL，不是 'NULL'，也不是 '' |
| 唯一约束与 NULL | NULL 不等于 NULL，唯一约束列可以为 NULL |
| 外键列类型 | 外键中列的数据类型必须与主表主键中对应列的数据类型相同 |

## 二、DML 与约束

**命令用法（逐句说明）**

| 语句 | 含义与关键参数 |
|---|---|
| insert into 表 (列1,列2) values (值1,值2) | 向指定列插入对应值；省略列名时须按全表列顺序给值，如 insert into student values(1006,'张华','女',21,'1999-01-08','广州',79) |
| update 表 set 字段=值 where 条件 | 按条件修改字段；如 update student set address='北京', score=100 where sid=1004；不加 where 会修改全表 |
| delete from 表 where 条件 | 按条件逐行删除；不加 where 会删除整表数据 |
| truncate 表名 | 清空整个表，本质为删除表并创建新表 |

**核心概念与参数说明**

| 约束 | 关键字 | 特点 |
|---|---|---|
| 主键 | primary key | 一表仅一个主键（含联合主键）；非空且不可重复；唯一标识一行，提高查询效率 |
| 自增长 | auto_increment | 与主键搭配，默认从 1 开始、每次加 1；值受字段类型约束，达上限后失效 |
| 非空 | not null | 列不能为空；真正的空是 NULL |
| 唯一 | unique | 列值不可重复，可以为 NULL（NULL 不等于 NULL）；组合唯一指列值组合唯一 |
| 默认 | default | 未指定值时取默认值 |
| 零填充 | zerofill | 数值左侧补 0 至指定整型长度；默认 int(10)；指定后为 unsigned 无符号类型 |

**易错点**

- delete 删除后自增值保留，从上一断点继续；truncate 重建表，自增从 1 开始。
- 外键约束：主表数据可随便添加；从表外键列须依赖主表；主表被从表依赖的数据不能删除，从表数据可随便删除。

## 三、DQL 查询与执行顺序

**命令用法（逐句说明）**

| 语句 | 含义与关键参数 |
|---|---|
| select * from product; | 查询全表全部列；改为 select pid,pname,price from product 则只查指定列 |
| select pname as '商品名' from product as p; | as 起列别名与表别名，as 可省略 |
| select distinct price from product; | distinct 去除重复值，可用于单列或整行 |
| order by c1,c2 | 先按 c1 排序，c1 相同再按 c2；asc 升序为默认，desc 降序 |
| count() / sum() / max() / min() / avg() | 聚合函数，一般与 group by 配合；列含 NULL 时不计入统计 |
| group by 字段 | 按字段分组，多字段须全部相同才分到同组；分组后 select 只可跟分组字段和聚合操作 |
| having 条件 | 分组后条件筛选，不能用 where |
| limit n / limit m,n | 取前 n 条 / 从第 m 条起取 n 条 |
| REGEXP 模式 | 正则匹配，a? 匹配 0 或 1 个 a、a{m} 匹配 m 个 a、a{m,n} 匹配 m 到 n 个 a、(abc) 按序列整体匹配；竖线符号表示匹配左侧或右侧 |

- 运算符：算术 + - * / %；比较 > >= < <= != <> in not in like between is null；逻辑 and(&&) or(||) not；位运算 & | ^ << >> ~。

**关键原理：SQL 执行顺序**

- from → where → group by → 聚合函数 → having → select → order by → limit。

**易错点**

| 易错点 | 说明 |
|---|---|
| where 与 having | where 在分组前过滤原始行，having 在分组后过滤分组结果 |
| 聚合函数与 NULL | count(pid) 遇列中 NULL 不统计；sum/max/min/avg 遇 NULL 当作不存在 |
| 分组后 select | 分组后 select 后只可跟分组字段和聚合操作 |

## 四、多表操作与子查询

**核心概念**

- 多表关系：一对一（很少用）、一对多（很常见）、多对多（必须有中间表）。
- 外键术语：主表、从表、外键列。

**命令用法**

| 连接方式 | 语法 | 特点 |
|---|---|---|
| 交叉连接 | select * from A, B | 形成笛卡尔集 |
| 隐式内连接 | select * from A, B where 条件 | 求两表交集 |
| 显式内连接 | select * from A inner join B on 条件 | 求两表交集 |
| 左外连接 | left outer join | 左表全输出，右表无匹配输出 NULL |
| 右外连接 | right outer join | 右表全输出，左表无匹配输出 NULL |
| 满外连接 | full outer join | Oracle 支持，MySQL 不太支持，可用 union 实现 |

- 子查询为 select 嵌套；结果可为一行一列（当一个值）、一列多行（多个值）、一行多列或多行多列（当一张表）。
- 子查询关键字：ALL 全部满足；ANY / SOME 只要有一个满足；IN 范围内有匹配即可；EXISTS 查询有结果返回 true 否则 false。
- 自关联查询：一张表自己和自己关联，表必须起别名。

## 五、函数与窗口函数

**核心概念**

- 聚合函数：count、sum、min、max、avg；group_concat 实现行的合并。
- MySQL 8.0 新增窗口函数（开窗函数）：聚合函数对一组数据计算返回单个值，窗口聚合函数在行记录上计算窗口范围内字段结果时不改变行数。

**命令用法与参数说明**

- 语法：window_function(expr) OVER (PARTITION BY ... ORDER BY ... frame_clause)。
- `PARTITION BY`：将数据行拆成多个分区，作用类似 GROUP BY，省略则所有数据为一组。
- `ORDER BY`：指定分区内排序。
- `frame_clause`：在当前分区内指定与当前行相关的数据子集。
- 序号函数：ROW_NUMBER()、RANK()、DENSE_RANK()，用于分组排序并添加序号；写法为 row_number()|rank()|dense_rank() over (partition by ... order by ...)。
- 开窗聚合函数：SUM、AVG、MIN、MAX。

## 六、视图

**核心概念**

- 视图（view）：虚拟表，非真实存在；数据库只存放视图定义不存放数据，数据仍在原表中，原表数据变化则视图同步变化。
- 作用：封装重复查询、简化复杂查询；对不同用户设定不同视图以隐藏敏感列。

**命令用法与参数说明**

- `create [or replace] [algorithm = {undefined | merge | temptable}] view view_name [(column_list)] as select_statement [with [cascaded | local] check option]`：创建或替换视图。
- `algorithm`：视图选择的算法；`view_name`：视图名；`column_list`：属性名列表，默认与 SELECT 属性相同；`select_statement`：完整查询语句；`with check option`：更新视图时保证在视图权限范围内。
- 示例：`create or replace view view1_emp as select ename,job from emp;` 创建只含 ename、job 两列的视图；`show full tables;` 查看表和视图。

## 七、存储过程（重点）

**核心概念与高频考点**

- 存储过程是一组 SQL 语句集，MySQL 5.0 起支持，属于数据库 SQL 语言层面的代码封装与重用，类似 Java 方法。
- 特性：有输入输出参数，可声明变量，支持 if/else、case、while 等控制语句；模块化、封装、代码复用；仅首次执行需编译和优化，后续调用直接执行，速度更快。

**命令用法与参数说明**

- 创建语法：`delimiter 自定义结束符号` → `create procedure 储存名([ in ,out ,inout ] 参数名 数据类型...)` → `begin` → SQL 语句 → `end 自定义结束符号` → `delimiter ;`。
- `delimiter $$`：把语句结束符临时改为 `$$`，使 begin...end 内多条语句作为整体提交；创建结束用 `delimiter ;` 恢复默认分号。
- `call 储存名(参数);`：调用存储过程。

| 参数模式 | 含义 |
|---|---|
| in | 输入参数，可传数值或变量；即使传入变量也不会更改原变量值，仅在过程内部生效 |
| out | 输出参数，从存储过程内部传值给调用者 |
| inout | 输入输出参数，既传入值又可在过程内修改后返回 |

**变量分类与赋值**

| 变量类型 | 声明与作用范围 | 关键命令 |
|---|---|---|
| 局部变量 | `declare var_name type [default var_value]`，仅在 begin/end 块中有效 | `declare nickname varchar(32);`；`set var_name01 = 'zhangsan';` |
| 用户变量 | `@var_name`，无需提前声明，当前会话（连接）有效 | `set @var_name01 = 'ZS';` 后 `select @var_name01;` |
| 系统变量-全局 | `@@global.var_name`，服务器启动时初始化，可由 my.ini 更改，对整个服务器有效 | `show global variables;`、`select @@global.auto_increment_increment;`、`set global sort_buffer_size = 40000;` |
| 系统变量-会话 | `@@session.var_name`，新建连接时由全局变量复制一份，仅当前连接有效 | `show session variables;`、`set session sort_buffer_size = 50000;` |

- `select col_name into var_name from table_name where condition`：将查询结果赋给变量；`col_name` 为查询字段，`var_name` 为变量名，`table_name` 为表名，`condition` 为查询条件；返回结果只能是单行单列。
- 全局变量与会话变量区别：修改全局变量影响整个服务器，修改会话变量只影响当前数据库连接；部分系统变量只读。

**流程控制语法**

| 控制结构 | 语法与关键参数 |
|---|---|
| IF | `if search_condition_1 then statement_list_1 [elseif search_condition_2 then statement_list_2] ... [else statement_list_n] end if;` 按条件 TRUE / FALSE 分支执行 |
| CASE | 形式一 `case case_value when when_value then statement_list ... [else statement_list] end case`（类比 switch）；形式二 `case when search_condition then statement_list ... end case` |
| 循环 | 分 while、repeat、loop；`leave` 类似 break 跳出当前循环，`iterate` 类似 continue 结束本次循环进入下一次 |
| WHILE | `[标签:] while 循环条件 do 循环体; end while [标签];` |

**完整示例 1：按成绩分级（proc_12_if）**

- `delimiter $$`：临时将结束符改为 `$$`，使过程体整体提交。
- `create procedure proc_12_if(in score int)`：创建存储过程，`in score int` 表示传入整型成绩。
- `begin`：过程体开始。
- `if score < 60 then select '不及格';`：成绩低于 60 输出「不及格」。
- `elseif score < 80 then select '及格';`：60 至 79 输出「及格」。
- `elseif score >= 80 and score < 90 then select '良好';`：80 至 89 输出「良好」。
- `elseif score >= 90 and score <= 100 then select '优秀';`：90 至 100 输出「优秀」。
- `else select '成绩错误';`：其余情况输出「成绩错误」。
- `end if;`：结束 IF 判断。
- `end $$`：过程体结束，配合 `$$`。
- `delimiter ;`：恢复默认分号结束符。
- `call proc_12_if(120)`：调用并传入 120，命中 else 分支输出「成绩错误」。

**完整示例 2：带参数传出员工姓名（proc08）**

- `delimiter $$` / `delimiter ;`：临时改用 `$$` 作为结束符，创建完成后恢复分号。
- `create procedure proc08(in empno int ,out out_ename varchar(50))`：`in empno int` 传入员工编号，`out out_ename varchar(50)` 传出员工姓名。
- `begin ... end $$`：过程体开始与结束。
- `select ename into out_ename from emp where emp.empno = empno;`：把 empno 对应员工的 ename 赋给输出参数 out_ename（结果必须单行单列）。
- `call proc08(1001, @o_ename);`：调用过程，传入 1001，用用户变量 `@o_ename` 接收返回值；`select @o_ename;` 查看返回姓名。

**完整示例 3：while 批量插入（proc16_while1）**

- `create procedure proc16_while1(in insertcount int)`：创建过程，参数 `in insertcount int` 指定插入条数。
- `declare i int default 1;`：声明局部计数器 i，初值 1。
- `label:while i<=insertcount do`：标签 label 的 while 循环，条件 i 不超过 insertcount。
- `insert into user(uid,username,password) values(i,concat('user-',i),'123456');`：逐行插入，uid 取 i，用户名由 concat 拼接 'user-' 与 i，password 为 '123456'。
- `set i=i+1;`：计数器自增，避免死循环。
- `end while label;`：结束标签为 label 的循环。
- `call proc16_while(10);`：调用过程批量插入（资料中调用名与创建名略有出入，实际调用须与创建名一致）。

## 八、触发器（重点）

**核心概念与高频考点**

- 触发器是一种特殊的存储过程，是存储在数据库服务器上的 SQL 片段；无需手动调用，对表执行 DML 操作时自动触发。
- 触发条件：仅 insert、delete、update；触发时机：before 或 after；触发频率：针对每一行执行（for each row，行级触发，不支持语句级）；触发器定义在表上、附着在表上。
- 用途：在数据库端确保数据完整性、日志记录、数据校验。

**命令用法与参数说明**

- 单语句创建：`create trigger 触发器名 before|after 触发事件 on 表名 for each row 执行语句;`
- 多语句创建：`create trigger 触发器名 before|after 触发事件 on 表名 for each row begin 执行语句列表 end;`（多语句需配合 delimiter 自定义结束符）。
- `before|after`：触发时机，在增删改前或后；`触发事件`：insert、delete、update；`on 表名`：触发器附着的表；`for each row`：每影响一行执行一次。
- `show triggers;`：查看触发器。
- `drop trigger [if exists] trigger_name;`：删除触发器，如 `drop trigger if exists trigger_test1;`。

**NEW 与 OLD 对照**

| 触发器类型 | NEW 与 OLD 含义 |
|---|---|
| INSERT 型 | NEW 表示将要或已经新增的数据 |
| UPDATE 型 | OLD 表示修改之前的数据，NEW 表示将要或已经修改后的数据 |
| DELETE 型 | OLD 表示将要或者已经删除的数据 |

- 用法：`NEW.columnName`、`OLD.columnName`，columnName 为触发表中某一列名。

**完整示例 1：注册日志触发器（trigger_test1）**

- `create database if not exists mydb10_trigger;`：不存在则创建数据库 mydb10_trigger。
- `use mydb10_trigger;`：切换到该库。
- `create table user(uid int primary key, username varchar(50) not null, password varchar(50) not null);`：用户表，uid 主键，username 与 password 非空。
- `create table user_logs(id int primary key auto_increment, time timestamp, log_text varchar(255));`：日志表，id 主键且自增，time 时间戳，log_text 存日志文本。
- `drop trigger if exists trigger_test1;`：若同名触发器已存在先删除，避免重复创建报错。
- `create trigger trigger_test1 after insert on user`：创建触发器 trigger_test1，在 user 表插入数据之后触发。
- `for each row`：行级触发，每新增一行执行一次。
- `insert into user_logs values(NULL,now(),'有新用户注册');`：向日志表写入一条记录；id 传 NULL 由自增生成，now() 取当前时间，第三列为固定日志文本。
- `insert into user values(1,'张三','123456');`：插入用户后触发器自动写入日志，无需手动调用触发器。

**完整示例 2：多语句与修改日志（trigger_test2）**

- `drop trigger if exists trigger_test2;`：同名触发器存在则先删除。
- `delimiter $$`：临时改用 `$$` 作为结束符，以容纳 begin...end 内的语句。
- `create trigger trigger_test2 after update on user`：创建触发器，在 user 表更新之后触发。
- `for each row`：针对每一行执行。
- `begin ... insert into user_logs values(NULL,now(),'用户修改发生了修改'); end $$`：过程体写入一条修改日志，end $$ 表示过程体结束。
- `delimiter ;`：恢复默认结束符。
- `update user set password = '888888' where uid = 1;`：修改 uid 为 1 的用户密码，触发器自动写日志。

**完整示例 3：用 NEW 记录新增用户内容（trigger_test3）**

- `create trigger trigger_test3 after insert on user for each row`：在 user 表插入后、按行触发。
- `insert into user_logs values(NULL,now(),concat('有新用户添加，信息为:',NEW.uid,NEW.username,NEW.password));`：用 concat 拼接固定文本与 NEW.uid、NEW.username、NEW.password，记录新插入行的具体字段；`NEW` 指向本次新增的数据行。
- `insert into user values(4,'赵六','123456');`：触发并把该行信息写入日志表。

**易错点与注意事项**

- 触发器中不能对本表执行 insert、update、delete 操作，以免递归循环触发。
- 触发器针对每一行执行：若单次触发耗时 1s，插入 500 条数据将触发 500 次，仅触发器就耗时 500s，而直接插入 500 条仅需 1s，效率极低。
- 尽量少使用触发器；增删改非常频繁的表切忌使用，非常消耗资源。

## 九、存储引擎

**核心概念与命令用法（逐句说明）**

- `show engines;`：查看当前数据库支持的存储引擎。
- `show variables like '%storage_engine%';`：查看默认存储引擎。
- `show create table student;`：查看 student 表使用的引擎（结果中 engine 参数）。
- `create table(...) engine=MyISAM;`：建表时指定引擎为 MyISAM。
- `alter table student engine = INNODB;`：修改 student 表引擎为 InnoDB。
- 修改默认引擎：关闭 mysql 服务 → 修改安装目录下 my.ini 的 `default-storage-engine=INNODB` → 启动服务。

| 引擎 | 核心特点 |
|---|---|
| InnoDB | 事务型首选，支持 ACID 事务、行级锁定、外键；MySQL 5.5 成为默认引擎 |
| MyISAM | MySQL 5.5 前默认，插入与查询速度较高，不支持事务 |
| Memory | 数据全在内存，插入/更新/查询效率极高；占用与数据量成正比的内存，MySQL 重启时内容丢失 |
| Archive | 适合存储大量独立的历史记录，不经常被读取；高效插入，查询支持较差 |
| Federated | 将不同 MySQL 服务器联合，逻辑组成完整数据库，适合分布式应用 |
| CSV | 逗号分隔文本文件，每表一个 .csv 文件；不支持索引 |
| BlackHole | 写入的任何数据都会消失，一般用于记录 binlog 做复制中继 |
| PERFORMANCE_SCHEMA | 收集数据库服务器性能参数 |
| Mrg_Myisam | 一组 MyISAM 的组合，自身无数据，真实数据仍在 MyISAM 表中，可直接查询、删除、更新 |

## 十、索引（高频）

**核心概念**

- 索引通过某种算法构建数据模型，快速找出某列中特定值的行，类似书的目录；不使用索引则须从第一条记录读完整个表。
- 索引是存储引擎用来快速查找记录的数据结构，按实现方式主要为 Hash 索引与 B+Tree 索引。
- 索引本身很大，通常以索引文件存在磁盘上，查找产生磁盘 I/O；评价索引优劣最重要的指标是查找过程中磁盘 I/O 操作次数的渐进复杂度。

**关键原理**

| 结构 | 原理与缺点 |
|---|---|
| Hash | 通过字段值计算 hash 值定位，非常快；散列表无序，不能范围查找 |
| 二叉树 | 左子树小于根、右子树大于根；可能不平衡，退化成类似链表 |
| 平衡二叉树 | 左右子树深度差绝对值不超过 1；插入需旋转，范围回旋查询效率较低，数据多时树高影响查询效率 |
| B-Tree / B+Tree | 大部分数据库系统与文件系统采用；MyISAM 叶节点 data 域存数据记录地址，InnoDB 叶节点 data 域直接存数据（效率更高但更占磁盘空间） |

![MyISAM-B+Tree索引结构](images/02-MyISAM-B+Tree索引结构.png)

![InnoDB-B+Tree索引结构](images/03-InnoDB-B+Tree索引结构.png)

![MyISAM索引与数据分离](images/04-MyISAM索引与数据分离.png)

| 分类 | 说明 |
|---|---|
| 普通索引 | 一个索引只含单列，允许重复值和空值，纯粹为加快查询 |
| 唯一索引 | 索引列值必须唯一，允许空值；组合唯一指列值组合唯一 |
| 主键索引 | 创建表时 MySQL 自动在主键列建立；唯一且不允许 NULL，特殊的唯一索引 |
| 组合索引 | 多字段建索引，可为普通或唯一索引，遵循最左原则 |
| 全文索引 | fulltext，查找文本关键字，基于相似度查询；仅 char、varchar、text 及其系列可建 |
| 空间索引 | 5.7 后支持，SPATIAL 关键字；空间类型 GEOMETRY、POINT、LINESTRING、POLYGON；列必须声明 NOT NULL |

**命令用法（逐句说明）**

| 语句 | 含义与关键参数 |
|---|---|
| create index indexname on tablename(columnname) | 在指定表列上建普通索引；建表时可直接写 index index_name(name) |
| alter table tablename add index indexname(columnname) | 通过修改表结构添加普通索引 |
| create unique index 索引名 on 表名(列名) | 建唯一索引，列值必须唯一但允许空值 |
| alter table t_article add fulltext index_content(content) | 给 content 列添加全文索引；也可 create fulltext index index_content on t_article(content) |
| match (col1,col2,...) against(expr [search_modifier]) | 使用全文索引检索，如 select * from t_article where match(content) against('you') |
| show index from table_name | 查看表中所有索引；也可查 mysql.innodb_index_stats |
| drop index 索引名 on 表名 | 删除索引；也可 alter table 表名 drop index 索引名 |

**参数说明**

- 全文索引变量用 `show variables like '%ft%'` 查看：`ft_min_word_len` 默认 4（MyISAM 最小词长）、`ft_query_expansion_limit` 默认 20（MyISAM 使用 with query expansion 的最大匹配数）、`innodb_ft_min_token_size` 默认 3、`innodb_ft_max_token_size` 默认 84（InnoDB 最小/最大词长）；词长不在区间内不被索引，故 against('yo') 无结果、against('you') 有结果。
- 数据量较大时，先导入无全文索引的数据再 `create index` 建 fulltext，比先建索引再写入更快。

**易错点与创建原则**

| 维度 | 要点 |
|---|---|
| 优点 | 加快查询；减少分组和排序时间；唯一索引保证行唯一性；加速表间连接 |
| 缺点 | 创建与维护耗时且随数据量增加；占磁盘空间；增删改时动态维护降低写入速度 |
| 创建原则 | 先考虑 where 和 order by 涉及的列；更新频繁列不建；小表不建；重复数据多的字段不建（重复超过约 15% 不该建） |
| 组合索引最左原则 | 条件须从最左列开始；示例 idx_phone_name(phone_num,name) 中仅 where name='张三' 用不到索引，where 条件顺序互换被 MySQL 优化器视为等价 |

## 十一、事务（高频）

**核心概念**

- 事务由存储引擎实现，MySQL 中只有 InnoDB 支持；保证成批 SQL 要么全部执行、要么全部不执行，维护数据库完整性。
- 事务管理 insert、update、delete 等语句，默认自动提交；手动控制须关闭自动提交。
- ACID 四大特性：原子性（不可分割，全完成或全不做）、一致性（从一个正确状态迁移到另一个正确状态）、隔离性（事务间操作对象互相分离，提交前对其他事务不可见）、持久性（一旦提交结果永久）。

![事务ACID四大特性](images/05-事务ACID四大特性.png)

**命令用法与示例（逐句说明）**

- `select @@autocommit;`：查看当前是否自动提交。
- `set autocommit = 0;`：关闭自动提交，改为手动控制。
- `begin;`（或 `start transaction`）：开启事务。
- `update account set money = money - 200 where name = 'zhangsan';`：张三账户减 200。
- `update account set money = money + 200 where name = 'lisi';`：李四账户加 200。
- `commit;`：提交事务，将操作历史与底层硬盘数据同步。
- `rollback;`：任一条出问题则回滚，清空事务内操作历史记录。

**关键原理：隔离级别**

| 隔离级别 | 说明 | 可能出现的问题 |
|---|---|---|
| 读未提交 Read uncommitted | 可读取另一未提交事务的数据，最低级别 | 脏读，任何情况都无法保证 |
| 读已提交 Read committed | 等另一事务提交后才能读取 | 避免脏读，造成不可重复读 |
| 可重复读 Repeatable read | 开始读取时不再允许修改操作；MySQL 默认级别 | 避免脏读、不可重复读，造成幻读 |
| 串行 Serializable | 最高级别，事务串行化顺序执行 | 避免脏读、不可重复读与幻读，但效率低、耗性能，一般不使用 |

![事务四种隔离级别](images/06-事务四种隔离级别.png)

- `show variables like '%isolation%';`：查看隔离级别。
- `set session transaction isolation level read uncommitted、read committed、repeatable read 或 serializable;`：设置当前会话隔离级别。

## 十二、锁机制

**核心概念**

- 锁协调多个进程或线程并发访问同一资源，保证并发访问的一致性与有效性；锁冲突是影响并发访问性能的重要因素。
- 按粒度：表锁（锁定整表）、行锁（锁定当前操作行）。
- 按类型：读锁（共享锁，多个读可同时进行互不影响）、写锁（排他锁，完成前阻断其他写锁和读锁）。
- 选择：表级锁适合以查询为主、少量按索引条件更新的 Web 应用；行级锁适合大量按索引条件并发更新少量不同数据且有并发查询的 OLTP 系统。

![存储引擎锁支持对比](images/07-存储引擎锁支持对比.png)

**关键原理**

| 引擎 | 锁机制与特点 |
|---|---|
| MyISAM | 只支持表锁；select 前自动加读锁，update/delete/insert 前自动加写锁；读操作不阻塞读但阻塞写，写操作既阻塞读又阻塞写；读写锁调度写优先，大量更新会使查询很难得到锁，不适合写为主的表 |
| InnoDB | 行级锁，开销大、加锁慢、会出现死锁；锁定粒度最小、锁冲突概率最低、并发度最高；与 MyISAM 最大不同为支持事务和行级锁 |
| InnoDB 行锁模式 | 共享锁 S（多事务共享同一数据，只能读不能改）；排他锁 X（不能与其他锁并存，持有者可读写） |

**命令用法与易错点**

- `lock table table_name read;`：MyISAM 显式加表级读锁；`lock table table_name write;` 加表级写锁。
- InnoDB 自动加锁：UPDATE、DELETE、INSERT 自动加排他锁 X；普通 SELECT 不加任何锁。
- `select * from table_name where ... lock in share mode;`：显式加共享锁 S；`select * from table_name where ... for update;` 显式加排他锁 X。

## 十三、日志

**核心概念与参数说明**

| 日志 | 作用与默认状态 | 参数与命令 |
|---|---|---|
| 错误日志 | 记录 mysqld 启动和停止及运行严重错误，默认开启，默认文件名 hostname.err，数据库故障可先查此日志 | show variables like 'log_error%' |
| 二进制日志 binlog | 记录所有 DDL 和 DML，不含 SELECT；用于灾难数据恢复，主从复制通过 binlog 实现；MySQL 8.0 默认开启，低版本需配置 my.ini / my.cnf | log_bin=mysqlbin、binlog_format；show variables like 'log_bin'、show binlog events、show master status、show binlog events in 'binlog.000010' from 156 limit 2、reset master |
| 查询日志 | 记录客户端所有操作语句，含查询语句，默认未开启 | general_log=1、general_log_file=file_name；show variables like 'general_log'、set global general_log=1 |
| 慢查询日志 | 记录执行时间超 long_query_time 且扫描记录数不小于 min_examined_row_limit 的 SQL | slow_query_log=1、slow_query_log_file=slow_query.log、long_query_time=10（默认 10 秒，最小 0，精度到微秒） |

**关键原理：binlog 三种格式**

| 格式 | 记录内容 |
|---|---|
| STATEMENT | 记录 SQL 语句文本，主从复制时从库解析为原文本重新执行 |
| ROW | 记录每一行的数据变更，而非 SQL 语句；全表更新会记录每行变更 |
| MIXED | 混合 STATEMENT 与 ROW |

- 慢查询操作：`show variables like '%slow_query_log%';` 查看配置；`set global slow_query_log=1;` 开启；`show variables like 'long_query_time%';` 查看阈值；`set global long_query_time=4;` 修改阈值为 4 秒。

## 十四、SQL 优化与执行计划（高频）

**核心概念**

- 上线后数据量增长，SQL 性能问题成为系统瓶颈；优化可从设计、查询、索引、存储四方面入手。
- 定位低效 SQL 两种方式：慢查询日志定位执行效率低的语句；show processlist 实时查看当前线程状态、是否锁表。

**命令用法（逐句说明）**

| 命令 | 含义与关键参数 |
|---|---|
| show session status like 'Com_______' | 查看当前会话各操作统计；改用 global 则统计自数据库上次启动至今 |
| show status like 'Innodb_rows_%' | 查看针对 InnoDB 引擎的统计结果 |
| show processlist | 查看当前进行中的线程，实时观察 SQL 执行与锁表 |
| EXPLAIN select ... | 获取 MySQL 如何执行 SELECT，包括表连接与连接顺序 |

- show processlist 八列：id（connection_id）、user（当前用户，非 root 仅显示权限范围内语句）、host（来源 IP 与端口）、db（连接数据库）、command（sleep / query / connect 等）、time（状态持续秒数）、state（语句执行中的某状态，如 copying to tmp table、sorting result、sending data）、info（SQL 语句，判断问题语句的重要依据）。

![show-processlist结果表](images/01-show-processlist结果表.png)

**参数说明：EXPLAIN 关键字段**

- id：select 查询序列号，表示执行顺序；id 相同从上到下；id 不同值越大优先级越高越先执行；同时存在时相同 id 为一组从上往下、组间 id 越大越先执行。
- type 访问类型从最好到最坏：system > const > eq_ref > ref > range > index > ALL。

![EXPLAIN-select_type含义](images/08-EXPLAIN-select_type含义.png)

![EXPLAIN-type访问类型](images/09-EXPLAIN-type访问类型.png)

| 字段 | 含义 |
|---|---|
| possible_keys | 显示可能应用在这张表上的索引，一个或多个 |
| key | 实际使用的索引，为 NULL 表示未使用索引 |
| key_len | 索引中使用的字节数，为索引字段最大可能长度，不损失精确性前提下越短越好 |
| rows | 扫描行的数量 |
| extra | 额外执行计划信息，如 using filesort、using temporary、using index |

![EXPLAIN-extra含义](images/10-EXPLAIN-extra含义.png)

- show profile：`select @@have_profiling;` 查是否支持；`set profiling=1;` 开启；`show profiles;` 查看耗时；`show profile for query 8;` 查看各线程状态与耗时；`show profile cpu for query 133;` 可按 all、cpu、block io、context switch、page faults 查看明细。
- trace：`SET optimizer_trace="enabled=on",end_markers_in_json=on;` 打开跟踪并设 JSON 格式；`set optimizer_trace_max_mem_size=1000000;` 设置最大内存避免展示不全；执行 SQL 后 `select * from information_schema.optimizer_trace\G;` 查看优化器为何选 A 计划而非 B 计划。

**易错点：索引失效场景（示例组合索引 idx_seller_name_sta_addr(name,status,address)）**

| 场景 | 结论与示例 |
|---|---|
| 全值匹配 | where name='小米科技' and status='1' and address='北京市'，索引生效 |
| 最左前缀法则 | 从最左列开始且不跳列；where status='1' 索引失效；where name='小米科技' and address='北京市' 仅最左列生效 |
| 范围查询右侧列 | where name='小米科技' and status >'1' and address='北京市'，address 用不到索引 |
| 索引列运算 | where substring(name,3,2)='科技'，索引失效 |
| 字符串不加单引号 | where name='小米科技' and status = 1，造成索引失效 |
| 覆盖索引 | 尽量不用 select *；只查索引列可从索引树取到全部数据，查询列超出索引列会降低性能 |
| OR 分割条件 | where name='黑马程序员' or createtime='2088-01-01 12:00:00'，涉及索引都不会被用到 |
| like 以 % 开头 | like '科技%' 用索引；like '%科技'、like '%科技%' 失效；只查索引列可弥补 |
| 优化器与 NULL 判断 | MySQL 评估用索引比全表慢则不用索引；is NULL、is NOT NULL 有时有效有时失效 |

**其他优化要点**

- 大批量插入：InnoDB 按主键顺序保存，导入数据按主键顺序排列可提高效率；先 `show global variables like 'local_infile'` 检查，再 `set global local_infile=1` 后用 load 导入。
- order by Filesort：两次扫描算法先取排序字段与行指针、在 sort buffer 排序后回表（可能大量随机 I/O）；一次扫描算法一次取全部字段排序后直接输出（内存开销大、效率更高）；由 `max_length_for_sort_data` 与取出字段总大小比较决定，可调大 `sort_buffer_size` 与 `max_length_for_sort_data`。
- group by 与 order by 一样会排序且可利用索引；执行 `order by null` 可禁止排序结果消耗。
- 子查询部分场景可用 JOIN 替代，因 MySQL 执行 JOIN 不需在内存创建临时表。
- limit 900000,10 需排序前 900010 条记录：思路一在索引上完成排序分页后按主键关联回表；思路二适用于主键自增表，把 limit 转换为某个位置的查询。

## 十五、其他考点

- SQL 注入：用户输入的内容作为了 SQL 语句语法的一部分，改变了原有 SQL 真正的意义。
- 视图与存储过程：视图保存定义、依赖基表，用于简化查询与权限控制；存储过程为 SQL 层封装复用，支持参数和控制语句，首次编译优化后调用更快。
- 存储过程与触发器：存储过程需 call 调用；触发器在 insert、delete、update 前后自动按行触发。

## 十六、面试高频问答速记

| 高频问题 | 一句话答题要点 |
|---|---|
| InnoDB 与 MyISAM 区别 | InnoDB 支持事务、行级锁、外键，叶节点存数据；MyISAM 不支持事务、仅表锁，叶节点存地址 |
| 为何选 B+Tree 而非 Hash | Hash 等值快但无序、不能范围查找；B+Tree 支持范围并减少磁盘 I/O |
| 索引优缺点 | 加速查询、分组排序与连接；但占空间、增删改需动态维护、降低写入速度 |
| 哪些列不建索引 | 更新频繁、数据量小、重复数据多（超过约 15%）的列 |
| 最左前缀法则 | 组合索引从最左列开始且不跳列；缺最左列失效，跳列仅最左列生效 |
| EXPLAIN 看什么 | id 执行顺序、type 访问类型、possible_keys / key、key_len、rows、extra |
| ACID 是什么 | 原子性、一致性、隔离性、持久性 |
| 四种隔离级别 | 读未提交、读已提交、可重复读、串行；MySQL 默认可重复读，可避免脏读与不可重复读 |
| 表锁与行锁 | 表锁适合读多、少量按索引更新；行锁粒度小并发高但开销大、可能死锁 |
| binlog 作用与格式 | 记录 DDL 与 DML 用于恢复和主从复制；STATEMENT、ROW、MIXED |
| 如何定位低效 SQL | 慢查询日志与 show processlist 定位，EXPLAIN 分析执行计划 |
| delete 与 truncate | delete 保留自增断点；truncate 删表重建、自增从 1 开始 |
| 主键与唯一索引 | 主键唯一且非空、一表一个；唯一索引值唯一但允许 NULL |
| in、out、inout 区别 | in 仅传入且不回传修改；out 内部赋值向外输出；inout 既传入又可修改后返回 |
| 触发器为何慎用 | 行级触发且不能操作本表以免递归；高频增删改表上开销极大 |
| 视图是什么 | 虚拟表，只存定义不存数据，数据随原表变化 |
| 存储过程与触发器 | 存储过程需 call 调用；触发器在增删改前后自动行级触发 |

## 十七、配图清单

> 配图统一所在路径：`D:\BaiduNetdiskDownload\a_学习资料\mysql_面试笔记配图\`
> 来源文件：`最全MySQL8.0实战教程.pptx`（位于资料目录的 PPT 讲义子目录）

| 图片文件名 | 插入位置 | 来源页码 |
|---|---|---|
| 01-show-processlist结果表.png | 十四、show processlist 后 | 第 435 页 |
| 02-MyISAM-B+Tree索引结构.png | 十、B+Tree 原理后 | 第 384 页 |
| 03-InnoDB-B+Tree索引结构.png | 十、B+Tree 原理后 | 第 385 页 |
| 04-MyISAM索引与数据分离.png | 十、B+Tree 原理后 | 第 344 页 |
| 05-事务ACID四大特性.png | 十一、ACID 说明后 | 第 401 页 |
| 06-事务四种隔离级别.png | 十一、隔离级别表后 | 第 403 页 |
| 07-存储引擎锁支持对比.png | 十二、锁粒度与类型后 | 第 410 页 |
| 08-EXPLAIN-select_type含义.png | 十四、EXPLAIN id 后 | 第 442 页 |
| 09-EXPLAIN-type访问类型.png | 十四、type 排序后 | 第 443 页 |
| 10-EXPLAIN-extra含义.png | 十四、EXPLAIN 字段表后 | 第 445 页 |
