# HealthPal - Digital Healthcare Platform

**Advanced Software Engineering Course Project - Fall 2025**

---

##  Project Overview

HealthPal is a comprehensive RESTful API-based digital healthcare platform designed to provide Palestinians with access to medical support, remote consultations, medicine coordination, and donation-driven treatment sponsorships. The platform bridges patients, doctors, donors, and medical NGOs to help overcome the collapse or inaccessibility of local healthcare systems.

---

##  Quick Facts

| Attribute | Details |
|-----------|---------|
| **Technology Stack** | Node.js + Express.js + MySQL |
| **Architecture** | RESTful API with MVC Pattern |
| **Database** | MySQL 8.0 |
| **Authentication** | JWT (JSON Web Tokens) |
| **Deployment** | Docker & Docker Compose |
| **Team Members** | Waleed Rabi, Nassar Barahmeh, Sally Amjad, Suha Aburidi |
| **Course Instructor** | Dr. Amjad AbuHassan |

---

##  Problem Statement

Palestinians face critical healthcare challenges:
- **Limited Access**: Difficulty accessing medical consultations due to infrastructure collapse
- **Financial Barriers**: Inability to afford necessary medical treatments
- **Resource Shortages**: Medication and medical equipment scarcity
- **Mental Health Crisis**: Lack of trauma support and counseling services
- **Fragmented Information**: No unified platform for healthcare coordination

---

##  Solution

HealthPal provides a unified digital platform that:

1. **Enables Remote Medical Consultations** - Connect patients with local and international doctors
2. **Facilitates Transparent Donations** - Track medical sponsorships with full transparency
3. **Coordinates Resources** - Match medication requests with available inventory
4. **Provides Mental Health Support** - Trauma counseling and support groups
5. **Delivers Health Education** - Localized health guides and public alerts
6. **Integrates NGO Networks** - Connect with medical missions and field workers

---

##  Core Architecture

### Technology Selection Justification

**Why Node.js & Express.js?**
- **Development Efficiency**: Rapid prototyping with JavaScript ecosystem
- **Scalability**: Event-driven architecture handles high concurrency
- **Security**: Mature security libraries (Helmet, JWT, bcryptjs)
- **Real-time Support**: Socket.io integration for live consultations
- **API Development**: Natural REST architecture support

**Why MySQL?**
- **Relational Structure**: Complex healthcare relationships (patients, doctors, consultations)
- **Data Integrity**: Foreign keys ensure referential integrity
- **Transaction Support**: Critical for donations and medical records
- **ACID Compliance**: Reliable for sensitive medical data

### System Architecture

```
┌─────────────────────────────────────────────┐
│           Client Layer                      │
│  (Web Frontend, Mobile Apps, APIs)         │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         Application Layer                   │
│  Express.js Server                          │
│  ├── Routes (URL Endpoints)                 │
│  ├── Controllers (Business Logic)           │
│  ├── Models (Data Access)                   │
│  ├── Middleware (Auth, Validation)          │
│  └── Utils (Helpers)                        │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│           Data Layer                        │
│  MySQL Database + Connection Pool           │
│  File Storage System                        │
└─────────────────────────────────────────────┘
```

---

##  Key Features

### 1. Remote Medical Consultations
- Virtual clinic with multiple specialties
- Low-bandwidth audio-only mode
- Medical translation (Arabic ↔ English)
- Real-time messaging

### 2. Medical Sponsorship System
- Transparent donation tracking
- Patient profiles with medical history
- Donation goals and progress
- Transparency dashboard with receipts

### 3. Medication & Equipment Coordination
- Medicine delivery matching
- Equipment registry tracking
- Crowdsourced inventory
- Delivery status updates

### 4. Health Education & Alerts
- Localized health guides in Arabic
- Real-time public health alerts
- Disease outbreak notifications
- Online workshops and webinars

### 5. Mental Health Support
- Trauma counseling portal
- Support groups for patients
- Anonymous therapy chat
- PTSD and grief support

