
# 🏛️ ABU Library PMIS
### Personnel Management Information System

<p align="center">
  <img src="https://img.shields.io/badge/Institutional%20Workflow-ABU%20Library-1D4ED8?style=for-the-badge" alt="ABU Library PMIS" />
  <img src="https://img.shields.io/badge/JavaScript-Vanilla%20JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/Storage-LocalStorage-0F766E?style=for-the-badge" alt="LocalStorage" />
</p>

<p align="center">
  <strong>A personnel administration workspace for managing library staff records, organisational structure, employment history, leave, training and workforce reports.</strong>
</p>

<p align="center">
  <a href="https://github.com/FaymusMike/PMISystem"><strong>Source Code</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/FaymusMike"><strong>Developer Profile</strong></a>
  &nbsp; · &nbsp;
  <a href="https://inyanglibrarypmisystem.netlify.app/"><strong>Live Demo</strong></a>
</p>

---

## 📌 About the Project

ABU Library PMIS is a browser-based Personnel Management Information System developed around the workforce administration requirements of a university library.

The project uses Kashim Ibrahim Library at Ahmadu Bello University, Zaria, as its institutional context. It adapts general personnel-management processes to a library environment in which staff are organised by library, division, unit, staff category and professional rank.

The system provides a central administrative workspace for maintaining personnel records and reviewing important aspects of staff administration.

Rather than limiting personnel management to a basic employee table, the application brings together staff profiles, organisational assignments, employment history, leave records, professional development, workforce summaries and administrative reporting.

The project was developed as a client-oriented institutional prototype and demonstrates how a specialised administrative workflow can be translated into a structured web application.

## 🎯 Project Objectives

The application is designed around several practical administrative objectives:

- Organise library personnel information in a structured format.
- Maintain staff personal and employment records.
- Represent the hierarchy of libraries, divisions and units.
- Associate staff with their organisational assignments.
- Maintain records of employment history.
- Record and review staff leave.
- Document training and professional development.
- Present workforce statistics through a dashboard.
- Generate filtered administrative reports.
- Support data import, export and backup operations.

## ✨ Core Modules

### 1. Personnel Dashboard

The dashboard provides a visual summary of the personnel information maintained by the application.

It presents key organisational information, including:

- Total staff records
- Library count
- Division count
- Unit count
- Staff distribution by category
- Staff distribution by division
- Employment-status distribution
- Leave-related workforce information

Chart.js is used to present selected workforce distributions through dashboard charts.

The dashboard is intended to help administrators understand the overall personnel structure without having to inspect every individual staff record.

### 2. Staff Records Management

The staff records module is the central operational area of the system.

It supports the creation, viewing, editing and deletion of staff records.

Staff information is organised into meaningful sections.

**Personal information**
- Staff identification number
- Title
- First name
- Middle name
- Surname
- Gender
- Date of birth
- Email
- Phone number
- Address
- Profile photograph

**Employment information**
- Staff category
- Rank or designation
- Employment type
- First appointment date
- Current appointment date
- Confirmation status
- Employment status
- Retirement information
- Promotion-related information
- Remarks

**Professional information**
- Highest qualification
- Specialisation
- Professional membership

**Organisational assignment**
- Library
- Division
- Unit

The staff list provides search and filtering options, including organisational and personnel classifications. Pagination supports easier navigation through the displayed records.

### 3. Staff Profile Management

The system provides a detailed staff profile view rather than limiting the administrator to a basic table row.

A staff profile brings together information associated with the individual, including:

- Personal details
- Employment information
- Professional classification
- Library assignment
- Division and unit
- Employment history
- Leave records
- Training records

The profile also supports PDF generation, allowing an individual personnel profile to be presented as a document.

### 4. Library Structure Management

A distinctive feature of the application is its library-oriented organisational structure.

The system models three connected organisational levels:

```text
Library
   └── Division
         └── Unit
```

The structure-management interface provides separate areas for managing:

- Libraries
- Divisions
- Units

Divisions are associated with their parent library, while units are associated with their corresponding division.

This structure allows staff assignments to reflect the organisation's hierarchy rather than relying on a single generic department field.

### 5. Staff Categories & Professional Ranks

The application includes configurable personnel classification data.

Staff categories include:

- Academic Librarian
- Senior Technical Staff
- Junior Technical Staff
- Administrative Staff
- Other

The professional-rank list includes library-related designations such as:

- University Librarian
- Deputy University Librarian
- Senior Librarian
- Librarian I
- Librarian II
- Chief Library Officer
- Principal Library Officer
- Senior Library Officer
- Library Officer
- Library Attendant

The settings interface allows administrators to add and remove staff categories, ranks and leave types.

This makes the prototype adaptable to different personnel classifications without requiring the application structure to be rewritten.

### 6. Employment History

The system maintains employment-history records associated with staff members.

The history information supports the presentation of personnel changes such as promotion and transfer-related records.

This gives the staff profile more context than a single current employment record.

### 7. Leave Management

The leave-management module provides a dedicated interface for recording and reviewing staff leave.

The application includes leave categories such as:

