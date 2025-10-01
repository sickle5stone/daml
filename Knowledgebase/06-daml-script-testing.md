# Daml Script and Testing

## Daml Script Overview

Daml Script is a testing and simulation framework for Daml applications. It allows developers to script ledger interactions, test contract logic, and initialize ledger state.

## Script Basics

```daml
module Test.Example where

import Daml.Script

testScript : Script ()
testScript = do
  -- Allocate parties
  alice <- allocateParty "Alice"
  bob <- allocateParty "Bob"

  -- Create contracts
  contractId <- submit alice do
    createCmd Agreement with
      party1 = alice
      party2 = bob

  -- Exercise choices
  result <- submit bob do
    exerciseCmd contractId Accept

  return ()
```

## Script Workflow

```mermaid
sequenceDiagram
    participant Script
    participant Ledger
    participant Party1
    participant Party2

    Script->>Ledger: allocateParty "Party1"
    Ledger->>Script: Return Party1 reference

    Script->>Ledger: allocateParty "Party2"
    Ledger->>Script: Return Party2 reference

    Script->>Party1: submit Party1
    Party1->>Ledger: createCmd Template
    Ledger->>Party1: Return ContractId
    Party1->>Script: Return ContractId

    Script->>Party2: submit Party2
    Party2->>Ledger: exerciseCmd ContractId Choice
    Ledger->>Party2: Return Result
    Party2->>Script: Return Result

    Script->>Script: Assertions and validations
```

## Script Operations

```mermaid
graph TB
    Script[Daml Script]

    subgraph "Party Management"
        Allocate[allocateParty]
        AllocateWithHint[allocatePartyWithHint]
    end

    subgraph "Command Submission"
        Submit[submit]
        SubmitMulti[submitMulti]
        SubmitMustFail[submitMustFail]
    end

    subgraph "Query Operations"
        Query[query]
        QueryContractId[queryContractId]
        QueryContractKey[queryContractKey]
    end

    subgraph "Time Operations"
        GetTime[getTime]
        SetTime[setTime]
        PassTime[passTime]
    end

    Script --> Allocate
    Script --> AllocateWithHint
    Script --> Submit
    Script --> SubmitMulti
    Script --> SubmitMustFail
    Script --> Query
    Script --> QueryContractId
    Script --> QueryContractKey
    Script --> GetTime
    Script --> SetTime
    Script --> PassTime

    style Allocate fill:#e1f5ff
    style Submit fill:#ffe1e1
    style Query fill:#e1ffe1
    style GetTime fill:#f5ffe1
```

## Party Allocation

```daml
-- Simple allocation
alice <- allocateParty "Alice"

-- Allocation with hint
bob <- allocatePartyWithHint "Bob" (PartyIdHint "bob-id")

-- Multiple parties
parties <- mapA allocateParty ["Alice", "Bob", "Charlie"]
```

## Command Submission

### Single Party Submission

```daml
contractId <- submit alice do
  createCmd Token with
    owner = alice
    amount = 1000
```

### Multi-Party Submission

```daml
contractId <- submitMulti [alice, bob] [] do
  createCmd Agreement with
    party1 = alice
    party2 = bob
```

### Expected Failure Testing

```daml
-- Test that submission fails
submitMustFail alice do
  createCmd RestrictedAsset with
    owner = alice
    -- Should fail due to validation
```

## Query Operations

```daml
-- Query all contracts of a template type
tokens <- query @Token alice

-- Query by contract ID
optContract <- queryContractId alice tokenId

-- Query by contract key
optContract <- queryContractKey @Account alice (alice, "account-1")
```

## Complete Test Example

```daml
module Test.TokenTest where

import Daml.Script
import Token.Main

setupTest : Script (Party, Party, Party, ContractId Token)
setupTest = do
  -- Setup parties
  admin <- allocateParty "Admin"
  issuer <- allocateParty "Issuer"
  holder <- allocateParty "Holder"

  -- Create initial token
  tokenId <- submit admin do
    createCmd Token with
      admin = admin
      issuer = issuer
      totalSupply = 0
      balances = []

  return (admin, issuer, holder, tokenId)

testMint : Script ()
testMint = do
  (admin, issuer, holder, tokenId) <- setupTest

  -- Test minting
  newTokenId <- submit issuer do
    exerciseCmd tokenId Mint with
      to = holder
      amount = 1000

  -- Verify balance
  Some token <- queryContractId @Token holder newTokenId
  assert (lookup holder token.balances == Some 1000)

testMintUnauthorized : Script ()
testMintUnauthorized = do
  (admin, issuer, holder, tokenId) <- setupTest

  -- Test that non-issuer cannot mint (should fail)
  submitMustFail holder do
    exerciseCmd tokenId Mint with
      to = holder
      amount = 1000
```

## Testing Patterns

### 1. Success Path Testing

```mermaid
graph TB
    Setup[Setup Test]
    Execute[Execute Action]
    Verify[Verify Result]
    Cleanup[Optional Cleanup]

    Setup --> Execute
    Execute --> Verify
    Verify --> Cleanup

    style Setup fill:#e1f5ff
    style Execute fill:#ffe1e1
    style Verify fill:#e1ffe1
```

