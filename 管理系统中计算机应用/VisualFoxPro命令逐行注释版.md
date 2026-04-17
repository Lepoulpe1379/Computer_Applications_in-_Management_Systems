# Visual FoxPro 命令逐行注释版

## 一、数据库操作命令

### 1.

```foxpro
OPEN DATABASE "D:\SynologyDrive\SynologyDrive\Obsidian\Obsidian_青山\管理系统中计算机应用\StudentCourseDB_VFP_20260415_191852\StudentCourseDB.DBC"
```

解释：

- `OPEN`：打开
- `DATABASE`：数据库
- 后面的双引号路径：数据库文件所在位置
- 整句意思：打开指定路径下的数据库

### 2.

```foxpro
MODIFY DATABASE
```

解释：

- `MODIFY`：修改、进入设计状态
- `DATABASE`：当前数据库
- 整句意思：打开数据库设计器

### 3.

```foxpro
CLOSE DATABASES ALL
```

解释：

- `CLOSE`：关闭
- `DATABASES`：数据库
- `ALL`：全部
- 整句意思：关闭当前打开的所有数据库

### 4.

```foxpro
CREATE DATABASE StudentCourseDB
```

解释：

- `CREATE`：创建
- `DATABASE`：数据库
- `StudentCourseDB`：数据库名称
- 整句意思：创建名为 `StudentCourseDB` 的数据库

### 5.

```foxpro
SET DATABASE TO StudentCourseDB
```

解释：

- `SET`：设置
- `DATABASE TO`：设置当前数据库为
- `StudentCourseDB`：数据库名称
- 整句意思：把 `StudentCourseDB` 设置为当前工作数据库

---

## 二、项目操作命令

### 6.

```foxpro
CREATE PROJECT StudentCoursePJX
```

解释：

- `CREATE`：创建
- `PROJECT`：项目
- `StudentCoursePJX`：项目名
- 整句意思：创建一个项目

### 7.

```foxpro
MODIFY PROJECT StudentCoursePJX
```

解释：

- `MODIFY`：打开并修改
- `PROJECT`：项目
- `StudentCoursePJX`：项目名
- 整句意思：打开这个项目的项目管理器

---

## 三、数据表操作命令

### 8.

```foxpro
CREATE TABLE student ;
  (student_id C(8), ;
   student_name C(20), ;
   gender C(2), ;
   class_name C(20), ;
   birth_date D, ;
   phone C(11))
```

解释：

- `CREATE TABLE`：创建数据表
- `student`：表名
- `student_id C(8)`：字符型字段，长度 8
- `student_name C(20)`：字符型字段，长度 20
- `gender C(2)`：字符型字段，长度 2
- `class_name C(20)`：字符型字段，长度 20
- `birth_date D`：日期型字段
- `phone C(11)`：字符型字段，长度 11
- 行末的 `;`：表示命令换行继续

### 9.

```foxpro
CREATE TABLE course ;
  (course_id C(6), ;
   course_name C(30), ;
   credit N(3,1), ;
   teacher_name C(20), ;
   term_name C(20))
```

解释：

- `course_id C(6)`：课程编号，字符型
- `course_name C(30)`：课程名称，字符型
- `credit N(3,1)`：数值型，总长度 3，小数 1 位
- `teacher_name C(20)`：教师姓名
- `term_name C(20)`：开课学期

### 10.

```foxpro
CREATE TABLE score ;
  (score_id C(10), ;
   student_id C(8), ;
   course_id C(6), ;
   usual_score N(5,1), ;
   exam_score N(5,1), ;
   total_score N(5,1))
```

解释：

- `score_id`：成绩编号
- `student_id`：学号
- `course_id`：课程号
- `usual_score`：平时成绩
- `exam_score`：考试成绩
- `total_score`：总评成绩

### 11.

```foxpro
USE student
```

解释：

- `USE`：打开表
- `student`：表名
- 整句意思：打开学生表

### 12.

```foxpro
BROWSE
```

解释：

- 以表格方式浏览当前打开的表或视图数据

### 13.

```foxpro
DISPLAY STRUCTURE
```

解释：

- `DISPLAY`：显示
- `STRUCTURE`：结构
- 整句意思：显示当前表结构

### 14.

```foxpro
MODIFY STRUCTURE
```

解释：

