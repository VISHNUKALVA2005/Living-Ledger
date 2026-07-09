# The Living Ledger - Resume Project Details

## Project Title
**The Living Ledger: AI-Driven Metadata Observability & Discovery Platform**

---

## One-Line Summary
Developed an enterprise-grade metadata management platform with AI-powered discovery, real-time drift detection, and secure user authentication system.

---

## Project Description (Detailed)

Architected and developed a comprehensive metadata observability platform that autonomously discovers, enriches, and monitors data assets using AI/ML technologies. The system implements a privacy-first approach with statistical analysis, real-time drift detection, and intelligent semantic enrichment through LLM integration.

**Key Achievements:**
- Built a full-stack web application with RESTful API architecture serving 15+ endpoints
- Implemented secure authentication system with bcrypt hashing, JWT sessions, and Gmail OTP integration
- Designed and developed 4-layer architecture: Extraction, Statistical, LLM Enrichment, and Shadow Storage
- Created real-time admin dashboard with IST timezone support and session tracking
- Achieved 100% data privacy compliance by discarding PII after statistical analysis

---

## Technical Stack

### Backend
- **Framework:** FastAPI (Python 3.12)
- **Database:** SQLite with custom ORM layer
- **Authentication:** bcrypt password hashing, session management
- **Email Service:** SMTP (Gmail) for OTP delivery
- **AI/ML:** Google Gemini API for semantic enrichment
- **API Design:** RESTful architecture with Pydantic validation

### Frontend
- **Technologies:** HTML5, CSS3, Vanilla JavaScript
- **Design:** Responsive UI with gradient themes and animations
- **Features:** SPA-like experience with dynamic form switching
- **Security:** Client-side password validation, secure token storage

### DevOps & Tools
- **Version Control:** Git/GitHub
- **Environment Management:** python-dotenv for configuration
- **API Testing:** FastAPI automatic documentation (Swagger/OpenAPI)
- **Timezone Handling:** pytz for IST (UTC+5:30) support

---

## Core Features Implemented

### 1. Authentication & Authorization System
- User registration with admin approval workflow
- Secure login with bcrypt password hashing (12 rounds)
- Password reset via Gmail OTP (6-digit, 10-minute expiration)
- Session tracking with login/logout timestamps
- Role-based access control (User/Admin)

### 2. Admin Dashboard
- Real-time user management interface
- Approve/reject pending user registrations
- Monitor active sessions with IP tracking
- View complete login/logout history
- Auto-refresh every 10 seconds
- All timestamps in Indian Standard Time (IST)

### 3. Metadata Discovery Pipeline
- Automatic DDL extraction from data sources
- Statistical profiling (mean, std dev, entropy, distribution)
- AI-powered semantic description generation
- Privacy-first sampling (data discarded after analysis)
- Version control for metadata entities

### 4. Data Quality Monitoring
- Real-time drift detection comparing historical metrics
- Severity-based alerting (low/medium/high/critical)
- Alert acknowledgment workflow
- Historical metrics tracking

### 5. Entity Management
- CRUD operations for metadata entities
- Certification workflow (certify/uncertify/deny)
- Search functionality with semantic matching
- Manual entity creation interface

---

## Architecture & Design Patterns

### Layered Architecture
1. **Extraction Layer:** Database connectivity and DDL extraction
2. **Statistical Engine:** Privacy-preserving data profiling
3. **LLM Service:** AI-powered semantic enrichment
4. **Shadow Layer:** Persistent metadata storage and retrieval

### Design Patterns Used
- **Repository Pattern:** Database abstraction layer
- **Service Layer Pattern:** Business logic separation
- **Factory Pattern:** Data source connection management
- **Observer Pattern:** Drift detection and alerting

### Database Schema
- **users:** Authentication and profile data
- **user_sessions:** Login/logout tracking
- **password_resets:** OTP management with expiration
- **metadata_entities:** Core metadata storage
- **historical_metrics:** Time-series metrics for drift detection

---

## Key Technical Implementations

### Security Features
- Password strength validation (8+ chars, uppercase, lowercase, number)
- SQL injection prevention through parameterized queries
- CORS middleware for cross-origin security
- Environment variable management for sensitive credentials
- Session-based authentication with secure token handling

### Email Integration
- Professional HTML email templates
- SMTP SSL connection (port 465)
- Fallback to terminal output for development
- OTP expiration tracking with IST timezone

### API Endpoints (15+)
- `/api/v1/auth/login` - User authentication
- `/api/v1/auth/signup` - User registration
- `/api/v1/auth/forgot-password` - OTP generation
- `/api/v1/auth/reset-password` - Password reset
- `/api/v1/admin/users` - User management
- `/api/v1/admin/sessions` - Session tracking
- `/api/v1/metadata/process` - Data source processing
- `/api/v1/metadata/entities` - Entity CRUD
- `/api/v1/metadata/search` - Semantic search
- `/api/v1/metadata/certify` - Certification workflow
- `/api/v1/metadata/alerts` - Drift alerts

---

## Quantifiable Results

- **15+ RESTful API endpoints** with full CRUD operations
- **4-layer architecture** for separation of concerns
- **100% privacy compliance** - no PII stored
- **Real-time monitoring** with 10-second refresh intervals
- **6-digit OTP** with 10-minute expiration for security
- **IST timezone support** across all timestamps
- **Responsive UI** supporting mobile, tablet, and desktop
- **Session tracking** with IP address and user agent logging

