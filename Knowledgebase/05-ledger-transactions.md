# Ledger Model and Transactions

## Ledger Architecture

The Daml ledger is an immutable, append-only log of transactions that maintains the state of all contracts.

```mermaid
graph TB
    subgraph "Ledger Structure"
        T1[Transaction 1]
        T2[Transaction 2]
        T3[Transaction 3]
        TN[Transaction N]
    end

    subgraph "Active Contract Set"
        ACS[Current Active Contracts]
    end

    subgraph "Archived Contracts"
        Archived[Historical Contracts]
    end

    T1 -->|appends to| T2
    T2 -->|appends to| T3
    T3 -->|appends to| TN

    TN -->|updates| ACS
    T1 -.->|creates/archives| Archived
    T2 -.->|creates/archives| Archived

    style T1 fill:#e1f5ff
    style T2 fill:#e1f5ff
    style T3 fill:#e1f5ff
    style TN fill:#e1f5ff
    style ACS fill:#e1ffe1
    style Archived fill:#f0f0f0
```

## Ledger Properties

### 1. Immutability
- Once written, transactions cannot be modified
- Complete audit trail maintained
- Historical state always recoverable

### 2. Append-Only
- Transactions added sequentially
- No deletion or modification of history
- Ensures consistency and integrity

### 3. Privacy-Preserving
- Each party sees only relevant contracts
- Visibility controlled by signatories and observers
- Divulgence for controlled information sharing

## Transaction Structure

```mermaid
classDiagram
    class Transaction {
        +Transaction ID
        +Submitter
        +Command ID
        +Actions[]
        +Timestamp
        +Offset
    }

    class Action {
        +Type
        +Contract Reference
        +Parties Involved
    }

    class CreateAction {
        +Template
        +Arguments
        +Signatories
        +Observers
        +Contract ID
    }

    class ExerciseAction {
        +Contract ID
        +Choice Name
        +Arguments
        +Controller
        +Result
    }

    class ArchiveAction {
        +Contract ID
        +Signatories
    }

    Transaction --> Action : contains
    Action <|-- CreateAction
    Action <|-- ExerciseAction
    Action <|-- ArchiveAction
```

## Transaction Execution

```mermaid
sequenceDiagram
    participant Client
    participant CommandService
    participant Ledger
    participant ACS
    participant TransactionStream

    Client->>CommandService: Submit command
    CommandService->>CommandService: Generate command ID
    CommandService->>Ledger: Validate command

    alt Command valid
        Ledger->>Ledger: Execute actions
        Ledger->>Ledger: Check authorization
        Ledger->>Ledger: Run assertions

        alt All checks pass
            Ledger->>ACS: Update Active Contract Set
            Ledger->>Ledger: Append to ledger
            Ledger->>TransactionStream: Emit transaction event
            TransactionStream->>Client: Notify success
            CommandService->>Client: Return transaction ID
        else Assertion fails
            Ledger->>Client: Failure: Assertion error
        end
    else Command invalid
        CommandService->>Client: Failure: Invalid command
    end

    alt Authorization fails
        Ledger->>Client: Failure: Authorization error
    end
```

## Active Contract Set (ACS)

The ACS represents the current state of the ledger - all contracts that have been created but not yet archived.

```mermaid
graph LR
    subgraph "Ledger History"
        Create1[Create Contract A]
        Create2[Create Contract B]
        Archive1[Archive Contract A]
        Create3[Create Contract C]
    end

    subgraph "Active Contract Set"
        ContractB[Contract B: Active]
        ContractC[Contract C: Active]
    end

    subgraph "Archived"
        ContractA[Contract A: Archived]
    end

    Create1 -->|adds to ACS| ContractB
    Create2 -->|adds to ACS| ContractB
    Archive1 -->|removes from ACS| ContractA
    Create3 -->|adds to ACS| ContractC

    style ContractB fill:#e1ffe1
    style ContractC fill:#e1ffe1
    style ContractA fill:#f0f0f0
```

### ACS Operations

**Query Active Contracts:**
- Retrieve all active contracts for a party
- Filter by template type
- Filter by contract key

**Subscribe to ACS Changes:**
- Real-time updates when contracts created/archived
- Party-specific views
- Transaction event streaming

## Transaction Atomicity

```mermaid
sequenceDiagram
    participant Party
    participant Transaction
    participant Contract1
    participant Contract2
    participant Ledger

    Party->>Transaction: Begin transaction

    Transaction->>Contract1: Create Contract 1
    Transaction->>Contract2: Exercise choice on Contract 2
    Transaction->>Contract2: Archive Contract 2
    Transaction->>Contract1: Exercise choice on Contract 1

    alt All actions succeed
        Transaction->>Ledger: Commit all actions
        Ledger->>Party: Success
        Note over Ledger: All changes applied atomically
    else Any action fails
        Transaction->>Party: Failure
        Note over Transaction: No changes applied<br/>Transaction rolled back
    end
```

### Atomicity Guarantees

- All actions in a transaction succeed or fail together
- No partial execution
- Maintains consistency across multiple contract operations

## Command Submission

