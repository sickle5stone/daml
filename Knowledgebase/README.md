# Daml Concepts Knowledgebase

Comprehensive documentation of Daml concepts, patterns, and architecture based on official Daml documentation.

## Documentation Structure

### [01 - Daml Core Concepts](01-daml-core-concepts.md)
Fundamental concepts of Daml including:
- What is Daml and its purpose
- Multi-party application model
- Contract-centric architecture
- Functional programming approach
- Core components (Templates, Contracts, Choices, Parties)
- Glossary of key terms
- Privacy model
- Authorization patterns
- Design principles

**Key Diagrams:**
- Core components architecture
- Contract visibility model
- Privacy and access control

### [02 - Templates and Contracts](02-templates-and-contracts.md)
Detailed exploration of templates and contract lifecycle:
- Template structure and syntax
- Contract fields, signatories, and observers
- Contract creation workflow
- Contract lifecycle states
- Built-in Archive choice
- Template preconditions
- Contract keys

**Key Diagrams:**
- Template-Contract-Choice relationship
- Contract lifecycle state machine
- Contract creation workflow with failures

**Failure Scenarios:**
- Missing signatory authorization
- Precondition assertion failures
- Invalid field values

### [03 - Choices and Transformations](03-choices-and-transformations.md)
Comprehensive guide to choices and contract transformations:
- Choice fundamentals and syntax
- Consuming vs non-consuming choices
- Choice components (controllers, parameters, logic)
- Dual purpose: methods and delegation
- Authorization patterns (single, multiple, dynamic controllers)
- Choice composition
- Return types

**Key Diagrams:**
- Choice types comparison
- Choice execution flow
- Authorization patterns

**Failure Scenarios:**
- Controller authorization failures
- Assertion failures in choices
- Contract already archived
- Missing signatories in created contracts

### [04 - Parties and Authorization](04-parties-authorization.md)
Deep dive into parties and authorization model:
- Party roles (Signatory, Observer, Controller)
- Authorization model
- Authorization patterns (Propose-Accept, Role-Based, Multi-Party Approval, Delegation)
- Visibility and privacy rules
- Divulgence mechanism
- Access token types

**Key Diagrams:**
- Party roles and access levels
- Propose-Accept workflow
- Multi-party approval flow
- Delegation pattern
- Contract visibility by party

**Failure Scenarios:**
- Missing signatory authorization
- Unauthorized controller exercise
- Observer attempting choice execution
- Creating contracts with unauthorized signatories

### [05 - Ledger Model and Transactions](05-ledger-transactions.md)
Understanding the Daml ledger and transaction model:
- Ledger architecture (immutable, append-only)
- Transaction structure and actions
- Active Contract Set (ACS)
- Transaction atomicity
- Command submission and deduplication
- Ledger API services
- Transaction streaming

**Key Diagrams:**
- Ledger structure
- Transaction structure
- Transaction execution flow
- ACS operations
- Command submission flow
- Ledger API services
- Transaction streaming

**Failure Scenarios:**
- Contract not found (archived)
- Command deduplication conflicts
- Transaction conflicts (concurrent modification)
- Authorization failures in transactions

### [06 - Daml Script and Testing](06-daml-script-testing.md)
Complete guide to testing with Daml Script:
- Script basics and workflow
- Party allocation
- Command submission (single-party, multi-party, expected failures)
- Query operations
- Time-based testing
- Testing patterns (success, failure, multi-step workflows)
- Ledger initialization

**Key Diagrams:**
- Script workflow sequence
- Script operations overview
- Success path testing
- Failure path testing

**Failure Scenarios:**
- Allocation failures
- Submit failures
- Query failures
- Authorization failures in scripts

### [07 - Workflow Patterns](07-workflow-patterns.md)
Common workflow patterns with implementations:
1. **Propose-Accept Pattern**: Two-party agreement workflow
2. **Role-Based Authorization**: Ongoing permissions through role contracts
3. **Multi-Party Approval**: Multiple approvers before execution
4. **Delegation Chain**: Multi-level authority delegation
5. **State Machine Pattern**: Contracts with defined state transitions
6. **Asset Transfer Pattern**: Atomic ownership transfer
7. **Escrow Pattern**: Third-party holding until conditions met

**Key Diagrams:**
- Each pattern includes sequence diagrams
- State machine transitions
- Failure scenario graphs

**Failure Scenarios:**
- Invalid state transitions
- Missing approvals
- Unauthorized delegations
- Assertion failures in transfers

### [08 - Application Architecture](08-application-architecture.md)
Architecture of Daml applications and deployment:
- Overall architecture layers
- Component overview (Clients, API, Ledger, Smart Contracts)
- Command flow
- Query flow
- Event streaming
- Multi-party application patterns
- Privacy in distributed systems
- Participant node architecture
- Synchronization domains
- Deployment process

**Key Diagrams:**
- Overall architecture
- Command flow sequence
- Query flow sequence
- Event streaming
- Multi-party privacy model
- Participant node architecture
- Sync domain components
- Distributed data flow

**Failure Scenarios:**
- Network partitions
- Command rejections
- Concurrent modifications
- Package version mismatches

## Key Concepts Quick Reference

### Templates
Blueprints for contracts. Define structure, signatories, observers, and choices.

### Contracts
Instances of templates with specific data. Immutable once created.

### Choices
Methods that transform contracts. Can be consuming (archive) or non-consuming (keep active).

### Parties
Entities that interact with the ledger. Can be signatories, observers, or controllers.

### Signatory
Party that must authorize contract creation. Grants authority to the contract.

### Observer
Party with read-only access to a contract.

### Controller
Party authorized to exercise a specific choice.

### Active Contract Set (ACS)
Current set of non-archived contracts on the ledger.

### Transaction
Atomic set of changes to the ledger (creates, exercises, archives).

### Ledger API
Interface for applications to interact with the Daml ledger.

## Common Failure Patterns

### Authorization Failures
- Missing signatory consent
- Unauthorized controller
- Party not in authorization list

### State Failures
- Contract already archived
- Invalid state transition
- Concurrent modification conflict

### Validation Failures
- Assertion failures
- Precondition violations
- Invalid field values

### Network Failures
- Network partition
- Timeout errors
- Sync domain unavailability

## Workflow Pattern Selection Guide

| Use Case | Recommended Pattern |
|----------|-------------------|
| Two-party agreement | Propose-Accept |
| Ongoing permissions | Role-Based Authorization |
| Multiple approvers | Multi-Party Approval |
| Authority transfer | Delegation Chain |
| Contract lifecycle | State Machine |
| Ownership transfer | Asset Transfer |
| Conditional release | Escrow |

## Documentation Principles

This documentation follows these principles:
- **Accuracy**: Based on official Daml documentation from docs.daml.com
- **Component Names**: Uses actual Daml terminology and component names
- **Visual Explanations**: Mermaid diagrams for workflows and architecture
- **Failure Scenarios**: Explicit failure cases for all patterns
- **Practical Examples**: Concrete code examples for each concept
- **No Inference**: Only documented features and components included

## References

All content derived from official Daml documentation:
- https://docs.daml.com
- Daml SDK 2.10.2 documentation
- Daml reference documentation
- Daml intro tutorials
- Daml Ledger API documentation

---

*Last Updated: Based on Daml documentation accessed October 2025*
