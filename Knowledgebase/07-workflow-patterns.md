# Daml Workflow Patterns

## Overview

This document describes common workflow patterns in Daml applications, including multi-party interactions, delegation, and state management.

## 1. Propose-Accept Pattern

The most common pattern for two-party agreements.

```mermaid
sequenceDiagram
    participant Proposer
    participant Ledger
    participant Accepter

    Proposer->>Ledger: Create Proposal
    Note right of Proposer: Signatory: proposer<br/>Observer: accepter
    Ledger->>Accepter: Notify (visible as observer)

    alt Accepter accepts
        Accepter->>Ledger: Exercise Accept
        Ledger->>Ledger: Create Agreement
        Note right of Ledger: Signatories: proposer, accepter
        Ledger->>Proposer: Notify Agreement
        Ledger->>Accepter: Confirm Agreement
    else Accepter rejects
        Accepter->>Ledger: Exercise Reject
        Ledger->>Ledger: Archive Proposal
        Ledger->>Proposer: Notify Rejection
    end
```

### Implementation

```daml
template AssetProposal
  with
    proposer : Party
    accepter : Party
    assetDetails : AssetDetails
  where
    signatory proposer
    observer accepter

    choice Accept : ContractId Asset
      controller accepter
      do
        create Asset with
          owner = accepter
          issuer = proposer
          details = assetDetails

    choice Reject : ()
      controller accepter
      do
        return ()

template Asset
  with
    owner : Party
    issuer : Party
    details : AssetDetails
  where
    signatory owner, issuer
```

### Failure Scenarios

```mermaid
graph TB
    Start[Proposer Creates Proposal]

    Success1[Accepter Sees Proposal]
    Success2[Accepter Accepts]
    Success3[Agreement Created]

    Fail1[Accepter Not Observer]
    Fail2[Wrong Party Accepts]
    Fail3[Asset Creation Fails]

    Start --> Success1
    Start -.-> Fail1

    Success1 --> Success2
    Success1 -.-> Fail2

    Success2 --> Success3
    Success2 -.-> Fail3

    style Success3 fill:#e1ffe1
    style Fail1 fill:#ffe1e1
    style Fail2 fill:#ffe1e1
    style Fail3 fill:#ffe1e1
```

**Failure 1:** Accepter cannot see proposal (not in observer list)
**Failure 2:** Unauthorized party exercises Accept (not the controller)
**Failure 3:** Asset creation fails (missing signatory authorization)

## 2. Role-Based Authorization Pattern

Ongoing authorization through role contracts.

```mermaid
graph TB
    Admin[Admin Party]
    RoleContract[Role Contract]
    Operator[Operator Party]
    Action[Protected Action]

    Admin -->|creates| RoleContract
    RoleContract -->|grants permission to| Operator
    Operator -->|uses role to| Action
    Action -->|verifies| RoleContract

    style RoleContract fill:#e1f5ff
    style Action fill:#ffe1e1
```

### Implementation

```daml
template AdminRole
  with
    admin : Party
    operator : Party
    permissions : [Text]
  where
    signatory admin
    observer operator

    nonconsuming choice GrantPermission : ContractId Permission
      with
        permission : Text
        grantee : Party
      controller admin
      do
        assert (elem permission permissions)
        create Permission with
          grantor = admin
          grantee = grantee
          permission = permission

template Permission
  with
    grantor : Party
    grantee : Party
    permission : Text
  where
    signatory grantor
    observer grantee

template ProtectedAction
  with
    actor : Party
    action : Text
  where
    signatory actor

    choice Execute : ContractId Result
      with
        permissionId : ContractId Permission
      controller actor
      do
        permission <- fetch permissionId
        assert (permission.grantee == actor)
        assert (permission.permission == action)
        create Result with ...
```

### Workflow

```mermaid
sequenceDiagram
    participant Admin
    participant RoleContract
    participant Operator
    participant Action

    Admin->>RoleContract: Create AdminRole
    Note right of Admin: Admin grants permissions

    Admin->>RoleContract: Exercise GrantPermission
    RoleContract->>Operator: Create Permission for Operator

    Operator->>Action: Create ProtectedAction
    Operator->>Action: Exercise Execute with Permission
    Action->>RoleContract: Verify Permission
    Action->>Operator: Execute and return Result
```

## 3. Multi-Party Approval Pattern

Requires approval from multiple parties before execution.

```mermaid
stateDiagram-v2
    [*] --> Proposed : Initiator creates
    Proposed --> PartiallyApproved : First approval
    PartiallyApproved --> PartiallyApproved : Additional approvals
    PartiallyApproved --> FullyApproved : Final approval
    FullyApproved --> Executed : Initiator executes
    Executed --> [*]

    Proposed --> Cancelled : Initiator cancels
    PartiallyApproved --> Cancelled : Initiator cancels
    Cancelled --> [*]
```

