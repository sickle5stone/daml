# Daml Core Concepts

## What is Daml?

Daml is a smart contract programming language designed for building multi-party applications. It provides a secure and precise way to model complex business workflows and collaborative interactions across multiple parties.

## Key Characteristics

### 1. Multi-Party Applications
- Handles interactions between different parties
- Supports complex workflows with clear authorization and contract rules
- Particularly suited for financial services, supply chain, and collaborative business processes

### 2. Contract-Centric Model
- Uses templates as the primary unit of application logic
- Contracts define relationships, permissions, and possible transformations
- Emphasizes immutability and precise contract definitions

### 3. Functional Programming Approach
- Built with functional programming principles
- Type-safe contract interactions
- Strong type system with pattern matching
- Standard library with robust type handling

## Core Components Architecture

```mermaid
graph TB
    subgraph "Daml Application Layer"
        Template[Contract Template]
        Contract[Contract Instance]
        Choice[Choices]
    end

    subgraph "Authorization Layer"
        Party[Parties]
        Signatory[Signatories]
        Observer[Observers]
        Controller[Controllers]
    end

    subgraph "Ledger Layer"
        ACS[Active Contract Set]
        Transaction[Transactions]
        Ledger[Immutable Ledger]
    end

    Template -->|instantiated as| Contract
    Contract -->|transformed by| Choice
    Choice -->|creates| Transaction
    Transaction -->|updates| ACS
    Transaction -->|appended to| Ledger

    Party -->|acts as| Signatory
    Party -->|acts as| Observer
    Party -->|acts as| Controller

    Signatory -->|authorizes| Contract
    Controller -->|exercises| Choice
    Observer -->|views| Contract

    style Template fill:#e1f5ff
    style Contract fill:#fff4e1
    style Choice fill:#ffe1f5
    style Ledger fill:#e1ffe1
```

## Glossary of Key Terms

### Contract Template
A blueprint for creating contracts in Daml. Defines the structure, initial parameters, and possible transformations of a contract.

**Structure:**
```daml
template TemplateName
  with
    field1 : Type1
    field2 : Type2
  where
    signatory party1
    observer party2
```

### Contract
An instance of a template with specific data. Represents a specific agreement or state on the ledger. Contracts are immutable once created.

### Choice
A method defined in a template that allows transformation of contract state. Represents an action that can be taken on a contract. Can create, modify, or archive contracts.

**Types:**
- **Consuming**: Archives the original contract when exercised
- **Non-consuming**: Keeps the original contract active

### Party
An entity that can create, exercise choices on, and observe contracts. Has specific authorization and rights within the Daml system.

### Signatories
Parties required to authorize the creation of a contract. Must consent to the initial contract instantiation. Without all signatories' consent, contract creation fails.

### Observers
Parties who can view a specific contract but are not necessarily involved in its creation or modification. Observers have read-only access.

### Controllers
Parties who can exercise specific choices on a contract. Defined per choice, allowing fine-grained access control.

### Active Contract Set (ACS)
The current set of live, non-archived contracts on the ledger. Represents the current state of the system at any point in time.

### Transaction
A set of changes to the ledger, including contract creations, exercises, and archives. Represents an atomic unit of change in the system.

### Ledger
The shared, immutable record of all transactions and contracts. Provides a synchronized view of the system's state across participants.

### Daml-LF
The low-level representation of Daml code. The compilation target for Daml templates and logic.

## Data Types

### Native Types
Daml provides built-in native types for common data representations.

### Assembled Types
1. **Tuples**: Fixed-size collections of heterogeneous elements
2. **Lists**: Variable-size collections of homogeneous elements
3. **Records**: Named field collections with specific types
4. **Variants**: Sum types for pattern matching and type discrimination

### Standard Library Types
- **Optional**: Represents values that may or may not exist
- **Either**: Represents values with two possibilities
- **Lists**: Sequential collections
- **Maps**: Key-value associations
- **Sets**: Unique element collections

## Privacy Model

```mermaid
graph LR
    subgraph "Contract Visibility"
        Contract[Contract]
        Sig[Signatories<br/>Full Access]
        Obs[Observers<br/>Read Access]
        Other[Other Parties<br/>No Access]
    end

    Contract -->|visible to| Sig
    Contract -->|visible to| Obs
    Contract -.->|not visible to| Other

    Sig -->|can exercise| Choices[Authorized Choices]
    Obs -.->|cannot exercise| Choices
    Other -.->|cannot see| Contract

    style Contract fill:#fff4e1
    style Sig fill:#e1ffe1
    style Obs fill:#ffe1e1
    style Other fill:#f0f0f0
```

### Key Privacy Principles

1. **Visibility Control**: Contracts have specific visibility rules; not all parties can see all contracts by default

2. **Divulgence**: A mechanism for selectively revealing contract information to specific parties

3. **Authorization Model**: Parties must have explicit rights to create, view, or modify contracts

4. **Explicit Contract Disclosure**: Controlled contract read delegation with authentication and business logic safeguards

## Authorization Patterns

### 1. Direct Authorization
Signatories directly authorize contract creation.

### 2. Propose-Accept Workflow
One party proposes a contract, another party accepts it.

### 3. Role Contracts
Ongoing authorization through role-based contracts.

### 4. Delegation Patterns
Authority is delegated from one party to another through choices.

## Design Principles

1. **Explicit Contract Rules**: All contract behaviors must be explicitly defined
2. **Strong Guarantees**: Provides strong guarantees about contract execution
3. **Multi-Step Workflows**: Supports complex workflows spanning multiple transactions
4. **Type Safety**: Compile-time verification of contract logic
5. **Immutability**: Contracts cannot be modified, only archived and replaced
