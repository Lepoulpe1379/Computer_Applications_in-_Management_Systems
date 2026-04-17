# Visual FoxPro 实验步骤与参考答案

## 一、先说明

你当前使用的是 **Visual FoxPro 9 中文版**。做实验时，最常用的是两种方式：

- 菜单操作：通过菜单、项目管理器、数据库设计器完成操作
- 命令窗口操作：直接输入 VFP 命令或 SQL 语句

你最需要先学会这几个位置：

- `窗口 -> 命令窗口`：打开命令窗口
- `工具 -> 项目管理器`：打开项目管理器
- `文件 -> 打开`：打开数据库、表等文件
- `窗口 -> 数据工作期`：查看当前已经打开了哪些表

---

## 二、先打开老师要用的数据库

如果你要使用已经生成好的真实数据库，先在命令窗口输入：

```foxpro
OPEN DATABASE "D:\SynologyDrive\SynologyDrive\Obsidian\Obsidian_青山\管理系统中计算机应用\StudentCourseDB_VFP_20260415_191852\StudentCourseDB.DBC"
MODIFY DATABASE
```

### 命令含义

- `OPEN DATABASE`：打开数据库
- 双引号中的完整路径：指定数据库文件所在位置
- `MODIFY DATABASE`：打开当前数据库的设计器

### 逐行中文注释

```foxpro
OPEN DATABASE "D:\SynologyDrive\SynologyDrive\Obsidian\Obsidian_青山\管理系统中计算机应用\StudentCourseDB_VFP_20260415_191852\StudentCourseDB.DBC"  && 打开指定路径下的数据库文件
MODIFY DATABASE  && 打开数据库设计器，查看表、视图等对象
```

---

## 实验 1：熟悉 Visual FoxPro 的操作窗口及菜单命令

### 1. 实验题

启动 Visual FoxPro，新建项目文件 `StudentCoursePJX`，在命令窗口、项目管理器和数据库设计器之间进行切换操作。

### 2. 窗口操作步骤

1. 打开 Visual FoxPro。
2. 点击 `工具 -> 项目管理器`。
3. 如果弹出新建项目窗口，输入项目名 `StudentCoursePJX`，选择保存位置后确定。
4. 点击 `窗口 -> 命令窗口`，打开命令窗口。
5. 在命令窗口输入创建数据库命令。
6. 再输入打开数据库设计器命令。
7. 在 `命令窗口`、`项目管理器`、`数据库设计器` 三个窗口之间切换，熟悉位置。

### 3. 参考答案命令

```foxpro
CREATE PROJECT StudentCoursePJX
CREATE DATABASE StudentCourseDB
MODIFY PROJECT StudentCoursePJX
MODIFY DATABASE
```

### 4. 每条命令的意思

#### 1

```foxpro
CREATE PROJECT StudentCoursePJX
```

- `CREATE`：创建
- `PROJECT`：项目
- `StudentCoursePJX`：项目名称
- 整句意思：创建一个名为 `StudentCoursePJX` 的项目文件

带中文注释的写法：

```foxpro
CREATE PROJECT StudentCoursePJX  && 创建项目文件 StudentCoursePJX
```

#### 2

```foxpro
CREATE DATABASE StudentCourseDB
```

- `CREATE`：创建
- `DATABASE`：数据库
- `StudentCourseDB`：数据库名称
- 整句意思：创建一个名为 `StudentCourseDB` 的数据库

带中文注释的写法：

```foxpro
CREATE DATABASE StudentCourseDB  && 创建数据库 StudentCourseDB
```

#### 3

```foxpro
MODIFY PROJECT StudentCoursePJX
```

- `MODIFY`：打开并修改
- `PROJECT`：项目
- `StudentCoursePJX`：项目名称
- 整句意思：打开这个项目的项目管理器

带中文注释的写法：

```foxpro
MODIFY PROJECT StudentCoursePJX  && 打开 StudentCoursePJX 项目进行管理
```

#### 4

```foxpro
MODIFY DATABASE
```

- `MODIFY`：打开并编辑
- `DATABASE`：当前数据库
- 整句意思：打开当前数据库设计器

带中文注释的写法：

```foxpro
MODIFY DATABASE  && 打开当前数据库设计器
```

### 5. 实验结论可写

- 熟悉了项目管理器、命令窗口和数据库设计器的基本位置与功能。
- 掌握了项目创建和数据库创建的基本命令。

---

## 实验 2：数据库管理操作

### 1. 实验题

创建、查看、选择、修改数据库，并说明删除数据库时的注意事项。

### 2. 窗口操作步骤

1. 在命令窗口关闭当前已打开数据库。
2. 创建一个新的数据库。
3. 打开该数据库并进入数据库设计器。
4. 设置该数据库为当前工作数据库。
5. 关闭全部数据库。

### 3. 参考答案命令