### Implementation

```daml
template MultiPartyProposal
  with
    initiator : Party
    approvers : [Party]
    approvedBy : [Party]
    action : Text
  where
    signatory initiator
    observer approvers

    choice Approve : ContractId MultiPartyProposal
      with
        approver : Party
      controller approver
      do
        assert (elem approver approvers)
        assert (notElem approver approvedBy)
        create this with approvedBy = approver :: approvedBy

    choice Execute : ContractId ExecutedAction
      controller initiator
      do
        assert (sort approvedBy == sort approvers)
        create ExecutedAction with
          executor = initiator
          approvers = approvers
          action = action

    choice Cancel : ()
      controller initiator
      do
        return ()
```

### Workflow

```mermaid
sequenceDiagram
    participant Initiator
    participant Proposal
    participant Approver1
    participant Approver2
    participant Approver3

    Initiator->>Proposal: Create MultiPartyProposal
    Note right of Proposal: approvedBy = []

    Approver1->>Proposal: Exercise Approve
    Note right of Proposal: approvedBy = [Approver1]

    Approver2->>Proposal: Exercise Approve
    Note right of Proposal: approvedBy = [Approver1, Approver2]

    Approver3->>Proposal: Exercise Approve
    Note right of Proposal: approvedBy = [Approver1, Approver2, Approver3]

    Initiator->>Proposal: Exercise Execute
    Note right of Proposal: All approvers confirmed

    Proposal->>Initiator: Create ExecutedAction
```

### Failure Scenarios

**Failure 1:** Execute before all approvals

```daml
-- Only 2 of 3 approvers have approved
-- initiator.Exercise Execute will fail assertion
assert (sort approvedBy == sort approvers)  -- Fails
```

**Failure 2:** Duplicate approval

```daml
-- Approver1 tries to approve twice
assert (notElem approver approvedBy)  -- Fails on second attempt
```

**Failure 3:** Non-approver attempts approval

```daml
-- UnauthorizedParty not in approvers list
assert (elem approver approvers)  -- Fails
```

## 4. Delegation Chain Pattern

Authority delegation through multiple levels.

```mermaid
graph TB
    Owner[Owner]
    Delegate1[Delegate Level 1]
    Delegate2[Delegate Level 2]
    Action[Protected Action]

    Owner -->|delegates to| Delegate1
    Delegate1 -->|sub-delegates to| Delegate2
    Delegate2 -->|executes| Action
    Action -.->|verifies chain| Owner

    style Owner fill:#e1ffe1
    style Delegate1 fill:#ffe1f5
    style Delegate2 fill:#f5ffe1
    style Action fill:#ffe1e1
```

### Implementation

```daml
template AuthorityToken
  with
    grantor : Party
    grantee : Party
    scope : Text
    delegable : Bool
  where
    signatory grantor
    observer grantee

    choice Delegate : ContractId AuthorityToken
      with
        subGrantee : Party
      controller grantee
      do
        assert delegable
        create AuthorityToken with
          grantor = grantee
          grantee = subGrantee
          scope = scope
          delegable = False  -- No further delegation

    nonconsuming choice ExecuteAction : ContractId ActionResult
      with
        action : Text
      controller grantee
      do
        assert (action == scope)
        create ActionResult with
          executor = grantee
          originalGrantor = grantor
          action = action
```

### Workflow

```mermaid
sequenceDiagram
    participant Owner
    participant Manager
    participant Operator
    participant Action

    Owner->>Manager: Create AuthorityToken
    Note right of Manager: delegable = True

    Manager->>Operator: Exercise Delegate
    Note right of Operator: delegable = False

    Operator->>Action: Execute with Authority
    Action->>Owner: Trace back to original grantor
```

## 5. State Machine Pattern

Contracts transitioning through defined states.

```mermaid
stateDiagram-v2
    [*] --> Draft : Create
    Draft --> Submitted : Submit
    Submitted --> UnderReview : StartReview
    UnderReview --> Approved : Approve
    UnderReview --> Rejected : Reject
    Approved --> Active : Activate
    Active --> Suspended : Suspend
    Suspended --> Active : Reactivate
    Active --> Closed : Close
    Rejected --> [*]
    Closed --> [*]
```

### Implementation

