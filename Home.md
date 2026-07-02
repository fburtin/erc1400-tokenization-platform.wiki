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



Swagger UI:

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/96861fb8-cd38-40e5-b697-b5158cff6b0b" />

