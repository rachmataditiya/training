# Setup & Installation Guide
## Odoo 19 Sales REST API Integration Project

**Version:** 1.0  
**Date:** 2024  
**Author:** Arkana Development Team

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [System Requirements](#system-requirements)
3. [Odoo Setup](#odoo-setup)
4. [Middleware Setup](#middleware-setup)
5. [Frontend Setup](#frontend-setup)
6. [Configuration](#configuration)
7. [Verification](#verification)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Software

- **Python:** 3.10 or higher
- **PostgreSQL:** 12 or higher
- **Node.js:** 18 or higher (for frontend)
- **Git:** Latest version
- **Docker & Docker Compose:** (optional, for containerized setup)

### Required Knowledge

- Basic understanding of Python
- Basic understanding of Odoo framework
- Basic understanding of REST APIs
- Basic understanding of PostgreSQL

---

## System Requirements

### Minimum Requirements

- **CPU:** 2 cores
- **RAM:** 4 GB
- **Storage:** 20 GB free space
- **OS:** Linux, macOS, or Windows (with WSL2)

### Recommended Requirements

- **CPU:** 4+ cores
- **RAM:** 8+ GB
- **Storage:** 50+ GB free space (SSD recommended)
- **OS:** Linux or macOS

---

## Odoo Setup

### 1. Clone or Download Odoo 19

```bash
# If you have Odoo source code
cd /path/to/odoo/v19

# Or clone from official repository
git clone https://github.com/odoo/odoo.git --branch 19.0 --depth 1
cd odoo
```

### 2. Install Python Dependencies

```bash
# Create virtual environment (recommended)
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install requirements
pip install -r requirements.txt
```

### 3. Setup PostgreSQL Database

```bash
# Create database
createdb v19_training

# Or using psql
psql -U postgres
CREATE DATABASE v19_training;
\q
```

### 4. Configure Odoo

Edit `config/odoo.conf`:

```ini
[options]
db_user = odoo
db_password = odoo
db_host = localhost
admin_passwd = arkana
db_name = v19_training
dbfilter = ^v19_training$
addons_path =
    /path/to/odoo/addons,
    /path/to/enterprise,
    /path/to/extra-addons
default_productivity_apps = True
http_interface = 127.0.0.1
http_port = 8069
```

### 5. Install sale_rest_api Module

```bash
# Ensure module is in extra-addons path
# Module location: extra-addons/sale_rest_api

# Start Odoo
./odoo-bin -c config/odoo.conf

# Or using Python
python odoo-bin -c config/odoo.conf
```

### 6. Install Module in Odoo

1. Open browser: `http://localhost:8069`
2. Login as admin
3. Go to: Apps → Update Apps List
4. Search: "Sales REST API"
5. Click Install

### 7. Generate API Key

1. Go to: Settings → Users & Companies → Users
2. Select user (e.g., admin)
3. Go to API Keys tab
4. Click "New API Key"
5. Set:
   - **Name:** "REST API Key"
   - **Scope:** `rpc`
   - **Expiration:** (optional)
6. **Copy the API key** (you'll need it for middleware configuration)

---

## Middleware Setup

### 1. Navigate to Middleware Directory

```bash
cd middleware/odooware/backend
```

### 2. Install Python Dependencies

**Using uv (recommended):**

```bash
# Install uv if not already installed
curl -LsSf https://astral.sh/uv/install.sh | sh

# Sync dependencies
uv sync

# Activate virtual environment
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

**Using pip (alternative):**

```bash
# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt  # If available
# Or install from pyproject.toml
pip install -e .
```

### 3. Setup Environment Variables

Create `.env` file in `middleware/odooware/` directory:

```bash
cd middleware/odooware
touch .env
```

Edit `.env`:

```env
# Project
PROJECT_NAME="Odoo Sales API"
ENVIRONMENT=local

# Database
POSTGRES_SERVER=localhost
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=changethis
POSTGRES_DB=odooware

# Security
SECRET_KEY=changethis  # Generate with: python -c "import secrets; print(secrets.token_urlsafe(32))"

# First Superuser
FIRST_SUPERUSER=admin@example.com
FIRST_SUPERUSER_PASSWORD=changethis

# Odoo Integration
ODOO_URL=http://127.0.0.1:8069
ODOO_API_KEY=your_api_key_here  # From Odoo step 7
ODOO_DATABASE=v19_training

# Frontend
FRONTEND_HOST=http://localhost:5173

# CORS (optional)
BACKEND_CORS_ORIGINS=["http://localhost:5173","http://localhost:5174"]
```

**Important:** Replace `changethis` values with secure values!

**Generate SECRET_KEY:**
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

### 4. Setup Database

```bash
# Create database
createdb odooware

# Or using psql
psql -U postgres
CREATE DATABASE odooware;
\q
```

### 5. Run Database Migrations

```bash
cd backend
source .venv/bin/activate

# Run migrations
alembic upgrade head
```

### 6. Create Initial Data

```bash
# Run initial data script (if available)
python -m app.initial_data
```

### 7. Start Middleware Server

**Development mode (with auto-reload):**

```bash
cd backend
source .venv/bin/activate

fastapi run app/main.py --reload
```

**Production mode:**

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Server should be running at: `http://localhost:8000`

### 8. Verify Middleware

```bash
# Check health endpoint
curl http://localhost:8000/health

# Check API docs
open http://localhost:8000/docs
```

---

## Frontend Setup

### 1. Navigate to Frontend Directory

```bash
cd middleware/odooware/frontend
```

### 2. Install Node Dependencies

```bash
npm install
```

### 3. Setup Environment Variables

Create `.env` file:

```bash
touch .env
```

Edit `.env`:

```env
VITE_API_URL=http://localhost:8000/api/v1
```

### 4. Start Development Server

```bash
npm run dev
```

Frontend should be running at: `http://localhost:5173`

### 5. Verify Frontend

Open browser: `http://localhost:5173`

---

## Docker Setup (Alternative)

### 1. Using Docker Compose

```bash
cd middleware/odooware

# Copy environment file
cp .env.example .env
# Edit .env with your values

# Start services
docker compose up -d

# Check logs
docker compose logs -f

# Stop services
docker compose down
```

### 2. Docker Compose Services

- **backend:** FastAPI middleware
- **frontend:** React frontend
- **postgres:** PostgreSQL database
- **traefik:** Reverse proxy (optional)

---

## Configuration

### Odoo Configuration

**File:** `config/odoo.conf`

Key settings:
- `addons_path`: Paths to addons directories
- `db_name`: Database name
- `http_port`: Odoo HTTP port (default: 8069)

### Middleware Configuration

**File:** `middleware/odooware/.env`

Key settings:
- `ODOO_URL`: Odoo base URL
- `ODOO_API_KEY`: API key from Odoo
- `ODOO_DATABASE`: Odoo database name
- `SECRET_KEY`: JWT secret key
- `POSTGRES_*`: Database credentials

### Frontend Configuration

**File:** `middleware/odooware/frontend/.env`

Key settings:
- `VITE_API_URL`: Middleware API URL

---

## Verification

### 1. Verify Odoo

```bash
# Check Odoo is running
curl http://localhost:8069/web/health

# Test API endpoint (with API key)
curl -X GET "http://localhost:8069/api/sale/orders" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "X-Odoo-Database: v19_training"
```

### 2. Verify Middleware

```bash
# Check health
curl http://localhost:8000/health

# Test login
curl -X POST "http://localhost:8000/api/v1/login" \
  -H "Content-Type: application/json" \
  -d '{"username":"admin@example.com","password":"changethis"}'

# Test sales endpoint (with JWT token)
curl -X GET "http://localhost:8000/api/v1/sales/orders" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### 3. Verify Frontend

1. Open: `http://localhost:5173`
2. Login with credentials
3. Navigate to Sales Orders page
4. Verify data is loading

### 4. End-to-End Test

1. Create a test Sales Order in Odoo
2. Verify it appears in frontend
3. Create a new order from frontend
4. Verify it appears in Odoo

---

## Troubleshooting

### Odoo Issues

**Problem: Module not found**
- Solution: Check `addons_path` in `odoo.conf`
- Ensure `sale_rest_api` is in `extra-addons` directory

**Problem: Database connection error**
- Solution: Check PostgreSQL is running
- Verify database credentials in `odoo.conf`
- Check database exists: `psql -l`

**Problem: API endpoint returns 404**
- Solution: Ensure module is installed
- Check route is registered: `http://localhost:8069/api/sale/orders`
- Restart Odoo server

**Problem: 401 Unauthorized**
- Solution: Verify API key is correct
- Check API key is not expired
- Ensure `X-Odoo-Database` header is set

### Middleware Issues

**Problem: Cannot connect to Odoo**
- Solution: Check `ODOO_URL` in `.env`
- Verify Odoo is running: `curl http://localhost:8069`
- Check network connectivity

**Problem: Database migration errors**
- Solution: Check PostgreSQL is running
- Verify database credentials
- Try: `alembic downgrade -1` then `alembic upgrade head`

**Problem: JWT token invalid**
- Solution: Check `SECRET_KEY` is set correctly
- Regenerate `SECRET_KEY` if needed
- Clear browser localStorage and login again

### Frontend Issues

**Problem: CORS errors**
- Solution: Check `BACKEND_CORS_ORIGINS` in middleware `.env`
- Add frontend URL to CORS origins
- Restart middleware server

**Problem: API connection failed**
- Solution: Check `VITE_API_URL` in frontend `.env`
- Verify middleware is running
- Check browser console for errors

**Problem: Build errors**
- Solution: Clear node_modules and reinstall: `rm -rf node_modules && npm install`
- Check Node.js version: `node --version` (should be 18+)
- Clear build cache: `rm -rf dist`

### General Issues

**Problem: Port already in use**
- Solution: Change port in configuration
- Kill process using port:
  ```bash
  # Linux/macOS
  lsof -ti:8069 | xargs kill -9
  
  # Windows
  netstat -ano | findstr :8069
  taskkill /PID <PID> /F
  ```

**Problem: Permission denied**
- Solution: Check file permissions
- Use `sudo` if necessary (Linux/macOS)
- Run as administrator (Windows)

---

## Next Steps

After successful setup:

1. **Read Development Guide:** See `06-Development-Guide.md`
2. **Review API Documentation:** See `04-API-Documentation.md`
3. **Run Tests:** See Development Guide for testing instructions
4. **Start Development:** Begin implementing features

---

## Support

For setup issues:
- Check troubleshooting section above
- Review logs for error messages
- Contact: support@arkana.com

---

**Document Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024 | Arkana Team | Initial version |

