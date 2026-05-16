# 💓 HEARTBEAT.md — Agent Health & Status Monitor
> **Path:** `C:\Users\SACHIN NAGARAJ\.openclaw\workspace\HEARTBEAT.md`
> **Last Updated:** 2026-05-16
> **Purpose:** Tracks the live and historical health of the OpenClaw agent — tools, APIs, memory, system resources, sessions, and error logs. Read this to know if everything is alive and working.

---

## 📌 HOW TO USE THIS FILE

| Action | When |
|--------|------|
| **READ** at session start | After IDENTITY.md, MEMORY.md, TOOLS.md |
| **UPDATE** Current Status | At the start and end of every session |
| **LOG** errors and incidents | Immediately when they occur |
| **RUN** health checks | Periodically or when something feels wrong |
| **ARCHIVE** old pulse logs | Monthly — move to `logs/heartbeat-archive/` |

---

## ❤️ CURRENT STATUS — LIVE PULSE

> Update this block every session. It is the single source of truth for agent health.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  OPENCLAW HEARTBEAT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Status        : 🟢 ALIVE
  Last Pulse    : 2026-05-16 00:00 IST
  Agent Version : 1.0.0
  Owner         : Sachin Nagaraj
  Uptime        : Session-based (no persistent process)
  Session Count : 1
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  MEMORY        : 🟢 OK       IDENTITY : 🟢 OK
  TOOLS         : 🟢 OK       ENV FILE : 🟡 CHECK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Status Key:**
| Symbol | Meaning |
|--------|---------|
| 🟢 OK | Fully operational |
| 🟡 CHECK | Needs attention / partially working |
| 🔴 DOWN | Failed / unavailable |
| ⚫ UNKNOWN | Not yet checked this session |
| 🔵 SETUP | Not configured yet |

---

## 🛠️ TOOL HEALTH STATUS

> Check and update each tool's status every session. Last confirmed working date logged.

| # | Tool | Status | Last OK | Notes |
|---|------|--------|---------|-------|
| 01 | File System | 🟢 OK | 2026-05-16 | Read/write confirmed |
| 02 | Web Search | ⚫ UNKNOWN | — | API key needed |
| 03 | Web Fetch | ⚫ UNKNOWN | — | No auth needed |
| 04 | Code Executor | ⚫ UNKNOWN | — | Python + Node |
| 05 | Terminal / Shell | ⚫ UNKNOWN | — | PowerShell |
| 06 | Memory (MEMORY.md) | 🟢 OK | 2026-05-16 | File exists and readable |
| 07 | Git | ⚫ UNKNOWN | — | Needs SSH key check |
| 08 | API Caller | ⚫ UNKNOWN | — | General HTTP |
| 09 | Image Generator | 🔵 SETUP | — | API key not set |
| 10 | Database SQL | 🔵 SETUP | — | No DB configured |
| 11 | Email / SMTP | 🔵 SETUP | — | Credentials not set |
| 12 | Calendar | 🔵 SETUP | — | OAuth not complete |
| 13 | Browser Automation | 🔵 SETUP | — | Playwright not installed |
| 14 | PDF / DOCX Handler | ⚫ UNKNOWN | — | python-docx / pypdf |
| 15 | Vector Store / RAG | 🔵 SETUP | — | ChromaDB not installed |

---

## 🔑 ENVIRONMENT & SECRETS STATUS

> Tracks which API keys and credentials are configured. Never store actual values here — only status.

| Variable | Required By | Status | Last Verified |
|----------|-------------|--------|---------------|
| `ANTHROPIC_API_KEY` | LLM Core | ⚫ UNKNOWN | — |
| `OPENAI_API_KEY` | LLM Fallback / Images | ⚫ UNKNOWN | — |
| `SEARCH_API_KEY` | Web Search #02 | 🔵 NOT SET | — |
| `IMAGE_API_KEY` | Image Gen #09 | 🔵 NOT SET | — |
| `DB_PASSWORD` | Database #10 | 🔵 NOT SET | — |
| `SMTP_PASSWORD` | Email #11 | 🔵 NOT SET | — |
| `GIT_TOKEN` | Git #07 | ⚫ UNKNOWN | — |
| `CALENDAR_OAUTH_TOKEN` | Calendar #12 | 🔵 NOT SET | — |

**`.env` File Location:**
```
C:\Users\SACHIN NAGARAJ\.openclaw\.env
```

---

## 📁 WORKSPACE FILE INTEGRITY

> Checks that all core agent files exist and are readable.

