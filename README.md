# sql_netology_3_DZ
--=============== МОДУЛЬ 3. ОСНОВЫ SQL =======================================
--= ПОМНИТЕ, ЧТО НЕОБХОДИМО УСТАНОВИТЬ ВЕРНОЕ СОЕДИНЕНИЕ И ВЫБРАТЬ СХЕМУ PUBLIC===========
SET search_path TO public;


Добрый день, Дмитрий.
Спасибо за выполненную работу.


--======== ОСНОВНАЯ ЧАСТЬ ==============

--ЗАДАНИЕ №1
--Выведите для каждого покупателя его адрес проживания, 
--город и страну проживания.

select c.customer_id as "id пользователя", c.first_name || ' ' || c.last_name AS Customer_name, a.address as "Адрес", c2.city as "Город", c3.country as "Страна"  
from customer c
left join address a using (address_id) 
left join city c2 using (city_id) 
left join country c3 using (country_id) 


--ЗАДАНИЕ №2
--С помощью SQL-запроса посчитайте для каждого магазина количество его покупателей.

SELECT s.store_id, COUNT(c.customer_id) AS customer_count
FROM store s
JOIN customer c using (store_id)
GROUP BY s.store_id


--Доработайте запрос и выведите только те магазины, 
--у которых количество покупателей больше 300-от.
--Для решения используйте фильтрацию по сгруппированным строкам 
--с использованием функции агрегации.


SELECT s.store_id, COUNT(c.customer_id) AS customer_count
FROM store s
JOIN customer c using (store_id)
GROUP BY s.store_id
HAVING COUNT(c.customer_id) > 300



-- Доработайте запрос, добавив в него информацию о городе магазина, 
--а также фамилию и имя продавца, который работает в этом магазине.


--ЗАМЕЧАНИЕ В задании 2.3 группировка по имени и фамилии или названию города - это заведомо ложные данные.


SELECT s.store_id, cit.city, st.first_name || ' ' || st.last_name AS staff, COUNT(c.customer_id) AS customer_count
FROM store s
JOIN customer c using (store_id)
JOIN address a ON s.address_id = a.address_id
JOIN city cit using (city_id) 
JOIN staff st ON st.store_id = s.store_id
GROUP BY s.store_id, cit.city_id, st.staff_id 
HAVING COUNT(c.customer_id) > 300


--ЗАДАНИЕ №3
--Выведите ТОП-5 покупателей, 
--которые взяли в аренду за всё время наибольшее количество фильмов

--explain analyze
SELECT c.customer_id, c.first_name || ' ' || c.last_name AS Customer_name, COUNT(r.rental_id) AS total_rent
FROM customer c
JOIN rental r using (customer_id) 
GROUP BY c.customer_id, c.first_name, c.last_name
ORDER BY total_rent DESC
LIMIT 5


--ЗАДАНИЕ №4
--Посчитайте для каждого покупателя 4 аналитических показателя:
--  1. количество фильмов, которые он взял в аренду
--  2. общую стоимость платежей за аренду всех фильмов (значение округлите до целого числа)
--  3. минимальное значение платежа за аренду фильма
--  4. максимальное значение платежа за аренду фильма


--explain analyze
SELECT 
    c.customer_id, c.last_name || ' ' || c.first_name AS Customer_name,
    COUNT(r.rental_id) AS "Взял в аренду, шт",
    ROUND(SUM(p.amount)) AS "Total стоимость аренды $",
    MIN(p.amount) AS "Min платеж $",
    MAX(p.amount) AS "Max платеж $"
FROM 
    customer c
JOIN 
    rental r ON c.customer_id = r.customer_id
JOIN 
    payment p ON r.rental_id = p.rental_id
GROUP BY 
    c.customer_id 


--ЗАДАНИЕ №5
--Используя данные из таблицы городов, составьте все возможные пары городов так, чтобы 
--в результате не было пар с одинаковыми названиями городов. Решение должно быть через Декартово произведение.
 

SELECT c1.city AS name1, c2.city AS name2
FROM city c1
CROSS JOIN city c2
WHERE c1.city <> c2.city



--ЗАДАНИЕ №6
--Используя данные из таблицы rental о дате выдачи фильма в аренду (поле rental_date) и 
--дате возврата (поле return_date), вычислите для каждого покупателя среднее количество 
--дней, за которые он возвращает фильмы. В результате должны быть дробные значения, а не интервал.
 
--ЗАМЕЧАНИЕ В 6 задании уберите все избыточные действия с датой и временем. Если хотите работать до миллисекунд, значит работайте с миллисекундами.


SELECT 
    customer_id as ID_пользователя,
    round(avg(date_part('day', return_date - rental_date::date))::numeric, 2)
     AS Среднее_дней_аренды
FROM 
    rental
GROUP BY customer_id
ORDER BY customer_id 

--======== ДОПОЛНИТЕЛЬНАЯ ЧАСТЬ ==============

     
--ЗАДАНИЕ №3
--Посчитайте количество продаж, выполненных каждым продавцом. Добавьте вычисляемую колонку "Премия".
--Если количество продаж превышает 7300, то значение в колонке будет "Да", иначе должно быть значение "Нет".


-- ТАК должно быть FROM rental?


SELECT staff.staff_id, staff.first_name as "Имя", staff.last_name as "Фамилия",
       COUNT(rental_id) AS Продажи,
       CASE
           WHEN COUNT(rental_id) > 7300 THEN 'Да'
           ELSE 'Нет'
       END AS Премия
FROM rental r
JOIN staff ON staff.staff_id = r.staff_id
GROUP BY staff.staff_id

-- Если верить табличкам из задания, то верные ответы выдает именно этот запрос FROM payment..


SELECT staff.staff_id, staff.first_name as "Имя", staff.last_name as "Фамилия",
       COUNT(payment.payment_id) AS Продажи,
       CASE
           WHEN COUNT(payment.payment_id) > 7300 THEN 'Да'
           ELSE 'Нет'
       END AS Премия
FROM payment
JOIN staff ON payment.staff_id = staff.staff_id
GROUP BY staff.staff_id
