
# AccessPulse – AI Service Contract

## 1. Project Information

Project: AccessPulse
AI Language: Python
Framework: FastAPI
Responsibility: Accessibility barrier detection using image analysis.

## 2. AI Service Configuration

Local Base URL:
http://localhost:8000

API Version:
v1

Endpoint:
POST /api/v1/analyze

The AI service must run independently from the Java backend.

## 3. Input Requirements

Content-Type: multipart/form-data

Required fields:
- image: Uploaded image file
- facilityType: Type of accessibility facility

Supported facility types:
- RAMP
- LIFT
- ENTRANCE
- RESTROOM
- PATHWAY
- OTHER

Supported image formats:
- JPG
- JPEG
- PNG

## 4. AI Detection Requirements

The AI service should identify visible accessibility barriers, such as:

- Blocked wheelchair ramps
- Obstructed pathways
- Stair-only entrances
- Visible lift-related warning signs
- Other visible accessibility obstacles

The AI must distinguish between:
- Barrier detected
- No visible barrier detected
- Uncertain detection

Important:
AI must not claim that a lift is operational or non-operational based only on an ordinary photograph.

## 5. Expected JSON Response

Example response:

{
  "success": true,
  "detected": true,
  "barrierType": "BLOCKED_RAMP",
  "confidence": 0.94,
  "description": "The wheelchair ramp appears obstructed."
}

For no visible barrier:

{
  "success": true,
  "detected": false,
  "barrierType": "NONE",
  "confidence": 0.89,
  "description": "No visible accessibility barrier was detected."
}

For uncertain detection:

{
  "success": true,
  "detected": null,
  "barrierType": "UNCERTAIN",
  "confidence": 0.42,
  "description": "The image does not provide sufficient evidence for reliable classification."
}

## 6. Error Response

{
  "success": false,
  "detected": null,
  "barrierType": "ERROR",
  "confidence": 0.0,
  "description": "Unable to analyse the uploaded image."
}

## 7. AI Development Requirements

The AI team member must:

1. Select a suitable pretrained computer vision model.
2. Prepare the image preprocessing pipeline.
3. Implement barrier classification.
4. Return confidence scores.
5. Handle unsupported or invalid images.
6. Test with multiple sample images.
7. Document model limitations and accuracy.

## 8. Integration Rules

1. Use the exact endpoint defined in this document.
2. Maintain the agreed JSON field names.
3. Return confidence as a number between 0 and 1.
4. Do not access the PostgreSQL database directly.
5. The Java backend will communicate with the AI service.
6. The AI service must remain independently executable.

## 9. Required Deliverables

- Python source code.
- FastAPI application.
- requirements.txt.
- Model setup instructions.
- Sample test images.
- API testing results.
- Detection performance evaluation.

## 10. Development Status

Initial AI Contract – Version 1.0
