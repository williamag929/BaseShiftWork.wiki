
---

### 7. Mobile Development Guide

**Source:** ShiftWork.Mobile/README.md, MOBILE_FEATURES_SUMMARY.md, MOBILE_AGENT.md

**Content:**
```markdown
# Mobile Development Guide

## Prerequisites
- Node.js 18+
- Expo CLI
- iOS Simulator (macOS) or Android Studio

## Environment Setup

Copy .env.example to .env and configure:
- EXPO_PUBLIC_API_URL
- EXPO_PUBLIC_FIREBASE_* variables
- EXPO_PUBLIC_AWS_* variables

## Running the Mobile App

PowerShell:
```powershell
cd ShiftWork.Mobile
npm install --legacy-peer-deps
cp .env.example .env
# Edit .env with your configuration
npm start


***



**Run on specific platform:**

iOS: npm run ios
Android: npm run android

**Project Structure**

app/ - Expo Router pages
services/ - API and business logic
components/ - Reusable UI components
stores/ - Zustand state management
utils/ - Helper functions

**Completed Features**

Clock In/Out with photo capture
Weekly schedule view
Dashboard with stats
Time off requests
Push notifications
Biometric authentication
Profile management