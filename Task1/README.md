# Задание 1. Событийная архитектура NovaMarket

## Часть 1. Контейнерная диаграмма (C2)

![C2-диаграмма](novamarket-c2.png)

Потоки событий нарисованы **через топики** (первый вариант из задания): одно и то же событие читают несколько сервисов — например, `PaymentSucceeded` нужен Order, Inventory и Delivery. Сплошные стрелки - синхронные вызовы, пунктирные — события через Kafka: сервис публикует в топик своего домена, на стрелке от топика к подписчику написано, какие события он читает и что делает.

### Сервисы

| Сервис | Назначение | Хранилище | Публикует | Читает |
|---|---|---|---|---|
| API Gateway (NGINX) | Точка входа для мобильного приложения и кабинета продавца: маршрутизация, TLS, JWT, rate limiting по каналам | — | — | — |
| Catalog Service | Товары продавцов, цены, категории, поиск и фильтры; хранит срез по наличию и рейтингам, чтобы каталог показывал актуальные данные без синхронных вызовов | PostgreSQL + OpenSearch | `catalog-events` | `inventory-events` (StockChanged), `review-events` |
| Review Service | Отзывы и оценки | PostgreSQL | `review-events` | — |
| Cart Service | Корзина с актуальными ценами | Redis | — | `catalog-events`, `order-events` (очистка корзины) |
| Order Service | Создание заказа, статус заказа по событиям Saga и доставки, заказы покупателя и продавца | PostgreSQL | `order-events` | `inventory-events`, `payment-events`, `delivery-events` |
| Inventory Service | Остатки, которые продавец меняет в своём кабинете, и резервы под заказы | PostgreSQL | `inventory-events` | `order-events`, `payment-events`, `delivery-events` |
| Payment Service | Платёжные сессии, автосписание по привязанной карте, возвраты | PostgreSQL | `payment-events` | `inventory-events`, `delivery-events` |
| Delivery Service | Заявки в логистику, трек-номер, статусы доставки | PostgreSQL | `delivery-events` | `payment-events` |
| Notification Service | Push и e-mail покупателю и продавцу | — | — | `order-events`, `delivery-events` |

### Ключевые решения

- **Топик на домен** (`order-events`, `payment-events`, …), ключ партиции — `orderId` (для каталога — `productId`). События одного заказа читаются по порядку, а новый потребитель (аналитика, антифрод, рекомендации) подключается своей consumer group без изменений в существующих сервисах.
- **Transactional outbox** в каждом сервисе-участнике Saga: состояние и событие пишутся в одной транзакции, relay публикует событие в Kafka. Потребители идемпотентны по `eventId`.
- **Быстрый отклик.** Пользовательские запросы — это чтение из собственного хранилища сервиса (каталог из OpenSearch, корзина из Redis, заказ из Order DB). `POST /orders` отвечает `202 Accepted` сразу после записи заказа, а Saga идёт асинхронно; приложение узнаёт о смене статуса из push или запроса `GET /orders/{id}`.
- **Актуальность каталога.** Inventory публикует `StockChanged` на каждое изменение остатка, Catalog обновляет наличие в индексе за доли секунды. Окончательную проверку делает резервирование в Saga, поэтому «товар в каталоге есть, а на складе нет» не приводит к оплате несуществующего товара.
- **Масштабирование.** Сервисы stateless и масштабируются HPA; нагрузка растёт с 2 500 до 40 000+ заказов в день добавлением реплик и партиций. Новые каналы (сайт, чат-бот, ассистенты) подключаются к тому же API Gateway, новый продавец — это данные в Catalog и Inventory, а не изменения архитектуры.

## Часть 2. Saga-хореография оформления заказа

Координатора нет: каждый сервис реагирует на события остальных и сам публикует результат своего шага. Order Service только ведёт статус заказа.

### Реестр событий

