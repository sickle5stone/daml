# Templates and Contracts

## Template Structure

Templates define the blueprint for contracts on the Daml ledger.

### Basic Syntax

```daml
template TemplateName
  with
    field1 : Type1
    field2 : Type2
    party1 : Party
  where
    signatory party1
    observer party2

    choice ChoiceName : ReturnType
      with
        param : ParamType
      controller party1
      do
        -- choice logic
```

## Template Components

```mermaid
classDiagram
    class Template {
        +Fields (data)
        +Signatories
        +Observers
        +Choices
        +Preconditions
    }

    class Contract {
        +Template Reference
        +Field Values
        +Contract ID
        +Signatories
        +Observers
    }

    class Choice {
        +Parameters
        +Controller
        +Return Type
        +Consuming Flag
        +Logic (do block)
    }

    Template --> Contract : instantiates
    Template --> Choice : defines
    Contract --> Choice : exercises

    note for Template "Blueprint definition"
    note for Contract "Specific instance"
    note for Choice "State transformation"
```

### Fields
Define the data structure of the contract. Each field has a name and type.

```daml
template Token
  with
    admin : Party
    totalSupply : Int
    balances : Map Party Int
```

### Signatories
Parties required to authorize contract creation. All signatories must consent.

```daml
where
  signatory admin
  signatory issuer, holder  -- multiple signatories
```

### Observers
Parties who can view the contract without signing authority.

```daml
where
  signatory issuer
  observer holder
  observer regulator, auditor  -- multiple observers
```

## Contract Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created : Template instantiation<br/>(all signatories consent)
    Created --> Active : Added to ACS
    Active --> Active : Non-consuming choice
    Active --> Archived : Consuming choice
    Active --> Archived : Archive choice
    Archived --> [*]

    Created --> [*] : Validation failure

    note right of Created
        Signatories must authorize
        Preconditions must pass
    end note

    note right of Active
        Visible to signatories
        and observers
    end note

    note right of Archived
        No longer in ACS
        Immutable history
    end note
```

## Contract Creation Workflow

```mermaid
sequenceDiagram
    participant Party1
    participant Ledger
    participant Party2 as Signatory2
    participant ACS

    Party1->>Ledger: Submit create command
    Ledger->>Ledger: Validate template
    Ledger->>Ledger: Check preconditions

    alt All signatories authorized
        Ledger->>Party2: Request authorization
        Party2->>Ledger: Grant authorization
        Ledger->>ACS: Add to Active Contract Set
        Ledger->>Party1: Success (Contract ID)
        Ledger->>Party2: Notify (Contract visible)
    else Missing signatory authorization
        Ledger->>Party1: Failure: Missing authorization
    end

    alt Preconditions fail
        Ledger->>Party1: Failure: Assertion failed
    end
```

## Failure Scenarios

### 1. Missing Signatory Authorization

```daml
template Agreement
  with
    party1 : Party
    party2 : Party
  where
    signatory party1, party2
```

**Failure:** If only `party1` attempts to create the contract without `party2`'s authorization.

**Error:** Authorization failure - missing required signatory.

### 2. Precondition Assertion Failure

```daml
template TokenTransfer
  with
    from : Party
    to : Party
    amount : Int
    balance : Int
  where
    signatory from

    choice Transfer : ContractId TokenTransfer
      controller from
      do
        assert (balance >= amount)  -- Precondition
        create this with balance = balance - amount
```

**Failure:** If `amount > balance`.

**Error:** Assertion failed - insufficient balance.

### 3. Invalid Field Values

```daml
template Token
  with
    supply : Int
  where
    signatory issuer

    ensure supply > 0  -- Precondition on creation
```

**Failure:** Attempting to create with `supply = 0` or negative.

**Error:** Ensure clause failed.

## Built-in Archive Choice

Every template automatically has an `Archive` choice:

```daml
choice Archive : ()
  controller signatories
  do
    return ()
```

This consuming choice removes the contract from the Active Contract Set.

## Template Preconditions

Use `ensure` to enforce invariants on contract creation:

```daml
template Loan
  with
    principal : Decimal
    interestRate : Decimal
  where
    signatory lender
    observer borrower

    ensure principal > 0.0
    ensure interestRate >= 0.0
    ensure interestRate <= 1.0
```

## Contract Keys

Templates can define keys for unique lookup:

```daml
template Account
  with
    owner : Party
    accountId : Text
  where
    signatory owner

    key (owner, accountId) : (Party, Text)
    maintainer key._1
```

Contract keys enable:
- Unique identification
- Direct lookup without contract ID
- Prevention of duplicate contracts
