# Лабораторна робота №5. Керування БД, оптимізація продуктивності та автоматизація

## Загальна інформація

* **Здобувач освіти:** Гринишин Микола Сергійович
* **Група:** ІПЗ-32 (ВОФК НУХТ)
* **Обраний рівень складності:** Рівень 3 (75–100 балів — «Відмінно»)
* **СУБД:** PostgreSQL 17, pgAdmin 4, утиліти CLI (`pg_dump`, `pg_restore`, `psql`)
* **База даних:** `cinema_db` (система управління кінотеатром)

---

## 1. Рівень 1. Аналіз продуктивності, індексація, представлення та базове адміністрування

### 1.1. Підготовка великого обсягу даних та аналіз до оптимізації (`EXPLAIN ANALYZE`)

Для об'єктивної оцінки ефективності індексів таблиці бази даних `cinema_db` було наповнено великим обсягом тестових даних за допомогою функції `generate_series`: додано 50 000 глядачів, 5 000 сеансів та близько 200 000 квитків, після чого оновлено статистику оптимізатора командою `ANALYZE`.

~~~sql
INSERT INTO customers (full_name, email, phone, bonus_points, registered_at)
SELECT 
    'Глядач №' || g,
    'viewer_' || g || '@cinema.ua',
    '+38099' || LPAD(g::text, 7, '0'),
    (random() * 500)::int,
    NOW() - (random() * INTERVAL '700 days')
FROM generate_series(1, 50000) AS g
ON CONFLICT DO NOTHING;

-- Аналіз продуктивності запиту до створення індексів
EXPLAIN (ANALYZE, BUFFERS)
SELECT ticket_id, screening_id, customer_id, final_price, purchase_time
FROM tickets
WHERE status = 'Paid' AND purchase_time > NOW() - INTERVAL '30 days'
ORDER BY final_price DESC
LIMIT 100;
~~~

* **Результат до оптимізації:** планувальник виконав послідовне сканування всієї таблиці (`Seq Scan`) та зовнішнє сортування в пам'яті; загальний час виконання склав **143.496 мс** (`Planning Time: 1.910 ms`).
* **Скріншот:**

![План виконання запиту до створення індексів](screenshots/image1.png)

### 1.2. Створення індексів та перевірка прискорення

Для оптимізації фільтрації за статусом і датою покупки, сортування за вартістю квитка та вибірки VIP-клієнтів створено 3 B-tree індекси:

~~~sql
CREATE INDEX idx_tickets_status_purchase ON tickets(status, purchase_time DESC);
CREATE INDEX idx_tickets_final_price ON tickets(final_price DESC);
CREATE INDEX idx_customers_bonus_points ON customers(bonus_points DESC);

ANALYZE;

EXPLAIN (ANALYZE, BUFFERS)
SELECT ticket_id, screening_id, customer_id, final_price, purchase_time
FROM tickets
WHERE status = 'Paid' AND purchase_time > NOW() - INTERVAL '30 days'
ORDER BY final_price DESC
LIMIT 100;
~~~

* **Результат після оптимізації:** оптимізатор застосував `Index Scan using idx_tickets_final_price on tickets`, завдяки чому час виконання скоротився зі **143.496 мс** до **1.150 мс** (прискорення більш ніж у **124 рази**).
* **Скріншот:**

![План виконання запиту після створення індексів](screenshots/image2.png)

### 1.3. Створення представлень (`VIEW`)

Створено два представлення для спрощення доступу до вибірки клієнтів із високим бонусним балансом та агрегованої статистики витрат глядачів:

~~~sql
CREATE OR REPLACE VIEW v_vip_customers AS
SELECT customer_id, full_name, email, phone, bonus_points
FROM customers
WHERE bonus_points >= 300
ORDER BY bonus_points DESC;

CREATE OR REPLACE VIEW v_customer_spending_stats AS
SELECT 
    c.customer_id,
    c.full_name,
    COUNT(t.ticket_id) AS total_tickets,
    COALESCE(SUM(t.final_price), 0) AS total_spent,
    MAX(t.purchase_time) AS last_purchase