```daml
testSuccessPath : Script ()
testSuccessPath = do
  -- Setup
  (party1, party2) <- setupParties

  -- Execute
  result <- submit party1 do
    createCmd Template with ...

  -- Verify
  Some contract <- queryContractId party1 result
  assert (contract.field == expectedValue)
```

### 2. Failure Path Testing

```mermaid
graph TB
    Setup[Setup Test]
    ExecuteFail[Execute Action<br/>Expected to Fail]
    VerifyError[Verify Correct Error]

    Setup --> ExecuteFail
    ExecuteFail --> VerifyError

    style Setup fill:#e1f5ff
    style ExecuteFail fill:#ffe1e1
    style VerifyError fill:#f5e1e1
```

```daml
testFailurePath : Script ()
testFailurePath = do
  -- Setup
  (party1, party2) <- setupParties

  -- Execute and expect failure
  submitMustFail party1 do
    exerciseCmd contractId InvalidChoice with ...
```

### 3. Multi-Step Workflow Testing

```daml
testWorkflow : Script ()
testWorkflow = do
  -- Setup
  alice <- allocateParty "Alice"
  bob <- allocateParty "Bob"

  -- Step 1: Alice proposes
  proposalId <- submit alice do
    createCmd Proposal with
      proposer = alice
      accepter = bob
      terms = "Agreement terms"

  -- Step 2: Bob accepts
  agreementId <- submit bob do
    exerciseCmd proposalId Accept

  -- Step 3: Verify agreement created
  Some agreement <- queryContractId bob agreementId
  assert (agreement.party1 == alice)
  assert (agreement.party2 == bob)

  -- Step 4: Alice executes agreement
  result <- submit alice do
    exerciseCmd agreementId Execute

  -- Verify final state
  assert (result.status == "Completed")
```

## Time-Based Testing

```daml
testTimeExpiry : Script ()
testTimeExpiry = do
  alice <- allocateParty "Alice"

  -- Create time-sensitive contract
  contractId <- submit alice do
    createCmd TimeLock with
      owner = alice
      unlockTime = days 7

  -- Advance time
  passTime (days 5)

  -- Should fail (not yet unlocked)
  submitMustFail alice do
    exerciseCmd contractId Unlock

  -- Advance more time
  passTime (days 3)

  -- Should succeed (unlocked)
  submit alice do
    exerciseCmd contractId Unlock
```

## Assertion Testing

```daml
testAssertions : Script ()
testAssertions = do
  alice <- allocateParty "Alice"

  tokenId <- submit alice do
    createCmd Token with
      owner = alice
      balance = 1000

  -- Test assertion failure
  submitMustFail alice do
    exerciseCmd tokenId Transfer with
      to = bob
      amount = 2000  -- Exceeds balance, assertion should fail
```

## Script Failure Scenarios

### 1. Allocation Failure

```daml
-- Scenario: Duplicate party allocation
testDuplicateParty : Script ()
testDuplicateParty = do
  alice1 <- allocateParty "Alice"
  alice2 <- allocateParty "Alice"  -- May succeed but creates different party
  assert (alice1 /= alice2)  -- Different party IDs
```

### 2. Submit Failure

```mermaid
sequenceDiagram
    participant Script
    participant Party
    participant Ledger

    Script->>Party: submit Party
    Party->>Ledger: createCmd with invalid data
    Ledger->>Party: Error: Precondition failed
    Party->>Script: Error propagated
    Script->>Script: Test fails unless using submitMustFail
```

```daml
-- Scenario: Precondition failure
testPreconditionFailure : Script ()
testPreconditionFailure = do
  alice <- allocateParty "Alice"

  -- This will fail if not wrapped in submitMustFail
  submitMustFail alice do
    createCmd Token with
      supply = -100  -- Invalid: negative supply
```

### 3. Query Failure

```daml
-- Scenario: Query non-existent contract
testQueryFailure : Script ()
testQueryFailure = do
  alice <- allocateParty "Alice"

  -- Contract ID from different context (doesn't exist)
  let invalidContractId = ...

  result <- queryContractId @Token alice invalidContractId
  assert (result == None)  -- Returns None, not error
```

### 4. Authorization Failure

```daml
testAuthorizationFailure : Script ()
testAuthorizationFailure = do
  alice <- allocateParty "Alice"
  bob <- allocateParty "Bob"

  tokenId <- submit alice do
    createCmd Token with owner = alice

  -- Bob cannot exercise Alice's choice
  submitMustFail bob do
    exerciseCmd tokenId Transfer with
      to = bob
      amount = 100
```

## Ledger Initialization

```daml
initialize : Script ()
initialize = do
  -- Create system parties
  admin <- allocateParty "Admin"
  operator <- allocateParty "Operator"

  -- Create initial contracts
  submit admin do
    createCmd SystemConfig with
      admin = admin
      operator = operator
      parameters = defaultParameters

  -- Create role assignments
  submit admin do
    createCmd RoleAssignment with
      admin = admin
      roles = [("Operator", operator)]

  return ()
```

## Best Practices

1. **Separate Setup:** Use helper functions for common setup
2. **Test Both Paths:** Test success and failure scenarios
3. **Use Descriptive Names:** Clear test function names
4. **Assert Explicitly:** Use assertions to verify expected outcomes
5. **Test Atomicity:** Verify transaction atomicity
6. **Test Authorization:** Verify all authorization rules
7. **Test Time Logic:** Use time operations for time-dependent contracts