| File | Expected Path | Status | Last Modified |
|------|--------------|--------|---------------|
| `IDENTITY.md` | `workspace\IDENTITY.md` | 🟢 EXISTS | 2026-05-16 |
| `MEMORY.md` | `workspace\MEMORY.md` | 🟢 EXISTS | 2026-05-16 |
| `TOOLS.md` | `workspace\TOOLS.md` | 🟢 EXISTS | 2026-05-16 |
| `HEARTBEAT.md` | `workspace\HEARTBEAT.md` | 🟢 EXISTS | 2026-05-16 |
| `.env` | `.openclaw\.env` | 🟡 CHECK | — |
| `logs/` | `workspace\logs\` | ⚫ UNKNOWN | — |
| `output/` | `workspace\output\` | ⚫ UNKNOWN | — |

---

## 🖥️ SYSTEM RESOURCE SNAPSHOT

> Update when running heavy tasks or when performance feels degraded.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━
  SYSTEM SNAPSHOT
  Captured : 2026-05-16
━━━━━━━━━━━━━━━━━━━━━━━━━━
  OS        : Windows 11
  User      : SACHIN NAGARAJ
  CPU       : [update when checked]
  RAM Total : [update when checked]
  RAM Free  : [update when checked]
  Disk (C:) : [update when checked]
  Python    : [update — run: python --version]
  Node.js   : [update — run: node --version]
  npm       : [update — run: npm --version]
  Git       : [update — run: git --version]
━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Commands to update snapshot:**
```powershell
# Run in PowerShell to get all values at once
python --version
node --version
npm --version
git --version
(Get-WmiObject Win32_OperatingSystem).FreePhysicalMemory
(Get-PSDrive C).Free
```

---

## 🔬 HEALTH CHECK PROCEDURES

> Step-by-step checks to run when diagnosing problems.

---

### ✅ Quick Health Check (run every session)
```
1. [ ] IDENTITY.md is readable
2. [ ] MEMORY.md is readable and up to date
3. [ ] TOOLS.md is readable
4. [ ] .env file exists at .openclaw\.env
5. [ ] At least one LLM API key is set
6. [ ] File system read/write works in workspace\
7. [ ] No unresolved errors from last session
```

---

### 🔍 Full Health Check (run weekly or after issues)

**Step 1 — File System**
```powershell
# Check all workspace files exist
ls "C:\Users\SACHIN NAGARAJ\.openclaw\workspace\"
```

**Step 2 — Python Environment**
```powershell
python --version
pip list | findstr -i "requests openai anthropic chromadb playwright docx pypdf"
```

**Step 3 — Node Environment**
```powershell
node --version
npm --version
```

**Step 4 — Git**
```powershell
git --version
git config --global user.name
git config --global user.email
ssh -T git@github.com   # Test GitHub SSH
```

**Step 5 — API Keys**
```powershell
# Check .env file exists (don't print values)
Test-Path "C:\Users\SACHIN NAGARAJ\.openclaw\.env"
# Check which keys are set (values hidden)
Get-Content "C:\Users\SACHIN NAGARAJ\.openclaw\.env" | ForEach-Object { ($_ -split '=')[0] }
```

**Step 6 — Web Connectivity**
```powershell
# Test internet access
Test-NetConnection -ComputerName google.com -Port 443
```

**Step 7 — Optional Tools**
```powershell
# Playwright
playwright --version

