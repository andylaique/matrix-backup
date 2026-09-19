# 🔐 SecureReader

**SecureReader** is an accessibility-focused platform designed to make visual and text-based digital content more accessible through screen understanding, content processing, and assistive interaction.

The project combines a **FastAPI backend**, database persistence, authentication, metrics, rate limiting, a web interface, and a structured application package under `secure_reader`.

## 🎯 Overview

SecureReader is built around the idea of making digital content easier to access for users who rely on assistive technologies.

The backend provides the infrastructure for:

* User registration and account management
* Authentication and authorization
* Usage metrics
* Administrative workflows
* Database persistence
* API access for the application and dashboard
* Rate limiting and security controls
* Database migrations

The repository contains both backend and web-facing components, with the FastAPI application exposed through `main.py`.

## ✨ Core Capabilities

### 🔐 Authentication

The project contains dedicated authentication functionality through `auth.py` and the `secure_reader` application package.

Authentication is integrated with the API rather than being handled directly inside individual endpoint implementations.

### 👤 Registration

The API includes a dedicated registration router and registration model.

This provides the foundation for managing application users and their registration-related data.

### 📊 Usage Metrics

SecureReader includes a dedicated metrics model and metrics router.

The architecture separates metrics functionality from the main registration functionality, making usage data independently accessible through the API.

### 👨‍💼 Administrative Workflows

The project includes a `pending_admin` model and corresponding router, providing backend support for administrative approval workflows.

### 🛡️ Rate Limiting

The API uses **SlowAPI** for request-rate limiting.

`main.py` configures a limiter and registers a handler for `RateLimitExceeded`, helping protect API endpoints from excessive requests.

### 🌐 CORS

The FastAPI application configures CORS middleware and explicitly defines allowed origins.

The current application configuration includes localhost development origins such as ports `3000` and `3001`.

## 🏗️ Architecture

The application follows a modular backend architecture:

```text
                    ┌─────────────────────┐
                    │   Web / Mobile UI   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │      FastAPI        │
                    │       API           │
                    └──────────┬──────────┘
                               │
             ┌─────────────────┼─────────────────┐
             │                 │                 │
             ▼                 ▼                 ▼
       Registration         Metrics        Admin Workflow
             │                 │                 │
             └─────────────────┼─────────────────┘
                               ▼
                    ┌─────────────────────┐
                    │   secure_reader     │
                    │   Application Layer │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    SQLAlchemy       │
                    │    Database Layer   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │       Database      │
                    └─────────────────────┘
```

The repository separates application functionality into dedicated modules rather than placing the entire backend inside a single file.

## 📂 Project Structure

```text
matrix-backup/
│
├── alembic/
│   └── Database migration files
│
├── app/
│   └── Application/web assets
│
├── public/
│   └── Public web assets
│
├── secure_reader/
│   ├── models/
│   │   ├── registration
│   │   ├── metrics
│   │   └── pending_admin
│   │
│   ├── routers/
│   │   ├── registration
│   │   ├── metrics
│   │   └── pending_admin
│   │
│   └── limiter
│
├── auth.py
│   └── Authentication configuration
│
├── config.py
│   └── Application configuration
│
├── database.py
│   └── Database configuration
│
├── main.py
│   └── FastAPI application entry point
│
├── alembic.ini
│   └── Alembic configuration
│
├── Procfile
│   └── Deployment configuration
│
├── pyproject.toml
│   └── Python project configuration
│
├── requirements.txt
│   └── Python dependencies
│
└── README.md
```

The top-level repository currently contains these components and configuration files.

## 🛠️ Technology Stack

| Technology            | Purpose                              |
| --------------------- | ------------------------------------ |
| **Python 3.12**       | Backend programming language         |
| **FastAPI**           | REST API framework                   |
| **Uvicorn**           | ASGI application server              |
| **SQLAlchemy**        | ORM/database access                  |
| **Pydantic**          | Data validation and settings         |
| **Alembic**           | Database migrations                  |
| **PostgreSQL driver** | PostgreSQL connectivity              |
| **JWT / JOSE**        | Authentication-related functionality |
| **Passlib / bcrypt**  | Password security                    |
| **SlowAPI**           | API rate limiting                    |
| **SendGrid**          | Email functionality                  |
| **Sentry SDK**        | Error monitoring                     |
| **Jinja2**            | Template support                     |
| **Vercel**            | Web/API deployment configuration     |

