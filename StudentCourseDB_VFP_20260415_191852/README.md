# StudentCourseDB for Visual FoxPro

## Files

- `StudentCourseDB.DBC`: database container
- `student.dbf`: student table
- `course.dbf`: course table
- `score.dbf`: score table

## Open In Visual FoxPro

1. Start Visual FoxPro 9.
2. Open the folder containing this database.
3. In the command window, run:

```foxpro
OPEN DATABASE "D:\SynologyDrive\SynologyDrive\Obsidian\Obsidian_青山\管理系统中计算机应用\StudentCourseDB_VFP_20260415_191852\StudentCourseDB.DBC"
MODIFY DATABASE
```

## Data Summary

- `student`: 6 records
- `course`: 4 records
- `score`: 10 records

## Indexed Fields

- `student.student_id`
- `student.student_name`
- `course.course_id`
- `course.course_name`
- `score.score_id`
- `score.student_id + course_id`
