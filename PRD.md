# Product Requirements Document (PRD)
# SmartBank - Modular Banking Backend System

## Document Information
- **Version:** 1.0
- **Date:** December 2024
- **Author:** Development Team

---

## 1. Executive Summary

SmartBank is a secure, scalable backend system designed to support core banking operations including account management, transactions, loan processing, and fraud detection. The system provides a comprehensive REST API backend built with FastAPI and a React-based frontend for user interaction.

---

## 2. Objectives

### Primary Objectives
- Build a secure banking backend supporting core operations
- Implement role-based access control for different user types
- Provide real-time fraud detection capabilities
- Ensure audit compliance with comprehensive logging
- Deliver a responsive web frontend for customers and administrators

### Success Metrics
- 99.9% uptime for core banking operations
- Sub-200ms response time for standard API calls
- Zero security vulnerabilities in OWASP Top 10
- 100% audit trail coverage for financial transactions

---

## 3. Stakeholders & Actors

### 3.1 Customer
**Description:** End-users who use the banking services

**Capabilities:**
- Register and complete KYC verification
- Create and manage bank accounts (Savings, Current, FD)
- Perform money transfers
- Apply for loans and track EMI payments
- View account statements and transaction history
- Access personal dashboard with financial summaries

### 3.2 Bank Admin
**Description:** Bank employees managing operations

**Capabilities:**
- Review and approve/reject loan applications
- Manage customer accounts (activate, suspend, close)
- Review flagged/suspicious transactions
- Access administrative dashboard
- Generate operational reports

### 3.3 Auditor
**Description:** Compliance officers reviewing system activity

**Capabilities:**
- Access comprehensive audit logs
- Review all system activities
- Generate compliance reports
- Export audit data for external review

---

## 4. Functional Requirements

### 4.1 User Registration & KYC (FR-001)

**Trigger:** Customer initiates sign-up

**Requirements:**
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-001.1 | System shall collect personal details (name, email, phone, address, DOB) | High |
| FR-001.2 | System shall validate email uniqueness | High |
| FR-001.3 | System shall hash passwords using bcrypt with minimum 12 rounds | High |
| FR-001.4 | System shall support KYC document upload (simulated) | Medium |
| FR-001.5 | System shall assign customer role upon registration | High |
| FR-001.6 | System shall send email verification (simulated) | Low |

**Validation Rules:**
- Email: Valid format, unique in system
- Password: Minimum 8 characters, 1 uppercase, 1 lowercase, 1 number, 1 special character
- Phone: Valid format (10+ digits)
- DOB: User must be 18+ years old

**API Endpoints:**
- `POST /api/v1/auth/register` - User registration
- `POST /api/v1/auth/login` - User login
- `POST /api/v1/auth/refresh` - Token refresh
- `POST /api/v1/auth/logout` - User logout
- `GET /api/v1/users/me` - Get current user profile
- `PUT /api/v1/users/me` - Update user profile
- `POST /api/v1/users/kyc` - Submit KYC documents

---

### 4.2 Account Creation (FR-002)

**Trigger:** Customer requests a new bank account

**Requirements:**
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-002.1 | System shall support account types: Savings, Current, Fixed Deposit | High |
| FR-002.2 | System shall generate unique 12-digit account numbers | High |
| FR-002.3 | System shall validate minimum initial deposit per account type | High |
| FR-002.4 | System shall set interest rates based on account type | Medium |
| FR-002.5 | System shall allow multiple accounts per customer | Medium |

**Account Type Configuration:**
| Type | Min. Deposit | Interest Rate | Daily Limit |
|------|-------------|---------------|-------------|
| Savings | $100 | 4.0% p.a. | $10,000 |
| Current | $500 | 0.0% p.a. | $50,000 |
| Fixed Deposit | $1,000 | 7.0% p.a. | N/A |

**API Endpoints:**
- `POST /api/v1/accounts` - Create new account
- `GET /api/v1/accounts` - List user's accounts
- `GET /api/v1/accounts/{id}` - Get account details
- `GET /api/v1/accounts/{id}/balance` - Get account balance
- `PUT /api/v1/accounts/{id}/status` - Update account status (Admin)

---

### 4.3 Money Transfer (FR-003)

**Trigger:** Customer initiates a fund transfer

