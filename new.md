BWC Task Manager — Full PRD Bundle (v2: Greenfield Rebuild + Existing Render DB)
0) Foundation PRD: System, Rebuild Rules, Data Preservation
tl;dr

Rebuild the entire BWC Task Manager from scratch while connecting to the existing Render PostgreSQL database, preserving all existing users/companies/data, and extending the schema to support the full feature set.

Non-negotiables

Frontend: Next.js (App Router) with premium UI + animations

Backend: Python API (FastAPI recommended)

DB: Existing Render PostgreSQL is the source of truth; no deletions

Deployment: Render stays

Login/Signup: keep same UX (re-implement in new codebase, do not redesign)

Language toggle: Greek ↔ English across entire app

Layout: Left navigation + Right sidebar (presence/chat/notifications)

Browser refresh: stays on the same route, no forced redirect to Dashboard

Architecture

Frontend

Next.js App Router

Tailwind (or equivalent) + design tokens

Animations: Framer Motion (page transitions, drawers, modals, micro-interactions)

State: Zustand/Redux (auth, permissions, notifications, presence, chat)

i18n: next-intl or next-i18next with en.json / gr.json

Backend

FastAPI + SQLAlchemy + Alembic migrations

Auth: JWT + refresh token (httpOnly cookies recommended)

WebSockets (preferred) for chat/presence/notifications; polling fallback

Files

Documents + chat attachments stored in object storage if possible, else Render disk

Store metadata in DB; protect downloads with auth

Existing Render DB preservation strategy (required)

Do not drop tables

Use Alembic to:

Add missing tables (notifications, chats, approvals, etc.)

Add missing columns with defaults

Backfill values safely

If existing DB schema differs from required:

Create mapping/backfill scripts

Add “legacy_*” columns if needed instead of destructive transforms

Retention jobs (backend scheduled)

Tasks: completed/deleted purge after 90 days, admin notified + export

Projects: archive purge after 90 days

Events: purge 3 days after completion

Daily call notes: purge after 7 days

Messages: purge after 90 days BUT allow export/backup before purge

Global design system

Brand colors: #D1AE62 (gold), #000000 (black)

High-end UI: cards, soft shadows, consistent spacing, motion

Responsive: desktop/laptop/mobile browser (not native app yet)

1) Global Access Model PRD: Pyramid/Tree Visibility + Assignment
tl;dr

Users see and operate data based on hierarchical position:
Admin > Pillar > Manager > Head > Agent.

Core rules

A user can view: self + people below them in hierarchy

A user can assign tasks: only to self or below

A user can receive tasks: only from above

Transfers: only Yellow tasks can be transferred, and only downward

Filters: user dropdowns only include self + below

Required DB model

users table includes:

role_label ENUM: agent/head/manager/pillar/admin

parent_user_id (nullable) to build the pyramid tree

This creates a deterministic “below/above” tree.

Enforcement points

Task list query must enforce subtree visibility

Projects visibility (optional): same subtree rule if you want it

Reports must follow subtree visibility

Notifications: do not leak data outside permitted scope

2) Localization PRD: EN/GR Toggle + UI Text
tl;dr

Full bilingual UI with a toggle (English/Greek). All UI strings must come from translation files.

Requirements

Toggle placed in top bar (visible everywhere)

Switching language updates:

Menu labels

All forms, validation messages

Notifications text

Status labels

Store language preference in DB + cookie/localStorage fallback

Deliverables

en.json, gr.json translation files using the glossary you requested

Keys used everywhere (no hardcoded strings)

3) Global Layout PRD: Left Nav + Right Sidebar + Top Bar
Left Navigation

Always left on desktop

Collapsible

Dropdowns recommended:

Admin (Admin Panel, Users/Permissions)

Reports

Payments (optional subviews)

Cars (Fleet/Transactions)

Right Sidebar (persistent)

Real-time presence (online/offline)

Quick open chat threads

Notification bell

“Request Approval” button

Refresh behavior

Browser refresh keeps current route, no redirect logic.

FEATURE PRDs
4) Dashboard PRD
tl;dr

Every user’s home page with: urgency task boxes, calendar (tasks+events+birthdays), Google sync, welcome message.

Urgency boxes (must exist)

🔴 Urgent & Important → Red

🔵 Urgent → Blue

🟢 Important → Green

🟡 Not Urgent & Not Important → Yellow

🟠 Orange special rule:

If deadline == created_date AND creator did not choose a priority label → auto Orange

Box content

Task title

Deadline

Status badge

Clicking opens task detail modal

Calendar

Google Calendar-like UI

Shows:

Task deadlines (colored by urgency)

Events (from Events page)

Birthdays (from Profile)

Local timezone only

Google sync:

OAuth connect

If sync fails: warning + “Re-authorize” button

Sync tasks deadlines to Google calendar (one-way app → Google)

Welcome message

“Welcome back, {Name}!”

Rotating: tips/quotes/announcements (random per session)

5) Tasks PRD
tl;dr

Task creation, assignment, status workflow, filters, archives, retention, hierarchy-based visibility.

Task creation form fields

Title (required)

Description (optional)

Assign to user (dropdown)

If blank: assign to creator

If multiple users selected → show popup:

EN: “More than one users were selected, please create a Team to proceed”

GR: “Επιλέχθηκαν περισσότεροι από ένας χρήστες. Δημιουργήστε Ομάδα για να συνεχίσετε”

Open Team creation modal immediately

Assign to team (dropdown)

Company (dropdown from Companies)

Department (dropdown; admin can add new departments)

Priority label (single-choice):

Urgent & Important / Urgent / Important / Not Urgent & Not Important

Start date + Deadline (required)

Save

Task status workflow

Default: New

