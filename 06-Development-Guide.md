# Development Guide
## Odoo 19 Sales REST API Integration Project

**Version:** 1.0  
**Date:** 2024  
**Author:** Arkana Development Team

---

## Table of Contents

1. [Development Environment](#development-environment)
2. [Code Structure](#code-structure)
3. [Coding Standards](#coding-standards)
4. [Development Workflow](#development-workflow)
5. [Testing](#testing)
6. [Debugging](#debugging)
7. [Common Tasks](#common-tasks)
8. [Best Practices](#best-practices)

---

## Development Environment

### Required Tools

- **IDE:** VS Code (recommended) or PyCharm
- **Python:** 3.10+ with virtual environment
- **Node.js:** 18+ with npm
- **Git:** For version control
- **PostgreSQL:** 12+ (or Docker)

### VS Code Extensions (Recommended)

**Python:**
- Python
- Pylance
- Ruff

**Odoo:**
- Odoo Snippets
- XML

**Frontend:**
- ESLint
- Prettier
- TypeScript and JavaScript Language Features

**General:**
- GitLens
- Docker
- REST Client

---

## Code Structure

### Odoo Module Structure

```
sale_rest_api/
├── __init__.py
├── __manifest__.py          # Module metadata
├── controllers/
│   ├── __init__.py
│   └── sale_api.py         # REST API controller
├── security/
│   └── ir.model.access.csv # Access control
└── tests/
    ├── __init__.py
    └── test_sale_rest_api.py
```

### Middleware Structure

```
backend/app/
├── main.py                  # FastAPI app
├── api/
│   ├── main.py             # API router
│   ├── deps.py             # Dependencies
│   └── routes/
│       └── sales.py        # Sales routes
├── core/
│   ├── config.py           # Settings
│   ├── db.py               # Database
│   └── security.py         # JWT & auth
├── services/
│   └── odoo_client.py      # Odoo client
└── models.py               # SQLModel models
```

### Frontend Structure

```
frontend/src/
├── routes/                 # TanStack Router routes
├── components/             # React components
├── lib/                    # Utilities
├── hooks/                  # Custom hooks
└── types/                  # TypeScript types
```

---

## Coding Standards

### Python (Odoo & Middleware)

**Follow PEP 8:**
- Use 4 spaces for indentation
- Maximum line length: 88 characters (Black default)
- Use snake_case for functions and variables
- Use PascalCase for classes

**Odoo Specific:**
- Follow Odoo coding guidelines
- Use `@api.model`, `@api.depends`, etc. decorators
- Use `_()` for translatable strings
- Use `_logger` for logging

**Example:**
```python
from odoo import api, fields, models, _
import logging

_logger = logging.getLogger(__name__)

class SaleOrderAPIController(http.Controller):
    """REST API Controller for Sales Orders"""
    
    @http.route('/api/sale/orders', type='http', auth='bearer', methods=['GET'], csrf=False)
    def list_orders(self, **kwargs):
        """List sales orders"""
        try:
            # Implementation
            pass
        except Exception as e:
            _logger.exception("Error listing sales orders")
            return self._error_response(...)
```

### TypeScript/JavaScript (Frontend)

**Follow:**
- ESLint configuration
- Prettier formatting
- TypeScript strict mode

**React:**
- Use functional components with hooks
- Use TypeScript for type safety
- Follow React best practices

**Example:**
```typescript
import { useQuery } from '@tanstack/react-query';

interface SalesOrder {
  id: number;
  name: string;
  // ...
}

export function useSalesOrders(params?: { limit?: number; offset?: number }) {
  return useQuery<SalesOrder[]>({
    queryKey: ['sales-orders', params],
    queryFn: async () => {
      const response = await apiClient.get('/sales/orders', { params });
      return response.data.data;
    },
  });
}
```

---

## Development Workflow

### 1. Setup Development Environment

```bash
# Activate Python virtual environment
source venv/bin/activate  # or .venv/bin/activate

# Install dependencies
pip install -r requirements.txt  # Odoo
uv sync  # Middleware (if using uv)

# Install frontend dependencies
cd frontend
npm install
```

### 2. Start Development Servers

**Terminal 1 - Odoo:**
```bash
cd /path/to/odoo/v19
./odoo-bin -c config/odoo.conf --dev=all
```

**Terminal 2 - Middleware:**
```bash
cd middleware/odooware/backend
source .venv/bin/activate
fastapi run app/main.py --reload
```

**Terminal 3 - Frontend:**
```bash
cd middleware/odooware/frontend
npm run dev
```

### 3. Create Feature Branch

```bash
git checkout -b feature/your-feature-name
```

### 4. Make Changes

- Write code following coding standards
- Add tests
- Update documentation if needed

### 5. Test Changes

```bash
# Odoo tests
cd extra-addons/sale_rest_api
python -m pytest tests/

# Middleware tests
cd middleware/odooware/backend
pytest

# Frontend tests
cd middleware/odooware/frontend
npm test
```

### 6. Commit Changes

```bash
git add .
git commit -m "feat: add new feature"
```

**Commit Message Format:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `style:` Code style changes
- `refactor:` Code refactoring
- `test:` Test changes
- `chore:` Maintenance tasks

### 7. Push and Create Pull Request

```bash
git push origin feature/your-feature-name
```

Create PR for code review.

---

## Testing

### Odoo Module Tests

**Location:** `extra-addons/sale_rest_api/tests/`

**Test Class:**
```python
from odoo.tests import HttpCase, tagged
from odoo.addons.sale.tests.common import SaleCommon

@tagged('post_install', '-at_install')
class TestSaleRestAPI(HttpCase, SaleCommon):
    """Test REST API endpoints"""
    
    def test_list_orders(self):
        """Test GET /api/sale/orders"""
        # Test implementation
        pass
```

**Run Tests:**
```bash
# Run all tests
./odoo-bin -c config/odoo.conf --test-enable --test-tags=sale_rest_api

# Run specific test
./odoo-bin -c config/odoo.conf --test-enable --test-tags=sale_rest_api.test_list_orders
```

### Middleware Tests

**Location:** `middleware/odooware/backend/tests/`

**Test Example:**
```python
import pytest
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_list_sales_orders():
    """Test GET /api/v1/sales/orders"""
    response = client.get(
        "/api/v1/sales/orders",
        headers={"Authorization": "Bearer test_token"}
    )
    assert response.status_code == 200
```

**Run Tests:**
```bash
cd middleware/odooware/backend
pytest

# With coverage
pytest --cov=app --cov-report=html
```

### Frontend Tests

**Location:** `middleware/odooware/frontend/tests/`

**Test Example:**
```typescript
import { render, screen } from '@testing-library/react';
import { SalesOrderList } from '../components/SalesOrderList';

test('renders sales orders list', () => {
  render(<SalesOrderList />);
  // Test assertions
});
```

**Run Tests:**
```bash
cd middleware/odooware/frontend
npm test
```

---

## Debugging

### Odoo Debugging

**Enable Debug Mode:**
```bash
./odoo-bin -c config/odoo.conf --dev=all
```

**Add Breakpoints:**
```python
import pdb; pdb.set_trace()  # Python debugger
```

**View Logs:**
- Check console output
- Check log files in `log/` directory

**Common Issues:**
- Module not found: Check `addons_path`
- Route not found: Restart Odoo, check route registration
- Permission error: Check access rights

### Middleware Debugging

**VS Code Debug Configuration:**

Create `.vscode/launch.json`:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: FastAPI",
      "type": "python",
      "request": "launch",
      "program": "${workspaceFolder}/backend/app/main.py",
      "console": "integratedTerminal",
      "justMyCode": true
    }
  ]
}
```

**Add Breakpoints:**
- Click left margin in VS Code
- Or use `breakpoint()` function

**View Logs:**
- Check console output
- Check application logs

### Frontend Debugging

**Browser DevTools:**
- Open browser DevTools (F12)
- Check Console for errors
- Check Network tab for API calls
- Use React DevTools extension

**VS Code Debugging:**
- Use Chrome Debugger extension
- Set breakpoints in TypeScript files

**Common Issues:**
- CORS errors: Check middleware CORS settings
- API errors: Check network tab, verify API URL
- Type errors: Check TypeScript compiler output

---

## Common Tasks

### Add New API Endpoint (Odoo)

1. **Add route in controller:**
```python
@http.route('/api/sale/orders/<int:order_id>/cancel', type='http', auth='bearer', methods=['POST'], csrf=False)
def cancel_order(self, order_id, **kwargs):
    """Cancel sales order"""
    # Implementation
    pass
```

2. **Add test:**
```python
def test_cancel_order(self):
    """Test POST /api/sale/orders/<id>/cancel"""
    # Test implementation
    pass
```

3. **Update API documentation**

### Add New API Endpoint (Middleware)

1. **Add route:**
```python
@router.post("/orders/{order_id}/cancel")
async def cancel_sales_order(
    current_user: CurrentUser,
    order_id: int
) -> Any:
    """Cancel sales order"""
    client = OdooClient()
    result = await client.cancel_sales_order(order_id)
    return result
```

2. **Add method in OdooClient:**
```python
async def cancel_sales_order(self, order_id: int) -> dict[str, Any]:
    """Cancel sales order"""
    return await self._request("POST", f"/api/sale/orders/{order_id}/cancel")
```

3. **Add test**
4. **Update API documentation**

### Add New Frontend Feature

1. **Create component:**
```typescript
// components/SalesOrderCancel.tsx
export function SalesOrderCancel({ orderId }: { orderId: number }) {
  // Component implementation
}
```

2. **Add route:**
```typescript
// routes/sales/$orderId.tsx
export const Route = createFileRoute('/sales/$orderId')({
  component: SalesOrderDetail,
});
```

3. **Add hook (if needed):**
```typescript
// hooks/useCancelSalesOrder.ts
export function useCancelSalesOrder() {
  return useMutation({
    mutationFn: (orderId: number) =>
      apiClient.post(`/sales/orders/${orderId}/cancel`),
  });
}
```

4. **Add test**

### Database Migration (Middleware)

1. **Create migration:**
```bash
cd middleware/odooware/backend
alembic revision --autogenerate -m "Add new field to user"
```

2. **Review migration file:**
```python
# alembic/versions/xxx_add_new_field.py
def upgrade():
    op.add_column('user', sa.Column('new_field', sa.String(), nullable=True))

def downgrade():
    op.drop_column('user', 'new_field')
```

3. **Apply migration:**
```bash
alembic upgrade head
```

---

## Best Practices

### Code Quality

1. **Write Clean Code:**
   - Meaningful variable names
   - Small, focused functions
   - DRY (Don't Repeat Yourself)
   - SOLID principles

2. **Add Comments:**
   - Explain "why", not "what"
   - Use docstrings for functions/classes
   - Remove commented-out code

3. **Error Handling:**
   - Use try-except blocks
   - Log errors with context
   - Return meaningful error messages
   - Don't expose sensitive information

### Security

1. **Never commit secrets:**
   - Use `.env` files (in `.gitignore`)
   - Use environment variables
   - Rotate API keys regularly

2. **Validate Input:**
   - Validate all user input
   - Use type hints/TypeScript
   - Sanitize data

3. **Access Control:**
   - Check permissions at every layer
   - Use Odoo access rights
   - Implement role-based access (future)

### Performance

1. **Database:**
   - Use indexes on frequently queried fields
   - Use pagination for large datasets
   - Avoid N+1 queries

2. **API:**
   - Use async/await for I/O operations
   - Implement caching where appropriate
   - Use connection pooling

3. **Frontend:**
   - Use React Query caching
   - Lazy load components
   - Optimize bundle size

### Testing

1. **Write Tests:**
   - Unit tests for business logic
   - Integration tests for APIs
   - E2E tests for critical flows

2. **Test Coverage:**
   - Aim for 80%+ coverage
   - Test edge cases
   - Test error scenarios

3. **Test Data:**
   - Use fixtures/test data
   - Clean up after tests
   - Isolate test data

### Documentation

1. **Code Documentation:**
   - Docstrings for all functions/classes
   - Type hints/TypeScript types
   - README files for modules

2. **API Documentation:**
   - Keep API docs up to date
   - Include examples
   - Document error responses

3. **Commit Messages:**
   - Clear, descriptive messages
   - Reference issue numbers
   - Follow commit message format

---

## Useful Commands

### Odoo

```bash
# Start Odoo
./odoo-bin -c config/odoo.conf

# Start with debug mode
./odoo-bin -c config/odoo.conf --dev=all

# Update module
./odoo-bin -c config/odoo.conf -u sale_rest_api

# Run tests
./odoo-bin -c config/odoo.conf --test-enable --test-tags=sale_rest_api
```

### Middleware

```bash
# Start server
fastapi run app/main.py --reload

# Run tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Database migration
alembic upgrade head
alembic downgrade -1
```

### Frontend

```bash
# Start dev server
npm run dev

# Build for production
npm run build

# Run tests
npm test

# Lint
npm run lint
```

### Git

```bash
# Create feature branch
git checkout -b feature/name

# Commit changes
git add .
git commit -m "feat: description"

# Push branch
git push origin feature/name
```

---

## Resources

### Documentation

- **Odoo:** https://www.odoo.com/documentation/19.0/
- **FastAPI:** https://fastapi.tiangolo.com/
- **React:** https://react.dev/
- **TanStack Query:** https://tanstack.com/query/latest

### Tools

- **Postman:** API testing
- **VS Code:** IDE
- **Docker:** Containerization
- **Git:** Version control

---

## Support

For development questions:
- Check documentation
- Review code examples
- Contact: dev@arkana.com

---

**Document Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024 | Arkana Team | Initial version |