```daml
data ApplicationState
  = Draft
  | Submitted
  | UnderReview
  | Approved
  | Rejected
  | Active
  | Suspended
  | Closed
  deriving (Eq, Show)

template Application
  with
    applicant : Party
    reviewer : Party
    state : ApplicationState
    details : Text
  where
    signatory applicant
    observer reviewer

    choice Submit : ContractId Application
      controller applicant
      do
        assert (state == Draft)
        create this with state = Submitted

    choice StartReview : ContractId Application
      controller reviewer
      do
        assert (state == Submitted)
        create this with state = UnderReview

    choice Approve : ContractId Application
      controller reviewer
      do
        assert (state == UnderReview)
        create this with state = Approved

    choice Reject : ContractId Application
      with
        reason : Text
      controller reviewer
      do
        assert (state == UnderReview)
        create this with state = Rejected

    choice Activate : ContractId Application
      controller applicant
      do
        assert (state == Approved)
        create this with state = Active
```

### Failure Scenarios

```mermaid
graph TB
    Start[Application in Draft]

    Success[Submit → Submitted]
    Fail1[Activate from Draft]
    Fail2[Approve from Draft]

    Start --> Success
    Start -.-> Fail1
    Start -.-> Fail2

    style Success fill:#e1ffe1
    style Fail1 fill:#ffe1e1
    style Fail2 fill:#ffe1e1
```

**Failure:** Invalid state transitions

```daml
-- Try to activate from Draft (should fail)
exercise applicationId Activate
-- Assertion fails: assert (state == Approved)
```

## 6. Asset Transfer Pattern

Atomic asset ownership transfer.

```mermaid
sequenceDiagram
    participant Seller
    participant Asset
    participant Buyer
    participant Payment

    Seller->>Asset: Offer to sell
    Buyer->>Payment: Lock payment
    Buyer->>Asset: Accept offer with payment proof

    alt Transfer succeeds
        Asset->>Seller: Archive old asset
        Asset->>Buyer: Create new asset (buyer owner)
        Payment->>Seller: Release payment to seller
    else Transfer fails
        Payment->>Buyer: Refund payment
        Asset->>Seller: Asset remains with seller
    end
```

### Implementation

```daml
template AssetTransferOffer
  with
    seller : Party
    buyer : Party
    assetId : ContractId Asset
    price : Decimal
  where
    signatory seller
    observer buyer

    choice AcceptOffer : (ContractId Asset, ContractId PaymentReceipt)
      with
        paymentId : ContractId Payment
      controller buyer
      do
        -- Verify payment
        payment <- fetch paymentId
        assert (payment.amount == price)
        assert (payment.from == buyer)
        assert (payment.to == seller)

        -- Transfer asset
        asset <- fetch assetId
        archive assetId
        newAssetId <- create asset with owner = buyer

        -- Complete payment
        receiptId <- exercise paymentId Complete

        return (newAssetId, receiptId)

    choice Cancel : ContractId Asset
      controller seller
      do
        return assetId
```

## 7. Escrow Pattern

Third-party holds assets until conditions met.

```mermaid
graph TB
    Sender[Sender]
    Escrow[Escrow Agent]
    Receiver[Receiver]
    Asset[Asset in Escrow]

    Sender -->|deposits| Escrow
    Escrow -->|holds| Asset
    Escrow -->|releases to| Receiver
    Escrow -->|or refunds to| Sender

    style Escrow fill:#e1f5ff
    style Asset fill:#ffe1e1
```

### Implementation

```daml
template Escrow
  with
    sender : Party
    receiver : Party
    agent : Party
    asset : AssetData
    condition : Text
    fulfilled : Bool
  where
    signatory sender, agent
    observer receiver

    choice VerifyCondition : ContractId Escrow
      with
        verified : Bool
      controller agent
      do
        create this with fulfilled = verified

    choice Release : ContractId Asset
      controller agent
      do
        assert fulfilled
        create Asset with
          owner = receiver
          data = asset

    choice Refund : ContractId Asset
      controller agent
      do
        assert (not fulfilled)
        create Asset with
          owner = sender
          data = asset
```

### Workflow with Failures

```mermaid
sequenceDiagram
    participant Sender
    participant Agent
    participant Receiver
    participant Escrow

    Sender->>Escrow: Deposit asset
    Note right of Escrow: fulfilled = False

    Agent->>Escrow: VerifyCondition

    alt Condition met
        Agent->>Escrow: VerifyCondition(verified=True)
        Agent->>Escrow: Release
        Escrow->>Receiver: Transfer asset
    else Condition not met
        Agent->>Escrow: VerifyCondition(verified=False)
        Agent->>Escrow: Refund
        Escrow->>Sender: Return asset
    end

    alt Agent tries to release unfulfilled
        Agent->>Escrow: Release
        Escrow->>Agent: Error: Assertion failed (not fulfilled)
    end
```
