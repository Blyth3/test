# 📊 TALAS Reading Assessment System - Data Flow Diagrams

**Version:** 1.0  
**System:** Teaching and Learning Assessment System (TALAS)

---

## Table of Contents

1. [Level 0: Context Diagram](#level-0-context-diagram)
2. [Level 1: System Overview](#level-1-system-overview)
3. [Authentication Data Flow](#authentication-data-flow)
4. [Assessment Process Data Flow](#assessment-process-data-flow)
5. [Library Management Data Flow](#library-management-data-flow)
6. [User Management Data Flow](#user-management-data-flow)
7. [Dashboard & Reporting Data Flow](#dashboard--reporting-data-flow)
8. [Entity Relationship Overview](#entity-relationship-overview)
9. [Interactive Mermaid Diagrams](#interactive-mermaid-diagrams)

---

## Level 0: Context Diagram

This diagram shows the TALAS system and its interactions with external entities.

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│                     TALAS READING ASSESSMENT SYSTEM                 │
│                                                                     │
│  ┌──────────────┐      ┌──────────────────┐      ┌──────────────┐ │
│  │  User        │      │   Reading        │      │  Assessment  │ │
│  │  Management  │      │   Materials      │      │  Processing  │ │
│  │  Process     │      │   Management    │      │  Process     │ │
│  └──────────────┘      └──────────────────┘      └──────────────┘ │
│                                                                     │
│  ┌──────────────┐      ┌──────────────────┐      ┌──────────────┐ │
│  │  Dashboard  │      │   Authentication │      │  Activity    │ │
│  │  & Reporting │      │   Process        │      │  Logging     │ │
│  └──────────────┘      └──────────────────┘      └──────────────┘ │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
         │              │              │              │              │
         │              │              │              │              │
         ▼              ▼              ▼              ▼              ▼
    ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
    │ CLMD    │   │Division │   │District │   │ School  │   │ Teacher │
    │Coord.   │   │Coord.   │   │Coord.   │   │ Coord.  │   │         │
    └─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘

Data Flows:
- Login Credentials → System → Authentication Response
- User Data → System → User Records
- Reading Materials → System → Material Storage
- Assessment Data → System → Assessment Records
- Query Requests → System → Reports/Dashboard Data
- Activity Events → System → Activity Logs
```

---

## Level 1: System Overview

This diagram shows the main processes and data stores in the TALAS system.

```
EXTERNAL ENTITIES:
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  CLMD        │  │  Coordinators│  │   Teachers   │
│  Coordinator │  │  (Div/Dist/  │  │              │
│              │  │   School)    │  │              │
└──────────────┘  └──────────────┘  └──────────────┘

SYSTEM PROCESSES:

1.0 ┌──────────────────────┐
    │   AUTHENTICATION      │
    │   - Login/Logout      │
    │   - Session Management│
    │   - Terms Acceptance  │
    └──────────────────────┘
         │ ▲
         │ │ Session Data
         ▼ │
    ┌──────────────┐
    │    Users      │ ←─────────┐
    │    Data Store │           │
    └──────────────┘            │
                                │
2.0 ┌──────────────────────┐   │
    │   USER MANAGEMENT      │   │ User Info
    │   - Create Users       │───┘
    │   - Edit Users         │
    │   - Deactivate/React. │
    └──────────────────────┘
         │
         ▼
    ┌──────────────┐
    │    Users      │
    │    Data Store │
    └──────────────┘

3.0 ┌──────────────────────┐
    │   LIBRARY MANAGEMENT   │
    │   - Upload Materials   │
    │   - Add Questions      │
    │   - Archive/Activate   │
    └──────────────────────┘
         │ ▲
         │ │ Material Data
         ▼ │
    ┌──────────────┐
    │  Libraries    │
    │  Data Store   │
    └──────────────┘

4.0 ┌──────────────────────┐
    │   CLASS MANAGEMENT     │
    │   - Create Classes    │
    │   - Manage Students   │
    │   - Archive Classes  │
    └──────────────────────┘
         │ ▲
         │ │ Class/Student Data
         ▼ │
    ┌──────────────┐
    │  Classes &    │
    │  Students     │
    │  Data Store   │
    └──────────────┘

5.0 ┌──────────────────────┐
    │   ASSESSMENT          │
    │   PROCESSING          │
    │   - Material Select   │
    │   - Reading Phase     │
    │   - Level Evaluation  │
    │   - Questions         │
    │   - Score Calculation │
    └──────────────────────┘
         │ ▲
         │ │ Assessment Data
         ▼ │
    ┌──────────────┐
    │  Assessments  │
    │  Data Store   │
    └──────────────┘

6.0 ┌──────────────────────┐
    │   DASHBOARD &         │
    │   REPORTING           │
    │   - Data Aggregation  │
    │   - Trend Analysis    │
    │   - Report Generation │
    │   - Export            │
    └──────────────────────┘
         │ ▲
         │ │ Query/Report Data
         ▼ │
    ┌──────────────┐
    │  Activity     │
    │  Logs Store   │
    └──────────────┘
```

---

## Authentication Data Flow

Detailed flow of user authentication process.

```
┌──────────────┐
│    User      │
└──────┬───────┘
       │
       │ 1. Login Request (Email, Password)
       ▼
┌──────────────────────┐
│  Login Form          │
│  (Web Interface)     │
└──────┬───────────────┘
       │
       │ 2. Credentials
       ▼
┌──────────────────────┐
│  AuthController      │
│  - Validate Input    │
│  - Check Terms       │
└──────┬───────────────┘
       │
       │ 3. Query User
       ▼
┌──────────────────────┐
│  Users Data Store    │
│  - Email Lookup      │
│  - Password Verify   │
│  - Terms Check       │
└──────┬───────────────┘
       │
       │ 4. User Data / Validation Result
       ▼
┌──────────────────────┐
│  Session Management  │
│  - Create Session    │
│  - Set Role          │
│  - Log Activity      │
└──────┬───────────────┘
       │
       │ 5. Session Data
       ▼
┌──────────────────────┐
│  Activity Logs       │
│  Data Store          │
└──────────────────────┘
       │
       │ 6. Authentication Success
       ▼
┌──────────────────────┐
│  Role-Based           │
│  Dashboard Redirect   │
│  - Teacher → Teacher │
│    Dashboard          │
│  - Coordinator →     │
│    Coordinator       │
│    Dashboard         │
│  - CLMD → Admin      │
│    Dashboard         │
└──────────────────────┘
```

**Data Elements:**
- **D1: Login Credentials** (Email, Password, Terms Acceptance)
- **D2: User Record** (ID, Email, Password Hash, Role, Location IDs, Terms Status)
- **D3: Session Data** (User ID, Role, Timestamp, Session ID)
- **D4: Activity Log** (User ID, Action, Timestamp, IP Address)

---

## Assessment Process Data Flow

Complete flow of the assessment process from start to finish.

```
┌──────────────┐
│   Teacher    │
└──────┬───────┘
       │
       │ 1. Select Material
       ▼
┌──────────────────────┐
│  Material Selection  │
│  - Filter by Grade  │
│  - Filter by Type   │
└──────┬───────────────┘
       │
       │ 2. Material Query
       ▼
┌──────────────────────┐
│  Libraries           │
│  Data Store          │
│  (Active Materials)  │
└──────┬───────────────┘
       │
       │ 3. Material List
       ▼
┌──────────────────────┐
│  Select Class &      │
│  Students            │
│  - Choose Class      │
│  - Select Students   │
│  - Check Eligibility │
└──────┬───────────────┘
       │
       │ 4. Class/Student Query
       ▼
┌──────────────────────┐      ┌──────────────────────┐
│  Classes & Students  │      │  Assessments         │
│  Data Store          │      │  Data Store          │
│                      │      │  (Check Duplicates)  │
└──────────────────────┘      └──────────────────────┘
       │                              │
       │                              │
       │ 5. Class/Student Data         │ 6. Previous Assessment Check
       ▼                              ▼
┌──────────────────────────────────────────────┐
│  Assessment Initiation                        │
│  - Validate Eligibility                      │
│  - Create Assessment Record                   │
└──────┬───────────────────────────────────────┘
       │
       │ 7. Assessment ID
       ▼
┌──────────────────────┐
│  STEP 1: READING PHASE│
│  - Present Material   │
│  - Monitor Student    │
│  - Mark Complete      │
└──────┬───────────────┘
       │
       │ 8. Reading Phase Complete
       ▼
┌──────────────────────┐
│  STEP 2: LEVEL EVAL   │
│  - Word Level         │
│  - Phrase Level       │
│  - Sentence Level     │
│  - Paragraph Level    │
└──────┬───────────────┘
       │
       │ 9. Reading Level Data
       ▼
┌──────────────────────┐
│  Decision: Level?     │
│  - If Paragraph Level │
│    → Go to Questions  │
│  - If Not             │
│    → End Assessment   │
└──────┬───────────────┘
       │
       ├──────────────┐
       │              │
       │ Paragraph    │ Not Paragraph
       │ Level?       │ Level
       │              │
       ▼              ▼
┌──────────────────┐  ┌──────────────────────┐
│  STEP 3:         │  │  END ASSESSMENT      │
│  QUESTIONS       │  │  - Save Level        │
│  - Load Questions│  │  - Calculate Score    │
│  - Record Answers│  │  - Classify Level    │
│  - Validate      │  │  - Save Results     │
└──────┬───────────┘  └──────┬───────────────┘
       │                      │
       │ 10. Question Data     │ 11. Assessment Data
       ▼                      ▼
┌──────────────────────┐  ┌──────────────────────┐
│  Reading Assessment   │  │  Assessments         │
│  Questions Data Store │  │  Data Store          │
└──────────────────────┘  └──────────────────────┘
       │                              │
       │                              │
       │ 12. Question ID          │ 13. Assessment Record
       ▼                              ▼
┌──────────────────────────────────────────────┐
│  STEP 4: SCORE CALCULATION                   │
│  - Count Correct Answers                     │
│  - Calculate Percentage                      │
│  - Determine Performance Level               │
│    • Independent (8+)                        │
│    • Instructional (5-7)                    │
│    • Frustration (0-4)                       │
└──────┬───────────────────────────────────────┘
       │
       │ 14. Complete Assessment Data
       ▼
┌──────────────────────┐
│  Assessments         │
│  Data Store          │
│  (Final Record)      │
└──────┬───────────────┘
       │
       │ 15. Results
       ▼
┌──────────────────────┐
│  Display Results     │
│  - Score             │
│  - Level             │
│  - Performance Class │
└──────┬───────────────┘
       │
       │ 16. Activity Log
       ▼
┌──────────────────────┐
│  Activity Logs       │
│  Data Store          │
└──────────────────────┘
```

**Data Elements:**
- **D5: Material Selection** (Material ID, Title, Grade Level, Test Type)
- **D6: Class Selection** (Class ID, Class Name, Grade Level)
- **D7: Student Selection** (Student IDs, Names, Eligibility Status)
- **D8: Assessment Initialization** (Assessment ID, Material ID, Student IDs, Teacher ID, Class ID, Date)
- **D9: Reading Phase Data** (Assessment ID, Start Time, End Time, Status)
- **D10: Reading Level Data** (Assessment ID, Level Achieved: Word/Phrase/Sentence/Paragraph)
- **D11: Question Data** (Question IDs, Question Text, Options A-D, Correct Answer)
- **D12: Answer Data** (Assessment ID, Question ID, Selected Answer, Is Correct)
- **D13: Score Calculation** (Correct Count, Total Questions, Percentage, Performance Level)
- **D14: Final Assessment** (Complete Record with all data)

---

## Library Management Data Flow

Flow for managing reading materials and questions.

```
┌──────────────┐
│ CLMD          │
│ Coordinator   │
└──────┬───────┘
       │
       │ 1. Create Material Request
       ▼
┌──────────────────────┐
│  Material Creation   │
│  Form                │
│  - Title             │
│  - Passage Text      │
│  - Grade Level       │
│  - Test Type         │
│  - File Upload       │
└──────┬───────────────┘
       │
       │ 2. Material Data
       ▼
┌──────────────────────┐
│  LibraryController    │
│  - Validate Input     │
│  - Process File       │
│  - Store File         │
└──────┬───────────────┘
       │
       │ 3. File Storage
       ▼
┌──────────────────────┐
│  File Storage         │
│  (Storage/App/Public) │
│  - PDF/DOC/DOCX/TXT   │
│  - Max 10MB           │
└──────┬───────────────┘
       │
       │ 4. File Path
       │
       │ 5. Material Data
       ▼
┌──────────────────────┐
│  Libraries           │
│  Data Store          │
│  - Material Record    │
│  - File Path          │
│  - Status             │
└──────┬───────────────┘
       │
       │ 6. Material ID
       ▼
┌──────────────────────┐
│  Add Questions        │
│  Form                 │
│  - Question Text      │
│  - Option A           │
│  - Option B           │
│  - Option C           │
│  - Option D           │
│  - Correct Answer     │
└──────┬───────────────┘
       │
       │ 7. Question Data
       ▼
┌──────────────────────┐
│  LibraryController   │
│  - Validate Question │
│  - Check Min Count    │
└──────┬───────────────┘
       │
       │ 8. Store Question
       ▼
┌──────────────────────┐
│  Reading Assessment   │
│  Questions Data Store   │
│  - Question Record     │
│  - Material ID        │
│  - Options            │
│  - Correct Answer     │
└──────────────────────┘

EDIT MATERIAL FLOW:
       │
       │ 9. Edit Request
       ▼
┌──────────────────────┐
│  Material Edit Form   │
└──────┬───────────────┘
       │
       │ 10. Updated Data
       ▼
┌──────────────────────┐
│  LibraryController   │
│  - Update Record      │
│  - Replace File       │
│  - Delete Old File    │
└──────┬───────────────┘
       │
       │ 11. Updated Material
       ▼
┌──────────────────────┐
│  Libraries           │
│  Data Store          │
│  (Updated Record)    │
└──────────────────────┘

ARCHIVE FLOW:
       │
       │ 12. Archive Request
       ▼
┌──────────────────────┐
│  Archive Action      │
│  - Set archived_at   │
│  - Set is_active     │
│  - Record reason     │
└──────┬───────────────┘
       │
       │ 13. Archived Material
       ▼
┌──────────────────────┐
│  Libraries           │
│  Data Store          │
│  (Archived = True)   │
└──────────────────────┘
       │
       │ 14. Activity Log
       ▼
┌──────────────────────┐
│  Activity Logs       │
│  Data Store          │
└──────────────────────┘
```

**Data Elements:**
- **D15: Material Creation Data** (Title, Description, Passage, Grade Level, Test Type, File)
- **D16: File Metadata** (File Name, File Path, File Size, File Type)
- **D17: Material Record** (ID, Title, Passage, Grade Level, Test Type, File Path, Status, Uploader ID)
- **D18: Question Data** (Question Text, Option A, Option B, Option C, Option D, Correct Answer)
- **D19: Question Record** (ID, Material ID, Question Text, Options, Correct Answer)
- **D20: Archive Data** (Material ID, Archived At, Archived By, Archive Reason)

---

## User Management Data Flow

Flow for creating and managing users by coordinators.

```
┌──────────────────────┐
│  Coordinator         │
│  (CLMD/Div/Dist/     │
│   School)            │
└──────┬───────────────┘
       │
       │ 1. Create User Request
       ▼
┌──────────────────────┐
│  User Creation Form  │
│  - Name              │
│  - Email             │
│  - Password          │
│  - Role              │
│  - Location Data     │
└──────┬───────────────┘
       │
       │ 2. User Data
       ▼
┌──────────────────────┐
│  UserController      │
│  - Validate Role     │
│    Hierarchy         │
│  - Check Email       │
│    Uniqueness        │
│  - Validate Location │
│    Assignment        │
│  - Hash Password     │
└──────┬───────────────┘
       │
       │ 3. Validation Query
       ▼
┌──────────────────────┐
│  Users Data Store    │
│  - Email Check        │
│  - Role Validation    │
└──────┬───────────────┘
       │
       │ 4. Validation Result
       │
       │ 5. New User Data
       ▼
┌──────────────────────┐
│  Users Data Store    │
│  - Create Record     │
│  - Set created_by    │
│  - Set role          │
│  - Set locations      │
└──────┬───────────────┘
       │
       │ 6. User Created
       ▼
┌──────────────────────┐
│  Activity Log        │
│  - Log Creation      │
│  - Record Creator    │
└──────┬───────────────┘
       │
       │ 7. Activity Record
       ▼
┌──────────────────────┐
│  Activity Logs       │
│  Data Store          │
└──────────────────────┘

EDIT USER FLOW:
       │
       │ 8. Edit Request
       ▼
┌──────────────────────┐
│  User Edit Form      │
│  - Update Fields     │
└──────┬───────────────┘
       │
       │ 9. Updated Data
       ▼
┌──────────────────────┐
│  UserController      │
│  - Update Record     │
│  - Re-validate       │
└──────┬───────────────┘
       │
       │ 10. Updated User
       ▼
┌──────────────────────┐
│  Users Data Store    │
│  (Updated Record)    │
└──────────────────────┘

DEACTIVATE FLOW:
       │
       │ 11. Deactivate Request
       ▼
┌──────────────────────┐
│  Deactivate Action   │
│  - Set deactivated_at│
│  - Preserve Data     │
└──────┬───────────────┘
       │
       │ 12. Deactivated User
       ▼
┌──────────────────────┐
│  Users Data Store    │
│  (deactivated_at set)│
└──────────────────────┘
```

**Data Elements:**
- **D21: User Creation Data** (Name, Email, Password, Role, Division ID, District ID, School ID)
- **D22: User Record** (ID, Name, Email, Password Hash, Role, Location IDs, Created By, Status)
- **D23: Location Data** (Region ID, Division ID, District ID, School ID)
- **D24: User Update Data** (Modified Fields)
- **D25: Deactivation Data** (User ID, Deactivated At, Deactivated By)

---

## Dashboard & Reporting Data Flow

Flow for generating dashboards and reports.

```
┌──────────────┐
│   User       │
│  (Any Role)  │
└──────┬───────┘
       │
       │ 1. Dashboard Request
       ▼
┌──────────────────────┐
│  DashboardController │
│  - Identify Role     │
│  - Determine Scope   │
└──────┬───────────────┘
       │
       ├─────────────────────────┬──────────────────────┐
       │                         │                      │
       ▼                         ▼                      ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  Teacher     │      │  Coordinator  │      │  CLMD        │
│  Dashboard   │      │  Dashboard   │      │  Dashboard   │
└──────┬───────┘      └──────┬───────┘      └──────┬───────┘
       │                     │                     │
       │ 2. Query Data        │ 3. Query Data       │ 4. Query Data
       │    (Teacher Scope)   │    (Coord. Scope)   │    (All Data)
       ▼                     ▼                     ▼

┌──────────────────────────────────────────────────────────┐
│  Data Aggregation Queries                                 │
│  - Students Count                                         │
│  - Teachers Count                                         │
│  - Assessments Count                                      │
│  - Performance Metrics                                    │
│  - Location-based Filtering                               │
└──────┬─────────────────────────────────────────────────────┘
       │
       ├─────────────────────────┬─────────────────────────┐
       │                         │                         │
       ▼                         ▼                         ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│  Classes &   │      │  Assessments  │      │  Libraries    │
│  Students    │      │  Data Store   │      │  Data Store   │
│  Data Store  │      │              │      │              │
└──────┬───────┘      └──────┬───────┘      └──────┬───────┘
       │                     │                     │
       │ 5. Class Data       │ 6. Assessment Data  │ 7. Material Data
       │    Student Data         Statistics            Count
       │    Count                                        │
       │                                                  │
       ▼                                                  │
┌──────────────────────────────────────────────────────────┐
│  Data Processing & Calculations                           │
│  - Count Aggregations                                    │
│  - Performance Distribution                              │
│  - Trend Analysis (Linear Regression)                    │
│  - Improvement Calculations                              │
│  - Percentage Calculations                               │
└──────┬─────────────────────────────────────────────────────┘
       │
       │ 8. Processed Data
       ▼
┌──────────────────────┐
│  Dashboard View      │
│  - Statistics Cards  │
│  - Charts/Graphs     │
│  - Data Tables       │
│  - Trend Lines       │
└──────┬───────────────┘
       │
       │ 9. Display Data
       ▼
┌──────────────────────┐
│  User Browser         │
│  (Dashboard Display)  │
└──────────────────────┘

EXPORT FLOW:
       │
       │ 10. Export Request
       ▼
┌──────────────────────┐
│  ExportService        │
│  - Filter Data        │
│  - Format CSV         │
│  - Generate File      │
└──────┬───────────────┘
       │
       │ 11. Export Data
       ▼
┌──────────────────────┐
│  CSV File             │
│  (Download)           │
└──────────────────────┘
```

**Data Elements:**
- **D26: Dashboard Query** (Role, Location Scope, Date Range)
- **D27: Aggregated Statistics** (Counts, Percentages, Averages)
- **D28: Assessment Statistics** (Total Assessments, Performance Distribution, Trends)
- **D29: Student Statistics** (Total Students, Unassessed Count)
- **D30: Trend Data** (Data Points, Regression Results, Improvement Percentages)
- **D31: Export Data** (Formatted CSV with all selected data)

---

## Entity Relationship Overview

This diagram shows how data entities relate to each other.

```
┌──────────────┐
│    Users     │
│              │
│ - id         │◄─────────┐
│ - name       │          │
│ - email      │          │
│ - role       │          │
│ - school_id  │          │
│ - division_id│          │
│ - district_id│         │
└──────┬───────┘          │
       │                  │
       │ created_by        │
       │                   │
       ▼                   │
┌──────────────┐          │
│   Classes    │          │
│              │          │
│ - id         │          │
│ - name       │          │
│ - teacher_id │──────────┘
│ - grade_level│
└──────┬───────┘
       │
       │ 1:N
       │
       ▼
┌──────────────┐
│   Students   │
│              │
│ - id         │
│ - first_name │
│ - last_name  │
│ - class_id   │
└──────┬───────┘
       │
       │ 1:N
       │
       ▼
┌──────────────┐
│ Assessments  │
│              │
│ - id         │
│ - student_id │
│ - library_id │
│ - teacher_id │
│ - class_id   │
│ - test_type  │
│ - reading_level
│ - score      │
└──────┬───────┘
       │
       │ N:1
       │
       ▼
┌──────────────┐
│  Libraries   │
│              │
│ - id         │
│ - title      │
│ - grade_level│
│ - test_type  │
│ - passage    │
│ - file_path  │
└──────┬───────┘
       │
       │ 1:N
       │
       ▼
┌──────────────────────┐
│ Assessment Questions │
│                      │
│ - id                 │
│ - library_id         │
│ - question_text      │
│ - option_a           │
│ - option_b           │
│ - option_c           │
│ - option_d           │
│ - correct_answer     │
└──────────────────────┘

LOCATION HIERARCHY:
┌──────────┐
│ Regions  │──┐
│          │  │
│ - id     │  │ 1:N
│ - name   │  │
└──────────┘  │
              │
              ▼
┌──────────┐
│ Divisions│──┐
│          │  │
│ - id     │  │ 1:N
│ - name   │  │
│ - region_id│
└──────────┘  │
              │
              ▼
┌──────────┐
│ Districts│──┐
│          │  │
│ - id     │  │ 1:N
│ - name   │  │
│ - division_id│
└──────────┘  │
              │
              ▼
┌──────────┐
│ Schools  │
│          │
│ - id     │
│ - name   │
│ - district_id│
└──────────┘
```

---

## Data Store Details

### D1: Users Data Store
- User accounts (all roles)
- Authentication credentials
- Role assignments
- Location assignments
- Terms acceptance status
- Account status (active/deactivated)

### D2: Libraries Data Store
- Reading materials
- File metadata
- Passage text
- Grade levels
- Test types
- Active/archived status

### D3: Reading Assessment Questions Data Store
- Questions linked to materials
- Multiple choice options
- Correct answers
- Question order

### D4: Classes Data Store
- Teacher classes
- Grade levels
- Sections
- Archive status

### D5: Students Data Store
- Student information
- Class assignments
- Student IDs

### D6: Assessments Data Store
- Completed assessments
- Reading levels
- Scores
- Performance classifications
- Test types
- Dates

### D7: Activity Logs Data Store
- User actions
- System events
- Timestamps
- IP addresses
- Resource changes

---

## Process Descriptions

### P1: Authentication Process
**Purpose**: Verify user identity and grant access  
**Input**: Email, Password, Terms Acceptance  
**Output**: Session, Dashboard Redirect  
**Data Stores**: Users, Activity Logs

### P2: User Management Process
**Purpose**: Create and manage user accounts  
**Input**: User Data, Role, Location  
**Output**: User Records, Activity Logs  
**Data Stores**: Users, Activity Logs

### P3: Library Management Process
**Purpose**: Manage reading materials and questions  
**Input**: Material Data, Questions, Files  
**Output**: Material Records, Question Records  
**Data Stores**: Libraries, Reading Assessment Questions, File Storage

### P4: Class Management Process
**Purpose**: Manage classes and students  
**Input**: Class Data, Student Data  
**Output**: Class Records, Student Records  
**Data Stores**: Classes, Students

### P5: Assessment Processing
**Purpose**: Conduct and record assessments  
**Input**: Material Selection, Student Selection, Reading Data, Answers  
**Output**: Assessment Records, Scores, Performance Levels  
**Data Stores**: Assessments, Activity Logs

### P6: Dashboard & Reporting
**Purpose**: Aggregate and display data  
**Input**: Query Parameters, Role Scope  
**Output**: Statistics, Charts, Reports, CSV Exports  
**Data Stores**: All Data Stores (Read Access)

---

## Interactive Mermaid Diagrams

The following diagrams use Mermaid syntax and can be rendered in compatible markdown viewers (GitHub, GitLab, VS Code with extensions, etc.).

### Context Diagram (Mermaid)

```mermaid
graph TB
    CLMD[CLMD Coordinator]
    DIV[Division Coordinator]
    DIST[District Coordinator]
    SCH[School Coordinator]
    TCH[Teacher]
    
    subgraph TALAS["TALAS System"]
        AUTH[Authentication Process]
        USER[User Management]
        LIB[Library Management]
        CLASS[Class Management]
        ASSESS[Assessment Process]
        DASH[Dashboard & Reporting]
        LOG[Activity Logging]
    end
    
    subgraph DATA["Data Stores"]
        USERS[(Users)]
        LIBRARIES[(Libraries)]
        CLASSES[(Classes & Students)]
        ASSESSMENTS[(Assessments)]
        ACTIVITY[(Activity Logs)]
    end
    
    CLMD -->|Login| AUTH
    DIV -->|Login| AUTH
    DIST -->|Login| AUTH
    SCH -->|Login| AUTH
    TCH -->|Login| AUTH
    
    AUTH -->|Verify| USERS
    AUTH -->|Create Session| LOG
    LOG -->|Store| ACTIVITY
    
    CLMD -->|Manage Users| USER
    DIV -->|Manage Users| USER
    DIST -->|Manage Users| USER
    SCH -->|Manage Users| USER
    
    USER -->|Create/Update| USERS
    USER -->|Log Action| ACTIVITY
    
    CLMD -->|Manage Library| LIB
    LIB -->|Store| LIBRARIES
    LIB -->|Log Action| ACTIVITY
    
    TCH -->|Manage Classes| CLASS
    CLASS -->|Store| CLASSES
    CLASS -->|Log Action| ACTIVITY
    
    TCH -->|Conduct Assessment| ASSESS
    ASSESS -->|Read| LIBRARIES
    ASSESS -->|Read| CLASSES
    ASSESS -->|Store| ASSESSMENTS
    ASSESS -->|Log| ACTIVITY
    
    CLMD -->|View Reports| DASH
    DIV -->|View Reports| DASH
    DIST -->|View Reports| DASH
    SCH -->|View Reports| DASH
    TCH -->|View Reports| DASH
    
    DASH -->|Query| USERS
    DASH -->|Query| LIBRARIES
    DASH -->|Query| CLASSES
    DASH -->|Query| ASSESSMENTS
```

### Assessment Process Flow (Mermaid)

```mermaid
flowchart TD
    START([Teacher Starts Assessment]) --> SELECT[Select Material]
    SELECT --> MAT[Query Libraries]
    MAT -->|Material List| CHOOSE[Choose Material]
    CHOOSE --> CLASS[Select Class]
    CLASS --> STU[Select Students]
    STU --> CHECK{Check Eligibility}
    
    CHECK -->|Not Eligible| ERROR[Student Already Assessed]
    CHECK -->|Eligible| INIT[Initialize Assessment]
    
    INIT --> PHASE1[STEP 1: Reading Phase]
    PHASE1 -->|Student Reads| MONITOR[Monitor Progress]
    MONITOR -->|Complete| PHASE2[STEP 2: Reading Level Eval]
    
    PHASE2 --> LEVEL{Reading Level?}
    
    LEVEL -->|Word/Phrase/Sentence| END1[End Assessment]
    LEVEL -->|Paragraph Level| PHASE3[STEP 3: Questions]
    
    PHASE3 --> LOAD[Load Questions]
    LOAD --> ANSWER[Record Answers]
    ANSWER --> SCORE[STEP 4: Calculate Score]
    
    SCORE --> CALC{Calculate Performance}
    CALC -->|8+| INDEP[Independent Level]
    CALC -->|5-7| INST[Instructional Level]
    CALC -->|0-4| FRUST[Frustration Level]
    
    INDEP --> SAVE[Save Assessment]
    INST --> SAVE
    FRUST --> SAVE
    END1 --> SAVE
    
    SAVE --> STORE[(Assessments Store)]
    SAVE --> DISPLAY[Display Results]
    SAVE --> LOG[(Activity Logs)]
    
    DISPLAY --> END([End])
    ERROR --> CHOOSE
```

### User Creation Flow (Mermaid)

```mermaid
flowchart TD
    START([Coordinator Creates User]) --> FORM[Fill User Form]
    FORM --> VALIDATE{Validate}
    
    VALIDATE -->|Invalid| ERROR[Show Errors]
    VALIDATE -->|Valid| CHECKEMAIL{Email Exists?}
    
    CHECKEMAIL -->|Yes| ERROR2[Email Already Exists]
    CHECKEMAIL -->|No| CHECKROLE{Role Valid?}
    
    CHECKROLE -->|Invalid| ERROR3[Invalid Role]
    CHECKROLE -->|Valid| CHECKLOC{Location Valid?}
    
    CHECKLOC -->|Invalid| ERROR4[Invalid Location]
    CHECKLOC -->|Valid| HASH[Hash Password]
    
    HASH --> CREATE[Create User Record]
    CREATE --> SET[Set created_by]
    CREATE --> LOGACT[Log Activity]
    
    LOGACT --> SUCCESS[User Created]
    SUCCESS --> END([End])
    
    ERROR --> FORM
    ERROR2 --> FORM
    ERROR3 --> FORM
    ERROR4 --> FORM
```

### Library Management Flow (Mermaid)

```mermaid
flowchart TD
    START([CLMD Creates Material]) --> FORM[Fill Material Form]
    FORM --> VALIDATE{Validate}
    
    VALIDATE -->|Invalid| ERROR[Show Errors]
    VALIDATE -->|Valid| FILE{File Upload?}
    
    FILE -->|Yes| CHECKFILE{File Valid?}
    FILE -->|No| SAVEMAT[Save Material]
    
    CHECKFILE -->|Invalid Size/Type| ERROR2[File Error]
    CHECKFILE -->|Valid| STORE[Store File]
    
    STORE --> SAVEMAT
    SAVEMAT --> MATID[Get Material ID]
    
    MATID --> ADDQ[Add Questions]
    ADDQ --> QFORM[Question Form]
    QFORM --> VALIDQ{Validate Question}
    
    VALIDQ -->|Invalid| QERROR[Question Error]
    VALIDQ -->|Valid| SAVEQ{Min Questions?}
    
    SAVEQ -->|No| ADDQ
    SAVEQ -->|Yes| COMPLETE[Material Complete]
    
    COMPLETE --> ARCHIVE{Material Status}
    ARCHIVE -->|Archive| ARCH[Set Archived]
    ARCHIVE -->|Activate| ACT[Set Active]
    ARCHIVE -->|Deactivate| DEACT[Set Inactive]
    
    ARCH --> LOG[Log Activity]
    ACT --> LOG
    DEACT --> LOG
    LOG --> END([End])
    
    ERROR --> FORM
    ERROR2 --> FORM
    QERROR --> QFORM
```

### Dashboard Data Aggregation (Mermaid)

```mermaid
graph LR
    USER[User Requests Dashboard] --> ROLE{Identify Role}
    
    ROLE -->|Teacher| TSCOPE[Teacher Scope]
    ROLE -->|School Coord| SSCOPE[School Scope]
    ROLE -->|District Coord| DSCOPE[District Scope]
    ROLE -->|Division Coord| DIVSCOPE[Division Scope]
    ROLE -->|CLMD| ALLSCOPE[All Data]
    
    TSCOPE --> TQUERY[Query Teacher Data]
    SSCOPE --> SQUERY[Query School Data]
    DSCOPE --> DQUERY[Query District Data]
    DIVSCOPE --> DIVQUERY[Query Division Data]
    ALLSCOPE --> AQUERY[Query All Data]
    
    TQUERY --> AGG[Data Aggregation]
    SQUERY --> AGG
    DQUERY --> AGG
    DIVQUERY --> AGG
    AQUERY --> AGG
    
    AGG --> STATS[Calculate Statistics]
    STATS --> TREND[Calculate Trends]
    TREND --> PERF[Performance Analysis]
    
    PERF --> CARDS[Statistics Cards]
    PERF --> CHARTS[Charts & Graphs]
    PERF --> TABLES[Data Tables]
    
    CARDS --> DISPLAY[Dashboard Display]
    CHARTS --> DISPLAY
    TABLES --> DISPLAY
```

### Entity Relationship Diagram (Mermaid)

```mermaid
erDiagram
    USERS ||--o{ USERS : "created_by"
    USERS ||--o{ CLASS_ROOMS : "teaches"
    USERS ||--o{ LIBRARIES : "uploads"
    USERS ||--o{ READING_ASSESSMENTS : "conducts"
    
    CLASS_ROOMS ||--o{ STUDENTS : "contains"
    CLASS_ROOMS ||--o{ READING_ASSESSMENTS : "has"
    
    STUDENTS ||--o{ READING_ASSESSMENTS : "takes"
    
    LIBRARIES ||--o{ READING_ASSESSMENT_QUESTIONS : "has"
    LIBRARIES ||--o{ READING_ASSESSMENTS : "used_in"
    
    READING_ASSESSMENTS }o--|| LIBRARIES : "uses"
    READING_ASSESSMENTS }o--|| STUDENTS : "for"
    READING_ASSESSMENTS }o--|| CLASS_ROOMS : "in"
    READING_ASSESSMENTS }o--|| USERS : "by"
    
    REGIONS ||--o{ DIVISIONS : "contains"
    DIVISIONS ||--o{ DISTRICTS : "contains"
    DISTRICTS ||--o{ SCHOOLS : "contains"
    SCHOOLS ||--o{ USERS : "has"
    DIVISIONS ||--o{ USERS : "has"
    DISTRICTS ||--o{ USERS : "has"
    
    USERS {
        int id PK
        string name
        string email UK
        string role
        int school_id FK
        int division_id FK
        int district_id FK
        int created_by FK
        datetime terms_accepted_at
        datetime deactivated_at
    }
    
    CLASS_ROOMS {
        int id PK
        string name
        int grade_level
        int teacher_id FK
        datetime archived_at
    }
    
    STUDENTS {
        int id PK
        string first_name
        string last_name
        int class_room_id FK
    }
    
    LIBRARIES {
        int id PK
        string title
        text reading_passage
        int grade_level
        string test_type
        string file_path
        int uploaded_by FK
        boolean is_active
        datetime archived_at
    }
    
    READING_ASSESSMENT_QUESTIONS {
        int id PK
        int library_id FK
        text question_text
        string option_a
        string option_b
        string option_c
        string option_d
        string correct_answer
    }
    
    READING_ASSESSMENTS {
        int id PK
        int library_id FK
        int student_id FK
        int class_room_id FK
        int teacher_id FK
        string test_type
        string reading_level
        int score
        int max_score
        decimal percentage
        string level
        date assessment_date
    }
    
    REGIONS {
        int id PK
        string name
    }
    
    DIVISIONS {
        int id PK
        string name
        int region_id FK
    }
    
    DISTRICTS {
        int id PK
        string name
        int division_id FK
    }
    
    SCHOOLS {
        int id PK
        string name
        int district_id FK
    }
```

---

**End of Data Flow Diagrams**

*These diagrams document the data flow and processes within the TALAS Reading Assessment System. The Mermaid diagrams can be rendered in compatible markdown viewers for interactive visualization.*

