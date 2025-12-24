# Графіки роботи

Опис періодичних графіків роботи.<br>
Використовується для заповнення планового та фактичного табелю обліку робочого часу.

## Структура таблиці

|Атрибут      |Тип                |Назва                               |Default   |Примітка                         |
|-------------|-------------------|------------------------------------|----------|---------------------------------|
|code         |string(10)         |Код                                 |null      |                                 |
|name         |string(50)         |Назва                               |not null  |                                 |
|companyId    |entity(company)    |Підприємство                        |null      |Якщо пусто - для усіх підприємств|
|dateFrom     |date               |Дата початку дії                    |01-01-2024|                                 |
|dateTo       |date               |Дата кінця дії                      |31-12-9999|                                 |
|payDayOff    |boolean            |Доплата за роботу у вихідні дні     |false     |                                 |
|payHoliday   |boolean            |Доплата за роботу у святкові дні    |false     |                                 |
|payEvening   |boolean            |Доплата за роботу у вечірні години  |false     |                                 |
|payNight     |boolean            |Доплата за роботу у нічні   години  |false     |                                 |
|payOvertime  |boolean            |Доплата за роботу понадурочно       |false     |                                 |
|useHolidays  |boolean            |Вплив святкових днів (заміщення)    |true      |                                 |
|useShrinked  |boolean            |Вплив скорочення передсвяткових днів|true      |                                 |
|useSwapped   |boolean            |Вплив перенесених святкових днів    |true      |                                 |
|useRate      |boolean            |Вплив кількості ставок працівника   |false     |                                 |
|isSummary    |boolean            |Підсумований облік робочого часу    |false     |                                 |
|summaryPeriod|SummaryPeriodEnum  |Період підсумованого обліку часу    |null      |                                 |
|paymentTypeId|entity(PaymentType)|Вид оплати переробітку              |null      |                                 |