**Requirements:**
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-003.1 | System shall validate sender has sufficient balance | High |
| FR-003.2 | System shall enforce daily transfer limits | High |
| FR-003.3 | System shall use database transactions for atomicity | High |
| FR-003.4 | System shall log all transfer attempts | High |
| FR-003.5 | System shall support scheduled transfers | Medium |
| FR-003.6 | System shall notify fraud detection on each transfer | High |

**Edge Cases:**
- Insufficient funds → Reject with clear error message
- Daily limit exceeded → Reject with remaining limit info
- Invalid recipient account → Reject with validation error
- Self-transfer → Allow between own accounts only
- Concurrent transfers → Handle with database locks

**API Endpoints:**
- `POST /api/v1/transactions/transfer` - Initiate transfer
- `GET /api/v1/transactions` - List transactions
- `GET /api/v1/transactions/{id}` - Get transaction details
- `POST /api/v1/transactions/schedule` - Schedule future transfer
- `GET /api/v1/transactions/scheduled` - List scheduled transfers
- `DELETE /api/v1/transactions/scheduled/{id}` - Cancel scheduled transfer

---

### 4.4 Loan Application & EMI Calculation (FR-004)

**Trigger:** Customer applies for a loan

**Requirements:**
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-004.1 | System shall support loan types: Personal, Home, Auto | High |
| FR-004.2 | System shall calculate EMI using standard formula | High |
| FR-004.3 | System shall generate amortization schedule | Medium |
| FR-004.4 | System shall require admin approval for loans | High |
| FR-004.5 | System shall track loan repayment status | High |
| FR-004.6 | System shall prevent multiple active loans of same type | Medium |

**EMI Formula:**
```
EMI = (P × r × (1 + r)^n) / ((1 + r)^n - 1)

Where:
P = Principal loan amount
r = Monthly interest rate (annual rate / 12 / 100)
n = Loan tenure in months
```

**Loan Configuration:**
| Type | Min Amount | Max Amount | Interest Rate | Max Tenure |
|------|-----------|-----------|---------------|-----------|
| Personal | $1,000 | $50,000 | 12% p.a. | 60 months |
| Home | $10,000 | $500,000 | 8% p.a. | 360 months |
| Auto | $5,000 | $100,000 | 10% p.a. | 84 months |

**API Endpoints:**
- `POST /api/v1/loans/apply` - Submit loan application
- `GET /api/v1/loans` - List user's loans
- `GET /api/v1/loans/{id}` - Get loan details
- `GET /api/v1/loans/{id}/schedule` - Get EMI schedule
- `POST /api/v1/loans/{id}/repay` - Make EMI payment
- `PUT /api/v1/loans/{id}/status` - Approve/reject loan (Admin)
- `GET /api/v1/loans/pending` - List pending approvals (Admin)

---

### 4.5 Fraud Detection (FR-005)

**Trigger:** Any transaction occurs in the system

**Requirements:**
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-005.1 | System shall analyze transactions for anomalies | High |
| FR-005.2 | System shall flag suspicious transactions | High |
| FR-005.3 | System shall notify admin of flagged transactions | High |
| FR-005.4 | System shall use ML model (Isolation Forest) | Medium |
| FR-005.5 | System shall maintain fraud rules engine | Medium |

**Fraud Detection Rules:**
1. Transaction amount > 3x average transaction amount
2. Multiple transactions (>5) within 1 minute
3. Transaction to new recipient > $5,000
4. Transaction from unusual location/IP
5. Transaction outside normal hours (customizable)

**API Endpoints:**
- `GET /api/v1/fraud/alerts` - List fraud alerts (Admin)
- `GET /api/v1/fraud/alerts/{id}` - Get alert details (Admin)
- `PUT /api/v1/fraud/alerts/{id}` - Resolve alert (Admin)
- `GET /api/v1/fraud/stats` - Get fraud statistics (Admin)

---

### 4.6 Audit Logging (FR-006)

**Trigger:** Any critical operation in the system

**Requirements:**
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-006.1 | System shall log all authentication events | High |
| FR-006.2 | System shall log all financial transactions | High |
| FR-006.3 | System shall log all admin actions | High |
| FR-006.4 | System shall capture user ID, timestamp, action, IP | High |
| FR-006.5 | System shall make logs immutable | High |
| FR-006.6 | System shall restrict log access to auditors | High |

