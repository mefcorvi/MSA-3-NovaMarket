# Задание 2. История заказов на фронтенде

## Контейнерная диаграмма (C2)

![C2-диаграмма с историей заказов](novamarket-c2.png)

- Исходник: [`novamarket-c2.c4.yaml`](novamarket-c2.c4.yaml) (формат fru-c4), интерактивная версия: [`novamarket-c2.html`](novamarket-c2.html).
- Новые элементы отмечены тегом «new» и зелёным цветом.

## Что изменилось по сравнению с Task1

| Элемент | Изменение |
|---|---|
| **Order History Service** (новый) | Query-сторона CQRS. Подписан на `order-events`, `payment-events`, `delivery-events` и собирает документ заказа. Отдаёт список заказов, карточку и ссылку на чек |
| **Order History DB** (новая, MongoDB) | Документ на заказ, индекс `(buyerId, createdAt desc)`, шардирование по `buyerId` |
| **Хранилище чеков** (новое, S3) | PDF-чеки. Payment Service сохраняет чек и публикует `ReceiptIssued`, History отдаёт подписанную ссылку |
| API Gateway | Маршрут `/history/*` → Order History Service |
| Review Service | Читает `ShipmentDelivered`, чтобы разрешать отзыв только о полученном товаре |
| Cart Service | «Заказать снова» — добавляет позиции заказа в корзину с текущими ценами |

## ADR

[ADR-001. История заказов покупателя: CQRS read-модель на событиях](ADR-001-order-history.md)
