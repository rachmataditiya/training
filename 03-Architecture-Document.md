# Architecture Document
## Odoo 19 Sales REST API Integration Project

**Version:** 1.0  
**Date:** 2024  
**Author:** Arkana Development Team  
**Status:** Active

---

## 1. Executive Summary

Dokumen ini menjelaskan arsitektur sistem untuk Odoo 19 Sales REST API Integration Project. Sistem ini dirancang dengan arsitektur tiga lapis (3-tier architecture) yang memisahkan presentation layer, business logic layer, dan data layer.

---

## 2. System Overview

### 2.1 Architecture Pattern

Sistem menggunakan **Layered Architecture** dengan **API Gateway Pattern**:

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                        │
│                  (Frontend - React/TS)                       │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTP/REST
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                          │
│              (Middleware - FastAPI)                          │
│                  API Gateway + Aggregator                     │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ HTTP/REST
                            │ (Bearer Token)
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Business Logic Layer                       │
│                    (Odoo 19 Backend)                          │
│              Custom Module: sale_rest_api                    │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ ORM
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                       Data Layer                              │
│                    (PostgreSQL)                               │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Design Principles

1. **Separation of Concerns:** Setiap layer memiliki tanggung jawab yang jelas
2. **Loose Coupling:** Layer-layer terhubung melalui well-defined interfaces
3. **High Cohesion:** Komponen dalam layer yang sama memiliki fungsi terkait
4. **Scalability:** Arsitektur dapat di-scale secara horizontal
5. **Security:** Authentication dan authorization di setiap layer
6. **Maintainability:** Code yang mudah di-maintain dan extend

---

## 3. Layer Architecture

### 3.1 Presentation Layer (Frontend)

#### 3.1.1 Responsibilities
- User interface rendering
- User interaction handling
- Client-side validation
- State management (UI state)
- API communication dengan middleware

#### 3.1.2 Technology Stack
- **Framework:** React 19+
- **Language:** TypeScript 5.9+
- **Build Tool:** Vite 7+
- **UI Library:** Chakra UI 3.30+
- **Routing:** TanStack Router
- **State Management:** TanStack Query (server state) + React hooks (local state)
- **HTTP Client:** Axios

#### 3.1.3 Component Structure

```
frontend/src/
├── routes/              # Route definitions (TanStack Router)
│   ├── __root.tsx
│   ├── index.tsx
│   ├── login.tsx
│   └── sales/
│       ├── index.tsx
│       └── $orderId.tsx
├── components/          # Reusable UI components
│   ├── SalesOrderList.tsx
│   ├── SalesOrderForm.tsx
│   ├── SalesOrderCard.tsx
│   └── common/
│       ├── Button.tsx
│       ├── Input.tsx
│       └── Modal.tsx
├── lib/                # Utilities & configurations
│   ├── api.ts          # API client setup
│   ├── auth.ts         # Auth utilities
│   └── utils.ts        # Helper functions
├── hooks/              # Custom React hooks
│   ├── useSalesOrders.ts
│   ├── useAuth.ts
│   └── usePagination.ts
└── types/              # TypeScript type definitions
    ├── api.ts
    └── sales.ts
```

#### 3.1.4 Data Flow

```
User Action → Component → Hook (TanStack Query) → API Client → Middleware
                                                                    │
Response ← Component ← Hook ← API Client ←────────────────────────┘
```

### 3.2 Application Layer (Middleware)

#### 3.2.1 Responsibilities
- API Gateway: Single entry point untuk frontend
- Request routing dan aggregation
- Authentication & authorization (JWT)
- Request/response transformation
- Error handling dan logging
- Rate limiting (future)
- Caching (future)

#### 3.2.2 Technology Stack
- **Framework:** FastAPI 0.114+
- **Language:** Python 3.10+
- **ORM:** SQLModel (untuk user management)
- **HTTP Client:** httpx (async)
- **Database:** PostgreSQL
- **Authentication:** JWT (PyJWT)

#### 3.2.3 Application Structure

