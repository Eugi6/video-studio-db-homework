# HW9 — Процедуры и функции

## Процедуры

### 1. Добавление клиента

```sql
CREATE PROCEDURE add_client(p_id integer, p_name varchar)
LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO client (client_id, name) VALUES (p_id, p_name);
END;
$$;

CALL add_client(4, 'Алина');
SELECT client_id, name FROM client WHERE client_id = 4;
```

![Результат](screenshots/01.png)

### 2. Изменение статуса заказа

```sql
CREATE PROCEDURE set_order_status(p_id integer, p_status varchar)
LANGUAGE plpgsql AS $$
BEGIN
    UPDATE studio_order SET status = p_status WHERE order_id = p_id;
END;
$$;

CALL set_order_status(1, 'done');
SELECT order_id, status FROM studio_order WHERE order_id = 1;
```

![Результат](screenshots/02.png)

### 3. Изменение суммы оплаты

```sql
CREATE PROCEDURE increase_payment(p_id integer, p_amount numeric)
LANGUAGE plpgsql AS $$
BEGIN
    UPDATE payment SET amount = amount + p_amount WHERE payment_id = p_id;
END;
$$;

CALL increase_payment(1, 1500);
SELECT payment_id, amount FROM payment WHERE payment_id = 1;
```

![Результат](screenshots/03.png)

### Список процедур

```sql
SELECT routine_name
FROM information_schema.routines
WHERE routine_schema = 'public' AND routine_type = 'PROCEDURE';
```

![Результат](screenshots/04.png)

## Функции

### 1. Стоимость аванса

```sql
CREATE FUNCTION advance(amount numeric)
RETURNS numeric
LANGUAGE plpgsql AS $$
BEGIN
    RETURN amount * 0.3;
END;
$$;

SELECT payment_id, advance(amount) FROM payment;
```

![Результат](screenshots/05.png)

### 2. Длительность в минутах

```sql
CREATE FUNCTION to_minutes(seconds integer)
RETURNS numeric
LANGUAGE plpgsql AS $$
BEGIN
    RETURN seconds / 60.0;
END;
$$;

SELECT to_minutes(150);
```

![Результат](screenshots/06.png)

### 3. Сумма со скидкой

```sql
CREATE FUNCTION with_discount(amount numeric, discount numeric)
RETURNS numeric
LANGUAGE plpgsql AS $$
BEGIN
    RETURN amount * (1 - discount / 100);
END;
$$;

SELECT payment_id, with_discount(amount, 10) FROM payment;
```

![Результат](screenshots/07.png)

## Функции с переменными

### 1. Количество заказов клиента

```sql
CREATE FUNCTION client_order_count(p_id integer)
RETURNS integer
LANGUAGE plpgsql AS $$
DECLARE
    orders_count integer;
BEGIN
    SELECT count(*) INTO orders_count FROM studio_order WHERE client_id = p_id;
    RETURN orders_count;
END;
$$;

SELECT client_order_count(1);
```

![Результат](screenshots/08.png)

### 2. Количество видео по заказу

```sql
CREATE FUNCTION order_video_count(p_id integer)
RETURNS integer
LANGUAGE plpgsql AS $$
DECLARE
    videos_count integer;
BEGIN
    SELECT count(*) INTO videos_count FROM video WHERE order_id = p_id;
    RETURN videos_count;
END;
$$;

SELECT order_video_count(1);
```

![Результат](screenshots/09.png)

### 3. Средняя сумма оплаты

```sql
CREATE FUNCTION average_payment()
RETURNS numeric
LANGUAGE plpgsql AS $$
DECLARE
    avg_amount numeric;
BEGIN
    SELECT avg(amount) INTO avg_amount FROM payment;
    RETURN round(avg_amount, 2);
END;
$$;

SELECT average_payment();
```

![Результат](screenshots/10.png)

### Список функций

```sql
SELECT routine_name
FROM information_schema.routines
WHERE routine_schema = 'public' AND routine_type = 'FUNCTION';
```

![Результат](screenshots/11.png)

## DO

### Заполнение даты создания

```sql
DO $$
BEGIN
    UPDATE studio_order SET created_at = NOW() WHERE created_at IS NULL;
END;
$$;
SELECT order_id, created_at FROM studio_order;
```

![Результат](screenshots/12.png)

## IF

### Категория оплаты

```sql
CREATE FUNCTION payment_category(amount numeric)
RETURNS text
LANGUAGE plpgsql AS $$
BEGIN
    IF amount >= 20000 THEN
        RETURN 'large';
    ELSE
        RETURN 'small';
    END IF;
END;
$$;

SELECT amount, payment_category(amount) FROM payment;
```

![Результат](screenshots/13.png)

## CASE

### Название способа оплаты

```sql
CREATE FUNCTION payment_source(source varchar)
RETURNS text
LANGUAGE plpgsql AS $$
BEGIN
    CASE source
        WHEN 'card' THEN RETURN 'Карта';
        WHEN 'cash' THEN RETURN 'Наличные';
        ELSE RETURN 'Перевод';
    END CASE;
END;
$$;

SELECT source, payment_source(source) FROM payment;
```

![Результат](screenshots/14.png)

## WHILE

### Добавление нескольких видео

```sql
CREATE PROCEDURE add_test_videos()
LANGUAGE plpgsql AS $$
DECLARE
    i integer := 10;
BEGIN
    WHILE i <= 12 LOOP
        INSERT INTO video (video_id, order_id, description)
        VALUES (i, 1, 'Видео ' || i);
        i := i + 1;
    END LOOP;
END;
$$;

CALL add_test_videos();
SELECT video_id, description FROM video WHERE video_id BETWEEN 10 AND 12;
```

![Результат](screenshots/15.png)

## EXCEPTION

### Обработка повторного добавления клиента

```sql
DO $$
BEGIN
    INSERT INTO client (client_id, name) VALUES (1, 'Алина');
EXCEPTION
    WHEN unique_violation THEN
        RAISE NOTICE 'Клиент с таким id уже существует';
END;
$$;
```

![Результат](screenshots/16.png)

Запись не добавилась, ошибка обработана.

## RAISE

### Вывод количества заказов

```sql
DO $$
DECLARE
    orders_count integer;
BEGIN
    SELECT count(*) INTO orders_count FROM studio_order;
    RAISE NOTICE 'Количество заказов: %', orders_count;
END;
$$;
```

![Результат](screenshots/17.png)