```foxpro
CLOSE DATABASES ALL
CREATE DATABASE StudentCourseDB2
OPEN DATABASE StudentCourseDB2
MODIFY DATABASE
SET DATABASE TO StudentCourseDB2
CLOSE DATABASES ALL
```

### 4. 每条命令的意思

#### 1

```foxpro
CLOSE DATABASES ALL
```

- `CLOSE`：关闭
- `DATABASES`：数据库
- `ALL`：全部
- 整句意思：关闭当前已经打开的所有数据库

带中文注释的写法：

```foxpro
CLOSE DATABASES ALL  && 关闭当前已经打开的全部数据库
```

#### 2

```foxpro
CREATE DATABASE StudentCourseDB2
```

- 创建名为 `StudentCourseDB2` 的数据库

带中文注释的写法：

```foxpro
CREATE DATABASE StudentCourseDB2  && 创建数据库 StudentCourseDB2
```

#### 3

```foxpro
OPEN DATABASE StudentCourseDB2
```

- `OPEN`：打开
- `DATABASE`：数据库
- `StudentCourseDB2`：数据库名
- 整句意思：打开数据库 `StudentCourseDB2`

带中文注释的写法：

```foxpro
OPEN DATABASE StudentCourseDB2  && 打开数据库 StudentCourseDB2
```

#### 4

```foxpro
MODIFY DATABASE
```

- 打开当前数据库设计器

带中文注释的写法：

```foxpro
MODIFY DATABASE  && 打开当前数据库设计器
```

#### 5

```foxpro
SET DATABASE TO StudentCourseDB2
```

- `SET`：设置
- `DATABASE TO`：设置当前数据库为
- `StudentCourseDB2`：数据库名
- 整句意思：把 `StudentCourseDB2` 设为当前工作数据库

带中文注释的写法：

```foxpro
SET DATABASE TO StudentCourseDB2  && 设置 StudentCourseDB2 为当前数据库
```

#### 6

```foxpro
CLOSE DATABASES ALL
```

- 关闭所有数据库

带中文注释的写法：

```foxpro
CLOSE DATABASES ALL  && 关闭当前所有数据库
```

### 5. 删除数据库注意事项

- 删除前要先关闭数据库。
- VFP 数据库不只有 `.dbc` 文件，还包括 `.dct` 和 `.dcx` 文件。
- 删除前最好先备份。
- 如果数据库中包含表、视图、索引等对象，要确认是否要一并保留。

### 6. 实验结论可写

- 掌握了数据库的创建、打开、设置当前数据库和关闭数据库的方法。
- 了解了数据库容器文件的组成以及删除前需要先备份。

---

## 实验 3：数据表操作

### 1. 实验题

创建 `student`、`course`、`score` 三张表，并录入样例数据。

### 2. 窗口操作步骤

1. 先打开数据库。
2. 打开数据库设计器。
3. 在数据库设计器中新建表，或在命令窗口直接使用 `CREATE TABLE`。
4. 建表完成后查看表结构。
5. 录入数据。
6. 浏览表内容，检查是否成功。

### 3. 打开数据库命令

```foxpro
OPEN DATABASE "D:\SynologyDrive\SynologyDrive\Obsidian\Obsidian_青山\管理系统中计算机应用\StudentCourseDB_VFP_20260415_191852\StudentCourseDB.DBC"
MODIFY DATABASE
```

### 4. 命令含义与中文注释

```foxpro
OPEN DATABASE "D:\SynologyDrive\SynologyDrive\Obsidian\Obsidian_青山\管理系统中计算机应用\StudentCourseDB_VFP_20260415_191852\StudentCourseDB.DBC"  && 打开数据库文件
MODIFY DATABASE  && 打开数据库设计器
```

### 5. 参考建表命令

```foxpro
CREATE TABLE student ;
  (student_id C(8), ;
   student_name C(20), ;
   gender C(2), ;
   class_name C(20), ;
   birth_date D, ;
   phone C(11))

CREATE TABLE course ;
  (course_id C(6), ;
   course_name C(30), ;
   credit N(3,1), ;
   teacher_name C(20), ;
   term_name C(20))

CREATE TABLE score ;
  (score_id C(10), ;
   student_id C(8), ;
   course_id C(6), ;
   usual_score N(5,1), ;
   exam_score N(5,1), ;
   total_score N(5,1))
```

### 6. 每条建表命令的意思

#### 1. 创建学生表

```foxpro
CREATE TABLE student ;
  (student_id C(8), ;
   student_name C(20), ;
   gender C(2), ;
   class_name C(20), ;
   birth_date D, ;
   phone C(11))
```

- `CREATE TABLE`：创建表
- `student`：表名
- `student_id C(8)`：学号字段，字符型，长度 8
- `student_name C(20)`：姓名字段，字符型，长度 20
- `gender C(2)`：性别字段，字符型，长度 2
- `class_name C(20)`：班级字段，字符型，长度 20
- `birth_date D`：出生日期字段，日期型
- `phone C(11)`：手机号字段，字符型，长度 11
- 行尾的 `;`：表示命令未结束，下一行继续