FROM customers c
LEFT JOIN tickets t ON c.customer_id = t.customer_id AND t.status = 'Paid'
GROUP BY c.customer_id, c.full_name;

SELECT * FROM v_vip_customers LIMIT 10;
~~~

* **Результат:** представлення `v_vip_customers` коректно відфільтрувало та відсортувало клієнтів за зменшенням бонусних балів.
* **Скріншот:**

![Вибірка з представлення v_vip_customers](screenshots/image3.png)

### 1.4. Тригер логування та обмеження прав користувача

Створено тригер `trg_log_customer_bonus` для автоматичної фіксації змін бонусних балів у таблиці `activity_log`, а також обліковий запис аналітика `cinema_analyst` із правами виключно на читання (`SELECT`) визначених таблиць і представлень:

~~~sql
CREATE OR REPLACE FUNCTION log_customer_update() RETURNS TRIGGER AS $$
BEGIN
    IF NEW.bonus_points <> OLD.bonus_points THEN
        INSERT INTO activity_log (action, table_name, record_id, details)
        VALUES ('UPDATE', 'customers', NEW.customer_id,
                'Зміна бонусів: ' || OLD.bonus_points || ' -> ' || NEW.bonus_points);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_log_customer_bonus
AFTER UPDATE ON customers
FOR EACH ROW EXECUTE FUNCTION log_customer_update();

CREATE USER cinema_analyst WITH PASSWORD 'analyst_pass';
GRANT CONNECT ON DATABASE cinema_db TO cinema_analyst;
GRANT USAGE ON SCHEMA public TO cinema_analyst;
GRANT SELECT ON movies, halls, screenings, v_vip_customers, v_customer_spending_stats TO cinema_analyst;
~~~

* **Результат:** права доступу успішно застосовано (`GRANT`), а тригер автоматично логує оновлення бонусного балансу.
* **Скріншот:**

![Надання обмежених прав доступу користувачу](screenshots/image4.png)

---

## 2. Рівень 2. Правила оновлення, валідація, повний аудит, часткові індекси та бекапи

### 2.1. Оновлюване представлення через правила (`CREATE RULE`)

Створено представлення `v_customer_contacts` та правило `rule_update_customer_contacts`, яке перенаправляє операцію `UPDATE` на базову таблицю `customers`, дозволяючи змінювати виключно поля `email` та `phone`:

~~~sql
CREATE OR REPLACE VIEW v_customer_contacts AS
SELECT customer_id, full_name, email, phone, bonus_points
FROM customers;

CREATE OR REPLACE RULE rule_update_customer_contacts AS
ON UPDATE TO v_customer_contacts
DO INSTEAD
    UPDATE customers
    SET email = NEW.email,
        phone = NEW.phone
    WHERE customer_id = OLD.customer_id;

UPDATE v_customer_contacts
SET email = 'dmytro.new@cinema.ua'
WHERE customer_id = 1;

SELECT * FROM v_customer_contacts WHERE customer_id = 1;
~~~

* **Результат:** електронну адресу клієнта з `customer_id = 1` успішно оновлено через представлення на `dmytro.new@cinema.ua`.
* **Скріншот:**

![Оновлення даних через представлення за допомогою RULE](screenshots/image5.png)

### 2.2. Тригер валідації даних перед вставкою (`BEFORE INSERT OR UPDATE`)

Реалізовано функцію `validate_customer_data()` та `BEFORE`-тригер `trg_validate_customer`, який перевіряє формат `email` і мобільного номера `+380XXXXXXXXX` за допомогою регулярних виразів:

~~~sql
CREATE OR REPLACE FUNCTION validate_customer_data()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.email !~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$' THEN
        RAISE EXCEPTION 'Некоректний формат email: %', NEW.email;
    END IF;

    IF NEW.phone !~ '^\+380[0-9]{9}$' THEN
        RAISE EXCEPTION 'Телефон має бути у форматі +380XXXXXXXXX: %', NEW.phone;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_validate_customer
