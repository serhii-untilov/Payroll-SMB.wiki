# Норми робочого часу

Опис періодичних графіків роботи.<br>
Використовується для заповнення планового та фактичного табелю обліку робочого часу.

## Структура сутності WorkNorm

|Attribute            |Type                |Name                                |Default   |
|---------------------|--------------------|------------------------------------|----------|
|code                 |string(10)          |Код                                 |null      |
|name                 |string(50)          |Назва                               |not null  |
|description          |string(250)         |Опис                                |null      |
|dateFrom             |date                |Дата початку дії                    |2024-01-01|
|dateTo               |date                |Дата кінця дії                      |9999-12-31|
|payDayOff            |boolean             |Доплата за роботу у вихідні дні     |false     |
|payHoliday           |boolean             |Доплата за роботу у святкові дні    |false     |
|payEvening           |boolean             |Доплата за роботу у вечірні години  |false     |
|payNight             |boolean             |Доплата за роботу у нічні   години  |false     |
|payOvertime          |boolean             |Доплата за роботу понадурочно       |false     |
|useHolidays          |boolean             |Вплив святкових днів (заміщення)    |true      |
|useShrinked          |boolean             |Вплив скорочення передсвяткових днів|true      |
|useSwapped           |boolean             |Вплив перенесених святкових днів    |true      |
|useRate              |boolean             |Вплив кількості ставок працівника   |false     |
|isSummarized         |boolean             |Підсумований облік робочого часу    |false     |
|summarizedPeriod     |SummarizedPeriodEnum|Період підсумованого обліку часу    |null      |
|overtimePaymentTypeId|entity(PaymentType) |Вид оплати переробітку              |null      |

## Заповнення

Заповнення таблиці виконується засобами міграції.
Основою для заповнення є Норми тривалості робочого часу, що публікуються у профільних виданнях на кожен рік, наприклад:
https://services.dtkt.ua/catalogues/worktime/163-normi-trivalosti-robocogo-casu-na-2026-rik
Початковий склад таблиці повинен включати норми:
- 40-годинний робочий тиждень, 5 днів (пн – пт – 8 год)
- 40-годинний робочий тиждень, 6 днів (пн – пт – 7 год , сб 5 год)

## Доступ

## Застосування
