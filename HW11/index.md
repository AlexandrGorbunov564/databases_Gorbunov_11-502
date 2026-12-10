1. 1 запрос

1.1. Получить дисциплины трудоёмкостью больше 990
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM discipline WHERE intensity > 990;
```
![Результат выполнения запроса](images/screen1.jpg)

1.2. B-tree индекс
```sql
CREATE INDEX idx_discipline_intensity_btree
ON discipline USING btree (intensity);
```
![Результат выполнения запроса с индексом](images/screen5.jpg)

1.3. Hash-индекс
```sql
CREATE INDEX idx_discipline_intensity_hash
ON discipline USING hash (intensity);
```

Hash-индекс поддерживает только полное равенство, поэтому здесь он не используется
![Результат выполнения запроса с индексом](images/screen9.jpg)

2. 2 запрос

2.1. Получить преподавателей с ФИО, оканчивающемся на 12345
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM teacher WHERE FCs LIKE '%12345';
```
![Результат выполнения запроса](images/screen2.jpg)

2.2. B-tree индекс
```sql
CREATE INDEX idx_teacher_fcs_btree
ON teacher USING btree (FCs varchar_pattern_ops);
```

B-tree индекс хранит значения в отсортированном порядке. Когда известен только конец строки, начало диапазона поиска найти нельзя,
поэтому индекс не используется
![Результат выполнения запроса с индексом](images/screen6.jpg)

2.3. Hash-индекс
```sql
CREATE INDEX idx_teacher_fcs_hash
ON teacher USING hash (FCs);
```

Hash-индекс поддерживает только полное равенство, поэтому здесь он не используется
![Результат выполнения запроса с индексом](images/screen10.jpg)

3. 3 запрос

3.1. Получить преподавателей, у которых ФИО начинается с Преподаватель 12345
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM teacher
WHERE FCs LIKE 'Преподаватель 12345%';
```
![Результат выполнения запроса](images/screen3.jpg)

3.2. B-tree индекс
```sql
CREATE INDEX idx_teacher_fcs_btree
ON teacher USING btree (FCs varchar_pattern_ops);
```
![Результат выполнения запроса с индексом](images/screen7.jpg)

3.3. Hash-индекс
```sql
CREATE INDEX idx_teacher_fcs_hash
ON teacher USING hash (FCs);
```

Hash-индекс поддерживает только полное равенство, поэтому здесь он не используется
![Результат выполнения запроса с индексом](images/screen11.jpg)

4. 4 запрос

4.1. Получить студента с ФИО Студент 150000
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM student WHERE FCs = 'Студент 150000';
```
![Результат выполнения запроса](images/screen4.jpg)

4.2. B-tree индекс
```sql
CREATE INDEX idx_student_fcs_btree
ON student USING btree (FCs);
```
![Результат выполнения запроса с индексом](images/screen8.jpg)

4.3. Hash-индекс
```sql
CREATE INDEX idx_student_fcs_hash
ON student USING hash (FCs);
```
![Результат выполнения запроса с индексом](images/screen12.jpg)