BEFORE INSERT OR UPDATE ON customers
FOR EACH ROW
EXECUTE FUNCTION validate_customer_data();

INSERT INTO customers (full_name, email, phone)
VALUES ('Тест Помилка', 'invalid-email-format', '+380671234567');
~~~

* **Результат:** при спробі вставити рядок із некоректним `email` тригер відхилив операцію з повідомленням `ERROR: Некоректний формат email: invalid-email-format` (`SQL state: P0001`).
* **Скріншот:**

![Відхилення некоректного запису тригером валідації](screenshots/image6.png)

### 2.3. Система повного аудиту (`audit_log`)

Створено таблицю `audit_log` зі зберіганням старого (`old_values`) і нового (`new_values`) стану рядків у форматі `JSONB`, імені користувача (`current_user`) та часової мітки, а також тригер `trg_audit_movies` на всі операції (`INSERT`, `UPDATE`, `DELETE`):

~~~sql
CREATE TABLE IF NOT EXISTS audit_log (
    log_id SERIAL PRIMARY KEY,
    table_name VARCHAR(50) NOT NULL,
    operation VARCHAR(10) NOT NULL,
    record_id INTEGER,
    old_values JSONB,
    new_values JSONB,
    changed_by VARCHAR(100) DEFAULT CURRENT_USER,
    changed_at TIMESTAMP DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION audit_movies_changes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_values, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, OLD.movie_id, row_to_json(OLD)::jsonb, current_user);
        RETURN OLD;
    ELSIF TG_OP = 'UPDATE' THEN
        INSERT INTO audit_log (table_name, operation, record_id, old_values, new_values, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, NEW.movie_id, row_to_json(OLD)::jsonb, row_to_json(NEW)::jsonb, current_user);
        RETURN NEW;
    ELSIF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, operation, record_id, new_values, changed_by)
        VALUES (TG_TABLE_NAME, TG_OP, NEW.movie_id, row_to_json(NEW)::jsonb, current_user);
        RETURN NEW;
    END IF;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_movies
AFTER INSERT OR UPDATE OR DELETE ON movies
FOR EACH ROW
EXECUTE FUNCTION audit_movies_changes();
~~~

* **Результат:** у журналі `audit_log` послідовно зафіксовано створення запису (`INSERT`, тривалість `110`), його модифікацію (`UPDATE`, `110 -> 125`) та видалення (`DELETE`).
* **Скріншот:**

![Журнал аудиту audit_log для операцій INSERT, UPDATE, DELETE](screenshots/image7.png)

### 2.4. Часткові індекси (`CREATE INDEX ... WHERE`)

Створено частковий індекс `idx_scheduled_screenings_time` лише для майбутніх запланованих сеансів (`WHERE status = 'Scheduled'`), що дозволяє не індексувати архівні завершені сеанси:

~~~sql
CREATE INDEX idx_scheduled_screenings_time
ON screenings(start_time, base_price)
WHERE status = 'Scheduled';

ANALYZE screenings;

EXPLAIN (ANALYZE, BUFFERS)
SELECT screening_id, movie_id, hall_id, start_time, base_price
FROM screenings
WHERE status = 'Scheduled' AND base_price < 200
ORDER BY start_time
LIMIT 50;
~~~

* **Результат:** оптимізатор використав частковий індекс (`Index Scan using idx_scheduled_screenings_time on screenings`), виконавши запит за **0.068 мс**.
* **Скріншот:**

![Використання часткового індексу в плані EXPLAIN ANALYZE](screenshots/image8.png)

### 2.5. Резервне копіювання (`pg_dump`) та відновлення (`pg_restore`)

У командному рядку PowerShell створено бінарний бекап бази даних `cinema_db` утилітою `pg_dump` (`-F c`), розгорнуто нову тестову базу `cinema_test_restore` та відновлено в неї резервну копію утилітою `pg_restore`:

