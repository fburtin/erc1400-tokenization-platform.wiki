# Architecture

## Overview

The **ERC-1400 Tokenization Platform** is designed as a modular, compliance-first backend architecture that bridges traditional financial controls with blockchain-based security token operations.

The platform separates **off-chain business logic** from **on-chain token execution**, allowing regulatory, compliance, and governance rules to be enforced before any blockchain transaction occurs.

---

# High-Level Architecture

```text
                           ┌──────────────────────┐
                           │      Frontend        │
                           │ React / Web Client   │
                           └──────────┬───────────┘
                                      │
                                      ▼
                           ┌──────────────────────┐
                           │     Swagger UI       │
                           │   OpenAPI 3.0 Docs   │
                           └──────────┬───────────┘
                                      │
                                      ▼
                    ┌────────────────────────────────┐
                    │ Tokenization Permission API    │
                    │      Node.js + Express         │
                    └────────────────────────────────┘
                                      │
          ┌───────────────┬────────────┼──────────────┬──────────────┐
          ▼               ▼            ▼              ▼              ▼
    Authentication    Investors    Wallets        Tokens      Compliance
          │               │            │              │              │
          └───────────────┴────────────┴──────────────┴──────────────┘
                                      │
                                      ▼
                            Transfer Engine
                                      │
                                      ▼
                             Multisig Engine
                                      │
                                      ▼
                            Audit Logging
                                      │
                                      ▼
                              PostgreSQL
                                      │
                                      ▼
                        ERC-1400 Smart Contracts
                                      │
                                      ▼
                             Ethereum Network
```

---

# Architectural Principles

The platform was designed following enterprise software architecture principles:

* Separation of concerns
* Single responsibility principle
* Domain-driven design concepts
* Security by design
* Compliance-first architecture
* Blockchain abstraction
* Auditability
* Extensibility
* Regulatory enforcement

---

# On-Chain vs Off-Chain Responsibilities

One of the fundamental design decisions of the platform is the separation between blockchain execution and business rule enforcement.

## Off-Chain Layer

The backend API handles:

* User authentication
* KYC validation
* AML checks
* Wallet whitelisting
* Country restrictions
* Risk assessment
* Multisignature approvals
* Audit logging
* Transfer validation
* Regulatory workflows

## On-Chain Layer

The blockchain handles:

* Token ownership
* Token balances
* Token issuance
* Token transfers
* Immutable transaction history
* Smart contract execution

---

# Authentication Layer

The authentication subsystem provides:

* JWT authentication
* Password hashing
* Role-based authorization
* Session validation

Supported roles include:

```text
ADMIN
COMPLIANCE
OPERATOR
AUDITOR
```

Authentication flow:

```text
User Login
     ↓
JWT Generation
     ↓
JWT Validation
     ↓
Role Authorization
     ↓
Protected Endpoint Access
```

---

# Investor Management Layer

The investor subsystem manages:

* Investor onboarding
* Identity information
* Country information
* KYC status
* AML risk scoring

Responsibilities:

* Validate investor eligibility
* Maintain compliance records
* Support regulatory audits

---

# Wallet Management Layer

The wallet subsystem manages blockchain addresses.

Features:

* Wallet registration
* Wallet ownership verification
* Wallet whitelisting
* Wallet blacklisting
* Multi-chain support

Validation checks:

```text
Wallet Exists?
        ↓
Belongs To Investor?
        ↓
Whitelisted?
        ↓
Not Blocked?
        ↓
Allowed
```

---

# Token Management Layer

The token subsystem manages ERC-1400 security tokens.

Responsibilities:

* Token creation
* Token configuration
* Token supply management
* Token pause functionality
* Partition management

Supported token types include:

* Equity
* Debt
* Funds
* Real Estate
* Private Securities

---

# ERC-1400 Partition Layer

ERC-1400 introduces partitions, allowing security tokens to be divided into regulatory groups.

Examples:

```text
REG_D
REG_S
LOCKED
COMMON
PREFERRED
```

