Welcome to the erc1400-tokenization-platform wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ERC-1400 Tokenization Platform – Database Schema</h1><h2>Overview</h2><p>The <strong>ERC-1400 Tokenization Platform</strong> uses PostgreSQL as its primary persistence layer. The database schema has been designed to support the regulatory, compliance, and operational requirements of security token issuance and transfers under the ERC-1400 standard.</p><p>The platform separates <strong>on-chain operations</strong> (smart contracts) from <strong>off-chain business logic</strong>, allowing the system to enforce:</p><ul><li><p>Investor KYC/AML verification</p></li><li><p>Wallet whitelisting</p></li><li><p>Geographic restrictions</p></li><li><p>Partitioned ownership</p></li><li><p>Transfer validation</p></li><li><p>Multi-signature approvals</p></li><li><p>Audit logging</p></li><li><p>Regulatory compliance workflows</p></li></ul><hr><h1>Database Entity Relationship Diagram</h1><pre><code class="language-text">Token
 ├── TokenPartition
 └── TransferRequest
         ├── Investor (Sender)
         ├── Investor (Receiver)
         └── MultisigRequest
                  └── MultisigApproval
                           └── User

Investor
 └── Wallet

User
 └── AuditLog
</code></pre><hr><h1>Token</h1><p>The <code inline="">Token</code> table represents an ERC-1400 security token issued by the platform.</p>
Column | Type | Description
-- | -- | --
id | UUID | Primary key
symbol | varchar | Token ticker symbol
name | varchar | Token name
tokenType | varchar | Security asset type
contractAddress | varchar | Smart contract address
chain | varchar | Blockchain network
totalSupply | numeric | Total token supply
paused | boolean | Whether transfers are paused
requiresKyc | boolean | KYC requirement flag
createdAt | timestamp | Creation timestamp
updatedAt | timestamp | Last update timestamp

<hr><h2>Example Audit Record</h2><pre><code class="language-json">{
    "action": "TRANSFER_APPROVED",
    "entityType": "TransferRequest",
    "entityId": "2c7b74f2",
    "metadata": {
        "amount": 100000,
        "approver": "compliance@company.com",
        "requiredApprovals": 3
    }
}
</code></pre><hr><h1>Complete Business Workflow</h1><pre><code class="language-text">Investor Registration
            ↓
KYC / AML Verification
            ↓
Wallet Registration
            ↓
Wallet Whitelisting
            ↓
Token Issuance
            ↓
Partition Assignment
            ↓
Transfer Request
            ↓
Compliance Validation
            ↓
Multisig Approval
            ↓
Smart Contract Execution
            ↓
Blockchain Settlement
            ↓
Audit Logging
</code></pre><hr><h1>Database Design Principles</h1><p>The database schema was designed around the core principles of ERC-1400 security tokenization:</p><h3>Compliance First</h3><ul><li><p>KYC enforcement</p></li><li><p>AML validation</p></li><li><p>Jurisdiction restrictions</p></li><li><p>Transfer eligibility checks</p></li></ul><h3>Regulatory Controls</h3><ul><li><p>Token partitioning</p></li><li><p>Lockup periods</p></li><li><p>Geographic restrictions</p></li><li><p>Wallet whitelisting</p></li></ul><h3>Governance</h3><ul><li><p>Multi-signature approvals</p></li><li><p>Role-based authorization</p></li><li><p>Separation of duties</p></li></ul><h3>Auditability</h3><ul><li><p>Immutable audit records</p></li><li><p>Approval history</p></li><li><p>Transfer history</p></li><li><p>Compliance evidence</p></li></ul><h3>Blockchain Integration</h3><ul><li><p>ERC-1400 compatible</p></li><li><p>Smart contract synchronization</p></li><li><p>On-chain/off-chain separation</p></li><li><p>Multi-chain support</p></li></ul><hr><h1>Future Extensions</h1><p>The current schema can be extended with additional entities:</p><pre><code class="language-text">BlockchainTransaction
TransferRestrictionRule
Document
Custodian
EscrowAccount
CorporateAction
DividendDistribution
Snapshot
SanctionsList
OracleEvent
RegulatoryReport
</code></pre><p>These future modules would support:</p><ul><li><p>Forced transfers</p></li><li><p>Corporate actions</p></li><li><p>Dividends</p></li><li><p>Shareholder snapshots</p></li><li><p>Regulatory reporting</p></li><li><p>Custody services</p></li><li><p>Oracle integrations</p></li><li><p>Advanced compliance rules</p></li></ul><hr><h1>Architecture Summary</h1><pre><code class="language-text">                    ERC-1400 Token
                           │
                           ▼
                    Token Partitions
                           │
                           ▼
                     Investors
                           │
                           ▼
                      Wallets
                           │
                           ▼
                  Transfer Requests
                           │
                           ▼
                Compliance Engine
                           │
                           ▼
                 Multisig Workflow
                           │
                           ▼
                  Smart Contracts
                           │
                           ▼
                    Blockchain
                           │
                           ▼
                     Audit Logs