~~~powershell
pg_dump -U postgres -d cinema_db -F c -f cinema_backup.dump
createdb -U postgres cinema_test_restore
pg_restore -U postgres -d cinema_test_restore -F c cinema_backup.dump
psql -U postgres -d cinema_test_restore -c "SELECT COUNT(*) AS restored_tickets FROM tickets;"
~~~

* **Результат:** відновлення пройшло без помилок, перевірочний запит підтвердив наявність усіх **188 760** записів у таблиці `tickets` відновленої бази.
* **Скріншот:**

![Резервне копіювання та відновлення бази даних через pg_dump і pg_restore](screenshots/image9.png)

---

## 3. Рівень 3. Матеріалізовані представлення, каскадні тригери, ієрархія ролей та моніторинг

### 3.1. Матеріалізоване представлення (`MATERIALIZED VIEW`) з автооновленням

Створено матеріалізоване представлення `mv_daily_cinema_revenue` з попередньо розрахованою щоденною статистикою продажів, унікальним індексом `idx_mv_daily_sale_date` та тригером автоматичного оновлення `REFRESH MATERIALIZED VIEW CONCURRENTLY`:

~~~sql
CREATE MATERIALIZED VIEW mv_daily_cinema_revenue AS
SELECT 
    DATE(purchase_time) AS sale_date,
    COUNT(*) AS tickets_count,
    SUM(final_price) AS daily_revenue,
    ROUND(AVG(final_price), 2) AS avg_ticket_price
FROM tickets
WHERE status = 'Paid'
GROUP BY DATE(purchase_time);

CREATE UNIQUE INDEX idx_mv_daily_sale_date ON mv_daily_cinema_revenue(sale_date);

CREATE OR REPLACE FUNCTION refresh_daily_revenue_mv()
RETURNS TRIGGER AS $$
BEGIN
    REFRESH MATERIALIZED VIEW CONCURRENTLY mv_daily_cinema_revenue;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_refresh_daily_revenue
AFTER INSERT OR UPDATE OR DELETE ON tickets
FOR EACH STATEMENT
EXECUTE FUNCTION refresh_daily_revenue_mv();

SELECT * FROM mv_daily_cinema_revenue ORDER BY sale_date DESC LIMIT 10;
~~~

* **Результат:** матеріалізоване представлення миттєво повертає агреговану виручку та середній чек за кожен день без повторного перерахунку 200 000 рядків.
* **Скріншот:**

![Вибірка з матеріалізованого представлення mv_daily_cinema_revenue](screenshots/image10.png)

### 3.2. Каскадні тригери для складної бізнес-логіки

Реалізовано ланцюжок із двох взаємопов'язаних тригерів: перший (`trg_cascade_ticket_bonus`) нараховує клієнту 10% бонусів при оплаті квитка, а другий (`trg_cascade_vip_upgrade`) відстежує оновлення бонусів і при досягненні порогу в 500 балів автоматично надає клієнту статус `[VIP]` із записом у `audit_log`:

~~~sql
CREATE OR REPLACE FUNCTION cascade_add_ticket_bonus()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.status = 'Paid' THEN
        UPDATE customers
        SET bonus_points = bonus_points + ROUND(NEW.final_price * 0.10)
        WHERE customer_id = NEW.customer_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_cascade_ticket_bonus
AFTER INSERT ON tickets
FOR EACH ROW EXECUTE FUNCTION cascade_add_ticket_bonus();

CREATE OR REPLACE FUNCTION cascade_check_vip_status()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.bonus_points >= 500 AND OLD.bonus_points < 500 AND NEW.full_name NOT LIKE '[VIP]%' THEN
        NEW.full_name := '[VIP] ' || NEW.full_name;
        INSERT INTO audit_log (table_name, operation, record_id, old_values, new_values, changed_by)
        VALUES ('customers', 'VIP_UPGRADE', NEW.customer_id,
                jsonb_build_object('bonus', OLD.bonus_points),
                jsonb_build_object('bonus', NEW.bonus_points, 'status', 'VIP'),
                current_user);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_cascade_vip_upgrade
