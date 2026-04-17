# Visual FoxPro 实验步骤傻瓜版

## 一、先做准备

### 1. 打开软件

双击 Visual FoxPro 9 图标，进入主界面。

### 2. 打开命令窗口

点击顶部菜单：

`窗口 -> 命令窗口`

如果屏幕中间出现一个标题为“命令”的小窗口，就说明打开成功了。

### 3. 复制下面这条命令并回车

```foxpro
OPEN DATABASE "D:\SynologyDrive\SynologyDrive\Obsidian\Obsidian_青山\管理系统中计算机应用\StudentCourseDB_VFP_20260415_191852\StudentCourseDB.DBC"
```

作用：

- 打开我已经帮你生成好的数据库。

### 4. 再输入下面这条命令并回车

```foxpro
MODIFY DATABASE
```

作用：

- 打开数据库设计器。
- 打开后你会看到数据库中的表、视图等对象。

---

## 实验 1 傻瓜步骤

### 题目目标

熟悉命令窗口、项目管理器、数据库设计器。

### 操作步骤

#### 第 1 步

点击：

`窗口 -> 命令窗口`

作用：

- 打开命令输入窗口。

#### 第 2 步

在命令窗口输入：

```foxpro
CREATE PROJECT StudentCoursePJX
```

回车。

作用：

- 新建一个项目。

#### 第 3 步

输入：

```foxpro
MODIFY PROJECT StudentCoursePJX
```

回车。

作用：

- 打开项目管理器。

#### 第 4 步

输入：

```foxpro
CREATE DATABASE StudentCourseDB
```

回车。

作用：

- 新建一个数据库。

#### 第 5 步

输入：

```foxpro
MODIFY DATABASE
```

回车。

作用：

- 打开数据库设计器。

### 实验 1 结果

你应该能看到：

- 命令窗口
- 项目管理器
- 数据库设计器

### 实验 1 可直接写的结论

熟悉了 Visual FoxPro 中命令窗口、项目管理器和数据库设计器的打开方法，掌握了项目和数据库的创建操作。

---

## 实验 2 傻瓜步骤

### 题目目标

学会数据库的创建、打开、选择、关闭。

### 操作步骤

#### 第 1 步：先关闭所有数据库

```foxpro
CLOSE DATABASES ALL
```

作用：

- 防止前面打开的数据库影响当前实验。

#### 第 2 步：创建新数据库

```foxpro
CREATE DATABASE StudentCourseDB2
```

作用：

- 创建一个新的数据库 `StudentCourseDB2`。

#### 第 3 步：打开数据库

```foxpro
OPEN DATABASE StudentCourseDB2
```

作用：

- 打开刚创建的数据库。

#### 第 4 步：查看数据库设计器

```foxpro
MODIFY DATABASE
```

作用：

- 查看数据库中的对象。

#### 第 5 步：设置当前数据库

```foxpro
SET DATABASE TO StudentCourseDB2
```

作用：

- 把这个数据库设为当前工作数据库。

#### 第 6 步：关闭数据库

```foxpro
CLOSE DATABASES ALL
```

作用：

- 关闭全部数据库。

### 实验 2 可直接写的结论

掌握了数据库的创建、打开、设置和关闭方法，了解了数据库备份和删除前应先关闭数据库。

---

## 实验 3 傻瓜步骤

### 题目目标

创建表、插入数据、查看表结构、浏览记录。

### 操作步骤

#### 第 1 步：打开数据库

```foxpro
OPEN DATABASE "D:\SynologyDrive\SynologyDrive\Obsidian\Obsidian_青山\管理系统中计算机应用\StudentCourseDB_VFP_20260415_191852\StudentCourseDB.DBC"
```

#### 第 2 步：创建学生表

```foxpro
CREATE TABLE student ;
  (student_id C(8), ;
   student_name C(20), ;
   gender C(2), ;
   class_name C(20), ;
   birth_date D, ;
   phone C(11))
```

#### 第 3 步：创建课程表

```foxpro
CREATE TABLE course ;
  (course_id C(6), ;
   course_name C(30), ;
   credit N(3,1), ;
   teacher_name C(20), ;
   term_name C(20))
```

#### 第 4 步：创建成绩表

```foxpro
CREATE TABLE score ;
  (score_id C(10), ;
   student_id C(8), ;
   course_id C(6), ;
   usual_score N(5,1), ;
   exam_score N(5,1), ;
   total_score N(5,1))
```

#### 第 5 步：插入学生数据

```foxpro
INSERT INTO student VALUES ('20230001','张明','男','计科2301',{^2005-03-12},'13800000001')
INSERT INTO student VALUES ('20230002','李华','女','计科2301',{^2005-07-08},'13800000002')
INSERT INTO student VALUES ('20230003','王强','男','计科2302',{^2004-11-21},'13800000003')
```

#### 第 6 步：插入课程数据

```foxpro
INSERT INTO course VALUES ('C001','数据库原理',4.0,'王老师','2025-2026-2')
INSERT INTO course VALUES ('C002','管理信息系统',3.0,'李老师','2025-2026-2')
INSERT INTO course VALUES ('C003','Visual FoxPro 程序设计',3.5,'张老师','2025-2026-2')
```

#### 第 7 步：插入成绩数据

