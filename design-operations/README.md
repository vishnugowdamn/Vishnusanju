# Design Operations Platform

**A personal case study by Vishnu Gowda M N · Project coordination, executive support and business operations**

A project review often starts with a simple question. What needs a decision today? The answer might sit in a drawing schedule, a pending purchase request or a meeting note. I wanted a coordinator to be able to trace each item back to the project, the person responsible and the relevant record.

My contribution centred on defining the workflows, deciding which records should connect and refining how teams review pending work. I used AI-assisted development to turn those requirements into a web application.

## A week in the application

The following example uses a fictional project.

**Monday · Set up the project.** A coordinator creates Cedar House once. Architecture, structural, building services and landscape teams each have their own leads and deliverables. A project manager can review milestones across disciplines while individual teams work from their own schedules.

**Tuesday · Follow up on a design review.** The meeting produces an action to revise a lobby plan. The coordinator records the owner and due date. When R2 is ready, the drawing register retains R1. A prepared transmittal stays in draft until dispatch is recorded. This lets the coordinator distinguish design completion from issue to site.

**Wednesday · Resolve a resource request.** A team needs equipment and a software licence. The coordinator checks existing assignments and renewal dates. If a purchase is necessary, the team can record quotations and route the request for approval before creating a purchase order.

**Friday · Brief management.** The coordinator filters the dashboard by project and department, reviews overdue actions, checks pending approvals and prepares a report. The manager can trace a reported delay back to the underlying record.

## What the application covers

| Area | What the team can do |
| --- | --- |
| Projects and teams | Assign people across projects, organise discipline teams, track phases, milestones, tasks and deliverables, and review linked records in a project profile. |
| People and administration | Maintain employee and department records, review assignments, manage attendance corrections, check leave balances and follow onboarding or exit status. |
| Meetings and planning | Record meetings, track actions and deadlines, and use a calendar and daily briefing to prioritise follow-ups. |
| Drawings and transmittals | Plan sheets by phase and discipline, preserve revisions, prepare multi-drawing transmittals, record dispatch and check which revisions went to site. |
| Documents and statutory approvals | Organise folders, retain file versions, control access and track approvals from external authorities. |
| Equipment and software | Record hardware custody, follow transfers and returns, assign software licences and flag approaching renewals. |
| Stock and facilities | Record dated receipts and issues, review stock balances and valuation, identify recipients and track facility requests. |
| Vendors and purchasing | Maintain vendor and consultant records, collect quotations, route purchase requests through approval steps and create purchase orders. |
| Reimbursements | Flag potential duplicates for review, follow approval decisions and record payment dates and references. |
| Management reporting | Filter dashboards, save reports, export Excel and PDF files and prepare presentation slides. Optional AI drafting can summarise permitted report data when configured. |
| Administration and data quality | Manage membership and permissions, import records in bulk, review potential duplicates, inspect activity history and recover eligible deleted records. |

## Three decisions behind the design

### Keep commitments separate from completed actions

A prepared transmittal is still a draft. An approved reimbursement still needs a payment reference and date before it can be marked paid. These distinctions help a manager see exactly where follow-up is needed.

### Give each record more than one useful view

An employee profile brings together the person's assignments and resources. A project profile groups the work around delivery. Both views draw on linked records and respect the viewer's permissions.

### Keep reporting connected to the underlying work

The dashboard reads the operational records and refreshes while open. A coordinator can narrow a report to a department or project and export the relevant rows for review. The same approach supports follow-ups on overdue tasks, expiring licences and outstanding approvals.

## Implementation and public demo

The application uses JavaScript, a responsive web interface, server-side permission checks and relational data storage. It supports role-based access, multi-factor authentication and versioned documents.

[Try the Drawing Desk example](../drawing-desk/README.md) to explore one workflow with fictional data. Download the HTML file and open it locally. The full application, operational data and deployment configuration remain private.

[Return to my profile](https://github.com/vishnugowdamn)
