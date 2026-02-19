### 8. Agent & MCP Guide

**Source:** AGENT.md, GITHUB_MCP_GUIDE.md, python_client/MCP_SERVER.md

**Content:**
```markdown
# Agent & MCP Integration Guide

## Overview

ShiftWork provides comprehensive agent support through:
- Detailed agent documentation
- Python MCP server
- GitHub MCP integration
- Agent task recipes

## MCP Server Setup

From python_client directory:
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python http_mcp_server.py --mode http --port 8080
```

## Available MCP Tools
- GET /health - Health check
- GET /ping - Ping endpoint
- GET /api/tools - List available tools
- POST /api/tools/execute - Execute a tool
- GET /api/employees/{company_id}/{person_id}/schedules

## Agent Task Recipes

### Clock In
### Find Upcoming Shifts
GET /api/companies/{companyId}/schedules/search?personId={id}&startDate={ISO}&endDate={ISO}

### Verify PIN
POST /api/auth/verify-pin
```json
{
  "personId": 42,
  "pin": "1234"
}
```
```

---
