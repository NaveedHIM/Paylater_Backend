# Code Review Report - PayLater Backend

**Date:** 2025-12-26
**Reviewer:** Experienced Code Reviewer
**Focus Areas:** Python Best Practices, FastAPI, ORM, Pydantic, JWT

---

## Executive Summary

This FastAPI-based PayLater backend application demonstrates a functional implementation with authentication, customer/merchant management, and transaction processing. However, there are **critical security issues**, architectural concerns, and numerous opportunities for improvement across code quality, error handling, and best practices.

**Overall Rating:** ⚠️ **Needs Significant Improvement**

---

## 🔴 Critical Issues (Must Fix)

### 1. **Security - Hard-coded Credentials & Secrets**

**File:** `service/auth.py` (Line 7), `db/db.py` (Line 5)

```python
# ❌ CRITICAL SECURITY ISSUE
SECRET_KEY = "your_super_secret_key"  # service/auth.py
DATABASE_URL = "mysql+pymysql://root:Naveed%402004@localhost:3306/paylater"  # db/db.py
```

**Issues:**

- Hard-coded JWT secret key committed to version control
- Database password exposed in source code
- Anyone with repository access can compromise the entire system

**Recommendations:**

```python
# ✅ Use environment variables
import os
from dotenv import load_dotenv

load_dotenv()

SECRET_KEY = os.getenv("SECRET_KEY")
if not SECRET_KEY:
    raise ValueError("SECRET_KEY environment variable not set")

DATABASE_URL = os.getenv("DATABASE_URL")
if not DATABASE_URL:
    raise ValueError("DATABASE_URL environment variable not set")
```

**Action Items:**

- Create `.env` file (add to `.gitignore`)
- Use `python-dotenv` package
- Generate strong random secret: `openssl rand -hex 32`
- Never commit secrets to version control

---

### 2. **JWT Token Expiration Not Validated**

**File:** `service/auth.py` (Lines 18-23)

```python
# ❌ No expiration time handling or error details
def decode_access_token(token: str):
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except JWTError:
        return None  # ❌ Loses error information
```

**Issues:**

- Returns `None` on any JWT error (expired, invalid, malformed)
- No differentiation between expired vs invalid tokens
- Silently fails - debugging nightmare

**Recommendations:**

```python
# ✅ Improved implementation
from jose import JWTError, ExpiredSignatureError
from typing import Optional

def decode_access_token(token: str) -> Optional[dict]:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        return payload
    except ExpiredSignatureError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token has expired",
            headers={"WWW-Authenticate": "Bearer"},
        )
    except JWTError as e:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication credentials",
            headers={"WWW-Authenticate": "Bearer"},
        )
```

---

### 3. **SQL Injection Risk & Missing Input Validation**

**File:** `models/model.py`, various service files

**Issues:**

- Phone numbers stored as `Integer` (max value issues for international numbers)
- No email validation
- No phone number format validation
- Integer column for phone can overflow with international numbers

**Recommendations:**

```python
# ✅ Improved model
from pydantic import EmailStr, validator, Field

class Customer(Base):
    __tablename__ = "customer"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(100), nullable=False)  # Increased length
    phone = Column(String(15), nullable=False)  # Changed to String
    limit = Column(Integer, nullable=False)
    email = Column(String(255), unique=True, nullable=False, index=True)
    hashed_password = Column(String(255), nullable=False)
    created_at = Column(DateTime, default=datetime.datetime.utcnow)
    updated_at = Column(DateTime, onupdate=datetime.datetime.utcnow)

# ✅ Pydantic validation
class CustomerSignUp(BaseModel):
    name: str = Field(..., min_length=1, max_length=100)
    phone: str = Field(..., pattern=r'^\+?1?\d{9,15}$')
    limit: int = Field(..., gt=0)
    email: EmailStr
    password: str = Field(..., min_length=8)

    @validator('password')
    def password_strength(cls, v):
        if not any(char.isdigit() for char in v):
            raise ValueError('Password must contain at least one digit')
        if not any(char.isupper() for char in v):
            raise ValueError('Password must contain at least one uppercase letter')
        return v
```

---

## 🟡 High Priority Issues

### 4. **Deprecated Pydantic Configuration**

**File:** `routes/customer.py` (Line 27-28)

```python
# ❌ Deprecated in Pydantic v2
class Config:
    orm_mode = True
```

**Recommendation:**

```python
# ✅ Pydantic v2 syntax
from pydantic import ConfigDict

class CustomerOut(CustomerBase):
    id: int

    model_config = ConfigDict(from_attributes=True)
```

**Files Affected:** `customer.py`, `merchant.py`

---