| Этап | Тип события | Название | Публикует | Подписчики |
|---|---|---|---|---|
| Заказ оформлен | domain | `OrderCreated` | Order | Inventory, Cart |
| Товары зарезервированы | domain | `StockReserved` | Inventory | Payment, Order |
| Товара нет в наличии | failure | `StockReservationFailed` | Inventory | Order |
| Платёжная сессия создана, заказ ожидает оплаты | domain | `PaymentRequested` | Payment | Order |
| Успешная оплата | domain | `PaymentSucceeded` | Payment | Order, Inventory, Delivery |
| Оплата отклонена или не завершена за 15 минут | failure | `PaymentFailed` | Payment | Order, Inventory |
| Снятие резерва товара | compensation | `StockReleased` | Inventory | Order |
| Заявка на доставку создана | domain | `DeliveryCreated` | Delivery | Order, Notification |
| Ошибка создания заявки на доставку | failure | `DeliveryCreationFailed` | Delivery | Order, Payment, Inventory |
| Возврат средств | compensation | `PaymentRefunded` | Payment | Order |
| Ошибка возврата средств | failure | `RefundFailed` | Payment | Order |
| Отмена заказа, в том числе после `RefundFailed` | compensation | `OrderCancelled` | Order | Notification |
| Смена статуса заказа | domain | `OrderStatusChanged` | Order | Notification |

**Резерв и оплата.** У резерва нет своего таймера: Inventory держит его до `PaymentSucceeded` или `PaymentFailed`. 15 минут на оплату отсчитывает только Payment. Когда время вышло, он отменяет сессию в шлюзе; если её уже успели оплатить, публикует `PaymentSucceeded`, иначе — `PaymentFailed`. Так покупатель не оплатит заказ, резерв которого уже снят.

**Неудачный возврат.** После `RefundFailed` заказ тоже отменяется, а покупатель узнаёт, что возврат в обработке. Поддержка возвращает деньги вручную, после чего Payment публикует `PaymentRefunded`.

После завершения Saga Delivery Service публикует `ShipmentHandedOver` и `ShipmentDelivered` — по ним Order Service переводит заказ в «Передан в доставку» и «Доставлен».

### Статусы заказа

| Событие | Статус в личном кабинете |
|---|---|
| `OrderCreated`, `StockReserved` | Оформляется |
| `PaymentRequested` | Ожидает оплаты |
| `PaymentSucceeded` | Оплачен и готовится к отправке |
| `ShipmentHandedOver` | Передан в доставку (с трек-номером) |
| `ShipmentDelivered` | Доставлен |
| `OrderCancelled` | Отменён (с причиной) |

### Диаграммы последовательности

Нарисованы в fru-c4: исходники — раздел `sequences` в [`novamarket-c2.c4.yaml`](novamarket-c2.c4.yaml), участники — те же объекты, что и на C2-диаграмме. В [`novamarket-c2.html`](novamarket-c2.html) их можно открыть на вкладке Sequences и проиграть по шагам.

Сплошная стрелка — синхронный вызов, пунктир с длинным штрихом — ответ, с коротким — событие через Kafka (топик домена-источника). События одного сервиса разным подписчикам показаны друг за другом, но доставляются независимо. Каждый сервис пишет событие в outbox в одной транзакции со своим состоянием, потребители идемпотентны по `eventId`.

**Успешный сценарий** — оплата привязанной картой или через платёжную страницу, создание доставки, уведомление продавца и отслеживание до «Доставлен».

![Успешный сценарий](sequences/saga-success.png)

**Товара нет в наличии** — компенсация не нужна, заказ отменяется.

![Нет в наличии](sequences/saga-stock-failed.png)

**Оплата отклонена или не завершена** — снимаем резерв, отменяем заказ.

![Ошибка оплаты](sequences/saga-payment-failed.png)

**Не удалось создать доставку** — сначала повторы. Если доставка невозможна, возвращаем деньги и товар на склад; неудачный возврат уходит в поддержку.

![Ошибка доставки](sequences/saga-delivery-failed.png)