带中文注释的写法：

```foxpro
CREATE TABLE student ;  && 创建 student 学生表
  (student_id C(8), ;   && student_id：学号，字符型，长度 8
   student_name C(20), ;&& student_name：姓名，字符型，长度 20
   gender C(2), ;       && gender：性别，字符型，长度 2
   class_name C(20), ;  && class_name：班级，字符型，长度 20
   birth_date D, ;      && birth_date：出生日期，日期型
   phone C(11))         && phone：手机号，字符型，长度 11
```

#### 2. 创建课程表

```foxpro
CREATE TABLE course ;
  (course_id C(6), ;
   course_name C(30), ;
   credit N(3,1), ;
   teacher_name C(20), ;
   term_name C(20))
```

- `course_id C(6)`：课程编号，字符型，长度 6
- `course_name C(30)`：课程名，字符型，长度 30
- `credit N(3,1)`：学分，数值型，总位数 3，小数位 1
- `teacher_name C(20)`：教师名，字符型，长度 20
- `term_name C(20)`：学期名，字符型，长度 20

带中文注释的写法：

```foxpro
CREATE TABLE course ;   && 创建 course 课程表
  (course_id C(6), ;    && course_id：课程编号，字符型，长度 6
   course_name C(30), ; && course_name：课程名称，字符型，长度 30
   credit N(3,1), ;     && credit：学分，数值型，3 位总长度，1 位小数
   teacher_name C(20), ;&& teacher_name：任课教师，字符型，长度 20
   term_name C(20))     && term_name：学期名称，字符型，长度 20
```

#### 3. 创建成绩表

```foxpro
CREATE TABLE score ;
  (score_id C(10), ;
   student_id C(8), ;
   course_id C(6), ;
   usual_score N(5,1), ;
   exam_score N(5,1), ;
   total_score N(5,1))
```

- `score_id C(10)`：成绩编号
- `student_id C(8)`：学号
- `course_id C(6)`：课程编号
- `usual_score N(5,1)`：平时成绩
- `exam_score N(5,1)`：考试成绩
- `total_score N(5,1)`：总评成绩

带中文注释的写法：

```foxpro
CREATE TABLE score ;       && 创建 score 成绩表
  (score_id C(10), ;       && score_id：成绩编号，字符型，长度 10
   student_id C(8), ;      && student_id：学号，字符型，长度 8
   course_id C(6), ;       && course_id：课程编号，字符型，长度 6
   usual_score N(5,1), ;   && usual_score：平时成绩，数值型，1 位小数
   exam_score N(5,1), ;    && exam_score：考试成绩，数值型，1 位小数
   total_score N(5,1))     && total_score：总评成绩，数值型，1 位小数
```

### 7. 参考插入数据命令

```foxpro
INSERT INTO student VALUES ('20230001','张明','男','计科2301',{^2005-03-12},'13800000001')
INSERT INTO student VALUES ('20230002','李华','女','计科2301',{^2005-07-08},'13800000002')
INSERT INTO student VALUES ('20230003','王强','男','计科2302',{^2004-11-21},'13800000003')

INSERT INTO course VALUES ('C001','数据库原理',4.0,'王老师','2025-2026-2')
INSERT INTO course VALUES ('C002','管理信息系统',3.0,'李老师','2025-2026-2')
INSERT INTO course VALUES ('C003','Visual FoxPro 程序设计',3.5,'张老师','2025-2026-2')

INSERT INTO score VALUES ('S000000001','20230001','C001',85,88,87)
INSERT INTO score VALUES ('S000000002','20230001','C003',82,90,87)
INSERT INTO score VALUES ('S000000003','20230002','C001',90,92,91)
```

### 8. 每条插入命令的意思

#### 1. 向学生表插入一条记录

```foxpro
INSERT INTO student VALUES ('20230001','张明','男','计科2301',{^2005-03-12},'13800000001')
```

- `INSERT INTO`：向某张表插入记录
- `student`：学生表
- `VALUES`：后面写具体数据值
- `'20230001'`：学号
- `'张明'`：姓名
- `'男'`：性别
- `'计科2301'`：班级
- `{^2005-03-12}`：出生日期，VFP 日期常量
- `'13800000001'`：电话

带中文注释的写法：

```foxpro
INSERT INTO student VALUES ('20230001','张明','男','计科2301',{^2005-03-12},'13800000001')  && 向 student 表插入张明的学生记录
```

#### 2. 向课程表插入一条记录

```foxpro
INSERT INTO course VALUES ('C001','数据库原理',4.0,'王老师','2025-2026-2')
```

- 向课程表插入一条记录
- `C001`：课程编号
- `数据库原理`：课程名称
- `4.0`：学分
- `王老师`：任课教师
- `2025-2026-2`：学期

