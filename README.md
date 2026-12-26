
# 🏛️ ABU Library PMIS
### Personnel Management Information System for Library Workforce Administration

<p align="center">
  <img src="https://img.shields.io/badge/Project-Personnel%20Management-1D4ED8?style=for-the-badge" />
  <img src="https://img.shields.io/badge/JavaScript-Vanilla%20JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111" />
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />
  <img src="https://img.shields.io/badge/Storage-Browser%20LocalStorage-0F766E?style=for-the-badge" />
</p>

<p align="center">
  <strong>A structured personnel-management workspace for library staff records, organisational structure, leave, training, and administrative reporting.</strong>
</p>

<p align="center">
  <a href="https://github.com/FaymusMike/PMISystem">Source Code</a>
</p>

---

## 🧭 Project Overview

ABU Library PMIS is a browser-based Personnel Management Information System prototype designed around the administrative structure and workforce-management needs of a university library.

The application uses Kashim Ibrahim Library at Ahmadu Bello University, Zaria, as its institutional context. It models a library organisation with staff categories, professional ranks, divisions, and units, while providing administrative interfaces for managing personnel-related information.

The system brings several personnel-management activities into one interface:

- Staff record management
- Library and organisational structure management
- Staff classification and rank management
- Leave record administration
- Training and professional development records
- Workforce dashboards and reporting
- CSV import/export utilities
- Staff record PDF generation
- Theme preferences and administrative settings

The project demonstrates how a structured administrative workflow can be represented through a focused web application.

> **Project context:** This repository represents a client-oriented prototype. Its institutional context should not be interpreted as evidence of formal university adoption, production deployment, or an official endorsement by Ahmadu Bello University.

---

## 🎯 The Administrative Problem

Personnel information in a large institution can become difficult to coordinate when staff details, organisational assignments, leave records, and training information are managed separately.

A library environment also has a distinctive organisational structure. Staff may be grouped by professional category, rank, division, and operational unit.

ABU Library PMIS explores a centralised interface for organising these records and making workforce information easier to review.

| Administrative need | Application response |
|---|---|
| Maintain staff information | Staff records module |
| Organise the library structure | Library, division and unit management |
| Classify personnel | Staff categories and professional ranks |
| Track leave records | Leave management |
| Record staff development | Training management |
| Understand workforce distribution | Dashboard charts and statistics |
| Review administrative information | Report generation |
| Move records between systems | CSV import/export |
| Produce an individual staff document | PDF staff profile output |

---

## ✨ Core Modules & Capabilities

### 1. Personnel Dashboard

The dashboard provides an administrative overview of the personnel records held in the application.

It presents workforce statistics and visual summaries, including:

- Total staff records
- Active employment records
- Academic librarian category
- Senior technical staff
- Junior technical staff
- Administrative staff
- Staff distribution by division
- Staff distribution by category
- Employment-status distribution
- Recent activity information

Chart.js is used for selected dashboard visualisations.

### 2. Staff Records Management

The staff records module is the central personnel-management area.

It supports the presentation and management of staff information, including:

- Staff identification
- Personal details
- Employment details
- Staff category
- Professional rank
- Library assignment
- Division assignment
- Unit assignment
- Employment status

The interface provides staff search, filtering, pagination, record viewing, editing, and deletion interactions.

### 3. Organisational Structure

The application models the library's organisational hierarchy.

The structure includes:

```text
Library
  │
  └── Division
        │
        └── Unit
```

This allows personnel records to be associated with the relevant organisational area.

The seeded demonstration structure includes divisions such as:

- Resource Development
- Customer Services
- Resource Processing
- Reference and Information Services
- Serials Management
- Research and Bibliographic Services
- Human Resources
- ICT

Units can be associated with their corresponding divisions.

### 4. Staff Categories & Professional Ranks

The application includes configurable staff classification data.

Examples of staff categories include:

- Academic Librarian
- Senior Technical Staff
- Junior Technical Staff
- Administrative Staff
- Other

The professional-rank structure includes library-related designations such as University Librarian, Deputy University Librarian, Senior Librarian, Librarian I, Librarian II, Chief Library Officer, and other relevant positions.

These categories and ranks support personnel classification and reporting.

### 5. Leave Management

The leave-management module provides an interface for recording and reviewing staff leave information.

The current implementation includes fields and records associated with:

- Staff member
- Leave type
- Start date
- End date
- Number of days
- Leave status

The available leave categories include annual, study, sick, maternity, paternity, and other leave types.

The module supports adding and deleting leave records.

It should be understood as a record-management workflow, not a complete statutory leave-entitlement or payroll calculation engine.

### 6. Training & Professional Development

The training module records staff development activities.

The information presented includes:

- Staff member
- Training or programme name
- Organising institution
- Start date
- End date
- Training status

This provides a basic administrative view of staff participation in training and development programmes.

### 7. Administrative Reports

The reports module provides selectable report types and filtering options.

The current application includes report categories such as:

