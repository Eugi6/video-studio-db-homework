# HW10 — Триггеры и кроны

На данных после HW9.

## Триггеры

### 1. BEFORE INSERT, NEW, ROW — заполнение даты заказа

```sql
CREATE FUNCTION set_created_at_fn()
RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    IF NEW.created_at IS NULL THEN
        NEW.created_at := NOW();
    END IF;
    RETURN NEW;
END;
$$;

CREATE TRIGGER set_created_at
BEFORE INSERT ON studio_order
FOR EACH ROW
EXECUTE FUNCTION set_created_at_fn();

INSERT INTO studio_order (order_id, client_id, description) VALUES (10, 1, 'Съемка');
SELECT order_id, created_at FROM studio_order WHERE order_id = 10;
```

![Результат](screenshots/01.png)

### 2. BEFORE UPDATE, NEW, ROW — проверка длительности

```sql
CREATE FUNCTION check_duration_fn()
RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    IF NEW.duration_seconds < 0 THEN
        NEW.duration_seconds := 0;
    END IF;
    RETURN NEW;
END;
$$;

CREATE TRIGGER check_duration
BEFORE UPDATE ON video
FOR EACH ROW
EXECUTE FUNCTION check_duration_fn();

UPDATE video SET duration_seconds = -10 WHERE video_id = 1;
SELECT video_id, duration_seconds FROM video WHERE video_id = 1;
```

![Результат](screenshots/02.png)

### 3. AFTER UPDATE, OLD, ROW — изменение статуса заказа

```sql
CREATE FUNCTION order_status_changed_fn()
RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    RAISE NOTICE 'Старый статус: %, новый: %', OLD.status, NEW.status;
    RETURN NEW;
END;
$$;

CREATE TRIGGER order_status_changed
AFTER UPDATE ON studio_order
FOR EACH ROW
EXECUTE FUNCTION order_status_changed_fn();

UPDATE studio_order SET status = 'editing' WHERE order_id = 10;
```

![Результат](screenshots/03.png)

### 4. AFTER DELETE, OLD, ROW — удаление видео

```sql
CREATE FUNCTION video_deleted_fn()
RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    RAISE NOTICE 'Удалено видео: %', OLD.description;
    RETURN OLD;
END;
$$;

CREATE TRIGGER video_deleted
AFTER DELETE ON video
FOR EACH ROW
EXECUTE FUNCTION video_deleted_fn();

DELETE FROM video WHERE video_id = 12;
```

![Результат](screenshots/04.png)

### 5. BEFORE UPDATE, STATEMENT — изменение оплат

```sql
CREATE FUNCTION before_payment_update_fn()
RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    RAISE NOTICE 'Началось обновление оплат';
    RETURN NULL;
END;
$$;

CREATE TRIGGER before_payment_update
BEFORE UPDATE ON payment
FOR EACH STATEMENT
EXECUTE FUNCTION before_payment_update_fn();

UPDATE payment SET amount = amount + 100 WHERE amount > 10000;
```

![Результат](screenshots/05.png)

Обновились три записи, сообщение вывелось один раз.

### 6. AFTER INSERT, STATEMENT — добавление видео

```sql
CREATE FUNCTION after_video_insert_fn()
RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    RAISE NOTICE 'Добавление видео завершено';
    RETURN NULL;
END;
$$;

CREATE TRIGGER after_video_insert
AFTER INSERT ON video
FOR EACH STATEMENT
EXECUTE FUNCTION after_video_insert_fn();

INSERT INTO video (video_id, order_id, description)
VALUES (20, 1, 'Видео 20'), (21, 1, 'Видео 21');
```

![Результат](screenshots/06.png)

Добавились две записи, триггер сработал один раз.

### Список триггеров

```sql
SELECT trigger_name, event_object_table, event_manipulation,
       action_timing, action_orientation
FROM information_schema.triggers
WHERE trigger_schema = 'public'
ORDER BY trigger_name;
```

![Результат](screenshots/07.png)

## Кроны

Для проверки все три задания запускаются раз в минуту. Расширение pg_cron подключено в shared_preload_libraries.

### Подключение расширения

```sql
CREATE EXTENSION pg_cron;
```

![Результат](screenshots/08.png)

### 1. Обновление просроченных заказов

```sql
SELECT cron.schedule('overdue_orders', '* * * * *',
    $$UPDATE studio_order SET status = 'overdue'
      WHERE deadline < CURRENT_DATE AND status = 'new'$$);
```

![Результат](screenshots/09.png)

### 2. Обновление статистики видео

```sql
SELECT cron.schedule('analyze_video', '* * * * *',
    $$ANALYZE video$$);
```

![Результат](screenshots/10.png)

### 3. Удаление тестовых видео

```sql
SELECT cron.schedule('cleanup_test_videos', '* * * * *',
    $$DELETE FROM video WHERE description LIKE 'Тест %'$$);
```

![Результат](screenshots/11.png)

### Список кронов

```sql
SELECT jobid, jobname, schedule, active FROM cron.job;
```

![Результат](screenshots/12.png)

Перед выполнением кронов добавил просроченный заказ и тестовое видео:

```sql
UPDATE studio_order SET deadline = CURRENT_DATE - 1, status = 'new' WHERE order_id = 10;
INSERT INTO video (video_id, order_id, description) VALUES (30, 1, 'Тест 30');
```

### История выполнения

```sql
SELECT jobid, status, return_message, start_time
FROM cron.job_run_details ORDER BY runid;
```

![Результат](screenshots/13.png)

### Проверка результата

```sql
SELECT order_id, status FROM studio_order WHERE order_id = 10;
SELECT count(*) FROM video WHERE description LIKE 'Тест %';
```

![Результат](screenshots/14.png)

Просроченный заказ изменил статус, тестовые видео удалились.