</code></pre><p>This schema provides a solid foundation for building a fully compliant ERC-1400 security token issuance and transfer platform while maintaining regulatory compliance, operational security, and blockchain interoperability.</p></body></html><!--EndFragment-->
</body>
</html>

<img width="1282" height="801" alt="tokenization_permission_api - tokenization_permission_api - public - Token" src="https://github.com/user-attachments/assets/ed981c69-f3e8-48c8-9f86-3688d1fcfc0c" />



<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tokenization Permission API</h1><h2>Overview</h2><p>The <strong>Tokenization Permission API</strong> is the backend service responsible for enforcing the business, compliance, and governance rules required by the ERC-1400 tokenization platform.</p><p>The API exposes endpoints for:</p><ul><li><p>Authentication and authorization</p></li><li><p>Investor onboarding</p></li><li><p>Wallet management</p></li><li><p>Security token issuance</p></li><li><p>KYC validation</p></li><li><p>Transfer validation</p></li><li><p>Multi-signature approvals</p></li><li><p>ERC-1400 compliant transfer workflows</p></li></ul><p>The API is documented using <strong>Swagger/OpenAPI 3.0</strong>, allowing developers to test and explore endpoints interactively.</p><hr><h1>Authentication</h1><p>The API uses <strong>JWT Bearer Authentication</strong>.</p><p>Authentication flow:</p><pre><code class="language-text">Register User
        ↓
Login
        ↓
Receive JWT Token
        ↓
Authorize in Swagger
        ↓
Access Protected Endpoints
</code></pre><p>Protected endpoints display the lock icon in Swagger.</p><p>Example:</p><pre><code class="language-http">Authorization: Bearer eyJhbGc...
</code></pre><hr><h1>API Modules</h1><p>The API is organized into the following business domains:</p>
Module | Purpose
-- | --
Health | Service monitoring
Authentication | User registration and login
Investors | Investor management
Wallets | Blockchain wallet management
Tokens | ERC-1400 token management
KYC | Compliance validation
Transfers | Transfer validation and execution
Multisig | Approval workflows

