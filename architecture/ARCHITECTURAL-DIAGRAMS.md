# ARCHITECTURAL DIAGRAMS & TOPOLOGY

> **Authority:** Visual Reference Architecture for EricksonLopez Ecosystem  
> **Status:** CANONICAL DIAGRAM SET  

---

## 1. Global Ecosystem Package Tiers

```mermaid
graph TD
    classDef l0 fill:#1E293B,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC;
    classDef l1 fill:#0F172A,stroke:#818CF8,stroke-width:2px,color:#F8FAFC;
    classDef l2 fill:#1E1B4B,stroke:#C084FC,stroke-width:2px,color:#F8FAFC;
    classDef l3 fill:#14532D,stroke:#4ADE80,stroke-width:2px,color:#F8FAFC;
    classDef l4 fill:#701A75,stroke:#F472B6,stroke-width:2px,color:#F8FAFC;
    classDef l5 fill:#7C2D12,stroke:#FB923C,stroke-width:2px,color:#F8FAFC;

    subgraph Tier0 [Tier 0 — Foundation]
        Result[EricksonLopez.Result]:::l0
        Maybe[EricksonLopez.Result.Maybe]:::l0
        EventsContracts[EricksonLopez.Events.Contracts]:::l0
        DomainAbs[EricksonLopez.DomainPrimitives.Abstractions]:::l0
    end

    subgraph Tier1 [Tier 1 — Domain Core]
        SharedKernel[EricksonLopez.SharedKernel]:::l1
        Primitives[EricksonLopez.DomainPrimitives]:::l1
        ValueObjects[EricksonLopez.ValueObjects]:::l1
        Spec[EricksonLopez.Specification]:::l1
    end

    subgraph Tier2 [Tier 2 — Application Pipelines]
        Mediator[EricksonLopez.Mediator]:::l2
        Mapper[EricksonLopez.Mapper]:::l2
        Pagination[EricksonLopez.Pagination]:::l2
        Validation[EricksonLopez.Validation]:::l2
        Processes[EricksonLopez.Processes]:::l2
    end

    subgraph Tier3 [Tier 3 — Core Infrastructure]
        DapperExt[EricksonLopez.DapperExtensions]:::l3
        Tx[EricksonLopez.Transaction]:::l3
        Outbox[EricksonLopez.Outbox]:::l3
        Inbox[EricksonLopez.Inbox]:::l3
        OCC[EricksonLopez.Concurrency]:::l3
        Idemp[EricksonLopez.Idempotency]:::l3
        RLS[EricksonLopez.MultiTenancy.Dapper]:::l3
    end

    subgraph Tier4 [Tier 4 — Cross-Cutting & Distributed]
        Cache[EricksonLopez.Caching]:::l4
        DistLock[EricksonLopez.DistributedLock.PostgreSql]:::l4
        RateLimit[EricksonLopez.RateLimiting]:::l4
        Resilience[EricksonLopez.Resilience.Polly]:::l4
    end

    subgraph Tier5 [Tier 5 — Security & Hardware]
        Crypto[EricksonLopez.Security.Cryptography]:::l5
        XmlDSig[EricksonLopez.Security.Cryptography.XmlDSig]:::l5
        AntiXXE[EricksonLopez.Xml.Validation]:::l5
        SSRF[EricksonLopez.Security.Network]:::l5
        PrintEscPos[EricksonLopez.Printing.EscPos]:::l5
    end

    Tier0 --> Tier1
    Tier1 --> Tier2
    Tier2 --> Tier3
    Tier3 --> Tier4
    Tier4 --> Tier5
```

---

## 2. Request Lifecycle & Pipeline Execution

```mermaid
sequenceDiagram
    autonumber
    actor Client as HTTP Client
    participant Auth as Security Middleware
    participant Tenant as MultiTenancy (RLS)
    participant Rate as Rate Limiting
    participant Med as EricksonLopez.Mediator
    participant Val as Validation Pipeline
    participant Tx as Transaction Pipeline
    participant Handler as Command Handler
    participant DB as PostgreSQL (Dapper)
    participant Outbox as Outbox Table

    Client->>Auth: HTTP POST /api/v1/orders
    Auth->>Tenant: Authenticated User + TenantId
    Tenant->>Rate: Resolve Tenant Scope
    Rate->>Med: Pass through TokenBucket
    Med->>Val: Dispatch Command (Struct)
    Val->>Val: Validate Invariants (Result)
    alt Validation Failed
        Val-->>Client: 422 Unprocessable Entity (Result.Failure)
    end
    Val->>Tx: Begin Transaction & Inject RLS
    Tx->>DB: SET LOCAL app.current_tenant_id = '...'
    Tx->>Handler: ExecuteAsync(Command, CT)
    Handler->>DB: Dapper UNNEST Bulk / ExecuteOptimisticAsync
    Handler->>Outbox: Enlist OrderCreatedEvent into Outbox
    Handler-->>Tx: Return Result of OrderId (Success)
    Tx->>DB: COMMIT Transaction (Atomically with Outbox)
    Tx-->>Med: Return Result.Success
    Med-->>Client: 201 Created (OrderResponseDto)
```

---

## 3. Transactional Outbox & Idempotency Coordination

```mermaid
graph LR
    subgraph AtomicityBoundary["Database Transaction Scope"]
        Mutation[Business State Update]
        OutboxRecord[Insert Outbox Message]
        IdempRecord[Acquire Idempotency Lease]
    end

    Client["HTTP Client"] -->|"Idempotency-Key: abc"| IdempRecord
    IdempRecord -->|Lock Acquired| Mutation
    Mutation --> OutboxRecord
    OutboxRecord -->|COMMIT| DB[("PostgreSQL")]

    Worker[Background Dispatcher Sweeper] -.->|Read pending outbox| DB
    Worker -.->|"Publish to Network / Broker"| Broker["RabbitMQ / Kafka"]
    Worker -.->|Mark processed| DB
```

---

## 4. Multi-Tenant PostgreSQL RLS Isolation

```mermaid
flowchart TD
    Req[Incoming HTTP Request] --> Middleware[MultiTenancy Middleware]
    Middleware -->|"Extract Tenant Claim / Header"| Context[ITenantContext]
    Context --> ConnectionPool[Npgsql Connection Pool]
    ConnectionPool -->|Borrow Connection| Conn[Open DbConnection]
    Conn -->|MANDATORY INVARIANT| SetRLS["EXECUTE 'SET LOCAL app.current_tenant_id = ?' (is_local=true)"]
    SetRLS --> Query["Dapper Query: SELECT * FROM orders"]
    Query --> PostgresRLS["PostgreSQL Kernel: USING (tenant_id = current_setting('app.current_tenant_id')::uuid)"]
    PostgresRLS --> SafeData[Strictly Isolated Tenant Data]
```
