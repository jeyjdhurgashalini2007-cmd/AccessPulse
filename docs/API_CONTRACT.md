
# AccessPulse – API Contract

## 1. Project Information
Project: AccessPulse
API Version: v1
Backend: Java Spring Boot
Frontend: React.js
AI Service: Python FastAPI

## 2. Base URLs

Frontend: http://localhost:5173
Backend: http://localhost:8080
AI Service: http://localhost:8000

All frontend requests must go through the Spring Boot backend.

The frontend must NOT communicate directly with the database or AI service.

## 3. Backend API Endpoints

Base path: /api/v1

### Authentication
POST /auth/register
POST /auth/login

### Places
GET /places
GET /places/{id}

### Accessibility Reports
POST /reports
GET /reports
GET /reports/{id}
GET /places/{id}/reports

### Community Verification
POST /reports/{id}/verifications

### AI Analysis
POST /ai/analyze

## 4. Accessibility Report Submission

Endpoint: POST /reports

Content-Type: multipart/form-data

Fields:
- placeId: Long
- facilityType: String
- reportedStatus: String
- description: String
- image: File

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

## 5. Standard API Response

Successful responses should use a consistent JSON structure.

{
  "success": true,
  "message": "Report submitted successfully",
  "data": {}
}

Error responses:

{
  "success": false,
  "message": "Invalid request",
  "data": null
}

## 6. AI Integration

Spring Boot communicates with the Python AI service.

AI endpoint:
POST http://localhost:8000/api/v1/analyze

The backend sends the uploaded image and relevant facility information.

The AI service returns structured JSON containing:
- Detection result
- Barrier type
- Confidence score
- Description

## 7. Important Rules

1. All API paths must follow /api/v1.
2. JSON field names must use camelCase.
3. Dates and timestamps must use ISO 8601 format.
4. All modules must follow the agreed request and response formats.
5. Changes to this contract must be discussed before implementation.

## 8. Development Status

Initial API contract – Version 1.0