| Report | Administrative purpose |
|---|---|
| Staff Register | Review personnel records |
| Staff by Library | Group staff by library |
| Staff by Division | Review divisional distribution |
| Staff by Unit | Review unit-level distribution |
| Staff by Category | Review staff classifications |
| Staff by Rank | Review professional ranks |
| Employment Status | Review employment categories |
| Staff on Leave | Review leave records |
| Training Report | Review development activities |
| Retirement/Promotion Overview | Support workforce review |

### 8. Data Import & Export

The application includes CSV utilities for staff records.

These support:

- Exporting staff records
- Importing staff data
- Moving personnel information in a spreadsheet-compatible format

The application also includes PDF generation for individual staff records.

The generated documents are based on the data available in the browser application.

### 9. Authentication and Administrative Access

The application provides an initial administrator setup screen, login interface, and logout interaction.

However, the current authentication mechanism is browser-side demonstration logic. Passwords are stored directly in LocalStorage and are compared in client-side JavaScript.

It is therefore not suitable for protecting confidential institutional personnel information.

---

## 🖥️ Application Screenshots

Use actual screenshots from the running application.

<!-- Add screenshot: PMIS dashboard overview -->
<!-- Add screenshot: Staff records table with filters -->
<!-- Add screenshot: Staff profile or staff form -->
<!-- Add screenshot: Library organisational structure -->
<!-- Add screenshot: Leave management -->
<!-- Add screenshot: Training management -->
<!-- Add screenshot: Reports interface -->

| Suggested screenshot | What it demonstrates |
|---|---|
| Dashboard | Workforce statistics and charts |
| Staff records | Search, filters and personnel table |
| Staff profile | Personnel information structure |
| Library structure | Library, divisions and units |
| Leave management | Staff leave records |
| Training management | Professional development records |
| Reports | Administrative reporting interface |

---

## 🔄 Personnel Administration Workflow

```mermaid
flowchart TD
    A([Administrator Opens PMIS]) --> B[Browser Authentication Screen]
    B --> C[Dashboard]
    C --> D{Select Administrative Module}
    D --> E[Staff Records]
    D --> F[Library Structure]
    D --> G[Leave Management]
    D --> H[Training Management]
    D --> I[Reports]
    E --> J[Create, View, Edit or Delete Staff Record]
    F --> K[Manage Library, Divisions and Units]
    G --> L[Create or Review Leave Record]
    H --> M[Create or Review Training Record]
    I --> N[Select Report and Apply Filters]
    J --> O[Update Browser Data Store]
    K --> O
    L --> O
    M --> O
    N --> P[Display Report Output]
    O --> C
```

## 🏗️ Organisational Data Model

The system uses linked identifiers to associate staff with their organisational assignments.

```mermaid
erDiagram
    LIBRARY ||--o{ DIVISION : contains
    DIVISION ||--o{ UNIT : contains
    STAFF_CATEGORY ||--o{ STAFF : classifies
    RANK ||--o{ STAFF : assigns
    LIBRARY ||--o{ STAFF : accommodates
    DIVISION ||--o{ STAFF : assigns
    UNIT ||--o{ STAFF : assigns
    STAFF ||--o{ LEAVE_RECORD : has
    STAFF ||--o{ TRAINING_RECORD : participates_in

    LIBRARY {
        string id
        string name
        string description
    }
    DIVISION {
        string id
        string libraryId
        string name
    }
    UNIT {
        string id
        string divisionId
        string name
    }
    STAFF {
        string id
        string staffId
        string firstName
        string surname
        string employmentStatus
    }
    STAFF_CATEGORY {
        string id
        string name
    }
    RANK {
        string id
        string name
    }
    LEAVE_RECORD {
        string id
        string staffId
        string leaveType
        string status
    }
    TRAINING_RECORD {
        string id
        string staffId
        string programmeName
        string status
    }
```

This diagram describes the logical relationships represented by the application. It is not a claim that the current prototype uses a relational database server.

---

## 🏛️ Technical Architecture

The current implementation is a client-side web application. Its interface and application logic are contained in a single HTML file, with browser LocalStorage used to retain application records between visits in the same browser profile.

```mermaid
flowchart TB
    USER[Administrator]
    APP[ABU Library PMIS Interface]
    AUTH[Browser-Side Authentication]
    LOGIC[JavaScript Application Logic]
    DATA[LocalStorage Data Collections]
    CHARTS[Chart.js]
    CSV[CSV Import and Export]
    PDF[PDF Generation]
    USER --> APP
    APP --> AUTH
    AUTH --> LOGIC
    LOGIC <--> DATA
    LOGIC --> CHARTS
    LOGIC --> CSV
    LOGIC --> PDF
```

### Technology Stack

| Technology | Responsibility |
|---|---|
| HTML5 | Application structure |
| CSS3 | Interface styling and responsive layout |
| JavaScript ES6+ | Application logic and interactions |
| Bootstrap 5 | Layout and interface components |
| Bootstrap Icons | Interface iconography |
| Chart.js | Dashboard charts |
| Browser LocalStorage | Prototype data persistence |
| CSV utilities | Staff data import/export |
| PDF generation utility | Individual staff document output |

---

## 📁 Repository Structure