Each partition can define:

* Country restrictions
* Lockup periods
* Transfer rules
* Eligibility requirements

---

# Compliance Engine

The compliance engine is the core business rules component.

Before any transfer is approved, the engine validates:

* Sender KYC
* Receiver KYC
* AML score
* Country restrictions
* Wallet whitelist
* Token status
* Partition restrictions
* Lockup periods
* Regulatory constraints

Validation flow:

```text
Transfer Request
        ↓
Sender Validation
        ↓
Receiver Validation
        ↓
Wallet Validation
        ↓
Country Validation
        ↓
Partition Validation
        ↓
AML Validation
        ↓
Compliance Result
```

---

# Transfer Engine

The transfer engine coordinates token transfer workflows.

Responsibilities:

* Create transfer requests
* Execute validations
* Generate compliance results
* Trigger multisig approvals
* Record audit events

Transfer lifecycle:

```text
CREATED
    ↓
VALIDATING
    ↓
APPROVED
    ↓
PENDING_MULTISIG
    ↓
EXECUTED
```

Or:

```text
CREATED
    ↓
VALIDATING
    ↓
REJECTED
```

---

# Multisignature Approval Engine

The multisig subsystem provides governance and approval workflows.

Features:

* Multiple approvers
* Approval thresholds
* Approval comments
* Audit history
* Execution authorization

Workflow:

```text
Transfer Request
        ↓
Compliance Review
        ↓
Legal Review
        ↓
Administrative Approval
        ↓
Execution
```

Example:

```text
Required Approvals: 3

Compliance  ✓
Legal       ✓
Admin       ✓

Status: APPROVED
```

---

# Audit Logging System

Every critical operation is recorded.

Examples:

* User logins
* Investor creation
* Wallet registration
* Token issuance
* Transfer validation
* Approval decisions
* Transfer execution

Example:

```json
{
  "actor": "admin@company.com",
  "action": "TRANSFER_APPROVED",
  "entity": "TransferRequest",
  "timestamp": "2026-07-02T15:00:00Z"
}
```

---

# Persistence Layer

The platform uses PostgreSQL as its primary database.

Main entities:

```text
Token
TokenPartition
Investor
Wallet
TransferRequest
MultisigRequest
MultisigApproval
User
AuditLog
```

PostgreSQL provides:

* ACID transactions
* Referential integrity
* JSON support
* High reliability
* Audit persistence

---

# Smart Contract Integration

The platform integrates with ERC-1400 smart contracts.

Blockchain responsibilities:

* Token minting
* Token transfers
* Ownership tracking
* Settlement finality

Backend responsibilities:

* Compliance enforcement
* Approval workflows
* Regulatory controls

---

# Security Architecture

The platform implements multiple security layers:

```text
JWT Authentication
        ↓
Role Authorization
        ↓
KYC Validation
        ↓
AML Validation
        ↓
Wallet Whitelisting
        ↓
Country Restrictions
        ↓
Transfer Validation
        ↓
Multisig Approval
        ↓
Audit Logging
```

---

# Future Architecture Evolution

Planned architectural improvements include:

* Event sourcing
* CQRS
* Kafka event bus
* Redis caching
* OpenTelemetry
* Prometheus
* Grafana
* Kubernetes
* Multi-chain support
* HSM integration
* Oracle feeds
* Custodian integration

---

# Architecture Summary

```text
                     Client Applications
                               │
                               ▼
                        Swagger / REST API
                               │
                               ▼
                  Tokenization Permission API
                               │
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
    Authentication       Compliance          Governance
          │                    │                    │
          └────────────────────┼────────────────────┘
                               ▼
                       Transfer Engine
                               │
                               ▼
                       Multisig Engine
                               │
                               ▼
                         PostgreSQL
                               │
                               ▼
                    ERC-1400 Smart Contracts
                               │
                               ▼
                         Ethereum Network
```

This architecture provides a scalable, secure, and compliance-oriented foundation for implementing regulated digital asset and security token platforms based on the ERC-1400 standard.
