1. NEW

1.1. Проверка трудоёмкости дисциплины перед добавлением
```sql
CREATE FUNCTION trigger_insert_discipline() RETURNS TRIGGER AS $$
BEGIN
IF NEW.intensity > 1000 THEN RAISE WARNING 'Высокая нагрузка';
END IF;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_discipline
BEFORE INSERT ON discipline
FOR EACH ROW
EXECUTE FUNCTION trigger_insert_discipline();

INSERT INTO discipline(disciplineName, intensity, certificationForm) VALUES ('Дискретная математика', 1001, 'Экзамен');
```
![Результат выполнения запроса](images/screen1.jpg)

1.2. Автоматическая установка должности нового преподавателяЮ, если её нет
```sql
CREATE FUNCTION trigger_insert_teacher() RETURNS TRIGGER AS $$
BEGIN
IF NEW.post IS NULL THEN NEW.post := 'Ассистент';
END IF;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_teacher
BEFORE INSERT ON teacher
FOR EACH ROW
EXECUTE FUNCTION trigger_insert_teacher();

INSERT INTO teacher(passport, FCs, departmentName, post) VALUES (888888,'Васильев Василий Васильевич','Кафедра баз данных', NULL);
SELECT * FROM teacher WHERE passport = 888888;
```
![Результат выполнения запроса](images/screen2.jpg)

2. OLD

2.1. Запрет на удаление заведующих кафедрами
```sql
CREATE FUNCTION trigger_delete_teacher() RETURNS TRIGGER AS $$
BEGIN
IF OLD.post = 'Заведующий кафедрой' THEN RAISE EXCEPTION 'Нельзя удалять заведующего кафедрой';
END IF;
RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_delete_teacher
BEFORE DELETE ON teacher
FOR EACH ROW
EXECUTE FUNCTION trigger_delete_teacher();

DELETE FROM teacher WHERE post = 'Заведующий кафедрой';
```
![Результат выполнения запроса](images/screen3.jpg)

2.2. Проверка снижения трудоёмкости при обновлении дисциплины
```sql
CREATE FUNCTION trigger_update_discipline() RETURNS TRIGGER AS $$
BEGIN
IF OLD.intensity > NEW.intensity THEN RAISE WARNING 'Трудоёмкость снизилась с % до %', OLD.intensity, NEW.intensity;
END IF;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_update_discipline
BEFORE UPDATE ON discipline
FOR EACH ROW
EXECUTE FUNCTION trigger_update_discipline();

UPDATE discipline SET intensity = 999 WHERE disciplineName = 'Дискретная математика';
```
![Результат выполнения запроса](images/screen4.jpg)

3. BEFORE

3.1. Запрет уменьшения курса группы
```sql
CREATE FUNCTION trigger_update_group() RETURNS TRIGGER AS $$
BEGIN
IF OLD.course > NEW.course THEN RAISE EXCEPTION 'Нельзя уменьшать курс группы с % до %', OLD.course, NEW.course;
END IF;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_update_group
BEFORE UPDATE ON academic_group
FOR EACH ROW
EXECUTE FUNCTION trigger_update_group();

UPDATE academic_group SET course = 1 WHERE numberOfGroup = '11-502';
```
![Результат выполнения запроса](images/screen5.jpg)

3.2. Запрет добавления студента с некорректным ID
```sql
CREATE FUNCTION trigger_insert_student() RETURNS TRIGGER AS $$
BEGIN
IF NEW.studentID < 10 THEN RAISE EXCEPTION 'Недопустимый ID';
END IF;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_student
BEFORE INSERT ON student
FOR EACH ROW
EXECUTE FUNCTION trigger_insert_student();

INSERT INTO student(studentID, FCs, academicGroup) VALUES (9, 'Антон Привалов', '10-602');
```
![Результат выполнения запроса](images/screen6.jpg)

4. AFTER

4.1. Подсчёт студентов в группе после добавления нового
```sql
CREATE FUNCTION trigger_insert_to_student() RETURNS TRIGGER AS $$
DECLARE
studentCount BIGINT;
BEGIN
SELECT COUNT(*) INTO studentCount FROM student WHERE academicGroup = NEW.academicGroup;
RAISE NOTICE 'В группе % теперь % студентов', NEW.academicGroup, studentCount;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_insert_to_student
AFTER INSERT ON student
FOR EACH ROW
EXECUTE FUNCTION trigger_insert_to_student();

INSERT INTO student (studentId, fCs, academicGroup) VALUES (111, 'Антон Привалов', '10-602');
```
![Результат](images/screen7.jpg)

