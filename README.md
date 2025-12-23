# SmartBank Backend

A secure, scalable banking backend system built with FastAPI, PostgreSQL, and Docker.

## Features

- **User Management**: Registration, authentication (JWT), KYC verification
- **Account Management**: Multiple account types (Savings, Current, Fixed Deposit)
- **Money Transfers**: Secure transfers with balance validation and daily limits
- **Loan Management**: Application, EMI calculation, approval workflow
- **Fraud Detection**: ML-based anomaly detection using Isolation Forest
- **Audit Logging**: Complete audit trail for compliance
- **Dashboard & Reports**: Transaction trends, account summaries

## Tech Stack

- **Framework**: FastAPI (Python 3.11+)
- **Database**: PostgreSQL 15
- **ORM**: SQLAlchemy 2.0
- **Authentication**: JWT (python-jose)
- **Password Hashing**: bcrypt
- **Rate Limiting**: slowapi
- **Task Queue**: Celery + Redis
- **Testing**: pytest

## Quick Start

### Using Docker (Recommended)

```bash
# Clone the repository
cd smartbank-backend

# Copy environment file
cp .env.example .env

# Start all services
docker-compose up -d

# The API will be available at http://localhost:8000
```

### Manual Setup

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up PostgreSQL and Redis locally
# Update .env with your database credentials

# Run migrations
alembic upgrade head

# Start the server
uvicorn app.main:app --reload
```

## API Documentation

Once running, access the interactive API docs:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## Project Structure

```
smartbank-backend/
├── app/
│   ├── api/v1/endpoints/    # API routes
│   ├── core/                # Config, security, database
│   ├── models/              # SQLAlchemy models
│   ├── schemas/             # Pydantic schemas
│   ├── services/            # Business logic
│   └── main.py              # FastAPI application
├── tests/                   # Test files
├── alembic/                 # Database migrations
├── docker-compose.yml
├── Dockerfile
└── requirements.txt
```

## API Endpoints

### Authentication
- `POST /api/v1/auth/register` - User registration
- `POST /api/v1/auth/login` - User login
- `POST /api/v1/auth/refresh` - Refresh token
- `POST /api/v1/auth/logout` - Logout

### Users
- `GET /api/v1/users/me` - Get current user
- `PUT /api/v1/users/me` - Update profile
- `POST /api/v1/users/kyc` - Submit KYC

### Accounts
- `POST /api/v1/accounts` - Create account
- `GET /api/v1/accounts` - List accounts
- `GET /api/v1/accounts/{id}` - Get account
- `GET /api/v1/accounts/{id}/balance` - Get balance

### Transactions
- `POST /api/v1/transactions/transfer` - Transfer money
- `GET /api/v1/transactions` - List transactions
- `GET /api/v1/transactions/{id}` - Get transaction

### Loans
- `POST /api/v1/loans/apply` - Apply for loan
- `GET /api/v1/loans` - List loans
- `GET /api/v1/loans/{id}/schedule` - EMI schedule
- `POST /api/v1/loans/{id}/repay` - Make payment

### Dashboard
- `GET /api/v1/dashboard/summary` - Account summary
- `GET /api/v1/dashboard/transactions/trends` - Transaction trends
- `GET /api/v1/dashboard/loans/status` - Loan status

## Default Admin Credentials

- Email: admin@smartbank.com
- Password: Admin@123456

## Security Features

- JWT-based authentication with access/refresh tokens
- Password hashing with bcrypt (12 rounds)
- Rate limiting (100 requests/minute per IP)
- Role-based access control (Customer, Admin, Auditor)
- Input validation with Pydantic
- SQL injection prevention via SQLAlchemy ORM

## Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Run specific test file
pytest tests/unit/test_loan_calculations.py
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| DATABASE_URL | PostgreSQL connection URL | - |
| SECRET_KEY | JWT signing key | - |
| REDIS_URL | Redis connection URL | - |
| DEBUG | Enable debug mode | False |
| CORS_ORIGINS | Allowed CORS origins | - |

## License

MIT
