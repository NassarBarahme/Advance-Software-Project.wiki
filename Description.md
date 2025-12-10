# HealthPal - Detailed Project Description

**Advanced Software Engineering Course Project - Fall 2025**

---

##  Table of Contents

1. [Project Motivation](#project-motivation)
2. [Technology Stack Justification](#technology-stack-justification)
3. [System Architecture](#system-architecture)
4. [Database Design](#database-design)
5. [API Documentation](#api-documentation)
6. [Feature Implementation](#feature-implementation)
7. [Security Implementation](#security-implementation)
8. [Testing Strategy](#testing-strategy)
9. [Deployment Guide](#deployment-guide)
10. [Development Workflow](#development-workflow)

---

##  Project Motivation

### Healthcare Crisis Context

The Palestinian healthcare system faces unprecedented challenges due to infrastructure collapse, resource limitations, and restricted access to medical services. HealthPal addresses these critical needs through a comprehensive digital platform.

### Project Goals

1. **Accessibility**: Enable remote access to medical consultations
2. **Transparency**: Provide clear donation tracking and fund allocation
3. **Efficiency**: Streamline medication and equipment distribution
4. **Support**: Offer mental health services and trauma counseling
5. **Education**: Deliver health information and public alerts
6. **Integration**: Connect NGOs, donors, and healthcare providers

---

##  Technology Stack Justification

### Backend: Node.js + Express.js

**Chosen Over: Django (Python) and Spring Boot (Java)**

#### Advantages

**1. Development Efficiency**
- **Rapid Prototyping**: JavaScript ecosystem enables fast development cycles
- **Single Language**: Full-stack JavaScript reduces cognitive load
- **Rich NPM Ecosystem**: 2M+ packages for healthcare-specific needs
- **Asynchronous I/O**: Non-blocking operations ideal for concurrent consultations

**2. Scalability**
- **Event-Driven Architecture**: Efficiently handles multiple concurrent requests
- **Horizontal Scaling**: Easy to distribute across multiple servers
- **Connection Pooling**: MySQL connection pool optimizes database access
- **Microservices Ready**: Can be easily split into microservices if needed

**3. Security**
- **Mature Libraries**: Helmet, express-validator, JWT provide enterprise-grade security
- **Active Community**: Regular security patches and updates
- **Input Validation**: Built-in middleware prevents injection attacks
- **Stateless Authentication**: JWT enables distributed authentication

**4. Real-time Capabilities**
- **Socket.io Integration**: Seamless WebSocket support for live consultations
- **Event Emitters**: Natural pattern for notification systems
- **Streaming Support**: Efficient for file uploads and downloads

**5. Maintainability**
- **MVC Pattern**: Clear separation of concerns
- **Modular Structure**: Easy to add new features
- **Code Reusability**: Middleware and utility functions promote DRY
- **Comprehensive Testing**: Jest and Supertest enable thorough testing

#### Why Not Django?
- More verbose for API-only projects
- Python's GIL limits true parallelism
- Heavier framework with unnecessary features for pure API
- More complex deployment configuration

#### Why Not Spring Boot?
- Significantly more boilerplate code
- Longer development iteration cycles
- Higher memory footprint (400MB+ vs 50MB for Node)
- Slower startup times affecting development

### Database: MySQL 8.0

**Chosen Over: MongoDB and PostgreSQL**

#### Advantages

**1. Relational Structure**
- **Complex Relationships**: Healthcare has intricate entity relationships
- **Data Integrity**: Foreign keys ensure referential integrity
- **ACID Compliance**: Critical for medical records and financial transactions
- **Normalization**: Reduces data redundancy in patient records

**2. Performance**
- **Query Optimization**: Excellent for complex joins and aggregations
- **Indexing**: Fast lookups for patient searches and case queries
- **Connection Pooling**: Handles 100+ concurrent connections efficiently
- **Partitioning**: Can scale to millions of records

**3. Maturity & Reliability**
- **Battle-Tested**: Proven in healthcare systems worldwide
- **Comprehensive Backup**: Point-in-time recovery for critical data
- **Replication**: Master-slave setup for high availability
- **Audit Trails**: Built-in logging for compliance

**4. Security**
- **Encryption**: Data at rest and in transit
- **Access Control**: Granular permission system
- **Audit Logging**: Track all data modifications
- **Compliance Ready**: Meets healthcare data regulations

---

##  System Architecture

### Three-Layer Architecture

```
┌─────────────────────────────────────────────────────┐
│                  CLIENT LAYER                       │
│  Web Apps  │  Mobile Apps  │  Third-party APIs     │
└────────────────────┬────────────────────────────────┘
                     │ HTTP/HTTPS Requests
                     │
┌────────────────────▼────────────────────────────────┐
│              APPLICATION LAYER                       │
│  ┌──────────────────────────────────────────────┐  │
│  │         Express.js Server                    │  │
│  ├──────────────────────────────────────────────┤  │
│  │  Routes Layer                                │  │
│  │  - URL endpoint definitions                  │  │
│  │  - HTTP method mappings                      │  │
│  ├──────────────────────────────────────────────┤  │
│  │  Middleware Layer                            │  │
│  │  - Authentication (JWT)                      │  │
│  │  - Validation (express-validator)            │  │
│  │  - Security (Helmet, CORS)                   │  │
│  │  - Error Handling                            │  │
│  ├──────────────────────────────────────────────┤  │
│  │  Controller Layer                            │  │
│  │  - Business logic                            │  │
│  │  - Request processing                        │  │
│  │  - Response formatting                       │  │
│  ├──────────────────────────────────────────────┤  │
│  │  Model Layer                                 │  │
│  │  - Database queries                          │  │
│  │  - Data validation                           │  │
│  │  - ORM operations                            │  │
│  └──────────────────────────────────────────────┘  │
└────────────────────┬────────────────────────────────┘
                     │ SQL Queries
                     │
┌────────────────────▼────────────────────────────────┐
│                  DATA LAYER                         │
│  ┌─────────────────────────────────────────────┐   │
│  │  MySQL Database Server                      │   │
│  │  - Users & Authentication                   │   │
│  │  - Medical Records                          │   │
│  │  - Donations & Transactions                 │   │
│  │  - Inventory & Resources                    │   │
│  └─────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────┐   │
│  │  File Storage System                        │   │
│  │  - Medical documents                        │   │
│  │  - Profile images                           │   │
│  │  - Certificates                             │   │
│  └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

### Request Flow

1. **Client Request** → HTTP request to Express server
2. **Middleware Processing** → Security, CORS, Authentication, Validation
3. **Route Handling** → Route matches request to controller
4. **Business Logic** → Controller processes request
5. **Data Access** → Model queries MySQL database
6. **Response Formation** → JSON response sent to client

---

##  Database Design

### Entity-Relationship Diagram

```
users ──┬── patients ──── patient_profiles
        │                    │
        │                    └── medical_cases ──┬── medical_case_updates
        │                                        │
        │                                        └── donations ──── donation_transactions
        │
        ├── doctors ──── doctor_certifications
        │      │
        │      └── consultations ──── consultation_messages
        │
        ├── donors
        │
        └── ngo_staff ──── ngos

roles ──── role_permissions ──── permissions

medical_inventory ──── delivery_matches ──── medication_requests

mental_health_sessions

support_groups

health_content

health_alerts

notifications

file_uploads

api_logs
```

### Core Tables

#### Users & Authentication
- **users**: User accounts (email, password_hash, role_id, phone)
- **roles**: System roles (patient, doctor, donor, ngo, pharmacy, admin)
- **permissions**: Granular permissions
- **role_permissions**: Role-permission mapping

#### Healthcare Entities
- **patients**: Patient medical info (blood_type, chronic_conditions, allergies)
- **patient_profiles**: Fundraising profiles (case_title, funding_goal, story)
- **doctors**: Doctor profiles (specialization, license_number, years_experience)
- **doctor_certifications**: Professional certifications

#### Medical Services
- **consultations**: Consultation bookings (scheduled_at, status, consultation_type)
- **consultation_messages**: Chat messages during consultations
- **medical_cases**: Medical case records (diagnosis, treatment_plan, urgency_level)
- **medical_case_updates**: Progress updates for cases

#### Financial
- **donations**: Donation records (amount, donor_id, case_id, payment_method)
- **donation_transactions**: Transaction details (transaction_id, status, receipt_url)

#### Resources
- **medical_inventory**: Medications and equipment (item_type, quantity, expiry_date)
- **medication_requests**: Medication requests (medicine_name, quantity, urgency)
- **delivery_matches**: Match requests with inventory (match_date, delivery_status)

#### Mental Health
- **mental_health_sessions**: Therapy sessions (session_type, therapist_id, notes)
- **support_groups**: Support group info (group_name, focus_area, moderator_id)

#### Organizations
- **ngos**: NGO profiles (ngo_name, license_number, service_areas)
- **ngo_staff**: Staff members (staff_member_id, role_in_ngo)

#### Content & System
- **health_content**: Educational content (title, content_type, language)
- **health_alerts**: Public health alerts (alert_type, severity, affected_areas)
- **notifications**: User notifications (notification_type, is_read)
- **file_uploads**: File metadata (file_name, file_type, file_path)
- **api_logs**: API request logs (endpoint, http_method, status_code, response_time)

---

##  API Documentation

### Authentication Endpoints

#### POST `/api/auth/register`
Register a new user account.

**Request Body:**
```json
{
  "full_name": "Ahmed Ali",
  "email": "ahmed@example.com",
  "password": "SecurePass123!",
  "phone_number": "+970591234567",
  "role_id": 1
}
```

**Response:**
```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user_id": 123,
    "email": "ahmed@example.com",
    "role": "patient"
  }
}
```

#### POST `/api/auth/login`
Authenticate user and receive JWT token.

**Request Body:**
```json
{
  "email": "ahmed@example.com",
  "password": "SecurePass123!"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "user_id": 123,
      "full_name": "Ahmed Ali",
      "email": "ahmed@example.com",
      "role": "patient"
    }
  }
}
```

### Medical Services Endpoints

#### POST `/api/consultations`
Schedule a new medical consultation.

**Headers:**
```
Authorization: Bearer <token>
```

**Request Body:**
```json
{
  "patient_id": 123,
  "doctor_id": 45,
  "consultation_type": "video",
  "scheduled_at": "2025-12-15T10:00:00Z",
  "symptoms": "Persistent headache for 3 days"
}
```

#### GET `/api/medical_cases/:case_id`
Retrieve medical case details.

**Response:**
```json
{
  "success": true,
  "data": {
    "case_id": 78,
    "patient_id": 123,
    "case_title": "Cancer Treatment Support",
    "diagnosis": "Stage 2 lymphoma",
    "treatment_plan": "Chemotherapy - 6 cycles",
    "estimated_cost": 15000.00,
    "funding_goal": 15000.00,
    "amount_raised": 8500.00,
    "urgency_level": "high",
    "status": "active",
    "created_at": "2025-11-01T08:00:00Z"
  }
}
```

#### POST `/api/donations`
Make a donation to a medical case.

**Request Body:**
```json
{
  "donor_id": 234,
  "case_id": 78,
  "amount": 500.00,
  "payment_method": "credit_card",
  "is_anonymous": false,
  "message": "Wishing you a speedy recovery"
}
```

### Complete Endpoint Summary

| Category | Endpoints | Count |
|----------|-----------|-------|
| Authentication | register, login, logout, refresh | 4 |
| Users | CRUD operations, profile management | 5 |
| Roles & Permissions | role management, permission assignment | 5 |
| Patients | CRUD, profiles, medical history | 5 |
| Doctors | CRUD, certifications, availability | 6 |
| Consultations | booking, messages, status updates | 6 |
| Medical Cases | CRUD, updates, funding tracking | 6 |
| Donations | create, track, transactions | 4 |
| Medication | requests, inventory, matching | 9 |
| Mental Health | sessions, support groups | 6 |
| NGOs | organization management, staff | 6 |
| Health Content | educational content, alerts | 8 |
| System | notifications, logs, statistics | 6 |

**Total: 76+ API Endpoints**

---

##  Feature Implementation

### 1. Remote Medical Consultations

**Implementation Details:**
- Socket.io for real-time communication
- Multi-language support with translation API integration
- Bandwidth detection for optimal connection mode
- Session recording for medical records

**Database Schema:**
```sql
CREATE TABLE consultations (
    consultation_id INT PRIMARY KEY AUTO_INCREMENT,
    patient_id INT NOT NULL,
    doctor_id INT NOT NULL,
    consultation_type ENUM('video', 'audio', 'text') NOT NULL,
    scheduled_at DATETIME NOT NULL,
    status ENUM('scheduled', 'in_progress', 'completed', 'cancelled'),
    symptoms TEXT,
    diagnosis TEXT,
    prescription TEXT,
    FOREIGN KEY (patient_id) REFERENCES patients(patient_id),
    FOREIGN KEY (doctor_id) REFERENCES doctors(doctor_id)
);
```

### 2. Medical Sponsorship System

**Implementation Details:**
- Stripe/PayPal integration for secure payments
- Automatic receipt generation
- Donation tracking and analytics
- Email notifications for donors

**Key Features:**
- Transparent fund allocation
- Progress tracking with updates
- Anonymous donation support
- Recurring donation option

### 3. Medication Coordination

**Implementation Details:**
- Inventory management system
- Request matching algorithm
- Delivery tracking with status updates
- Expiry date monitoring

**Matching Algorithm:**
```javascript
// Simplified matching logic
function matchMedicationRequest(request) {
  const availableInventory = getAvailableInventory(
    request.medicine_name,
    request.quantity
  );
  
  return availableInventory.filter(item => 
    item.quantity >= request.quantity &&
    item.expiry_date > addMonths(new Date(), 3) &&
    item.location_proximity < 50 // km
  ).sort((a, b) => 
    a.location_proximity - b.location_proximity
  )[0];
}
```

### 4. Mental Health Support

**Implementation Details:**
- Anonymous chat system
- Appointment scheduling
- Support group moderation tools
- Crisis hotline integration

**Privacy Features:**
- End-to-end encryption for chat
- No identifying information stored
- Secure session management

---

##  Security Implementation

### Authentication Flow

```
1. User Login
   ↓
2. Validate Credentials (bcrypt comparison)
   ↓
3. Generate JWT Access Token (24h expiry)
   ↓
4. Generate JWT Refresh Token (7d expiry)
   ↓
5. Return Tokens to Client
   ↓
6. Client Includes Token in Requests
   ↓
7. Server Validates Token (middleware)
   ↓
8. Grant/Deny Access Based on Role
```

### JWT Implementation

```javascript
// Token generation
const generateToken = (user) => {
  return jwt.sign(
    {
      user_id: user.user_id,
      email: user.email,
      role: user.role
    },
    process.env.JWT_SECRET,
    { expiresIn: '24h' }
  );
};

// Token verification middleware
const authenticateToken = (req, res, next) => {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ 
      success: false, 
      message: 'Access token required' 
    });
  }
  
  jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
    if (err) {
      return res.status(403).json({ 
        success: false, 
        message: 'Invalid or expired token' 
      });
    }
    req.user = user;
    next();
  });
};
```

### Password Security

```javascript
// Password hashing on registration
const hashedPassword = await bcrypt.hash(password, 10);

// Password verification on login
const isValid = await bcrypt.compare(password, user.password_hash);
```

### SQL Injection Prevention

```javascript
// Using parameterized queries
const query = `
  SELECT * FROM users 
  WHERE email = ? AND status = ?
`;
const [rows] = await db.execute(query, [email, 'active']);
```

### Input Validation

```javascript
// Using express-validator
const registerValidation = [
  body('email').isEmail().normalizeEmail(),
  body('password').isLength({ min: 8 }),
  body('phone_number').matches(/^\+970[0-9]{9}$/)
];
```

---

##  Testing Strategy

### Testing Approach

**1. Manual API Testing with Postman**
- All 76+ endpoints tested manually
- Request/response validation
- Error handling verification
- Authentication flow testing

**2. Test Categories**

**Authentication Tests:**
- Valid registration
- Duplicate email prevention
- Password strength validation
- Login with invalid credentials
- Token expiration handling

**CRUD Operation Tests:**
- Create operations with valid/invalid data
- Read operations with existing/non-existing IDs
- Update operations with authorization
- Delete operations with cascading effects

**Authorization Tests:**
- Role-based access control
- Permission verification
- Cross-user data access prevention

**3. Test Documentation**

Each endpoint tested with:
- Valid input scenarios
- Invalid input scenarios
- Edge cases
- Error responses
- Performance benchmarks

---

##  Deployment Guide

### Local Development

```bash
# 1. Clone repository
git clone https://github.com/NassarBarahme/Advance-Software-Project.git
cd Advance-Software-Project

# 2. Install dependencies
npm install

# 3. Set up environment
cp .env.example .env
# Edit .env with your configuration

# 4. Initialize database
mysql -u root -p < database/init/schema.sql

# 5. Start development server
npm run dev
```

### Docker Deployment

```bash
# Start all services
docker-compose up --build

# Services available at:
# - API: http://localhost:3000
# - MySQL: localhost:3307
# - phpMyAdmin: http://localhost:8080

# Stop services
docker-compose down
```

### Production Deployment Checklist

- [ ] Set strong JWT secrets
- [ ] Configure production database
- [ ] Enable HTTPS with SSL certificate
- [ ] Set up database backups
- [ ] Configure monitoring and logging
- [ ] Set up CDN for static files
- [ ] Enable rate limiting
- [ ] Configure CORS for production domains
- [ ] Set up CI/CD pipeline
- [ ] Configure health check endpoints

---

##  Development Workflow

### Git Workflow

```
main (production)
  │
  ├── develop (staging)
  │     │
  │     ├── feature/consultations
  │     ├── feature/donations
  │     ├── bugfix/auth-issue
  │     └── feature/mental-health
  │
  └── hotfix/critical-bug
```

### Branch Strategy

1. **main**: Production-ready code
2. **develop**: Integration branch
3. **feature/***: New features
4. **bugfix/***: Bug fixes
5. **hotfix/***: Critical production fixes

### Commit Convention

```
feat: add consultation booking endpoint
fix: resolve JWT token expiration bug
docs: update API documentation
style: format code with prettier
refactor: optimize database queries
test: add donation endpoint tests
chore: update dependencies
```

---

##  Project Statistics

- **Lines of Code**: 15,000+
- **API Endpoints**: 76+
- **Database Tables**: 25+
- **Controllers**: 20+
- **Models**: 20+
- **Routes**: 15+
- **Middleware**: 5+
- **Development Time**: 3 months
- **Team Members**: 4

---

##  Learning Outcomes

### Technical Skills Acquired

1. **Backend Development**: Express.js, RESTful API design
2. **Database Management**: MySQL, complex queries, transactions
3. **Authentication**: JWT, bcrypt, session management
4. **Security**: OWASP best practices, input validation
5. **DevOps**: Docker, containerization, deployment
6. **API Design**: REST principles, documentation, versioning
7. **Version Control**: Git workflow, collaboration
8. **Testing**: Manual testing, Postman collections

### Soft Skills Developed

1. **Team Collaboration**: Working in a 4-person team
2. **Project Management**: Breaking down complex requirements
3. **Documentation**: Clear technical writing
4. **Problem Solving**: Debugging and optimization
5. **Code Review**: Peer review and feedback

---

##  Future Enhancements

### Phase 2 Features

1. **Mobile Applications**: React Native iOS/Android apps
2. **AI Integration**: Symptom checker, diagnosis assistance
3. **Telemedicine**: Video conferencing integration
4. **Blockchain**: Transparent donation tracking
5. **Analytics Dashboard**: Real-time statistics and insights
6. **Multi-language**: Support for 5+ languages
7. **Payment Gateway**: Multiple payment options
8. **Notification System**: SMS, email, push notifications
9. **Reporting**: Generate medical reports and invoices
10. **Integration**: Third-party medical APIs

---

##  Contact & Support

**Development Team:**
- Waleed Rabi - Backend Development
- Nassar Barahmeh - Database Design
- Sally Amjad - API Development
- Suha Aburidi - Frontend Integration

**Course Instructor:**
- Dr. Amjad AbuHassan

**GitHub Repository:**
https://github.com/NassarBarahme/Advance-Software-Project

---

**Made with  for the Palestinian healthcare community**

*Advanced Software Engineering Course Project - Fall 2025*