1. Процедуры

1.1. Добавление нового студента
```sql
CREATE OR REPLACE PROCEDURE insert_student(new_studentID INT, new_FCs VARCHAR(50), new_academicGroup VARCHAR(20))
LANGUAGE plpgSQL
AS $$
BEGIN
INSERT INTO student (studentId, FCs, academicGroup) VALUES(new_studentID, new_FCs, new_academicGroup);
END;
$$;

CALL insert_student(987654, 'Егор Петров', '10-602');
SELECT * FROM student WHERE studentID = 987654;
```
![Результат выполнения запроса](images/screen1.jpg)

1.2. Перевод студента в другую группу
```sql
CREATE OR REPLACE PROCEDURE update_student_group(student_ID INT, numberOfGroup VARCHAR(20))
LANGUAGE plpgSQL
AS $$
BEGIN
UPDATE student SET academicGroup = numberOfGroup WHERE studentID = student_ID;
END;
$$;

CALL update_student_group(987654,'11-502');
SELECT * FROM student WHERE studentID = 987654;
```
![Результат выполнения запроса](images/screen2.jpg)

1.3. Увеличение трудоёмкости дисциплины
```sql
CREATE OR REPLACE PROCEDURE increase_intensity(discipline_name VARCHAR(30), increase_hours INT)
LANGUAGE plpgSQL
AS $$
BEGIN
UPDATE discipline SET intensity = intensity + increase_hours WHERE disciplineName = discipline_name;
END;
$$;

CALL increase_intensity('Экономика', 3);
SELECT * FROM discipline WHERE disciplineName = 'Экономика';
```
![Результат выполнения запроса](images/screen3.jpg)

1.4. Просмотр всех процедур
```sql
SELECT routine_name, routine_type FROM information_schema.routines
WHERE routine_type = 'PROCEDURE' AND routine_schema = 'public';
```
![Результат выполнения запроса](images/screen4.jpg)

2. Функции

2.1. Подсчёт студентов группы
```sql
CREATE OR REPLACE FUNCTION students_count(numberOfGroup VARCHAR(30))
RETURNS INT
LANGUAGE plpgSQL
AS $$
BEGIN
RETURN COUNT(studentId) FROM student WHERE academicGroup = numberOfGroup;
END;
$$;

SELECT students_count('11-502');
```
![Результат выполнения запроса](images/screen5.jpg)
![Данные из таблицы](images/screen6.jpg)

2.2. Поиск всех преподавателей дисциплины
```sql
CREATE OR REPLACE FUNCTION get_teacher_disciplines(nameOfDiscipline VARCHAR(30))
RETURNS TEXT
LANGUAGE plpgSQL
AS $$
BEGIN
RETURN STRING_AGG(teacher.FCs, ', ') FROM teacher INNER JOIN teacher_discipline
ON teacher.passport = teacher_discipline.teacherPassport WHERE teacher_discipline.disciplineName = nameOfDiscipline;
END;
$$;

SELECT get_teacher_disciplines('Алгебра');
```
![Результат выполнения запроса](images/screen7.jpg)
![Данные из таблицы](images/screen8.jpg)

2.3. Расчёт общей трудоёмкости дисциплин студента
```sql
CREATE OR REPLACE FUNCTION get_student_intensity(student_ID INT)
RETURNS INT
LANGUAGE plpgSQL
AS $$
BEGIN
RETURN SUM(discipline.intensity) FROM discipline INNER JOIN student_discipline
ON discipline.disciplineName = student_discipline.disciplineName WHERE student_discipline.studentID = student_ID;
END;
$$;

SELECT get_student_intensity(123);
```
![Результат выполнения запроса](images/screen9.jpg)
![Данные из таблицы](images/screen10.jpg)

2.4. Подсчёт разности между трудоёмкостью дисциплины и средней трудоёмкостью
```sql
CREATE OR REPLACE FUNCTION get_intensity_difference(discipline_name VARCHAR(30))
RETURNS NUMERIC
LANGUAGE plpgSQL
AS $$
DECLARE
disciplineIntensity INT;
averageIntensity NUMERIC;
BEGIN
SELECT intensity INTO disciplineIntensity FROM discipline WHERE disciplineName = discipline_name;
SELECT AVG(intensity) INTO averageIntensity FROM discipline;
RETURN disciplineIntensity - averageIntensity;
END;
$$;

SELECT get_intensity_difference('Алгебра');
```
![Результат выполнения запроса](images/screen11.jpg)
![Данные из таблицы](images/screen12.jpg)

2.5. Подсчёт студентов конкретной специальности
```sql
CREATE OR REPLACE FUNCTION get_specialty_students(speciality_name VARCHAR)
RETURNS NUMERIC
LANGUAGE plpgSQL
AS $$
DECLARE
studentCount BIGINT;
BEGIN
SELECT COUNT(*) INTO studentCount FROM student INNER JOIN academic_group
ON student.academicGroup = academic_group.numberOfGroup WHERE academic_group.specialityName = speciality_name;
RETURN studentCount;
END;
$$;

SELECT get_specialty_students('Программная инженерия');
```
![Результат выполнения запроса](images/screen13.jpg)
![Данные](images/screen14.jpg)

