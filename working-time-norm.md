# Норма тривалості робочого часу (WorkingTimeNorm)

Опис періодичних графіків роботи.

Використовується для заповнення планового та фактичного табелю обліку робочого часу.

## Структура

Attribute            |Type                                 |Name                                |Default
---------------------|-------------------------------------|------------------------------------|----------
code                 |string(10)                           |Код                                 |null
name                 |string(50)                           |Назва                               |not null
description          |string(250)                          |Опис                                |null
dateFrom             |date                                 |Дата початку дії                    |2024-01-01
dateTo               |date                                 |Дата кінця дії                      |9999-12-31
payDayOff            |boolean                              |Доплата за роботу у вихідні дні     |false
payHoliday           |boolean                              |Доплата за роботу у святкові дні    |false
payEvening           |boolean                              |Доплата за роботу у вечірні години  |false
payNight             |boolean                              |Доплата за роботу у нічні   години  |false
payOvertime          |boolean                              |Доплата за роботу понадурочно       |false
useHolidays          |boolean                              |Вплив святкових днів (заміщення)    |true
useShrinked          |boolean                              |Вплив скорочення передсвяткових днів|true
useSwapped           |boolean                              |Вплив перенесених святкових днів    |true
useRate              |boolean                              |Вплив кількості ставок працівника   |false
isSummarized         |boolean                              |Підсумований облік робочого часу    |false
summarizedPeriod     |[SummarizedPeriod](summarized-period)|Період підсумованого обліку часу    |null
overtimePaymentTypeId|[PaymentType](payment-type)          |Вид оплати переробітку              |null

## Особливості реалізації

- [Audit](audit)
- [Soft deletion](soft-deletion)
- [Versioning](versioning)
- [Optimistic locking](optimistic-locking)
- [Company row permissions](company-row-permission)

## Заповнення

Виконується засобами міграції бази даних.
Перелік актуальних норм тривалості робочого часу публікується у профільних виданнях на кожен рік, наприклад:
[Дебет-Кредит: Норми тривалості робочого часу](https://services.dtkt.ua/catalogues/worktime/163-normi-trivalosti-robocogo-casu-na-2026-rik).

Початковий склад таблиці повинен включати норми:

- 40-годинний робочий тиждень, 5 днів (пн – пт – 8 год)
- 39-годинний робочий тиждень, 5 днів (пн – чт – 8 год , пт 7 год)

Норми на період дії воєнного стану (дата початку 2024-02-24):

- 40-годинний робочий тиждень, 6 днів (пн – пт – 7 год , сб 5 год)

Інші норми загального використання додавати за необхідності засобами міграції бази даних.
Норми, унікальні для підприємства додаються адміністратором підприємства.
Застосування загальних норм для усіх підприємств і унікальних норм для окремих підприємств забезпечується механізмом [Company row permissions](company-row-permission).

## Доступ

Згідно [Правил застосування](application-rule) та [Ролей](role), користувачі мають такі повноваження:

Role         |Create|Read  |Update|Delete|For every company|For own company only|
-------------|------|------|------|------|-----------------|--------------------|
System admin |+     |+     |+     |+     |+                |                    |
Company admin|+     |+     |+     |+     |                 |+                   |
Accountant   |      |+     |      |      |                 |                    |
Employee     |      |+     |      |      |                 |                    |
