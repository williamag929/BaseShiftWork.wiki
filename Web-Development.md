### 6. Web Frontend Development Guide

**Source:** ShiftWork.Angular/README.md, AGENT.md

**Content:**
```markdown
# Web Frontend Development Guide

## Prerequisites
- Node.js 18+
- npm

## Environment Setup

Required environment variables:
- API_URL
- FIREBASE_API_KEY
- FIREBASE_AUTH_DOMAIN
- FIREBASE_PROJECT_ID
- FIREBASE_STORAGE_BUCKET
- FIREBASE_MESSAGING_SENDER_ID
- FIREBASE_APP_ID

## Running the Angular App

PowerShell:
```powershell
cd ShiftWork.Angular
$env:API_URL = "https://localhost:5001"
$env:FIREBASE_API_KEY = "your-firebase-web-api-key"
# ... other Firebase env vars
npm install
npm run start
```

## HTTPS for Development

For camera and Wake Lock features:
```powershell
ng serve --ssl true --ssl-key ".\ssl\localhost.key" --ssl-cert ".\ssl\localhost.crt"
```

## Project Structure
- src/app/core/ - Core services, guards, interceptors
- src/app/features/ - Feature modules
- src/app/shared/ - Shared components
- src/app/store/ - State management (NgRx)

## Key Features
- Kiosk mode with Wake Lock
- PWA support
- Camera integration
- Location tracking
```

---