When assignee opens the task: auto → Received

Assignee can change to:

On Process

Pending

Completed

Loose End

When Completed:

Moves immediately to Completed Tasks section

Must “Mark as Incomplete” to edit again

Ownership and editing

Task owner (creator) can:

Edit all fields

Transfer ownership to another user (must respect hierarchy: ownership transfer upward/downward allowed? Allowed only to same level or above by default to avoid abuse; but Admin can always)

Assignee can:

Change status

Transfer only if:

Task is Yellow AND

Transfer target is below them in hierarchy

Archives and retention

Completed Tasks:

Stored 90 days → purge

Deleted Tasks:

Soft delete → stored 90 days → purge

Before purge:

Admin notified

Admin can download export file

Export file type:

.xlsx (best for filtering)

Include: title, description, company, dept, priority, owner, assignees/team, created_at, deadline, status history, completed_at/deleted_at

Filters

By urgency

By company

By status

By user (only self + below)

Filter state persists (localStorage)

Calendar integration

Tasks deadlines appear on Dashboard calendar with urgency color

6) Teams PRD
tl;dr

Create teams so tasks can be assigned to groups.

Team creation form

Team name

Team head (single)

Members (multi-select)

On team head selection: grant “Head” abilities (task management for team scope)

Visibility

Users see only teams they’re part of

Admin sees all

Editing

Creator + Head + Admin can edit/delete

Team tasks view

Clicking team shows active tasks assigned to that team

Head can create tasks directly for team from this view

7) Projects PRD
Project creation fields

Project Name

Project Type (Renovation/Expansion/New Store/Maintenance/Other)

Company (dropdown)

Priority (Low/Medium/High/Urgent)

Description (optional)

Budget info (Euro format)

Project Manager (searchable dropdown by name/surname/username/email)

Location (address + postcode)

Start date + Expected completion date

Notes (optional)

Status flow

Planning (default)

In Progress

Completed

On Hold

Canceled

Permissions

Creator + Manager + Admin can edit/change status

Notify creator on edits/status changes

Archives

Completed/Canceled/Deleted archived; purge after 90 days (same model as tasks)

8) Companies PRD
Fields

Company Name

VAT Number

Occupation

Creation Date

Description

Permissions

Admin / full-permission users can create/edit

Read-only users can view

Deletion admin-only (recommended)

Critical

Existing companies in Render DB must remain.

9) Contacts + Daily Calls PRD
Contacts

Each user sees only their contacts (no hierarchy access)

Create/edit/delete contact

Import CSV:

Show Greek warning about encoding/display

Daily Calls

Add contact to Daily Calls

Set next call time

Popups:

30 min before

5 min before

After call:

Must set next call time

Must write a summary

Notes:

Downloadable .doc (fallback .txt)

Purge after 7 days

10) Events PRD
Form fields

Event title

Location

Date/time

Description (optional)

Notifications

All users notified immediately

Edits trigger notifications

Retention

Past events move to “Completed”

Auto-delete after 3 days

11) Documents PRD
Upload

Title (required)

Description (optional)

File (required)

Max size (e.g., 25MB)

Allowed types: pdf/doc/docx/xlsx/png/jpg/txt (expandable)

Permissions

Only permitted users can upload/delete

Others can view/download

Delete allowed for uploader or admin

12) Admin Panel PRD
Admin-only

View all users

Create new user:

name, surname, email, username, role, password (auto-generate or manual)

Display credentials to admin for manual sharing

Add departments:

Department list + add new department

13) Permissions PRD (Page-level)
Access levels per page

No access → hide from menu + block direct URL

Read only → view only

Full permission → CRUD

Admin

Always full access

Cannot be downgraded

Roles

Role label doesn’t auto-assign permissions (except admin override)

Hierarchy is driven by parent_user_id pyramid tree

14) Reports PRD (Analytics)
Visibility

Admin: all

Others: subtree only

Required report tiles

Active tasks per company

Active tasks per user

Completed tasks past month

Tasks count per user

Tasks created by user
(Charts + tables)

15) Payments PRD
Add Payment (Expense)

Title

Description (optional)

Amount

Currency

Payment type: salary, commission, bonus, rent, bill, purchase, service

Payment date

Employee (optional)

Company (required)

Category

Notes

Add Income

Same structure

Income types: sale/rental/service fee/other

Filters

Type, company, employee, date range, income vs expense

UI

Green for income, red for expense

Euro formatting localized

16) Cars PRD
Car registration

Model

License plate (unique)

VIN (optional)

Purchase date

Fuel type

Notes

Car detail modal

Last service + next service

Last KTEO + next KTEO

Last tyre change

Buttons:

Add income

Add expense

Income

Customer name

Car (preselected)

Amount €

Transaction date

Description

Type: rent or sale

Expense

Expense type

Amount

Date

Description

Rule

Car income/expense stays inside Cars module only (not in Payments)

17) Chat + Presence + Notifications + Request Approval PRD
Right sidebar

Online/offline list

Click user to open chat

Notifications bell with badge

Request approval button

Presence

WebSocket preferred

Online = active ping within last N seconds/minutes

Messenger-style chat

1:1 only

Attachments: photos/files (max 10MB)

Message notifications like Facebook

Message retention 90 days

Chat export + backup

User:

Export conversation .txt

Download attachments .zip

Admin:

Export all conversations (audit/archive)

Notifications UX extras (must)

Mark all as read

Badge sync across devices

Snooze (1h, 4h, until tomorrow)

Notification retention 30 days

Request approval

Request type: General, Expenses, Task, Project, Purchase

Title (required)

Description (required)

Recipient selection required

Receiver actions:

Approve / Deny / Discuss

Discuss opens the chat thread immediately

Store approval state and show status in chat