```text
PMISystem/
│
├── index.html
│   ├── Application layout
│   ├── Authentication and setup screens
│   ├── Dashboard
│   ├── Staff records
│   ├── Library structure
│   ├── Leave management
│   ├── Training management
│   ├── Reports
│   ├── Settings
│   ├── LocalStorage data operations
│   ├── Chart.js visualisations
│   ├── CSV utilities
│   └── PDF generation
│
└── README.md
```

The current project is a single-file prototype. The logical separation in the diagram represents application responsibilities, not separate source modules.

---

## ⚙️ Running the Project Locally

### Requirements

- A modern browser
- A local static web server
- Internet connectivity for externally loaded frontend libraries

### 1. Clone the repository

```bash
git clone https://github.com/FaymusMike/PMISystem.git
```

### 2. Open the project

```bash
cd PMISystem
```

### 3. Run the application

Open `index.html` through a local development server such as VS Code Live Server.

### 4. Initial setup

On a fresh browser profile, the application presents an administrator setup flow.

The initial account is stored in browser LocalStorage. The application then uses that browser-side record for its demonstration login interaction.

**Do not use real institutional credentials or confidential staff information in the public demonstration.**

---

## 🔐 Security, Privacy & Deployment Boundaries

Personnel information can contain sensitive personal and employment details. A real institutional personnel system must protect this information through properly designed authentication, authorisation, storage, and audit mechanisms.

The current prototype has important limitations.

### Browser-local storage

The application uses LocalStorage rather than a remote institutional database.

This means:

- Records are stored in the user's browser profile.
- Data is not automatically shared across different devices.
- Clearing browser data can remove stored records.
- Browser storage is not an appropriate security boundary for confidential personnel records.

### Demonstration authentication

The current login compares credentials in client-side JavaScript and stores passwords in LocalStorage without secure password hashing.

This is suitable only for a controlled prototype demonstration, not production authentication.

### Demo personnel records

The application seeds demonstration personnel records when initialising an empty data store.

These records should be treated as sample data, not verified institutional personnel information.

### Production requirements

Before any real institutional deployment, the system would need:

- Secure server-side authentication
- Password hashing and secure session management
- Server-enforced role-based access control
- A protected database
- Data validation and sanitisation
- Audit trails for sensitive personnel changes
- Backup and recovery procedures
- Access restrictions for staff records and reports
- Privacy and retention policies
- Security testing and deployment review

---

## 🚀 Development Roadmap

The following improvements are proposed development directions.

- [ ] Separate the single-file application into maintainable modules.
- [ ] Introduce a secure backend and institutional database.
- [ ] Implement server-enforced role-based permissions.
- [ ] Replace browser-side password handling with secure authentication.
- [ ] Add staff profile document and attachment management.
- [ ] Improve leave approval and entitlement workflows.
- [ ] Add training approval and development-history tracking.
- [ ] Introduce configurable promotion and retirement rules.
- [ ] Expand report filtering and export options.
- [ ] Add audit trails for record creation, updates, and deletion.
- [ ] Add automated backup and data recovery.
- [ ] Improve accessibility and mobile usability.
- [ ] Add automated tests for personnel and reporting workflows.

---

## 🧩 Engineering Focus

This project demonstrates practical work in:

- Administrative dashboard design
- Personnel record management
- Organisational data modelling
- Dynamic form generation
- Search, filtering, and pagination
- Browser-based data persistence
- CSV import and export
- PDF document generation
- Dashboard chart visualisation
- Responsive interface development

---

## 📌 Project Status

ABU Library PMIS is a browser-based personnel-management prototype with multiple administrative modules and demonstration data.

It is intended to demonstrate a possible digital workflow for library workforce administration. It should not be described as an officially deployed university personnel platform or as a secure production HR system.

---

## 🤝 Client Work, Ownership & Collaboration

This project is presented as a client-oriented prototype developed around the ABU Library personnel-management context.

Institutional names and contextual references are used to identify the project scenario; they do not independently establish official adoption, endorsement, or production use.

The repository is publicly available for professional demonstration and technical review. Public access does not automatically grant permission to copy, redistribute, rebrand, modify for commercial deployment, or reuse the project.

For authorised adaptation, further development, or collaboration, please contact the repository maintainer to discuss the appropriate permission and contribution arrangements.

Where reuse is authorised, appropriate attribution is appreciated.

---

## 👨‍💻 About the Developer

**Michael Adedeji Fayoyiwa**  
Frontend Software Engineer | React.js & JavaScript | AI-Integrated & Security-Focused Web Applications

- GitHub: [@FaymusMike](https://github.com/FaymusMike)
- LinkedIn: [Michael Adedeji Fayoyiwa](https://www.linkedin.com/in/michael-adedeji-fayoyiwa/)
- Email: [fayosmichael@gmail.com](mailto:fayosmichael@gmail.com)

I develop workflow-oriented web applications that help translate administrative processes into structured, accessible digital experiences.

---

<p align="center">
  <strong>ABU Library PMIS — Bringing personnel information and administrative workflows into one workspace.</strong>
</p>
