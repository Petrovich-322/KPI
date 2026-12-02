```mermaid
sequenceDiagram
    actor User as Адміністратор/менеджер
    participant Client as Клієнт
    participant System as Система
    participant DB as БД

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

```


```mermaid
sequenceDiagram
    actor User as Користувач
    participant Client as Клієнт
    participant System as Система

    User->>+Client: 1.createSupply(data)
    loop
        Client->>+System: 2.createSupply(data)
        alt no active session
            System-->>Client: 3. auth required
            Client-->>User: 4. show auth page
        else founded active session
            System-->>-Client: 5. continue creating supply
        end
    end
    Client-->>-User: 6. show created supply

```


```mermaid
sequenceDiagram
    actor User as Користувач
    participant Client as Клієнт
    participant System as Система

    User->>+Client: 1.createSupply(data)
    Client->>+System: 2.createSupply(data)
    System->>System: 3.check(userRole)

    alt not admin/manager role
        System-->>Client: 4. inappropriate role
        Client-->>User: 5. show access denied
    else possible role
        System-->>-Client: 6. continue creating supply
        Client-->>-User: 7. show created supply
    end

```


```mermaid
sequenceDiagram
    actor User as Адміністратор/менеджер
    participant Client as Клієнт
    participant System as Система
    participant DB as БД

    User->>+Client: 1.createSupply(data)
    Client->>+System: 2.createSupply(data, userRole)

    loop for every data line
        System->>+DB: 3. is exists, is active
        DB-->>-System: 4. exists/not, valid/not
    end

    alt invalid data
        System-->>Client: 5. validationErrors
        Client-->>User: 6. show ValidationErrors
    else valid data
        System->>+DB: 7.createSupply
        DB-->>-System: 8.supplyId
        System-->>-Client: 14.supplyId
        Client-->>-User: 15.Show supply(supplyId)
    end

```


```mermaid 
sequenceDiagram
    actor User as "Користувач (менеджер, працівник, адмін)"
    participant Client as Клієнт
    participant System as Система
    participant DB as БД

    User->>+Client: 1.createSupply(data)
    Client->>+System: 2.createSupply(data, userRole)
    System->>+DB: 3. validating/savingSupply
    DB-->>-System: 4. supplyId
    System->>System: 5.notify responssble worker

    alt user client inaccessible
        System-->>Client: 6. notification try
        Client->>System: 7. no answer
        System->>System: 8.await client access response
        Client->>System: 9. access available
    else user client accessible
        System-->>Client: 10. notification try
        Client-->>+User: 11. user notification
        User->>-Client: 12. user confirmation
        Client->>System: 13. client confirmation
    end

    deactivate System
    deactivate Client
```


```mermaid
sequenceDiagram
    actor User as Менеджер/адмін
    participant Client as Клієнт
    participant Storage as Локальне сховище

    User->>+Client: 1.createSupplyDraft(data)
    Client->>Client: 2.check(localDraftLimit)

    alt no overlimit
        Client->>+Storage: 3.saveSupplyDraft(data)
        Storage-->>-Client: 4. supplyId
        Client-->>User: 5. showSupplyDraft(supplyId)
    else overlimit
        Client-->>-User: 6. showDraftLimitWarming
    end
```