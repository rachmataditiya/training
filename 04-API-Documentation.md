# API Documentation
## Odoo 19 Sales REST API Integration Project

**Version:** 1.0  
**Date:** 2024  
**Base URL:** 
- Odoo API: `http://localhost:8069`
- Middleware API: `http://localhost:8000/api/v1`

---

## Table of Contents

1. [Authentication](#authentication)
2. [Odoo REST API Endpoints](#odoo-rest-api-endpoints)
3. [Middleware API Endpoints](#middleware-api-endpoints)
4. [Data Models](#data-models)
5. [Error Responses](#error-responses)
6. [Examples](#examples)

---

## Authentication

### Odoo API Authentication

Odoo API menggunakan **Bearer Token** authentication dengan API Key.

**How to Get API Key:**
1. Login ke Odoo sebagai user yang memiliki akses
2. Go to: Settings → Users & Companies → Users
3. Select user → API Keys tab
4. Click "New API Key"
5. Set scope: `rpc`
6. Copy the generated API key

**Usage:**
```http
Authorization: Bearer <api_key>
X-Odoo-Database: <database_name>
```

### Middleware API Authentication

Middleware API menggunakan **JWT Bearer Token** authentication.

**Login Endpoint:**
```http
POST /api/v1/login
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "password"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

**Usage:**
```http
Authorization: Bearer <jwt_token>
```

---

## Odoo REST API Endpoints

### Base URL
```
http://localhost:8069
```

### 1. List Sales Orders

**Endpoint:** `GET /api/sale/orders`

**Description:**  
Mendapatkan daftar Sales Orders dengan pagination dan filtering.

**Authentication:** Required (Bearer Token)

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `limit` | integer | No | 80 | Jumlah records per halaman (max: 200) |
| `offset` | integer | No | 0 | Offset untuk pagination |
| `partner_id` | integer | No | - | Filter berdasarkan partner ID |
| `state` | string | No | - | Filter berdasarkan state (draft, sent, sale, done, cancel) |

**Request Example:**
```http
GET /api/sale/orders?limit=10&offset=0&state=draft HTTP/1.1
Host: localhost:8069
Authorization: Bearer <api_key>
X-Odoo-Database: v19_training
Content-Type: application/json
```

**Response:**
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
  ],
  "count": 150,
  "limit": 10,
  "offset": 0
}
```

**Status Codes:**
- `200 OK`: Success
- `401 Unauthorized`: Invalid or missing API key
- `403 Forbidden`: No access rights
- `500 Internal Server Error`: Server error

---

### 2. Get Sales Order Detail

**Endpoint:** `GET /api/sale/orders/{id}`

**Description:**  
Mendapatkan detail lengkap sebuah Sales Order.

**Authentication:** Required (Bearer Token)

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | Sales Order ID |

**Request Example:**
```http
GET /api/sale/orders/1 HTTP/1.1
Host: localhost:8069
Authorization: Bearer <api_key>
X-Odoo-Database: v19_training
Content-Type: application/json
```

**Response:**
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

**Status Codes:**
- `200 OK`: Success
- `404 Not Found`: Order tidak ditemukan
- `401 Unauthorized`: Invalid or missing API key
- `403 Forbidden`: No access rights
- `500 Internal Server Error`: Server error

---

### 3. Create Sales Order

**Endpoint:** `POST /api/sale/orders`

**Description:**  
Membuat Sales Order baru.

**Authentication:** Required (Bearer Token)

**Request Body:**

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
- `partner_id` (integer): ID partner/customer
- `order_line` (array): Array of order lines, minimal 1 item
  - `product_id` (integer): ID product (required per line)

**Optional Fields:**
- `client_order_ref` (string): Customer reference
- `origin` (string): Order origin
- `reference` (string): Internal reference
- `user_id` (integer): Salesperson ID
- `team_id` (integer): Sales team ID
- `date_order` (string): Order date (ISO 8601 format)

**Order Line Fields:**
- `product_id` (integer, required): Product ID
- `product_uom_qty` (float, default: 1.0): Quantity
- `price_unit` (float, default: 0.0): Unit price
- `name` (string): Description
- `product_uom` (integer): Unit of measure ID
- `discount` (float, default: 0.0): Discount percentage
- `tax_id` (array[integer]): Array of tax IDs

**Request Example:**
```http
POST /api/sale/orders HTTP/1.1
Host: localhost:8069
Authorization: Bearer <api_key>
X-Odoo-Database: v19_training
Content-Type: application/json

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

**Response:**
```json
{
  "data": {
    "id": 1,
    "name": "SO001",
    "partner_id": 10,
    "state": "draft",
    ...
  },
  "message": "Sales order created successfully"
}
```

**Status Codes:**
- `201 Created`: Success
- `400 Bad Request`: Validation error
- `401 Unauthorized`: Invalid or missing API key
- `403 Forbidden`: No access rights
- `500 Internal Server Error`: Server error

---

### 4. Update Sales Order

**Endpoint:** `PUT /api/sale/orders/{id}`

**Description:**  
Mengupdate Sales Order yang sudah ada.

**Authentication:** Required (Bearer Token)

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | integer | Yes | Sales Order ID |

**Request Body:**

Hanya kirim fields yang ingin di-update:

```json
{
  "client_order_ref": "CUST-REF-002",
  "order_line": [
    {
      "id": 1,
      "product_uom_qty": 3.0
    },
    {
      "id": 2
    },
    {
      "product_id": 6,
      "product_uom_qty": 1.0,
      "price_unit": 300.0
    }
  ]
}
```

**Order Line Update Rules:**
- **Update existing line:** Include `id` dan fields yang ingin di-update
- **Delete line:** Include `id` saja (tanpa `product_id`)
- **Create new line:** Tidak include `id`, include `product_id` dan fields lainnya

**Allowed Updates:**
- Order fields: `partner_id`, `client_order_ref`, `origin`, `reference`, `user_id`, `team_id`, `date_order`
- Order lines: Create, update, delete

**Business Rules:**
- Hanya order dengan state `draft` atau `sent` yang bisa di-update
- Order dalam state `sale`, `done`, atau `cancel` tidak bisa di-update

**Request Example:**
```http
PUT /api/sale/orders/1 HTTP/1.1
Host: localhost:8069
Authorization: Bearer <api_key>
X-Odoo-Database: v19_training
Content-Type: application/json

{
  "client_order_ref": "CUST-REF-002"
}
```

**Response:**
```json
{
  "data": {
    "id": 1,
    "name": "SO001",
    "client_order_ref": "CUST-REF-002",
    ...
  },
  "message": "Sales order updated successfully"
}
```

**Status Codes:**
- `200 OK`: Success
- `400 Bad Request`: Validation error atau order dalam state yang tidak bisa di-update
- `404 Not Found`: Order tidak ditemukan
- `401 Unauthorized`: Invalid or missing API key
- `403 Forbidden`: No access rights
- `500 Internal Server Error`: Server error

---

## Middleware API Endpoints

### Base URL
```
http://localhost:8000/api/v1
```

### 1. Login

**Endpoint:** `POST /api/v1/login`

**Description:**  
Login untuk mendapatkan JWT access token.

**Request Body:**
```json
{
  "username": "user@example.com",
  "password": "password"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

**Status Codes:**
- `200 OK`: Success
- `401 Unauthorized`: Invalid credentials

---

### 2. List Sales Orders

**Endpoint:** `GET /api/v1/sales/orders`

**Description:**  
Mendapatkan daftar Sales Orders melalui middleware (proxies ke Odoo).

**Authentication:** Required (JWT Bearer Token)

**Query Parameters:** Same as Odoo API

**Request Example:**
```http
GET /api/v1/sales/orders?limit=10&offset=0 HTTP/1.1
Host: localhost:8000
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

**Response:** Same format as Odoo API

---

### 3. Get Sales Order Detail

**Endpoint:** `GET /api/v1/sales/orders/{id}`

**Description:**  
Mendapatkan detail Sales Order melalui middleware.

**Authentication:** Required (JWT Bearer Token)

**Path Parameters:** Same as Odoo API

**Response:** Same format as Odoo API

---

### 4. Create Sales Order

**Endpoint:** `POST /api/v1/sales/orders`

**Description:**  
Membuat Sales Order baru melalui middleware.

**Authentication:** Required (JWT Bearer Token)

**Request Body:** Same as Odoo API

**Response:** Same format as Odoo API

---

### 5. Update Sales Order

**Endpoint:** `PUT /api/v1/sales/orders/{id}`

**Description:**  
Mengupdate Sales Order melalui middleware.

**Authentication:** Required (JWT Bearer Token)

**Request Body:** Same as Odoo API

**Response:** Same format as Odoo API

---

## Data Models

### Sales Order

```typescript
interface SalesOrder {
  id: number;
  name: string;
  partner_id: number | null;
  partner_name: string | null;
  state: 'draft' | 'sent' | 'sale' | 'done' | 'cancel';
  date_order: string | null;  // ISO 8601 format
  amount_untaxed: number;
  amount_tax: number;
  amount_total: number;
  client_order_ref: string | null;
  origin: string | null;
  reference: string | null;
  user_id: number | null;
  user_name: string | null;
  team_id: number | null;
  team_name: string | null;
  company_id: number | null;
  order_line: SalesOrderLine[];
}
```

### Sales Order Line

```typescript
interface SalesOrderLine {
  id: number;
  product_id: number | null;
  product_name: string | null;
  product_uom_qty: number;
  price_unit: number;
  name: string;
  product_uom: number | null;
  product_uom_name: string | null;
  discount: number;
  tax_id: number[];
}
```

### State Values

| Value | Description |
|-------|-------------|
| `draft` | Quotation (dapat di-edit) |
| `sent` | Quotation Sent (dapat di-edit) |
| `sale` | Sales Order (locked) |
| `done` | Locked (delivered/invoiced) |
| `cancel` | Cancelled |

---

## Error Responses

### Error Response Format

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable error message",
    "details": {
      "field": "additional information"
    }
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `NOT_FOUND` | 404 | Resource tidak ditemukan |
| `VALIDATION_ERROR` | 400 | Data tidak valid |
| `ACCESS_DENIED` | 403 | Tidak ada akses |
| `LIST_ERROR` | 500 | Error saat list operations |
| `GET_ERROR` | 500 | Error saat get detail |
| `CREATE_ERROR` | 500 | Error saat create |
| `UPDATE_ERROR` | 500 | Error saat update |

### Error Examples

**404 Not Found:**
```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Sales order with ID 999 not found"
  }
}
```

**400 Validation Error:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "partner_id is required"
  }
}
```

**403 Access Denied:**
```json
{
  "error": {
    "code": "ACCESS_DENIED",
    "message": "Access denied: You don't have permission to access this record"
  }
}
```

---

## Examples

### Example 1: Create Sales Order

**Request:**
```http
POST /api/sale/orders HTTP/1.1
Host: localhost:8069
Authorization: Bearer <api_key>
X-Odoo-Database: v19_training
Content-Type: application/json

{
  "partner_id": 10,
  "client_order_ref": "CUST-2024-001",
  "order_line": [
    {
      "product_id": 5,
      "product_uom_qty": 2.0,
      "price_unit": 500.0,
      "discount": 10.0,
      "tax_id": [1]
    },
    {
      "product_id": 6,
      "product_uom_qty": 1.0,
      "price_unit": 1000.0,
      "tax_id": [1, 2]
    }
  ]
}
```

**Response:**
```json
{
  "data": {
    "id": 1,
    "name": "SO001",
    "partner_id": 10,
    "partner_name": "Customer ABC",
    "state": "draft",
    "date_order": "2024-01-15T10:30:00",
    "amount_untaxed": 1900.0,
    "amount_tax": 190.0,
    "amount_total": 2090.0,
    "client_order_ref": "CUST-2024-001",
    "order_line": [
      {
        "id": 1,
        "product_id": 5,
        "product_name": "Product XYZ",
        "product_uom_qty": 2.0,
        "price_unit": 500.0,
        "discount": 10.0,
        "tax_id": [1]
      },
      {
        "id": 2,
        "product_id": 6,
        "product_name": "Product ABC",
        "product_uom_qty": 1.0,
        "price_unit": 1000.0,
        "discount": 0.0,
        "tax_id": [1, 2]
      }
    ]
  },
  "message": "Sales order created successfully"
}
```

### Example 2: Update Sales Order with Order Lines

**Request:**
```http
PUT /api/sale/orders/1 HTTP/1.1
Host: localhost:8069
Authorization: Bearer <api_key>
X-Odoo-Database: v19_training
Content-Type: application/json

{
  "order_line": [
    {
      "id": 1,
      "product_uom_qty": 3.0
    },
    {
      "id": 2
    },
    {
      "product_id": 7,
      "product_uom_qty": 1.0,
      "price_unit": 750.0
    }
  ]
}
```

**Response:**
```json
{
  "data": {
    "id": 1,
    "name": "SO001",
    "order_line": [
      {
        "id": 1,
        "product_id": 5,
        "product_uom_qty": 3.0,
        "price_unit": 500.0
      },
      {
        "id": 3,
        "product_id": 7,
        "product_name": "Product DEF",
        "product_uom_qty": 1.0,
        "price_unit": 750.0
      }
    ]
  },
  "message": "Sales order updated successfully"
}
```

### Example 3: List with Filtering

**Request:**
```http
GET /api/sale/orders?limit=20&offset=0&partner_id=10&state=draft HTTP/1.1
Host: localhost:8069
Authorization: Bearer <api_key>
X-Odoo-Database: v19_training
Content-Type: application/json
```

**Response:**
```json
{
  "data": [
    {
      "id": 1,
      "name": "SO001",
      "partner_id": 10,
      "state": "draft",
      ...
    },
    {
      "id": 2,
      "name": "SO002",
      "partner_id": 10,
      "state": "draft",
      ...
    }
  ],
  "count": 5,
  "limit": 20,
  "offset": 0
}
```

---

## Rate Limiting

Currently, there is no rate limiting implemented. Future versions may include:
- Rate limiting per API key
- Rate limiting per IP address
- Rate limiting per user

---

## Versioning

Current API version: **v1**

API versioning strategy (future):
- URL-based versioning: `/api/v1/`, `/api/v2/`
- Header-based versioning: `Accept: application/vnd.api+json;version=1`

---

## Support

For API support, please contact:
- Email: support@arkana.com
- Documentation: [Link to docs]
- Issue Tracker: [Link to issues]

---

**Document Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024 | Arkana Team | Initial version |