- Annual Leave
- Study Leave
- Sick Leave
- Maternity Leave
- Paternity Leave
- Other Leave

Leave records include information such as:

- Staff member
- Leave type
- Start date
- End date
- Number of days
- Leave status

The module supports the administrative recording of leave information. It should not be interpreted as a complete payroll, statutory entitlement or automated leave-accrual engine.

### 8. Training & Professional Development

The training module records staff participation in professional development activities.

Training records include:

- Staff member
- Programme name
- Organising institution
- Start date
- End date
- Training status

The information can be viewed through the staff profile and used as part of personnel administration and reporting.

### 9. Administrative Reports

The reports module provides a dedicated area for generating personnel-related reports.

Report categories include:

| Report category | Administrative purpose |
|---|---|
| Staff Register | Review personnel records |
| Staff by Library | Review library-level distribution |
| Staff by Division | Review divisional distribution |
| Staff by Unit | Review unit-level distribution |
| Staff by Category | Review personnel classifications |
| Staff by Rank | Review professional designations |
| Employment Status | Review current employment categories |
| Staff on Leave | Review leave records |
| Training Report | Review staff development records |
| Retirement and Promotion Overview | Support workforce review |

The report interface provides report selection and filtering options, with output that can be printed or exported.

### 10. CSV Import & Export

The application includes CSV utilities for staff records.

The export operation prepares personnel information in a spreadsheet-compatible format.

The import operation reads CSV data and associates recognised staff categories, ranks, divisions and units with the imported records where matching entries are available.

This supports basic movement of personnel records between the browser application and spreadsheet-based workflows.

### 11. PDF Generation

The system uses HTML-to-PDF generation for selected personnel documents.

PDF output is available for individual staff profiles and administrative reports.

### 12. Backup & Restore

The settings area includes data-management controls for:

- Backing up application records
- Restoring previously backed-up data
- Resetting demonstration data

The backup operation includes personnel and organisational information, including staff, structure, leave and training records.

### 13. Theme & Administrative Settings

The application includes a theme interaction and settings interface.

Administrators can manage selected configuration lists, update their login details within the browser-based prototype, and access data-management operations.

## 🖥️ Application Preview

Replace these markers with screenshots captured from the actual deployed application.

<!-- Add screenshot: ABU Library PMIS dashboard -->
<!-- Add screenshot: Staff records and search/filter interface -->
<!-- Add screenshot: Comprehensive staff profile -->
<!-- Add screenshot: Library, division and unit management -->
<!-- Add screenshot: Leave management -->
<!-- Add screenshot: Training and development -->
<!-- Add screenshot: Administrative reports -->
<!-- Add screenshot: Settings and backup/restore -->

| Screenshot | Recommended focus |
|---|---|
| Dashboard | Workforce summary and chart visualisations |
| Staff records | Personnel table, filters and record actions |
| Staff profile | Personal, employment and professional information |
| Library structure | Library, division and unit hierarchy |
| Leave | Staff leave records |
| Training | Professional development records |
| Reports | Report selection and generated output |
| Settings | Configuration and data-management controls |

## 🔄 Personnel Administration Workflow

```mermaid
flowchart TD
    A([Open ABU Library PMIS]) --> B[Administrator Login or Initial Setup]
    B --> C[Personnel Dashboard]
    C --> D{Select Module}
    D --> E[Staff Records]
    D --> F[Library Structure]
    D --> G[Leave Management]
    D --> H[Training Management]
    D --> I[Reports]
    D --> J[Settings]
    E --> K[Create, View, Edit or Delete Staff]
    F --> L[Manage Libraries, Divisions and Units]
    G --> M[Record and Review Leave]
    H --> N[Record and Review Training]
    I --> O[Select Report and Apply Filters]
    J --> P[Manage Configuration and Backups]
    K --> Q[Save Changes in Browser Storage]
    L --> Q
    M --> Q
    N --> Q
    P --> Q
    O --> R[Display or Export Report]
    Q --> C
```

## 🏗️ Application Architecture

The current version is a client-side web application. Its application logic is contained in the main HTML document, while LocalStorage provides browser-based data persistence.

```mermaid
flowchart TB
    USER[Administrator]
    UI[ABU Library PMIS Interface]
    AUTH[Browser-Side Login]
    LOGIC[JavaScript Application Logic]
    STAFF[Staff and Profile Management]
    STRUCTURE[Library Structure Management]
    ADMIN[Leave, Training and Employment History]
    REPORTS[Dashboard and Reports]
    STORE[(Browser LocalStorage)]
    EXPORT[CSV and PDF Utilities]

    USER --> UI
    UI --> AUTH
    AUTH --> LOGIC
    LOGIC --> STAFF
    LOGIC --> STRUCTURE
    LOGIC --> ADMIN
    LOGIC --> REPORTS
    STAFF <--> STORE
    STRUCTURE <--> STORE
    ADMIN <--> STORE
    REPORTS --> STORE
    LOGIC --> EXPORT
```

## 🧰 Technology Stack