```foxpro
INSERT INTO score VALUES ('S000000001','20230001','C001',85,88,87)
INSERT INTO score VALUES ('S000000002','20230001','C003',82,90,87)
INSERT INTO score VALUES ('S000000003','20230002','C001',90,92,91)
```

#### 第 8 步：浏览学生表

```foxpro
USE student
BROWSE
```

你会看到学生表中的记录。

#### 第 9 步：查看表结构

```foxpro
DISPLAY STRUCTURE
```

你会看到字段名、类型和长度。

### 实验 3 可直接写的结论

掌握了数据表的创建、数据录入、表结构查看和记录浏览方法。

---

## 实验 4 傻瓜步骤

### 题目目标

建立索引并进行查找。

### 操作步骤

#### 第 1 步：为学生表建立索引

```foxpro
USE student EXCLUSIVE
INDEX ON student_id TAG sid
INDEX ON student_name TAG sname
USE
```

#### 第 2 步：为成绩表建立索引

```foxpro
USE score EXCLUSIVE
INDEX ON score_id TAG scid
INDEX ON student_id + course_id TAG scstu
USE
```

#### 第 3 步：查找某个学生

```foxpro
USE student
SET ORDER TO sid
SEEK '20230001'
? FOUND()
BROWSE
```

#### 第 4 步：删除姓名索引

```foxpro
USE student EXCLUSIVE
DELETE TAG sname
USE
```

### 实验 4 可直接写的结论

掌握了索引的建立、查找和删除方法，理解了索引对快速查找记录的作用。

---

## 实验 5 傻瓜步骤

### 题目目标

创建视图并查看视图数据。

### 操作步骤

#### 第 1 步：打开数据库

```foxpro
OPEN DATABASE "D:\SynologyDrive\SynologyDrive\Obsidian\Obsidian_青山\管理系统中计算机应用\StudentCourseDB_VFP_20260415_191852\StudentCourseDB.DBC"
```

#### 第 2 步：创建视图

```foxpro
CREATE SQL VIEW v_stuscore AS ;
SELECT s.student_id, s.student_name, c.course_name, c.teacher_name, sc.total_score ;
FROM student s, course c, score sc ;
WHERE s.student_id = sc.student_id AND c.course_id = sc.course_id
```

#### 第 3 步：浏览视图

```foxpro
USE v_stuscore
BROWSE
```

#### 第 4 步：删除视图

```foxpro
DELETE VIEW v_stuscore
```

### 实验 5 可直接写的结论

掌握了视图的创建、查看和删除方法，理解了视图是基于基本表建立的逻辑对象。

---

## 实验 6 傻瓜步骤

### 题目目标

掌握常见 SQL 查询。

### 操作步骤

#### 1. 简单查询

```foxpro
SELECT student_id, student_name, class_name FROM student
```

#### 2. 条件查询

```foxpro
SELECT * FROM score WHERE total_score >= 90
```

#### 3. 聚合查询

```foxpro
SELECT course_id, AVG(total_score) AS avg_score FROM score GROUP BY course_id
```

#### 4. 连接查询

```foxpro
SELECT s.student_name, c.course_name, sc.total_score ;
FROM student s, course c, score sc ;
WHERE s.student_id = sc.student_id AND c.course_id = sc.course_id
```

#### 5. 嵌套查询

```foxpro
SELECT student_name ;
FROM student ;
WHERE student_id IN ;
  (SELECT student_id FROM score WHERE course_id IN ;
    (SELECT course_id FROM course WHERE course_name = 'Visual FoxPro 程序设计'))
```

#### 6. 联合查询

```foxpro
SELECT student_id, student_name, class_name FROM student WHERE class_name = '计科2301' ;
UNION ;
SELECT student_id, student_name, class_name FROM student WHERE class_name = '信管2301'
```

### 实验 6 可直接写的结论

掌握了简单查询、条件查询、聚合查询、连接查询、嵌套查询和联合查询的基本写法。

---

## 实验 7 傻瓜步骤

### 重要提醒

这个实验在 Visual FoxPro 本地数据库里通常不能像 SQL Server 那样真实完成。

所以你考试时要这样写：

- 前 6 个实验在 VFP 中可真实操作。
- 实验 7 为理论模拟题。

### 可直接写的理论答案

- `admin`：具有全部权限
- `teacher`：只能查询学生和成绩信息
- `operator`：可以录入和修改成绩，但不能删除学生信息

### 可写的示意 SQL

```sql
CREATE ROLE admin;
CREATE ROLE teacher;
CREATE ROLE operator;

GRANT SELECT, INSERT, UPDATE, DELETE ON student TO admin;
GRANT SELECT ON student TO teacher;
GRANT SELECT, INSERT, UPDATE ON score TO operator;
DENY DELETE ON student TO operator;
REVOKE SELECT ON student FROM teacher;
```

### 实验 7 可直接写的结论

理解了角色管理和权限控制的作用，知道角色划分有助于提高数据库安全性。

---

## 最后提醒

如果你考试时特别紧张，就记住这几个核心命令：

```foxpro
OPEN DATABASE "完整路径"
MODIFY DATABASE
USE student
BROWSE
DISPLAY STRUCTURE
SELECT * FROM student
```

这几个命令足够支撑你完成最基础的操作题。