### 5. **Poor Error Handling in Service Layer**

**File:** `service/merchant.py` (Line 14)

```python
# ❌ HTTPException imported but not defined in imports
def update_commision(session: Session, merchant_id: int, new_commision: int):
    merchant = session.query(Merchant).filter(Merchant.id == merchant_id).first()
    if not merchant:
        raise HTTPException(status_code=404, detail="Merchant not found")  # ❌
```

**Issues:**

- `HTTPException` not imported
- Service layer shouldn't raise HTTP exceptions
- Mixing business logic with HTTP layer

**Recommendations:**

```python
# ✅ Service layer should raise domain exceptions
class MerchantNotFoundError(Exception):
    pass

def update_commision(session: Session, merchant_id: int, new_commision: int):
    merchant = session.query(Merchant).filter(Merchant.id == merchant_id).first()
    if not merchant:
        raise MerchantNotFoundError(f"Merchant {merchant_id} not found")
    merchant.commision = new_commision
    session.commit()
    session.refresh(merchant)
    return merchant

# ✅ Route layer handles HTTP responses
@router.patch('/{merchant_id}/commision', response_model=MerchantOut)
async def update_merchant_commision(
    merchant_id: int,
    commision_update: MerchantCommisionUpdate,
    db: Session = Depends(get_db)
):
    try:
        db_merchant = update_commision(db, merchant_id, commision_update.commision)
        return db_merchant
    except MerchantNotFoundError as e:
        raise HTTPException(status_code=404, detail=str(e))
```

---

### 6. **Database Session Management Issues**

**File:** Multiple service files

**Issues:**

- No rollback on error
- Session not refreshed consistently
- Potential for orphaned transactions

**Recommendations:**

```python
# ✅ Proper error handling with rollback
def add_transaction(session: Session, customer_id: int, merchant_id: int, amount: int):
    try:
        customer = session.query(Customer).filter(Customer.id == customer_id).first()
        merchant = session.query(Merchant).filter(Merchant.id == merchant_id).first()

        if not customer:
            raise ValueError("Customer not found")
        if not merchant:
            raise ValueError("Merchant not found")
        if amount > customer.limit:
            raise ValueError("Insufficient credit limit")

        txn = Transaction(
            customer_id=customer_id,
            merchant_id=merchant_id,
            transaction_amount=amount,
            is_repaid=False
        )

        customer.limit -= amount
        company_fee = (merchant.commision / 100) * amount
        merchant.total_earning += amount - company_fee

        session.add(txn)
        session.commit()
        session.refresh(txn)
        return txn
    except Exception as e:
        session.rollback()  # ✅ Critical for data integrity
        raise
```

---

### 7. **Missing Transaction Atomicity**

**File:** `service/transaction.py` (Lines 5-29)

**Issues:**

- Multiple database operations without proper transaction handling
- If commit fails after updating customer limit, data becomes inconsistent
- No database-level constraints to prevent negative limits

**Recommendations:**

```python
# ✅ Add database constraints
class Customer(Base):
    __tablename__ = "customer"
    # ... other fields
    limit = Column(Integer, CheckConstraint('limit >= 0'), nullable=False)

# ✅ Use database transactions properly
from sqlalchemy.exc import IntegrityError

def add_transaction(session: Session, customer_id: int, merchant_id: int, amount: int):
    with session.begin_nested():  # Create savepoint
        try:
            # ... transaction logic
            session.commit()
        except IntegrityError as e:
            session.rollback()
            raise ValueError(f"Transaction failed: {str(e)}")
```

---

## 🟢 Medium Priority Issues

### 8. **Inconsistent Async/Sync Functions**

**File:** All route files

```python
# ❌ Inconsistent - async but no await
@router.get('/',response_model=list[CustomerOut])
async def get_all_customer(db: Session = Depends(get_db)):
    return get_customer(db)  # Synchronous call
```

**Issues:**

- Routes marked `async` but don't have any `await` operations
- False impression of async I/O
- Doesn't provide performance benefits

**Recommendations:**

```python
# ✅ Option 1: Go fully sync (simpler for SQLAlchemy)
@router.get('/', response_model=list[CustomerOut])
def get_all_customer(db: Session = Depends(get_db)):
    return get_customer(db)

# ✅ Option 2: Use async SQLAlchemy (more complex)
from sqlalchemy.ext.asyncio import AsyncSession

@router.get('/', response_model=list[CustomerOut])
async def get_all_customer(db: AsyncSession = Depends(get_async_db)):
    return await get_customer_async(db)
```

---

### 9. **Poor Naming Conventions**

**Files:** Multiple

**Issues:**