2.6. Количество дисциплин студента, по которым предусмотрен экзамен
```sql
CREATE OR REPLACE FUNCTION get_exam_count(student_ID INT)
RETURNS BIGINT
LANGUAGE plpgSQL
AS $$
DECLARE
totalCount BIGINT;
nonExamCount BIGINT;
BEGIN
SELECT COUNT(*) INTO totalCount FROM student_discipline WHERE student_discipline.studentId = student_ID;
SELECT COUNT(*) INTO nonExamCount FROM student_discipline INNER JOIN discipline
ON student_discipline.disciplineName = discipline.disciplineName WHERE student_discipline.studentId = student_ID
AND discipline.certificationForm != 'Экзамен';
RETURN totalCount - nonExamCount;
END;
$$;
```
![Результат](images/screen15.jpg)
![Данные](images/screen16.jpg)

2.7. Просмотр всех функций
```sql
SELECT routine_name, routine_type FROM information_schema.routines
WHERE routine_type = 'FUNCTION' AND routine_schema = 'public';
```
![Результат выполнения запроса](images/screen17.jpg)

3. DO

3.1. Добавление студента
```sql
DO $$
BEGIN
IF NOT EXISTS (SELECT 1 FROM student WHERE studentId = 150) THEN
INSERT INTO student (studentID, FCs, academicGroup) VALUES (150, 'Алексей Алексеев', '11-502');
END IF;
END $$ LANGUAGE plpgSQL;

SELECT * FROM student WHERE studentID = 150;
```
![Результат выполнения запроса](images/screen18.jpg)



4. IF

4.1. Определение нагрузки преподавателя
```sql
CREATE OR REPLACE FUNCTION categorize_teacher(teacher_passport INT)
RETURNS VARCHAR(30)
LANGUAGE plpgSQL
AS $$
DECLARE
disciplineCount BIGINT;
category VARCHAR(30);
BEGIN
SELECT COUNT(*) INTO disciplineCount FROM teacher_discipline WHERE teacherPassport = teacher_passport;

IF disciplineCount = 0 THEN
	category := 'Без нагрузки';
ELSIF disciplineCount BETWEEN 1 AND 2 THEN
	category := 'Средняя нагрузка';
ELSE
	category := 'Высокая нагрузка';
END IF;
RETURN category;
END;
$$;

SELECT categorize_teacher(123456) AS teacherCategory;
```
![Результат](images/screen19.jpg)


5. CASE

5.1. То же самое
```sql
CREATE OR REPLACE FUNCTION categorize_teacher_with_case(teacher_passport INT)
RETURNS VARCHAR(30)
LANGUAGE plpgSQL
AS $$
DECLARE
disciplineCount BIGINT;
category VARCHAR(30);
BEGIN
SELECT COUNT(*) INTO disciplineCount FROM teacher_discipline WHERE teacherPassport = teacher_passport;
category := CASE
	WHEN disciplineCount = 0 THEN 'Без нагрузки'
	WHEN disciplineCount BETWEEN 1 AND 2 THEN 'Средняя нагрузка'
	ELSE 'Высокая нагрузка'
END;

RETURN category;
END;
$$;

SELECT categorize_teacher_with_case(123456) AS teacherCategory;
```
![Результат](images/screen19.jpg)


6. WHILE

6.1. Перевод групп на следующий курс
![До запроса](images/screen20.jpg)

```sql
CREATE OR REPLACE PROCEDURE promote_groups()
LANGUAGE plpgSQL
AS $$
DECLARE
currentCourse INT := 3;
BEGIN
WHILE currentCourse >= 1 LOOP
	UPDATE academic_group
	SET course = course + 1
	WHERE course = currentCourse;
	currentCourse := currentCourse - 1;
END LOOP;
END;
$$;

CALL promote_groups();
SELECT * FROM academic_group;
```
![После запроса](images/screen21.jpg)


7. EXCEPTION

7.1. Добавление преподавателя с нарушением первичного ключа
```sql
DO $$
BEGIN
INSERT INTO teacher (passport, FCs, departmentName, post) VALUES (123456, 'Иванов Иван Иванович', 'Кафедра алгебры', 'Доцент');
EXCEPTION
WHEN unique_violation THEN RAISE NOTICE 'Преподаватель с таким номером паспорта уже существует';
END $$;
```
![Результат](images/screen22.jpg)


8. RAISE

8.1. Проверка наличия студентов в группе
```sql
DO $$
BEGIN
IF EXISTS (SELECT 1 FROM student WHERE academicGroup = '11-502') THEN RAISE NOTICE 'В группе есть студенты';
ELSE RAISE NOTICE 'В группе нет студентов';
END IF;
END $$;
```
![Результат](images/screen23.jpg)