带中文注释的写法：

```foxpro
INSERT INTO course VALUES ('C001','数据库原理',4.0,'王老师','2025-2026-2')  && 向 course 表插入一门课程
```

#### 3. 向成绩表插入一条记录

```foxpro
INSERT INTO score VALUES ('S000000001','20230001','C001',85,88,87)
```

- 向成绩表插入一条成绩记录
- `S000000001`：成绩编号
- `20230001`：学号
- `C001`：课程编号
- `85`：平时成绩
- `88`：考试成绩
- `87`：总评成绩

带中文注释的写法：

```foxpro
INSERT INTO score VALUES ('S000000001','20230001','C001',85,88,87)  && 向 score 表插入一条成绩记录
```

### 9. 查看表结构命令

```foxpro
MODIFY STRUCTURE
DISPLAY STRUCTURE
```

#### 命令解释

`MODIFY STRUCTURE`

- `MODIFY`：修改
- `STRUCTURE`：结构
- 整句意思：打开当前表结构设计器，用来修改字段

带中文注释的写法：

```foxpro
MODIFY STRUCTURE  && 打开当前表结构设计器
```

`DISPLAY STRUCTURE`

- `DISPLAY`：显示
- `STRUCTURE`：结构
- 整句意思：显示当前表结构信息

带中文注释的写法：

```foxpro
DISPLAY STRUCTURE  && 显示当前表的字段结构
```

### 10. 浏览数据命令

```foxpro
USE student
BROWSE
```

#### 命令解释

`USE student`

- `USE`：打开表
- `student`：学生表
- 整句意思：打开学生表

带中文注释的写法：

```foxpro
USE student  && 打开 student 学生表
```

`BROWSE`

- 以表格方式浏览当前打开的表数据

带中文注释的写法：

```foxpro
BROWSE  && 以表格形式浏览当前表中的记录
```

### 11. 实验结论可写

- 掌握了数据表创建、字段设置和数据录入的方法。
- 掌握了查看表结构和浏览表数据的基本命令。

---

## 实验 4：索引操作

### 1. 实验题

对 `student` 表和 `score` 表建立索引，并比较查找效果。

### 2. 窗口操作步骤

1. 打开数据库。
2. 打开需要建立索引的表。
3. 以独占方式打开表，建立索引。
4. 设置索引顺序。
5. 使用 `SEEK` 查找记录。
6. 删除索引并观察效果。

### 3. 参考索引命令

```foxpro
USE student EXCLUSIVE
INDEX ON student_id TAG sid
INDEX ON student_name TAG sname
USE

USE course EXCLUSIVE
INDEX ON course_id TAG cid
INDEX ON course_name TAG cname
USE

USE score EXCLUSIVE
INDEX ON score_id TAG scid
INDEX ON student_id + course_id TAG scstu
USE
```

### 4. 每条命令的意思

#### 1

```foxpro
USE student EXCLUSIVE
```

- `USE`：打开表
- `student`：学生表
- `EXCLUSIVE`：独占方式打开
- 整句意思：以独占方式打开学生表，便于建立索引或修改结构

带中文注释的写法：

```foxpro
USE student EXCLUSIVE  && 以独占方式打开 student 表，准备建索引
```

#### 2

```foxpro
INDEX ON student_id TAG sid
```

- `INDEX ON`：根据某字段建立索引
- `student_id`：按学号字段建索引
- `TAG sid`：索引标签名叫 `sid`
- 整句意思：按学号建立一个索引

带中文注释的写法：

```foxpro
INDEX ON student_id TAG sid  && 按 student_id 字段建立索引，标签名 sid
```

#### 3

```foxpro
INDEX ON student_name TAG sname
```

- 按姓名字段建立索引
- 索引标签名为 `sname`

带中文注释的写法：

```foxpro
INDEX ON student_name TAG sname  && 按 student_name 字段建立索引，标签名 sname
```

#### 4

```foxpro
USE
```

- 单独写 `USE` 表示关闭当前表

带中文注释的写法：

```foxpro
USE  && 关闭当前打开的表
```

#### 5

```foxpro
INDEX ON student_id + course_id TAG scstu
```

- `student_id + course_id`：把两个字段拼接后作为索引表达式
- `TAG scstu`：索引标签名为 `scstu`
- 整句意思：建立复合索引，便于按“学号 + 课程号”组合查找

带中文注释的写法：

```foxpro
INDEX ON student_id + course_id TAG scstu  && 以学号和课程号的组合建立复合索引
```

### 5. 参考查找命令

```foxpro
USE student
SET ORDER TO sid
SEEK '20230001'
? FOUND()
BROWSE
```

### 6. 每条查找命令的意思

#### 1

```foxpro
USE student
```

- 打开学生表

带中文注释的写法：

```foxpro
USE student  && 打开 student 表
```

#### 2

```foxpro
SET ORDER TO sid
```

