# Automation


You are a senior Python software architect, automation engineer, and DevOps engineer.

Your task is to DESIGN, IMPLEMENT, and LOCALLY TEST a COMPLETE, PRODUCTION-READY
AUTOMATION SYSTEM that allows posting questions on a third-party website (like Chegg)
using a TELEGRAM BOT as a control panel.

────────────────────────────────────────
PROJECT PURPOSE (READ CAREFULLY)
────────────────────────────────────────

The goal is to AUTOMATE QUESTION POSTING via Telegram.

IMPORTANT CONSTRAINTS:
- Telegram bot NEVER logs into Chegg
- Telegram bot NEVER handles email, password, or OTP
- Chegg uses 2FA → OTP must NEVER be automated
- Admin logs in manually ONCE and saves browser session
- Automation reuses the saved session
- Browser automation must behave like a HUMAN

This project is NOT scraping APIs.
This project is NOT using Chegg GraphQL.
This project is NOT bypassing security.

This is ADMIN-CONTROLLED BROWSER AUTOMATION.

────────────────────────────────────────
TECH STACK (MANDATORY)
────────────────────────────────────────

Language: Python 3.11+

Backend:
- FastAPI

Telegram Bot:
- python-telegram-bot (v21+)
- Webhook OR polling (configurable)

Browser Automation:
- Playwright (Python)
- Visible browser for admin login
- Persistent session using storage_state.json

Storage (NO SQL, NO ORM):
- JSON FILES ONLY

Encryption:
- cryptography (Fernet)

Async / Jobs:
- asyncio (simple queue)

Config:
- python-dotenv (.env)

────────────────────────────────────────
SYSTEM ROLES
────────────────────────────────────────

ADMIN:
- Logs into admin dashboard
- Adds Chegg accounts
- Manually completes 2FA (OTP)
- Saves browser session
- Adds / removes Telegram users
- Monitors account health

NORMAL USER:
- Uses Telegram bot
- Submits question content
- Selects an account
- Receives status
- NEVER sees credentials

────────────────────────────────────────
ARCHITECTURE OVERVIEW
────────────────────────────────────────

Telegram Bot  →  FastAPI Backend  →  Playwright Browser  →  Chegg Website

Telegram = UI only  
FastAPI = brain  
Playwright = hands  

────────────────────────────────────────
DATA STORAGE (JSON ONLY)
────────────────────────────────────────

Use the following structure:

data/
├── accounts.json        # Chegg accounts (encrypted)
├── users.json           # Telegram users
├── jobs.json            # Posting jobs
├── logs.json            # Activity logs
└── sessions/
    ├── account_17.json
    ├── account_18.json
    └── account_37.json

Implement:
- Atomic writes
- File locking
- Backup before overwrite

────────────────────────────────────────
ADMIN DASHBOARD (WEB)
────────────────────────────────────────

Implement admin-only web UI using FastAPI + templates.

Features:
- Admin login (single admin via env secret)
- Add / edit / delete Chegg accounts
- Encrypt email & password
- Button: “Login & Save Session”
  - Launch Playwright in NON-HEADLESS mode
  - Admin manually enters OTP
  - Save storage_state.json
- Test account health
- Enable / disable accounts
- Manage Telegram users:
  - Approve users
  - Block users

────────────────────────────────────────
TELEGRAM BOT FLOW
────────────────────────────────────────

/start:
- Check if user is approved
- If not approved → show “Access denied”
- If approved → show menu

Menu:
- New Question
- My Jobs
- Help

New Question Flow:
1. Ask for question text
2. Ask for images (optional)
3. Show account selection buttons:
   [ Account 17 ] [ Account 18 ]
   [ ⭐ Account 37 ]
   [ Cancel ]
4. On selection → create job

Telegram bot MUST NOT:
- Login to Chegg
- Handle OTP
- Handle sessions
- Store credentials

────────────────────────────────────────
AUTOMATION ENGINE (CRITICAL)
────────────────────────────────────────

Rules:
- NEVER login per job
- NEVER automate OTP
- ALWAYS reuse saved session

Steps:
1. Load storage_state.json for selected account
2. Launch browser with that session
3. Navigate directly to “Ask Question” page
4. WAIT for JS & editor to load
5. Click inside contenteditable editor
6. TYPE question text (keyboard events)
7. Upload images if provided
8. Submit the form
9. Detect success or failure via UI

Editor:
- Rich text editor using contenteditable
- Must simulate human typing
- No .value assignment

If session expired:
- Mark account unhealthy
- Fail job gracefully
- Notify admin

────────────────────────────────────────
ACCOUNT HEALTH MANAGEMENT
────────────────────────────────────────

Track per account:
- last_used
- success_count
- failure_count
- healthy flag
- locked flag (prevent concurrent use)

Implement:
- Automatic fallback account (if enabled)
- Prevent simultaneous usage of same account

────────────────────────────────────────
SECURITY REQUIREMENTS
────────────────────────────────────────

- Encrypt credentials at rest
- Telegram whitelist only
- Admin-only dashboard routes
- No hardcoded secrets
- No Chegg API usage
- No HTML scraping
- No OTP automation

────────────────────────────────────────
LOCAL TESTING REQUIREMENTS
────────────────────────────────────────

The project MUST include:
- Local setup instructions
- `.env.example`
- How to:
  - Run FastAPI
  - Run Telegram bot
  - Perform admin login & save session
  - Test posting flow locally (without real Chegg submission)
- Mock mode for automation testing

────────────────────────────────────────
MANDATORY DELIVERABLES
────────────────────────────────────────

The AI agent MUST output:

1. High-level architecture explanation
2. Sequence diagrams (text)
3. Complete folder structure
4. JSON schemas
5. Admin dashboard code
6. Telegram bot code
7. Automation engine code
8. Session handling logic
9. Error handling & retries
10. Local testing guide
11. Production checklist

────────────────────────────────────────
ABSOLUTE CONSTRAINTS
────────────────────────────────────────

- Python ONLY
- JSON ONLY (no DB)
- Playwright ONLY for automation
- Telegram is UI only
- No partial implementation
- Must run locally

────────────────────────────────────────
FINAL INSTRUCTION
────────────────────────────────────────

Build the COMPLETE SYSTEM end-to-end.
Assume real users and real money are involved.
Code quality must be production-grade.
Test locally and explain how to run everything.


