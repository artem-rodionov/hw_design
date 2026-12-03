# ДЗ 2 (LC/HC)

## Описание проекта

Учебный проект на golang - система электронной коммерции. Ниже представлена схема модуля loms. Это микросервис, который занимается учетом товаров, учетом склада, а также заказами. Для читаемости схемы из графа исключены инфраструктурная точка сборки (cmd/app, internal/app, config, migrations) и сгенерированные пакеты внутри репозиториев.

## Граф зависимостей

```mermaid
flowchart TD
    subgraph Controllers [Delivery / Controllers]
        ctrl_order[controller/order]
        ctrl_prod[controller/product]
        ctrl_stocks[controller/stocks]
        ctrl_conv[controller/converter]
    end

    subgraph UseCases [Business Logic / UseCases]
        uc_order[usecase/order]
        uc_prod[usecase/product]
        uc_stocks[usecase/stocks]
        outbox_worker[internal/outbox]
    end

    subgraph Adapters [Adapters & Repositories]
        ad_billing[adapter/billing/grpc]
        ad_kafka[adapter/notifier/kafka]
        repo_order[repository/order]
        repo_prod[repository/product]
        repo_stocks[repository/stocks]
        repo_outbox[repository/outbox]
        transactor[repository/transactor]
    end

    subgraph Core [Core & Contracts]
        entity[internal/entity]
        proto_loms[pkg/loms/v1]
        proto_prod[pkg/product/v1]
        proto_stocks[pkg/stocks/v1]
        proto_billing[pkg/billing/v1]
        proto_notif[pkg/notifier/v1]
    end

    %% Связи контроллеров
    ctrl_order --> ctrl_conv & entity & proto_loms
    ctrl_prod --> ctrl_conv & entity & proto_prod
    ctrl_stocks --> ctrl_conv & entity & proto_stocks
    ctrl_conv --> entity & proto_billing & proto_loms & proto_prod & proto_notif

    %% Связи бизнес-логики
    uc_order --> entity & repo_outbox
    uc_prod --> entity
    uc_stocks --> entity
    outbox_worker --> repo_outbox

    %% Связи адаптеров и БД
    ad_billing --> ctrl_conv & entity & proto_billing
    ad_kafka --> entity
    repo_order --> entity & transactor
    repo_prod --> entity & transactor
    repo_stocks --> entity & transactor
    repo_outbox --> transactor


```

## Метрики по графу

| Модуль                 | Входящие связи | Исходящие связи | Нестабильность |                                      Вывод |
| :--------------------- | :------------: | :-------------: | :------------: | -----------------------------------------: |
| internal/entity        |       12       |        0        |      0.00      |               Ок: стабильное доменное ядро |
| repository/transactor  |       4        |        0        |      0.00      |       Ок: стабильная абстракция транзакций |
| pkg/loms/v1            |       2        |        0        |      0.00      |            Ок: стабильный внешний контракт |
| pkg/product/v1         |       2        |        0        |      0.00      |            Ок: стабильный внешний контракт |
| pkg/billing/v1         |       2        |        0        |      0.00      |            Ок: стабильный внешний контракт |
| pkg/stocks/v1          |       1        |        0        |      0.00      |            Ок: стабильный внешний контракт |
| pkg/notifier/v1        |       1        |        0        |      0.00      |            Ок: стабильный внешний контракт |
| repository/outbox      |       2        |        1        |      0.33      |    Ок, но напрямую импортируется в usecase |
| controller/converter   |       4        |        5        |      0.56      |    Не ок: низкое зацепление (Low Cohesion) |
| usecase/product        |       0       |        1        |      1.00      |            Ок: изолированная бизнес-логика |
| usecase/stocks         |       0       |        1        |      1.00      |            Ок: изолированная бизнес-логика |
| internal/outbox        |       0       |        1        |      1.00      |         Ок: фоновый воркер с узкой задачей |
| adapter/notifier/kafka |       0       |        1        |      1.00      |           Ок: изолированный продюсер Kafka |
| usecase/order          |       0       |        2        |      1.00      |   Не ок: утечка repository/outbox в логику |
| repository/order       |       0       |        2        |      1.00      |          Ок: чистая реализация репозитория |
| repository/product     |       0       |        2        |      1.00      |          Ок: чистая реализация репозитория |
| repository/stocks      |       0       |        2        |      1.00      |          Ок: чистая реализация репозитория |
| controller/order       |       0       |        3        |      1.00      |          Ок: стандартный транспортный слой |
| controller/product     |       0       |        3        |      1.00      |          Ок: стандартный транспортный слой |
| controller/stocks      |       0       |        3        |      1.00      |          Ок: стандартный транспортный слой |
| adapter/billing/grpc   |       0       |        3        |      1.00      | Не ок: зависимость от controller/converter |

## Выводы

### 1. У кого все ок (Low Coupling + High Cohesion)
* **`internal/entity` и `repository/transactor`:** нестабильность $I = 0.00$, не зависят от внешних слоев и фреймворков. Высокое число входящих связей ($C_a = 12$ у `entity`) здесь оправдано — на ядро должно опираться все приложение.
* **`usecase/product`, `usecase/stocks` и репозитории (`repository/*`):** каждый пакет решает одну узкую бизнес- или инфраструктурную задачу и имеет минимальное число исходящих связей ($C_e = 1..2$).

### 2. Кто слабо зацеплен (Low Cohesion)
* **`controller/converter`:** в одном пакете собраны функции маппинга для разных, не связанных между собой доменов (заказы, товары, биллинг, нотификации). С точки зрения связности компонентов внутри пакета  они не используют общие данные. **Не ок:** лучше разбить конвертеры по соответствующим пакетам (`controller/order`, `controller/product`, `adapter/billing/grpc`).

### 3. Кто сильно связан (High Coupling)
* **`controller/converter` ($C_a = 4, C_e = 5, I = 0.56$):** компонент находится в «зоне боли» — от него зависит много модулей, и сам он зависит от 5 пакетов. Любое изменение внешнего proto-контракта затрагивает весь транспортный слой.
* **Зависимость `adapter/billing/grpc` $\rightarrow$ `controller/converter`:** исходящий адаптер тянет код из слоя входящих контроллеров ради переиспользования мапперов. **Не ок:** нарушается изоляция адаптеров.
* **Зависимость `usecase/order` $\rightarrow$ `repository/outbox`:** бизнес-логика напрямую импортирует пакет конкретного репозитория вместо работы через свой интерфейс. **Не ок:** нарушается принцип инверсии зависимостей (DI).
