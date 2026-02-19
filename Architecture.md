# Architecture Overview

## System Components

### Backend API (ShiftWork.Api)
- ASP.NET Core Web API
- Entity Framework Core with SQL Server
- Firebase JWT authentication
- AWS S3 for photo storage

### Web Frontend (ShiftWork.Angular)
- Angular framework
- Kiosk and dashboard features
- PWA capabilities
- Wake Lock API for kiosk mode

### Mobile App (ShiftWork.Mobile)
- React Native with Expo SDK 50
- File-based routing (Expo Router)
- Zustand state management
- Push notifications

### MCP Server (python_client)
- HTTP MCP server
- Agent-callable tools
- Health checks and schedule retrieval

## Data Model
- Company & CompanyUser
- Person (employees)
- Role, Area, Location
- Schedule & ScheduleShift
- TaskShift
- ShiftEvent (clock events)
- KioskQuestion & KioskAnswer
- TimeOffRequest & PTOLedger