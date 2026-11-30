# QuantumRegistry v0.3 — Schema Design

**Document type:** Design note  
**Schema version:** v0.3  
**Status:** Documented design; not a claim of deployed implementation

This document preserves the QuantumRegistry v0.3 schema design recorded in the project's original README. It describes the intended registry model for official QIT Genesis contracts.

## 1. Purpose

QuantumRegistry v0.3 is the Genesis Master Registry for the QIT Quantum Blockchain.

It provides a formal registry for the identity, metadata, dependency, governance, lifecycle, artifact evidence, and audit history of official Genesis contracts.

The registry is designed to become the modern Master Ledger of the QIT contract ecosystem.

## 2. Contract Identity

Each registered contract shall have a unique registry identity containing:

- Contract Name
- Contract Address
- Contract Version
- Contract Category
- Description
- Network
- Chain ID
- Registration Timestamp

The registry identity must uniquely associate a contract with its deployment environment and version.

## 3. Lifecycle

Each contract follows a defined lifecycle state.

Supported lifecycle states:

- `DRAFT`
- `DEVELOPMENT`
- `TESTNET`
- `GENESIS`
- `ACTIVE`
- `MIGRATED`
- `ARCHIVED`

Lifecycle transitions must be recorded in the audit trail.

A contract marked `ARCHIVED` must not be treated as an active Genesis contract.

A contract marked `MIGRATED` must reference its successor contract where applicable.

## 4. Dependency Management

QuantumRegistry records relationships between registered contracts.

Example:

```text
QuantumTreasury
    depends on:
        QuantumRegistry
        QuantumIdentity
```

Each dependency should identify:

- Dependency Contract
- Dependency Address
- Dependency Version
- Dependency Type
- Relationship Status

Dependencies must reference registered contracts whenever possible.

## 5. Governance

The registry records the governance authority associated with each contract.

Governance information includes:

- Owner
- Controller
- Upgrade Authority
- Governance Model
- Governance Status

Governance changes must be recorded in the audit trail.

## 6. Artifact & Evidence

Each registered contract should have a verifiable Genesis Artifact Manifest.

The manifest may reference:

- Solidity Source Code
- ABI
- Bytecode
- Standard JSON Input
- Metadata JSON
- Compiler Version
- EVM Target
- Optimizer Configuration
- Hardhat Configuration Snapshot
- Deployment Script
- Deployment Transaction Hash
- Deployment Block Number
- Chain ID
- Git Commit
- Git Tag
- Artifact Hash
- Verification Status
- Evidence Storage Reference

Large artifacts shall remain off-chain.

QuantumRegistry stores only the essential identity, cryptographic fingerprints, and references required to verify the associated artifacts.

## 7. Genesis Manifest

Each Genesis deployment should produce a machine-readable Genesis Manifest.

The manifest identifies the complete provenance of the contract.

Example:

```json
{
  "contract": "QuantumRegistry",
  "version": "0.3.0",
  "network": "QIT",
  "chainId": 8081,
  "address": "0x...",
  "deploymentTx": "0x...",
  "compiler": "0.8.28",
  "evm": "paris",
  "optimizer": {
    "enabled": true,
    "runs": 200
  },
  "gitCommit": "0x...",
  "verification": false
}
```

The Genesis Manifest should be generated automatically by the deployment and artifact collection system.

## 8. Audit Trail

Every significant registry action must leave a trace.

Each audit record should contain:

- Timestamp
- Actor
- Action
- Reason
- Previous State
- New State
- Transaction Hash
- Block Number

The audit trail provides historical evidence of registry changes and lifecycle transitions.

## 9. Registry Status

The registry itself must maintain an operational status.

Supported statuses:

- `ACTIVE`
- `MAINTENANCE`
- `DEPRECATED`
- `MIGRATED`

Registry status changes must also be auditable.

## 10. Data Integrity

Registry metadata must maintain cryptographic integrity.

Important metadata should be represented by cryptographic hashes or immutable references.

The system should support:

- Artifact Hash
- Manifest Hash
- Source Hash
- Metadata Hash
- Evidence Reference
- Optional IPFS CID or equivalent content-addressed reference

The registry does not need to store the complete artifact.

It stores the information necessary to prove which artifact belongs to which registered contract.

## 11. Privacy & Security

Registry architecture must distinguish between public metadata and protected evidence.

Public registry information may include:

- Contract Address
- Version
- Lifecycle
- Network
- Chain ID
- Artifact Hash
- Verification Status

Sensitive or proprietary information must remain outside the public registry and be protected through appropriate access-control and cryptographic mechanisms.

The registry must never require disclosure of confidential source material merely to establish its integrity.

## 12. Versioning

Every registry schema must have an explicit version.

QuantumRegistry schema versions shall be independently identifiable from contract versions.

Example:

```text
Registry Schema: v0.3
QuantumRegistry Contract: v0.3.0
QuantumIdentity Contract: v0.1.0
QuantumTreasury Contract: v0.1.0
```

Schema evolution must preserve historical registry records.

## 13. Master Registry Principle

QuantumRegistry acts as the authoritative index of official QIT contracts.

It does not replace:

- Source repositories
- Artifact storage
- Blockchain explorers
- Git history
- Audit reports
- Governance systems

Instead, it establishes the relationship between these sources.

The Master Registry therefore functions as a single verifiable index connecting:

```text
Identity
   |
   v
Contract
   |
   v
Deployment
   |
   v
Artifacts
   |
   v
Evidence
   |
   v
Governance
   |
   v
Lifecycle
   |
   v
Audit History
```

## 14. Genesis Principle

A contract is considered part of the official QIT Genesis ecosystem only when its required registry identity and provenance have been established.

Genesis registration should establish:

1. Contract identity
2. Deployment identity
3. Version
4. Network
5. Governance authority
6. Dependencies
7. Artifact provenance
8. Verification state
9. Lifecycle state
10. Audit history

This establishes the foundation for a reproducible and traceable QIT contract ecosystem.

## 15. Future Automation

QuantumRegistry v0.3 is designed to support future automation through a QIT deployment and artifact management system.

The intended workflow is:

```text
Source
   |
   v
Compile
   |
   v
Test
   |
   v
Deploy
   |
   v
Collect Artifacts
   |
   v
Generate Manifest
   |
   v
Hash Evidence
   |
   v
Register Contract
   |
   v
Archive Evidence
   |
   v
Verify
```

The objective is to eliminate manual collection of deployment evidence and reduce the risk of losing critical Genesis artifacts.

## 16. Design Principle

QuantumRegistry is not merely an address book.

It is a modern Master Registry designed to preserve the identity, provenance, integrity, governance, lifecycle, and historical evidence of the QIT digital infrastructure.

Every contract should leave a clear and verifiable digital trail from Genesis to its final lifecycle state.

---

## Implementation boundary

This document records the v0.3 design. It does not, by itself, establish that the described contract, schema validator, artifact collector, manifest generator, automation, or production registry has been implemented, tested, or deployed. Those claims require separate implementation artifacts and evidence.
