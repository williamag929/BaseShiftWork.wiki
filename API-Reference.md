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