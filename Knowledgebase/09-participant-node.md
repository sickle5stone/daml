# Participant Node

![Participant Node Architecture](supplementary/participant_node.png)

| Component                         | Purpose                                                                 | Key Responsibility                                                                                   |
|------------------------------------|-------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| Index Store                        | Serves as the central persistent storage for the participant's filtered view of the ledger | Indexes contracts, actions, events, and transactions relevant to hosted parties; supports privacy views |
| (Sub-Stores: Action, Event, Transaction) | Specialized storage for commands, events, and transactions             | Manages action lifecycles, event history, and transaction records for replay, auditing, and validation |
| Database                           | Underlying data persistence layer for all stores and services           | Provides reliable storage (e.g., PostgreSQL) with backups, replication, and high availability         |
| Party Management Service           | Manages the identities and namespaces of parties hosted on the node     | Allocates party IDs, handles mappings, and enforces authorization rules                              |
| Package Management Service         | Manages Daml packages required for contract execution                   | Uploads, validates, and distributes Daml models; ensures version compatibility                       |
| Authentication & Authorization     | Secures access to the participant node's services                       | Validates API tokens (e.g., JWT), checks party authorizations; integrates with identity providers    |
| Ledger API Service                 | Primary interface for external applications to interact with the ledger | Exposes gRPC endpoints for commands, party allocation, contract reading, and event streaming         |
| Command Processor                  | Handles the processing of incoming commands from the Ledger API         | Validates commands, prepares for execution, coordinates with Daml Engine; manages deduplication      |
| Daml Engine                        | Executes Daml smart contract logic                                      | Interprets Daml code, validates requests, enforces invariants, generates transaction effects         |
| Synchronization Service             | Coordinates with other nodes and domains for transaction consistency    | Implements Canton protocol for flows, sequencers, mediators; handles submission and view sync        |
| Domain                             | Shared ledger domain for transaction finalization (external connector)  | Acts as sequencer/validator for multi-party transactions; ensures global ordering and conflict-free commits |

## Expanded Component Breakdown

This section expands on the table with in-depth details for each component, focusing particularly on the storage-related elements (Index Store and sub-stores) and other sub-components. Descriptions include technical nuances, data flows, and interactions based on the participant_node.png diagram and Canton architecture.

### Index Store
- **Purpose**: Acts as the participant's private, filtered database for ledger data, ensuring privacy by only storing information relevant to hosted parties.
- **Key Responsibilities**: 
  - Maintains an indexed view of active contracts, historical events, and transactions.
  - Supports efficient querying via the Ledger API (e.g., contract lookups, transaction trees).
  - Enforces data pruning and retention policies to manage storage growth.
- **Expansion**: In Canton, the Index Store is typically implemented using a relational database (e.g., PostgreSQL) with custom schemas for scalability. It uses party-side filtering to comply with Daml's privacy model, where parties only see contracts they are signatories or observers to. For large-scale deployments, it supports sharding by party namespace.

#### Sub-Stores (under Index Store)
These are specialized partitions within the Index Store, each handling distinct data types for optimized performance and isolation.

- **Action Store**:
  - **Purpose**: Tracks all command submissions and their processing states within the participant node.
  - **Key Responsibilities**: 
    - Stores raw commands (e.g., Create, Exercise) with metadata like submitter party, timestamp, and deduplication ID.
    - Manages state transitions: submitted → validated → executed → confirmed/failed.
    - Enables replay of actions for recovery or auditing in case of node failures.
  - **Expansion**: Actions are stored in a time-series-like structure. In Canton, this store handles "informee" workflows, notifying relevant parties without revealing full transaction details. Example: A command ID is unique per submission, preventing duplicates via idempotency checks.

- **Event Store**:
  - **Purpose**: Logs all visibility-relevant events (e.g., contract creation, archival) for the hosted parties.
  - **Key Responsibilities**: 
    - Captures event offsets and payloads, including contract IDs, choice names, and argument values (filtered by visibility).
    - Supports event sourcing: Reconstructs the current state of contracts by replaying events from a given offset.
    - Integrates with Ledger API streams (e.g., Transactions service) for real-time notifications.
  - **Expansion**: Events follow the Daml Ledger API model, with types like Created, Archived, or Consumed. The store uses indexing on party and contract ID for O(1) lookups. In multi-domain setups, it merges events from different domains while preserving order via global timestamps from the sequencer.

