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