| Technology | Responsibility |
|---|---|
| HTML5 | Application structure |
| CSS3 | Interface styling and responsive presentation |
| JavaScript ES6+ | Application logic and data operations |
| Bootstrap 5 | Layout and interface components |
| Bootstrap Icons | Interface iconography |
| Chart.js | Workforce charts |
| Browser LocalStorage | Prototype data persistence |
| html2pdf.js | PDF generation |
| CSV utilities | Personnel data import and export |

## 📂 Project Structure

```text
PMISystem/
│
├── index.html
│   ├── Application interface
│   ├── Login and initial administrator setup
│   ├── Dashboard
│   ├── Staff records
│   ├── Staff profile
│   ├── Library structure
│   ├── Employment history
│   ├── Leave management
│   ├── Training management
│   ├── Administrative reports
│   ├── Settings
│   ├── LocalStorage operations
│   ├── Chart.js visualisations
│   ├── CSV import/export
│   ├── PDF generation
│   └── Backup and restore
│
└── README.md
```

## ⚙️ Installation & Local Setup

### Prerequisites

- Git
- A modern web browser
- Visual Studio Code or another code editor
- A local static development server

### 1. Clone the repository

```bash
git clone https://github.com/FaymusMike/PMISystem.git
```

### 2. Navigate into the project

```bash
cd PMISystem
```

### 3. Open the application

Open the project folder in Visual Studio Code and launch `index.html` with Live Server.

The application loads its frontend libraries through external CDN references, so internet access is required for those resources.

### 4. Initial administrator setup

On a fresh browser profile, the application provides an initial administrator setup screen.

The account is stored in the browser's LocalStorage and is used for the demonstration login flow.

The prototype should be tested with sample information rather than confidential institutional personnel records.

## 🔐 Security & Data Limitations

Personnel records may contain sensitive personal and employment information. A real institutional system must protect such information through secure authentication, controlled access, and reliable data storage.

The current PMIS prototype has the following boundaries.

**Browser-based persistence:** Personnel data is stored in LocalStorage. Records are tied to the browser profile and are not automatically synchronised across different devices or users.

**Client-side authentication:** Login credentials are stored and compared in browser-side JavaScript. The current implementation does not provide secure password hashing or server-enforced access control.

**Demonstration data:** Initial staff and organisational records are seeded as sample data. They should not be treated as verified institutional records.

**No central institutional database:** The current version does not connect to a central server-side personnel database.

Before real institutional deployment, the application would require:

- Secure server-side authentication
- Proper password hashing
- Server-enforced role-based access control
- A central database
- Input validation and sanitisation
- Audit trails for personnel changes
- Secure file and document handling
- Backup and recovery controls
- Privacy and retention policies
- Security testing and deployment review

## 🚀 Future Development

- [ ] Introduce a secure backend and central personnel database.
- [ ] Implement server-side authentication and role permissions.
- [ ] Add secure staff document and attachment management.
- [ ] Expand employment-history and promotion workflows.
- [ ] Improve leave approval and entitlement management.
- [ ] Add configurable training approval workflows.
- [ ] Expand report filtering and scheduled reporting.
- [ ] Introduce audit trails for record creation, updates and deletion.
- [ ] Improve data validation and duplicate detection during CSV imports.
- [ ] Add automated backup scheduling.
- [ ] Improve mobile usability and accessibility.
- [ ] Add automated tests for core personnel workflows.

## 💡 Engineering Highlights

This project demonstrates practical development work involving:

- Institutional workflow modelling
- Personnel information management
- Hierarchical organisational data
- Dynamic form and table rendering
- Search, filtering and pagination
- Browser-based data persistence
- Dashboard analytics and charts
- CSV data import and export
- PDF document generation
- Backup and restore operations
- Responsive administrative interface design

## 📌 Project Status

ABU Library PMIS is a multi-module personnel-management prototype developed around a university library's administrative context.

It demonstrates a structured approach to staff administration, organisational management, leave and training records, and personnel reporting.

The current browser-based architecture makes it suitable for demonstration and further development, but it should not be presented as a secure production HR platform or an officially adopted university system.

## 🤝 Project Ownership & Collaboration

This project is presented as client-oriented development work. Its institutional context is used to explain the application scenario and intended administrative workflows.

The repository is publicly available for professional demonstration and technical review. Public access does not automatically grant permission to copy, redistribute, rebrand, modify for commercial deployment or reuse the source code.

For authorised adaptation, further development or collaboration, please contact the developer to discuss permission and contribution arrangements.

Where reuse is authorised, appropriate attribution is appreciated.

## 👨‍💻 Developer

**Michael Adedeji Fayoyiwa**  
Frontend Software Engineer | React.js & JavaScript | AI-Integrated & Security-Focused Web Applications

- **GitHub:** [github.com/FaymusMike](https://github.com/FaymusMike)
- **LinkedIn:** [Michael Adedeji Fayoyiwa](https://www.linkedin.com/in/michael-adedeji-fayoyiwa/)
- **Email:** [fayosmichael@gmail.com](mailto:fayosmichael@gmail.com)

---

<p align="center">
  <strong>ABU Library PMIS</strong><br />
  Organising personnel information and workforce administration through a structured digital workspace.
</p>