- `SET ORDER TO`：设置当前索引顺序
- `sid`：使用名为 `sid` 的索引
- 整句意思：让当前表按学号索引顺序排列

带中文注释的写法：

```foxpro
SET ORDER TO sid  && 设置当前索引顺序为 sid，也就是按学号查找
```

#### 3

```foxpro
SEEK '20230001'
```

- `SEEK`：快速查找
- `'20230001'`：要查找的关键值
- 整句意思：在当前索引中查找学号为 `20230001` 的记录

带中文注释的写法：

```foxpro
SEEK '20230001'  && 在当前索引顺序下查找学号 20230001
```

#### 4

```foxpro
? FOUND()
```

- `?`：显示结果
- `FOUND()`：判断刚才是否找到记录
- 返回 `.T.` 表示找到
- 返回 `.F.` 表示没找到

带中文注释的写法：

```foxpro
? FOUND()  && 显示上一条 SEEK 命令是否查找成功
```

#### 5

```foxpro
BROWSE
```

- 浏览当前记录位置所在的表

带中文注释的写法：

```foxpro
BROWSE  && 浏览当前表数据，查看找到的记录
```

### 7. 删除索引命令

```foxpro
USE student EXCLUSIVE
DELETE TAG sname
USE
```

### 8. 命令解释

`DELETE TAG sname`

- `DELETE TAG`：删除索引标签
- `sname`：要删除的索引名称
- 整句意思：删除姓名索引

带中文注释的写法：

```foxpro
DELETE TAG sname  && 删除名为 sname 的索引标签
```

### 9. 实验结论可写

- 建立索引后，按索引字段查找记录更快更方便。
- 通过设置索引顺序，可以改变记录浏览时的排列方式。
- 删除索引后，对应索引查找方式将不能继续使用。

---

## 实验 5：视图操作

### 1. 实验题

创建学生成绩视图，并比较视图与基本表的区别。

### 2. 窗口操作步骤

1. 打开数据库。
2. 在命令窗口输入创建视图语句。
3. 执行后在数据库设计器中查看视图。
4. 打开视图并浏览数据。
5. 删除视图。

### 3. 参考创建视图命令

```foxpro
CREATE SQL VIEW v_stuscore AS ;
SELECT s.student_id, s.student_name, c.course_name, c.teacher_name, sc.total_score ;
FROM student s, course c, score sc ;
WHERE s.student_id = sc.student_id AND c.course_id = sc.course_id
```

### 4. 每条命令的意思

#### 整条命令说明

- `CREATE SQL VIEW`：创建 SQL 视图
- `v_stuscore`：视图名
- `AS`：后面是视图定义
- `SELECT ...`：指定视图中要显示哪些字段
- `FROM ...`：指定数据来自哪些表
- `WHERE ...`：指定表之间如何关联

#### 带中文注释的写法

```foxpro
CREATE SQL VIEW v_stuscore AS ;                                              && 创建名为 v_stuscore 的 SQL 视图
SELECT s.student_id, s.student_name, c.course_name, c.teacher_name, sc.total_score ;  && 视图中显示学号、姓名、课程名、教师名、总评成绩
FROM student s, course c, score sc ;                                         && 数据来自 student、course、score 三张表
WHERE s.student_id = sc.student_id AND c.course_id = sc.course_id            && 用学号和课程号把三张表正确关联起来
```

### 5. 查看视图数据命令

```foxpro
USE v_stuscore
BROWSE
```

#### 命令解释

`USE v_stuscore`

- 打开名为 `v_stuscore` 的视图

带中文注释的写法：

```foxpro
USE v_stuscore  && 打开视图 v_stuscore
```

`BROWSE`

- 浏览当前视图结果

带中文注释的写法：

```foxpro
BROWSE  && 浏览视图中的查询结果
```

### 6. 删除视图命令

```foxpro
DELETE VIEW v_stuscore
```

#### 命令解释

- `DELETE VIEW`：删除视图
- `v_stuscore`：视图名

带中文注释的写法：

```foxpro
DELETE VIEW v_stuscore  && 删除视图 v_stuscore
```

### 7. 视图与表的区别参考答案

- 表：真实存储数据
- 视图：通常不直接保存数据，主要保存查询定义
- 视图便于把多张表中的数据组合后展示出来
- 表是基础对象，视图依赖表存在

### 8. 实验结论可写

- 掌握了视图的创建、查看和删除方法。
- 理解了视图是基于表建立的逻辑查询对象。

---

## 实验 6：查询操作

### 1. 实验题

完成简单查询、条件查询、聚合查询、连接查询、嵌套查询和联合查询。

### 2. 窗口操作步骤

1. 打开数据库。
2. 打开命令窗口。
3. 直接输入 `SELECT` 查询语句。
4. 执行后查看结果。

### 3. 参考答案 SQL

#### （1）简单查询

查询所有学生的学号、姓名、班级：

