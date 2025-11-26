# Technical Specification Document (TSD)
## Odoo 19 Sales REST API Integration Project

**Version:** 1.0  
**Date:** 2024  
**Author:** Arkana Development Team  
**Status:** Active

---

## 1. Introduction

### 1.1 Purpose
Dokumen ini menjelaskan spesifikasi teknis lengkap untuk implementasi Sales REST API Integration Project, termasuk arsitektur, teknologi, dan detail implementasi.

### 1.2 Scope
Dokumen ini mencakup:
- Arsitektur sistem dan komponen
- Spesifikasi teknis setiap layer
- API specifications
- Database schema
- Security implementation
- Deployment architecture

---

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Web App    │  │  Mobile App  │  │ External API │      │
│  │  (React)     │  │  (Future)    │  │  Consumers    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTPS
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Middleware Layer                          │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              FastAPI Application                      │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐          │  │
│  │  │  Auth    │  │  Routes  │  │ Services │          │  │
│  │  │  Module  │  │  Module  │  │  Module  │          │  │
│  │  └──────────┘  └──────────┘  └──────────┘          │  │
│  │                          │                           │  │
│  │                          ▼                           │  │
│  │                  ┌──────────────┐                    │  │
│  │                  │ OdooClient   │                    │  │
│  │                  │  Service     │                    │  │
│  │                  └──────────────┘                    │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTP REST API
                            │ (Bearer Token)
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      Odoo Backend                            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Odoo 19 Framework                        │  │
│  │  ┌──────────────────────────────────────────────┐   │  │
│  │  │        sale_rest_api Module                   │   │  │
│  │  │  ┌──────────┐  ┌──────────┐                 │   │  │
│  │  │  │Controller│  │  Models  │                 │   │  │
│  │  │  │sale_api  │  │  (ORM)   │                 │   │  │
│  │  │  └──────────┘  └──────────┘                 │   │  │
│  │  └──────────────────────────────────────────────┘   │  │
│  │                          │                          │  │
│  │                          ▼                          │  │
│  │                  ┌──────────────┐                   │  │
│  │                  │  PostgreSQL  │                   │  │
│  │                  │   Database   │                   │  │
│  │                  └──────────────┘                   │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Component Overview

#### 2.2.1 Frontend (React/TypeScript)
- **Framework:** React 19+ dengan TypeScript
- **Build Tool:** Vite 7+
- **UI Library:** Chakra UI 3.30+
- **Routing:** TanStack Router
- **State Management:** TanStack Query
- **HTTP Client:** Axios

#### 2.2.2 Middleware (FastAPI)
- **Framework:** FastAPI 0.114+
- **Language:** Python 3.10+
- **ORM:** SQLModel
- **HTTP Client:** httpx (async)
- **Database:** PostgreSQL
- **Authentication:** JWT

#### 2.2.3 Backend (Odoo)
- **Framework:** Odoo 19 Community Edition
- **Language:** Python 3.10+
- **ORM:** Odoo ORM
- **Database:** PostgreSQL
- **Authentication:** API Key (Bearer Token)

---

## 3. Odoo Module Specification

### 3.1 Module Structure

```
sale_rest_api/
├── __init__.py
├── __manifest__.py
├── controllers/
│   ├── __init__.py
│   └── sale_api.py          # REST API Controller
├── security/
│   └── ir.model.access.csv  # Access Control
└── tests/
    ├── __init__.py
    └── test_sale_rest_api.py # Integration Tests
```

### 3.2 Controller Implementation

#### 3.2.1 Route Definitions

```python
# GET /api/sale/orders
@http.route('/api/sale/orders', type='http', auth='bearer', methods=['GET'], csrf=False)
def list_orders(self, **kwargs)

# GET /api/sale/orders/<id>
@http.route('/api/sale/orders/<int:order_id>', type='http', auth='bearer', methods=['GET'], csrf=False)
def get_order(self, order_id, **kwargs)

# POST /api/sale/orders
@http.route('/api/sale/orders', type='http', auth='bearer', methods=['POST'], csrf=False)
def create_order(self, **kwargs)

# PUT /api/sale/orders/<id>
@http.route('/api/sale/orders/<int:order_id>', type='http', auth='bearer', methods=['PUT'], csrf=False)
def update_order(self, order_id, **kwargs)
```

#### 3.2.2 Authentication

Odoo 19 menggunakan built-in Bearer Token authentication:
- Route menggunakan `auth='bearer'`
- API Key di-generate dari User Settings → API Keys
- Scope: `rpc`
- Header: `Authorization: Bearer <api_key>`

#### 3.2.3 Response Format

