# Shepherd — Church Management Platform
**Tagline:** Care • Connect • Grow • Serve  
**Technology:** Laravel Go (Go-based Laravel framework)  
**Purpose:** Repository-ready product requirements, sprint roadmap, Given/When/Then acceptance criteria, and UI design inventory.

> The Laravel Go project was announced in beta on 2 December 2026. Pin the framework version and follow its version-matched documentation; do not assume PHP Laravel APIs or package compatibility. References: [announcement](https://laravel.com/blog/introducing-laravel-for-go) · [application repository](https://github.com/laravel/go) · [framework repository](https://github.com/laravel/go-framework).

---

# 1. Vision and principles

Shepherd is a church operations and ministry-care platform. It helps a church care for people, coordinate discipleship, organize ministries and volunteers, plan services and events, manage sermons, record financial activity, communicate with its congregation, and maintain accountable records.

**Product principles**
- People and pastoral care come before administrative metrics.
- Sensitive pastoral and safeguarding information receives stronger protection than ordinary directory data.
- Least privilege: deny access by default and enforce permissions server-side.
- Financial activity must be traceable; posted transactions must not be silently overwritten.
- Churches differ. Configure terminology and workflows without turning the product into a custom-programming platform.
- Churches own their records and need documented exports.
- Avoid automated spiritual maturity scores, rankings or gamification.
- Accessible, responsive interfaces and useful defaults are mandatory.

**Goals**
1. One accurate people and household directory.
2. Reliable visitor follow-up and membership history.
3. Intentional discipleship pathways and mentoring.
4. Manageable groups, ministries, teams and volunteer schedules.
5. Service/event planning, registration and attendance.
6. Searchable sermon and teaching library.
7. Giving, expenses, funds, budgets and financial reporting.
8. Prayer requests and restricted pastoral-care workflows.
9. Consent-aware communications and useful notifications.
10. Role-aware dashboards, audit trails, exports and secure operations.

**Non-goals for MVP:** full statutory accounting/payroll, video hosting, social network, native mobile apps, church website builder, automated pastoral decisions, or replacing every accounting package.

# 2. Working assumptions

- Web-first, responsive application; desktop for administration, tablet/mobile for ministry workflows.
- Multi-tenant from day one: multiple independent churches, each with campuses.
- PostgreSQL is the recommended primary database; object storage for files/media.
- English-first, localization-ready; church timezone, locale, currency and fiscal year are configurable.
- Laravel Go is the backend. Inertia with React/TypeScript is a reasonable frontend direction if supported by the pinned framework release.
- Email is the first outbound channel; SMS and other messaging integrations follow later.
- Initial finance scope is a traceable church ledger, not certified accounting software.
- Churches are responsible for their privacy, safeguarding, financial and retention policies; obtain jurisdiction-specific professional review.

**Decisions to confirm:** SaaS/self-hosted/both; country and legal requirements; member portal timing; online giving timing; formal accounting vs ministry ledger; treatment of minors; communication providers; import formats; supported Bible translations.

# 3. Personas and permissions

| Persona | Typical responsibilities |
|---|---|
| Senior pastor | Church overview, preaching, ministry health, pastoral oversight |
| Associate/ministry pastor | Assigned people, groups, ministries and care |
| Administrator | Church setup, users, campuses, records and reports |
| People administrator | Directory, households, visitors and membership |
| Discipleship coordinator | Pathways, mentors and participant progress |
| Group leader | Own group, meetings, attendance and follow-up requests |
| Ministry leader | Teams, volunteers, schedules and ministry events |
| Treasurer/finance officer | Giving, expenses, funds, budgets and reconciliation |
| Finance approver | Approve expenses within delegated authority |
| Preacher/media team | Sermons, series, scripture references and media |
| Communications coordinator | Announcements and targeted communications |
| Volunteer/member | Own schedule, permitted profile, events and preferences |
| Auditor/read-only reviewer | Approved records and audit history |
| Platform operator | Infrastructure and tenant support, not routine pastoral-content access |

Permissions are granular and scoped: church, campus, ministry, group or assigned record. Examples: `people.view`, `people.view_sensitive`, `people.export`, `care.cases.view_assigned`, `care.cases.view_all`, `finance.giving.record`, `finance.expenses.approve`, `finance.periods.close`, `sermons.publish`, `users.manage`, `audit.view`.

**Mandatory rules:** server-side authorization on every read/write; tenant scope on every query/job/file/export; sensitive care notes separately permissioned; creator/approver separation where required; role changes audited; users cannot grant privileges they do not possess.

# 4. Domain glossary

- **Church/Tenant:** independent organization using Shepherd.
- **Campus:** location or congregation belonging to a church.
- **Person:** canonical human record, whether member, visitor, attendee or contact.
- **Household:** family/shared household grouping with dated relationships.
- **Visitor journey:** visit and follow-up history linked to a person.
- **Membership milestone:** church-defined event such as class, baptism, interview or membership.
- **Ministry/Team:** service area and its serving team.
- **Small group:** recurring fellowship, Bible study or prayer group.
- **Discipleship pathway:** configurable ordered set of formation steps.
- **Care case:** restricted pastoral workflow.
- **Service occurrence:** one dated instance of a recurring worship service.
- **Attendance session:** gathering at which attendance is recorded.
- **Fund:** designated financial purpose.
- **Giving:** contribution received by the church.
- **Expense:** church expenditure with approval/payment history.

# 5. Sprint roadmap and user stories

Sprints are suggested two-week iterations. Each story is independently testable. Add engineering subtasks for UI, backend, migrations, tests, accessibility and documentation. Story IDs should be retained in repository issues.

## Sprint 0 — Foundation and delivery pipeline
**Outcome:** reproducible project, documented domain and deployable skeleton.

### S0-01 — Establish repository and developer workflow
**As a** developer, **I want** a predictable application structure and setup guide, **so that** contributors can build and test Shepherd consistently.
- **Given** a developer has the documented Go/frontend prerequisites, **When** they follow the setup guide, **Then** they can install dependencies, configure the environment, migrate, seed, run the app and run tests.
- **Given** a required environment variable is absent, **When** the app starts, **Then** it reports the missing configuration without printing secrets.
- **Given** a pull request is opened, **When** CI runs, **Then** formatting, static checks, tests and frontend build execute.

### S0-02 — Define domain boundaries and conventions
**As a** product team, **I want** canonical domain concepts, **so that** modules do not create conflicting records.
- **Given** two modules need a person, **When** they create a relationship, **Then** both refer to the canonical person record.
- **Given** a workflow status is introduced, **When** it is reviewed, **Then** allowed transitions, history and reporting effects are documented.

## Sprint 1 — Tenant, authentication and church setup
**Outcome:** a church workspace can be created and securely accessed.

### S1-01 — Create and isolate tenants
**As a** platform administrator, **I want** independent church workspaces, **so that** churches cannot access one another's records.
- **Given** a user belongs only to Church A, **When** they request a Church B record by guessing its ID, **Then** access is denied without confirming whether it exists.
- **Given** a user belongs to two churches, **When** they switch active church, **Then** all subsequent queries use the selected tenant.
- **Given** a tenant is suspended, **When** a normal user attempts access, **Then** access is blocked.
- **Given** a tenant is provisioned, **When** setup completes, **Then** it has its own defaults and no records from another tenant.

### S1-02 — Authenticate users securely
**As a** church user, **I want** secure sign-in and password recovery, **so that** my account is protected.
- **Given** valid credentials for an active account, **When** submitted, **Then** the user is authenticated into an authorized workspace.
- **Given** invalid credentials, **When** submitted, **Then** a generic error is shown without revealing whether the email exists.
- **Given** a user signs out, **When** they revisit a protected route, **Then** authentication is required.
- **Given** repeated failed attempts occur, **When** the configured threshold is reached, **Then** rate limiting is applied.

### S1-03 — Invite users and assign roles
**As an** administrator, **I want** to invite staff and leaders, **so that** they can access the correct modules.
- **Given** an authorized administrator enters an email and role, **When** they send an invitation, **Then** a time-limited invitation is sent for the correct tenant.
- **Given** an invitation is expired or revoked, **When** its link is opened, **Then** it cannot create an account.
- **Given** a user is deactivated, **When** they sign in, **Then** access is denied and active sessions are invalidated according to policy.

### S1-04 — Configure church and campuses
**As an** administrator, **I want** to configure church identity and locations, **so that** records use the church's real structure.
- **Given** a user has settings permission, **When** they update church name, logo, timezone, currency or fiscal year, **Then** applicable pages and reports use the new settings.
- **Given** multiple campuses exist, **When** a user creates a campus-scoped record, **Then** only authorized campuses are selectable.
- **Given** a campus is archived, **When** new events are created, **Then** it is unavailable for new activity while history remains.

## Sprint 2 — People and households
**Outcome:** canonical searchable directory and family relationships.

### S2-01 — Create a person
**As a** people administrator, **I want** to create a person record, **so that** the church can maintain accurate contact information.
- **Given** the user has create permission and submits valid required fields, **When** saved, **Then** a person is created in the active tenant.
- **Given** required data is invalid, **When** submitted, **Then** field errors are shown and no partial record is created.
- **Given** similar email/phone data exists, **When** a record is created, **Then** a possible-duplicate warning allows review before proceeding.
- **Given** the profile is opened, **When** the user views it, **Then** only permitted fields, status and history are displayed.

### S2-02 — Search and filter people
**As a** staff member, **I want** to search by name, email or phone and filter the directory, **so that** I can find people quickly.
- **Given** the user has directory access, **When** they search, **Then** only authorized matching records are returned.
- **Given** filters for campus, status, group or ministry are selected, **When** applied, **Then** results match all selected filters and can be cleared.
- **Given** results are large, **When** browsed, **Then** server-side pagination preserves filters.
- **Given** the user lacks permission for a sensitive field, **When** results render, **Then** that field is absent from the response, not merely hidden visually.

### S2-03 — Edit and archive people
**As a** people administrator, **I want** to update and archive records, **so that** the directory stays accurate without destroying history.
- **Given** the user has update permission, **When** a profile is changed, **Then** changes are validated and actor/time are recorded.
- **Given** a person becomes inactive, **When** archived, **Then** they leave active lists but remain linked to historical attendance, giving and discipleship.
- **Given** a person has linked records, **When** permanent deletion is attempted, **Then** it is blocked or routed through approved erasure policy.

### S2-04 — Manage households
**As a** people administrator, **I want** to link people to households, **so that** family relationships and shared addresses can be maintained.
- **Given** a household is created, **When** people are linked, **Then** each relationship has a type and effective date.
- **Given** a person changes household, **When** the relationship is updated, **Then** the previous relationship can be retained with an end date.
- **Given** a household address is applied to members, **When** the action is confirmed, **Then** the system previews affected profiles first.
- **Given** a user lacks access to a minor's details, **When** the household opens, **Then** restricted fields remain hidden.

### S2-05 — Import people from CSV
**As a** people administrator, **I want** to import a directory, **so that** adoption does not require manual re-entry.
- **Given** a supported CSV is uploaded, **When** parsed, **Then** column mapping and a record preview are shown.
- **Given** invalid rows or missing required fields exist, **When** validation runs, **Then** row-level errors are shown before commit.
- **Given** duplicate candidates exist, **When** reviewed, **Then** the user can skip, update or create according to an explicit policy.
- **Given** an import completes, **When** the summary appears, **Then** created, updated, skipped and failed counts are shown; retries do not duplicate records.

## Sprint 3 — Visitors and membership
**Outcome:** newcomer follow-up and membership history are managed.

### S3-01 — Register a visitor
**As a** welcome-team member, **I want** to record a visitor, **so that** appropriate follow-up can happen.
- **Given** the user has visitor permission, **When** they record name, visit, service/campus and contact consent, **Then** the visit links to the canonical person record.
- **Given** the visitor declines contact, **When** saved, **Then** no follow-up communication is scheduled.
- **Given** the person already exists, **When** another visit is recorded, **Then** visit history is appended rather than creating a duplicate.
- **Given** a minor is recorded, **When** the workflow applies, **Then** guardian and safeguarding rules are followed.

### S3-02 — Track follow-up
**As a** follow-up coordinator, **I want** an assignable follow-up pipeline, **so that** consenting visitors are not overlooked.
- **Given** a visitor consents, **When** a follow-up is created, **Then** an owner, stage and due date can be assigned.
- **Given** the due date approaches or passes, **When** the owner views tasks, **Then** an appropriate reminder/overdue state appears.
- **Given** contact is attempted, **When** the interaction is logged, **Then** date, channel, outcome and next action are retained.
- **Given** the person requests no further contact, **When** recorded, **Then** future campaigns and automated follow-ups suppress them.

### S3-03 — Configure membership stages and milestones
**As an** administrator, **I want** configurable membership statuses and milestones, **so that** Shepherd reflects our church's process.
- **Given** statuses are configured, **When** a person changes status, **Then** only allowed transitions are offered.
- **Given** a transition is saved, **When** history is viewed, **Then** old/new status, date, actor and reason are recorded.
- **Given** a milestone is completed, **When** an authorized user records it, **Then** it appears in the permitted person journey.
- **Given** a transition is invalid, **When** attempted, **Then** the system explains the required step or permission.

### S3-04 — View person journey
**As a** pastor, **I want** a chronological church journey, **so that** I can understand a person's connection and next steps.
- **Given** a profile is opened, **When** Journey is selected, **Then** permitted visits, follow-ups, groups, membership and serving milestones appear chronologically.
- **Given** a journey item is restricted, **When** an unauthorized user views it, **Then** it is omitted or shown only as a non-sensitive marker.

## Sprint 4 — Discipleship and mentoring
**Outcome:** pathways and relationships support intentional formation.

### S4-01 — Build pathways
**As a** discipleship coordinator, **I want** configurable pathways with ordered steps, **so that** our church can guide people intentionally.
- **Given** a coordinator creates a pathway, **When** they add ordered steps, **Then** each step can have type, guidance, resources, duration and completion criteria.
- **Given** a pathway is published, **When** a person is enrolled, **Then** a versioned assignment is created.
- **Given** the pathway changes after enrollment, **When** edited, **Then** existing participants are not silently rewritten; migration is explicit.
- **Given** a pathway is archived, **When** new enrollment is attempted, **Then** it is unavailable while existing history remains.

### S4-02 — Enroll a participant
**As a** coordinator, **I want** to enroll a person, **so that** their next steps have an owner and plan.
- **Given** a person is eligible, **When** an authorized coordinator selects pathway, start date and owner, **Then** an assignment is created.
- **Given** the person is already active in that pathway, **When** duplicate enrollment is attempted, **Then** a warning requires an explicit decision.
- **Given** the person declines or pauses, **When** recorded, **Then** progress is retained and reminders stop.

### S4-03 — Track step progress
**As a** mentor, **I want** to record progress and next steps, **so that** I can support a participant.
- **Given** a mentor is assigned, **When** they complete a step, **Then** date, actor and optional note are recorded.
- **Given** a step requires review, **When** submitted, **Then** it waits for authorized approval.
- **Given** a step is overdue, **When** displayed, **Then** it is a prompt for support, not a judgement of spiritual maturity.

### S4-04 — Manage mentoring relationships
**As a** coordinator, **I want** to assign mentors, **so that** relationships have clear ownership and boundaries.
- **Given** a mentor is selected, **When** assignment is saved, **Then** start date, cadence and status are recorded.
- **Given** mentor capacity is exceeded, **When** assignment is attempted, **Then** a warning and authorized override are required.
- **Given** a relationship ends, **When** closed, **Then** history remains and reassignment is possible.
- **Given** a mentor adds a note, **When** saved, **Then** note visibility follows its classification.

## Sprint 5 — Groups, ministries and volunteers
**Outcome:** group and serving structures can be coordinated.

### S5-01 — Manage small groups
**As a** group coordinator, **I want** to create groups and manage membership, **so that** fellowship participation is organized.
- **Given** a group is created, **When** name, type, leader, schedule, location, capacity and visibility are saved, **Then** it appears in the directory.
- **Given** a person joins, **When** membership is saved, **Then** role and start date are recorded.
- **Given** capacity is reached, **When** another person is added, **Then** a configured warning/waitlist rule applies.
- **Given** a group closes, **When** closure is confirmed, **Then** memberships are ended without deleting attendance history.

### S5-02 — Record group meetings and attendance
**As a** group leader, **I want** to record meetings and attendance, **so that** leaders can see participation.
- **Given** a leader creates a meeting, **When** date, topic and notes are saved, **Then** the meeting is linked to the group.
- **Given** attendance is entered, **When** submitted, **Then** present/absent/excused/visitor states and recorder are stored.
- **Given** a visitor attends, **When** recorded, **Then** the leader can request matching/creation of a visitor record without duplication.

### S5-03 — Manage ministries and teams
**As an** administrator, **I want** ministries, teams and serving roles, **so that** responsibility is clear.
- **Given** a ministry and team are created, **When** saved, **Then** parent ministry, leader, campus scope and status are visible.
- **Given** a person joins a team, **When** a role is assigned, **Then** start/end history is retained.
- **Given** a ministry leader opens their ministry, **When** data loads, **Then** only their authorized teams and members appear.

### S5-04 — Schedule volunteers
**As a** scheduler, **I want** to assign volunteers and respect availability, **so that** services are staffed responsibly.
- **Given** a schedule is created, **When** event, role, time and volunteers are selected, **Then** assignments are saved.
- **Given** a volunteer is unavailable or double-booked, **When** assigned, **Then** a conflict warning appears before saving.
- **Given** the schedule is published, **When** assignments are sent, **Then** volunteers receive notifications and can accept/decline/request a swap.
- **Given** a swap is requested, **When** approved, **Then** the schedule and affected notifications update.

### S5-05 — Track volunteer onboarding
**As a** ministry leader, **I want** to track training and role requirements, **so that** volunteers are prepared.
- **Given** a role has requirements, **When** a person is assigned, **Then** a checklist is created.
- **Given** a reviewer confirms completion, **When** saved, **Then** reviewer and date are retained.
- **Given** a requirement is sensitive, **When** viewed, **Then** only designated roles can access it.

## Sprint 6 — Services, events and attendance
**Outcome:** gatherings are planned and attendance is reliable.

### S6-01 — Configure recurring services
**As an** administrator, **I want** recurring service definitions, **so that** dated occurrences can be planned.
- **Given** recurrence, campus, venue and timezone are configured, **When** saved, **Then** service occurrences are generated for a planning window.
- **Given** recurrence is changed, **When** future changes are applied, **Then** past occurrences remain unchanged.
- **Given** an occurrence is cancelled, **When** shown in calendar, **Then** it is clearly labelled and attendance entry is restricted.

### S6-02 — Create events
**As a** ministry leader, **I want** to publish events, **so that** people can discover church activities.
- **Given** an event draft is created, **When** title, description, organizer, location, time and audience are entered, **Then** it can be previewed.
- **Given** an event is published, **When** a member opens the listing, **Then** visible details and registration state appear.
- **Given** capacity is reached, **When** another person registers, **Then** registration closes or a configured waitlist is offered.
- **Given** an event is cancelled, **When** registrants are affected, **Then** organizers can notify them and history remains.

### S6-03 — Register attendees
**As a** member or visitor, **I want** to register for an event, **so that** organizers can plan.
- **Given** registration is open, **When** valid details are submitted, **Then** a registration and confirmation are created.
- **Given** a duplicate registration is submitted, **When** detected, **Then** the user is directed to update/cancel the existing registration.
- **Given** guardian details are required, **When** a minor is registered, **Then** guardian consent is collected.
- **Given** a place opens, **When** waitlist promotion runs, **Then** the documented ordering rule is followed.

### S6-04 — Record attendance
**As an** attendance recorder, **I want** to mark attendance, **so that** participation can be understood and follow-up handled.
- **Given** an attendance session exists, **When** an authorized user searches and marks people, **Then** entries link to the correct person and session.
- **Given** duplicate attendance is submitted, **When** detected, **Then** it is rejected or updated under a defined uniqueness rule.
- **Given** an entry is corrected, **When** saved, **Then** old/new value, actor and reason are audited.
- **Given** a user lacks campus access, **When** they open its session, **Then** access is denied.

## Sprint 7 — Sermons and teaching library
**Outcome:** sermon preparation, series and media are organized.

### S7-01 — Create sermons
**As a** preacher, **I want** sermon drafts with structured metadata, **so that** teaching preparation is organized.
- **Given** a preacher creates a draft, **When** title, speaker, date, service, summary and notes are entered, **Then** the draft is saved without requiring publication.
- **Given** multiple scripture references are entered, **When** saved, **Then** each is stored as a structured reference.
- **Given** a sermon is private, **When** an unauthorized user searches, **Then** neither sermon nor attachments are exposed.

### S7-02 — Manage series and topics
**As a** teaching coordinator, **I want** series and topic organization, **so that** related sermons can be browsed.
- **Given** a series is created, **When** sermons are linked and ordered, **Then** the series page displays that order.
- **Given** a sermon moves series, **When** saved, **Then** the prior association is retained in audit history.

### S7-03 — Attach media
**As a** media team member, **I want** to attach audio, video and documents, **so that** teaching resources are accessible.
- **Given** a supported file is uploaded, **When** validated, **Then** it is stored in tenant-owned object storage with metadata.
- **Given** a file is too large or unsupported, **When** uploaded, **Then** it is rejected with a clear explanation.
- **Given** media is private, **When** an unauthorized user requests it, **Then** access is denied or a short-lived authorized URL is required.
- **Given** processing fails, **When** the sermon opens, **Then** status and retry path are visible.

### S7-04 — Search sermon library
**As a** church user, **I want** to search title, speaker, scripture and topic, **so that** teaching can be found.
- **Given** a user searches, **When** results load, **Then** only published or otherwise authorized sermons appear.
- **Given** a sermon has media, **When** opened, **Then** the configured player or external link is available.

## Sprint 8 — Finance
**Outcome:** traceable giving, expenses, budgets and financial reporting.

> Finance is a church ledger in this scope, not certified accounting or tax software. Obtain professional review of local requirements before using it as the official accounting record.

### S8-01 — Configure funds and financial settings
**As a** treasurer, **I want** to configure funds and controls, **so that** transactions are classified consistently.
- **Given** a finance administrator creates a fund, **When** saved, **Then** it is selectable for new transactions.
- **Given** a fund with history is archived, **When** archived, **Then** history remains and new transactions cannot use it.
- **Given** base currency is changed after transactions exist, **When** attempted, **Then** a controlled migration is required rather than reinterpreting history.

### S8-02 — Record giving
**As a** finance officer, **I want** to record contributions, **so that** income is accurately tracked.
- **Given** valid date, amount and fund allocations are entered, **When** saved, **Then** a giving transaction is posted.
- **Given** a contribution is split across funds, **When** saved, **Then** allocations must sum exactly to the total.
- **Given** giving is anonymous, **When** unauthorized reports are viewed, **Then** donor identity is not exposed.
- **Given** a posted transaction needs correction, **When** corrected, **Then** a reversal/adjustment with reason is created instead of silently overwriting it.
- **Given** a receipt is issued, **When** downloaded, **Then** it has unique number, church identity, date, amount and approved wording.

### S8-03 — Batch and deposit giving
**As a** finance officer, **I want** to group contributions into batches, **so that** collections can be reconciled.
- **Given** transactions are added to a batch, **When** viewed, **Then** count and totals by fund/channel appear.
- **Given** a batch is closed, **When** ordinary edits are attempted, **Then** they are blocked and corrections use a controlled workflow.
- **Given** deposit totals differ, **When** reconciliation is attempted, **Then** variance and explanation are required.

### S8-04 — Submit and approve expenses
**As an** expense requester, **I want** to submit expenses for approval, **so that** spending is accountable.
- **Given** a complete expense is submitted, **When** saved, **Then** it enters the configured approval workflow.
- **Given** an authorized approver approves/rejects, **When** the decision is saved, **Then** actor, timestamp and reason are retained.
- **Given** policy prohibits self-approval, **When** requester attempts approval, **Then** the action is denied.
- **Given** an expense is marked paid, **When** saved, **Then** payment details enter reports and cannot be silently removed.

### S8-05 — Create budgets
**As a** treasurer, **I want** budgets by period/fund/category, **so that** planned and actual spending can be compared.
- **Given** a budget is created, **When** period, amount and owner are saved, **Then** it is available to authorized users.
- **Given** transactions are posted, **When** budget is viewed, **Then** actual, remaining and variance are calculated.
- **Given** a warning threshold is crossed, **When** dashboard loads, **Then** an alert appears.
- **Given** a budget is revised, **When** saved, **Then** prior value and reason remain auditable.

### S8-06 — Financial reports and period close
**As a** treasurer, **I want** reports and controlled period closing, **so that** financial position can be reviewed.
- **Given** date range and filters are selected, **When** report runs, **Then** income, expenses, fund totals and budget values use consistent filters and currency.
- **Given** donor permission is absent, **When** reports render, **Then** donor identities are omitted.
- **Given** an export is requested, **When** generated, **Then** filters, range, currency and generation time are included and export is audited.
- **Given** a period is closed, **When** a normal user posts into it, **Then** the action is blocked unless authorized reopening is recorded.

### S8-07 — Reconcile bank statements
**As a** treasurer, **I want** to match statement lines with recorded transactions, **so that** variances can be investigated.
- **Given** a supported statement CSV is uploaded, **When** parsed, **Then** lines are previewed and invalid rows reported.
- **Given** a likely match is suggested, **When** shown, **Then** it is not confirmed without user action.
- **Given** a match is confirmed, **When** saved, **Then** both records are linked and actor/time recorded.
- **Given** the period is closed, **When** unmatched lines remain, **Then** each requires explanation or resolution.

## Sprint 9 — Pastoral care and safeguarding
**Outcome:** restricted care workflows without leakage into ordinary profiles.

### S9-01 — Create restricted care case
**As a** pastor, **I want** a restricted care case, **so that** care responsibilities and follow-up are coordinated.
- **Given** a user has care permission, **When** they create a case, **Then** it is stored in the restricted care domain with owner and status.
- **Given** a user has ordinary people access only, **When** they open the person's profile, **Then** they cannot read care cases or notes.
- **Given** a case is reassigned or closed, **When** saved, **Then** actor, date and reason are retained.

### S9-02 — Add care notes and actions
**As an** assigned pastor, **I want** restricted notes and follow-up actions, **so that** ongoing care can be coordinated.
- **Given** an authorized user adds a note, **When** saved, **Then** author and timestamp are recorded.
- **Given** a note has a higher restriction level, **When** a user lacks clearance, **Then** the note is not exposed.
- **Given** a follow-up reminder is due, **When** generated, **Then** only authorized assignees receive a non-sensitive notification.
- **Given** a people export runs, **When** generated, **Then** care notes are excluded by default.

### S9-03 — Submit prayer requests
**As a** member, **I want** to submit a prayer request with a visibility choice, **so that** I control who sees it.
- **Given** a request is submitted, **When** visibility is selected, **Then** only that authorized audience can read it.
- **Given** congregation-wide sharing is requested, **When** submitted, **Then** it waits for review and approval.
- **Given** consent is withdrawn, **When** the request is withdrawn, **Then** active sharing stops according to retention policy.
- **Given** a notification is sent, **When** displayed, **Then** sensitive request text is not included by default.

### S9-04 — Safeguarding incident workflow
**As a** safeguarding officer, **I want** a restricted incident workflow, **so that** concerns follow approved procedures.
- **Given** an authorized officer creates an incident, **When** saved, **Then** it is stored separately with access logging.
- **Given** an ordinary administrator requests it, **When** they lack clearance, **Then** access and sensitive metadata are denied.
- **Given** an incident is updated, **When** saved, **Then** actor/time/action are audited without copying sensitive content into general logs.
- **Given** policy requires escalation, **When** recorded, **Then** owner and due action are tracked.

## Sprint 10 — Communications and notifications
**Outcome:** consent-aware targeted communications.

### S10-01 — Manage communication preferences
**As a** person, **I want** my channel/category preferences respected, **so that** I receive appropriate communications.
- **Given** a person opts out, **When** a campaign audience is built, **Then** they are excluded from that channel/category.
- **Given** consent is recorded, **When** saved, **Then** source, wording/version, timestamp and actor are retained where applicable.
- **Given** do-not-contact is set, **When** bulk communication is prepared, **Then** the person is excluded except for narrowly defined approved exceptions.

### S10-02 — Create announcements
**As a** communications coordinator, **I want** to draft and schedule announcements, **so that** church information is shared at the right time.
- **Given** an announcement is drafted, **When** saved, **Then** title, body, audience, channel, author and status are retained.
- **Given** a scheduled announcement reaches publish time, **When** still approved and active, **Then** it becomes visible to the configured audience.
- **Given** an announcement expires, **When** members browse current announcements, **Then** it is no longer shown as current.

### S10-03 — Send targeted email
**As a** communications coordinator, **I want** a recipient preview and controlled email sending, **so that** messages reach the right people.
- **Given** an audience is selected, **When** preview is generated, **Then** recipient count and exclusions are shown before send.
- **Given** recipients are opted out or invalid, **When** queued, **Then** they are excluded and counted.
- **Given** provider delivery is retried, **When** duplicate jobs run, **Then** idempotency prevents duplicate sends where technically possible.
- **Given** a user lacks send permission, **When** they attempt sending, **Then** the server denies it.

### S10-04 — In-app notifications
**As a** user, **I want** relevant task and schedule notifications, **so that** I can respond on time.
- **Given** an assignment is created, **When** committed, **Then** an in-app notification is generated.
- **Given** a notification is opened, **When** authorized, **Then** it is marked read and links to the target.
- **Given** access to the target has been revoked, **When** opened, **Then** restricted data is not disclosed.
- **Given** a job permanently fails, **When** retries are exhausted, **Then** an authorized operator can inspect the failure.

## Sprint 11 — Dashboards, tasks, reports and documents
**Outcome:** operational visibility and shared work management.

### S11-01 — Role-aware dashboard
**As a** user, **I want** a dashboard relevant to my role, **so that** I see useful actions and information.
- **Given** a user signs in, **When** dashboard loads, **Then** widgets reflect permissions and scope.
- **Given** a user lacks finance access, **When** dashboard data is returned, **Then** no finance figures are present in the response.
- **Given** a widget has no data, **When** rendered, **Then** a helpful empty state appears.
- **Given** a metric is opened, **When** details load, **Then** the same filters/date range are preserved.

### S11-02 — Create and assign tasks
**As a** ministry leader, **I want** tasks with owners and due dates, **so that** responsibilities are clear.
- **Given** a task is created with title, owner and due date, **When** saved, **Then** it is visible to authorized participants and the owner is notified.
- **Given** an assignee completes it, **When** marked complete, **Then** actor and completion time are recorded.
- **Given** a task links to a restricted record, **When** an unauthorized user opens it, **Then** restricted details are not exposed.

### S11-03 — Shared document library
**As a** team member, **I want** organized ministry documents, **so that** resources can be reused.
- **Given** a supported file is uploaded, **When** stored, **Then** tenant, collection, owner and access metadata are recorded.
- **Given** a user searches, **When** results return, **Then** only authorized files appear.
- **Given** versioning is enabled and a file is replaced, **When** saved, **Then** the previous version is retained according to policy.
- **Given** a linked record is archived, **When** its file is opened, **Then** permissions remain enforced.

### S11-04 — Run and export reports
**As a** church leader, **I want** operational reports, **so that** decisions can be informed by reliable data.
- **Given** a report and filters are selected, **When** run, **Then** date range and filters are consistently applied.
- **Given** a report contains sensitive fields, **When** user lacks permission, **Then** those fields are omitted from screen and export.
- **Given** a large export is requested, **When** queued, **Then** the UI remains responsive and the requester is notified when ready.
- **Given** an export completes, **When** audited, **Then** actor, report type, filters and time are recorded.

## Sprint 12 — Member portal and accessibility
**Outcome:** safe member self-service and usable interfaces across devices.

### S12-01 — Link member portal account
**As a** member, **I want** a verified portal account, **so that** I can access my own permitted church information.
- **Given** a person receives an invitation, **When** verification is completed, **Then** the account links to the intended person.
- **Given** a member signs in, **When** portal loads, **Then** only their own data and explicitly shared information appear.
- **Given** portal access is revoked, **When** they sign in, **Then** access is denied while the church record remains.

### S12-02 — Update personal details
**As a** member, **I want** to update permitted details, **so that** records remain current.
- **Given** a self-service field is editable, **When** changed, **Then** it is updated or sent for staff review according to policy.
- **Given** a field is staff-managed, **When** viewed, **Then** it is read-only or hidden.
- **Given** a change awaits review, **When** staff approves/rejects it, **Then** the member is notified and the decision audited.

### S12-03 — View events, groups and schedule
**As a** member, **I want** my events, group and serving schedule, **so that** I can participate.
- **Given** a member opens Events, **When** loaded, **Then** only events visible to their audience appear.
- **Given** a member belongs to a private group, **When** My Group opens, **Then** permitted group details appear only to that member.
- **Given** a serving assignment exists, **When** My Schedule opens, **Then** the member can respond according to policy.

### S12-04 — Accessibility and responsive review
**As a** user with varied device/accessibility needs, **I want** core workflows to be accessible, **so that** I can use Shepherd independently.
- **Given** keyboard navigation is used, **When** moving through core screens, **Then** focus is logical, visible and all actions operable.
- **Given** a screen reader encounters a form, **When** fields/errors are read, **Then** labels, required state and errors are announced.
- **Given** a phone viewport is used, **When** core workflows open, **Then** content reflows without ordinary page-level horizontal scrolling.
- **Given** a chart is displayed, **When** read accessibly, **Then** a text summary or data table is available.

## Sprint 13 — Security, audit and production readiness
**Outcome:** controlled pilot readiness.

### S13-01 — Audit sensitive actions
**As an** auditor, **I want** traceable history, **so that** changes and approvals can be investigated.
- **Given** a protected record is created/changed/archived/exported, **When** the action succeeds, **Then** actor, tenant, action, resource and timestamp are recorded.
- **Given** a financial transaction is reversed, **When** saved, **Then** original and reversal are linked.
- **Given** a user attempts to edit audit history, **When** requested, **Then** the action is denied.
- **Given** audit metadata could contain private notes, **When** recorded, **Then** note content is not copied into general logs.

### S13-02 — Retention, export and erasure
**As an** administrator, **I want** controlled data lifecycle workflows, **so that** privacy requests are handled responsibly.
- **Given** a data copy is approved, **When** generated, **Then** permitted personal data is exported in a documented format.
- **Given** erasure is requested, **When** reviewed, **Then** legally retained financial/audit records are not automatically deleted.
- **Given** anonymization is approved, **When** run, **Then** direct identifiers are removed while approved historical aggregates remain.
- **Given** lifecycle actions run, **When** completed, **Then** they are audited.

### S13-03 — Backups and recovery
**As a** platform operator, **I want** tested backups, **so that** records can be recovered.
- **Given** production data changes, **When** backup schedule runs, **Then** encrypted backups are created under retention policy.
- **Given** a backup is created, **When** integrity checks run, **Then** failures alert operators.
- **Given** a restore exercise occurs, **When** completed, **Then** database and object storage consistency are verified and RPO/RTO measured.

### S13-04 — Pilot onboarding
**As a** church administrator, **I want** a guided readiness checklist, **so that** the church can adopt Shepherd safely.
- **Given** a new tenant is onboarded, **When** setup begins, **Then** church, campuses, roles, people import, funds, ministries and services are covered.
- **Given** imported data is reviewed, **When** the church approves it, **Then** broader staff access can be enabled.
- **Given** pilot launch is approved, **When** readiness is checked, **Then** permissions, backups, finance workflow, safeguarding access and support contacts are verified.

## Sprint 14 — Integrations and advanced capabilities (post-MVP)
**Outcome:** controlled interoperability.

### S14-01 — Online giving integration
**As a** donor, **I want** secure online giving, **so that** I can contribute through a payment provider.
- **Given** checkout begins, **When** a fund and amount are selected, **Then** a pending contribution intent is created.
- **Given** a verified payment webhook confirms success, **When** processed, **Then** contribution is posted exactly once.
- **Given** payment fails/cancels, **When** provider reports it, **Then** it is not counted as received.
- **Given** a webhook is repeated, **When** processed, **Then** idempotency prevents duplicate giving records.

### S14-02 — Calendar integration
**As a** ministry leader, **I want** approved events synchronized, **so that** teams see commitments in their calendar.
- **Given** an authorized calendar is connected, **When** an event is exported, **Then** only permitted details are shared.
- **Given** an event changes, **When** sync runs, **Then** the existing calendar item is updated rather than duplicated.
- **Given** the connection is revoked, **When** saved, **Then** future sync stops and credentials are invalidated.

### S14-03 — API and webhooks
**As an** integration developer, **I want** scoped APIs and signed webhooks, **so that** external tools can exchange approved data.
- **Given** an API credential is created, **When** scopes are selected, **Then** only those scopes are granted and the credential can be revoked.
- **Given** a client lacks scope or tenant context, **When** it requests data, **Then** access is denied.
- **Given** a webhook event occurs, **When** delivered, **Then** it is signed, retried with bounded backoff and has delivery history.
- **Given** a credential is revoked, **When** reused, **Then** access is denied.

### S14-04 — Saved views and advanced search
**As an** administrator, **I want** reusable filters, **so that** recurring operational work is faster.
- **Given** a user saves a filter, **When** reopened, **Then** it recalculates using current permissions.
- **Given** a field becomes unavailable, **When** a saved view opens, **Then** the user is told to update it.
- **Given** a user lacks access to a field, **When** building a filter, **Then** the field cannot be queried or inferred through counts.

# 6. Cross-cutting requirements

## Tenant isolation
Every tenant-owned record, query, job, export, notification, file and webhook must preserve tenant context. Never trust a browser-supplied tenant ID without verifying membership. Test guessed IDs and cross-tenant references.

## Data integrity
Use database constraints for invariants; transactions for multi-record writes; idempotency for imports, payment webhooks and retried jobs. Financial values use fixed-precision decimal/numeric types, never floating point. Preserve history with effective dates. Store timestamps consistently and display in church/campus timezone.

## Background jobs
Queue email, imports, exports, report generation, media processing, reminders and webhook delivery. Jobs must be retry-safe, observable and tenant-aware. Never expose sensitive details in job failure messages or logs.

## Audit
Audit authentication/security events, role changes, sensitive profile access where policy requires, membership/disciple changes, care access, finance posting/approval/reversal/reconciliation/export, sermon publication, bulk communication, imports/exports/erasure and settings changes.

## Privacy
Collect only necessary data. Record communication consent with source/time/version. Respect do-not-contact. Provide controlled export, retention and erasure workflows. Do not include care/safeguarding notes in ordinary exports, notifications or activity feeds.

# 7. Non-functional requirements

| ID | Area | Requirement |
|---|---|---|
| NFR-01 | Availability | Set a production SLO; initial recommendation 99.5% monthly excluding planned maintenance |
| NFR-02 | Performance | Target p95 under 500 ms for common page requests at expected pilot load, excluding external providers |
| NFR-03 | Search | Target p95 under 1 second for normal directory search at expected tenant size |
| NFR-04 | Scale | Pagination, indexes, queues and object storage support growth to multi-campus churches |
| NFR-05 | Security | HTTPS, secure cookies, password hashing, CSRF protection, rate limiting, validation and output encoding |
| NFR-06 | Authorization | Server-side least privilege on every resource/action |
| NFR-07 | Privacy | Data minimization, consent, retention and export workflows |
| NFR-08 | Observability | Structured logs, request IDs, error tracking, metrics and tracing where supported |
| NFR-09 | Backup | Encrypted database/object backups and tested restore procedure |
| NFR-10 | Recovery | Define RPO/RTO before production |
| NFR-11 | Portability | Documented exports and portable object storage |
| NFR-12 | Localization | Timezone, locale, date/number formats and translation-ready UI |
| NFR-13 | Maintainability | Automated critical-path tests, documented domain rules and reviewed migrations |
| NFR-14 | Compatibility | Current stable major desktop browsers and current mobile browsers |
| NFR-15 | Accessibility | Aim for WCAG 2.2 AA on core workflows |
| NFR-16 | Durability | Financial writes acknowledged only after safe commit |
| NFR-17 | File safety | MIME/size validation, access controls and malware scanning where available |

# 8. UI design system

**Visual direction:** warm editorial minimalism; welcoming, calm and professional rather than generic ERP.

Suggested tokens (validate contrast before implementation):
- Forest `#174B3A` — sidebar and primary actions.
- Deep forest `#10382D` — active/hover.
- Sage `#DCE9DE` — soft backgrounds.
- Antique gold `#C6A04A` — restrained highlights.
- Ivory `#F7F5EF` — application canvas.
- White `#FFFFFF` — cards.
- Ink `#1E2924` — main text.
- Muted `#66736C` — secondary text.
- Border `#E4E7E1` — dividers.

Use one consistent line-icon family, readable sans-serif UI typography, restrained shadows and clear spacing. Never rely on color alone for status.

**Global desktop shell:** left sidebar; top bar with church/campus selector, global search, quick-create, notifications and user menu; page title/breadcrumb/action row; content grid. Permission-aware navigation is helpful but does not replace server authorization.

**Primary navigation:** Dashboard, People, Discipleship, Groups, Ministries, Events & Attendance, Sermons, Finances, Care, Communications, Reports, Documents, Settings.

**Shared patterns:** list pages have search/filter/primary action/pagination; detail pages have identity header/tabs/activity; forms have grouped fields and inline errors; destructive actions confirm; archive instead of delete; empty/loading/error states are designed; tables become cards on small screens; focus is visible and keyboard-operable.

# 9. UI screen inventory

The generated visual board is a direction reference, not a pixel-perfect specification. The Markdown file references `shepherd-ui-design-board.png` in the same folder.

![Shepherd UI design board](../design/shepherd-ui-design-board.png)

## Authentication and onboarding
- **UI-01 Sign in:** centered logo, email/password, show password, reset link, generic error and disabled-account states.
- **UI-02 Accept invitation:** church/inviter context, invited email, name/password, expired/revoked state.
- **UI-03 Setup wizard:** church profile → campus → timezone/currency → admin → roles → review/finish; save and resume.

## Dashboard
- **UI-04 Main dashboard:** welcome, campus/date filters, people/attendance/groups/events/follow-up KPIs, attendance trend, upcoming events, tasks and recent permitted activity. Finance widgets only for authorized users.
- **UI-05 Dashboard customization:** choose/reorder available widgets, defaults and reset; inaccessible data widgets never offered.

## People and membership
- **UI-06 People directory:** search; status/campus/ministry/group filters; person/status/contact/last activity columns; permission-aware bulk actions.
- **UI-07 Add person:** basic details, contact, household, church connection, consent; optional fields and duplicate warning.
- **UI-08 Person profile:** avatar/name/status/actions; tabs Overview, Journey, Household, Groups & Ministries, Attendance, Discipleship, Giving (gated), Notes (gated), Activity.
- **UI-09 Edit person:** grouped fields, staff-managed field indicators, pending self-service changes and unsaved-change warning.
- **UI-10 Household detail:** household address, member cards, relationship labels, primary contact and dated history.
- **UI-11 Visitor follow-up board:** configurable pipeline, owner/due date, campus/date filters, overdue indicators and accessible status changes.
- **UI-12 Visitor follow-up detail:** consent state, visit history, owner, contact timeline, next action and do-not-contact state.
- **UI-13 Membership journey:** milestone timeline, current status, completion controls, change history and reasons.
- **UI-14 People import:** upload, column mapping, preview, duplicate review, validation errors and commit summary.

## Discipleship
- **UI-15 Discipleship overview:** active pathways, pending reviews, upcoming mentor actions, filters and aggregate-first view.
- **UI-16 Pathway library:** pathway cards/list, status, steps, participants, create and preview.
- **UI-17 Pathway builder:** metadata, ordered step editor, type/guidance/resources/duration/completion criteria, version/publish and preview.
- **UI-18 Participant pathway:** participant/mentor, ordered steps, status/owner/due date, notes visibility and pause/transfer/close.
- **UI-19 Mentoring relationships:** mentor/participant list, capacity, cadence, assignment drawer and reassignment history.

## Groups, ministries and volunteers
- **UI-20 Groups directory:** search, type/campus/leader/schedule filters, group cards and capacity.
- **UI-21 Group detail:** leader/schedule/location; tabs Overview, Members, Meetings, Attendance, Resources.
- **UI-22 Group meeting/attendance:** date/topic/scripture, roster, quick status controls, visitor action and submission history.
- **UI-23 Ministries directory:** ministry cards/tree, leader, campus, teams and status.
- **UI-24 Ministry detail:** purpose/leader; Teams, Members, Schedule, Events, Requirements, Activity.
- **UI-25 Team roster:** person, role, start date, availability, onboarding and add/assign actions.
- **UI-26 Volunteer schedule:** calendar/list, event/team/role filters, conflicts, accept/decline/swap and publish.
- **UI-27 Volunteer onboarding:** requirement checklist, due dates, reviewer and restricted safeguarding items.

## Events and attendance
- **UI-28 Events calendar:** month/week/agenda, campus/category filters, event status and create action.
- **UI-29 Event detail:** time/timezone/location/organizer; Overview, Registrations, Attendance, Volunteers, Documents, Activity.
- **UI-30 Event editor:** details, schedule/location, registration, audience, notifications, attachments and preview.
- **UI-31 Registration list:** registrant/status/guest count/payment state, filters, waitlist, check-in and export.
- **UI-32 Check-in station:** high-contrast tablet interface, fast search, large check-in action and duplicate warning.
- **UI-33 Service management:** recurring definitions, campus/venue/time, future occurrences and linked teams/attendance.

## Sermons
- **UI-34 Sermon library:** search title/speaker/scripture/topic, series cards, sermon list and status filters.
- **UI-35 Sermon editor:** title/speaker/date/service/series/scripture/topics/summary/outline, visibility and publish.
- **UI-36 Sermon detail:** title/speaker/scripture, media player/link, permitted notes, related series and attachments.
- **UI-37 Series detail:** artwork, description, date range, ordered sermons and visibility preview.
- **UI-38 Media manager:** thumbnails, type/size/upload date/linked record, upload state, access and version actions.

## Finance
- **UI-39 Finance dashboard:** date/currency, income/expenses/net/fund balances, trends, recent transactions and budget alerts.
- **UI-40 Giving list:** date/reference/channel/fund/amount/donor-or-anonymous/receipt; filters and record/reversal actions.
- **UI-41 Record giving:** dates, amount/currency, donor or anonymous, channel/reference, split fund allocations, batch and receipt preview.
- **UI-42 Giving batch:** contribution rows, totals by fund/channel, variance and close action.
- **UI-43 Expense list:** payee/description/date/fund/category/amount/status/requester and approval queue.
- **UI-44 Expense detail/approval:** receipt, approval timeline, approve/reject/request info, payment and self-approval warning.
- **UI-45 Budgets:** fiscal period, planned/actual/remaining/variance and revision history.
- **UI-46 Fund management:** fund code/purpose/restriction/balance, archive and historical transaction warning.
- **UI-47 Financial reports:** report selector, filters, export preview, currency/range and generation status.
- **UI-48 Bank reconciliation:** statement upload, parsed lines, suggested matches, unmatched/ambiguous tabs and close.

## Care and communications
- **UI-49 Care dashboard:** assigned cases, due follow-ups/reviews, restricted-access indicator and no sensitive preview.
- **UI-50 Care case detail:** restriction label, owner/status/review date, notes/actions, reassignment and access history.
- **UI-51 Prayer request inbox:** request date/audience/review status, restricted review/approve/decline and withdrawn state.
- **UI-52 Announcements list:** draft/scheduled/published/expired, audience, date and create.
- **UI-53 Announcement editor:** title/body/audience/channel/schedule/expiry/attachments/approval and preview.
- **UI-54 Email composer:** audience builder, recipient/exclusion preview, subject/body/template, test-send, approval and send confirmation.
- **UI-55 Notification center:** unread/read, grouped items, mark-all-read, preferences and safe inaccessible-target state.

## Reports, documents and settings
- **UI-56 Reports hub:** categories, descriptions, favorites/recent and permission-aware availability.
- **UI-57 Report builder:** type, range, filters, columns/grouping, preview, save/export.
- **UI-58 Task center:** My Tasks/Assigned by Me/Team, list/board, owner/due/priority/status.
- **UI-59 Task detail:** description, owner, due date, related record, activity, reassign/complete.
- **UI-60 Document library:** folders, search/tags, grid/list, upload, link-to-record and retention.
- **UI-61 User management:** user/email/status/role/campus/last login, invite/deactivate/resend.
- **UI-62 Role editor:** permission groups, scope, sensitive warnings and effective-access preview.
- **UI-63 Church settings:** church profile, campuses, locale/timezone/currency/fiscal year and workflow configuration.
- **UI-64 Integrations:** provider state, connect/revoke, permissions, last sync and errors.
- **UI-65 Audit log:** actor/resource/action/date filters, safe before/after summaries and export gating.
- **UI-66 Account preferences:** profile, password/security, MFA when supported, sessions, notifications and accessibility.

# 10. Responsive behavior

- **Desktop:** full sidebar, readable data tables, multi-column dashboards and side previews.
- **Tablet:** collapsible navigation; responsive table cards; large attendance/check-in targets.
- **Mobile:** compact navigation; one-column forms; profile tabs become scrollable/dropdown; no hover-only actions. Prioritize person search, contact view, attendance, schedule, task response, events and prayer request.

# 11. Conceptual route map

```text
/auth/{login,forgot-password,reset-password,invitation}
/app/dashboard
/app/people/{new,person,person/edit,import}
/app/visitors/{follow-up,person}
/app/membership/{settings,milestones}
/app/discipleship/{overview,pathways,assignments,mentoring}
/app/groups/{directory,group,meetings,attendance}
/app/ministries/{directory,ministry,teams,volunteers}
/app/events/{calendar,event,registrations,attendance,services}
/app/sermons/{library,sermon,series,media}
/app/finance/{dashboard,giving,batches,expenses,budgets,funds,reports,reconciliation}
/app/care/{cases,case,prayer-requests}
/app/communications/{announcements,campaigns,notifications}
/app/{tasks,reports,documents}
/app/settings/{church,campuses,users,roles,membership,finance,integrations,audit,account}
/portal/{home,profile,events,groups,schedule,giving-statements,prayer-requests}
```

Exact routes must follow the pinned Laravel Go conventions.

# 12. Conceptual data model

**Tenant/identity:** churches, campuses, users, church_user_memberships, roles, permissions, role_permissions, user_role_assignments, invitations.

**People:** people, person_contact_methods, person_addresses, households, household_memberships, person_relationships, person_status_history, membership_milestones, communication_consents, person_notes, person_activity_events.

**Visitors/disciple:** visitor_visits, follow_up_assignments, follow_up_interactions, discipleship_pathways, pathway_versions, discipleship_steps, discipleship_assignments, step_progress, mentoring_relationships, mentoring_meetings.

**Groups/ministries/events:** groups, group_memberships, group_meetings, group_attendance, ministries, teams, team_memberships, volunteer_availability, serving_schedules, serving_assignments, services, service_occurrences, events, event_registrations, attendance_sessions, attendance_entries.

**Sermons:** sermons, sermon_series, sermon_series_items, scripture_references, topics, sermon_topics, media_assets, media_links.

**Finance:** funds, giving_transactions, giving_allocations, giving_batches, deposits, expenses, expense_approvals, expense_payments, budgets, budget_lines, financial_periods, bank_statement_imports, bank_statement_lines, reconciliation_matches, financial_reversals, receipts.

**Care/comms:** care_cases, care_case_access, care_case_notes, care_follow_up_actions, prayer_requests, prayer_request_reviews, announcements, communication_campaigns, communication_recipients, communication_deliveries, notification_preferences, notifications.

**Shared:** tasks, task_assignments, documents, document_collections, document_versions, audit_events, imports, exports, integration_connections, api_credentials, webhook_endpoints, webhook_deliveries.

**Modeling rules:** tenant key and composite indexes on tenant-owned tables; foreign keys for critical relationships; explicit status history; archive operational records; immutable posted financial entries with reversal records; derived reports must be rebuildable; care/safeguarding data separately permissioned; file binaries in object storage; scripture references structured by canon/book/chapter/verse range.

# 13. Laravel Go implementation guidance

Follow the generated Laravel Go scaffold and current version-matched documentation. A possible resource-oriented organization is:

```text
bootstrap/ routes/ handlers/
  people/ households/ visitors/ discipleship/ groups/
  ministries/ events/ sermons/ finance/ care/ communications/
models/ services/ jobs/ events/ listeners/ workflows/
commands/ database/migrations/ database/seeders/
resources/js/pages/ resources/js/components/
tests/feature/ tests/unit/
```

- Keep handlers focused on HTTP, validation, authorization and response composition.
- Keep domain rules cohesive; avoid speculative repository abstractions.
- Use typed validation and explicit service dependencies as supported by the framework version.
- Use transactions for multi-record invariants.
- Queue imports, exports, media, reminders, reports and delivery.
- Use durable workflows only for long-lived processes needing persisted progress.
- Build explicit permission-filtered page props; never serialize entire models blindly.
- Test actual HTTP behavior and authorization boundaries.
- Pin framework versions and review upstream changes before upgrades.

**Testing strategy:** unit tests for transitions, allocations, approvals and recurrence; feature tests for CRUD, tenant isolation and permissions; integration tests for mail/storage/payments/webhooks; job tests for retry/idempotency; import/export tests; security tests for IDOR and privilege escalation; accessibility review; load tests for directory, attendance and reports.

# 14. MVP and release gates

**Recommended MVP**
- Tenant/church setup, authentication, roles.
- People and households.
- Visitor follow-up and membership milestones.
- Groups and basic ministries/teams.
- Services/events and attendance.
- Sermon library.
- Basic funds, giving and expense recording with audit.
- Basic dashboards/reports, backups and exports.

**Release 1.1:** discipleship pathways, mentoring, volunteer scheduling, budgets, reconciliation, communications, member portal and document improvements.

**Release 1.2+:** pastoral care, prayer workflows, safeguarding incident module after policy review, online giving, calendar integration, API/webhooks and advanced analytics.

**Pilot gates:** tenant isolation tests pass; role/permission tests pass; finance correction/reversal verified; backup restore tested; sensitive care data absent from search/exports/logs/notifications; imports tested on real samples; accessibility reviewed; church privacy/safeguarding/finance procedures approved; support and rollback documented.

# 15. Definition of Ready / Done

**Ready:** user problem clear; Given/When/Then testable; permissions and tenant scope identified; data ownership known; UI loading/empty/error/success states considered; dependencies and migration impact known; sensitive-data/audit impact reviewed; estimable.

**Done:** acceptance criteria pass; server-side authorization and tenant isolation tested; validation/error states complete; audit events present; tests added; responsive and keyboard accessible; logs contain no secrets/sensitive care content; docs/migrations updated; review complete and CI green.

# 16. Risks

| Risk | Mitigation |
|---|---|
| Scope too large | Protect MVP and release incrementally |
| Pastoral data leak | Separate restricted domain, least privilege, access audit, safe notifications |
| Financial tampering | Immutable posted entries, reversals, approvals and audit |
| Duplicate people | Canonical person, matching and import review |
| Tenant leakage | Central tenant context and adversarial tests |
| Workflow differences | Configurable stages, labels and approval policies |
| Framework beta changes | Pin version, isolate dependencies and test upgrades |
| Bad migration | Preview, row errors, idempotency and pilot |
| Legal uncertainty | Jurisdiction-specific professional review |
| Spiritual metrics misused | Operational metrics only; no spiritual ranking |

# 17. Open product questions

1. SaaS, self-hosted or both?
2. First pilot church size and campus count?
3. Initial country/legal jurisdiction?
4. Member portal in MVP?
5. Online giving in MVP or manual recording first?
6. Ministry ledger or formal double-entry accounting?
7. Church-specific membership/baptism milestones?
8. Which sample pathways should be supplied?
9. Safeguarding rules for minors, volunteers and care?
10. First email/SMS providers?
11. Existing data sources and import formats?
12. Bible translations/scripture formats?
13. Public, member-only or both sermon visibility?
14. Initial languages?
15. Fiscal year and reporting conventions?

# 18. Repository tracking

Suggested files:

```text
docs/
  product/
    shepherd-product-requirements.md
    decisions.md
    domain-glossary.md
    permission-matrix.md
    data-classification.md
    release-plan.md
  design/
    shepherd-ui-design-board.png
```

Suggested labels: `module:foundation`, `module:people`, `module:discipleship`, `module:groups`, `module:ministries`, `module:events`, `module:sermons`, `module:finance`, `module:care`, `module:communications`, `module:reports`, `module:portal`, `type:story`, `type:technical`, `type:design`, `type:security`, `priority:p0/p1/p2`, `status:needs-refinement`.

Use IDs such as `S2-01`, `S8-04` and `UI-32` in issue titles. Epic = sprint/module outcome; story = user-visible capability; tasks = backend, frontend, data, tests, accessibility, docs and deployment.

# 19. References

- [Laravel Go announcement](https://laravel.com/blog/introducing-laravel-for-go)
- [Laravel Go application repository](https://github.com/laravel/go)
- [Laravel Go framework repository](https://github.com/laravel/go-framework)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

---

**End of specification.** Treat this as a living baseline: record decisions and update story criteria when the pilot reveals new requirements.
