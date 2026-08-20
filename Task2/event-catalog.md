# Каталог доменных событий

Событие — это факт, который произошёл. Имя всегда в прошедшем времени. Термины употребляются в значении из [CONTEXT.md](../CONTEXT.md).

## Соответствие событиям из постановки задачи

Постановка задачи называет события `BookingCreated` и `DriverLocationUpdated` как примеры требуемой модели. Первое в проекте переименовано, и вот почему.

| Событие в постановке задачи | Событие в проекте | Основание |
|---|---|---|
| `BookingCreated` | **`OrderCreated`** | `Booking` в нашей модели — имя доменного контекста и команды, а не агрегата. Заявка называется `Order`, исполнение — `Trip`; они разделены, так как профили нагрузки различаются на два порядка ([ADR-0001](../docs/adr/0001-domain-boundaries.md)). Событие `BookingCreated` было бы неоднозначным: неясно, создана заявка или начата поездка |
| `DriverLocationUpdated` | `DriverLocationUpdated` | Без изменений |

Все остальные события каталога введены нами; постановка задачи их не перечисляет («и другие»).

## Правила именования и структуры

Полное имя события: `<контекст>.<агрегат>.<Событие>`, например `booking.trip.TripCompleted`.

Обязательный конверт у каждого события:

| Поле | Назначение |
|---|---|
| `event_id` | UUID. Основа дедупликации у потребителя |
| `event_type` | Тип события внутри топика агрегата |
| `occurred_at` | Время наступления факта, не время публикации. Используется Flink как event time |
| `aggregate_id` | Идентификатор агрегата, он же ключ партиции |
| `tenant_id`, `market` | Обязательны всегда: определяют изоляцию и юрисдикцию |
| `correlation_id` | Сквозной идентификатор бизнес-операции для трассировки |
| `schema_version` | Версия схемы Protobuf |

Событие **не содержит персональных данных сверх необходимого**: имя и телефон передаются идентификатором, а не значением. Это следствие того, что часть топиков реплицируется между регионами.

## Booking

| Событие | Издатель | Основные потребители | Смысл |
|---|---|---|---|
| `OrderCreated` | `Order` | `Matching`, `Fraud Scoring`, `Stream Processing`, `Notification` | Пассажир оформил заявку. Содержит точки маршрута, `Geo Zone`, рассчитанный `Fare` |
| `OrderMatched` | `Matching` | `Order`, `Trip`, `Driver State`, `Notification` | Водитель подобран. Момент передачи владения от `Order` к `Trip` |
| `OrderCancelled` | `Order` | `Matching`, `Driver State`, `Notification`, `Stream Processing` | Заявка отменена до подачи. Компенсация не требуется — платёж ещё не авторизован, поэтому `Billing` событие не потребляет |
| `TripStarted` | `Trip` | `Notification`, `Stream Processing`, `Fraud Scoring` | Пассажир в машине, поездка началась |
| `TripCompleted` | `Trip` | **`Payment Saga Orchestrator`**, `Notification`, `Stream Processing` | Высадка выполнена. **Единственное событие, запускающее денежную сагу** |
| `TripCancelled` | `Trip` | `Payment Saga Orchestrator`, `Notification` | Поездка прервана после подачи. Может требовать частичной оплаты |

`OrderMatched` — граница между двумя агрегатами. Ошибка в её обработке даёт «висящий» `Order` без соответствующего `Trip`; доля таких заказов вынесена в отдельную метрику (см. [monitoring.md](./monitoring.md)).

## Geography

| Событие | Издатель | Основные потребители | Смысл |
|---|---|---|---|
| `DriverLocationUpdated` | `Location Ingest` | `Stream Processing`, `Matching`, `Trip` | Координата водителя. Самое частое событие платформы: до 200 тыс./с на регион |
| `HotZoneDetected` | `Stream Processing` | `Surge`, `Driver State`, `Notification` | В `Geo Zone` избыток свободных водителей относительно спроса |

`DriverLocationUpdated` не покидает `Home Region` ни при каких условиях: это и объём, и персональные данные о перемещениях.

## Driver