- **Transaction Store**:
  - **Purpose**: Stores fully validated and confirmed transactions, including their full tree structure for verification.
  - **Key Responsibilities**: 
    - Persists transaction roots, roots, and leaf nodes (effects like creates/exercises).
    - Validates transaction integrity (e.g., no double-spends, proper signing).
    - Provides data for conflict resolution and historical queries (e.g., full transaction disclosure to authorized parties).
  - **Expansion**: Transactions in Canton are "divulged" only to involved parties, stored as Merkle trees for tamper-proofing. The store handles "transaction diffusion," where confirmed txs are pushed to informees. For performance, it uses compression and archiving of old transactions beyond a retention window (configurable, e.g., 7 days).

### Database
- **Purpose**: The foundational persistence mechanism backing the Index Store and other services.
- **Key Responsibilities**: 
  - Stores raw data for sub-stores with ACID guarantees.
  - Supports indexing, transactions, and connections pooling for high throughput.
  - Enables features like point-in-time recovery and replication for HA.
- **Expansion**: Commonly PostgreSQL in production Canton setups, with schemas tailored for Daml (e.g., tables for contracts, events). It decouples storage from business logic, allowing horizontal scaling via read replicas.

### Party Management Service
- **Purpose**: Oversees party lifecycle and namespace management for the participant.
- **Key Responsibilities**: Party allocation (e.g., via Ledger API PartyManagementService), mapping to unique IDs, and delegation to sub-participants.
- **Expansion**: Uses hierarchical namespaces (e.g., "bank->alice") for scalability. Integrates with external identity systems for onboarding.

### Package Management Service
- **Purpose**: Central repository for Daml DAR files (packages).
- **Key Responsibilities**: LF package validation, hashing for integrity, and sharing via Canton network.
- **Expansion**: Packages are immutable; service handles upgrades via versioning. In diagrams, it's often shown as a cache for quick access during contract interpretation.

### Authentication & Authorization
- **Purpose**: Gateway for secure API access.
- **Key Responsibilities**: Token introspection, act-as/on-behalf-of checks, and fine-grained permissions (e.g., read-only vs. submit).
- **Expansion**: Supports JWT with embedded party claims; integrates with OAuth for enterprise auth.

### Ledger API Service
- **Purpose**: gRPC server exposing Daml Ledger API v1.1+.
- **Key Responsibilities**: Command submission (CommandsService), active contracts (ActiveContractsService), etc.
- **Expansion**: Buffers requests, handles streaming (e.g., for transaction trees), and enforces quotas.

### Command Processor
- **Sub-Components Expansion**: 
  - **Validation Layer**: Checks syntax, authorization, and resource limits.
  - **Preparation Layer**: Builds proposed transaction trees, fetches contract states from Index Store.
  - **Submission Layer**: Forwards to Daml Engine; tracks via dedup IDs.
- **Overall Expansion**: Processes commands asynchronously; in Canton, it initiates "submit request" to sync service, waiting for domain confirmation.

### Daml Engine
- **Purpose**: Sandboxed VM for Daml execution.
- **Key Responsibilities**: Type-checks, simulates tx effects, signs with party keys.
- **Expansion**: Uses the Daml interpreter (Scala-based); supports ledger-time and model-time separation.

### Synchronization Service
- **Sub-Components Expansion**:
  - **Request Sender**: Submits tx proposals to domain sequencer.
  - **Response Handler**: Processes confirmations, updates stores.
  - **View Sync**: Pulls missing data from other participants via mediators.
- **Expansion**: Core of Canton's privacy: Uses "informee" and "confirm" protocols. Mediators handle cross-domain sync without revealing secrets.

### Domain
- **Purpose**: Canton domain for shared validation.
- **Key Responsibilities**: Sequencer assigns unique IDs/timestamps; validators check multi-party consent.
- **Expansion**: Comprises sequencer, mediator, and unique namespace; enables permissionless connectivity between participants.