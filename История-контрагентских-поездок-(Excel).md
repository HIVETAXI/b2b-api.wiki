<div align="center">*Структура запроса соответствует [[Протоколу|Протокол]].*</div>

----

h1. Запрос

|*method*|Contractor.generateExcelReport|
|*version*|1.0|
|*params*|object Params|

h3. object Params

|_.Атрибут|_.[[Тип|Типы JSON атрибутов]]|_.Обязательность|_.Описание|
|format|string|+|Формат файла таблицы (xls либо xlsx)|
|contractorId|number|+|Идентификатор контрагента|
|contractorGroupIds|array number|-|Фильтр по группам контрагентов|
|contractorTaxiId|number|-|Фильтр по службе такси|
|beginDt|local datetime|+|Начало периода выборки|
|endDt|local datetime|+|Конец периода выборки|
|orderSources|array string|+|Выбранные источники заказов|
|orderStatuses|array string|+|Выбранные статусы заказов|
|orderTypes|array string|+|Выбранные типы заказов|

----

h1. Ответ

|uri|string|Ссылка на скачивание|

h3. Order Type

|current|Текущий|
|preorder|Предзаказ|

h3. Order Status

|completed|Завершён|
|cancelled|Отменён|

h3. Order Source

|dispatcher_interface|Заказ из диспетчерской|
|mobile_app_client|С мобильного приложения|
|contractor_api|API контрагента|
|integration_api|Интеграционное API|
