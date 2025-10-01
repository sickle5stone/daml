# Daml Application Architecture

## Overall Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        UI[User Interface]
        Client[Client Application]
    end

    subgraph "API Layer"
        LedgerAPI[Ledger API]
        CommandService[Command Service]
        TransactionService[Transaction Service]
        ACSService[Active Contract Service]
    end

    subgraph "Ledger Layer"
        Ledger[Daml Ledger]
        ACS[Active Contract Set]
        History[Transaction History]
    end

    subgraph "Smart Contract Layer"
        Templates[Contract Templates]
        Choices[Choice Logic]
        Validation[Validation Rules]
    end

    UI <-->|gRPC/JSON API| Client
    Client <-->|Submit Commands| LedgerAPI
    Client <-->|Query/Subscribe| LedgerAPI

    LedgerAPI --> CommandService
    LedgerAPI --> TransactionService
    LedgerAPI --> ACSService

    CommandService -->|Execute| Templates
    Templates -->|Uses| Choices
    Choices -->|Enforces| Validation

    CommandService -->|Updates| Ledger
    Ledger -->|Maintains| ACS
    Ledger -->|Appends| History

    TransactionService -->|Streams from| History
    ACSService -->|Queries| ACS

    style UI fill:#e1f5ff
    style Templates fill:#ffe1e1
    style Ledger fill:#e1ffe1
```

## Component Overview

### Client Applications

Applications that interact with the Daml ledger through the Ledger API.

**Responsibilities:**
- Submit commands to create/exercise contracts
- Query active contracts
- Subscribe to transaction streams
- Present data to users
- Implement business logic outside the ledger

### Ledger API

The interface between client applications and the Daml ledger.

**Key Services:**
- **CommandService**: Submit and track commands
- **TransactionService**: Stream transactions and events
- **ActiveContractService**: Query current state
- **PackageService**: Manage Daml packages
- **PartyManagementService**: Allocate parties

### Daml Ledger

The core distributed ledger maintaining contract state.

**Properties:**
- Immutable transaction log
- Privacy-preserving
- Multi-party consensus
- Atomicity guarantees

### Smart Contracts

Daml templates defining contract logic and transformations.

**Components:**
- Template definitions
- Choice implementations
- Authorization rules
- Validation logic

## Command Flow

```mermaid
sequenceDiagram
    participant Client
    participant CommandService
    participant Ledger
    participant ACS
    participant TransactionService

    Client->>CommandService: Submit command
    Note right of Client: Command ID: cmd-123<br/>Submitter: Alice

    CommandService->>CommandService: Validate command structure
    CommandService->>Ledger: Execute command

    Ledger->>Ledger: Load contract template
    Ledger->>Ledger: Check authorization
    Ledger->>Ledger: Execute choice logic
    Ledger->>Ledger: Validate assertions

    alt Command succeeds
        Ledger->>ACS: Update Active Contract Set
        Ledger->>Ledger: Append transaction to ledger
        Ledger->>TransactionService: Emit transaction event
        TransactionService->>Client: Stream transaction
        CommandService->>Client: Return success + transaction ID
    else Command fails
        Ledger->>CommandService: Return error
        CommandService->>Client: Return failure + error details
        Note over ACS: No changes to ACS
    end
```

## Query Flow

```mermaid
sequenceDiagram
    participant Client
    participant ACSService
    participant ACS
    participant Privacy

    Client->>ACSService: Query contracts
    Note right of Client: Party: Alice<br/>Template: Token

    ACSService->>Privacy: Check party authorization
    Privacy->>ACSService: Authorized

    ACSService->>ACS: Filter contracts
    Note right of ACS: Where Alice is<br/>signatory or observer

    ACS->>ACSService: Return matching contracts
    ACSService->>Client: Stream contract data

    alt Party not authorized
        Privacy->>ACSService: Unauthorized
        ACSService->>Client: Return empty result set
    end
```

## Event Streaming

```mermaid
sequenceDiagram
    participant Client
    participant TransactionService
    participant Ledger
    participant Filter

    Client->>TransactionService: Subscribe to transactions
    Note right of Client: Party: Alice<br/>Template: Token<br/>Begin offset: 0

    TransactionService->>Filter: Apply party/template filters

    loop On each transaction
        Ledger->>TransactionService: New transaction committed
        TransactionService->>Filter: Filter transaction

        alt Transaction matches filters
            Filter->>TransactionService: Include transaction
            TransactionService->>Client: Stream transaction event
            Client->>Client: Process event
        else Transaction doesn't match
            Filter->>TransactionService: Exclude transaction
            Note over Client: No event sent
        end
    end

    Client->>TransactionService: Unsubscribe