- Typo: `commision` should be `commission`
- Function names not descriptive: `pay_back` → `repay_transaction`
- Inconsistent naming: `get_customer` vs `get_all_customer`

**Recommendations:**

```python
# ❌ Current
def pay_back(session: Session, transaction_id: int):
    ...

# ✅ Improved
def repay_transaction(session: Session, transaction_id: int) -> Transaction:
    """
    Marks a transaction as repaid and restores customer's credit limit.

    Args:
        session: Database session
        transaction_id: ID of transaction to repay

    Returns:
        Updated Transaction object

    Raises:
        TransactionNotFoundError: If transaction doesn't exist
        AlreadyRepaidError: If transaction was already repaid
    """
    ...
```

---

### 10. **Missing Data Validation**

**File:** `service/transaction.py` (Line 22)

```python
# ❌ Division by zero risk, precision loss
company_fee = (merchant.commision/100) * amount
```

**Issues:**

- Using float division for money calculations (precision loss)
- No validation that commission is between 0-100
- Potential for negative commission

**Recommendations:**

```python
# ✅ Use Decimal for money
from decimal import Decimal

class Merchant(Base):
    __tablename__ = "merchant"
    # ...
    commission = Column(Numeric(5, 2), CheckConstraint('commission >= 0 AND commission <= 100'))

def add_transaction(session: Session, customer_id: int, merchant_id: int, amount: int):
    # ...
    commission_rate = Decimal(merchant.commission) / Decimal(100)
    company_fee = int(commission_rate * Decimal(amount))
    merchant.total_earning += amount - company_fee
```

---

### 11. **CORS Configuration Too Permissive for Production**

**File:** `main.py` (Lines 15-21)

```python
# ⚠️ Fine for dev, dangerous for production
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],  # ⚠️ Too permissive
    allow_headers=["*"],  # ⚠️ Too permissive
)
```

**Recommendations:**

```python
# ✅ Environment-based configuration
import os

ALLOWED_ORIGINS = os.getenv("ALLOWED_ORIGINS", "http://localhost:3000").split(",")

app.add_middleware(
    CORSMiddleware,
    allow_origins=ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE"],
    allow_headers=["Content-Type", "Authorization"],
)
```

---

### 12. **Missing Refresh Customer's Data After Addition**

**File:** `service/customer.py` (Line 12-14)

```python
# ❌ No refresh after commit
def add_customer(session: Session, name: str, phone: int, limit: int, email: str, hashed_password: str):
    customer = Customer(...)
    session.add(customer)
    session.commit()
    return customer  # ❌ May not have DB-generated fields
```

**Recommendations:**

```python
# ✅ Always refresh after commit
def add_customer(session: Session, name: str, phone: int, limit: int, email: str, hashed_password: str):
    customer = Customer(...)
    session.add(customer)
    session.commit()
    session.refresh(customer)  # ✅
    return customer
```

---

## 🔵 Low Priority / Code Quality Issues

### 13. **Missing Type Hints**

**File:** Multiple service files

```python
# ❌ Missing return type
def get_customer(session: Session):
    return session.query(Customer).all()

# ✅ With type hints
from typing import List

def get_customer(session: Session) -> List[Customer]:
    return session.query(Customer).all()
```

---

### 14. **Inconsistent Model Field Defaults**

**File:** `models/model.py`

```python
# ❌ Inconsistent
total_earning = Column(Integer, default=0)  # Has default
phone = Column(Integer)  # No default, no nullable specification
```

**Recommendations:**

```python
# ✅ Explicit nullability
class Customer(Base):
    __tablename__ = "customer"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(100), nullable=False)
    phone = Column(String(15), nullable=False)
    limit = Column(Integer, nullable=False, default=0)
    email = Column(String(255), unique=True, nullable=False, index=True)
    hashed_password = Column(String(255), nullable=False)
```

---

### 15. **Deprecated datetime.utcnow()**

**File:** `service/auth.py` (Line 13), `models/model.py` (Line 34)

```python
# ❌ datetime.utcnow() is deprecated in Python 3.12+
expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
```

**Recommendations:**

```python
# ✅ Use timezone-aware datetime
from datetime import datetime, timezone

expire = datetime.now(timezone.utc) + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
```

---

### 16. **Missing Request/Response Logging**

**File:** All routes

**Recommendations:**

```python
# ✅ Add logging middleware
import logging
from fastapi import Request
import time

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

@app.middleware("http")
async def log_requests(request: Request, call_next):
    start_time = time.time()
    response = await call_next(request)
    process_time = time.time() - start_time
    logger.info(
        f"{request.method} {request.url.path} "
        f"completed in {process_time:.3f}s "
        f"with status {response.status_code}"
    )
    return response
```

