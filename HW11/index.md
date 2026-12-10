# HW11 — Индексы

В таблице video 400 004 записи. Всего в базе 1 610 121.

## Без индексов

### 1. >

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM video WHERE duration_seconds > 3990;
```

![Результат](screenshots/01_no_1.png)

### 2. =

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM video WHERE duration_seconds = 1733;
```

![Результат](screenshots/01_no_2.png)

### 3. LIKE '%final'

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM video WHERE description LIKE '%final';
```

![Результат](screenshots/01_no_3.png)

### 4. LIKE 'Wedding-%'

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM video WHERE description LIKE 'Wedding-%';
```

![Результат](screenshots/01_no_4.png)

Во всех четырех запросах Parallel Seq Scan. Получается, что читается вся таблица, 2942 буфера на запрос.

## B-tree

```sql
CREATE INDEX video_duration_btree ON video USING btree (duration_seconds);
CREATE INDEX video_description_btree ON video USING btree (description);
```

### 1. >

![Результат](screenshots/03_1.png)

### 2. =

![Результат](screenshots/03_2.png)

### 3. LIKE '%final'

![Результат](screenshots/03_3.png)

### 4. LIKE 'Wedding-%'

![Результат](screenshots/03_4.png)

Для > и = используется Bitmap Index Scan и Bitmap Heap Scan. Для LIKE с известным началом используется Index Scan (локаль C). Если % стоит в начале, то снова читается вся таблица.

## Hash

```sql
DROP INDEX video_duration_btree;
DROP INDEX video_description_btree;
CREATE INDEX video_duration_hash ON video USING hash (duration_seconds);
CREATE INDEX video_description_hash ON video USING hash (description);
```

### 1. >

![Результат](screenshots/04_1.png)

### 2. =

![Результат](screenshots/04_2.png)

### 3. LIKE '%final'

![Результат](screenshots/04_3.png)

### 4. LIKE 'Wedding-%'

![Результат](screenshots/04_4.png)

Hash используется только для =, в остальных трех запросах остался Parallel Seq Scan.

## Сравнение

Время в мс / shared hit (медиана трех запусков по времени).

| Условие | Без индекса | B-tree | Hash |
| --- | --- | --- | --- |
| > | 8.782 / 2942 | 0.222 / 110 | 9.009 / 2942 |
| = | 9.745 / 2942 | 0.146 / 103 | 0.187 / 102 |
| LIKE '%final' | 13.329 / 2942 | 12.530 / 2942 | 13.274 / 2942 |
| LIKE 'Wedding-%' | 17.658 / 2942 | 0.509 / 406 | 11.071 / 2942 |

Получается, что B-tree сильно ускоряет три запроса из четырех, а Hash только один. Если план и количество буферов не меняются, разница во времени может быть просто из-за разброса.

## Составной индекс

```sql
DROP INDEX video_duration_hash;
DROP INDEX video_description_hash;
CREATE INDEX video_duration_btree ON video USING btree (duration_seconds);

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM video WHERE duration_seconds = 1995 AND description LIKE 'Wedding-%';
```

![Обычный индекс](screenshots/06_single.png)

```sql
DROP INDEX video_duration_btree;
CREATE INDEX video_duration_description_btree ON video USING btree (duration_seconds, description);

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM video WHERE duration_seconds = 1995 AND description LIKE 'Wedding-%';
```

![Составной индекс](screenshots/06_composite.png)

С обычным индексом нашли 100 строк, из них 99 не подошли по LIKE. С составным индексом сразу нашли нужную строку. Время уменьшилось с 0.173 до 0.021 мс, количество буферов со 103 до 4.