```

## Multi-Party Application Pattern

```mermaid
graph TB
    subgraph "Party A Infrastructure"
        ClientA[Client A]
        AppA[Application Logic A]
    end

    subgraph "Party B Infrastructure"
        ClientB[Client B]
        AppB[Application Logic B]
    end

    subgraph "Shared Ledger"
        LedgerAPI[Ledger API]
        Ledger[Distributed Ledger]
        Contracts[Shared Contracts]
    end

    ClientA <--> AppA
    ClientB <--> AppB

    AppA <-->|Submit/Query| LedgerAPI
    AppB <-->|Submit/Query| LedgerAPI

    LedgerAPI <--> Ledger
    Ledger <--> Contracts

    Contracts -.->|Visible to A| AppA
    Contracts -.->|Visible to B| AppB

    style ClientA fill:#e1f5ff
    style ClientB fill:#ffe1e1
    style Ledger fill:#e1ffe1
```

### Privacy in Multi-Party Applications

Each party sees only contracts where they are:
- Signatory
- Observer
- Contracts divulged to them

```mermaid
graph TB
    Contract1[Contract 1]
    Contract2[Contract 2]
    Contract3[Contract 3]

    PartyA[Party A View]
    PartyB[Party B View]
    PartyC[Party C View]

    Contract1 -->|signatory A, B| PartyA
    Contract1 -->|signatory A, B| PartyB

    Contract2 -->|signatory B, observer C| PartyB
    Contract2 -->|signatory B, observer C| PartyC

    Contract3 -->|signatory A| PartyA

    style PartyA fill:#e1f5ff
    style PartyB fill:#ffe1e1
    style PartyC fill:#f5ffe1
```

## Application Deployment

```mermaid
graph TB
    subgraph "Development"
        Dev[Developer]
        DamlCode[Daml Source Code]
        Compiler[Daml Compiler]
        DAR[DAR Package]
    end

    subgraph "Deployment"
        Upload[Upload to Ledger]
        ParticipantNode[Participant Node]
        Ledger[Ledger]
    end

    subgraph "Runtime"
        ClientApp[Client Applications]
        API[Ledger API]
    end

    Dev -->|writes| DamlCode
    DamlCode -->|compiles| Compiler
    Compiler -->|generates| DAR

    DAR -->|uploads| Upload
    Upload -->|deploys to| ParticipantNode
    ParticipantNode -->|connects to| Ledger

    ClientApp -->|interacts via| API
    API -->|accesses| ParticipantNode

    style DAR fill:#e1f5ff
    style Ledger fill:#e1ffe1
```

## Participant Node Architecture

```mermaid
graph TB
    subgraph "Participant Node"
        API[Ledger API]
        Engine[Daml Engine]
        PackageStore[Package Store]
        IndexDB[Index Database]
    end

    subgraph "Sync Layer"
        SyncService[Synchronization Service]
        Domain[Sync Domain]
    end

    Client[Client Application]
    Ledger[Distributed Ledger]

    Client <-->|gRPC| API
    API <--> Engine
    Engine <--> PackageStore
    Engine <--> IndexDB

    Engine <--> SyncService
    SyncService <--> Domain
    Domain <--> Ledger

    style Engine fill:#e1f5ff
    style Domain fill:#ffe1e1
```

### Participant Node Components

**Ledger API:** Client-facing interface (gRPC)

**Daml Engine:** Executes contract logic and validates transactions

**Package Store:** Stores compiled Daml packages (DAR files)

**Index Database:** Local database for ACS and transaction history

**Synchronization Service:** Manages communication with sync domains

## Data Flow in Distributed Network

```mermaid
sequenceDiagram
    participant ClientA as Client A
    participant NodeA as Participant Node A
    participant Domain as Sync Domain
    participant NodeB as Participant Node B
    participant ClientB as Client B

    ClientA->>NodeA: Submit command
    NodeA->>NodeA: Execute locally
    NodeA->>Domain: Submit transaction
    Domain->>Domain: Validate and sequence
    Domain->>NodeA: Confirm transaction
    Domain->>NodeB: Broadcast transaction
    NodeA->>ClientA: Return success
    NodeB->>NodeB: Apply transaction
    NodeB->>ClientB: Stream transaction event
