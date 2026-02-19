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