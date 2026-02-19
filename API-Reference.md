# API Reference

## Authentication Endpoints
- GET /api/auth/user/{email}
- POST /api/auth/verify-pin

## Schedule Endpoints
- GET /api/companies/{companyId}/schedules
- POST /api/companies/{companyId}/schedules
- PUT /api/companies/{companyId}/schedules/{scheduleId}
- DELETE /api/companies/{companyId}/schedules/{scheduleId}
- GET /api/companies/{companyId}/schedules/search

## Shift Event Endpoints (Clock Actions)
- GET /api/companies/{companyId}/shiftevents
- POST /api/companies/{companyId}/shiftevents
- GET /api/companies/{companyId}/shiftevents/person/{personId}

## Time-Off Endpoints
- GET /api/companies/{companyId}/timeoff-requests
- POST /api/companies/{companyId}/timeoff-requests
- PATCH /api/companies/{companyId}/timeoff-requests/{requestId}/approve

## PTO Balance Endpoints
- GET /api/companies/{companyId}/pto/balance/{personId}
- PUT /api/companies/{companyId}/pto/config/{personId}

## Kiosk Endpoints
- GET /api/kiosk/{companyId}/questions
- POST /api/kiosk/answers

## Webhook Endpoints (Automatic)
- Automatic webhooks on employee.created, employee.updated
- Automatic webhooks on location.created, location.updated


**Source:** AGENT.md (Local Development section), README.md (Backend section)

**Content:**
```markdown
# Backend Development Guide

## Prerequisites
- .NET 8 SDK
- SQL Server or PostgreSQL
- AWS account (for S3)
- Firebase project

## Environment Setup

Required environment variables:
- DB_CONNECTION_STRING
- FIREBASE_PROJECT_ID
- FIREBASE_AUTH_DOMAIN
- FIREBASE_API_KEY
- WEBHOOK_URL (optional)
- WEBHOOK_SECRET_KEY (optional)

## Running the API

PowerShell:
```powershell
cd ShiftWork.Api
$env:DB_CONNECTION_STRING = "Server=localhost;Database=ShiftWork;..."
$env:FIREBASE_PROJECT_ID = "your-project"
$env:FIREBASE_AUTH_DOMAIN = "your-project.firebaseapp.com"
$env:FIREBASE_API_KEY = "your-firebase-web-api-key"
dotnet restore
dotnet build
dotnet run
```

## Project Structure
- Controllers/ - API controllers
- Services/ - Business logic
- Models/ - Domain entities
- DTOs/ - Data transfer objects
- Data/ - DbContext and EF Core
- Migrations/ - Database migrations
- Helpers/ - AutoMapper profiles

## Testing
- Use ShiftWork.Api/ShiftWork.Api.http for REST testing
- Swagger UI available at /swagger endpoint
```