**Logged Events:**
- User login/logout
- Failed login attempts
- Account creation/modification
- All transactions (transfers, deposits, withdrawals)
- Loan applications and status changes
- Admin actions (approvals, suspensions)
- Profile updates
- Password changes

**API Endpoints:**
- `GET /api/v1/audit/logs` - List audit logs (Auditor)
- `GET /api/v1/audit/logs/{id}` - Get log details (Auditor)
- `GET /api/v1/audit/export` - Export logs (Auditor)
- `GET /api/v1/audit/stats` - Get audit statistics (Auditor)

---

### 4.7 Reporting & Dashboard (FR-007)

**Trigger:** User/Admin accesses dashboard

**Requirements:**
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-007.1 | Customer shall view account summary | High |
| FR-007.2 | Customer shall view transaction trends | Medium |
| FR-007.3 | Customer shall view loan repayment status | High |
| FR-007.4 | Admin shall view system-wide statistics | Medium |
| FR-007.5 | System shall support date range filtering | Medium |

**API Endpoints:**
- `GET /api/v1/dashboard/summary` - Account summary
- `GET /api/v1/dashboard/transactions/trends` - Transaction trends
- `GET /api/v1/dashboard/loans/status` - Loan status overview
- `GET /api/v1/dashboard/admin/stats` - Admin statistics (Admin)

---

## 5. Non-Functional Requirements

### 5.1 Security (NFR-001)

| ID | Requirement | Implementation |
|----|-------------|----------------|
| NFR-001.1 | JWT-based authentication | Access tokens (15min) + Refresh tokens (7 days) |
| NFR-001.2 | Password hashing | bcrypt with 12 rounds |
| NFR-001.3 | Rate limiting | 100 requests/minute per IP (slowapi) |
| NFR-001.4 | Role-based access control | Customer, Admin, Auditor roles |
| NFR-001.5 | Input validation | Pydantic models with strict validation |
| NFR-001.6 | SQL injection prevention | SQLAlchemy ORM with parameterized queries |
| NFR-001.7 | XSS prevention | Input sanitization + Content-Security-Policy |
| NFR-001.8 | CORS configuration | Whitelist allowed origins |
| NFR-001.9 | HTTPS enforcement | TLS 1.2+ required in production |

### 5.2 Performance (NFR-002)

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-002.1 | API response time | < 200ms (p95) |
| NFR-002.2 | Database query time | < 50ms (p95) |
| NFR-002.3 | Concurrent users | 1000+ simultaneous |
| NFR-002.4 | Transaction throughput | 100+ TPS |

### 5.3 Reliability (NFR-003)

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-003.1 | System uptime | 99.9% |
| NFR-003.2 | Data durability | 99.999% |
| NFR-003.3 | Backup frequency | Daily automated backups |
| NFR-003.4 | Recovery time | < 4 hours RTO |

### 5.4 Scalability (NFR-004)

| ID | Requirement | Implementation |
|----|-------------|----------------|
| NFR-004.1 | Horizontal scaling | Docker containers with load balancer |
| NFR-004.2 | Database scaling | PostgreSQL with read replicas |
| NFR-004.3 | Caching | Redis for session and frequently accessed data |

---

## 6. Technical Architecture

### 6.1 Technology Stack

**Backend:**
- Framework: FastAPI (Python 3.11+)
- Database: PostgreSQL 15+
- ORM: SQLAlchemy 2.0
- Authentication: python-jose (JWT)
- Password Hashing: passlib[bcrypt]
- Validation: Pydantic v2
- Task Queue: Celery + Redis
- Rate Limiting: slowapi
- Testing: pytest + pytest-asyncio

**Frontend:**
- Framework: React 18+
- State Management: Redux Toolkit
- UI Components: Material-UI (MUI)
- HTTP Client: Axios
- Routing: React Router v6
- Forms: React Hook Form
- Charts: Recharts
- Testing: Jest + React Testing Library

**Infrastructure:**
- Containerization: Docker + Docker Compose
- CI/CD: GitHub Actions
- Cloud: AWS/GCP (optional)
- Database Hosting: PostgreSQL RDS (optional)

