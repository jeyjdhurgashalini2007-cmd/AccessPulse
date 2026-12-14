
# AccessPulse – Database Contract

## 1. Database Information

Project: AccessPulse
Database: PostgreSQL

Database development is handled by the database team member.

All database tables must follow the requirements defined below.

## 2. Required Tables

### A. users

Stores registered user information.

Required columns:
- id – Primary key
- full_name
- email – Unique
- password_hash
- created_at
- updated_at

### B. places

Stores public place information.

Required columns:
- id – Primary key
- place_name
- address
- latitude
- longitude
- place_type
- created_at
- updated_at

Place types may include:
- HOSPITAL
- COLLEGE
- SHOPPING_MALL
- RAILWAY_STATION
- BUS_STATION
- GOVERNMENT_OFFICE
- OTHER

### C. accessibility_reports

Stores accessibility issues reported by users.

Required columns:
- id – Primary key
- user_id – Foreign key referencing users
- place_id – Foreign key referencing places
- facility_type
- reported_status
- description
- verification_status
- created_at
- updated_at

Facility types:
- RAMP
- LIFT
- ENTRANCE
- RESTROOM
- PATHWAY
- OTHER

Reported statuses:
- AVAILABLE
- BLOCKED
- NOT_WORKING
- UNKNOWN

Verification statuses:
- PENDING
- VERIFIED
- DISPUTED

### D. images

Stores image information associated with accessibility reports.

Required columns:
- id – Primary key
- report_id – Foreign key referencing accessibility_reports
- image_url
- uploaded_at

Images should be stored using cloud storage. The database should store their URLs, not image binary data.

### E. verification_records

Stores community verification activities.

Required columns:
- id – Primary key
- report_id – Foreign key referencing accessibility_reports
- user_id – Foreign key referencing users
- verification_result
- comments
- created_at

Verification results:
- CONFIRMED
- DISPUTED

A user must not verify their own report.

### F. ai_analyses

Stores AI analysis results for uploaded images.

Required columns:
- id – Primary key
- report_id – Foreign key referencing accessibility_reports
- barrier_detected – Boolean
- barrier_type
- confidence_score
- description
- analyzed_at

## 3. Relationships

- One user can submit multiple accessibility reports.
- One place can have multiple accessibility reports.
- One accessibility report can contain multiple images.
- One accessibility report can have multiple verification records.
- One accessibility report can have multiple AI analysis records.

## 4. Database Rules

1. Use BIGINT auto-generated primary keys for IDs.
2. Use foreign keys to maintain referential integrity.
3. Email addresses must be unique.
4. Required fields must not accept NULL.
5. Use TIMESTAMP WITH TIME ZONE for timestamps.
6. Store passwords only as secure password hashes.
7. Use appropriate indexes for frequently searched columns.
8. Use migrations to manage schema changes.
9. Store coordinates using suitable numeric types.
10. Use snake_case for database column names.

## 5. Required Deliverables

The database team member must provide:

- PostgreSQL database schema.
- SQL migration files.
- Foreign key relationships.
- Sample/seed data.
- Database setup instructions.
- Confirmation that all tables and relationships work.

## 6. API Compatibility

Database field names must map consistently to the API contract.

API JSON uses camelCase.

Database columns use snake_case.

The backend team will implement the Java entities and repositories according to the agreed schema.

## 7. Development Status

Initial Database Contract – Version 1.0