BEFORE UPDATE OF bonus_points ON customers
FOR EACH ROW EXECUTE FUNCTION cascade_check_vip_status();
~~~

* **Результат:** перевірено роботу каскадної логіки на обліковому записі глядача (`customer_id = 3`).
* **Скріншот:**

![Перевірка роботи каскадних тригерів](screenshots/image11.png)

### 3.3. Ієрархія ролей із наслідуванням прав доступу

Створено трирівневу модель ролей (`role_viewer` → `role_moderator` → `role_admin`), де кожна вища роль успадковує права нижчої, та призначено відповідних користувачів (`cinema_user`, `cinema_mod`, `cinema_superadmin`):

~~~sql
CREATE ROLE role_viewer NOLOGIN;
GRANT CONNECT ON DATABASE cinema_db TO role_viewer;
GRANT USAGE ON SCHEMA public TO role_viewer;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO role_viewer;

CREATE ROLE role_moderator NOLOGIN;
GRANT role_viewer TO role_moderator;
GRANT INSERT, UPDATE ON movies, screenings, tickets, customers TO role_moderator;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO role_moderator;

CREATE ROLE role_admin NOLOGIN;
GRANT role_moderator TO role_admin;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO role_admin;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO role_admin;

CREATE USER cinema_user WITH PASSWORD 'user_pass_2026';
GRANT role_viewer TO cinema_user;

CREATE USER cinema_mod WITH PASSWORD 'mod_pass_2026';
GRANT role_moderator TO cinema_mod;

CREATE USER cinema_superadmin WITH PASSWORD 'admin_pass_2026';
GRANT role_admin TO cinema_superadmin;
~~~

* **Результат:** системне представлення `pg_auth_members` підтверджує коректну побудову ієрархії ролей та членство користувачів.
* **Скріншот:**

![Ієрархія ролей та призначені користувачі в системному каталозі](screenshots/image12.png)

### 3.4. Збережена процедура автоматизованого обслуговування (`maintain_database`)

Розроблено процедуру `maintain_database()`, яка оновлює статистику планувальника (`ANALYZE`), циклічно перебудовує всі індекси таблиць схеми `public` (`REINDEX TABLE`) і фіксує звіт у таблиці `maintenance_log`:

~~~sql
CREATE TABLE IF NOT EXISTS maintenance_log (
    log_id SERIAL PRIMARY KEY,
    operation TEXT NOT NULL,
    tables_processed INTEGER,
    executed_at TIMESTAMP DEFAULT NOW()
);

CREATE OR REPLACE PROCEDURE maintain_database()
LANGUAGE plpgsql
AS $$
DECLARE
    tbl RECORD;
    v_count INTEGER := 0;
BEGIN
    ANALYZE;

    FOR tbl IN
        SELECT schemaname, tablename FROM pg_tables WHERE schemaname = 'public'
    LOOP
        EXECUTE format('REINDEX TABLE %I.%I', tbl.schemaname, tbl.tablename);
        v_count := v_count + 1;
    END LOOP;

    INSERT INTO maintenance_log (operation, tables_processed)
    VALUES ('ANALYZE + REINDEX ALL PUBLIC TABLES', v_count);
END;
$$;

CALL maintain_database();
SELECT * FROM maintenance_log ORDER BY log_id DESC;
~~~

* **Результат:** процедура успішно обробила всі **11** таблиць схеми `public` та записала результат у `maintenance_log`.
* **Скріншот:**

![Журнал виконання процедури обслуговування maintenance_log](screenshots/image13.png)

### 3.5. Моніторинг продуктивності та ефективності кешування

Виконано аналіз статистики використання індексів (`pg_stat_user_indexes`) та коефіцієнта влучання в буферний кеш (`pg_statio_user_tables`):

~~~sql
SELECT 
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan AS index_scans,
    idx_tup_read AS tuples_read,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan DESC, relname;

