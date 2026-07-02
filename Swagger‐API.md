<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Swagger API</h1><h2>Overview</h2><p>The <strong>Tokenization Permission API</strong> exposes a RESTful API designed to manage regulated digital asset workflows and ERC-1400 security token operations.</p><p>The API is documented using <strong>Swagger/OpenAPI 3.0</strong>, allowing developers, auditors, and administrators to explore, test, and validate platform functionality interactively.</p><p>The API provides functionality for:</p><ul><li><p>User authentication</p></li><li><p>Investor onboarding</p></li><li><p>Wallet management</p></li><li><p>Security token issuance</p></li><li><p>KYC validation</p></li><li><p>ERC-1400 transfer validation</p></li><li><p>Multisignature approvals</p></li><li><p>Governance workflows</p></li></ul><hr><h1>Swagger UI</h1><p>The API documentation is available through Swagger UI.</p><p><img src="https://chatgpt.com/c/images/swagger-ui.png" alt="Swagger API Overview"></p><p>The Swagger interface provides:</p><ul><li><p>Interactive API testing</p></li><li><p>JWT authentication support</p></li><li><p>Request/response examples</p></li><li><p>Schema validation</p></li><li><p>Endpoint documentation</p></li><li><p>Authorization testing</p></li></ul><hr><h1>API Architecture</h1><pre><code class="language-text">Client Application
         │
         ▼
    Swagger UI
         │
         ▼
Tokenization Permission API
         │
         ▼
Business Services
         │
         ▼
PostgreSQL
         │
         ▼
ERC-1400 Blockchain Layer
</code></pre><hr><h1>Authentication</h1><p>The API uses <strong>JWT Bearer Authentication</strong>.</p><p>Authentication flow:</p><pre><code class="language-text">Register User
        ↓
Login
        ↓
Receive JWT Token
        ↓
Authorize in Swagger
        ↓
Access Protected Endpoints
</code></pre><p>Example authorization header:</p><pre><code class="language-http">Authorization: Bearer eyJhbGc...
</code></pre><p>Most endpoints require authentication and authorization.</p><hr><h1>Health Endpoint</h1><h2>GET /health</h2><p>Checks whether the API service is operational.</p><h3>Purpose</h3><ul><li><p>Health monitoring</p></li><li><p>Docker health checks</p></li><li><p>Kubernetes probes</p></li><li><p>Service validation</p></li></ul><h3>Example Response</h3><pre><code class="language-json">{
    "status": "healthy"
}
</code></pre><hr><h1>Authentication Module</h1><p>The authentication module provides user registration and login functionality.</p><hr><h2>POST /auth/register</h2><p>Registers a new platform user.</p><h3>Example Request</h3><pre><code class="language-json">{
    "email": "admin@company.com",
    "password": "Password123!",
    "fullName": "Platform Administrator",
    "role": "ADMIN"
}
</code></pre><h3>Example Response</h3><pre><code class="language-json">{
    "id": "uuid",
    "email": "admin@company.com"
}
</code></pre><hr><h2>POST /auth/login</h2><p>Authenticates a user and returns a JWT token.</p><h3>Example Request</h3><pre><code class="language-json">{
    "email": "admin@company.com",
    "password": "Password123!"
}
</code></pre><h3>Example Response</h3><pre><code class="language-json">{
    "token": "eyJhbGc..."
}
</code></pre><hr><h1>Investor Module</h1><p>The investor module manages investor registration and compliance information.</p><hr><h2>GET /investors</h2><p>Returns all registered investors.</p><h3>Authorization</h3><p>Required roles:</p><pre><code class="language-text">ADMIN
COMPLIANCE
OPERATOR
</code></pre><hr><h2>POST /investors</h2><p>Creates a new investor.</p><h3>Example Request</h3><pre><code class="language-json">{
    "name": "John Smith",
    "countryCode": "US",
    "email": "john@example.com"
}
</code></pre><h3>Business Rules</h3><ul><li><p>Investor email must be unique</p></li><li><p>Country code must be valid</p></li><li><p>Investor initially requires KYC validation</p></li></ul><hr><h1>Wallet Module</h1><p>The wallet module manages blockchain wallets.</p><hr><h2>GET /wallets</h2><p>Returns all registered wallets.</p><hr><h2>POST /wallets</h2><p>Registers a blockchain wallet.</p><h3>Example Request</h3><pre><code class="language-json">{
    "address": "0x123456789",
    "chain": "Ethereum",
    "investorId": "uuid"
}
</code></pre><h3>Validation</h3><p>The API verifies:</p><ul><li><p>Wallet uniqueness</p></li><li><p>Investor ownership</p></li><li><p>Blockchain network</p></li><li><p>Whitelist status</p></li></ul><hr><h1>Token Module</h1><p>The token module manages ERC-1400 security tokens.</p><hr><h2>GET /tokens</h2><p>Returns all registered tokens.</p><hr><h2>POST /tokens</h2><p>Creates a new token.</p><h3>Example Request</h3><pre><code class="language-json">{
    "symbol": "ACME",
    "name": "ACME Equity Token",
    "tokenType": "Equity",
    "chain": "Ethereum",
    "totalSupply": 1000000
}
</code></pre><h3>Features</h3><p>Supported token capabilities:</p><ul><li><p>Token issuance</p></li><li><p>Transfer restrictions</p></li><li><p>Token pausing</p></li><li><p>KYC enforcement</p></li><li><p>Partition support</p></li></ul><hr><h1>KYC Module</h1><p>The KYC module performs compliance validation.</p><hr><h2>POST /kyc/{investorId}/simulate-check</h2><p>Simulates a KYC verification process.</p><h3>Validation Checks</h3><p>The KYC engine validates:</p><ul><li><p>Identity verification</p></li><li><p>Country restrictions</p></li><li><p>AML score</p></li><li><p>Regulatory eligibility</p></li></ul><h3>Example Response</h3><pre><code class="language-json">{
    "status": "APPROVED",
    "riskScore": 20
}
</code></pre><hr><h1>Transfer Validation Module</h1><p>The transfer engine implements ERC-1400 transfer restrictions.</p><hr><h2>POST /transfers/validate</h2><p>Validates a proposed token transfer.</p><h3>Example Request</h3><pre><code class="language-json">{
    "tokenId": "uuid",
    "partitionId": "uuid",
    "fromInvestorId": "uuid",
    "toInvestorId": "uuid",
    "amount": 1000
}
</code></pre><hr><h2>Validation Flow</h2><pre><code class="language-text">Transfer Request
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
Transfer Decision
</code></pre><hr><h3>Example Response</h3><pre><code class="language-json">{
    "allowed": true,
    "validationCode": "SUCCESS"
}
</code></pre><hr><h1>Transfer Request Module</h1><p>The transfer request module manages transfer approval workflows.</p><hr><h2>POST /transfers/requests</h2><p>Creates a transfer request requiring approval.</p><h3>Workflow</h3><pre><code class="language-text">Create Request
       ↓