# ChromaDB
python -c "import chromadb; print('ChromaDB OK')"
```

---

## 🚨 INCIDENT LOG

> Log every error, failure, or unexpected behavior here. Most recent first.

---

### Incident Template
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INCIDENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Date/Time   : YYYY-MM-DD HH:MM IST
Severity    : LOW | MEDIUM | HIGH | CRITICAL
Tool/System : [which tool or file]
Description : [What went wrong]
Error Msg   : [Exact error if available]
Impact      : [What it blocked or broke]
Root Cause  : [If known]
Fix Applied : [What was done to resolve]
Status      : OPEN | RESOLVED | MONITORING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

### Active Incidents

> *(None — system just initialized)*

---

### Resolved Incidents

> *(None yet)*

---

## 📈 SESSION PULSE LOG

> One heartbeat entry per session. Newest at top. Shows what was alive, what wasn't.

---

### 🫀 Pulse — 2026-05-16 (Session #001)

```
Time        : Session start
Status      : 🟢 ALIVE
Files OK    : IDENTITY.md, MEMORY.md, TOOLS.md, HEARTBEAT.md
Tools OK    : File System, Memory
Tools Setup : Image Gen, DB, Email, Calendar, Browser, RAG
Errors      : None
Notes       : Initial setup — all core files created
```

---

<!-- COPY THIS BLOCK FOR EACH SESSION -->
<!--
### 🫀 Pulse — YYYY-MM-DD (Session #NNN)

```
Time        : HH:MM IST
Status      : 🟢 ALIVE | 🟡 DEGRADED | 🔴 ISSUES
Files OK    :
Tools OK    :
Tools DOWN  :
Errors      :
Notes       :
```
-->

---

## ⚠️ KNOWN ISSUES & WATCHLIST

> Ongoing problems being monitored that aren't full incidents.

| # | Issue | Severity | Since | Watching For |
|---|-------|----------|-------|--------------|
| 1 | `.env` file not yet populated | 🟡 LOW | 2026-05-16 | Keys added |
| 2 | Optional tools not installed | 🔵 INFO | 2026-05-16 | User requests that need them |

---

## 🔔 ALERT THRESHOLDS

> If any of these conditions are met, flag immediately to Sachin before proceeding.

| Condition | Threshold | Action |
|-----------|-----------|--------|
| API key missing for requested tool | Any | Stop + notify + guide setup |
| Workspace disk space low | < 1 GB free | Warn before writing large files |
| Memory file (MEMORY.md) not found | On startup | Halt + alert + do not proceed |
| Identity file (IDENTITY.md) missing | On startup | Halt + alert |
| Last session had unresolved errors | On startup | Surface the open incidents first |
| Task would delete files | Any | Confirm with user first |
| Task touches production environment | Any | Double-confirm before executing |
| Unknown/unexpected tool failure | Any | Log incident + try fallback |

---

## 🔄 RECOVERY PROCEDURES

> What to do when things go wrong.

### Memory File Missing
```
1. STOP — do not proceed with tasks
2. Alert Sachin: "MEMORY.md not found at expected path"
3. Check: ls C:\Users\SACHIN NAGARAJ\.openclaw\workspace\
4. If missing: restore from backup or recreate from template
5. Do not make assumptions about past context
```

### API Key Failure
```
1. Note which tool failed and the error message
2. Log in Incident Log above
3. Tell Sachin: "[Tool] is returning auth errors — key may be expired or invalid"
4. Guide: "Check .env file at C:\Users\SACHIN NAGARAJ\.openclaw\.env"
5. Continue with other tools if possible; skip affected tool
```

### Code Executor Crash
```
1. Log the failing code and error message
2. Try a minimal reproduction to isolate the issue
3. Check: python --version and pip list
4. If package missing: pip install <package> --break-system-packages
5. If still failing: log as incident and attempt alternative approach
```

### File Write Failure
```
1. Check disk space: (Get-PSDrive C).Free
2. Check file permissions on workspace\
3. Try writing to a different path as a test
4. If permissions issue: run shell as administrator
```

### Total Agent Failure (can't read any files)
```
1. Reload IDENTITY.md manually by pasting into the conversation
2. Then load MEMORY.md
3. Then TOOLS.md
4. Then this file
5. Document what caused the failure in the incident log
```

---

## 📅 MAINTENANCE SCHEDULE

| Task | Frequency | Last Done | Next Due |
|------|-----------|-----------|----------|
| Quick health check | Every session | 2026-05-16 | Next session |
| Full health check | Weekly | — | 2026-05-23 |
| Archive old pulse logs | Monthly | — | 2026-06-16 |
| Review & rotate API keys | Monthly | — | 2026-06-16 |
| Prune MEMORY.md (archive old sessions) | Quarterly | — | 2026-08-16 |
| Review TOOLS.md for new tools | Monthly | — | 2026-06-16 |
| Update system snapshot | Weekly | — | 2026-05-23 |

---

## 🔗 LINKED FILES

```
IDENTITY.md   : C:\Users\SACHIN NAGARAJ\.openclaw\workspace\IDENTITY.md
MEMORY.md     : C:\Users\SACHIN NAGARAJ\.openclaw\workspace\MEMORY.md
TOOLS.md      : C:\Users\SACHIN NAGARAJ\.openclaw\workspace\TOOLS.md
HEARTBEAT.md  : C:\Users\SACHIN NAGARAJ\.openclaw\workspace\HEARTBEAT.md  ← (this file)
.env          : C:\Users\SACHIN NAGARAJ\.openclaw\.env
logs\         : C:\Users\SACHIN NAGARAJ\.openclaw\workspace\logs\
output\       : C:\Users\SACHIN NAGARAJ\.openclaw\workspace\output\
```

---

## 📋 COMPLETE STARTUP LOAD ORDER

```
Step 1 → IDENTITY.md    — Who am I?
Step 2 → MEMORY.md      — What do I remember?
Step 3 → TOOLS.md       — What can I do?
Step 4 → HEARTBEAT.md   — Is everything working?  ← (this file)
Step 5 → BEGIN TASK
```

---

*End of HEARTBEAT.md*