SELECT 
    relname AS table_name,
    heap_blks_read AS disk_reads,
    heap_blks_hit AS cache_hits,
    ROUND(heap_blks_hit * 100.0 / NULLIF(heap_blks_hit + heap_blks_read, 0), 2) AS cache_hit_ratio_pct
FROM pg_statio_user_tables
WHERE schemaname = 'public'
ORDER BY heap_blks_hit DESC;
~~~

* **Результат:** основні таблиці (`tickets`, `customers`, `screenings`, `mv_daily_cinema_revenue`) демонструють коефіцієнт попадання в кеш на рівні **99.99–100%**, що свідчить про оптимальне використання пам'яті та створених індексів.
* **Скріншот:**

![Статистика ефективності кешування таблиць pg_statio_user_tables](screenshots/image14.png)

---

## 4. Відповіді на контрольні запитання

1. **Поясніть різницю між `EXPLAIN` та `EXPLAIN ANALYZE`. Коли краще використовувати кожну з цих команд?**
   * `EXPLAIN` будує та виводить лише теоретичний план виконання запиту на основі статистики таблиць, не запускаючи сам запит. `EXPLAIN ANALYZE` реально виконує запит і показує фактичний час виконання кожного вузла та реальну кількість оброблених рядків. `EXPLAIN` безпечно використовувати для попередньої оцінки або для запитів `INSERT`/`UPDATE`/`DELETE` без транзакції, а `EXPLAIN ANALYZE` — для точного вимірювання швидкодії `SELECT`-запитів.

2. **Які типи індексів підтримує PostgreSQL? Опишіть ситуації, коли доцільно використовувати кожен тип.**
   * **B-tree** — універсальний індекс для операцій порівняння (`=`, `<`, `>`, `BETWEEN`) та сортування (`ORDER BY`).
   * **Hash** — оптимізований виключно для перевірки точного збігу (`=`).
   * **GIN (Generalized Inverted Index)** — для пошуку всередині складених типів даних (`JSONB`, масивів, повнотекстового пошуку).
   * **GiST** — для геометричних даних, географічних координат та діапазонів (`OVERLAPS`).
   * **BRIN** — надкомпактний індекс для величезних таблиць, фізично впорядкованих за часом або послідовним ID.

3. **Що таке часткові індекси та в яких випадках їх використання дає найбільший виграш у продуктивності?**
   * Частковий індекс (`CREATE INDEX ... WHERE умова`) охоплює лише підмножину рядків таблиці, які задовольняють заданому предикату. Найбільший виграш досягається, коли запити постійно звертаються до невеликої активної частки даних (наприклад, `WHERE status = 'Scheduled'` або невиконані замовлення), оскільки індекс займає в рази менше місця та швидше оновлюється.

4. **Яка різниця між звичайним представленням (`VIEW`) та матеріалізованим представленням (`MATERIALIZED VIEW`)? Наведіть приклади використання.**
   * Звичайне `VIEW` не зберігає даних на диску, а щоразу виконує закладений у нього `SELECT`-запит (зручно для актуальних вибірок, як-от `v_vip_customers`). `MATERIALIZED VIEW` фізично зберігає результат запиту на диску як таблицю, що миттєво повертає складну агреговану аналітику (`mv_daily_cinema_revenue`), але потребує оновлення командою `REFRESH MATERIALIZED VIEW`.

5. **Опишіть життєвий цикл тригера. Яка різниця між `BEFORE`, `AFTER` та `INSTEAD OF` тригерами?**
   * При настанні події (`INSERT`, `UPDATE`, `DELETE`) спочатку спрацьовують `BEFORE`-тригери (до запису на диск — дозволяють перевірити або змінити `NEW` чи скасувати операцію), потім виконується сама зміна даних і перевірка обмежень цілісності, після чого запускаються `AFTER`-тригери (для логування в `audit_log` або каскадних змін). Тригери `INSTEAD OF` використовуються для представлень (`VIEW`), повністю замінюючи стандартну дію власною логікою.