```
backend/app/
├── main.py                 # FastAPI app initialization
├── api/
│   ├── main.py           # API router aggregation
│   ├── deps.py           # Dependency injection (auth, db)
│   └── routes/
│       ├── login.py      # Authentication endpoints
│       ├── sales.py      # Sales endpoints
│       ├── users.py      # User management
│       └── utils.py      # Utility endpoints
├── core/
│   ├── config.py         # Application settings (Pydantic)
│   ├── db.py             # Database connection & session
│   └── security.py       # JWT & password hashing
├── services/
│   └── odoo_client.py    # Odoo API client service
├── models.py             # SQLModel models (User, etc)
├── crud.py               # CRUD operations (User)
└── utils.py              # Utility functions
```

#### 3.2.4 Service Layer Pattern

Middleware menggunakan **Service Layer Pattern** untuk berkomunikasi dengan Odoo:

```python
# services/odoo_client.py
class OdooClient:
    """Encapsulates Odoo API communication"""
    
    async def get_sales_orders(...) -> dict
    async def get_sales_order(...) -> dict
    async def create_sales_order(...) -> dict
    async def update_sales_order(...) -> dict
```

**Benefits:**
- Single responsibility: Odoo communication logic terisolasi
- Reusability: Bisa digunakan oleh multiple routes
- Testability: Mudah di-mock untuk testing
- Maintainability: Perubahan Odoo API hanya perlu di-update di satu tempat

#### 3.2.5 Request Flow

```
HTTP Request → FastAPI Router → Dependency Injection (Auth) → Route Handler
                                                                      │
                                                                      ▼
                                                              OdooClient Service
                                                                      │
                                                                      ▼
                                                              HTTP Request to Odoo
                                                                      │
Response ← JSON Serialization ← Route Handler ←─────────────────────┘
```

### 3.3 Business Logic Layer (Odoo Backend)

#### 3.3.1 Responsibilities
- Business logic implementation
- Data validation dan constraints
- Database operations via ORM
- Access control dan security
- Workflow management

#### 3.3.2 Technology Stack
- **Framework:** Odoo 19 Community Edition
- **Language:** Python 3.10+
- **ORM:** Odoo ORM
- **Database:** PostgreSQL
- **Authentication:** API Key (Bearer Token)

#### 3.3.3 Module Structure

```
sale_rest_api/
├── __init__.py
├── __manifest__.py        # Module metadata
├── controllers/
│   ├── __init__.py
│   └── sale_api.py       # REST API Controller
├── security/
│   └── ir.model.access.csv  # Access Control Lists
└── tests/
    ├── __init__.py
    └── test_sale_rest_api.py  # Integration tests
```

#### 3.3.4 Controller Pattern

Odoo menggunakan **Controller Pattern** untuk HTTP endpoints:

```python
class SaleOrderAPIController(http.Controller):
    """REST API Controller for Sales Orders"""
    
    @http.route('/api/sale/orders', ...)
    def list_orders(self, **kwargs):
        # Business logic
        # Access control
        # Data serialization
        # Response formatting
```

**Benefits:**
- Separation: HTTP concerns terpisah dari business logic
- Reusability: Business logic bisa digunakan oleh controller lain
- Testability: Controller bisa di-test secara terpisah

#### 3.3.5 Data Flow

```
HTTP Request → Odoo HTTP Router → Controller Method
                                         │
                                         ▼
                                  Access Control Check
                                         │
                                         ▼
                                  Business Logic (ORM)
                                         │
                                         ▼
                                  Data Serialization
                                         │
                                         ▼
                                  HTTP Response
```

### 3.4 Data Layer

#### 3.4.1 Database Architecture

**Odoo Database:**
- Stores business data (Sales Orders, Products, Partners, etc)
- Uses Odoo ORM for data access
- Implements access rules dan record rules

**Middleware Database:**
- Stores application data (Users, Sessions, etc)
- Uses SQLModel/SQLAlchemy ORM
- Separate dari Odoo database untuk isolation

#### 3.4.2 Data Access Patterns

**Odoo:**
```python
# Search pattern
orders = request.env['sale.order'].search(domain, limit=limit, offset=offset)

# Read pattern
order = request.env['sale.order'].browse(order_id)
order_data = self._serialize_order(order)

# Create pattern
order = request.env['sale.order'].create(vals)

# Update pattern
order.write(vals)
```

**Middleware:**
```python
# SQLModel pattern
with Session(engine) as session:
    user = session.get(User, user_id)
```

---

## 4. Communication Patterns

### 4.1 Frontend ↔ Middleware

**Protocol:** HTTP/REST  
**Format:** JSON  
**Authentication:** JWT Bearer Token