```

## Synchronization Domains

Sync domains coordinate transaction ordering and validation across participants.

```mermaid
graph TB
    subgraph "Sync Domain"
        Sequencer[Sequencer]
        Mediator[Mediator]
        Topology[Topology Manager]
    end

    subgraph "Participants"
        P1[Participant 1]
        P2[Participant 2]
        P3[Participant 3]
    end

    P1 <-->|Submit| Sequencer
    P2 <-->|Submit| Sequencer
    P3 <-->|Submit| Sequencer

    Sequencer -->|Order| Mediator
    Mediator -->|Validate| Topology
    Topology -->|Authorize| Mediator

    Mediator -->|Confirm| P1
    Mediator -->|Confirm| P2
    Mediator -->|Confirm| P3

    style Sequencer fill:#e1f5ff
    style Mediator fill:#ffe1e1
    style Topology fill:#f5ffe1
```

### Sync Domain Components

**Sequencer:** Orders transactions and broadcasts to participants

**Mediator:** Validates transactions and checks authorization

**Topology Manager:** Manages participant identities and permissions

## Failure Scenarios

### 1. Network Partition

```mermaid
sequenceDiagram
    participant ClientA
    participant NodeA
    participant Domain
    participant NodeB

    ClientA->>NodeA: Submit command
    NodeA->>Domain: Submit transaction
    Note over Domain: Network partition occurs

    Domain--xNodeB: Cannot reach NodeB
    Domain->>NodeA: Transaction pending
    NodeA->>ClientA: Timeout error

    Note over Domain: Network restored
    Domain->>NodeB: Catch up transactions
    NodeB->>NodeB: Apply pending transactions
```

### 2. Command Rejection

```mermaid
sequenceDiagram
    participant Client
    participant Node
    participant Engine

    Client->>Node: Submit invalid command
    Node->>Engine: Validate command
    Engine->>Engine: Check authorization

    alt Authorization fails
        Engine->>Node: Rejection: Unauthorized
        Node->>Client: Error: Party not authorized
    else Assertion fails
        Engine->>Engine: Execute logic
        Engine->>Node: Rejection: Assertion failed
        Node->>Client: Error: Precondition not met
    else Contract not found
        Engine->>Node: Rejection: Contract inactive
        Node->>Client: Error: Contract not in ACS
    end
```

### 3. Concurrent Modification

```mermaid
sequenceDiagram
    participant ClientA
    participant ClientB
    participant Domain
    participant Contract

    ClientA->>Domain: Exercise consuming choice on Contract
    ClientB->>Domain: Exercise choice on same Contract

    Domain->>Contract: Process ClientA's command
    Contract->>Contract: Archive contract
    Domain->>ClientA: Success

    Domain->>Contract: Process ClientB's command
    Contract->>Domain: Error: Contract not active
    Domain->>ClientB: Failure: Contract already consumed
```

### 4. Package Version Mismatch

```mermaid
graph TB
    NodeA[Participant A<br/>Package v1.0]
    NodeB[Participant B<br/>Package v2.0]
    Domain[Sync Domain]

    NodeA -->|Submit command<br/>using v1.0| Domain
    NodeB -.->|Cannot interpret<br/>v1.0 command| Domain

    Domain -.->|Version mismatch| NodeA
    Domain -.->|Version mismatch| NodeB

    style NodeA fill:#ffe1e1
    style NodeB fill:#ffe1e1
```

**Resolution:** All participants must upgrade to compatible package versions.

## Best Practices

1. **Stateless Clients:** Keep client applications stateless; rely on ledger for state
2. **Event Sourcing:** Use transaction streams to build local projections
3. **Idempotency:** Use command IDs for deduplication
4. **Error Handling:** Implement retry logic with exponential backoff
5. **Monitoring:** Track command submission rates and latencies
6. **Privacy Design:** Carefully design observer relationships
7. **Package Management:** Version Daml packages carefully
8. **Testing:** Test multi-party workflows in scripts before deployment