### 6.2 System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (React)                         │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │  Auth   │ │ Account │ │Transfer │ │  Loans  │ │Dashboard│   │
│  │  Pages  │ │  Pages  │ │  Pages  │ │  Pages  │ │  Pages  │   │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │ HTTPS
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway / Nginx                         │
│                    (Rate Limiting, SSL, CORS)                    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    FastAPI Backend                               │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                     API Routes                            │   │
│  │  /auth  /accounts  /transactions  /loans  /audit  /fraud │   │
│  └──────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   Business Logic                          │   │
│  │  AuthService  AccountService  TransactionService  etc.   │   │
│  └──────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   Data Access Layer                       │   │
│  │              SQLAlchemy ORM + Repositories                │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
          │                    │                    │
          ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   PostgreSQL    │  │     Redis       │  │     Celery      │
│   (Primary DB)  │  │ (Cache/Session) │  │  (Task Queue)   │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

---

## 7. Database Schema

### Core Tables:
- **users** - User accounts and authentication
- **accounts** - Bank accounts
- **transactions** - All financial transactions
- **loans** - Loan applications and details
- **loan_payments** - EMI payment records
- **fraud_alerts** - Flagged suspicious activities
- **audit_logs** - System audit trail

---

## 8. API Standards

### Request/Response Format
- Content-Type: application/json
- Date format: ISO 8601 (YYYY-MM-DDTHH:mm:ssZ)
- Currency: USD with 2 decimal places

### Error Response Format
```json
{
  "success": false,
  "error": {
    "code": "INSUFFICIENT_BALANCE",
    "message": "Account has insufficient funds for this transfer",
    "details": {
      "available_balance": 500.00,
      "requested_amount": 1000.00
    }
  }
}
```

### Success Response Format
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 100
  }
}
```

---

## 9. Testing Requirements

### 9.1 Unit Tests
- Minimum 80% code coverage
- All business logic functions
- All validation functions
- All utility functions

### 9.2 Integration Tests
- All API endpoints
- Database operations
- Authentication flows
- Authorization checks

### 9.3 Load Tests
- Transaction engine under load
- Concurrent user simulation
- Database performance

---

## 10. Deployment

### 10.1 Docker Configuration
- Separate containers for API, Database, Redis, Celery
- Docker Compose for local development
- Production-ready Dockerfiles

### 10.2 CI/CD Pipeline
- Automated testing on PR
- Code quality checks (linting, type checking)
- Automated deployment on merge to main

---

## 11. Future Enhancements (Out of Scope for v1.0)

1. Mobile application (React Native)
2. Two-factor authentication (2FA)
3. International transfers with currency conversion
4. Investment products
5. Customer support chat integration
6. Advanced analytics and reporting
7. Multi-language support

---

## 12. Glossary

| Term | Definition |
|------|------------|
| KYC | Know Your Customer - identity verification process |
| EMI | Equated Monthly Installment - loan repayment amount |
| RBAC | Role-Based Access Control |
| JWT | JSON Web Token - authentication mechanism |
| TPS | Transactions Per Second |
| RTO | Recovery Time Objective |

---

## Appendix A: API Endpoint Summary

| Module | Endpoint | Method | Access |
|--------|----------|--------|--------|
| Auth | /api/v1/auth/register | POST | Public |
| Auth | /api/v1/auth/login | POST | Public |
| Auth | /api/v1/auth/refresh | POST | Public |
| Auth | /api/v1/auth/logout | POST | Authenticated |
| Users | /api/v1/users/me | GET | Authenticated |
| Users | /api/v1/users/me | PUT | Authenticated |
| Users | /api/v1/users/kyc | POST | Customer |
| Accounts | /api/v1/accounts | POST | Customer |
| Accounts | /api/v1/accounts | GET | Authenticated |
| Accounts | /api/v1/accounts/{id} | GET | Owner/Admin |
| Transactions | /api/v1/transactions/transfer | POST | Customer |
| Transactions | /api/v1/transactions | GET | Authenticated |
| Loans | /api/v1/loans/apply | POST | Customer |
| Loans | /api/v1/loans | GET | Authenticated |
| Loans | /api/v1/loans/{id}/status | PUT | Admin |
| Fraud | /api/v1/fraud/alerts | GET | Admin |
| Audit | /api/v1/audit/logs | GET | Auditor |
| Dashboard | /api/v1/dashboard/summary | GET | Authenticated |
