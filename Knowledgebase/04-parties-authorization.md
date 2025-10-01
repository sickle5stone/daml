# Parties and Authorization

## Party Fundamentals

Parties are entities that interact with the Daml ledger. They represent individuals, organizations, or systems.

## Party Roles

```mermaid
graph TB
    Party[Party]

    subgraph "Contract Creation Roles"
        Signatory[Signatory]
        Observer[Observer]
    end

    subgraph "Choice Execution Roles"
        Controller[Controller]
    end

    subgraph "Contract Access"
        Read[Read Access]
        Write[Write Access]
        None[No Access]
    end

    Party -->|can be| Signatory
    Party -->|can be| Observer
    Party -->|can be| Controller

    Signatory -->|has| Read
    Signatory -->|has| Write
    Observer -->|has| Read
    Observer -.->|no| Write

    Controller -->|exercises| Choices[Choices]

    style Signatory fill:#e1ffe1
    style Observer fill:#ffe1e1
    style Controller fill:#e1f5ff
```

## Signatory

**Purpose:** Authorize contract creation and changes.

**Characteristics:**
- Must consent to contract creation
- Contract visible to all signatories
- Can exercise choices if designated as controller
- Grants authority to the contract

```daml
template Agreement
  with
    party1 : Party
    party2 : Party
    terms : Text
  where
    signatory party1, party2  -- Both must authorize
```

## Observer

**Purpose:** Grant read-only visibility.

**Characteristics:**
- Can view contract data
- Cannot authorize contract creation
- Cannot exercise choices (unless also controller)
- Does not grant authority

```daml
template PrivateData
  with
    owner : Party
    auditor : Party
    data : Text
  where
    signatory owner
    observer auditor  -- Auditor can view but not modify
```

## Controller

**Purpose:** Exercise specific choices.

**Characteristics:**
- Authorized to execute specific choice
- Defined per choice, not per contract
- Can be any party (signatory, observer, or other)
- Must be authorized to execute choice logic

```daml
template Asset
  with
    owner : Party
    custodian : Party
  where
    signatory owner, custodian

    choice Transfer : ContractId Asset
      with
        newOwner : Party
      controller owner  -- Only owner controls transfer
      do
        create this with owner = newOwner

    choice UpdateCustodian : ContractId Asset
      with
        newCustodian : Party
      controller custodian  -- Only custodian controls this
      do
        create this with custodian = newCustodian
```

## Authorization Model

```mermaid
sequenceDiagram
    participant Proposer
    participant Ledger
    participant Accepter
    participant Contract

    Note over Proposer,Accepter: Propose-Accept Pattern

    Proposer->>Ledger: Create Proposal
    Note right of Proposer: Signatory: proposer<br/>Observer: accepter

    Ledger->>Contract: Store Proposal
    Ledger->>Accepter: Notify (visible as observer)

    alt Accepter accepts
        Accepter->>Contract: Exercise Accept choice
        Contract->>Ledger: Create Agreement
        Note right of Contract: Signatories: proposer, accepter
        Ledger->>Proposer: Notify Agreement created
        Ledger->>Accepter: Confirm Agreement
    else Accepter rejects
        Accepter->>Contract: Exercise Reject choice
        Contract->>Ledger: Archive Proposal
        Ledger->>Proposer: Notify rejection
    end
```

## Authorization Patterns

### 1. Propose-Accept Workflow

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

**Workflow:**
1. Proposer creates Proposal (only proposer signs)
2. Accepter can see Proposal (as observer)
3. Accepter exercises Accept (becomes co-signatory of Agreement)
4. Agreement created with both parties as signatories

### 2. Role-Based Authorization

```daml
template RoleContract
  with
    admin : Party
    operator : Party
  where
    signatory admin

    choice GrantPermission : ContractId Permission
      with
        grantee : Party
        action : Text
      controller admin
      do
        create Permission with
          grantor = admin
          grantee = grantee
          action = action

template Permission
  with
    grantor : Party
    grantee : Party
    action : Text
  where
    signatory grantor
    observer grantee
```

**Workflow:**
1. Admin creates RoleContract
2. Admin grants permissions via choices
3. Grantee receives Permission contracts
4. Grantee uses Permission to authorize actions