```mermaid
graph TB
    Command[Command]

    subgraph "Command Types"
        Create[Create Command]
        Exercise[Exercise Command]
        ExerciseByKey[Exercise By Key Command]
        CreateAndExercise[Create And Exercise Command]
    end

    subgraph "Command Properties"
        CommandID[Command ID]
        Submitter[Submitter Party]
        WorkflowID[Workflow ID]
        Deduplication[Deduplication Window]
    end

    Command --> Create
    Command --> Exercise
    Command --> ExerciseByKey
    Command --> CreateAndExercise

    Command --> CommandID
    Command --> Submitter
    Command --> WorkflowID
    Command --> Deduplication

    style Create fill:#e1f5ff
    style Exercise fill:#ffe1f5
    style ExerciseByKey fill:#f5ffe1
    style CreateAndExercise fill:#ffe1e1
```

### Command Deduplication

Prevents duplicate submission of the same command:

- Command ID uniquely identifies commands
- Deduplication window defines time period
- Duplicate commands within window are rejected
- Ensures exactly-once execution

## Ledger API Services

```mermaid
graph TB
    LedgerAPI[Ledger API]

    subgraph "Command Services"
        CommandService[Command Service]
        CommandSubmission[Command Submission Service]
        CommandCompletion[Command Completion Service]
    end

    subgraph "Query Services"
        TransactionService[Transaction Service]
        ActiveContractService[Active Contract Service]
    end

    subgraph "Utility Services"
        PackageService[Package Service]
        TimeService[Time Service]
        PartyService[Party Management Service]
    end

    LedgerAPI --> CommandService
    LedgerAPI --> CommandSubmission
    LedgerAPI --> CommandCompletion
    LedgerAPI --> TransactionService
    LedgerAPI --> ActiveContractService
    LedgerAPI --> PackageService
    LedgerAPI --> TimeService
    LedgerAPI --> PartyService

    style CommandService fill:#e1f5ff
    style TransactionService fill:#ffe1e1
    style ActiveContractService fill:#e1ffe1
```

### CommandService
Submit and track commands.

### TransactionService
Stream transactions and events.

### ActiveContractService
Query current active contracts.

### PackageService
Manage Daml packages.

### PartyManagementService
Allocate and manage parties.

## Transaction Streaming

```mermaid
sequenceDiagram
    participant App
    participant TransactionService
    participant Ledger

    App->>TransactionService: Subscribe to transactions
    Note right of App: Filter by party/template

    loop On each transaction
        Ledger->>TransactionService: New transaction committed
        TransactionService->>TransactionService: Filter for subscriber
        TransactionService->>App: Stream transaction event
        App->>App: Process event
    end

    App->>TransactionService: Unsubscribe
```

### Streaming Features

- Real-time event delivery
- Party-specific filtering
- Template-specific filtering
- Historical replay from offset
- Continuous synchronization

## Failure Scenarios

### 1. Contract Not Found

```
Scenario: Exercise choice on archived contract
```

**Sequence:**
1. Contract created with ID `#1:0`
2. Party A archives contract via choice
3. Party B attempts to exercise choice on `#1:0`

**Error:** Contract not found in Active Contract Set

```mermaid
sequenceDiagram
    participant PartyA
    participant PartyB
    participant Ledger

    PartyA->>Ledger: Create contract #1:0
    PartyA->>Ledger: Archive contract #1:0
    PartyB->>Ledger: Exercise choice on #1:0
    Ledger->>PartyB: Error: Contract not active
```

### 2. Command Deduplication

```
Scenario: Duplicate command submission
```

**Sequence:**
1. Submit command with ID `cmd-123`
2. Command succeeds
3. Submit same command ID `cmd-123` within deduplication window

**Error:** Command already submitted

### 3. Transaction Conflict

```
Scenario: Concurrent modification
```

**Sequence:**
1. Party A and Party B both read contract state
2. Party A exercises choice (consuming)
3. Party B attempts to exercise choice on same contract

**Error:** Contract already consumed by concurrent transaction

```mermaid
sequenceDiagram
    participant PartyA
    participant PartyB
    participant Ledger

    PartyA->>Ledger: Read contract #1:0
    PartyB->>Ledger: Read contract #1:0

    PartyA->>Ledger: Exercise consuming choice
    Ledger->>Ledger: Archive contract #1:0

    PartyB->>Ledger: Exercise choice on #1:0
    Ledger->>PartyB: Error: Contract not active
```

### 4. Authorization Failure in Transaction

```
Scenario: Multi-action transaction with auth failure
```

**Sequence:**
1. Begin transaction
2. Create contract A (success)
3. Exercise choice requiring unauthorized party (fail)

**Error:** Authorization failure - entire transaction rolled back, contract A not created

```mermaid
sequenceDiagram
    participant Party
    participant Transaction
    participant Ledger

    Party->>Transaction: Begin
    Transaction->>Ledger: Create Contract A
    Transaction->>Ledger: Exercise unauthorized choice
    Ledger->>Transaction: Authorization error
    Transaction->>Party: Rollback - no changes applied
```

## Ledger Offset

Each transaction has a unique offset identifying its position in the ledger:

- Monotonically increasing
- Used for resuming streams
- Enables reproducible reads
- Provides ordering guarantees