**Success Response:**
```python
{
    "data": {...},           # Response data
    "message": "...",        # Optional success message
    "count": 100,            # Optional: total count (for list)
    "limit": 80,            # Optional: pagination limit
    "offset": 0             # Optional: pagination offset
}
```

**Error Response:**
```python
{
    "error": {
        "code": "ERROR_CODE",
        "message": "Error message",
        "details": {...}     # Optional details
    }
}
```

#### 3.2.4 Serialization

Method `_serialize_order()` mengkonversi Odoo record menjadi dictionary:

```python
def _serialize_order(self, order):
    return {
        'id': order.id,
        'name': order.name,
        'partner_id': order.partner_id.id,
        'partner_name': order.partner_id.name,
        'state': order.state,
        'date_order': order.date_order.isoformat() if order.date_order else None,
        'amount_untaxed': order.amount_untaxed,
        'amount_tax': order.amount_tax,
        'amount_total': order.amount_total,
        'order_line': [...]
    }
```

### 3.3 Security

#### 3.3.1 Access Control
- File: `security/ir.model.access.csv`
- Model: `sale.order`
- Permissions: Read, Write, Create (Unlink optional)

#### 3.3.2 Record Rules
- Menggunakan Odoo standard record rules
- Company rules dihormati
- User access rights di-check via `check_access_rights()` dan `check_access_rule()`

### 3.4 Error Handling

Controller menggunakan try-except blocks dengan error codes:
- `NOT_FOUND`: 404
- `VALIDATION_ERROR`: 400
- `ACCESS_DENIED`: 403
- `LIST_ERROR`, `GET_ERROR`, `CREATE_ERROR`, `UPDATE_ERROR`: 500

---

## 4. Middleware Specification

### 4.1 FastAPI Application Structure

```
backend/app/
├── main.py                 # FastAPI app entry point
├── api/
│   ├── main.py            # API router
│   ├── deps.py            # Dependencies (auth, etc)
│   └── routes/
│       └── sales.py       # Sales endpoints
├── core/
│   ├── config.py          # Settings (Pydantic)
│   ├── db.py              # Database connection
│   └── security.py        # JWT & password hashing
├── services/
│   └── odoo_client.py     # Odoo API client
└── models.py              # SQLModel models
```

### 4.2 OdooClient Service

#### 4.2.1 Configuration

```python
class OdooClient:
    def __init__(
        self,
        base_url: str | None = None,      # ODOO_URL
        api_key: str | None = None,        # ODOO_API_KEY
        database: str | None = None,       # ODOO_DATABASE
    ):
        self.base_url = (base_url or settings.ODOO_URL).rstrip("/")
        self.api_key = api_key or settings.ODOO_API_KEY
        self.database = database or settings.ODOO_DATABASE
        self.timeout = 30.0
```

#### 4.2.2 Request Headers

```python
def _get_headers(self) -> dict[str, str]:
    headers = {
        "Content-Type": "application/json",
        "Accept": "application/json",
    }
    if self.api_key:
        headers["Authorization"] = f"Bearer {self.api_key}"
    if self.database:
        headers["X-Odoo-Database"] = self.database
    return headers
```

#### 4.2.3 Methods

```python
async def get_sales_orders(
    self,
    limit: int = 80,
    offset: int = 0,
    partner_id: int | None = None,
    state: str | None = None,
) -> dict[str, Any]

async def get_sales_order(self, order_id: int) -> dict[str, Any]

async def create_sales_order(self, order_data: dict[str, Any]) -> dict[str, Any]

async def update_sales_order(
    self, order_id: int, order_data: dict[str, Any]
) -> dict[str, Any]
```

### 4.3 API Routes

#### 4.3.1 Sales Routes

```python
router = APIRouter(prefix="/sales", tags=["sales"])

@router.get("/orders")
async def list_sales_orders(
    current_user: CurrentUser,
    limit: int = Query(default=80, ge=1, le=200),
    offset: int = Query(default=0, ge=0),
    partner_id: int | None = Query(default=None),
    state: str | None = Query(default=None),
) -> Any

@router.get("/orders/{order_id}")
async def get_sales_order(current_user: CurrentUser, order_id: int) -> Any

@router.post("/orders")
async def create_sales_order(
    current_user: CurrentUser, 
    order_data: dict[str, Any]
) -> Any

@router.put("/orders/{order_id}")
async def update_sales_order(
    current_user: CurrentUser, 
    order_id: int, 
    order_data: dict[str, Any]
) -> Any
```

#### 4.3.2 Error Handling

Middleware menangani error dari Odoo dan mengkonversi ke HTTP status codes:
- Connection errors → 503 (Service Unavailable)
- 404 from Odoo → 404 (Not Found)
- 401/403 from Odoo → 502 (Bad Gateway)
- Validation errors → 400 (Bad Request)
- Other errors → 500 (Internal Server Error)

