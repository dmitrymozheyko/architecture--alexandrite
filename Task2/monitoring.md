## Выбор и настройка мониторинга в системе

### Мотивация

Внедрение мониторинга позволит повысить наблюдаемость ИТ-систем компании, а именно:
- своевременно отслеживать "состояние здоровья" различных компонентов системы в течение жизненного цикла и своевременно реагировать на инциденты с ними, получая оповещения о выходах показателей за рамки нормы
- оценивать влияние внесения изменений в ИТ-системы и изменения бизнес-логики программных средств
- оперативнее и качественнее реагировать на внешние факторы, как то возросший спрос на услуги или нежелательные факторы, влияющие на работоспособность
- качественно планировать развитие ИТ-инфраструктуры в динамике

### Выбор подхода к мониторингу

Предлагается использовать подход RED — цитата из описания: _метрики RED измеряют показатели, которые важны для конечных пользователей ваших сервисов. Этот подход можно использовать для мониторинга веб-сервисов, запросов к базам данных, очередей и других подобных систем._ 

| № п/п | Метрика                                                 | Описание                                                                              | Ярлыки                               |
|-------|---------------------------------------------------------|---------------------------------------------------------------------------------------|--------------------------------------|
| 1     | Number of dead-letter-exchange letters in RabbitMQ      | Проблемные сообщения RabbitMQ (отклонённые, с истекшим TTTL или переполнение очереди) |                                      |
| 2     | Number of message in flight in RabbitMQ                 | Отправленные потребителю, который не подтвердил успешную обработку                    |                                      |
| 3     | Number of requests (RPS) for internet shop API          | Общее количество запросов в секунду к shop-api                                        | request-path, ip                     |
| 4     | Number of requests (RPS) for CRM API                    | Общее количество запросов в секунду к crm-api                                         | request-path, ip                     |
| 5     | Number of requests (RPS) for MES API                    | Общее количество запросов в секунду к mes-api                                         | request-path, ip                     |
| 6     | Number of requests (RPS) per user for internet shop API | Количество запросов пользователя к shop-api                                           | user, ip, request-path               |
| 7     | Number of requests (RPS) per user for CRM API           | Количество запросов пользователя к crm-api                                            | user, ip, request-path               |
| 8     | Number of requests (RPS) per user for MES API           | Количество запросов пользователя к mes-api                                            | user, ip, request-path               |
| 9     | CPU % for shop API                                      | Утилизация CPU shop                                                                   | pod                                  |
| 10    | CPU % for CRM API                                       | Утилизация CPU crm                                                                    | pod                                  |
| 11    | CPU % for MES API                                       | Утилизация CPU mes                                                                    | pod                                  |
| 12    | Memory Utilisation for shop API                         | Утилизация RAM shop                                                                   | pod                                  |
| 13    | Memory Utilisation for CRM API                          | Утилизация RAM crm                                                                    | pod                                  |
| 14    | Memory Utilisation for MES API                          | Утилизация RAM mes                                                                    | pod                                  |
| 15    | Memory Utilisation for shop db instance                 | Утилизация RAM shop-db                                                                | replica (после внедрения репликации) |
| 16    | Memory Utilisation for MES db instance                  | Утилизация RAM mes-db                                                                 | replica (после внедрения репликации) |
| 17    | Number of connections for shop db instance              | Количество соединений с shop-db                                                       | replica (после внедрения репликации) |
| 18    | Number of connections for MES db instance               | Количество соединений с mes-db                                                        | replica (после внедрения репликации) |
| 19    | Response time (latency) for shop API                    | Время ответа shop-api                                                                 | pod                                  |
| 20    | Response time (latency) for CRM API                     | Время ответа crm-api                                                                  | pod                                  |
| 21    | Response time (latency) for MES API                     | Время ответа mes-api                                                                  | pod                                  |
| 22    | Size of S3 storage                                      | Занятое пространство в объектном хранилище                                            |                                      |
| 23    | Size of shop db instance                                | Объём данных shop-db                                                                  |                                      |
| 24    | Size of MES db instance                                 | Объём данных mes-db                                                                   |                                      |
| 25    | Number of HTTP 200 for shop API                         | Количество успешных ответов shop-api                                                  | request-path, ip                     |
| 26    | Number of HTTP 200 for CRM API                          | Количество успешных ответов crm-api                                                   | request-path, ip                     |
| 27    | Number of HTTP 200 for MES API                          | Количество успешных ответов mes-api                                                   | request-path, ip                     |
| 28    | Number of HTTP 500 for shop API                         | Количество сбойных ответов shop-api                                                   | request-path, ip                     |
| 29    | Number of HTTP 500 for CRM API                          | Количество сбойных ответов crm-api                                                    | request-path, ip                     |
| 30    | Number of HTTP 500 for MES API                          | Количество сбойных ответов mes-api                                                    | request-path, ip                     |
| 31    | Number of simultanious sessions for shop API            | Количество одновременныз сессий shop-api                                              | ip                                   |
| 32    | Number of simultanious sessions for CRM API             | Количество одновременныз сессий crm-api                                               | ip                                   |
| 33    | Number of simultanious sessions for MES API             | Количество одновременныз сессий mes-api                                               | ip                                   |
| 34    | Kb tranferred (received) for shop API                   | Объём полученых данных shop-api                                                       | request-path, ip                     |
| 35    | Kb tranferred (received) for CRM API                    | Объём полученых данных crm-api                                                        | request-path, ip                     |
| 36    | Kb tranferred (received) for MES API                    | Объём полученых данных shop-api                                                       | request-path, ip                     |
| 37    | Kb provided (sent) for shop API                         | Объём переданных данных shop-api                                                      | request-path, ip                     |
| 38    | Kb provided (sent) for CRM API                          | Объём переданных данных crm-api                                                       | request-path, ip                     |
| 39    | Kb provided (sent) for MES API                          | Объём переданных данных mes-api                                                       | request-path, ip                     |
| 40    | orders-in-progress                                      | Количество заказов в статусе обработки                                                | status                               |
| 41    | orders-received                                         | Количество полученных заказов                                                         |                                      |
| 42    | orders-finished                                         | Количество завершённых заказов                                                        |                                      |