4.2. Информация о переводе преподавателя на другую кафедру
```sql
CREATE FUNCTION trigger_update_teacher() RETURNS TRIGGER AS $$
BEGIN
IF OLD.departmentName <> NEW.departmentName THEN
RAISE NOTICE 'Преподаватель % переведён с кафедры % на кафедру %', NEW.FCs, OLD.departmentName, NEW.departmentName;
END IF;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_update_teacher
AFTER UPDATE ON teacher
FOR EACH ROW
EXECUTE FUNCTION trigger_update_teacher();

UPDATE teacher SET departmentName = 'Кафедра баз данных' WHERE passport = 123456;
```
![Результат](images/screen8.jpg)

5. Row level

5.1. Вывод информации о группе при изменении курса
```sql
CREATE FUNCTION trigger_update_academic_group() RETURNS TRIGGER AS $$
BEGIN
IF OLD.course <> NEW.course THEN RAISE NOTICE 'Группа % переведена с курса % на курс %', NEW.numberOfGroup, OLD.course, NEW.course;
END IF;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_update_academic_group
AFTER UPDATE ON academic_group
FOR EACH ROW
EXECUTE FUNCTION trigger_update_academic_group();

UPDATE academic_group SET course = course + 1 WHERE course < 4;
```
![Результат](images/screen9.jpg)

5.2. Вывод информации о новой кафедре
```sql
CREATE FUNCTION trigger_insert_department() RETURNS TRIGGER AS $$
BEGIN
RAISE NOTICE 'Добавлена кафедра % на факультет %', NEW.nameOfDepartment, NEW.facultyName;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_insert_department
AFTER INSERT ON department
FOR EACH ROW
EXECUTE FUNCTION trigger_insert_department();

INSERT INTO department (nameOfDepartment, facultyName) VALUES ('Кафедра компьютерных сетей', 'ИТИС');
```
![Результат](images/screen10.jpg)

6. Statement level

6.1. Подсчёт всех преподавателей после добавления нового
```sql
CREATE FUNCTION trigger_insert_teacher_statement() RETURNS TRIGGER AS $$
DECLARE
teacherCount BIGINT;
BEGIN
SELECT COUNT(*) INTO teacherCount FROM teacher;
RAISE NOTICE 'Общее количество преподавателей: %', teacherCount;
RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_insert_teacher_statement
AFTER INSERT ON teacher
FOR EACH STATEMENT
EXECUTE FUNCTION trigger_insert_teacher_statement();

INSERT INTO teacher (passport, FCs, departmentName, post) VALUES (888881, 'Петров Алексей Иванович', 'Кафедра компьютерных сетей', 'Доцент');
```
![После запроса](images/screen11.jpg)

6.2. Вычисление средней трудоёмкости дисциплин после изменений трудоёмкости
```sql
CREATE FUNCTION trigger_update_discipline_statement() RETURNS TRIGGER AS $$
DECLARE
averageIntensity NUMERIC;
BEGIN
SELECT AVG(intensity) INTO averageIntensity FROM discipline;
RAISE NOTICE 'Средняя трудоёмкость дисциплин: %', ROUND(averageIntensity, 2);
RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER after_update_discipline_statement
AFTER UPDATE OF intensity ON discipline
FOR EACH STATEMENT
EXECUTE FUNCTION trigger_update_discipline_statement();

UPDATE discipline SET intensity = intensity + 10 WHERE intensity <= 2000;
```
![После запроса](images/screen12.jpg)

7. Отображение списка триггеров

7.1. Просмотр триггеров
```sql
SELECT * FROM information_schema.triggers WHERE TRIGGER_SCHEMA = 'public';
```
![Результат](images/screen13.jpg)


8. Кроны

8.1. Увеличение трудоёмкости дисциплины раз в минуту
```sql
SELECT cron.schedule(
    'increase_intensity',
    '* * * * *',
    $$
    UPDATE discipline SET intensity = intensity + 1 WHERE disciplineName = 'Экономика' AND intensity < 3000
    $$
);
```
![Результат](images/screen14.jpg)

8.2. Заполнение пустых должностей преподавателей каждый час
```sql
SELECT cron.schedule(
    'update_teacher_post',
    '0 * * * *',
    $$
    UPDATE teacher SET post = 'Ассистент' WHERE post IS NULL
    $$
);
```
![Результат](images/screen15.jpg)

8.3. Заполнение пустой формы обучения у групп каждую полночь
```sql
SELECT cron.schedule(
    'update_group_form',
    '0 0 * * *',
    $$
    UPDATE academic_group SET formOfStudy = 'Очная'
    WHERE formOfStudy IS NULL
    $$
);
```
![Результат](images/screen16.jpg)

9. Запросы на просмотр кронов и их выполнения

9.1. Просмотр истории выполнения 20 кронов
```sql
SELECT * FROM cron.job_run_details ORDER BY start_time DESC;
LIMIT 20;
```
![Результат](images/screen17.jpg)

9.2. Просмотр всех кронов
```sql
SELECT * FROM cron.job;
```
![Результат](images/screen18.jpg)