# Functional Specification Document (FSD)
## Odoo 19 Sales REST API Integration Project

**Version:** 1.0  
**Date:** 2024  
**Author:** Arkana Development Team  
**Status:** Active

---

## 1. Executive Summary

### 1.1 Project Overview
Proyek ini mengembangkan sistem integrasi REST API untuk modul Sales Order di Odoo 19, dengan arsitektur tiga lapis yang terdiri dari:
- **Backend Odoo 19** dengan modul custom `sale_rest_api`
- **Middleware FastAPI** sebagai API gateway dan aggregator
- **Frontend React/TypeScript** sebagai user interface

### 1.2 Business Objectives
- Menyediakan REST API yang aman dan terstandar untuk mengakses data Sales Order dari Odoo
- Memungkinkan integrasi dengan sistem eksternal melalui API yang konsisten
- Menyediakan interface modern untuk manajemen Sales Order
- Memisahkan concern antara business logic (Odoo) dan presentation layer (Frontend)

### 1.3 Scope
**In Scope:**
- REST API untuk CRUD operations pada Sales Order
- Authentication menggunakan API Key (Bearer Token)
- Pagination dan filtering untuk list operations
- Error handling yang konsisten
- Integration testing

**Out of Scope:**
- Real-time notifications/websockets
- Bulk operations
- Advanced reporting dan analytics
- Multi-company support (initial version)
- Payment processing integration

---

## 2. System Overview

### 2.1 Architecture Diagram
```
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│   Frontend  │────────▶│  Middleware  │────────▶│    Odoo     │
│   React     │         │   FastAPI    │         │     19      │
│  TypeScript │         │              │         │             │
└─────────────┘         └──────────────┘         └─────────────┘
      │                        │                        │
      │                        │                        │
      └────────────────────────┴────────────────────────┘
                        PostgreSQL
```

### 2.2 Technology Stack

**Backend (Odoo):**
- Odoo 19 Community Edition
- Python 3.10+
- PostgreSQL
- Custom module: `sale_rest_api`

**Middleware:**
- FastAPI 0.114+
- Python 3.10+
- SQLModel (ORM)
- PostgreSQL
- httpx (async HTTP client)

**Frontend:**
- React 19+
- TypeScript 5.9+
- Vite 7+
- Chakra UI 3.30+
- TanStack Router
- TanStack Query

---

## 3. Functional Requirements

### 3.1 Sales Order Management

#### 3.1.1 List Sales Orders
**FR-001: List Sales Orders**

**Description:**  
Sistem harus menyediakan endpoint untuk mendapatkan daftar Sales Order dengan pagination dan filtering.

**Input:**
- `limit` (optional, default: 80, max: 200): Jumlah record per halaman
- `offset` (optional, default: 0): Offset untuk pagination
- `partner_id` (optional): Filter berdasarkan partner
- `state` (optional): Filter berdasarkan state (draft, sent, sale, done, cancel)

**Output:**
```json
{
  "data": [
    {
      "id": 1,
      "name": "SO001",
      "partner_id": 10,
      "partner_name": "Customer ABC",
      "state": "draft",
      "date_order": "2024-01-15T10:30:00",
      "amount_untaxed": 1000.0,
      "amount_tax": 100.0,
      "amount_total": 1100.0,
      "order_line": [...]
    }
  ],
  "count": 150,
  "limit": 80,
  "offset": 0
}
```

**Business Rules:**
- User harus memiliki akses read pada model `sale.order`
- Pagination maksimal 200 records per request
- Default sorting: `id desc` (terbaru dulu)

**Error Cases:**
- 401: Unauthorized (tidak ada/tidak valid API key)
- 403: Forbidden (tidak ada akses)
- 500: Internal server error

---

#### 3.1.2 Get Sales Order Detail
**FR-002: Get Sales Order Detail**

**Description:**  
Sistem harus menyediakan endpoint untuk mendapatkan detail lengkap sebuah Sales Order.

**Input:**
- `order_id` (required): ID Sales Order

**Output:**
```json
{
  "data": {
    "id": 1,
    "name": "SO001",
    "partner_id": 10,
    "partner_name": "Customer ABC",
    "state": "draft",
    "date_order": "2024-01-15T10:30:00",
    "amount_untaxed": 1000.0,
    "amount_tax": 100.0,
    "amount_total": 1100.0,
    "client_order_ref": "CUST-REF-001",
    "origin": "Website",
    "reference": "REF-001",
    "user_id": 2,
    "user_name": "Salesperson Name",
    "team_id": 1,
    "team_name": "Sales Team",
    "company_id": 1,
    "order_line": [
      {
        "id": 1,
        "product_id": 5,
        "product_name": "Product XYZ",
        "product_uom_qty": 2.0,
        "price_unit": 500.0,
        "name": "Product XYZ",
        "product_uom": 1,
        "product_uom_name": "Units",
        "discount": 0.0,
        "tax_id": [1, 2]
      }
    ]
  }
}
```

