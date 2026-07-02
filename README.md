# Домашнее задание к занятию "Индексы" - Сергеев Александр


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. В личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1

Написал запрос к учебной базе данных sakila, который возвращает процентное отношение общего размера всех индексов к общему
размеру всех таблиц.

```
SELECT 
    ROUND( 100*SUM(index_length)/SUM(data_length),0) AS 'Соотношение размера индексов к размеру таблиц, %'
FROM information_schema.TABLES
WHERE table_schema = 'sakila'
GROUP BY table_schema;
```

![Cкриншот 1](screenshot/screen1.png)

---

### Задание 2

Выполнил explain analyze следующего запроса:

```
select
	distinct concat(c.last_name, ' ', c.first_name),
	sum(p.amount) over (partition by c.customer_id, f.title)
from
	payment p, rental r, customer c, inventory i, film f
where
	date(p.payment_date) = '2005-07-30'
	and p.payment_date = r.rental_date
	and r.customer_id = c.customer_id
	and i.inventory_id = r.inventory_id
```

Получил следующий результат:

```
-> Table scan on <temporary>  (cost=2.5..2.5 rows=0) (actual time=56210..56212 rows=391 loops=1)
    -> Temporary table with deduplication  (cost=0..0 rows=0) (actual time=56210..56210 rows=391 loops=1)
        -> Window aggregate with buffering: sum(payment.amount) OVER (PARTITION BY c.customer_id,f.title )   (actual time=40773..54228 rows=642000 loops=1)
            -> Sort: c.customer_id, f.title  (actual time=40773..42160 rows=642000 loops=1)
                -> Stream results  (cost=22.6e+6 rows=16.5e+6) (actual time=6.7..38046 rows=642000 loops=1)
                    -> Nested loop inner join  (cost=22.6e+6 rows=16.5e+6) (actual time=6.68..34738 rows=642000 loops=1)
                        -> Nested loop inner join  (cost=20.9e+6 rows=16.5e+6) (actual time=6.65..24934 rows=642000 loops=1)
                            -> Nested loop inner join  (cost=19.3e+6 rows=16.5e+6) (actual time=6.62..15102 rows=642000 loops=1)
                                -> Inner hash join (no condition)  (cost=1.65e+6 rows=16.5e+6) (actual time=6.58..1429 rows=634000 loops=1)
                                    -> Filter: (cast(p.payment_date as date) = '2005-07-30')  (cost=1.72 rows=16500) (actual time=0.258..77.9 rows=634 loops=1)
                                        -> Table scan on p  (cost=1.72 rows=16500) (actual time=0.0643..41.8 rows=16044 loops=1)
                                    -> Hash
                                        -> Covering index scan on f using idx_title  (cost=112 rows=1000) (actual time=0.065..3.94 rows=1000 loops=1)
                                -> Covering index lookup on r using rental_date (rental_date=p.payment_date)  (cost=0.969 rows=1) (actual time=0.00819..0.0122 rows=1.01 loops=634000)
                            -> Single-row index lookup on c using PRIMARY (customer_id=r.customer_id)  (cost=250e-6 rows=1) (actual time=0.00429..0.00612 rows=1 loops=642000)
                        -> Single-row covering index lookup on i using PRIMARY (inventory_id=r.inventory_id)  (cost=250e-6 rows=1) (actual time=0.00415..0.00601 rows=1 loops=642000)
```

Перечислил узкие места запроса:
- в запросе указана таблица film, но не указаны в FROM и WHERE условия связи с другими таблицами, в результате
чего СУБД выполняет декартово произведение (CROSS JOIN), что приводит к большой выборке данных;
- отсутствует для таблицы payment индекс для условия "date(p.payment_date) = '2005-07-30'";
- отсутствуют для таблиц payment и rental индексы для условия "p.payment_date = r.rental_date"
(хотя для таблицы rental есть составной индекс, в котором присутствует столбец rental_date).

Оптимизировал запрос:
- исключил столбец f.title из выражения "sum(p.amount) over (partition by c.customer_id, f.title)";
- исключил таблицу film из FROM;
- добавил индексы на столбец payment_date для таблицы payment:
```
CREATE INDEX payment_payment_date_IDX USING BTREE ON sakila.payment (payment_date);
CREATE INDEX payment_payment_date_date_IDX USING BTREE ON sakila.payment (( CAST(payment_date as date) ));
```
- добавил индекс на столбец payment_date для таблицы rental:
```
CREATE INDEX rental_rental_date_IDX USING BTREE ON sakila.rental (rental_date);
```

Выполнил explain analyze оптимизированного запроса:

```
select
	distinct concat(c.last_name, ' ', c.first_name), 
	sum(p.amount) over (partition by c.customer_id)
from
	payment p,
	rental r,
	customer c,
	inventory i
where
	date(p.payment_date) = '2005-07-30'
	and p.payment_date = r.rental_date
	and r.customer_id = c.customer_id
	and i.inventory_id = r.inventory_id
```

Получил следующий результат:

```
-> Table scan on <temporary>  (cost=2.5..2.5 rows=0) (actual time=62.7..64.8 rows=391 loops=1)
    -> Temporary table with deduplication  (cost=0..0 rows=0) (actual time=62.7..62.7 rows=391 loops=1)
        -> Window aggregate with buffering: sum(payment.amount) OVER (PARTITION BY c.customer_id )   (actual time=55.5..61.1 rows=642 loops=1)
            -> Sort: c.customer_id  (actual time=55.4..56.5 rows=642 loops=1)
                -> Stream results  (cost=803 rows=635) (actual time=0.629..52 rows=642 loops=1)
                    -> Nested loop inner join  (cost=803 rows=635) (actual time=0.616..48.8 rows=642 loops=1)
                        -> Nested loop inner join  (cost=580 rows=635) (actual time=0.596..34 rows=642 loops=1)
                            -> Nested loop inner join  (cost=358 rows=635) (actual time=0.572..23.2 rows=642 loops=1)
                                -> Index lookup on p using payment_payment_date_date_IDX (cast(payment_date as date)='2005-07-30')  (cost=136 rows=634) (actual time=0.397..4.73 rows=634 loops=1)
                                -> Index lookup on r using rental_rental_date_IDX (rental_date=p.payment_date)  (cost=0.25 rows=1) (actual time=0.011..0.015 rows=1.01 loops=634)
                            -> Single-row index lookup on c using PRIMARY (customer_id=r.customer_id)  (cost=0.25 rows=1) (actual time=0.00624..0.00793 rows=1 loops=642)
                        -> Single-row covering index lookup on i using PRIMARY (inventory_id=r.inventory_id)  (cost=0.25 rows=1) (actual time=0.00994..0.0139 rows=1 loops=642)
```

---

### Задание 3*

Самостоятельно изучил, какие типы индексов используются в PostgreSQL.

В PostgreSQL поддерживает следующие типы индексов:
- B-tree (B-дерево);
- Hash (Хеш-индекс);
- GIN (Generalized Inverted Index);
- GiST (Generalized Search Tree);
- BRIN (Block Range Index);
- SP-GiST (Space-Partitioned GiST).

MySQL поддерживает индексы типов:
- B-tree;
- Full text (он же INVERTED);
- Hash;
- R-tree (соотносимо с GiST).

Перечислил индексы, которые используются в PostgreSQL, а в MySQL — нет: SP-GiST и BRIN.
