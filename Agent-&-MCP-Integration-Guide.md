
---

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