The dependency list explicitly includes FastAPI, SQLAlchemy, Alembic, PostgreSQL support, Pydantic, JWT libraries, bcrypt, SlowAPI, SendGrid, Sentry, Uvicorn, and related packages.

The project's `pyproject.toml` specifies **Python 3.12**.

## 🔐 Security

Security is an important part of the backend architecture.

The repository includes components for:

* Authentication
* Password hashing
* JWT-related authentication
* Request rate limiting
* CORS configuration
* Database migrations
* Environment-based configuration
* Error monitoring

The API registers a dedicated rate-limit exception handler and uses SlowAPI's limiter.

## 🗄️ Database & Migrations

SecureReader uses **SQLAlchemy** for database interaction and **Alembic** for database schema migrations.

The repository contains:

```text
alembic/
alembic.ini
database.py
```

This allows database schema changes to be managed through versioned migrations rather than relying only on automatic table creation.

## ⚙️ Requirements

The project requires:

* Python **3.12**
* pip
* A supported relational database
* Environment variables required by the application's configuration

Python 3.12 is explicitly specified in `pyproject.toml`.

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/andylaique/matrix-backup.git
```

### 2. Enter the project

```bash
cd matrix-backup
```

### 3. Create a virtual environment

```bash
python3.12 -m venv venv
```

### 4. Activate the environment

#### macOS / Linux

```bash
source venv/bin/activate
```

#### Windows

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

The repository includes a pinned `requirements.txt` containing the project's Python dependencies.

## 🔑 Environment Configuration

Sensitive configuration should be supplied through environment variables rather than committed directly to source control.

Typical configuration areas include:

```text
Database configuration
Authentication secrets
JWT configuration
Email provider configuration
CORS / allowed origins
Application environment
Monitoring configuration
```

Check `config.py` before running the application to identify the exact variables required by the current implementation.

## ▶️ Running Locally

The FastAPI application is created in `main.py`.

Run it with:

```bash
uvicorn main:secure_reader --reload
```

Depending on the deployment configuration, the ASGI application can then be accessed locally through the configured host and port.

## 📚 API Documentation

FastAPI provides interactive API documentation when the application is running.

Open:

```text
http://127.0.0.1:8000/docs
```

Alternative documentation:

```text
http://127.0.0.1:8000/redoc
```

The API is defined through FastAPI routers registered by the main application.

## 🧩 API Modules

The current backend registers dedicated routers for:

### Registration

Handles registration-related API operations.

### Metrics

Provides access to application usage metrics.

### Pending Admin

Handles administrative approval workflow functionality.

These routers are registered centrally in `main.py`.

## 🔄 Request Flow

A typical API request follows this structure:

```text
Client
  │
  ▼
FastAPI
  │
  ▼
Authentication / Security
  │
  ▼
Router
  │
  ▼
Application Logic
  │
  ▼
Database Layer
  │
  ▼
SQL Database
  │
  ▼
API Response
```

This keeps API routing, security, application logic, and persistence concerns separated.

## 🧪 Development & Testing

Useful development commands include:

```bash
# Install dependencies
pip install -r requirements.txt

# Run the application
uvicorn main:secure_reader --reload
```

For API testing, the interactive FastAPI documentation can be used through `/docs`.

## ☁️ Deployment

The repository includes a `Procfile` and a Vercel deployment associated with the project.

**Live deployment:**

https://matrix-backup.vercel.app

The repository metadata identifies the deployed project at the Vercel domain above.

## 📈 Future Improvements

Potential improvements for the project include:

* Expand automated unit and integration test coverage
* Add CI/CD pipelines
* Improve API documentation
* Add structured logging
* Expand observability and monitoring
* Add more granular role-based permissions
* Strengthen automated security testing
* Add comprehensive database migration documentation
* Separate frontend and backend deployment documentation
* Add production deployment instructions

## 👨‍💻 Author

**Andy Laique**

GitHub:
https://github.com/andylaique

Repository:
https://github.com/andylaique/matrix-backup

## 📄 License

No license is currently specified in the repository.

---

## 📌 Project Summary

**SecureReader** combines a FastAPI backend, relational database layer, authentication, registration, metrics, administrative workflows, rate limiting, database migrations, and web deployment configuration into a modular application architecture.

The repository demonstrates practical experience with **Python backend engineering, API development, database design, authentication, security controls, migrations, and deployment**.