6. **Чому важливо обмежувати права доступу користувачів до бази даних? Які рівні гранулярності підтримує PostgreSQL?**
   * Принцип найменших привілеїв захищає базу від випадкового видалення таблиць, витоку конфіденційних даних та мінімізує шкоду при компрометації облікового запису застосунку. PostgreSQL підтримує розмежування прав на рівні кластера/ролей, баз даних (`CONNECT`), схем (`USAGE`), таблиць і представлень (`SELECT`, `INSERT`, `UPDATE`, `DELETE`), окремих стовпців (`GRANT SELECT (col1)`) та окремих рядків (Row-Level Security — RLS).

7. **Поясніть різницю між логічним та фізичним резервним копіюванням. Які переваги та недоліки кожного підходу?**
   * *Логічне копіювання* (`pg_dump`) вивантажує структуру та дані у вигляді SQL-команд або архіву об'єктів. Переваги: портативність між різними версіями PostgreSQL та ОС, можливість вибірково відновити одну таблицю; недолік — повільніше відновлення на дуже великих базах.
   * *Фізичне копіювання* (`pg_basebackup`) копіює безпосередньо файли даних кластера на рівні диска. Переваги: максимальна швидкість відновлення великих БД та підтримка Point-in-Time Recovery; недолік — жорстка прив'язка до тієї самої версії PostgreSQL та архітектури ОС.

8. **Що таке каскадні тригери? Наведіть приклад ситуації, коли вони необхідні.**
   * Каскадні тригери — це ланцюжок тригерів, коли виконання одного тригера змінює дані в іншій таблиці, що автоматично викликає спрацьовування наступного тригера. Приклад: купівля квитка у `tickets` запускає тригер нарахування бонусів у `customers`, а зміна поля `bonus_points` у `customers` запускає тригер автоматичного присвоєння `[VIP]`-статусу клієнту.

9. **Як індекси впливають на продуктивність операцій `INSERT`, `UPDATE` та `DELETE`? Чому надмірна індексація може бути шкідливою?**
   * Кожен індекс прискорює читання (`SELECT`), але сповільнює операції запису (`INSERT`, `UPDATE`, `DELETE`), оскільки при кожній зміні рядка СУБД змушена додатково оновлювати всі індексні дерева цієї таблиці. Надмірна кількість індексів призводить до деградації швидкості запису, зайвого навантаження на диск та збільшення розміру резервних копій.

10. **Опишіть стратегію point-in-time recovery. Які компоненти PostgreSQL необхідні для її реалізації?**
    * Point-in-Time Recovery (PITR) дозволяє відновити стан бази даних на будь-яку точну секунду в минулому (наприклад, за мить до помилкового видалення таблиці). Для реалізації необхідні: базова фізична резервна копія (`pg_basebackup`), увімкнене архівування журналів попереднього запису WAL (`archive_mode = on`, `archive_command`), а під час відновлення — налаштування `restore_command` та цільового часу `recovery_target_time` із файлом-індикатором `recovery.signal`.

---

## 5. Висновки

У ході виконання лабораторної роботи №5 було опановано методи профілювання, оптимізації та адміністрування PostgreSQL 17 на прикладі бази даних кінотеатру `cinema_db`. За допомогою `EXPLAIN (ANALYZE, BUFFERS)` проведено аналіз запитів на великому масиві даних (200 000 записів), створено звичайні та часткові індекси, що дозволило прискорити виконання цільових вибірок у понад 120 разів (до 0.068–1.150 мс). Реалізовано звичайні, оновлювані (через `RULE`) та матеріалізовані представлення з автоматичним оновленням, тригери валідації, повного JSONB-аудиту та каскадної бізнес-логіки. Налаштовано трирівневу ієрархію ролей доступу, процедуру регламентного обслуговування (`ANALYZE` + `REINDEX`), моніторинг ефективності кешу та перевірено процедуру резервного копіювання і відновлення через `pg_dump` та `pg_restore`.