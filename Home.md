# 🏠 Home Page

Welcome to the **HealthPal** project home page.

This project was structured as instructed in the course (Advanced Software Programming) and tested by the developers to make sure that its functionality works properly.

---

## Project Overview

**HealthPal** is a comprehensive digital healthcare platform designed to address the critical healthcare challenges faced by Palestinians. The platform bridges patients, doctors, donors, and medical NGOs to help overcome the collapse or inaccessibility of local healthcare systems.

### Problem Statement

In regions with limited healthcare infrastructure, Palestinians face significant barriers to accessing quality medical care:

- ❌ Limited access to medical consultations
- 💰 Financial constraints preventing treatment
- 💊 Medication and equipment shortages
- 🧠 Lack of mental health support
- 📰 Fragmented healthcare information

### Solution

HealthPal provides a unified platform that:

- ✅ Enables remote medical consultations with local and international doctors
- 💝 Facilitates transparent medical sponsorship and donations
- 📦 Coordinates medication and equipment distribution
- 🧘 Provides mental health and trauma support
- 📚 Delivers health education and public health alerts
- 🤝 Integrates with NGOs and medical missions

---

## Quick Start

You can get started with HealthPal in two ways:

### Option 1: Clone and Setup Locally

1. **Clone the project**
   ```bash
   git clone <repository-url>
   cd Advance-Software-Project-main
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up MySQL database**
   - Create a MySQL database named `healthpal`
   - Import the schema:
     ```bash
     mysql -u root -p healthpal < database/init/schema.sql
     ```

4. **Configure environment variables**
   - Create a `.env` file (see [Getting Started Guide](GETTING_STARTED.md))

5. **Start the server**
   ```bash
   npm run dev
   ```

   The server will run at `http://localhost:3000`

### Option 2: Use Docker (Recommended)

1. **Clone the project**
   ```bash
   git clone <repository-url>
   cd Advance-Software-Project-main
   ```

2. **Build and start containers**
   ```bash
   docker-compose up --build
   ```

   This automatically:
   - Creates the MySQL database
   - Initializes the schema
   - Starts the API server
   - Launches phpMyAdmin at `http://localhost:8080`

3. **Access the services**
   - API Server: `http://localhost:3000`
   - phpMyAdmin: `http://localhost:8080`
   - MySQL: `localhost:3307`

For detailed setup instructions, see the [Getting Started Guide](GETTING_STARTED.md).

---

## Documentation

You can follow these documentation links to understand the project:

- **[Project Documentation](PROJECT_DOCUMENTATION.md)** - Understand the project's structure and features
- **[API Documentation](API_DOCUMENTATION.md)** - Get the API requests that you will use

### API Testing

You can use **Postman** as a testing environment for this API by sending the documented requests.

> 📚 **[View Postman Collection](YOUR_POSTMAN_LINK_HERE)** - Complete API documentation with interactive examples

---

## Navigation

- [← Back to Home](../README.md)
- [Project Documentation →](PROJECT_DOCUMENTATION.md)
- [API Documentation →](API_DOCUMENTATION.md)
- [Getting Started →](GETTING_STARTED.md)

