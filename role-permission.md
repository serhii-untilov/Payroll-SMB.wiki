# Рольові права доступу (RolePermission)

Визначення доступних користувачу операцій над сутностями (записами таблиць).

## Структура

Attribute            |Type                                 |Name                                |Default
---------------------|-------------------------------------|------------------------------------|----------
roleId               |[Role](role)                         |Код                                 |not null
resource             |[Resource](resource)                 |Назва ресурсу                       |not null
action               |[Action](action)                     |Операція                            |not null
allowed              |boolean                              |Дозволено                           |false