**Business Rules:**
- User harus memiliki akses read pada record tersebut
- Record rules dan company rules harus dihormati

**Error Cases:**
- 404: Order tidak ditemukan
- 403: Tidak ada akses ke record
- 401: Unauthorized

---

#### 3.1.3 Create Sales Order
**FR-003: Create Sales Order**

**Description:**  
Sistem harus menyediakan endpoint untuk membuat Sales Order baru.

**Input:**
```json
{
  "partner_id": 10,
  "client_order_ref": "CUST-REF-001",
  "origin": "Website",
  "reference": "REF-001",
  "user_id": 2,
  "team_id": 1,
  "date_order": "2024-01-15T10:30:00",
  "order_line": [
    {
      "product_id": 5,
      "product_uom_qty": 2.0,
      "price_unit": 500.0,
      "name": "Product XYZ",
      "product_uom": 1,
      "discount": 0.0,
      "tax_id": [1, 2]
    }
  ]
}
```

**Required Fields:**
- `partner_id`: ID partner/customer (required)
- `order_line`: Array order lines, minimal 1 item (required)
  - `product_id`: ID product (required per line)

**Optional Fields:**
- `client_order_ref`: Reference dari customer
- `origin`: Asal order
- `reference`: Internal reference
- `user_id`: Salesperson
- `team_id`: Sales team
- `date_order`: Tanggal order (ISO format)

**Output:**
```json
{
  "data": {
    "id": 1,
    "name": "SO001",
    ...
  },
  "message": "Sales order created successfully"
}
```

**Business Rules:**
- User harus memiliki akses create pada model `sale.order`
- Order akan dibuat dalam state `draft`
- Validasi Odoo standard berlaku (product harus exist, partner harus exist, dll)
- Tax calculation dilakukan otomatis oleh Odoo

**Error Cases:**
- 400: Validation error (missing required fields, invalid data)
- 403: Tidak ada akses create
- 401: Unauthorized

---

#### 3.1.4 Update Sales Order
**FR-004: Update Sales Order**

**Description:**  
Sistem harus menyediakan endpoint untuk mengupdate Sales Order yang sudah ada.

**Input:**
- `order_id` (required): ID Sales Order
- Body JSON dengan fields yang ingin diupdate

**Allowed Updates:**
- Order fields: `partner_id`, `client_order_ref`, `origin`, `reference`, `user_id`, `team_id`, `date_order`
- Order lines: Create, update, delete

**Order Line Update Format:**
```json
{
  "order_line": [
    {
      "id": 1,
      "product_uom_qty": 3.0  // Update existing line
    },
    {
      "id": 2  // Delete line (no product_id)
    },
    {
      "product_id": 5,
      "product_uom_qty": 2.0  // Create new line
    }
  ]
}
```

**Business Rules:**
- Hanya order dengan state `draft` atau `sent` yang bisa diupdate
- User harus memiliki akses write pada record
- Update order line menggunakan Odoo ORM command format:
  - `(0, 0, {...})`: Create new
  - `(1, id, {...})`: Update existing
  - `(2, id)`: Delete

**Error Cases:**
- 400: Order dalam state yang tidak bisa diupdate
- 404: Order tidak ditemukan
- 403: Tidak ada akses
- 401: Unauthorized

---

### 3.2 Authentication & Authorization

#### 3.2.1 API Key Authentication
**FR-005: API Key Authentication**

**Description:**  
Semua endpoint harus menggunakan Bearer Token authentication dengan API Key.

**Implementation:**
- Header: `Authorization: Bearer <api_key>`
- API Key di-generate dari Odoo user settings
- Scope: `rpc` (untuk REST API access)

**Business Rules:**
- Setiap request harus menyertakan valid API key
- API key harus terkait dengan user yang memiliki akses sesuai
- API key bisa memiliki expiration date (optional)

**Error Cases:**
- 401: Missing atau invalid API key
- 403: API key valid tapi user tidak punya akses

---

### 3.3 Error Handling

#### 3.3.1 Standard Error Response
**FR-006: Standard Error Response**

**Description:**  
Semua error harus mengikuti format response yang konsisten.