**Request Example:**
```http
GET /api/v1/sales/orders?limit=80&offset=0 HTTP/1.1
Host: localhost:8000
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Response Example:**
```json
{
  "data": [...],
  "count": 100,
  "limit": 80,
  "offset": 0
}
```

### 4.2 Middleware ↔ Odoo

**Protocol:** HTTP/REST  
**Format:** JSON  
**Authentication:** API Key Bearer Token

**Request Example:**
```http
GET /api/sale/orders?limit=80&offset=0 HTTP/1.1
Host: localhost:8069
Authorization: Bearer <api_key>
X-Odoo-Database: v19_training
Content-Type: application/json
```

**Response Example:**
```json
{
  "data": [...],
  "count": 100,
  "limit": 80,
  "offset": 0
}
```

### 4.3 Odoo ↔ Database

**Protocol:** PostgreSQL  
**Access:** Odoo ORM  
**Connection:** Connection pooling via Odoo framework

---

## 5. Security Architecture

### 5.1 Authentication Flow

```
┌─────────┐                    ┌──────────┐
│ Frontend│                    │Middleware│
└────┬────┘                    └────┬─────┘
     │                               │
     │ 1. POST /login               │
     │    {email, password}         │
     ├──────────────────────────────▶│
     │                               │
     │                               │ 2. Validate credentials
     │                               │    (check database)
     │                               │
     │ 3. Response: JWT token        │
     │◀──────────────────────────────┤
     │                               │
     │ 4. Store token (localStorage) │
     │                               │
     │ 5. API Request + Bearer token  │
     ├──────────────────────────────▶│
     │                               │
     │                               │ 6. Validate JWT
     │                               │
     │                               │ 7. Request to Odoo
     │                               │    + API Key
     │                               ├──────────────┐
     │                               │              │
     │                               │              ▼
     │                               │         ┌────────┐
     │                               │         │  Odoo  │
     │                               │         └────────┘
     │                               │              │
     │                               │◀─────────────┘
     │                               │
     │ 8. Response                  │
     │◀──────────────────────────────┤
```

### 5.2 Authorization Layers

**Layer 1: Frontend**
- Route guards (protected routes)
- Role-based UI rendering

**Layer 2: Middleware**
- JWT token validation
- Role-based endpoint access (future)

**Layer 3: Odoo**
- API Key validation
- User access rights (`check_access_rights`)
- Record rules (`check_access_rule`)
- Company rules

### 5.3 Security Best Practices

1. **HTTPS:** Semua komunikasi di production menggunakan HTTPS
2. **Token Expiration:** JWT tokens memiliki expiration time
3. **API Key Rotation:** API keys bisa di-regenerate
4. **Input Validation:** Validasi input di setiap layer
5. **Error Handling:** Tidak expose sensitive information dalam error messages
6. **Logging:** Log security events tanpa sensitive data

---

## 6. Error Handling Architecture

### 6.1 Error Propagation

```
┌─────────┐         ┌──────────┐         ┌────────┐
│ Frontend│         │Middleware│         │  Odoo  │
└────┬────┘         └────┬─────┘         └────┬───┘
     │                   │                    │
     │                   │ 1. Request         │
     │                   ├───────────────────▶│
     │                   │                    │
     │                   │ 2. Error occurs   │
     │                   │◀───────────────────┤
     │                   │                    │
     │                   │ 3. Transform error│
     │                   │    (map to HTTP)   │
     │                   │                    │
     │ 4. Error response │                    │
     │◀──────────────────┤                    │
     │                   │                    │
     │ 5. Display error  │                    │
     │    to user        │                    │
```

### 6.2 Error Handling Strategy

**Odoo Layer:**
- Try-except blocks di controller methods
- Odoo exceptions (ValidationError, AccessError, etc)
- Custom error codes dan messages

**Middleware Layer:**
- Catch exceptions dari OdooClient
- Transform ke HTTP status codes
- Structured error responses

**Frontend Layer:**
- React Error Boundaries
- TanStack Query error handling
- User-friendly error messages

### 6.3 Error Response Format

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": {
      "field": "additional info"
    }
  }
}
```

---

## 7. Scalability Considerations

### 7.1 Horizontal Scaling

**Frontend:**
- Stateless: Bisa di-deploy di multiple servers
- CDN untuk static assets