### 3. Multi-Party Approval

```daml
template MultiSigProposal
  with
    initiator : Party
    approvers : [Party]
    approved : [Party]
    action : Text
  where
    signatory initiator
    observer approvers

    choice Approve : ContractId MultiSigProposal
      with
        approver : Party
      controller approver
      do
        assert (elem approver approvers)
        assert (notElem approver approved)
        create this with approved = approver :: approved

    choice Execute : ContractId Action
      controller initiator
      do
        assert (sort approved == sort approvers)  -- All approved
        create Action with executor = initiator, action = action
```

**Workflow:**
1. Initiator creates proposal
2. Each approver exercises Approve choice
3. When all approved, initiator exercises Execute
4. Action contract created

### 4. Delegation Pattern

```daml
template Authority
  with
    grantor : Party
    grantee : Party
    scope : Text
  where
    signatory grantor
    observer grantee

    choice Delegate : ContractId SubAuthority
      with
        subGrantee : Party
      controller grantee
      do
        create SubAuthority with
          originalGrantor = grantor
          delegator = grantee
          delegatee = subGrantee
          scope = scope

template SubAuthority
  with
    originalGrantor : Party
    delegator : Party
    delegatee : Party
    scope : Text
  where
    signatory delegator
    observer delegatee
```

## Visibility and Privacy

```mermaid
graph TB
    Contract[Contract Instance]

    subgraph "Full Visibility"
        S1[Signatory 1]
        S2[Signatory 2]
    end

    subgraph "Read-Only Visibility"
        O1[Observer 1]
        O2[Observer 2]
    end

    subgraph "No Visibility"
        P1[Other Party 1]
        P2[Other Party 2]
    end

    Contract -->|full access| S1
    Contract -->|full access| S2
    Contract -->|read access| O1
    Contract -->|read access| O2
    Contract -.->|no access| P1
    Contract -.->|no access| P2

    style S1 fill:#e1ffe1
    style S2 fill:#e1ffe1
    style O1 fill:#ffe1e1
    style O2 fill:#ffe1e1
    style P1 fill:#f0f0f0
    style P2 fill:#f0f0f0
```

### Visibility Rules

1. **Signatories:** Always see the contract
2. **Observers:** Always see the contract
3. **Other parties:** Cannot see the contract unless divulged

### Divulgence

Contracts can be divulged to additional parties through choice execution:

```daml
template Asset
  with
    owner : Party
  where
    signatory owner

    choice ShowTo : ()
      with
        viewer : Party
      controller owner
      do
        -- viewer now knows about this contract
        -- through divulgence mechanism
        return ()
```

## Failure Scenarios

### 1. Missing Signatory Authorization

```daml
template TwoPartyAgreement
  with
    party1 : Party
    party2 : Party
  where
    signatory party1, party2
```

**Failure:** Only `party1` submits create command.

**Error:** Missing required signatory `party2`.

### 2. Unauthorized Controller Exercise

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
      controller owner
      do
        create this with owner = newOwner
```

**Failure:** Party other than `owner` attempts to exercise Transfer.

**Error:** Exercising party is not a controller of the choice.

### 3. Observer Attempting to Exercise Choice

```daml
template Document
  with
    author : Party
    reviewer : Party
  where
    signatory author
    observer reviewer

    choice Publish : ContractId Published
      controller author
      do
        create Published with ...
```

**Failure:** `reviewer` attempts to exercise Publish.

**Error:** Observer is not authorized as controller.

### 4. Creating Contract with Unauthorized Signatory

```daml
choice IssueAsset : ContractId Asset
  controller issuer
  do
    create Asset with
      owner = issuer
      holder = otherParty
      -- signatories: owner, holder
```

**Failure:** `issuer` creates Asset requiring `otherParty` as signatory without their authorization.

**Error:** Cannot create contract with unauthorized signatory within choice.

## Access Token Types

### User Access Tokens
- Associated with specific users
- Granted through user management
- Define party access rights

### Custom Daml Claims Access Tokens
- Custom authorization claims
- Fine-grained access control
- Application-specific permissions