```foxpro
SELECT student_id, student_name, class_name FROM student
```

命令解释：

- `SELECT`：查询
- `student_id, student_name, class_name`：要显示的字段
- `FROM student`：从学生表取数据

带中文注释的写法：

```foxpro
SELECT student_id, student_name, class_name FROM student  && 查询 student 表中的学号、姓名、班级
```

#### （2）条件查询

查询总评成绩大于等于 90 分的记录：

```foxpro
SELECT * FROM score WHERE total_score >= 90
```

命令解释：

- `SELECT *`：查询所有字段
- `FROM score`：从成绩表查询
- `WHERE total_score >= 90`：筛选总评成绩不低于 90 的记录

带中文注释的写法：

```foxpro
SELECT * FROM score WHERE total_score >= 90  && 查询总评成绩大于等于 90 的成绩记录
```

如果要求同时显示学生姓名：

```foxpro
SELECT s.student_name, sc.course_id, sc.total_score ;
FROM student s, score sc ;
WHERE s.student_id = sc.student_id AND sc.total_score >= 90
```

命令解释：

- `s.student_name`：显示学生姓名
- `sc.course_id`：显示课程号
- `sc.total_score`：显示总评成绩
- `FROM student s, score sc`：从学生表和成绩表取数据，并给表起别名
- `WHERE s.student_id = sc.student_id`：按学号关联两张表
- `AND sc.total_score >= 90`：筛选出总评 90 分及以上的记录

带中文注释的写法：

```foxpro
SELECT s.student_name, sc.course_id, sc.total_score ;          && 查询学生姓名、课程号和总评成绩
FROM student s, score sc ;                                     && 数据来自 student 表和 score 表
WHERE s.student_id = sc.student_id AND sc.total_score >= 90    && 先按学号关联，再筛选总评不低于 90 分
```

#### （3）聚合查询

统计每门课程的平均总评成绩：

```foxpro
SELECT course_id, AVG(total_score) AS avg_score ;
FROM score ;
GROUP BY course_id
```

命令解释：

- `AVG(total_score)`：求平均分
- `AS avg_score`：给结果列取别名 `avg_score`
- `GROUP BY course_id`：按课程编号分组统计

带中文注释的写法：

```foxpro
SELECT course_id, AVG(total_score) AS avg_score ;  && 按课程编号统计平均总评成绩
FROM score ;                                       && 数据来自 score 表
GROUP BY course_id                                 && 以 course_id 分组
```

如果要求同时显示课程名称：

```foxpro
SELECT c.course_name, AVG(sc.total_score) AS avg_score ;
FROM course c, score sc ;
WHERE c.course_id = sc.course_id ;
GROUP BY c.course_name
```

命令解释：

- `c.course_name`：显示课程名称
- `AVG(sc.total_score)`：计算平均总评成绩
- `FROM course c, score sc`：使用课程表和成绩表
- `WHERE c.course_id = sc.course_id`：按课程号关联
- `GROUP BY c.course_name`：按课程名称分组

带中文注释的写法：

```foxpro
SELECT c.course_name, AVG(sc.total_score) AS avg_score ;  && 查询每门课程的平均总评成绩
FROM course c, score sc ;                                 && 数据来自 course 表和 score 表
WHERE c.course_id = sc.course_id ;                        && 按课程编号关联两张表
GROUP BY c.course_name                                    && 按课程名称分组统计
```

#### （4）连接查询

查询每个学生的姓名、课程名称、总评成绩：

```foxpro
SELECT s.student_name, c.course_name, sc.total_score ;
FROM student s, course c, score sc ;
WHERE s.student_id = sc.student_id AND c.course_id = sc.course_id
```

命令解释：

- `s.student_name`：学生姓名
- `c.course_name`：课程名称
- `sc.total_score`：总评成绩
- `FROM ...`：三张表一起参与查询
- `WHERE ...`：用学号和课程号把三张表关联起来

带中文注释的写法：

```foxpro
SELECT s.student_name, c.course_name, sc.total_score ;                  && 查询学生姓名、课程名称、总评成绩
FROM student s, course c, score sc ;                                    && 使用 student、course、score 三张表
WHERE s.student_id = sc.student_id AND c.course_id = sc.course_id       && 用学号和课程号把三张表连接起来
```

#### （5）嵌套查询

查询选修了“Visual FoxPro 程序设计”的学生姓名：

```foxpro
SELECT student_name ;
FROM student ;
WHERE student_id IN ;
  (SELECT student_id FROM score WHERE course_id IN ;
    (SELECT course_id FROM course WHERE course_name = 'Visual FoxPro 程序设计'))
```

命令解释：

- 最里面一层：先找课程名是“Visual FoxPro 程序设计”的课程编号
- 中间一层：再到成绩表中找选了这门课的学生学号
- 最外层：最后到学生表中查这些学号对应的姓名

带中文注释的写法：