### 4.4 Configuration

File: `app/core/config.py`

```python
class Settings(BaseSettings):
    # Odoo Integration
    ODOO_URL: str = "http://127.0.0.1:8069"
    ODOO_API_KEY: str = ""
    ODOO_DATABASE: str = "v19_training"
    
    # JWT
    SECRET_KEY: str
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 60 * 24 * 8
    
    # Database
    POSTGRES_SERVER: str
    POSTGRES_USER: str
    POSTGRES_PASSWORD: str
    POSTGRES_DB: str
```

---

## 5. Frontend Specification

### 5.1 Application Structure

```
frontend/src/
├── routes/
│   ├── __root.tsx         # Root layout
│   ├── index.tsx          # Home
│   ├── login.tsx          # Login page
│   └── sales/
│       ├── index.tsx      # Sales orders list
│       └── $orderId.tsx    # Order detail
├── components/
│   ├── SalesOrderList.tsx
│   ├── SalesOrderForm.tsx
│   └── ...
├── lib/
│   ├── api.ts             # API client
│   └── auth.ts            # Auth utilities
└── hooks/
    └── useSalesOrders.ts  # React Query hooks
```

### 5.2 API Client

Menggunakan generated OpenAPI client atau Axios:

```typescript
// lib/api.ts
import axios from 'axios';

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:8000/api/v1',
  headers: {
    'Content-Type': 'application/json',
  },
});

// Add auth interceptor
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('access_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

### 5.3 State Management

Menggunakan TanStack Query untuk server state:

```typescript
// hooks/useSalesOrders.ts
import { useQuery, useMutation } from '@tanstack/react-query';

export function useSalesOrders(params) {
  return useQuery({
    queryKey: ['sales-orders', params],
    queryFn: () => apiClient.get('/sales/orders', { params }),
  });
}