**Error Response Format:**
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable error message",
    "details": {}  // Optional, untuk detail tambahan
  }
}
```

**Error Codes:**
- `NOT_FOUND`: Resource tidak ditemukan
- `VALIDATION_ERROR`: Data tidak valid
- `ACCESS_DENIED`: Tidak ada akses
- `LIST_ERROR`: Error saat list operations
- `GET_ERROR`: Error saat get detail
- `CREATE_ERROR`: Error saat create
- `UPDATE_ERROR`: Error saat update

---

## 4. Non-Functional Requirements

### 4.1 Performance
- List endpoint harus bisa handle minimal 1000 records dengan pagination
- Response time < 2 detik untuk list operations (80 records)
- Response time < 1 detik untuk detail operations

### 4.2 Security
- Semua komunikasi harus menggunakan HTTPS di production
- API Key harus disimpan dengan aman (tidak di-commit ke repository)
- Input validation untuk mencegah injection attacks
- Rate limiting (future enhancement)

### 4.3 Reliability
- Error handling yang robust
- Logging untuk debugging dan monitoring
- Graceful degradation jika Odoo tidak available

### 4.4 Maintainability
- Code harus mengikuti Odoo coding guidelines
- Comprehensive test coverage
- Documentation yang jelas

---

## 5. User Stories

### 5.1 As a System Integrator
**US-001:**  
Sebagai system integrator, saya ingin mengakses data Sales Order melalui REST API agar bisa mengintegrasikan dengan sistem eksternal.

**Acceptance Criteria:**
- ✅ Bisa list Sales Orders dengan pagination
- ✅ Bisa get detail Sales Order
- ✅ Bisa create Sales Order baru
- ✅ Bisa update Sales Order yang sudah ada
- ✅ Authentication menggunakan API Key

### 5.2 As a Frontend Developer
**US-002:**  
Sebagai frontend developer, saya ingin mengakses Sales Order data melalui middleware API agar tidak perlu langsung connect ke Odoo.

**Acceptance Criteria:**
- ✅ Middleware menyediakan endpoint yang konsisten
- ✅ Response format yang mudah diparse
- ✅ Error handling yang jelas
- ✅ CORS enabled untuk frontend

### 5.3 As a Business User
**US-003:**  
Sebagai business user, saya ingin melihat dan mengelola Sales Order melalui interface modern.

**Acceptance Criteria:**
- ✅ UI yang responsive dan modern
- ✅ Bisa list, view, create, update Sales Orders
- ✅ Real-time data dari Odoo

---

## 6. Data Model

### 6.1 Sales Order Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | Integer | Yes | Primary key |
| name | String | Yes | Order number (SO001, SO002, etc) |
| partner_id | Integer | Yes | Customer/Partner ID |
| state | Selection | Yes | Order state (draft, sent, sale, done, cancel) |
| date_order | Datetime | Yes | Order date |
| amount_untaxed | Float | Yes | Subtotal tanpa tax |
| amount_tax | Float | Yes | Total tax |
| amount_total | Float | Yes | Total amount |
| client_order_ref | String | No | Customer reference |
| origin | String | No | Order origin |
| reference | String | No | Internal reference |
| user_id | Integer | No | Salesperson |
| team_id | Integer | No | Sales team |
| company_id | Integer | Yes | Company |
| order_line | Array | Yes | Order lines |

### 6.2 Order Line Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | Integer | Yes | Primary key |
| product_id | Integer | Yes | Product ID |
| product_uom_qty | Float | Yes | Quantity |
| price_unit | Float | Yes | Unit price |
| name | String | Yes | Description |
| product_uom | Integer | No | Unit of measure |
| discount | Float | No | Discount percentage |
| tax_id | Array[Integer] | No | Tax IDs |

---

## 7. Integration Points

### 7.1 Odoo Integration
- **Protocol:** HTTP REST API
- **Authentication:** Bearer Token (API Key)
- **Base URL:** Configurable via `ODOO_URL`
- **Database:** Configurable via `ODOO_DATABASE` header

### 7.2 Middleware Integration
- **Protocol:** HTTP REST API
- **Authentication:** JWT Token
- **Base URL:** Configurable via `FRONTEND_HOST`
- **Database:** PostgreSQL (untuk user management)

---

## 8. Testing Requirements

### 8.1 Unit Tests
- Test semua controller methods
- Test error handling
- Test validation logic

### 8.2 Integration Tests
- Test end-to-end API calls
- Test Odoo integration
- Test authentication flow

### 8.3 Test Coverage
- Minimal 80% code coverage
- Semua critical paths harus ditest

---

## 9. Deployment Requirements

### 9.1 Environment Variables
- `ODOO_URL`: Odoo base URL
- `ODOO_API_KEY`: API Key untuk Odoo
- `ODOO_DATABASE`: Database name
- `SECRET_KEY`: Secret untuk JWT
- `POSTGRES_*`: Database credentials

### 9.2 Infrastructure
- Odoo 19 server
- PostgreSQL database
- FastAPI middleware server
- Frontend web server (Nginx/Vite)

---

## 10. Future Enhancements

### 10.1 Phase 2 Features
- Bulk operations (create/update multiple orders)
- Advanced filtering dan search
- Export to Excel/PDF
- Real-time notifications (WebSocket)

### 10.2 Phase 3 Features
- Multi-company support
- Advanced reporting dan analytics
- Integration dengan payment gateway
- Mobile app support

---

## 11. Glossary

- **API Key:** Token untuk authentication ke Odoo REST API
- **Bearer Token:** Authentication method menggunakan token di header
- **Order Line:** Item dalam Sales Order
- **State:** Status Sales Order (draft, sent, sale, done, cancel)
- **Partner:** Customer atau vendor dalam Odoo
- **Middleware:** Layer antara frontend dan Odoo backend

---

## 12. Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | | | |
| Technical Lead | | | |
| QA Lead | | | |

---

**Document Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024 | Arkana Team | Initial version |