### 6. NGO Partnerships
- Verified NGO network
- Mission scheduling
- Surgical missions tracker
- Mobile clinic coordination

---

##  Project Structure

```
Advance-Software-Project/
│
├── database/
│   └── init/
│       └── schema.sql              # Database schema
│
├── public/                          # Frontend static files
│   ├── login.html
│   ├── register.html
│   └── dashboard.html
│
├── src/
│   ├── config/                     # Configuration files
│   ├── controllers/                # Business logic
│   ├── middleware/                 # Authentication & validation
│   ├── models/                     # Database queries
│   ├── routes/                     # API endpoints
│   └── utils/                      # Helper functions
│
├── uploads/                         # File upload directory
├── .env                            # Environment variables
├── Dockerfile                      # Docker configuration
├── docker-compose.yml              # Multi-container setup
└── index.js                        # Application entry point
```

---

##  Security Features

- **JWT Authentication**: Stateless token-based auth
- **Password Hashing**: bcryptjs with salt rounds
- **Role-Based Access Control**: Granular permissions
- **SQL Injection Prevention**: Parameterized queries
- **Input Validation**: express-validator middleware
- **Secure Headers**: Helmet middleware
- **HTTPS Ready**: Production-ready security

---

##  Technology Stack

### Backend
- **Node.js** (v18+) - JavaScript runtime
- **Express.js** (v4.21) - Web framework

### Database
- **MySQL 8.0** - Relational database
- **mysql2** - MySQL client with promises

### Authentication & Security
- **JWT** - Token authentication
- **bcryptjs** - Password hashing
- **Helmet** - Security headers

### Communication
- **Socket.io** - Real-time messaging
- **Nodemailer** - Email service

### DevOps
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration

---

##  API Overview

### Base URL
```
http://localhost:3000/api
```

### Main Endpoints Categories

1. **Authentication** - `/auth/*`
2. **Users** - `/users/*`
3. **Patients** - `/patients/*`
4. **Doctors** - `/doctors/*`
5. **Consultations** - `/consultations/*`
6. **Medical Cases** - `/medical_cases/*`
7. **Donations** - `/donations/*`
8. **Medication** - `/medication_requests/*`, `/medical_inventory/*`
9. **Mental Health** - `/mental_health_sessions/*`, `/support_groups/*`
10. **NGOs** - `/ngos/*`
11. **Health Content** - `/health_content/*`, `/health_alerts/*`
12. **System** - `/notifications/*`, `/system/stats`

---

##  Quick Start

### Prerequisites
- Node.js (v18+)
- MySQL (8.0+)
- Docker (optional)

### Installation

**Option 1: Local Setup**
```bash
# Clone repository
git clone https://github.com/NassarBarahme/Advance-Software-Project.git
cd Advance-Software-Project

# Install dependencies
npm install

# Set up database
mysql -u root -p < database/init/schema.sql

# Configure .env file
cp .env.example .env
# Edit .env with your configuration

# Start development server
npm run dev
```

**Option 2: Docker Setup (Recommended)**
```bash
# Clone repository
git clone https://github.com/NassarBarahme/Advance-Software-Project.git
cd Advance-Software-Project

# Start containers
docker-compose up --build

# Access services:
# - API: http://localhost:3000
# - MySQL: localhost:3307
# - phpMyAdmin: http://localhost:8080
```

---

##  Documentation Pages

- **[Detailed Project Description →](https://github.com/NassarBarahme/Advance-Software-Project/wiki/Description)** - Comprehensive feature documentation, API endpoints, database schema, and implementation details

---

##  Team

**HealthPal Development Team**
- Waleed Rabi
- Nassar Barahmeh
- Sally Amjad
- Suha Aburidi

**Course Instructor**
- Dr. Amjad AbuHassan

---


- Open an issue on GitHub
- Contact the development team
- Review the [detailed documentation](https://github.com/NassarBarahme/Advance-Software-Project/wiki/Description)

---