- `MODIFY`：修改
- `STRUCTURE`：结构
- 整句意思：打开当前表结构设计器

---

## 四、插入数据命令

### 15.

```foxpro
INSERT INTO student VALUES ('20230001','张明','男','计科2301',{^2005-03-12},'13800000001')
```

解释：

- `INSERT INTO`：向某张表插入记录
- `student`：学生表
- `VALUES`：后面写要插入的值
- `'20230001'`：学号
- `'张明'`：姓名
- `'男'`：性别
- `'计科2301'`：班级
- `{^2005-03-12}`：出生日期
- `'13800000001'`：手机号

### 16.

```foxpro
INSERT INTO course VALUES ('C001','数据库原理',4.0,'王老师','2025-2026-2')
```

解释：

- 向课程表插入一条记录
- `C001`：课程编号
- `数据库原理`：课程名
- `4.0`：学分
- `王老师`：任课教师
- `2025-2026-2`：学期

### 17.

```foxpro
INSERT INTO score VALUES ('S000000001','20230001','C001',85,88,87)
```

解释：

- 向成绩表插入一条记录
- 成绩编号是 `S000000001`
- 学号是 `20230001`
- 课程编号是 `C001`
- 平时成绩 85
- 考试成绩 88
- 总评成绩 87

---

## 五、索引命令

### 18.

```foxpro
USE student EXCLUSIVE
```

解释：

- `USE`：打开表
- `student`：学生表
- `EXCLUSIVE`：独占方式打开
- 整句意思：以独占方式打开学生表

### 19.

```foxpro
INDEX ON student_id TAG sid
```

解释：

- `INDEX ON`：根据某个字段建立索引
- `student_id`：按学号建立索引
- `TAG sid`：索引标签名是 `sid`
- 整句意思：为学号字段建立索引

### 20.

```foxpro
INDEX ON student_name TAG sname
```

解释：

- 为姓名字段建立索引
- 索引标签名为 `sname`

### 21.

```foxpro
INDEX ON student_id + course_id TAG scstu
```

解释：

- `student_id + course_id`：把两个字段拼接后作为索引依据
- `TAG scstu`：索引标签名
- 整句意思：建立复合索引

### 22.

```foxpro
SET ORDER TO sid
```

解释：

- `SET ORDER TO`：设置当前索引顺序
- `sid`：指定使用 `sid` 索引
- 整句意思：让当前表按学号索引顺序排列

### 23.

```foxpro
SEEK '20230001'
```

解释：

- `SEEK`：快速查找
- `'20230001'`：查找的关键值
- 整句意思：在当前索引中查找学号 `20230001`

### 24.

```foxpro
? FOUND()
```

解释：

- `?`：输出结果
- `FOUND()`：判断刚才是否找到记录
- 返回 `.T.` 表示找到
- 返回 `.F.` 表示未找到

### 25.

```foxpro
DELETE TAG sname
```

解释：

- `DELETE TAG`：删除索引标签
- `sname`：要删除的索引名
- 整句意思：删除姓名索引

---

## 六、视图命令

### 26.

```foxpro
CREATE SQL VIEW v_stuscore AS ;
SELECT s.student_id, s.student_name, c.course_name, c.teacher_name, sc.total_score ;
FROM student s, course c, score sc ;
WHERE s.student_id = sc.student_id AND c.course_id = sc.course_id
```

解释：

- `CREATE SQL VIEW`：创建 SQL 视图
- `v_stuscore`：视图名
- `AS`：后面是视图定义
- `SELECT`：选取要显示的字段
- `FROM`：从哪些表中取数据
- `student s`：学生表别名为 `s`
- `course c`：课程表别名为 `c`
- `score sc`：成绩表别名为 `sc`
- `WHERE`：设置连接条件
- `s.student_id = sc.student_id`：学生表和成绩表通过学号关联
- `c.course_id = sc.course_id`：课程表和成绩表通过课程号关联

### 27.

```foxpro
USE v_stuscore
```

解释：

- 打开视图 `v_stuscore`

### 28.

```foxpro
DELETE VIEW v_stuscore
```

解释：

- `DELETE VIEW`：删除视图
- `v_stuscore`：视图名

---

## 七、查询语句逐行解释

### 29. 简单查询

```foxpro
SELECT student_id, student_name, class_name FROM student
```