| Событие | Издатель | Основные потребители | Смысл |
|---|---|---|---|
| `DriverStateChanged` | `Driver State` | `Matching`, `Stream Processing` | Смена начата или завершена, водитель занят или свободен, блокировка |
| `DriverVerified` | `Driver Profile` | `Driver State`, `Notification` | Документы проверены, водитель допущен к работе |

## Pricing

| Событие | Издатель | Основные потребители | Смысл |
|---|---|---|---|
| `FareQuoted` | `Fare` | `Order`, `Stream Processing` | Стоимость рассчитана и зафиксирована для заявки |
| `SurgeUpdated` | `Stream Processing` | `Surge`, `Fare`, `Notification` | Новый множитель для `Geo Zone`. Топик уплотняемый: важно последнее значение, не история |

## Billing

| Событие | Издатель | Основные потребители | Смысл |
|---|---|---|---|
| `PaymentAuthorized` | `Payment` | `Payment Saga Orchestrator`, `Stream Processing` | Сумма захолдирована у пассажира |
| `PaymentCaptured` | `Payment` | `Payment Saga Orchestrator`, `Ledger`, `Notification` | Средства списаны. **Pivot-точка саги: откат более невозможен** |
| `PaymentFailed` | `Payment` | `Payment Saga Orchestrator`, `Notification`, `Fraud Scoring` | Отказ провайдера или недостаток средств |
| `PayoutAccrued` | `Payout` | `Ledger`, `Stream Processing` | `Driver Earning` начислен водителю |
| `PayoutSettled` | `Payout` | `Ledger`, `Notification` | Перевод в банк подтверждён |

## Fraud

| Событие | Издатель | Основные потребители | Смысл |
|---|---|---|---|
| `FraudCheckCompleted` | `Fraud Scoring` | `Payment Saga Orchestrator`, `Order`, `Stream Processing` | Решение: `ALLOW`, `DENY` или `MANUAL_REVIEW`. Кэшируется по `trip_id`, повтор не меняет исход |

## Notification

| Событие | Издатель | Основные потребители | Смысл |
|---|---|---|---|
| `NotificationRequested` | `Notification` | `Push Gateway` | Требуется доставка уведомления |
| `NotificationDelivered` | `Push Gateway` | `Notification`, `Stream Processing` | Провайдер подтвердил доставку |

Оба события лежат в одном топике `notification.request.v1`: агрегат один — уведомление, и порядок «запрошено → доставлено» гарантирован партицией ([topics.md](./topics.md)).

## Tenant (глобальный контур)

| Событие | Издатель | Основные потребители | Смысл |
|---|---|---|---|
| `TenantProvisioned` | `Tenant Registry` | все контексты | Новый `Tenant` подключён, хранилища выделены |
| `MarketActivated` | `Tenant Registry` | `API Gateway`, `Config`, `Fare` | `Market` привязан к `Home Region` и открыт для обслуживания |

Единственная группа событий, которая реплицируется между всеми `Cloud Region`: частота изменений низкая, персональных данных нет.

## Поток событий типовой поездки

```
Passenger                Order        Matching      Trip         Saga         Payment      Payout
    │                      │             │           │             │             │            │
    ├─ создание заявки ───►│             │           │             │             │            │
    │                      ├─ OrderCreated ─────────►│             │             │            │
    │                      │             ├─ подбор ──┤             │             │            │
    │                      │◄─ OrderMatched ─────────┤             │             │            │
    │                      │             │           ├─ TripStarted│             │            │
    │                      │             │           │             │             │            │
    │                      │             │           ├─ TripCompleted ──────────►│            │
    │                      │             │           │             ├─ AUTHORIZE ►│            │
    │                      │             │           │             ├─ FRAUD_CHECK│            │
    │                      │             │           │             ├─ CAPTURE ──►│  ◄─ pivot  │
    │                      │             │           │             ├─ ACCRUE ────────────────►│
    │                      │             │           │             ├─ SETTLE ────────────────►│
```

Слева от `TripCompleted` — хореография: сервисы реагируют на события независимо. Справа — оркестрация: шаги выполняет `Payment Saga Orchestrator`. Обоснование границы — [ADR-0007](../docs/adr/0007-event-platform.md).