<hr><h1>Health Endpoint</h1><h2>GET /health</h2><p>Performs a service health check.</p><h3>Purpose</h3><p>Used by:</p><ul><li><p>Kubernetes probes</p></li><li><p>Docker health checks</p></li><li><p>Load balancers</p></li><li><p>Monitoring systems</p></li></ul><h3>Example Response</h3><pre><code class="language-json">{
    "status": "healthy"
}
</code></pre><hr><h1>Authentication Module</h1><p>Authentication endpoints allow platform users to register and obtain JWT access tokens.</p><hr><h2>POST /auth/register</h2><p>Registers a new platform user.</p><h3>Example Request</h3><pre><code class="language-json">{
    "email": "admin@tokenization.com",
    "password": "Password123!",
    "fullName": "Platform Administrator",
    "role": "ADMIN"
}
</code></pre><h3>Example Response</h3><pre><code class="language-json">{
    "id": "uuid",
    "email": "admin@tokenization.com"
}
</code></pre><hr><h2>POST /auth/login</h2><p>Authenticates a user and returns a JWT token.</p><h3>Example Request</h3><pre><code class="language-json">{
    "email": "admin@tokenization.com",
    "password": "Password123!"
}
</code></pre><h3>Example Response</h3><pre><code class="language-json">{
    "token": "eyJhbGc..."
}
</code></pre><hr><h1>Investor Module</h1><p>Investors represent token holders and are subject to KYC/AML validation.</p><hr><h2>GET /investors</h2><p>Returns all registered investors.</p><h3>Example Response</h3><pre><code class="language-json">[
    {
        "id": "uuid",
        "name": "John Smith",
        "countryCode": "US",
        "kycStatus": "APPROVED",
        "riskScore": 20
    }
]
</code></pre><hr><h2>POST /investors</h2><p>Creates a new investor.</p><h3>Example Request</h3><pre><code class="language-json">{
    "name": "John Smith",
    "countryCode": "US",
    "email": "john@email.com"
}
</code></pre><h3>Business Rules</h3><ul><li><p>Email must be unique</p></li><li><p>Country code must be valid</p></li><li><p>Investor starts with pending KYC status</p></li></ul><hr><h1>Wallet Module</h1><p>Wallets represent blockchain accounts associated with investors.</p><hr><h2>GET /wallets</h2><p>Returns all registered wallets.</p><hr><h2>POST /wallets</h2><p>Registers a blockchain wallet.</p><h3>Example Request</h3><pre><code class="language-json">{
    "address": "0x123456789",
    "chain": "Ethereum",
    "investorId": "uuid"
}
</code></pre><h3>Business Rules</h3><ul><li><p>Wallet addresses must be unique</p></li><li><p>Wallet ownership is linked to an investor</p></li><li><p>Wallets can be whitelisted or blocked</p></li></ul><hr><h1>Token Module</h1><p>Represents ERC-1400 security tokens issued by the platform.</p><hr><h2>GET /tokens</h2><p>Returns all registered tokens.</p><hr><h2>POST /tokens</h2><p>Creates a new security token.</p><h3>Example Request</h3><pre><code class="language-json">{
    "symbol": "ACME",
    "name": "ACME Equity Token",
    "tokenType": "Equity",
    "chain": "Ethereum",
    "totalSupply": 1000000
}
</code></pre><h3>Business Rules</h3><ul><li><p>Token symbols must be unique</p></li><li><p>Total supply must be positive</p></li><li><p>ERC-1400 restrictions can be configured</p></li></ul><hr><h1>KYC Module</h1><p>The KYC service validates investor compliance requirements.</p><hr><h2>POST /kyc/{investorId}/simulate-check</h2><p>Simulates a KYC verification.</p><h3>Validation Rules</h3><p>Checks include:</p><ul><li><p>Country restrictions</p></li><li><p>AML score</p></li><li><p>Identity verification</p></li><li><p>Regulatory restrictions</p></li></ul><h3>Example Response</h3><pre><code class="language-json">{
    "status": "APPROVED",
    "riskScore": 15
}
</code></pre><hr><h1>Transfer Module</h1><p>The transfer engine implements ERC-1400 transfer restrictions and compliance validation.</p><hr><h2>POST /transfers/validate</h2><p>Validates a proposed token transfer.</p><h3>Example Request</h3><pre><code class="language-json">{
    "tokenId": "uuid",
    "partitionId": "uuid",
    "fromInvestorId": "uuid",
    "toInvestorId": "uuid",
    "amount": 1000
}
</code></pre><hr><h2>Validation Rules</h2><p>The transfer engine validates:</p><ul><li><p>Sender KYC</p></li><li><p>Receiver KYC</p></li><li><p>Wallet whitelist</p></li><li><p>AML score</p></li><li><p>Country restrictions</p></li><li><p>Token pause state</p></li><li><p>Partition restrictions</p></li><li><p>Lockup periods</p></li><li><p>Investor eligibility</p></li></ul><hr><h3>Example Response</h3><pre><code class="language-json">{
    "allowed": true,
    "validationCode": "SUCCESS"
}
</code></pre><hr><h2>POST /transfers/requests</h2><p>Creates a transfer request requiring approval.</p><h3>Workflow</h3><pre><code class="language-text">Create Request
       ↓
