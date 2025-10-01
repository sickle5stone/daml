# Choices and Contract Transformations

## Choice Fundamentals

Choices are methods that transform contracts. They represent authorized state transitions on the ledger.

### Basic Choice Syntax

```daml
choice ChoiceName : ReturnType
  with
    param1 : Type1
    param2 : Type2
  controller controllingParty
  do
    -- choice logic
    create NewContract with ...
```

## Choice Types

```mermaid
graph TB
    Choice[Choice]
    Consuming[Consuming Choice]
    NonConsuming[Non-Consuming Choice]

    Choice --> Consuming
    Choice --> NonConsuming

    Consuming -->|archives original| Archived[Contract Archived]
    NonConsuming -->|keeps original| Active[Contract Remains Active]

    Archived --> NewContract[May create new contracts]
    Active --> SideEffects[May create additional contracts]

    style Consuming fill:#ffe1e1
    style NonConsuming fill:#e1ffe1
```

### Consuming Choices (Default)

Archives the contract when exercised.

```daml
choice Transfer : ContractId Token
  with
    newOwner : Party
  controller owner
  do
    create this with owner = newOwner
```

### Non-Consuming Choices

Keeps the original contract active.

```daml
nonconsuming choice GetBalance : Int
  controller owner
  do
    return balance

nonconsuming choice Mint : ContractId Token
  with
    amount : Int
  controller issuer
  do
    create this with totalSupply = totalSupply + amount
```

## Choice Components

```mermaid
classDiagram
    class Choice {
        +Name
        +Parameters (with)
        +Controller(s)
        +Return Type
        +Consuming Flag
        +Authorization Logic
        +Transformation Logic
    }

    class Controller {
        +Party
        +Authorization
    }

    class Parameters {
        +Field Values
        +Input Data
    }

    class Logic {
        +Assertions
        +Contract Creation
        +Contract Archival
        +Return Value
    }

    Choice --> Controller : requires
    Choice --> Parameters : accepts
    Choice --> Logic : executes
```

## Choice Execution Flow

```mermaid
sequenceDiagram
    participant Controller
    participant Ledger
    participant Contract
    participant ACS

    Controller->>Ledger: Submit exercise command
    Ledger->>Contract: Locate contract by ID
    Ledger->>Ledger: Verify controller authorization

    alt Controller authorized
        Ledger->>Contract: Execute choice logic
        Contract->>Contract: Run assertions

        alt Assertions pass
            Contract->>Contract: Execute transformations

            alt Consuming choice
                Contract->>ACS: Archive original contract
            end

            Contract->>ACS: Create new contracts (if any)
            Contract->>Controller: Return result
            Ledger->>Controller: Success
        else Assertion fails
            Ledger->>Controller: Failure: Assertion error
        end
    else Controller not authorized
        Ledger->>Controller: Failure: Authorization error
    end

    alt Contract not found
        Ledger->>Controller: Failure: Contract not in ACS
    end
```

## Dual Purpose of Choices

### 1. Choices as Methods

Transform contract data:

```daml
template Counter
  with
    owner : Party
    value : Int
  where
    signatory owner

    choice Increment : ContractId Counter
      controller owner
      do
        create this with value = value + 1

    choice Decrement : ContractId Counter
      controller owner
      do
        assert (value > 0)
        create this with value = value - 1
```

### 2. Choices as Delegation

Enable multi-party workflows:

```daml
template Proposal
  with
    proposer : Party
    accepter : Party
    terms : Text
  where
    signatory proposer
    observer accepter

    choice Accept : ContractId Agreement
      controller accepter
      do
        create Agreement with
          party1 = proposer
          party2 = accepter
          terms = terms

    choice Reject : ()
      controller accepter
      do
        return ()
```

## Authorization Patterns

```mermaid
graph TB
    subgraph "Single Controller"
        SC[Choice] -->|controller| P1[Party 1]
    end

    subgraph "Multiple Controllers (Conjunctive)"
        MC[Choice] -->|controller| P2[Party 2]
        MC -->|controller| P3[Party 3]
        P2 -.->|both must authorize| Auth1[Authorization]
        P3 -.->|both must authorize| Auth1
    end

    subgraph "Dynamic Controller"
        DC[Choice] -->|controller based on field| PD[Party from contract field]
    end

    style SC fill:#e1f5ff
    style MC fill:#ffe1f5
    style DC fill:#f5ffe1
```

### Single Controller

```daml
choice UpdateValue : ContractId Data
  with
    newValue : Int
  controller owner
  do
    create this with value = newValue
```

### Multiple Controllers

```daml
choice Approve : ContractId Approved
  controller party1, party2  -- Both must authorize
  do
    create Approved with ...
```

### Dynamic Controller

```daml
choice Execute : ()
  controller executor  -- Field from contract
  do
    -- logic
```

## Composing Choices

### Sequential Composition

```daml
choice MultiStep : (ContractId Step2, ContractId Step3)
  controller owner
  do
    step2 <- create Step2 with ...
    step3 <- exercise step2 Process with ...
    return (step2, step3)
```

### Delegation Chain

```mermaid
sequenceDiagram
    participant Party1
    participant Contract1
    participant Contract2
    participant Party2

    Party1->>Contract1: Exercise Delegate
    Contract1->>Contract2: Exercise Accept
    Contract2->>Party2: Transfer control
    Party2->>Contract2: Exercise Action
    Contract2->>Party1: Complete workflow
```

## Failure Scenarios

### 1. Controller Authorization Failure

```daml
template Asset
  with
    owner : Party
    value : Int
  where
    signatory owner

    choice Transfer : ContractId Asset
      with
        newOwner : Party
      controller owner  -- Only owner can transfer
      do
        create this with owner = newOwner
```

**Failure:** Party other than `owner` attempts to exercise `Transfer`.

**Error:** Authorization failure - party is not a controller.

### 2. Assertion Failure in Choice

```daml
choice Withdraw : ContractId Account
  with
    amount : Decimal
  controller holder
  do
    assert (balance >= amount)  -- May fail
    create this with balance = balance - amount
```

**Failure:** `amount > balance`.

**Error:** Assertion failed - insufficient funds.

### 3. Contract Already Archived

```daml
-- Party1 exercises consuming choice
exercise contractId Transfer with ...

-- Party2 tries to exercise on same contract
exercise contractId UpdateValue with ...
```

**Failure:** Second exercise attempts to use archived contract.

**Error:** Contract not found in Active Contract Set.

### 4. Missing Required Signatories in Created Contracts

```daml
choice CreateAgreement : ContractId Agreement
  controller proposer
  do
    create Agreement with
      party1 = proposer
      party2 = counterparty
      -- signatories: party1, party2
```

**Failure:** `proposer` can create but `counterparty` hasn't authorized.

**Error:** Missing required signatory authorization for created contract.

## Return Types

Choices can return various types:

```daml
-- Return new contract ID
choice Create : ContractId NewContract

-- Return unit (no meaningful return)
choice Archive : ()

-- Return data value
choice Calculate : Decimal

-- Return tuple
choice Split : (ContractId Part1, ContractId Part2)

-- Return optional
choice TryFind : Optional (ContractId Result)
```

## Pre-choice Validation

```daml
choice ValidatedTransfer : ContractId Token
  with
    to : Party
    amount : Int
  controller from
  do
    -- Multiple assertions
    assert (amount > 0)
    assert (amount <= balance)
    assert (to /= from)

    -- Transformation
    create this with
      balance = balance - amount
```