---

## Resume Bullet Points (Choose 3-5)

### Option 1: Full-Stack Focus
• Architected and developed an AI-driven metadata observability platform using FastAPI, SQLite, and Google Gemini API, implementing a 4-layer architecture with extraction, statistical analysis, LLM enrichment, and shadow storage layers

• Built secure authentication system with bcrypt hashing, Gmail OTP integration, and role-based access control, managing user sessions with IST timezone support and real-time admin dashboard

• Designed 15+ RESTful API endpoints with Pydantic validation, implementing CRUD operations for metadata entities, drift detection alerts, and certification workflows with 100% data privacy compliance

### Option 2: Backend/API Focus
• Developed enterprise-grade RESTful API using FastAPI with 15+ endpoints, implementing secure authentication (bcrypt, JWT), Gmail OTP integration, and role-based authorization for metadata management platform

• Engineered 4-layer metadata processing pipeline with automatic DDL extraction, statistical profiling, AI-powered semantic enrichment via Google Gemini API, and real-time drift detection with severity-based alerting

• Implemented privacy-first data architecture with statistical sampling, automatic PII disposal, and persistent metadata storage using SQLite with custom ORM layer and IST timezone support

### Option 3: AI/ML Focus
• Built AI-powered metadata discovery system integrating Google Gemini API for semantic enrichment, generating business-friendly descriptions and domain classifications from technical database schemas

• Developed statistical engine for privacy-preserving data profiling, calculating entropy, distribution patterns, and drift detection across time-series metrics without storing sensitive PII data

• Implemented real-time data quality monitoring with automated drift detection, comparing current metrics against historical baselines and generating severity-based alerts for proactive data governance

### Option 4: Security Focus
• Designed and implemented comprehensive authentication system with bcrypt password hashing (12 rounds), Gmail SMTP OTP delivery, session management, and admin approval workflow for enterprise security

• Built secure RESTful API with CORS middleware, SQL injection prevention through parameterized queries, environment-based credential management, and role-based access control

• Developed real-time session tracking system monitoring user login/logout activity, IP addresses, and user agents with IST timezone support and auto-refresh admin dashboard

### Option 5: Concise (All-in-One)
• Developed full-stack metadata observability platform using FastAPI, SQLite, and Google Gemini API with secure authentication (bcrypt, Gmail OTP), real-time drift detection, and AI-powered semantic enrichment

• Architected 4-layer system processing 15+ API endpoints, implementing privacy-first statistical analysis, certification workflows, and admin dashboard with IST timezone support

• Achieved 100% data privacy compliance through statistical sampling without PII storage, real-time monitoring with severity-based alerting, and role-based access control

---

## Skills Demonstrated

### Programming & Frameworks
- Python (FastAPI, Pydantic, asyncio)
- JavaScript (ES6+, async/await, Fetch API)
- HTML5/CSS3 (Responsive Design, Flexbox, Grid)
- SQL (SQLite, Database Design)

### Backend Development
- RESTful API Design
- Authentication & Authorization
- Session Management
- Email Integration (SMTP)
- Database Modeling

### AI/ML Integration
- LLM API Integration (Google Gemini)
- Prompt Engineering
- Statistical Analysis
- Drift Detection Algorithms

### Security
- Password Hashing (bcrypt)
- OTP Generation & Validation
- CORS Configuration
- SQL Injection Prevention
- Environment Variable Management

### Software Engineering
- Layered Architecture
- Design Patterns (Repository, Service, Factory)
- Error Handling & Logging
- API Documentation
- Version Control (Git)

---

## Project Links (For Resume)

**GitHub:** [Your GitHub Repository URL]
**Live Demo:** [If deployed]
**Documentation:** Available in repository

---

## Interview Talking Points

1. **Architecture Decision:** Why 4-layer architecture?
   - Separation of concerns for maintainability
   - Each layer has single responsibility
   - Easy to test and scale independently

2. **Privacy-First Approach:** How do you ensure data privacy?
   - Statistical sampling without storing raw data
   - Immediate disposal of PII after analysis
   - Only metadata and statistics persisted

3. **AI Integration:** How does LLM enrichment work?
   - Schema metadata + statistics sent to Gemini API
   - Generates business-friendly descriptions
   - Confidence scoring for quality assurance

4. **Drift Detection:** How do you detect data quality issues?
   - Compare current metrics vs historical baselines
   - Calculate percentage drift for key metrics
   - Severity classification based on thresholds

5. **Security Implementation:** How is authentication secured?
   - bcrypt with 12 rounds for password hashing
   - OTP with 10-minute expiration
   - Session tracking with IP validation
   - Admin approval workflow for new users

---

## Technologies Summary (For Skills Section)

**Languages:** Python, JavaScript, HTML5, CSS3, SQL
**Frameworks:** FastAPI, Pydantic
**Databases:** SQLite
**APIs:** Google Gemini AI, Gmail SMTP
**Tools:** Git, VS Code, Postman
**Concepts:** RESTful API, Authentication, ORM, Responsive Design, AI/ML Integration
