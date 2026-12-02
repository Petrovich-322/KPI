```mermaid
sequenceDiagram
    actor User as Адміністратор/менеджер
    participant Client as Клієнт
    participant System as Система
    database DB as БД

    User->>+Client: 1.createSupply(data)
    Client->>+System: 2.createSupply(data, userRole)
    System->>System: 3.check(userRole)
    System->>+DB: 4.find(location, supplier, worker)
    DB-->>-System: 5.data (location, supplier, worker)
    System->>System: 6.check(workerActive)

    loop
        System->>+DB: 7.check(product)
        DB-->>-System: 8.product finded
    end

    System->>System: 9.check(price, qunatity)
    System->>System: 10.create(finalSupplyData)
    System->>+DB: 11.Save supply(finalSupplyData)
    DB-->>-System: 12.supplyId
    System->>System: 13.notify responssble worker
    System-->>-Client: 14.supplyId
    Client-->>-User: 15.Show supply(supplyId)