export function useCreateSalesOrder() {
  return useMutation({
    mutationFn: (data) => apiClient.post('/sales/orders', data),
  });
}
```

---

## 6. Database Schema

### 6.1 Odoo Database

Odoo menggunakan model `sale.order` dan `sale.order.line` yang sudah ada:

**sale.order:**
- Standard Odoo fields (id, name, partner_id, state, etc)
- Tidak ada perubahan schema

**sale.order.line:**
- Standard Odoo fields (id, order_id, product_id, product_uom_qty, etc)
- Tidak ada perubahan schema

### 6.2 Middleware Database

Middleware menggunakan PostgreSQL untuk user management:

**User Model (SQLModel):**
```python
class User(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    email: str = Field(unique=True, index=True)
    hashed_password: str
    is_active: bool = True
    is_superuser: bool = False
    full_name: str | None = None
```

Migrations menggunakan Alembic.

---

## 7. Security Implementation

### 7.1 Authentication Flow

#### 7.1.1 Odoo API Authentication
1. User generate API Key dari Odoo User Settings
2. API Key digunakan sebagai Bearer Token
3. Odoo validates token via `auth='bearer'` route decorator

#### 7.1.2 Middleware Authentication
1. User login via `/api/v1/login` endpoint
2. Receive JWT access token
3. Include token in `Authorization: Bearer <token>` header
4. Middleware validates token via dependency injection

### 7.2 Authorization

- **Odoo:** Menggunakan Odoo access rights dan record rules
- **Middleware:** Role-based access (future: bisa ditambahkan permissions)

### 7.3 Data Validation

- **Odoo:** Odoo ORM validation + `@api.constrains`
- **Middleware:** Pydantic models untuk request validation
- **Frontend:** Form validation dengan react-hook-form

---

## 8. API Specifications

### 8.1 Odoo REST API Endpoints

#### GET /api/sale/orders
**Query Parameters:**
- `limit` (int, default: 80, max: 200)
- `offset` (int, default: 0)
- `partner_id` (int, optional)
- `state` (string, optional)

**Response:**
```json
{
  "data": [...],
  "count": 100,
  "limit": 80,
  "offset": 0
}
```

#### GET /api/sale/orders/{id}
**Response:**
```json
{
  "data": {
    "id": 1,
    "name": "SO001",
    ...
  }
}
```

#### POST /api/sale/orders
**Request Body:**
```json
{
  "partner_id": 10,
  "order_line": [
    {
      "product_id": 5,
      "product_uom_qty": 2.0,
      "price_unit": 500.0
    }
  ]
}
```

#### PUT /api/sale/orders/{id}
**Request Body:** (fields to update)

### 8.2 Middleware API Endpoints

#### GET /api/v1/sales/orders
**Authentication:** Required (JWT)
**Query Parameters:** Same as Odoo API

#### GET /api/v1/sales/orders/{id}
**Authentication:** Required (JWT)

#### POST /api/v1/sales/orders
**Authentication:** Required (JWT)

#### PUT /api/v1/sales/orders/{id}
**Authentication:** Required (JWT)

---

## 9. Error Handling Strategy

### 9.1 Error Propagation

```
Odoo Error → OdooClient → FastAPI Route → HTTP Response
```

### 9.2 Error Mapping

| Odoo Error | HTTP Status | Error Code |
|------------|-------------|------------|
| Connection Error | 503 | SERVICE_UNAVAILABLE |
| 404 Not Found | 404 | NOT_FOUND |
| 401 Unauthorized | 502 | BAD_GATEWAY |
| 403 Forbidden | 502 | BAD_GATEWAY |
| Validation Error | 400 | VALIDATION_ERROR |
| Other | 500 | INTERNAL_ERROR |

### 9.3 Logging

- Odoo: Python logging module
- Middleware: Python logging + structured logging
- Frontend: Console logging (dev) + error tracking (production)

---

## 10. Testing Strategy

### 10.1 Odoo Module Tests

**File:** `tests/test_sale_rest_api.py`

**Test Cases:**
- List orders
- Get order detail
- Create order
- Update order
- Error cases (404, 403, validation)
- Authentication required

**Framework:** Odoo test framework (`odoo.tests.HttpCase`)

### 10.2 Middleware Tests

**Location:** `backend/tests/`

**Test Types:**
- Unit tests untuk services
- Integration tests untuk API routes
- E2E tests dengan test Odoo instance

**Framework:** Pytest

### 10.3 Frontend Tests

**Location:** `frontend/tests/`

**Test Types:**
- Component tests
- Integration tests
- E2E tests dengan Playwright

---

## 11. Deployment Architecture

### 11.1 Development Environment

```
┌─────────────┐
│   Docker    │
│  Compose    │
│             │
│  ┌────────┐ │
│  │Odoo 19 │ │
│  └────────┘ │
│  ┌────────┐ │
│  │FastAPI │ │
│  └────────┘ │
│  ┌────────┐ │
│  │Postgres│ │
│  └────────┘ │
└─────────────┘
```

### 11.2 Production Environment

```
                    ┌─────────────┐
                    │   Nginx     │
                    │  (Reverse   │
                    │   Proxy)    │
                    └─────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
   ┌─────────┐       ┌──────────┐      ┌──────────┐
   │  Odoo   │       │ FastAPI  │      │ Frontend │
   │  Server │       │  Server  │      │  Server  │
   └─────────┘       └──────────┘      └──────────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                    ┌─────────────┐
                    │ PostgreSQL  │
                    └─────────────┘
```

### 11.3 Environment Variables

**Odoo:**
- `ODOO_URL`
- `ODOO_API_KEY`
- `ODOO_DATABASE`

**Middleware:**
- `ODOO_URL`
- `ODOO_API_KEY`
- `ODOO_DATABASE`
- `SECRET_KEY`
- `POSTGRES_*`
- `FRONTEND_HOST`

**Frontend:**
- `VITE_API_URL`

---

## 12. Performance Considerations

### 12.1 Caching Strategy
- Frontend: React Query caching
- Middleware: Future: Redis caching untuk Odoo responses
- Odoo: Standard Odoo caching

### 12.2 Database Optimization
- Indexes pada frequently queried fields
- Pagination untuk large datasets
- Connection pooling

### 12.3 API Optimization
- Async/await untuk non-blocking operations
- Request batching (future)
- Response compression

---

## 13. Monitoring & Logging

### 13.1 Logging
- **Odoo:** Python logging dengan log levels
- **Middleware:** Structured logging (JSON format)
- **Frontend:** Console logging + error tracking

### 13.2 Monitoring (Future)
- Health check endpoints
- Metrics collection (Prometheus)
- Error tracking (Sentry)
- Performance monitoring

---

## 14. Version Control & CI/CD

### 14.1 Git Workflow
- Feature branches
- Code review required
- Automated testing on PR

### 14.2 CI/CD Pipeline (Future)
- Automated tests
- Code quality checks (ruff, mypy)
- Docker image building
- Automated deployment

---

## 15. Documentation

### 15.1 Code Documentation
- Docstrings untuk semua functions/classes
- Type hints (Python) / TypeScript types
- README files untuk setiap module

### 15.2 API Documentation
- OpenAPI/Swagger spec untuk middleware
- Postman collection (optional)
- API usage examples

---

**Document Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024 | Arkana Team | Initial version |