```foxpro
SELECT student_name ;                                                           && 最终输出学生姓名
FROM student ;                                                                  && 从 student 表中查姓名
WHERE student_id IN ;                                                           && 只保留学号在子查询结果中的学生
  (SELECT student_id FROM score WHERE course_id IN ;                            && 在 score 表中查出选了指定课程的学生学号
    (SELECT course_id FROM course WHERE course_name = 'Visual FoxPro 程序设计'))&& 先在 course 表中查出这门课的课程号
```

#### （6）联合查询

查询“计科2301”和“信管2301”两个班的学生名单：

```foxpro
SELECT student_id, student_name, class_name FROM student WHERE class_name = '计科2301' ;
UNION ;
SELECT student_id, student_name, class_name FROM student WHERE class_name = '信管2301'
```

命令解释：

- 第一条 `SELECT`：查询计科2301班学生
- `UNION`：把两个查询结果合并
- 第二条 `SELECT`：查询信管2301班学生

带中文注释的写法：

```foxpro
SELECT student_id, student_name, class_name FROM student WHERE class_name = '计科2301' ;  && 查询计科2301班学生
UNION ;                                                                                     && 把上下两个查询结果合并
SELECT student_id, student_name, class_name FROM student WHERE class_name = '信管2301'      && 查询信管2301班学生
```

### 4. 显示查询结果到浏览窗口

```foxpro
SELECT s.student_name, c.course_name, sc.total_score ;
FROM student s, course c, score sc ;
WHERE s.student_id = sc.student_id AND c.course_id = sc.course_id ;
INTO CURSOR temp_result

BROWSE
```

### 5. 命令解释

`INTO CURSOR temp_result`

- `INTO CURSOR`：把查询结果保存到临时游标
- `temp_result`：临时游标名称
- 整句意思：把当前查询结果存到一个临时结果表里，便于继续浏览

带中文注释的写法：

```foxpro
SELECT s.student_name, c.course_name, sc.total_score ;                  && 查询学生姓名、课程名和总评成绩
FROM student s, course c, score sc ;                                    && 数据来自三张表
WHERE s.student_id = sc.student_id AND c.course_id = sc.course_id ;     && 按学号和课程号关联三张表
INTO CURSOR temp_result                                                 && 把查询结果保存为临时游标 temp_result

BROWSE                                                                  && 浏览临时游标中的查询结果
```

### 6. 实验结论可写

- 掌握了简单查询、条件查询、聚合查询、连接查询、嵌套查询和联合查询的写法。
- 能够利用 SQL 从多张表中提取综合信息。

---

## 实验 7：用户权限、服务器角色及数据库角色

## 重要说明

如果老师要求你在 **Visual FoxPro 本地数据库** 中真实做出这一部分，要先说明：

- Visual FoxPro 本地数据库不是完整的客户端/服务器数据库管理系统
- 它不支持 SQL Server 那种完整的用户、服务器角色、数据库角色管理机制
- 所以这一题在 VFP 中通常作为**理论题**或**模拟题**来回答

也就是说：

- 实验 1 到实验 6 可以在 VFP 里真实完成
- 实验 7 更适合写概念答案和示意 SQL

### 1. 理论题参考答案

建立三个角色：

- `admin`：拥有全部管理权限
- `teacher`：只能查询学生和成绩信息
- `operator`：可以插入和修改成绩，但不能删除学生信息

### 2. 参考示意 SQL

以下语句更接近 **SQL Server** 的写法，用来答题可以，但不是在 VFP 本地数据库里真正执行的命令：

```sql
CREATE LOGIN admin_user WITH PASSWORD = '123456';
CREATE LOGIN teacher_user WITH PASSWORD = '123456';
CREATE LOGIN operator_user WITH PASSWORD = '123456';

CREATE USER admin_user FOR LOGIN admin_user;
CREATE USER teacher_user FOR LOGIN teacher_user;
CREATE USER operator_user FOR LOGIN operator_user;

CREATE ROLE admin;
CREATE ROLE teacher;
CREATE ROLE operator;

GRANT SELECT, INSERT, UPDATE, DELETE ON student TO admin;
GRANT SELECT, INSERT, UPDATE, DELETE ON course TO admin;
GRANT SELECT, INSERT, UPDATE, DELETE ON score TO admin;

GRANT SELECT ON student TO teacher;
GRANT SELECT ON score TO teacher;

GRANT SELECT, INSERT, UPDATE ON score TO operator;
DENY DELETE ON student TO operator;

EXEC sp_addrolemember 'admin', 'admin_user';
EXEC sp_addrolemember 'teacher', 'teacher_user';
EXEC sp_addrolemember 'operator', 'operator_user';
```

### 3. 每条命令的意思

#### 创建登录账户

```sql
CREATE LOGIN admin_user WITH PASSWORD = '123456';
```

- `CREATE LOGIN`：创建登录账户
- `admin_user`：登录名
- `WITH PASSWORD = '123456'`：设置密码