### План действий

Необходимо внедрить:
 - Prometheus в качестве timeseries-базы для сбора вышеуказанных метрик, и генерация Alert'ов — выходе ключевых показателей за рамки нормальных значений 
 - Prometheus AlertManager для настройки алёртинга группирует алерты, дедуплицирует их, гасит флаппинг и отправляет оповещения по настроенным каналам 
 - Модифицировать программный код приложений/инфраструктуру для обеспечения сборки метрик Prometheus'ом 
 - Grafana в качестве средства визуализации собранных метрик

### Показатели насыщенности

Для настройки оповещений потребуется определить показатели насыщенности для метрик, которые лучше всего определить после некоторого периода эксплуатации, отталкиваясь от реальных значений, поэтому я попробую привести лишь стартовые настройки:

| № п/п | Тип метрики                                                                      | Жёлтый порог | Красный порог |
|-------|----------------------------------------------------------------------------------|--------------|---------------|
| 1     | Утилизация CPU, %                                                                | 80           | 90            |
| 2     | Утилизация RAM, %                                                                | 70           | 85            |
| 3     | dead-letter-exchange                                                             | 10           | 50            |
| 4     | letter in flight                                                                 | 100          | 250           |
| 5     | Объём занятого объектного хранилища                                              | 75           | 85            |
| 6     | API RPS                                                                          | 500          | 1500          |
| 7     | API RPS per user                                                                 | 30           | 75            |
| 8     | Количество соединений с БД                                                       | 50           | 75            |
| 9     | Объём занятого хранилища БД                                                      | 80           | 90            |
| 10    | Успешные ответы (HTTP Code 2xx), %, срабатывание при значении ниже порога        | 90           | 75            |
| 11    | СБоцные ответы (HTTP Code 4xx или 5xx), %| 5            | 10            |

При переходе "жёлтого" порога, срабатывает "мягкое оповещение", например, электронное письмо на группу рассылки инженеров, при переходе "красного" порога, срабатывает срочное оповещение, как то звонок робота, заведение тикета систему инцидентов. 
