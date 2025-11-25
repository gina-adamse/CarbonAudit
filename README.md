# CarbonAudit

A blockchain-based smart contract system for automated carbon credit verification and third-party audit processes on the Stacks blockchain. This project provides transparent, immutable tracking of carbon credits from issuance through verification, auditing, transfer, and retirement.

## Overview

CarbonAudit automates the complete lifecycle of carbon credits on-chain, enabling transparent verification processes and third-party audits. The contract ensures accountability through authorized auditors, immutable audit records, and verifiable ownership tracking.

## Features

### Carbon Credit Management
- Register new carbon credits with project details and metadata
- Track credit status throughout lifecycle (pending, verified, rejected, retired)
- Immutable record of issuance date and issuer information
- Support for metadata URIs linking to off-chain documentation
- Ownership tracking and transfer capabilities

### Verification System
- Authorization system for verified auditors
- Multi-stage verification process for carbon credits
- Timestamp recording of verification actions
- Verifier attribution for accountability
- Status-based workflow enforcement

### Third-Party Auditing
- Comprehensive audit record creation and storage
- Rating system (0-100 scale) for credit quality assessment
- Compliance tracking with detailed findings documentation
- Auditor performance statistics and metrics
- Historical audit trail for each carbon credit

### Access Control
- Contract owner-controlled auditor authorization
- Permission-based verification and audit submission
- Owner-restricted credit retirement and transfers
- Auditor activation and deactivation management

## Technical Specifications

**Blockchain:** Stacks
**Language:** Clarity
**Contract Version:** 1.0.0
**Clarity Version:** 3
**Epoch:** Latest

### Data Structures

#### Carbon Credit
- `credit-id`: Unique identifier
- `issuer`: Principal address of credit issuer
- `project-name`: ASCII string (max 100 characters)
- `amount-tons`: Credit amount in tons (uint)
- `issue-date`: Block height at issuance
- `status`: Current status code (0-3)
- `verifier`: Optional principal of verifying auditor
- `verification-date`: Optional block height of verification
- `metadata-uri`: ASCII string (max 256 characters)

#### Authorized Auditor
- `auditor`: Principal address
- `name`: Auditor name (max 100 characters)
- `certification`: Certification details (max 100 characters)
- `authorized-date`: Block height at authorization
- `is-active`: Active status boolean

#### Audit Record
- `audit-id`: Unique identifier
- `credit-id`: Associated credit ID
- `auditor`: Principal address of auditor
- `audit-date`: Block height of audit
- `rating`: Quality rating (0-100)
- `findings`: Detailed findings (max 500 characters)
- `is-compliant`: Compliance status boolean

### Status Codes
- `STATUS-PENDING` (0): Newly registered, awaiting verification
- `STATUS-VERIFIED` (1): Verified by authorized auditor
- `STATUS-REJECTED` (2): Rejected during verification
- `STATUS-RETIRED` (3): Retired from circulation

### Error Codes
- `ERR-NOT-AUTHORIZED` (100): Caller lacks required permissions
- `ERR-ALREADY-EXISTS` (101): Resource already exists
- `ERR-NOT-FOUND` (102): Resource not found
- `ERR-INVALID-STATUS` (103): Invalid status for operation
- `ERR-INVALID-AMOUNT` (104): Invalid amount specified
- `ERR-ALREADY-VERIFIED` (105): Credit already verified
- `ERR-NOT-AUDITOR` (106): Caller is not an authorized auditor
- `ERR-AUDIT-EXISTS` (107): Audit already exists
- `ERR-INVALID-RATING` (108): Rating outside valid range

