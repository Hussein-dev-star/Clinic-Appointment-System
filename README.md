# Clinic Appointment System

A **Software Engineering Project** developed at **October 6 University — Faculty of Computer and Information** (Academic Year **2026 / 2027**).

**Supervised by:** د/ ولاء عبد العال

---

## Overview

The **Clinic Appointment System** is a computerized application designed to simplify and organize scheduling between **patients**, **doctors**, and **receptionists**. It allows patients to book and cancel appointments, doctors to check their schedules and related patient information, and receptionists to manage patient records and clinic appointments.

---

## Project Objectives

1. Make appointment booking easier for patients.
2. Enable patients to cancel their appointments.
3. Help doctors view and organize their appointment schedules.
4. Help receptionists manage patient data and appointments.
5. Reduce the time spent managing clinic appointments.
6. Eliminate scheduling conflicts and double bookings.

---

## Project Scope

| In Scope | Out of Scope |
| :--- | :--- |
| Patients can book and cancel appointments with doctors | Online payment |
| Doctors can view their appointment schedules and patient info | Video consultations |
| Receptionists can add, update, and manage patient information | Medicine and pharmacy management |
| Receptionists can book, cancel, and reschedule appointments | Medical diagnosis and treatment |
| Role-based login and logout | SMS notifications |

---

## Requirements Summary

### Functional Requirements
- **FR1 — Patient Management:** Receptionists can add and update patient records.
- **FR2 — Appointment Booking:** Patients and receptionists can book appointments while preventing double booking of already reserved slots.
- **FR3 — Appointment Cancellation:** Patients and receptionists can cancel existing appointments.
- **FR4 — Appointment Viewing:** Patients view their appointment details; doctors view their schedule and linked patient info; receptionists view and manage all appointments.
- **FR5 — User Authentication:** Users log in and log out using account credentials with role-based access control.

### Non-Functional Requirements
- **NFR1 — Performance:** Pages load and respond within 2 seconds under normal usage.
- **NFR2 — Security:** Role-based access prevents unauthorized access to patient data and system functions.
- **NFR3 — Usability:** Clear interface allowing patients to book an appointment in no more than 3 steps.
- **NFR4 — Reliability:** Accurate storage and prevention of double booking for the same time slot.
- **NFR5 — Maintainability:** Organized, modular, and readable code.

---

## System Diagrams

The `Diagrams/` folder contains the five UML and analysis diagrams:
1. **Use Case Diagram** (actors, roles, login/logout, and `<<include>>` relationship for slot availability check)
2. **Activity Diagram** (booking workflow with Patient and System swimlanes and retry loop)
3. **Sequence Diagram** (message flow between Patient, System, and Appointment Database)
4. **Class Diagram** (`Patient`, `Doctor`, `Receptionist`, and `Appointment` classes and relationships)
5. **Data Flow Diagram (DFD - Level 0)** (3 external entities, 3 processes, and 3 data stores)

---

## Front-End Prototype (Bonus)

Built with **HTML, CSS, and JavaScript** as a standalone, navigation-only prototype using in-memory dummy data (no back-end server or database required).

### Included Screens
- **Login Page** (standard form + Quick Demo Login buttons)
- **Patient Dashboard & 3-Step Appointment Booking** (with disabled *Already Reserved* slots)
- **Doctor Dashboard** (appointment schedule + linked patient information card)
- **Receptionist Dashboard** (*Patient Management* & *Appointment Management* tabs)

### Demo Accounts
| Role | Email | Password | Demo User |
| :--- | :--- | :--- | :--- |
| **Patient** | `patient@clinic.com` | `123456` | Mona Ali |
| **Doctor** | `doctor@clinic.com` | `123456` | Dr. Karim Hassan |
| **Receptionist** | `reception@clinic.com` | `123456` | Hana Mostafa |

> **Note:** Because data is stored in memory, any changes (new bookings, cancellations, added/edited patients) reset when you refresh the browser page.

---

## Repository Structure

```text
Clinic-Appointment-System/
├── Diagrams/          # Use Case, Activity, Sequence, Class, and DFD diagrams
├── Documentation/     # Full project documentation (PDF)
├── Front-End/         # HTML, CSS, and JavaScript navigation prototype
└── README.md          # Project overview and usage guide
```

---

## How to Run the Prototype

1. Clone this repository:
   ```bash
   git clone [https://github.com/Hussein-dev-star/Clinic-Appointment-System.git](https://github.com/Hussein-dev-star/Clinic-Appointment-System.git)
   ```
2. Open the `Front-End/` folder.
3. Double-click the `.html` file to open it in any modern web browser (Google Chrome, Microsoft Edge, etc.).
4. Log in using one of the **Quick demo login** buttons or the demo credentials listed above.

---

## Future Enhancements

- Connect the front-end prototype to a back-end server and database for persistent storage.
- Support dynamic user registration and authentication.

---

## Team Members

| Name | Student ID |
| :--- | :---: |
| حسين محمود | `24300009` |
| أحمد مصطفى إبراهيم | `24003524` |
| حلمي نصري حلمي | `24006956` |
| شادي خلف عجيب | `23015455` |
