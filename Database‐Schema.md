<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Database Schema</h1><h2>Overview</h2><p>The platform uses <strong>PostgreSQL</strong> to store tokenization, compliance, investor, wallet, transfer, multisignature, and audit data.</p><p>The schema supports a regulated ERC-1400-style security token platform where transfer eligibility is validated before execution.</p><hr><h1>Entity Relationship Overview</h1><pre><code class="language-text">Token
 ├── TokenPartition
 └── TransferRequest
         ├── Investor as Sender
         ├── Investor as Receiver
         └── MultisigRequest
                  └── MultisigApproval
                           └── User

Investor
 └── Wallet

User
 └── AuditLog
</code></pre><hr><h1>Main Tables</h1><h2>Token</h2><p>Stores security token definitions.</p>
Column | Description
-- | --
id | Primary key
symbol | Token ticker symbol
name | Token name
tokenType | Type of tokenized asset
contractAddress | Smart contract address
chain | Blockchain network
totalSupply | Total issued supply
paused | Indicates if transfers are paused
requiresKyc | Indicates if KYC is required
createdAt | Creation timestamp
updatedAt | Last update timestamp

<hr><h1>Relationship Details</h1><h2>Token to TokenPartition</h2><pre><code class="language-text">Token 1 ─── * TokenPartition
</code></pre><p>A token can have multiple partitions. Each partition may apply different transfer restrictions.</p><hr><h2>Token to TransferRequest</h2><pre><code class="language-text">Token 1 ─── * TransferRequest
</code></pre><p>A token can have many transfer requests.</p><hr><h2>TokenPartition to TransferRequest</h2><pre><code class="language-text">TokenPartition 1 ─── * TransferRequest
</code></pre><p>Each transfer request can be linked to a token partition.</p><hr><h2>Investor to Wallet</h2><pre><code class="language-text">Investor 1 ─── * Wallet
</code></pre><p>An investor can own multiple blockchain wallets.</p><hr><h2>Investor to TransferRequest</h2><pre><code class="language-text">Investor 1 ─── * TransferRequest
</code></pre><p>A transfer request references two investors:</p><pre><code class="language-text">fromInvestorId → Sender
toInvestorId   → Receiver
</code></pre><hr><h2>TransferRequest to MultisigRequest</h2><pre><code class="language-text">TransferRequest 1 ─── 1 MultisigRequest
</code></pre><p>A transfer request can require a multisignature approval workflow before execution.</p><hr><h2>MultisigRequest to MultisigApproval</h2><pre><code class="language-text">MultisigRequest 1 ─── * MultisigApproval
</code></pre><p>A multisig request can receive multiple approval decisions.</p><hr><h2>User to MultisigApproval</h2><pre><code class="language-text">User 1 ─── * MultisigApproval
</code></pre><p>A platform user can approve or reject multisig requests.</p><hr><h2>User to AuditLog</h2><pre><code class="language-text">User 1 ─── * AuditLog
</code></pre><p>A user can generate many audit log entries.</p><hr><h1>Transfer Data Flow</h1><pre><code class="language-text">Investor
    ↓
Wallet
    ↓
Token
    ↓
Token Partition
    ↓
Transfer Request
    ↓
Compliance Validation
    ↓
Multisig Request
    ↓
Multisig Approval
    ↓
Execution
    ↓
Audit Log
</code></pre><hr><h1>Compliance Data Flow</h1><pre><code class="language-text">TransferRequest
      ↓
Token.paused
      ↓
Token.requiresKyc
      ↓
Investor.kycStatus
      ↓
Investor.riskScore
      ↓
Wallet.whitelisted
      ↓
Wallet.blocked
      ↓
TokenPartition.lockupUntil
      ↓
TokenPartition.allowedCountries
      ↓
TokenPartition.blockedCountries
      ↓
validationCode / rejectionReason
</code></pre><hr><h1>Example Workflow</h1><pre><code class="language-text">1. Admin creates a token.
2. Admin creates token partitions.
3. Investor is registered.
4. Wallet is added for the investor.
5. KYC check is completed.
6. Transfer request is created.
7. Compliance rules are validated.
8. Multisig request is created.
9. Authorized users approve the request.
10. Transfer is executed.
11. Audit log records the operation.
</code></pre><hr><h1>Design Purpose</h1><p>This database schema is designed to support:</p><ul><li><p>Regulated token issuance</p></li><li><p>ERC-1400-style token partitions</p></li><li><p>Investor compliance</p></li><li><p>KYC/AML validation</p></li><li><p>Wallet whitelisting</p></li><li><p>Transfer restrictions</p></li><li><p>Multisignature governance</p></li><li><p>Auditability</p></li><li><p>PostgreSQL relational integrity</p></li><li><p>Future blockchain integration</p></li></ul><hr></body></html><!--EndFragment-->
</body>
</html>