Validate Compliance
       ↓
Create Multisig Request
       ↓
Wait For Approval
       ↓
Execute Transfer
</code></pre><hr><h2>GET /transfers/requests</h2><p>Returns all transfer requests.</p><h3>Example Response</h3><pre><code class="language-json">[
    {
        "id": "uuid",
        "status": "PENDING",
        "amount": 10000
    }
]
</code></pre><hr><h1>Multisig Module</h1><p>The multisig module provides governance and approval workflows.</p><hr><h2>POST /multisig/{id}/approvals</h2><p>Allows administrators to approve or reject transfers.</p><h3>Example Request</h3><pre><code class="language-json">{
    "approved": true,
    "comment": "Compliance approved"
}
</code></pre><h3>Workflow</h3><pre><code class="language-text">Transfer Request
        ↓
Compliance Approval
        ↓
Legal Approval
        ↓
Administrator Approval
        ↓
Execution Ready
</code></pre><hr><h2>POST /multisig/{id}/execute</h2><p>Executes an approved transfer.</p><h3>Preconditions</h3><ul><li><p>Required approvals reached</p></li><li><p>Transfer validation successful</p></li><li><p>Compliance checks passed</p></li></ul><h3>Example Response</h3><pre><code class="language-json">{
    "status": "EXECUTED"
}
</code></pre><hr><h1>Complete Business Workflow</h1><pre><code class="language-text">User Login
        ↓
Create Investor
        ↓
Register Wallet
        ↓
Perform KYC
        ↓
Create Token
        ↓
Submit Transfer
        ↓
Validate ERC-1400 Rules
        ↓
Create Multisig Request
        ↓
Approve Transfer
        ↓
Execute Transfer
        ↓
Audit Log
</code></pre><hr><h1>Security Model</h1><p>The API implements several layers of security:</p><h2>Authentication</h2><ul><li><p>JWT Bearer tokens</p></li><li><p>Password hashing</p></li><li><p>Role-based access control</p></li></ul><h2>Authorization</h2><p>Supported roles:</p><pre><code class="language-text">ADMIN
COMPLIANCE
OPERATOR
AUDITOR
</code></pre><h2>Compliance Controls</h2><ul><li><p>KYC enforcement</p></li><li><p>AML verification</p></li><li><p>Country restrictions</p></li><li><p>Wallet whitelisting</p></li><li><p>Token pausing</p></li><li><p>Partition restrictions</p></li><li><p>Multi-signature approvals</p></li></ul><hr><h1>API Design Principles</h1><p>The API was designed according to the following principles:</p><ul><li><p>RESTful architecture</p></li><li><p>JWT authentication</p></li><li><p>Role-based authorization</p></li><li><p>ERC-1400 compliance</p></li><li><p>Separation of concerns</p></li><li><p>Auditability</p></li><li><p>Regulatory compliance</p></li><li><p>Blockchain interoperability</p></li><li><p>OpenAPI 3.0 documentation</p></li><li><p>Enterprise security practices</p></li></ul><hr><h1>High-Level Architecture</h1><pre><code class="language-text">                Frontend
                    │
                    ▼
             Swagger UI
                    │
                    ▼
        Tokenization Permission API
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
   Authentication  Compliance  Multisig
        │           │           │
        └───────────┼───────────┘
                    ▼
             PostgreSQL
                    │
                    ▼
             ERC-1400 Smart
               Contracts
                    │
                    ▼
               Blockchain
</code></pre><p>The Tokenization Permission API serves as the compliance and governance layer sitting between the frontend applications and the ERC-1400 smart contracts, ensuring that all token operations satisfy regulatory and business requirements before execution on-chain.</p></body></html><!--EndFragment-->
</body>
</html>

<img width="1196" height="981" alt="image" src="https://github.com/user-attachments/assets/6690f8ae-7dd1-4805-92c5-d842b0261014" />

