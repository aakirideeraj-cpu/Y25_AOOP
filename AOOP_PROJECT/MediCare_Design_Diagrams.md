# MediCare – Smart Hospital Management System
## AOOP Project | Group 1 | Section S4

These diagrams describe the proposed Java-based implementation of MediCare for Advanced Object-Oriented Programming. The project reuses the hospital-management domain from the DBMS project, but this version emphasizes Java, OOP design, Swing, JDBC, and MySQL.

---

# 1. Entity Relationship (ER) Diagram

The ER model covers user accounts and role profiles, departments, appointments, medical records, and bills.

```mermaid
erDiagram
    USER {
        int user_id PK
        string full_name
        string email UK
        string password_hash
        string role
    }

    PATIENT {
        int patient_id PK
        int user_id FK,UK
        date date_of_birth
        string gender
        string phone
        string address
    }

    DOCTOR {
        int doctor_id PK
        int user_id FK,UK
        int department_id FK
        string specialization
        string availability
    }

    DEPARTMENT {
        int department_id PK
        string department_name
        string description
    }

    APPOINTMENT {
        int appointment_id PK
        int patient_id FK
        int doctor_id FK
        date appointment_date
        time appointment_time
        string status
        string reason
    }

    MEDICAL_RECORD {
        int record_id PK
        int appointment_id FK,UK
        string diagnosis
        string prescription
        date record_date
    }

    BILL {
        int bill_id PK
        int appointment_id FK,UK
        decimal amount
        date bill_date
        string payment_status
        string payment_method
    }

    USER ||--o| PATIENT : "has patient profile"
    USER ||--o| DOCTOR : "has doctor profile"
    DEPARTMENT ||--o{ DOCTOR : "contains"
    PATIENT ||--o{ APPOINTMENT : "books"
    DOCTOR ||--o{ APPOINTMENT : "attends"
    APPOINTMENT ||--o| MEDICAL_RECORD : "may generate"
    APPOINTMENT ||--o| BILL : "may generate"
```

### ER relationship notes
- A USER account may have one PATIENT profile or one DOCTOR profile. Admin users are represented by the USER.role value and do not require a separate profile table.
- A department can include many doctors; each doctor belongs to one department.
- A patient and a doctor can each be associated with many appointments.
- An appointment may have zero or one medical record and zero or one bill. The unique foreign keys in MEDICAL_RECORD and BILL enforce the one-to-one maximum.
- Primary keys (PK) uniquely identify rows; foreign keys (FK) connect related tables. Email is unique (UK).

---

# 2. System Architecture

The AOOP implementation is a Java desktop application. Swing handles screens, controller classes handle user actions, service classes contain application rules, DAO classes handle persistence through JDBC, and MySQL stores the records.

```mermaid
flowchart TB
    ACTORS["Actors: Patient | Doctor | Admin"]

    subgraph PRESENTATION["1. Presentation Layer – Java Swing"]
        LOGIN["Login / Registration"]
        PATIENT_UI["Patient Dashboard"]
        DOCTOR_UI["Doctor Dashboard"]
        ADMIN_UI["Admin Dashboard"]
        BOOK_UI["Appointment & Records Screens"]
    end

    subgraph APPLICATION["2. Application Layer – Java"]
        CONTROLLER["Controllers"]
        AUTH["Authentication Service"]
        PATIENT_SVC["Patient & Doctor Services"]
        APPT_SVC["Appointment Service"]
        RECORD_SVC["Medical Record Service"]
        BILL_SVC["Billing Service"]
    end

    subgraph DOMAIN["3. Domain / OOP Model"]
        USER["User (abstract)"]
        PATIENT["Patient"]
        DOCTOR["Doctor"]
        ADMIN["Admin"]
        APPT["Appointment"]
        RECORD["MedicalRecord"]
        BILL["Bill"]
        INTERFACES["Interfaces: Payment, Notification"]
    end

    subgraph DATA["4. Data Access Layer"]
        DAO["DAO Interfaces / Implementations"]
        JDBC["JDBC Connection & PreparedStatement"]
    end

    DB[("MySQL Database")]

    ACTORS --> PRESENTATION
    LOGIN --> CONTROLLER
    PATIENT_UI --> CONTROLLER
    DOCTOR_UI --> CONTROLLER
    ADMIN_UI --> CONTROLLER
    BOOK_UI --> CONTROLLER

    CONTROLLER --> AUTH
    CONTROLLER --> PATIENT_SVC
    CONTROLLER --> APPT_SVC
    CONTROLLER --> RECORD_SVC
    CONTROLLER --> BILL_SVC

    AUTH --> USER
    USER --> PATIENT
    USER --> DOCTOR
    USER --> ADMIN
    APPT_SVC --> APPT
    RECORD_SVC --> RECORD
    BILL_SVC --> BILL
    BILL_SVC -. "implements / uses" .-> INTERFACES

    AUTH --> DAO
    PATIENT_SVC --> DAO
    APPT_SVC --> DAO
    RECORD_SVC --> DAO
    BILL_SVC --> DAO
    DAO --> JDBC
    JDBC <--> DB
```

### Layer responsibilities

| Layer | Responsibility |
|---|---|
| Presentation | Java Swing forms and role-based dashboards; displays results and collects input. |
| Application / Service | Validates input and applies login, appointment, records, and billing rules. |
| Domain / OOP Model | Java classes and interfaces represent users and hospital entities; demonstrates encapsulation, inheritance, abstraction, and polymorphism. |
| Data Access | DAO classes isolate SQL operations; JDBC uses prepared statements to communicate with MySQL. |
| Database | Stores user, patient, doctor, department, appointment, medical-record, and billing data. |

### Example: appointment booking flow
1. The patient selects a doctor and an available date/time in the Swing interface.
2. The controller passes the request to the Appointment Service.
3. The service validates the request and checks that the selected slot is available.
4. The Appointment DAO uses JDBC and a prepared statement to save the appointment in MySQL.
5. The result is returned to the interface and displayed to the patient.

---

## AOOP concepts demonstrated by this design

- **Encapsulation:** entity fields are private and accessed through validated methods.
- **Inheritance:** an abstract User class can be extended by Patient, Doctor, and Admin.
- **Abstraction:** service contracts and abstract domain classes expose essential operations.
- **Polymorphism:** role-specific implementations provide different dashboard and permission behaviour.
- **Interfaces:** Payment and Notification define contracts for interchangeable implementations.
- **Collections:** Java collections can hold retrieved doctor and appointment lists.
- **Exception handling:** validation, booking conflicts, and database errors are handled safely.
- **JDBC:** DAO implementations persist and retrieve records from MySQL.
- **Multithreading:** optional background tasks (for example, report generation or reminders) can run without freezing the GUI.
- **File handling:** reports or billing receipts can be exported to files.

> Implementation note: The diagrams are the planned design. Optional functions such as notifications, report export, and payment processing should be included in the final application only if the team implements them.