Validate Compliance
       ↓
Create Multisig Request
       ↓
Await Approval
       ↓
Execute Transfer
</code></pre><hr><h2>GET /transfers/requests</h2><p>Returns all transfer requests.</p><h3>Example Response</h3><pre><code class="language-json">[
    {
        "id": "uuid",
        "amount": 10000,
        "status": "PENDING"
    }
]
</code></pre><hr><h1>Multisignature Module</h1><p>The multisig module provides governance controls.</p><hr><h2>POST /multisig/{id}/approvals</h2><p>Allows authorized users to approve or reject transfers.</p><h3>Example Request</h3><pre><code class="language-json">{
    "approved": true,
    "comment": "Compliance requirements satisfied."
}
</code></pre><h3>Workflow</h3><pre><code class="language-text">Transfer Request
        ↓
Compliance Approval
        ↓
Legal Approval
        ↓
Administrative Approval
        ↓
Execution Ready
</code></pre><hr><h2>POST /multisig/{id}/execute</h2><p>Executes an approved transfer.</p><h3>Preconditions</h3><ul><li><p>Transfer validated</p></li><li><p>Approval threshold reached</p></li><li><p>Compliance checks completed</p></li></ul><h3>Example Response</h3><pre><code class="language-json">{
    "status": "EXECUTED"
}
</code></pre><hr><h1>Authorization Model</h1><p>The API implements role-based access control.</p><p>Supported roles:</p><pre><code class="language-text">ADMIN
COMPLIANCE
OPERATOR
AUDITOR
</code></pre><p>Permission flow:</p><pre><code class="language-text">Request
     ↓
JWT Validation
     ↓
Role Validation
     ↓
Permission Check
     ↓
Endpoint Access
</code></pre><hr><h1>API Security</h1><p>The API implements several security layers:</p><ul><li><p>JWT authentication</p></li><li><p>Password hashing</p></li><li><p>Role-based authorization</p></li><li><p>KYC validation</p></li><li><p>AML validation</p></li><li><p>Wallet whitelisting</p></li><li><p>Country restrictions</p></li><li><p>Multisignature approvals</p></li><li><p>Audit logging</p></li></ul><hr><h1>Error Handling</h1><p>The API returns standard HTTP status codes.</p>
Status | Description
-- | --
200 | Success
201 | Created
400 | Validation error
401 | Unauthorized
403 | Forbidden
404 | Resource not found
409 | Conflict
500 | Internal server error

<p>Example:</p><pre><code class="language-json">{
    "error": "Investor KYC validation failed"
}
</code></pre><hr><h1>Complete API Workflow</h1><pre><code class="language-text">User Login
        ↓
Create Investor
        ↓
Register Wallet
        ↓
Perform KYC
        ↓
Create Token
        ↓
Validate Transfer
        ↓
Create Transfer Request
        ↓
Multisig Approval
        ↓
Execute Transfer
        ↓
Audit Log
</code></pre><hr><h1>OpenAPI Features</h1><p>The Swagger implementation provides:</p><ul><li><p>OpenAPI 3.0 specification</p></li><li><p>Interactive testing</p></li><li><p>JWT authorization support</p></li><li><p>Request validation</p></li><li><p>Response schemas</p></li><li><p>API discoverability</p></li><li><p>Developer documentation</p></li></ul><hr><h1>API Summary</h1><pre><code class="language-text">Authentication
      │
      ▼
Investors
      │
      ▼
Wallets
      │
      ▼
Tokens
      │
      ▼
KYC Validation
      │
      ▼
Transfer Validation
      │
      ▼
Transfer Requests
      │
      ▼
Multisig Approval
      │
      ▼
Transfer Execution
      │
      ▼
Audit Logging
</code></pre><p>The Tokenization Permission API serves as the compliance, governance, and orchestration layer that sits between client applications and the underlying ERC-1400 blockchain infrastructure, ensuring that all digital asset operations comply with regulatory and business requirements before execution.</p></body></html><!--EndFragment-->
</body>
</html>