---

### 17. **No API Versioning**

**File:** `main.py`, route files

**Recommendations:**

```python
# ✅ Add API versioning
router = APIRouter(
    prefix='/api/v1/customer',
    tags=['customer'],
)
```

---

### 18. **Missing Health Check Endpoint**

**Recommendations:**

```python
# ✅ Add health check
@app.get("/health", tags=["health"])
def health_check():
    return {"status": "healthy", "timestamp": datetime.now(timezone.utc)}

@app.get("/health/db", tags=["health"])
def health_check_db(db: Session = Depends(get_db)):
    try:
        db.execute(text("SELECT 1"))
        return {"status": "healthy", "database": "connected"}
    except Exception as e:
        return {"status": "unhealthy", "database": str(e)}, 503
```

---

### 19. **Filename Typo**

**File:** `requirements.tx` should be `requirements.txt`

This will break `pip install -r requirements.txt`

---

### 20. **Missing Database Migration System**

**Current:** Using `Base.metadata.create_all()` which is not production-safe

**Recommendations:**

- Use **Alembic** for database migrations
- Track schema changes in version control
- Enable safe rollbacks

```bash
pip install alembic
alembic init alembic
alembic revision --autogenerate -m "Initial migration"
alembic upgrade head
```

---

## 📊 Best Practices Summary

### ✅ Things Done Well

1. **Dependency Injection** - Proper use of FastAPI's `Depends()`
2. **Password Hashing** - Using bcrypt via passlib
3. **JWT Implementation** - Using python-jose
4. **Pydantic Models** - Separation of Create/Out schemas
5. **Router Organization** - Logical separation by domain

### ❌ Areas Needing Improvement

1. **Security** - Critical issues with secrets and validation
2. **Error Handling** - Inconsistent and incomplete
3. **Transaction Management** - Missing atomicity guarantees
4. **Code Organization** - Service layer mixing concerns
5. **Documentation** - No docstrings or API documentation
6. **Testing** - No visible test coverage
7. **Configuration** - Hard-coded values instead of config management

---

## 🎯 Recommended Action Plan

### Phase 1: Critical Fixes (Do Immediately)

1. ✅ Move all secrets to environment variables
2. ✅ Fix `requirements.tx` → `requirements.txt`
3. ✅ Add proper error handling with rollbacks
4. ✅ Fix the missing HTTPException import in `service/merchant.py`
5. ✅ Validate all user inputs with Pydantic

### Phase 2: Security Hardening (This Week)

1. ✅ Implement proper JWT error handling
2. ✅ Add input validation and sanitization
3. ✅ Change phone numbers from Integer to String
4. ✅ Add database constraints
5. ✅ Implement rate limiting

### Phase 3: Code Quality (Next Sprint)

1. ✅ Add comprehensive logging
2. ✅ Update Pydantic v2 configurations
3. ✅ Add type hints everywhere
4. ✅ Fix naming conventions (commision → commission)
5. ✅ Use Decimal for money calculations
6. ✅ Add docstrings to all functions

### Phase 4: Architecture (Long Term)

1. ✅ Implement Alembic migrations
2. ✅ Add API versioning
3. ✅ Create comprehensive tests
4. ✅ Add API documentation (auto-generated)
5. ✅ Consider async SQLAlchemy if needed
6. ✅ Implement repository pattern for better testability

---

## 📝 Additional Recommendations

### Documentation

- Add OpenAPI tags and descriptions
- Include example requests/responses
- Create README with setup instructions
- Document environment variables

### Testing

```python
# Example test structure
import pytest
from fastapi.testclient import TestClient

def test_signup_success(client: TestClient):
    response = client.post("/customer/signup", json={
        "name": "Test User",
        "phone": "+1234567890",
        "limit": 5000,
        "email": "test@example.com",
        "password": "SecurePass123"
    })
    assert response.status_code == 200
    assert "id" in response.json()
```

### Configuration Management

```python
# config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str
    secret_key: str
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 30

    class Config:
        env_file = ".env"

settings = Settings()
```

---

## 🎓 Conclusion

This codebase shows promise with good foundational patterns but requires significant security and quality improvements before production deployment. The critical security issues **must** be addressed immediately. Following the phased action plan above will transform this into a production-ready application.

**Priority Level:** 🔴 **HIGH** - Address security issues before any deployment

**Estimated Effort:** 2-3 weeks for full remediation

---

**Reviewer Notes:**

- Code shows understanding of FastAPI basics
- Good separation of concerns attempted
- Needs more focus on error handling and security
- Consider pair programming sessions for best practices
- Recommend security audit before production
