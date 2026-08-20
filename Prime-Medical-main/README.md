# Prime Medical Consultant Management System

**Prime Medical** is a full-stack **Medical Center Management System** built as a SLIIT 2026 ISP (G10) project. It provides end-to-end clinic operations — from patient registration and appointment booking through clinical consultation, prescriptions, pharmacy dispensing, billing, and inventory management.

## 🚀 Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Java 17, Spring Boot 3.5, Spring Security, Spring Data JPA |
| **Database** | MySQL 8.0 (H2 available for dev) |
| **Auth** | JWT (jjwt 0.11.5) with access + refresh tokens |
| **Frontend** | React 18 + Vite 5, React Router 6 |
| **Styling** | Tailwind CSS 3.4 |
| **State/Data** | TanStack React Query, Axios |
| **Forms** | React Hook Form |
| **Charts & Icons** | Recharts, Lucide React |
| **Notifications** | Email (Gmail SMTP) + SMS (Notify.lk) |
| **AI** | OpenAI / OpenRouter integration (assistant feature) |
| **API Docs** | SpringDoc OpenAPI / Swagger UI |

## 🌟 Key Features

- ✅ **Consultation Management**: Complete clinical workflow with real-time SSE streaming for live updates between doctors and nurses. Includes clinical notes, vitals, and blood checkups.
- ✅ **Appointment Booking**: Scheduling system with real-time availability, conflict prevention, and status tracking (Pending, Confirmed, Cancelled).
- ✅ **Patient Management**: Secure records including demographics, allergies, emergency contacts, and complete medical history.
- ✅ **Queue Management**: Real-time patient queue with priority levels (Normal, Urgent, Emergency).
- ✅ **Pharmacy & Inventory**: Full medication inventory tracking, automated stock deduction on dispensing, supplier management, and low-stock alerts.
- ✅ **Billing & Payments**: Integrated invoicing and payment processing with receipt generation.
- ✅ **Notifications**: Automated email and SMS alerts for appointments, billing, and account changes.
- ✅ **AI Medical Assistant**: Built-in AI chat for clinical reference and administrative help.

## 🔐 Role-Based Access Control (RBAC)

The system supports **6 user roles**, each with scoped access and dedicated UI workflows:

| Role | Key Capabilities |
|---|---|
| **Admin / Owner** | Staff management, analytics, system settings |
| **Doctor** | Consultations, prescriptions, appointments, patient management |
| **Nurse** | Patient vitals, queue management, consultations (view) |
| **Receptionist** | Patient registration, appointments, queue, billing |
| **Pharmacist** | Prescription dispensing, inventory management |
| **Patient** | Appointment booking, billing (view), profile |

---

## 💻 Local Setup Guide

### Prerequisites
* Java 17
* Maven 3.8+
* Node.js 18+
* MySQL 8.0

### 1. Database Setup

1. Start MySQL:
`ash
mysql -u root -p
`
2. Create the database:
`sql
CREATE DATABASE primemedical_db CHARACTER SET utf8mb4;
`
3. Import the provided seed data (includes test users and roles):
`ash
mysql -u root -p primemedical_db < primemedical_db.sql
`

### 2. Backend Setup

1. Navigate to the backend directory:
`ash
cd backend
`
2. Set environment variables (Windows PowerShell example):
`powershell
$env:JWT_SECRET = "myVeryLongSecretKey256BitsMinimumForSecurity"
$env:MAIL_USERNAME = "yourapp@gmail.com"
$env:MAIL_PASSWORD = "your-gmail-app-password" # Use Gmail App Password
$env:MAIL_FROM = "yourapp@gmail.com"
`
*(For Command Prompt use set instead of $env:)*

3. Run the Spring Boot application:
`ash
mvn spring-boot:run
`
- Backend API runs at: http://localhost:8080
- Swagger API Docs: http://localhost:8080/swagger-ui.html

### 3. Frontend Setup

1. Navigate to the frontend directory:
`ash
cd frontend
`
2. Install dependencies and start the Vite dev server:
`ash
npm install
npm run dev
`
- Frontend runs at: http://localhost:5173

---

## 🔑 Test Login Credentials

Use the following seed credentials to explore the different role workflows. All accounts use the password: Password123!

| Role         | Email                      |
|--------------|----------------------------|
| Admin        | admin@primemedical.lk      |
| Doctor       | doctor@primemedical.lk     |
| Nurse        | nurse@primemedical.lk      |
| Receptionist | reception@primemedical.lk  |
| Pharmacist   | pharmacist@primemedical.lk |
| Patient      | patient@primemedical.lk    |

## 📬 Notification System Testing

To verify the notification system is working:
1. Ensure your backend logs show: Email notifications enabled and SMS notifications enabled.
2. Register a new patient account to receive a welcome email/SMS.
3. Book an appointment or record a payment to trigger transactional alerts.