解释：

- `SELECT`：查询
- `student_id, student_name, class_name`：要显示的字段
- `FROM student`：从学生表中查询

### 30. 条件查询

```foxpro
SELECT * FROM score WHERE total_score >= 90
```

解释：

- `SELECT *`：查询所有字段
- `FROM score`：从成绩表查
- `WHERE total_score >= 90`：条件是总评成绩不低于 90

### 31. 条件查询带姓名

```foxpro
SELECT s.student_name, sc.course_id, sc.total_score ;
FROM student s, score sc ;
WHERE s.student_id = sc.student_id AND sc.total_score >= 90
```

解释：

- 显示学生姓名、课程编号、总成绩
- 从学生表和成绩表联合查询
- 先按学号关联
- 再筛选高分记录

### 32. 聚合查询

```foxpro
SELECT course_id, AVG(total_score) AS avg_score ;
FROM score ;
GROUP BY course_id
```

解释：

- `AVG(total_score)`：求平均分
- `AS avg_score`：把平均分这一列命名为 `avg_score`
- `GROUP BY course_id`：按课程编号分组统计

### 33. 连接查询

```foxpro
SELECT s.student_name, c.course_name, sc.total_score ;
FROM student s, course c, score sc ;
WHERE s.student_id = sc.student_id AND c.course_id = sc.course_id
```

解释：

- 查询学生姓名、课程名称、总评成绩
- 三张表一起查
- 学生表和成绩表通过学号关联
- 课程表和成绩表通过课程号关联

### 34. 嵌套查询

```foxpro
SELECT student_name ;
FROM student ;
WHERE student_id IN ;
  (SELECT student_id FROM score WHERE course_id IN ;
    (SELECT course_id FROM course WHERE course_name = 'Visual FoxPro 程序设计'))
```

解释：

- 最里面一层先找课程编号
- 中间一层再找选了这门课的学生学号
- 最外层再根据学号查学生姓名

### 35. 联合查询

```foxpro
SELECT student_id, student_name, class_name FROM student WHERE class_name = '计科2301' ;
UNION ;
SELECT student_id, student_name, class_name FROM student WHERE class_name = '信管2301'
```

解释：

- 第一条查询计科2301班
- 第二条查询信管2301班
- `UNION`：把两个查询结果合并

### 36. 输出到临时游标

```foxpro
SELECT s.student_name, c.course_name, sc.total_score ;
FROM student s, course c, score sc ;
WHERE s.student_id = sc.student_id AND c.course_id = sc.course_id ;
INTO CURSOR temp_result
```

解释：

- `INTO CURSOR temp_result`：把结果保存到临时游标 `temp_result`
- 之后可以继续 `BROWSE` 查看结果

---

## 八、实验 7 理论 SQL 注释版

### 37.

```sql
CREATE ROLE admin;
```

解释：

- 创建一个角色 `admin`

### 38.

```sql
CREATE ROLE teacher;
```

解释：

- 创建一个角色 `teacher`

### 39.

```sql
CREATE ROLE operator;
```

解释：

- 创建一个角色 `operator`

### 40.

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON student TO admin;
```

解释：

- `GRANT`：授予权限
- `SELECT`：查询权限
- `INSERT`：插入权限
- `UPDATE`：修改权限
- `DELETE`：删除权限
- `ON student`：作用于学生表
- `TO admin`：授予给管理员角色

### 41.

```sql
GRANT SELECT ON student TO teacher;
```

解释：

- 给教师角色授予学生表查询权限

### 42.

```sql
GRANT SELECT, INSERT, UPDATE ON score TO operator;
```

解释：

- 给录入员授予成绩表查询、插入、修改权限

### 43.

```sql
DENY DELETE ON student TO operator;
```

解释：

- 明确禁止录入员删除学生表记录

### 44.

```sql
REVOKE SELECT ON student FROM teacher;
```

解释：

- 撤销教师对学生表的查询权限

---

## 九、最该背下来的 10 条命令

```foxpro
OPEN DATABASE "完整路径"
MODIFY DATABASE
USE student
BROWSE
DISPLAY STRUCTURE
MODIFY STRUCTURE
INDEX ON student_id TAG sid
SET ORDER TO sid
SEEK '20230001'
SELECT * FROM student
```

这些命令是你最常用、最容易考到的。