## Installation

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) (latest version)
- [Node.js](https://nodejs.org/) (v16 or higher)
- [Git](https://git-scm.com/)

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd CarbonAudit
```

2. Navigate to the contract directory:
```bash
cd CarbonAudit_contract
```

3. Install dependencies (if applicable):
```bash
npm install
```

4. Verify contract integrity:
```bash
clarinet check
```

5. Run tests:
```bash
clarinet test
```

## Usage Examples

### Register a Carbon Credit

```clarity
(contract-call? .CarbonAudit register-carbon-credit
    "Solar Farm Project 2024"
    u1000
    "ipfs://QmX...abc123"
)
;; Returns: (ok u1) - credit ID
```

### Authorize an Auditor

```clarity
(contract-call? .CarbonAudit authorize-auditor
    'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM
    "Green Certification Agency"
    "ISO 14064-3"
)
;; Returns: (ok true)
```

### Verify a Carbon Credit

```clarity
(contract-call? .CarbonAudit verify-credit
    u1
    true
)
;; Returns: (ok true) - credit approved
```

### Submit an Audit

```clarity
(contract-call? .CarbonAudit submit-audit
    u1
    u85
    "Project meets all compliance standards. Minor documentation improvements suggested."
    true
)
;; Returns: (ok u1) - audit ID
```

### Transfer Credit Ownership

```clarity
(contract-call? .CarbonAudit transfer-credit
    u1
    'ST2CY5V39NHDPWSXMW9QDT3HC3GD6Q6XX4CFRK9AG
)
;; Returns: (ok true)
```

### Retire a Carbon Credit

```clarity
(contract-call? .CarbonAudit retire-credit u1)
;; Returns: (ok true)
```

## Contract Functions Documentation

### Public Functions

#### `register-carbon-credit`
Registers a new carbon credit in the system.

**Parameters:**
- `project-name` (string-ascii 100): Name of the carbon offset project
- `amount-tons` (uint): Amount of CO2 offset in tons
- `metadata-uri` (string-ascii 256): URI to additional project metadata

**Returns:** `(ok uint)` with the new credit ID

**Constraints:**
- Amount must be greater than 0
- Callable by any principal

#### `authorize-auditor`
Authorizes a third-party auditor to verify credits and submit audits.

**Parameters:**
- `auditor` (principal): Address of the auditor to authorize
- `name` (string-ascii 100): Auditor's name or organization
- `certification` (string-ascii 100): Certification details

**Returns:** `(ok true)` on success

**Constraints:**
- Only callable by contract owner
- Initializes auditor statistics

#### `deactivate-auditor`
Deactivates an authorized auditor, preventing future verifications.

**Parameters:**
- `auditor` (principal): Address of the auditor to deactivate

**Returns:** `(ok true)` on success

**Constraints:**
- Only callable by contract owner
- Auditor must exist

#### `verify-credit`
Verifies or rejects a pending carbon credit.

**Parameters:**
- `credit-id` (uint): ID of the credit to verify
- `approve` (bool): true to verify, false to reject

**Returns:** `(ok bool)` reflecting the approval decision

**Constraints:**
- Only callable by active authorized auditors
- Credit must be in pending status
- Records verifier and verification timestamp

#### `submit-audit`
Submits a detailed audit record for a carbon credit.

**Parameters:**
- `credit-id` (uint): ID of the credit being audited
- `rating` (uint): Quality rating from 0-100
- `findings` (string-ascii 500): Detailed audit findings
- `is-compliant` (bool): Whether credit meets compliance standards

**Returns:** `(ok uint)` with the new audit ID

**Constraints:**
- Only callable by active authorized auditors
- Rating must be between 0-100
- Updates auditor statistics

#### `retire-credit`
Retires a carbon credit, removing it from circulation.

**Parameters:**
- `credit-id` (uint): ID of the credit to retire

**Returns:** `(ok true)` on success

**Constraints:**
- Only callable by credit owner
- Credit must be verified
- Irreversible operation

#### `transfer-credit`
Transfers ownership of a carbon credit to a new owner.

**Parameters:**
- `credit-id` (uint): ID of the credit to transfer
- `new-owner` (principal): Address of the new owner

**Returns:** `(ok true)` on success

**Constraints:**
- Only callable by current owner
- Credit must be verified
- Does not transfer retired credits

### Read-Only Functions

#### `get-credit-details`
Retrieves complete information about a carbon credit.

**Parameters:**
- `credit-id` (uint): ID of the credit

**Returns:** `(ok (optional {...}))` with credit data

#### `get-credit-owner`
Retrieves the current owner of a carbon credit.

**Parameters:**
- `credit-id` (uint): ID of the credit

**Returns:** `(ok (optional {owner: principal}))`

#### `get-auditor-info`
Retrieves information about an authorized auditor.

**Parameters:**
- `auditor` (principal): Address of the auditor

**Returns:** `(ok (optional {...}))` with auditor data

#### `get-audit-record`
Retrieves a specific audit record.

**Parameters:**
- `audit-id` (uint): ID of the audit

**Returns:** `(ok (optional {...}))` with audit data

#### `get-auditor-stats`
Retrieves performance statistics for an auditor.

**Parameters:**
- `auditor` (principal): Address of the auditor

**Returns:** `(ok (optional {total-audits: uint, compliant-audits: uint}))`

#### `is-authorized-auditor`
Checks if an address is an active authorized auditor.

**Parameters:**
- `auditor` (principal): Address to check

**Returns:** `(ok bool)` indicating active auditor status

#### `get-total-credits`
Returns the total number of carbon credits registered.

**Returns:** `(ok uint)` with the count

#### `get-total-audits`
Returns the total number of audits performed.

**Returns:** `(ok uint)` with the count

#### `get-contract-owner`
Returns the address of the contract owner.

**Returns:** `(ok principal)` with the owner address

## Deployment Guide

### Development Environment (Devnet)

1. Start Clarinet console:
```bash
clarinet console
```

2. Deploy the contract:
```clarity
(contract-call? .CarbonAudit get-contract-owner)
```

3. Test contract functions in the REPL environment.

### Testnet Deployment

1. Configure your testnet settings in `settings/Testnet.toml`

2. Deploy using Clarinet:
```bash
clarinet deployments generate --testnet
clarinet deployments apply --testnet
```

3. Verify deployment:
```bash
clarinet deployments check --testnet
```

### Mainnet Deployment

1. Review and update `settings/Mainnet.toml` with production parameters

2. Audit the contract thoroughly before deployment

3. Deploy to mainnet:
```bash
clarinet deployments generate --mainnet
clarinet deployments apply --mainnet
```

4. Verify the deployed contract address and test with small transactions first

### Post-Deployment Steps

1. **Authorize Initial Auditors**: Call `authorize-auditor` for trusted verification entities
2. **Document Contract Address**: Record the deployed contract principal for integration
3. **Set Up Monitoring**: Implement event monitoring for critical operations
4. **Test Integration**: Verify frontend/backend integration with deployed contract
5. **Backup Keys**: Securely store contract owner private keys

## Security Notes

### Access Control
- The contract owner has exclusive authority to authorize and deactivate auditors
- Only authorized, active auditors can verify credits and submit audits
- Credit owners have exclusive rights to transfer and retire their credits
- All authorization checks are enforced at the contract level

### Data Integrity
- All records are immutable once written to the blockchain
- Status transitions are enforced (e.g., only pending credits can be verified)
- Ownership changes are atomic and require current owner authorization
- Credit retirement is irreversible and permanently changes status

### Validation
- Amount validation ensures credits cannot be registered with zero tons
- Rating validation restricts audit ratings to 0-100 range
- Status validation prevents invalid state transitions
- Auditor activation status is checked before allowing verifications

### Best Practices
- **Contract Owner Key Security**: Store the contract owner private key in a hardware wallet or secure key management system
- **Auditor Vetting**: Thoroughly verify auditor credentials before authorization
- **Metadata Verification**: Ensure metadata URIs point to immutable storage (e.g., IPFS)
- **Regular Audits**: Periodically review authorized auditor list and deactivate inactive auditors
- **Transaction Testing**: Test all transactions on testnet before mainnet execution
- **Rate Limiting**: Consider implementing rate limits in frontend applications
- **Event Monitoring**: Monitor contract events for suspicious activity

### Known Considerations
- The contract does not implement credit splitting or merging functionality
- Ownership transfers do not include price mechanisms (implement externally)
- Audit records are append-only; no update or deletion functionality
- No automated auditor credential verification (manual process)
- Block height is used for timestamps (not wall clock time)

### Upgradeability
This contract does not include upgradeability features. Any modifications require deploying a new contract version and migrating data. Consider this limitation when planning long-term deployments.

## License

This project is provided as-is for use on the Stacks blockchain. Review the license file for complete terms and conditions.

## Contributing

Contributions are welcome. Please ensure all changes include appropriate tests and documentation updates.

## Support

For issues, questions, or contributions, please open an issue in the project repository.

---

**Version:** 1.0.0
**Last Updated:** 2024
**Blockchain:** Stacks
**Language:** Clarity