中文注释版：

```sql
CREATE LOGIN admin_user WITH PASSWORD = '123456'; -- 创建登录账户 admin_user，密码是 123456
```

#### 创建数据库用户

```sql
CREATE USER admin_user FOR LOGIN admin_user;
```

- `CREATE USER`：创建数据库用户
- `FOR LOGIN admin_user`：把该用户绑定到登录账户 `admin_user`

中文注释版：

```sql
CREATE USER admin_user FOR LOGIN admin_user; -- 创建数据库用户 admin_user，并关联同名登录账户
```

#### 创建角色

```sql
CREATE ROLE admin;
```

- `CREATE ROLE`：创建角色
- `admin`：角色名

中文注释版：

```sql
CREATE ROLE admin; -- 创建角色 admin
```

#### 授权

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON student TO admin;
```

- `GRANT`：授予权限
- `SELECT`：查询权限
- `INSERT`：插入权限
- `UPDATE`：修改权限
- `DELETE`：删除权限
- `ON student`：作用于学生表
- `TO admin`：授予给 `admin` 角色

中文注释版：

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON student TO admin; -- 把 student 表的增删改查权限授予 admin 角色
```

#### 拒绝权限

```sql
DENY DELETE ON student TO operator;
```

- `DENY`：明确拒绝
- `DELETE`：删除权限
- `ON student`：学生表
- `TO operator`：录入员角色

中文注释版：

```sql
DENY DELETE ON student TO operator; -- 禁止 operator 删除 student 表中的记录
```

#### 将用户加入角色

```sql
EXEC sp_addrolemember 'admin', 'admin_user';
```

- `EXEC`：执行存储过程
- `sp_addrolemember`：将用户加入角色
- `'admin'`：角色名
- `'admin_user'`：用户名

中文注释版：

```sql
EXEC sp_addrolemember 'admin', 'admin_user'; -- 把 admin_user 用户加入 admin 角色
```

### 4. 撤销权限参考答案

```sql
REVOKE SELECT ON student FROM teacher;
REVOKE INSERT, UPDATE ON score FROM operator;
```

#### 命令解释

`REVOKE SELECT ON student FROM teacher;`

- `REVOKE`：撤销权限
- `SELECT ON student`：撤销学生表查询权限
- `FROM teacher`：从 `teacher` 角色撤销

中文注释版：

```sql
REVOKE SELECT ON student FROM teacher; -- 撤销 teacher 角色对 student 表的查询权限
```

`REVOKE INSERT, UPDATE ON score FROM operator;`

- 撤销 `operator` 对 `score` 表的插入和修改权限

中文注释版：

```sql
REVOKE INSERT, UPDATE ON score FROM operator; -- 撤销 operator 对 score 表的插入和修改权限
```

### 5. 理论结论可写

- 角色管理可以把权限按职责分组，便于统一授权。
- 用户只应拥有完成工作所需的最小权限，以提高数据库安全性。
- 通过授权、拒绝和撤销权限，可以减少误操作和非法访问。

---

## 三、最常用的 VFP 命令速查

### 打开数据库

```foxpro
OPEN DATABASE "完整路径\StudentCourseDB.DBC"  && 打开指定路径下的数据库
```

### 关闭数据库

```foxpro
CLOSE DATABASES ALL  && 关闭当前全部数据库
```

### 打开表

```foxpro
USE student  && 打开 student 表
```

### 浏览表

```foxpro
BROWSE  && 以表格形式浏览当前表数据
```

### 查看表结构

```foxpro
DISPLAY STRUCTURE  && 显示当前表的结构信息
```

### 修改表结构

```foxpro
MODIFY STRUCTURE  && 打开当前表结构设计器
```

### 建立索引

```foxpro
INDEX ON student_id TAG sid  && 按 student_id 建立索引 sid
```

### 查找

```foxpro
SET ORDER TO sid   && 设置当前索引顺序为 sid
SEEK '20230001'    && 查找学号 20230001
? FOUND()          && 显示是否找到记录
```

### 执行查询

```foxpro
SELECT * FROM student  && 查询 student 表全部字段
```

---

## 四、建议你考试时的答题方式

- 如果题目要求“操作步骤”，优先写菜单路径和命令窗口操作。
- 如果题目要求“SQL 语句”，直接写本文件中的参考命令。
- 如果题目要求“解释命令”，就按“关键字含义 + 整句作用”的格式写。
- 如果题目要求“实验结论”或“结果分析”，可直接写各实验后面的“实验结论可写”。
- 实验 7 要特别注明：**Visual FoxPro 本地数据库不支持完整用户角色管理，以下为理论模拟答案。**

如果你还要，我下一步可以继续把这份文档再扩成：

1. 每条命令都改成“原命令 + 注释版命令 + 白话解释”三段式
2. 再补一份“适合背诵的精简版”供考前速记
