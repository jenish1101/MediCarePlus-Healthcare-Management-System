<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563EB,100:8B5CF6&height=200&section=header&text=MediCare%20Plus&fontSize=60&fontColor=ffffff&fontAlignY=35&desc=A%20Complete%20Hospital%20Management%20System&descAlignY=55&descSize=20&animation=fadeIn" width="100%"/>

<br/>

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)

<br/>

**A production-style hospital management platform with 8 role-based portals — appointments, pharmacy, lab workflows, billing, messaging, and more — backed by a real FastAPI + MongoDB API.**

[Overview](#-overview) • [Tech Stack](#️-tech-stack) • [Features](#-features-in-detail) • [User Roles](#-user-roles) • [Screenshots](#-screenshots--features-by-role) • [Architecture](#️-architecture) • [Getting Started](#-getting-started) • [Testing](#-testing)

<br/>

| 👥 8 Roles | 📄 ~90 Pages | 🔌 80+ Endpoints | ✅ 28 Backend Tests | 🌗 Dark Mode | 📱 Fully Responsive |
|:---:|:---:|:---:|:---:|:---:|:---:|

</div>

---

## 📖 Overview

**MediCare Plus** is a full-stack healthcare management system built as two independently running applications that talk to each other purely over a REST API:

| App | What it is |
|---|---|
| 🖥️ **Frontend** | A Next.js 16 web app with a dedicated dashboard for each of 8 hospital roles |
| ⚙️ **Backend** | A FastAPI REST API backed by MongoDB, handling auth, records, and every domain operation |

Every appointment, prescription, lab report, invoice, and inventory item you see in the UI is a genuine document stored in MongoDB, fetched live through JWT-authenticated requests — nothing runs on fake or hardcoded data.

---

## 🛠️ Tech Stack

### Frontend

| Technology | Purpose |
|---|---|
| **Next.js 16** (App Router) | React framework, routing, rendering |
| **React 19** | UI library |
| **TypeScript 5** | Type safety across ~90 pages and the entire API layer |
| **Tailwind CSS 4** | Styling — fully responsive, light/dark theming |
| **Framer Motion** | Page and component animation |
| **Recharts** | Analytics charts (sales, earnings, patient growth) |
| **Lucide React** | Icon set |

### Backend

| Technology | Purpose |
|---|---|
| **FastAPI** | REST API framework |
| **Python 3.12** | Runtime |
| **Beanie + Motor** | Async MongoDB ODM / driver |
| **MongoDB Atlas** | Database |
| **Pydantic v2** | Request/response validation & schemas |
| **PyJWT + bcrypt** | JWT auth (access + refresh tokens) & password hashing |
| **Uvicorn** | ASGI server |
| **pytest + pytest-asyncio** | Backend test suite |

---

## 🌟 Features in Detail

### 🗓️ Appointments & Scheduling
- Patients search doctors by specialization and book by date, time, and visit type (**in-person / video / chat**)
- Doctors manage their schedule, mark visits completed or cancelled, and set weekly availability & consultation hours
- Receptionists can book on behalf of a walk-in or existing patient and manage the full appointment list
- Admins get a hospital-wide view of every appointment across every doctor

### 💊 Pharmacy
- Patient storefront — browse the medicine catalog with category filters, add to cart, checkout with a delivery address
- Order tracking through a 4-stage pipeline: **pending → confirmed → shipped → delivered**
- Pharmacist inventory management — stock levels, batch numbers, expiry dates, pricing
- Automatic **low-stock** and **expiry** alerts
- Prescription fulfillment workflow: **pending → dispensing → dispensed**
- Purchase orders to suppliers, return requests with an approval workflow, and a supplier directory
- Sales analytics — monthly revenue trend and top-selling medicines

### 🧪 Laboratory
- Barcode-driven sample tracking through a 5-stage pipeline: **collected → in-transit → received → processing → completed**
- Test catalog with pricing and turnaround times per category
- Equipment calibration tracking with one-click QC runs and scoring
- Structured result entry — parameter, value, reference range, and abnormal-value flags
- Lab collection appointment scheduling and a technician test queue with priority levels

### 📋 Clinical Records
- Prescriptions with structured medicine entries (dosage, frequency, duration, instructions)
- Doctor medical notes per patient, optionally attached to vitals
- Specialist referrals with urgency levels (routine/urgent) and status tracking
- Patient-managed family member profiles and personal insurance policy details (deductible, coverage, copays)
- A unified **health timeline** merging appointments, prescriptions, and lab reports into a single chronological feed

### 🛏️ Hospital Operations
- Bed/room management across ICU, Private, and General wards with live occupancy status
- Department directory — staff counts and bed allocation
- Doctor onboarding approval queue for new registrations
- System-wide audit log tracking user, settings, security, and billing actions
- Role-targeted announcements broadcast across the hospital

### 💵 Billing
- Per-patient invoices with paid / pending / overdue status
- One-click **Pay Invoice** for patients
- Admin-wide invoice oversight and revenue tracking

### 💬 Messaging
- Threaded doctor ↔ patient conversations with per-side unread counts

### 📊 Dashboards & Analytics
- Every role opens to a **live** dashboard — today's stats, quick actions, and recent activity, all sourced from real data
- Admin analytics — total users, appointments, bed occupancy, department count
- Doctor earnings breakdown with a monthly trend chart and transaction history
- Pharmacy sales summary with a monthly chart and top sellers

### 🔐 Auth & Access Control
- JWT **access + refresh tokens**, with silent refresh-and-retry on expiry
- 8 role-gated portals — permissions are enforced **server-side per endpoint**, not just hidden in the UI
- Self-service signup for patients; every staff role is provisioned by an admin

### 🎨 Experience
- Full **dark mode** — system-preference aware, toggled and persisted per browser
- **Fully responsive** on every one of the ~90 pages, from mobile to desktop
- Framer Motion micro-animations throughout every dashboard

---

## 👥 User Roles

Each role gets its own portal — dedicated navigation, dashboard, and permissions enforced by the backend.

| Role | Portal highlights |
|---|---|
| 🧑‍🤝‍🧑 **Patient** | Book appointments, order medicines, view prescriptions & lab reports, track billing, manage family & insurance, health timeline |
| 🩺 **Doctor** | Manage appointments & availability, write prescriptions, patient records & notes, referrals, message patients, track earnings |
| 🛡️ **Admin** | User management, doctor onboarding, hospital-wide analytics, billing, beds & departments, audit log, announcements |
| 💊 **Pharmacist** | Inventory, order fulfillment, purchase orders, returns, supplier directory, expiry alerts, sales analytics |
| 🔬 **Lab Technician** | Sample tracking (barcode workflow), test catalog, equipment QC, results entry, collection appointments |
| 🧾 **Receptionist** | Book/manage appointments, patient directory, room assignment |
| 👩‍⚕️ **Nurse** | Assigned patients, care task management |
| 🚚 **Supplier** | Product catalog, incoming orders from the hospital |

---

## 📸 Screenshots & Features by Role

Every screen below is the Next.js frontend running against the FastAPI backend with the seeded demo data. Each role signs in from the same login page and gets its own portal, sidebar and permissions; the API enforces the role on every request, so a patient token cannot reach a pharmacist endpoint.

All screenshots are stored in [`Assets/screenshots/`](Assets/screenshots).

**Jump to:** [Patient](#-patient) · [Doctor](#-doctor) · [Admin](#️-admin) · [Pharmacist](#-pharmacist) · [Lab Technician](#-lab-technician) · [Receptionist](#-receptionist) · [Nurse](#️-nurse) · [Supplier](#-supplier) · [Dark mode](#-dark-mode) · [Responsive design](#-responsive-design) · [API docs](#️-backend-api-docs)

### 🏠 Landing & login

The public landing page introduces the hospital's services and links to each portal. The login page has a role picker for all 8 roles, a one-click **Use** button for the demo account, and a link to patient self-registration.

| Landing page | Login |
|:---:|:---:|
| ![Landing page](Assets/screenshots/landing-light.png) | ![Login page](Assets/screenshots/login-light.png) |

---

### 🧑‍🤝‍🧑 Patient

`patient@demo.com` · portal at `/patient`

| Feature | What the patient can do |
|---------|-------------------------|
| **Dashboard** | Counts of upcoming appointments, prescriptions, lab reports and active orders; vital signs; quick actions; recent activity |
| **Find Doctors / Book Appointment** | Search specialists and book an in-person or video visit in a free slot |
| **My Appointments** | View, reschedule and cancel upcoming and past appointments |
| **Video Consultation** | Join a telemedicine call with the doctor |
| **Prescriptions** | View and download prescriptions issued by doctors |
| **Lab Reports** | Access and download test results |
| **Pharmacy** | Order medicines with a cart and track deliveries |
| **Health Timeline** | Complete medical history (visits, prescriptions, tests) in one place |
| **Family Members** | Manage dependents under one account |
| **Insurance** | View plan, coverage and policy details |
| **Billing & Payments** | View invoices and pay online |
| **Notifications, Help, Profile, Settings** | Alerts, FAQs and support, personal details, preferences and password |

| Dashboard | Book Appointment |
|:---:|:---:|
| ![Patient dashboard](Assets/screenshots/patient-dashboard-light.png) | ![Book appointment](Assets/screenshots/patient-book-appointment-light.png) |
| **My Appointments** | **Find Doctors** |
| ![Patient appointments](Assets/screenshots/patient-appointments-light.png) | ![Find doctors](Assets/screenshots/patient-find-doctors-light.png) |
| **Video Consultation** | **Prescriptions** |
| ![Video consultation](Assets/screenshots/patient-consultation-light.png) | ![Patient prescriptions](Assets/screenshots/patient-prescriptions-light.png) |
| **Lab Reports** | **Pharmacy** |
| ![Patient lab reports](Assets/screenshots/patient-lab-reports-light.png) | ![Patient pharmacy](Assets/screenshots/patient-pharmacy-light.png) |
| **Health Timeline** | **Billing & Payments** |
| ![Health timeline](Assets/screenshots/patient-timeline-light.png) | ![Patient billing](Assets/screenshots/patient-billing-light.png) |
| **Family Members** | **Insurance** |
| ![Family members](Assets/screenshots/patient-family-light.png) | ![Patient insurance](Assets/screenshots/patient-insurance-light.png) |
| **Notifications** | **Help & FAQ** |
| ![Patient notifications](Assets/screenshots/patient-notifications-light.png) | ![Patient help](Assets/screenshots/patient-help-light.png) |
| **Profile** | **Settings** |
| ![Patient profile](Assets/screenshots/patient-profile-light.png) | ![Patient settings](Assets/screenshots/patient-settings-light.png) |

---

### 🩺 Doctor

`doctor@demo.com` · portal at `/doctor`

| Feature | What the doctor can do |
|---------|------------------------|
| **Dashboard** | Today's appointments, total patients, monthly earnings, completed visits, quick actions and performance metrics |
| **Appointments** | Manage patient appointments and start consultations |
| **Video Consultation** | Run a telemedicine visit with camera controls and in-call chat |
| **My Patients / Patient detail** | Patient list with search; per-patient history, prescriptions and notes |
| **Medical Notes** | EMR notes linked to appointments |
| **Prescriptions** | Issue prescriptions that flow to the patient and the pharmacy |
| **Referrals** | Refer patients to specialists and track referral status |
| **Messages** | Secure doctor–patient messaging threads |
| **Earnings** | Income and payout tracking |
| **Availability** | Set working days and consultation hours |

| Dashboard | Appointments |
|:---:|:---:|
| ![Doctor dashboard](Assets/screenshots/doctor-dashboard-light.png) | ![Doctor appointments](Assets/screenshots/doctor-appointments-light.png) |
| **Video Consultation** | **My Patients** |
| ![Doctor video consultation](Assets/screenshots/doctor-consultation-light.png) | ![Doctor my patients](Assets/screenshots/doctor-patients-light.png) |
| **Patient Detail** | **Medical Notes** |
| ![Doctor patient detail](Assets/screenshots/doctor-patient-detail-light.png) | ![Doctor medical notes](Assets/screenshots/doctor-notes-light.png) |
| **Prescriptions** | **Referrals** |
| ![Doctor prescriptions](Assets/screenshots/doctor-prescriptions-light.png) | ![Doctor referrals](Assets/screenshots/doctor-referrals-light.png) |
| **Messages** | **Earnings** |
| ![Doctor messages](Assets/screenshots/doctor-messages-light.png) | ![Doctor earnings](Assets/screenshots/doctor-earnings-light.png) |
| **Availability** | **Profile** |
| ![Doctor availability](Assets/screenshots/doctor-availability-light.png) | ![Doctor profile](Assets/screenshots/doctor-profile-light.png) |
| **Settings** | |
| ![Doctor settings](Assets/screenshots/doctor-settings-light.png) | |

---

### 🛡️ Admin

`admin@demo.com` · portal at `/admin`

| Feature | What the admin can do |
|---------|-----------------------|
| **Dashboard** | Total patients, today's appointments, monthly revenue, available beds, weekly appointment and revenue charts |
| **User Management** | Create, edit, deactivate and delete users of every role |
| **Doctor Onboarding** | Review and approve pending doctor registrations |
| **Appointments** | All appointments across the hospital |
| **Bed Management** | Monitor beds and change status (available / occupied / maintenance) |
| **Hospital Inventory** | Hospital-wide pharmacy stock overview |
| **Departments** | Manage departments and units |
| **Analytics** | Hospital performance charts and insights |
| **Billing** | Manage invoices and payments |
| **Audit Log** | Track who changed what across the system |
| **Announcements** | Broadcast messages to selected roles |
| **System Settings** | Configure hospital and platform settings |

| Dashboard | User Management |
|:---:|:---:|
| ![Admin dashboard](Assets/screenshots/admin-dashboard-light.png) | ![Admin user management](Assets/screenshots/admin-users-light.png) |
| **Doctor Onboarding** | **Appointments** |
| ![Admin doctor onboarding](Assets/screenshots/admin-doctor-onboarding-light.png) | ![Admin appointments](Assets/screenshots/admin-appointments-light.png) |
| **Bed Management** | **Hospital Inventory** |
| ![Admin bed management](Assets/screenshots/admin-beds-light.png) | ![Admin hospital inventory](Assets/screenshots/admin-inventory-light.png) |
| **Departments** | **Analytics** |
| ![Admin departments](Assets/screenshots/admin-departments-light.png) | ![Admin analytics](Assets/screenshots/admin-analytics-light.png) |
| **Billing** | **Audit Log** |
| ![Admin billing](Assets/screenshots/admin-billing-light.png) | ![Admin audit log](Assets/screenshots/admin-audit-log-light.png) |
| **Announcements** | **Profile** |
| ![Admin announcements](Assets/screenshots/admin-announcements-light.png) | ![Admin profile](Assets/screenshots/admin-profile-light.png) |
| **System Settings** | |
| ![Admin system settings](Assets/screenshots/admin-settings-light.png) | |

---

### 💊 Pharmacist

`pharmacist@demo.com` · portal at `/pharmacy`

| Feature | What the pharmacist can do |
|---------|----------------------------|
| **Dashboard** | Stock, order and revenue overview |
| **Prescription Fulfillment** | Link doctor prescriptions to dispense orders |
| **Inventory** | Add and update medicines, batches, quantities, expiry dates and prices; low-stock flags |
| **Orders** | Process and fulfill patient medicine orders |
| **Expiry & Stock Alerts** | Low-stock and expiring-soon warnings |
| **Purchase Orders** | Order stock from suppliers |
| **Returns & Refunds** | Handle cancelled orders and returned medicines |
| **Suppliers** | Supplier directory |
| **Sales** | Sales performance and top products |

| Dashboard | Prescription Fulfillment |
|:---:|:---:|
| ![Pharmacy dashboard](Assets/screenshots/pharmacist-dashboard-light.png) | ![Pharmacy prescription fulfillment](Assets/screenshots/pharmacist-prescriptions-light.png) |
| **Inventory** | **Orders** |
| ![Pharmacy inventory](Assets/screenshots/pharmacist-inventory-light.png) | ![Pharmacy orders](Assets/screenshots/pharmacist-orders-light.png) |
| **Expiry & Stock Alerts** | **Purchase Orders** |
| ![Pharmacy expiry & stock alerts](Assets/screenshots/pharmacist-expiry-alerts-light.png) | ![Pharmacy purchase orders](Assets/screenshots/pharmacist-purchase-orders-light.png) |
| **Returns & Refunds** | **Suppliers** |
| ![Pharmacy returns & refunds](Assets/screenshots/pharmacist-returns-light.png) | ![Pharmacy suppliers](Assets/screenshots/pharmacist-suppliers-light.png) |
| **Sales** | **Profile** |
| ![Pharmacy sales](Assets/screenshots/pharmacist-sales-light.png) | ![Pharmacy profile](Assets/screenshots/pharmacist-profile-light.png) |
| **Settings** | |
| ![Pharmacy settings](Assets/screenshots/pharmacist-settings-light.png) | |

---

### 🔬 Lab Technician

`lab@demo.com` · portal at `/lab`

| Feature | What the lab technician can do |
|---------|--------------------------------|
| **Dashboard** | Total, pending and completed tests; reports generated; shortcuts to each workflow |
| **Lab Tests** | Manage test requests and upload results |
| **Test Catalog** | Available tests and pricing |
| **Sample Tracking** | Barcode / sample ID workflow from collection to result |
| **Appointments** | Sample collection schedule |
| **Reports** | View and download generated lab reports |
| **Equipment & QC** | Equipment status and quality control |

| Dashboard | Lab Tests |
|:---:|:---:|
| ![Lab dashboard](Assets/screenshots/lab-dashboard-light.png) | ![Lab lab tests](Assets/screenshots/lab-tests-light.png) |
| **Test Catalog** | **Sample Tracking** |
| ![Lab test catalog](Assets/screenshots/lab-catalog-light.png) | ![Lab sample tracking](Assets/screenshots/lab-samples-light.png) |
| **Appointments** | **Reports** |
| ![Lab appointments](Assets/screenshots/lab-appointments-light.png) | ![Lab reports](Assets/screenshots/lab-reports-light.png) |
| **Equipment & QC** | **Profile** |
| ![Lab equipment & qc](Assets/screenshots/lab-equipment-light.png) | ![Lab profile](Assets/screenshots/lab-profile-light.png) |
| **Settings** | |
| ![Lab settings](Assets/screenshots/lab-settings-light.png) | |

---

### 🧾 Receptionist

`receptionist@demo.com` · portal at `/reception`

| Feature | What the receptionist can do |
|---------|------------------------------|
| **Dashboard** | Today's appointments and front-desk overview |
| **Appointments** | Book and reschedule appointments for patients |
| **Patients** | Search patient records and register walk-ins |
| **Room Assignment** | Assign beds and rooms to admitted patients |

| Dashboard | Appointments |
|:---:|:---:|
| ![Reception dashboard](Assets/screenshots/receptionist-dashboard-light.png) | ![Reception appointments](Assets/screenshots/receptionist-appointments-light.png) |
| **Patients** | **Room Assignment** |
| ![Reception patients](Assets/screenshots/receptionist-patients-light.png) | ![Reception room assignment](Assets/screenshots/receptionist-rooms-light.png) |
| **Profile** | **Settings** |
| ![Reception profile](Assets/screenshots/receptionist-profile-light.png) | ![Reception settings](Assets/screenshots/receptionist-settings-light.png) |

---

### 👩‍⚕️ Nurse

`nurse@demo.com` · portal at `/nurse`

| Feature | What the nurse can do |
|---------|-----------------------|
| **Dashboard** | Assigned patients and care tasks at a glance |
| **Care Tasks** | Filter, track and complete medication and care tasks |
| **Patients** | Patient directory and records |

| Dashboard | Care Tasks |
|:---:|:---:|
| ![Nurse dashboard](Assets/screenshots/nurse-dashboard-light.png) | ![Nurse care tasks](Assets/screenshots/nurse-tasks-light.png) |
| **Patients** | **Profile** |
| ![Nurse patients](Assets/screenshots/nurse-patients-light.png) | ![Nurse profile](Assets/screenshots/nurse-profile-light.png) |
| **Settings** | |
| ![Nurse settings](Assets/screenshots/nurse-settings-light.png) | |

---

### 🚚 Supplier

`supplier@demo.com` · portal at `/supplier`

| Feature | What the supplier can do |
|---------|--------------------------|
| **Dashboard** | Pending and in-process orders, total revenue, average fulfillment time |
| **Pharmacy Orders** | Fulfill purchase orders raised by the hospital pharmacy |
| **Product Catalog** | Stock offered to hospital pharmacy partners |

| Dashboard | Pharmacy Orders |
|:---:|:---:|
| ![Supplier dashboard](Assets/screenshots/supplier-dashboard-light.png) | ![Supplier pharmacy orders](Assets/screenshots/supplier-orders-light.png) |
| **Product Catalog** | **Profile** |
| ![Supplier product catalog](Assets/screenshots/supplier-products-light.png) | ![Supplier profile](Assets/screenshots/supplier-profile-light.png) |
| **Settings** | |
| ![Supplier settings](Assets/screenshots/supplier-settings-light.png) | |

Every role also has **Profile** and **Settings** pages for personal details, preferences and password changes.

---

### 🌗 Dark mode

Every page supports light and dark themes. Use the sun/moon button in the top bar to switch. The choice is saved in the browser; until a user picks one, the app follows the operating system's setting.

| | Light | Dark |
|---|:---:|:---:|
| **Landing** | ![Landing light](Assets/screenshots/landing-light.png) | ![Landing dark](Assets/screenshots/landing-dark.png) |
| **Login** | ![Login light](Assets/screenshots/login-light.png) | ![Login dark](Assets/screenshots/login-dark.png) |
| **Patient** | ![Patient light](Assets/screenshots/patient-dashboard-light.png) | ![Patient dark](Assets/screenshots/patient-dashboard-dark.png) |
| **Doctor** | ![Doctor light](Assets/screenshots/doctor-dashboard-light.png) | ![Doctor dark](Assets/screenshots/doctor-dashboard-dark.png) |
| **Admin** | ![Admin light](Assets/screenshots/admin-dashboard-light.png) | ![Admin dark](Assets/screenshots/admin-dashboard-dark.png) |
| **Pharmacist** | ![Pharmacist light](Assets/screenshots/pharmacist-dashboard-light.png) | ![Pharmacist dark](Assets/screenshots/pharmacist-dashboard-dark.png) |
| **Lab Tech** | ![Lab light](Assets/screenshots/lab-dashboard-light.png) | ![Lab dark](Assets/screenshots/lab-dashboard-dark.png) |
| **Receptionist** | ![Reception light](Assets/screenshots/receptionist-dashboard-light.png) | ![Reception dark](Assets/screenshots/receptionist-dashboard-dark.png) |
| **Nurse** | ![Nurse light](Assets/screenshots/nurse-dashboard-light.png) | ![Nurse dark](Assets/screenshots/nurse-dashboard-dark.png) |
| **Supplier** | ![Supplier light](Assets/screenshots/supplier-dashboard-light.png) | ![Supplier dark](Assets/screenshots/supplier-dashboard-dark.png) |

---

### 📱 Responsive design

The layout adapts from desktop to tablet to phone. On small screens the sidebar collapses behind a ☰ menu button, stat cards reflow into a two-column grid, and tables and tabs scroll horizontally. The screenshots below are at a 390 px wide phone viewport, in both themes.

| Landing | Patient | Doctor | Admin |
|:---:|:---:|:---:|:---:|
| <img src="Assets/screenshots/landing-mobile-light.png" width="190" alt="Landing on mobile, light"> <img src="Assets/screenshots/landing-mobile-dark.png" width="190" alt="Landing on mobile, dark"> | <img src="Assets/screenshots/patient-mobile-light.png" width="190" alt="Patient on mobile, light"> <img src="Assets/screenshots/patient-mobile-dark.png" width="190" alt="Patient on mobile, dark"> | <img src="Assets/screenshots/doctor-mobile-light.png" width="190" alt="Doctor on mobile, light"> <img src="Assets/screenshots/doctor-mobile-dark.png" width="190" alt="Doctor on mobile, dark"> | <img src="Assets/screenshots/admin-mobile-light.png" width="190" alt="Admin on mobile, light"> <img src="Assets/screenshots/admin-mobile-dark.png" width="190" alt="Admin on mobile, dark"> |

| Pharmacist | Lab Tech | Receptionist | Nurse | Supplier |
|:---:|:---:|:---:|:---:|:---:|
| <img src="Assets/screenshots/pharmacist-mobile-light.png" width="150" alt="Pharmacist on mobile, light"> <img src="Assets/screenshots/pharmacist-mobile-dark.png" width="150" alt="Pharmacist on mobile, dark"> | <img src="Assets/screenshots/lab-mobile-light.png" width="150" alt="Lab on mobile, light"> <img src="Assets/screenshots/lab-mobile-dark.png" width="150" alt="Lab on mobile, dark"> | <img src="Assets/screenshots/receptionist-mobile-light.png" width="150" alt="Reception on mobile, light"> <img src="Assets/screenshots/receptionist-mobile-dark.png" width="150" alt="Reception on mobile, dark"> | <img src="Assets/screenshots/nurse-mobile-light.png" width="150" alt="Nurse on mobile, light"> <img src="Assets/screenshots/nurse-mobile-dark.png" width="150" alt="Nurse on mobile, dark"> | <img src="Assets/screenshots/supplier-mobile-light.png" width="150" alt="Supplier on mobile, light"> <img src="Assets/screenshots/supplier-mobile-dark.png" width="150" alt="Supplier on mobile, dark"> |

---

### ⚙️ Backend API docs

FastAPI generates interactive Swagger docs at `/docs`, where every endpoint can be tried in the browser after clicking **Authorize** with a JWT.

![FastAPI Swagger docs](Assets/FastAPI_Doc.png)


---

## 🏗️ Architecture

Two independent apps connected purely over a REST API — no shared code or monorepo tooling, just `NEXT_PUBLIC_API_URL` pointing the frontend at the backend.

### Frontend — `healthcare-management-system-requirements-NEXT/`

<details>
<summary><strong>📂 Click to expand full folder structure</strong></summary>

```text
app/
├── layout.tsx, page.tsx, globals.css     — root layout + public marketing site
├── login/, signup/                        — auth screens
├── privacy-policy/, terms-of-service/     — legal pages
├── unauthorized/                          — role-mismatch fallback
│
├── patient/     (17 pages)  dashboard · appointments · book-appointment · doctors
│                             prescriptions · lab-reports · pharmacy · billing
│                             family · insurance · timeline · notifications
│                             consultation/[id] · help · settings · profile
│
├── doctor/      (14 pages)  dashboard · appointments · availability · patients
│                             patients/[id] · notes · prescriptions · referrals
│                             messages · earnings · consultation/[id]
│                             settings · profile
│
├── admin/       (14 pages)  dashboard · users · doctor-onboarding · appointments
│                             beds · inventory · departments · analytics · billing
│                             audit-log · announcements · settings · profile
│
├── pharmacy/    (12 pages)  dashboard · inventory · orders · prescriptions
│                             (fulfillment) · purchase-orders · returns
│                             suppliers · sales · expiry-alerts · settings · profile
│
├── lab/         (10 pages)  dashboard · catalog · samples · reports · equipment
│                             appointments · tests · settings · profile
│
├── reception/    (7 pages)  dashboard · appointments · patients · rooms
│                             settings · profile
│
├── nurse/        (6 pages)  dashboard · patients · tasks · settings · profile
│
└── supplier/     (6 pages)  dashboard · products · orders · settings · profile

services/                 ← one typed module per backend entity — the entire
├── appointments.ts       ← API surface of the app lives in this one folder
├── auth.ts
├── billing.ts
├── doctors.ts
├── lab.ts
├── pharmacy.ts
├── users.ts
└── ... (23 files total, one per domain: announcements, auditLog, beds,
        departments, doctorOnboarding, familyMembers, healthTimeline,
        insurance, medicalNotes, messages, notifications, nurseTasks,
        prescriptions, referrals, supplier)

lib/
├── api.ts                 — fetch client: JWT header, auto refresh + retry, ApiError
├── authToken.ts            — localStorage token read/write
├── mappers.ts               — backend snake_case → frontend camelCase, shared types
└── colorClasses.ts, exportReport.ts, notificationIcons.ts, profileConfig.ts

contexts/
├── AuthContext.tsx          — real login / signup / logout / refresh, current user
├── NotificationContext.tsx  — live notification feed
└── ThemeContext.tsx         — light/dark mode, system-aware, persisted

components/
├── DashboardLayout.tsx      — shared shell: navbar, sidebar, role nav, notifications
├── ProtectedRoute.tsx       — role-gated route wrapper
├── RoleProfilePage.tsx      — shared profile page driven by profileConfig
└── DoctorCard.tsx, MedicineCard.tsx, CartItemRow.tsx, ThemeToggle.tsx, ...

types/index.ts              — shared domain types (User, Appointment, Doctor, ...)
data/mockData.ts            — legacy fixtures (superseded by live API data)
```

</details>

### Backend — `healthcare-management-system-requirements-Python/`

<details>
<summary><strong>📂 Click to expand full folder structure</strong></summary>

```text
app/
├── main.py                      — FastAPI app, lifespan, CORS, health checks
│
├── api/v1/
│   ├── router.py                 — aggregates every endpoint group
│   └── endpoints/
│       ├── auth.py                — login, signup, refresh, me, logout
│       ├── users.py                — admin user CRUD, patient directory, profile
│       ├── appointments.py         — book / list / update / cancel
│       ├── clinical.py             — doctors, prescriptions, medical notes,
│       │                            referrals, family members, insurance,
│       │                            health timeline, availability & earnings
│       ├── lab.py                  — reports, catalog, samples, equipment, tests
│       ├── pharmacy.py             — inventory, orders, fulfillment, purchase
│       │                            orders, returns, suppliers, sales
│       ├── admin_ops.py            — beds, departments, billing, audit log,
│       │                            announcements, doctor onboarding,
│       │                            analytics, notifications, nurse tasks,
│       │                            supplier portal
│       └── messages.py             — doctor ↔ patient chat threads
│
├── core/
│   ├── config.py                  — Settings, loaded from .env
│   ├── security.py                 — JWT issue/verify, password hashing
│   ├── enums.py                    — UserRole and every status/type enum
│   ├── dependencies/
│   │   └── roles.py                 — per-role guards (AdminUser, DoctorUser,
│   │                                 PatientUser, PharmacistOrAdminUser, ...)
│   ├── exceptions/                 — typed AppError → JSON error responses
│   └── middleware/                 — request-id, logging, security headers
│
├── models/                       — Beanie ODM documents (MongoDB collections)
│   └── user.py, clinical.py, lab.py, pharmacy.py, admin.py, messaging.py
│
├── schemas/                      — Pydantic request/response DTOs, 1:1 with models/
│
├── services/                     — business logic, one file per domain
│
└── seed/
    ├── seed_data.py               — 8 demo accounts + core sample data
    └── extra_dummy_data.py        — additional doctors/patients for richer demos

tests/
├── test_all_endpoints.py         — every endpoint, all 8 roles, full CRUD
├── test_api.py                   — role login + domain smoke tests
└── test_health.py
```

</details>

### How a request flows end-to-end

```text
 Browser
   │
   ▼
 Next.js page  ──▶  services/<entity>.ts  ──▶  lib/api.ts  ──[ JWT Bearer ]──▶  FastAPI route
   ▲                                               │                                │
   │                                         auto-refreshes                  role dependency
   │                                         expired tokens                  (e.g. PharmacistUser)
   │                                                                                 │
   └────────────────────── JSON response ◀──────────────────────────────── MongoDB (via Beanie)
```

1. A page calls a typed function from `services/<entity>.ts` (e.g. `listAppointments()`).
2. That function calls the shared `lib/api.ts` client, which attaches the JWT and — if the token has expired — silently refreshes it and retries once before the caller ever sees an error.
3. The request hits a FastAPI route guarded by a **role dependency**, so authorization can't be bypassed from the frontend even if the UI were modified.
4. The route calls into `services/`, which reads/writes MongoDB through Beanie models, and returns a Pydantic-validated response.

---

## 🚀 Getting Started

### 1. Backend

```bash
cd healthcare-management-system-requirements-Python
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # add your MongoDB Atlas connection string
uvicorn app.main:app --reload --host 0.0.0.0 --port 8001
```

API docs: `http://localhost:8001/docs`

### 2. Frontend

```bash
cd healthcare-management-system-requirements-NEXT
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8001/api/v1" > .env.local
npm run dev
```

App: `http://localhost:3000`

### 3. Log in with a demo account

The backend seeds one demo account per role — **password `demo123`** for all:

| Role | Email |
|---|---|
| Patient | `patient@demo.com` |
| Doctor | `doctor@demo.com` |
| Admin | `admin@demo.com` |
| Pharmacist | `pharmacist@demo.com` |
| Lab Technician | `lab@demo.com` |
| Receptionist | `receptionist@demo.com` |
| Nurse | `nurse@demo.com` |
| Supplier | `supplier@demo.com` |

---

## 🧪 Testing

```bash
cd healthcare-management-system-requirements-Python
pytest tests/ -v
```

The suite exercises **every endpoint across all 8 roles** — auth flow (login/refresh/me/logout/signup), full CRUD paths per role, and confirms protected routes correctly reject unauthenticated requests.

The frontend is verified via `tsc --noEmit`, `eslint`, a full production build, and a scripted Playwright pass that logs into all 8 roles and visits every page checking for console and network errors.

---

<br/>

<div align="center">

### 👨‍💻 Developed & Maintained by

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&duration=3000&pause=1000&color=8B5CF6&center=true&vCenter=true&width=500&lines=Jenish+Gondaliya" alt="Jenish Gondaliya" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B5CF6,100:2563EB&height=120&section=footer" width="100%"/>

</div>