**Middleware:**
- Stateless: Bisa di-deploy di multiple instances
- Load balancer untuk distribution
- Shared session storage (Redis) jika diperlukan

**Odoo:**
- Multi-worker configuration
- Database connection pooling
- Shared file storage

### 7.2 Caching Strategy

**Frontend:**
- React Query caching
- Browser caching untuk static assets

**Middleware:**
- Future: Redis caching untuk Odoo responses
- Response caching headers

**Odoo:**
- Standard Odoo caching
- Database query caching

### 7.3 Database Optimization

- Indexes pada frequently queried fields
- Connection pooling
- Query optimization
- Read replicas (future)

---

## 8. Deployment Architecture

### 8.1 Development Environment

```
┌─────────────────────────────────────┐
│      Docker Compose                 │
│                                     │
│  ┌──────────┐  ┌──────────┐         │
│  │  Odoo    │  │ FastAPI  │         │
│  │  :8069   │  │  :8000   │         │
│  └──────────┘  └──────────┘         │
│                                     │
│  ┌──────────┐  ┌──────────┐         │
│  │ Postgres │  │  Vite    │         │
│  │  :5432   │  │  :5173   │         │
│  └──────────┘  └──────────┘         │
└─────────────────────────────────────┘
```

### 8.2 Production Environment

```
                    ┌─────────────┐
                    │   Nginx     │
                    │  (Port 80)  │
                    │  (Port 443) │
                    └──────┬──────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
   ┌─────────┐       ┌──────────┐      ┌──────────┐
   │  Odoo   │       │ FastAPI  │      │  Static   │
   │  :8069  │       │  :8000   │      │  Files    │
   └─────────┘       └──────────┘      └──────────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                    ┌─────────────┐
                    │ PostgreSQL  │
                    │   :5432     │
                    └─────────────┘
```

---

## 9. Monitoring & Observability

### 9.1 Logging Strategy

**Frontend:**
- Console logging (development)
- Error tracking service (production, e.g., Sentry)

**Middleware:**
- Structured logging (JSON format)
- Log levels: DEBUG, INFO, WARNING, ERROR
- Request/response logging

**Odoo:**
- Python logging module
- Odoo log levels
- Database logging

### 9.2 Metrics (Future)

- Request rate
- Response time
- Error rate
- Database query performance
- System resources (CPU, memory)

### 9.3 Health Checks

**Middleware:**
- `/health` endpoint
- Database connectivity check
- Odoo connectivity check

**Odoo:**
- Standard Odoo health checks

---

## 10. Technology Decisions

### 10.1 Why FastAPI for Middleware?

- **Performance:** Async support, high performance
- **Type Safety:** Pydantic models untuk validation
- **Documentation:** Auto-generated OpenAPI docs
- **Modern:** Python 3.10+ features
- **Ecosystem:** Rich ecosystem dan community

### 10.2 Why React for Frontend?

- **Popularity:** Large community dan ecosystem
- **Component-based:** Reusable components
- **Type Safety:** TypeScript support
- **Performance:** Virtual DOM, efficient rendering
- **Ecosystem:** Rich library ecosystem

### 10.3 Why Odoo 19?

- **Business Logic:** Comprehensive business logic
- **ORM:** Powerful ORM untuk data access
- **Extensibility:** Easy to extend dengan custom modules
- **Community:** Large community dan support

---

## 11. Future Enhancements

### 11.1 Architecture Improvements

- **Microservices:** Split middleware menjadi microservices
- **Message Queue:** Add message queue untuk async processing
- **Event Sourcing:** For audit trail dan event-driven architecture
- **GraphQL:** Alternative API layer

### 11.2 Performance Improvements

- **Caching Layer:** Redis untuk caching
- **CDN:** For static assets
- **Database Replication:** Read replicas
- **Connection Pooling:** Optimize database connections

### 11.3 Security Enhancements

- **Rate Limiting:** Prevent abuse
- **API Versioning:** Support multiple API versions
- **OAuth2:** Alternative authentication
- **2FA:** Two-factor authentication

---

## 12. Glossary

- **API Gateway:** Single entry point untuk multiple services
- **Bearer Token:** Authentication method menggunakan token
- **JWT:** JSON Web Token
- **ORM:** Object-Relational Mapping
- **REST:** Representational State Transfer
- **Service Layer:** Layer yang meng-encapsulate business logic

---

**Document Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024 | Arkana Team | Initial version |

