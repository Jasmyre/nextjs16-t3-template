# Nortech Operations Hub
## Product Requirements Document (PRD) & Software Requirements Specification (SRS)

**Project Name:** Nortech Operations Hub  
**Organization:** Nortech Services  
**Product Type:** Internal Business Operations & Revenue Automation Platform  
**Version:** 1.0.0  
**Status:** Proposed  
**Document Date:** December 10, 2026  
**Primary Integration:** Service Fusion API  
**Primary Industry:** Commercial Refrigeration  

---

# 1. Executive Summary

## 1.1 Project Overview

Nortech Operations Hub is an internal business intelligence, customer engagement, and revenue automation platform designed to improve Nortech's operational efficiency and increase its revenue opportunities.

The platform will integrate with Service Fusion, which currently serves as the primary system for managing customers, jobs, estimates, invoices, technicians, equipment, and other field service operations.

Rather than replacing Service Fusion, Nortech Operations Hub will extend its capabilities by providing additional tools for:

- Revenue recovery and estimate follow-ups.
- Customer relationship management.
- Automated customer communication.
- Customer reactivation campaigns.
- Review and reputation management.
- Revenue analytics and business intelligence.
- Equipment and maintenance tracking.
- AI-powered business insights.

The primary objective is to identify missed revenue opportunities, reduce manual administrative work, improve customer retention, and provide management with better visibility into business performance.

## 1.2 Core Business Objective

The platform should help Nortech answer five important business questions:

1. Which potential customers or estimates are we failing to follow up with?
2. Which customers have outstanding invoices or unresolved financial obligations?
3. Which previous customers could generate additional business?
4. Which jobs, customers, and services generate the most revenue?
5. What actions can the company take to increase revenue and improve customer retention?

## 1.3 Product Vision

Build a centralized business platform that turns Nortech's existing operational data into actionable business opportunities.

**Product philosophy:**

Service Fusion manages the operational side of the business. Nortech Operations Hub identifies opportunities, automates customer engagement, and helps management make better decisions.

---

# 2. Business Goals and Success Metrics

## 2.1 Primary Goals

| Goal | Description |
|---|---|
| Increase revenue | Recover potential revenue from unapproved estimates and inactive customers. |
| Improve follow-ups | Reduce missed opportunities through automated reminders. |
| Improve customer retention | Encourage repeat business through targeted communication. |
| Reduce manual work | Automate repetitive administrative processes. |
| Improve visibility | Provide management with centralized business analytics. |
| Improve customer experience | Deliver timely and consistent communication. |

## 2.2 Key Performance Indicators (KPIs)

The platform should measure the following:

### Revenue Metrics

- Total revenue.
- Revenue by month.
- Revenue by service category.
- Revenue by customer.
- Average job value.
- Revenue recovered through follow-up campaigns.
- Estimated potential revenue from pending estimates.

### Sales Metrics

- Total estimates created.
- Approved estimates.
- Unapproved estimates.
- Declined estimates.
- Estimate conversion rate.
- Average time to estimate approval.
- Follow-up response rate.

### Customer Metrics

- Total customers.
- New customers.
- Returning customers.
- Inactive customers.
- Customer reactivation rate.
- Customer lifetime value (estimated).

### Operational Metrics

- Total jobs.
- Completed jobs.
- Open jobs.
- Cancelled jobs.
- Jobs by status.
- Jobs by technician.
- Average job completion time.

### Engagement Metrics

- SMS messages sent.
- Email messages sent.
- Delivery rate.
- Response rate.
- Campaign conversion rate.
- Review requests sent.
- Customer feedback received.

## 2.3 Success Criteria

The initial implementation should be considered successful when:

- Service Fusion data can be synchronized reliably.
- Management can view important business metrics in one dashboard.
- Pending estimates can be identified automatically.
- Follow-up campaigns can be configured and tracked.
- Customer reactivation opportunities can be identified.
- Automation activity is logged and auditable.
- The system does not create duplicate customers or duplicate messages.
- Staff can use the platform without requiring technical assistance.

---

# 3. Scope and Product Modules

The platform will consist of the following modules.

| Module | Priority | Description |
|---|---|---|
| Dashboard | P0 | Centralized business overview. |
| Service Fusion Integration | P0 | Connect and synchronize operational data. |
| Estimate Recovery | P0 | Identify and follow up on pending estimates. |
| Customer Management | P0 | View, search, segment, and analyze customers. |
| Automation Engine | P1 | Configure automated workflows. |
| Customer Reactivation | P1 | Identify and contact inactive customers. |
| Invoice Monitoring | P1 | Monitor outstanding invoices. |
| Revenue Analytics | P1 | Analyze revenue and business performance. |
| Communication Center | P1 | Manage customer communications. |
| Review Management | P2 | Request and monitor customer feedback. |
| Equipment Management | P2 | Track equipment history and maintenance opportunities. |
| AI Business Assistant | P2 | Generate business insights and answer questions. |
| Administration | P0 | Manage users, permissions, integrations, and settings. |

Priority definitions:

- P0: Required for the initial MVP.
- P1: Important for the next development phase.
- P2: Future enhancement.

---

# 4. User Roles and Permissions

The platform should support role-based access control (RBAC).

## 4.1 Administrator

Full system access.

Permissions:

- Manage users.
- Configure integrations.
- Manage automation workflows.
- View all business data.
- Configure communication providers.
- Access system logs.
- Manage application settings.

## 4.2 Management

Business owners and management personnel.

Permissions:

- View business dashboard.
- Access revenue analytics.
- View customer information.
- Review estimates and invoices.
- Monitor campaigns.
- View automation reports.
- Access AI-generated insights.

## 4.3 Office Staff

Personnel responsible for customer communication and administrative tasks.

Permissions:

- View customer records.
- Monitor pending estimates.
- Manage follow-up tasks.
- Send approved communications.
- View job information.
- Manage customer feedback.

## 4.4 Read-Only User

Personnel who only need access to business information.

Permissions:

- View permitted dashboards.
- View customer and job information.
- View reports.

They cannot modify records or configure automations.

---

# 5. Functional Requirements

## 5.1 Dashboard Module

**Purpose:** Provide a centralized overview of Nortech's business performance.

### Features

1. Display total revenue for the selected period.
2. Display total jobs.
3. Display completed and open jobs.
4. Display pending estimates.
5. Display outstanding invoices.
6. Display inactive customers.
7. Display estimate conversion rate.
8. Display revenue trends.
9. Display recent activities.
10. Display revenue recovery opportunities.

### Dashboard Filters

- Today.
- This week.
- This month.
- Last month.
- This quarter.
- This year.
- Custom date range.

### Dashboard Widgets

| Widget | Information |
|---|---|
| Revenue Overview | Total revenue for the selected period. |
| Jobs Overview | Total jobs grouped by status. |
| Estimate Pipeline | Estimates grouped by status. |
| Revenue Opportunities | Potential value of pending estimates. |
| Outstanding Invoices | Unpaid or overdue invoice amounts. |
| Customer Activity | New, returning, and inactive customers. |
| Revenue Trend | Revenue over time. |
| Recent Activities | Latest system and automation events. |

All financial figures must clearly distinguish actual revenue, estimated revenue, invoiced amounts, and collected payments.

The system must not treat an estimate as earned revenue.

---

## 5.2 Service Fusion Integration

**Purpose:** Establish a reliable connection between Nortech Operations Hub and Service Fusion.

### Integration Requirements

- Connect using the official Service Fusion API.
- Authenticate using the supported OAuth 2.0 authorization flow.
- Store credentials securely.
- Synchronize supported Service Fusion resources.
- Handle pagination.
- Handle API errors and rate limits.
- Record synchronization history.
- Support manual synchronization.
- Support scheduled synchronization.
- Prevent duplicate records.
- Detect updated and deleted records where the API supports it.

### Data Resources

| Service Fusion Resource | Local Usage |
|---|---|
| Customers | Customer profiles and segmentation. |
| Jobs | Job history and revenue analytics. |
| Estimates | Estimate recovery and sales tracking. |
| Invoices | Financial monitoring. |
| Technicians | Technician performance reporting. |
| Equipment | Equipment history and maintenance opportunities. |
| Calendar Tasks | Administrative and follow-up activities. |
| Availability | Scheduling-related insights. |

### Synchronization Strategy

The system should use scheduled synchronization initially.

Suggested schedule:

| Resource | Suggested Frequency |
|---|---|
| Customers | Every 30 minutes |
| Jobs | Every 15 minutes |
| Estimates | Every 15 minutes |
| Invoices | Every 30 minutes |
| Technicians | Every 6 hours |
| Equipment | Every 6 hours |
| Calendar Tasks | Every 30 minutes |

These are initial configuration suggestions, not confirmed API limits.

The synchronization engine should:

1. Retrieve the last successful synchronization timestamp.
2. Request records modified since the previous synchronization, if supported.
3. Process records using pagination.
4. Match records using their Service Fusion IDs.
5. Insert new records.
6. Update existing records.
7. Record synchronization errors.
8. Update the last successful synchronization timestamp.

If incremental synchronization is unavailable for a resource, use a periodic reconciliation strategy.

### Important Integration Rule

Service Fusion must remain the primary source of truth for operational records.

Nortech Operations Hub should not silently modify operational records.

Any future write-back functionality must use explicitly supported API operations and should include appropriate permissions and audit logs.

---

## 5.3 Customer Management Module

**Purpose:** Provide an enhanced customer intelligence layer.

### Features

- Customer directory.
- Customer search.
- Customer profiles.
- Customer activity history.
- Job history.
- Estimate history.
- Invoice history.
- Equipment associated with customers.
- Customer segmentation.
- Customer engagement history.
- Customer notes and internal tags.

### Customer Segmentation

Customers should be grouped based on configurable criteria.

Suggested segments:

- New customers.
- Active customers.
- Returning customers.
- Inactive customers.
- High-value customers.
- Customers with pending estimates.
- Customers with outstanding invoices.
- Customers eligible for maintenance reminders.

### Customer Profile

Each customer profile should display:

- Customer name.
- Company name, if applicable.
- Contact information.
- Service address.
- Total completed jobs.
- Total invoiced amount.
- Total collected amount, when available.
- Pending estimates.
- Outstanding invoices.
- Last service date.
- Associated equipment.
- Communication history.

Customer lifetime value must be calculated using clearly documented financial definitions and available payment data.

---

## 5.4 Estimate Recovery Module

**Priority:** P0

**Purpose:** Identify unapproved estimates and convert potential opportunities into actual jobs.

This is the primary revenue recovery feature of the MVP.

### Features

1. Retrieve estimates from Service Fusion.
2. Identify estimates requiring follow-up.
3. Categorize estimates by age and status.
4. Display estimate amounts.
5. Display customer contact details.
6. Track previous follow-up attempts.
7. Create follow-up tasks.
8. Send SMS messages.
9. Send email messages.
10. Track customer responses where supported.
11. Record follow-up outcomes.
12. Measure recovered revenue.

### Estimate Categories

| Category | Suggested Condition |
|---|---|
| Recently Created | Created within 3 days. |
| Needs Follow-Up | No approval after 3 days. |
| Follow-Up Due | No response after 7 days. |
| Long Pending | No approval after 14 days. |
| Aging Opportunity | No approval after 30 days. |
| Approved | Estimate approved. |
| Declined | Estimate declined. |
| Converted | Associated job successfully created or identified. |

Actual categories must respect Service Fusion's available estimate statuses.

### Follow-Up Workflow

Example:

- Day 0: Estimate created.
- Day 2: First follow-up.
- Day 5: Second follow-up.
- Day 10: Final follow-up.
- Day 14: Assign manual review if still unresolved.

These intervals must be configurable.

### Example SMS Template

Hi {{customer_first_name}},

We wanted to follow up on the estimate we sent for your refrigeration service.

Please let us know if you have any questions or would like to proceed.

Thank you,  
Nortech Services

### Automation Conditions

Do not send a follow-up if:

- The estimate has already been approved.
- The estimate has been declined.
- The estimate has been converted into a job.
- The customer has opted out.
- The estimate is marked as cancelled or otherwise ineligible.
- A recent follow-up has already been sent.

### Estimate Recovery Analytics

Track:

- Total pending estimates.
- Total pending estimate value.
- Estimates requiring follow-up.
- Follow-ups sent.
- Customer responses.
- Approved estimates after follow-up.
- Recovered estimated value.
- Conversion rate.

**Recovered revenue should only be counted when the estimate is linked to an approved or converted job and the financial definition is satisfied.**

---

## 5.5 Customer Reactivation Module

**Priority:** P1

**Purpose:** Identify previous customers who may need additional refrigeration services.

### Features

- Identify inactive customers.
- Group customers by last service date.
- Segment customers by previous service history.
- Create reactivation campaigns.
- Send email and SMS campaigns.
- Track campaign performance.
- Track resulting inquiries and jobs.

### Suggested Customer Segments

| Segment | Suggested Condition |
|---|---|
| Recently Inactive | No completed job in 90 days. |
| Inactive | No completed job in 180 days. |
| Long-Term Inactive | No completed job in 365 days. |
| High-Value Inactive | High historical revenue and no recent service. |
| Maintenance Opportunity | Customer has equipment potentially due for maintenance. |

These are initial rules and should be configurable.

### Example Campaign

**Campaign:** Commercial Refrigeration Maintenance Reminder

Subject: Is Your Commercial Refrigeration Equipment Due for Maintenance?

Hi {{customer_first_name}},

Regular maintenance can help keep your refrigeration equipment operating reliably.

Nortech Services would be happy to assist with your equipment maintenance needs.

Contact us to discuss scheduling a service visit.

Thank you,  
Nortech Services

### Campaign Analytics

- Customers targeted.
- Messages sent.
- Messages delivered.
- Responses received.
- New inquiries.
- Jobs generated.
- Attributed revenue.

---

## 5.6 Invoice Monitoring Module

**Priority:** P1

**Purpose:** Identify outstanding customer balances and improve payment follow-ups.

### Features

- Retrieve invoices.
- Display invoice amounts.
- Display invoice status.
- Identify unpaid invoices.
- Identify overdue invoices.
- Categorize invoices by age.
- Create payment follow-up tasks.
- Send payment reminders where authorized.
- Track reminder history.

### Invoice Aging Categories

| Category | Age |
|---|---|
| Current | Not yet overdue. |
| 1–30 Days | 1 to 30 days overdue. |
| 31–60 Days | 31 to 60 days overdue. |
| 61–90 Days | 61 to 90 days overdue. |
| 90+ Days | More than 90 days overdue. |

### Important Rules

- Respect actual invoice due dates.
- Do not assume every unpaid invoice is overdue.
- Exclude paid or voided invoices.
- Do not automatically send payment reminders without an approved business policy.
- Never collect or store credit card information directly in this module.

---

## 5.7 Communication Center

**Priority:** P1

**Purpose:** Centralize customer communication through supported channels.

### Supported Channels

- SMS.
- Email.
- Future integration with voice and other communication providers.

### Features

- Message templates.
- Customer communication history.
- Campaign messaging.
- Manual message sending.
- Scheduled messages.
- Delivery tracking.
- Failed message tracking.
- Opt-out management.
- Communication preferences.

### Message Templates

Templates should support variables:

- {{customer_first_name}}
- {{customer_last_name}}
- {{company_name}}
- {{estimate_number}}
- {{estimate_amount}}
- {{invoice_number}}
- {{invoice_amount}}
- {{job_number}}
- {{service_date}}

### Communication Rules

- Respect customer consent.
- Support SMS STOP requests and applicable unsubscribe requirements.
- Avoid duplicate messages.
- Record message status.
- Handle delivery failures.
- Prevent marketing campaigns from contacting opted-out customers.
- Separate transactional communications from promotional communications.

---

## 5.8 Automation Engine

**Priority:** P1

**Purpose:** Allow administrators to create and manage business automation workflows.

### Automation Structure

Each automation consists of:

1. Trigger.
2. Conditions.
3. Actions.
4. Delay or scheduling.
5. Execution tracking.

### Supported Triggers

- New customer detected.
- New estimate detected.
- Estimate remains unapproved.
- Estimate status changes.
- New job detected.
- Job status changes.
- Job completed.
- New invoice detected.
- Invoice becomes overdue.
- Customer becomes inactive.
- Scheduled date or time reached.

Triggers must only be enabled when the corresponding API data and event detection are supported.

### Supported Actions

- Send SMS.
- Send email.
- Create internal task.
- Assign follow-up.
- Add customer tag.
- Update local customer segment.
- Notify management.
- Start another automation.
- Generate an AI-assisted message draft.

### Example Automation

**Workflow:** Completed Job Review Request

Trigger:
- Job marked completed.

Conditions:
- Customer has valid contact information.
- Customer has not opted out.
- No review request has already been sent for this job.

Actions:
1. Wait for the configured delay.
2. Send customer satisfaction message.
3. If appropriate, send review invitation.
4. Record the result.
5. Update campaign analytics.

### Automation Safety

Every workflow must support:

- Enable and disable controls.
- Execution history.
- Retry handling.
- Duplicate prevention.
- Error reporting.
- Manual execution.
- Test or preview mode.

---

## 5.9 Review Management Module

**Priority:** P2

**Purpose:** Encourage customers to share feedback about completed Nortech services.

### Features

- Automated review invitations.
- Customer satisfaction surveys.
- Review request templates.
- Review request history.
- Feedback monitoring.
- Management notifications.

### Workflow

1. Service Fusion identifies a completed job.
2. Nortech Operations Hub synchronizes the job.
3. The system checks customer eligibility.
4. A satisfaction message is sent.
5. The customer receives the appropriate feedback or public review link.
6. The system records the interaction.

The application must not manipulate public reviews or offer incentives in exchange for positive reviews.

---

## 5.10 Equipment and Maintenance Management

**Priority:** P2

**Purpose:** Create additional service opportunities through equipment history and maintenance tracking.

### Features

- Equipment directory.
- Customer-to-equipment relationships.
- Equipment type and model.
- Equipment identification.
- Installation date, when available.
- Previous service history.
- Maintenance history.
- Maintenance reminder scheduling.
- Equipment-related customer segmentation.

### Example

A commercial customer has refrigeration equipment that was last serviced six months ago.

The system identifies the customer as a possible maintenance opportunity and creates a follow-up task.

Maintenance intervals must be configurable and based on actual equipment requirements and company policy.

---

## 5.11 Revenue Analytics Module

**Priority:** P1

**Purpose:** Help management understand the financial performance of the business.

### Reports

- Monthly revenue.
- Revenue by customer.
- Revenue by job.
- Revenue by technician.
- Revenue by service category.
- Average job value.
- Estimate conversion rate.
- Outstanding invoice totals.
- Revenue recovery.
- Customer retention.
- Campaign performance.

### Financial Definitions

The platform must distinguish:

- Estimate value: Proposed price.
- Job value: Value associated with a job.
- Invoice value: Amount billed.
- Collected revenue: Amount actually paid.
- Outstanding balance: Amount still owed.
- Recovered opportunity: Previously pending opportunity that later converted.

The system must never combine these figures without explicitly identifying the calculation.

### Report Export

Support:

- CSV export.
- PDF reports.
- Date-range filtering.
- Scheduled management reports.

---

## 5.12 AI Business Assistant

**Priority:** P2

**Purpose:** Allow management to ask questions about Nortech's business data using natural language.

### Example Questions

- How much revenue did we generate this month?
- Which estimates need follow-up?
- Which customers have the highest historical revenue?
- How many invoices are overdue?
- Which customers have not booked a service recently?
- Which campaigns generated the most jobs?
- What are our biggest revenue recovery opportunities?

### AI Capabilities

- Summarize business performance.
- Identify unusual trends.
- Generate weekly reports.
- Identify follow-up opportunities.
- Recommend customer segments.
- Draft customer communication.
- Explain dashboard metrics.

### AI Safety Requirements

- Use Nortech's synchronized business data as the factual source.
- Do not invent financial figures.
- Show the reporting period.
- Provide links to the underlying records where possible.
- Respect user permissions.
- Require human approval before sending messages or executing business actions.
- Do not expose customer information to unauthorized users.

---

# 6. User Interface and Navigation

## 6.1 Application Layout

The application should use a modern, responsive admin dashboard.

### Primary Navigation

1. Dashboard
2. Customers
3. Estimates
4. Jobs
5. Invoices
6. Revenue Opportunities
7. Campaigns
8. Automations
9. Communications
10. Analytics
11. AI Assistant
12. Settings

Navigation visibility must respect user permissions.

## 6.2 Dashboard Design

The dashboard should prioritize actionable information.

Recommended layout:

**Top Section**
- Revenue summary.
- Completed jobs.
- Pending estimates.
- Outstanding invoices.

**Middle Section**
- Revenue trends.
- Estimate pipeline.
- Job status overview.

**Bottom Section**
- Estimates needing follow-up.
- Inactive customer opportunities.
- Recent activities.
- Automation alerts.

## 6.3 Design Principles

- Clean and professional business interface.
- Responsive desktop, tablet, and mobile layouts.
- Clear visual hierarchy.
- Consistent spacing and typography.
- Accessible contrast.
- Light and dark themes.
- Searchable tables.
- Useful filters.
- Loading, empty, and error states.
- Confirmation dialogs for sensitive actions.
- Clear feedback after user actions.

The existing Nortech branding should be used consistently, including its approved logo and red brand elements.

---

# 7. Technical Architecture

## 7.1 Technology Stack

The application starts from [Jasmyre/nextjs16-t3-template](https://github.com/Jasmyre/nextjs16-t3-template) at commit `a1dd368`. Use the inherited dependencies and lockfile as the baseline.

| Layer | Technology |
|---|---|
| Framework and language | Next.js 16.3 App Router, React 19, TypeScript 5 |
| Styling | Tailwind CSS v4 |
| UI components and icons | shadcn/ui (Radix Nova), Lucide, and next-themes |
| Forms and validation | React Hook Form, Zod 4, and T3 Env for configuration |
| Application API | tRPC 11, TanStack Query, and SuperJSON. The template also supports opt-in REST endpoints under `/api/v1` with OpenAPI and Scalar. |
| Database | PostgreSQL via Prisma 7 and the `pg` driver. Neon is the documented hosted option. |
| Authentication | Auth.js (NextAuth v5 beta) with the Prisma adapter, JWT sessions, and Credentials, Google, and GitHub providers |
| Authorization | Template permission engine with role grants and record-level predicates. Add Nortech's role and resource permissions from §4. |
| Rate limiting | Upstash Redis for public tRPC procedures that opt in |
| PWA | Serwist with assets-only caching and an offline fallback |
| Tooling | npm, Ultracite/Biome, Vitest, Playwright, and GitHub Actions |
| Hosting | Vercel is a documented deployment option. |

The following product integrations are planned for Nortech.

| Capability | Planned integration |
|---|---|
| Field service data | Official Service Fusion API and a dedicated server-side client. Confirm the authentication flow and supported endpoints during discovery. |
| Background jobs | Conceptual future capability only. No runner is selected or in the current implementation scope. |
| Email | Resend |
| SMS | Twilio |
| AI assistant | Vercel AI SDK, with a model provider to be selected |

## 7.2 High-Level Architecture

```text
                    NORTECH OPERATIONS HUB
                              |
 Next.js App Router
   |-- Auth.js sign-in and JWT sessions
   `-- tRPC routers and server actions
          |-- Input validation and permission checks
          `-- Domain services
                 |-- Repositories -> Prisma -> PostgreSQL
                 `-- Planned provider clients -> Service Fusion, Resend, Twilio, AI

 Future background processing -> Domain services for sync and automation
```

## 7.3 Application Structure

Extend the template's existing structure as Nortech modules are implemented.

```text
src/
├── app/
│   ├── (app)/                 # Protected dashboard and future operating modules
│   ├── (admin)/               # Administrative routes
│   ├── auth/                  # Sign-in and auth errors
│   └── api/                   # Auth.js, tRPC, REST and OpenAPI handlers
├── actions/                   # Server actions
├── auth.ts                    # Auth.js configuration and session callbacks
├── components/ui/             # Shared UI components
├── data/                      # Prisma repositories
├── lib/                       # Shared utilities and future provider clients
├── schemas/                   # Shared Zod schemas
├── server/
│   ├── api/routers/           # tRPC controllers
│   ├── db.ts                  # Shared Prisma client
│   └── permissions.ts         # Permission policies
├── services/                  # Domain logic and integration orchestration
└── trpc/                      # Client and server tRPC helpers

prisma/
├── migrations/
└── schema.prisma
```

Controllers validate requests, enforce permissions, and call services. Services apply business rules and use repositories for persistence. Future background processing can call these same domain services.

---

# 8. Database Design

The platform will maintain its own PostgreSQL database.

Service Fusion remains the primary source for operational data. The local database stores synchronized records and additional platform-specific information.

## 8.1 Core Tables

### User

Extend the existing Auth.js-backed `User`, `Account`, and `Role` models. Preserve the many-to-many user-to-role relationship when introducing Nortech's permissions.

Relevant fields:

- id
- name
- email
- password (bcrypt hash for credentials accounts) or linked OAuth accounts
- roles
- createdAt
- isActive and updatedAt (proposed additions)

### Integration

Stores Service Fusion connection information.

Suggested fields:

- id
- provider
- accountName
- accessTokenEncrypted
- refreshTokenEncrypted
- tokenExpiresAt
- connectionStatus
- lastSyncAt
- createdAt
- updatedAt

Credentials must be encrypted and must never be returned to the frontend.

### Customer

Stores synchronized customer information.

Suggested fields:

- id
- serviceFusionId
- customerName
- companyName
- email
- phone
- billingAddress
- serviceAddress
- lastServiceAt
- createdAt
- updatedAt
- syncedAt

### Job

Stores synchronized job information.

Suggested fields:

- id
- serviceFusionId
- customerId
- jobNumber
- status
- jobDate
- completedAt
- technicianId
- totalAmount
- description
- syncedAt

### Estimate

Stores synchronized estimate information.

Suggested fields:

- id
- serviceFusionId
- customerId
- estimateNumber
- status
- estimateAmount
- createdAt
- approvedAt
- syncedAt

### Invoice

Stores synchronized invoice information.

Suggested fields:

- id
- serviceFusionId
- customerId
- invoiceNumber
- status
- invoiceAmount
- amountPaid
- balanceDue
- dueDate
- paidAt
- syncedAt

### Equipment

Stores synchronized equipment information.

Suggested fields:

- id
- serviceFusionId
- customerId
- equipmentName
- manufacturer
- model
- serialNumber
- installationDate
- lastServiceAt
- syncedAt

### Campaign

Stores marketing and customer engagement campaigns.

Suggested fields:

- id
- name
- description
- campaignType
- status
- channel
- scheduledAt
- startedAt
- completedAt
- createdBy
- createdAt

### CampaignRecipient

Tracks individual campaign recipients.

Suggested fields:

- id
- campaignId
- customerId
- status
- sentAt
- deliveredAt
- respondedAt
- convertedAt

### Message

Stores communication history.

Suggested fields:

- id
- customerId
- campaignId
- channel
- direction
- messageBody
- providerMessageId
- deliveryStatus
- sentAt
- createdAt

### Automation

Stores automation configurations.

Suggested fields:

- id
- name
- description
- triggerType
- conditions
- actions
- isEnabled
- createdBy
- createdAt
- updatedAt

### AutomationExecution

Stores automation execution history.

Suggested fields:

- id
- automationId
- status
- triggerReference
- startedAt
- completedAt
- errorMessage
- retryCount

### FollowUpTask

Stores manual and automated follow-up tasks.

Suggested fields:

- id
- customerId
- estimateId
- assignedTo
- title
- description
- dueAt
- status
- completedAt
- createdAt

### AuditLog

Tracks important user and system actions.

Suggested fields:

- id
- userId
- action
- entityType
- entityId
- metadata
- createdAt

## 8.2 Database Requirements

- Use UUIDs for internal primary keys.
- Maintain unique constraints on external Service Fusion IDs.
- Use database indexes for frequently searched fields.
- Use transactions for related database operations.
- Use appropriate foreign-key relationships.
- Store timestamps in UTC.
- Support reliable pagination.
- Maintain audit history for sensitive actions.
- Avoid storing unnecessary personal information.
- Keep external identifiers separate from internal identifiers.

The schema must be validated against the actual Service Fusion API response structures before finalizing implementation.

---

# 9. Service Fusion API Integration Specification

## 9.1 API Integration Responsibilities

Create a dedicated Service Fusion integration layer.

It should handle:

- OAuth authentication.
- Token storage.
- Token refresh, if supported by the authorization flow.
- API request handling.
- Response validation.
- Pagination.
- Error handling.
- Retry logic.
- Data transformation.
- Synchronization.
- Logging.

## 9.2 API Client

The application should use a reusable typed API client.

Example conceptual structure:

```ts
type ServiceFusionConfig = {
  accessToken: string;
  baseUrl: string;
};

class ServiceFusionClient {
  constructor(private readonly config: ServiceFusionConfig) {}

  async getCustomers() {
    // Implement using the documented endpoint.
  }

  async getEstimates() {
    // Implement using the documented endpoint.
  }

  async getJobs() {
    // Implement using the documented endpoint.
  }

  async getInvoices() {
    // Implement using the documented endpoint.
  }
}
```

This is a structural example, not production-ready implementation.

## 9.3 API Security

- Keep API credentials server-side.
- Encrypt stored tokens.
- Never expose secrets through client-side code.
- Validate all API responses.
- Use HTTPS.
- Restrict integration permissions where possible.
- Rotate credentials when necessary.
- Log authentication failures.
- Handle token expiration securely.

## 9.4 API Limitations to Validate

Before implementation, verify:

- Exact OAuth authorization flow.
- Available API scopes.
- Token expiration and refresh behavior.
- Customer endpoint operations.
- Estimate endpoint operations.
- Job endpoint operations.
- Invoice endpoint operations.
- Equipment endpoint operations.
- Pagination parameters.
- Filtering and sorting support.
- Updated-record filtering.
- API rate limits.
- Webhook availability.
- Supported write operations.

Do not assume that every Service Fusion interface action has an equivalent API endpoint.

---

# 10. Automation and Background Processing

Background jobs are necessary because synchronization and customer communication should not depend on someone keeping the dashboard open.

## 10.1 Conceptual Background Jobs

Background processing is a later architectural consideration, not part of the current implementation scope. No job runner has been selected. Keep these job examples conceptual until background processing is prioritized.

Suggested jobs:

| Job | Responsibility |
|---|---|
| Customer Sync | Synchronize customer records. |
| Estimate Sync | Synchronize estimate records. |
| Job Sync | Synchronize job records. |
| Invoice Sync | Synchronize invoice records. |
| Equipment Sync | Synchronize equipment records. |
| Estimate Follow-Up | Identify eligible pending estimates. |
| Customer Reactivation | Identify eligible inactive customers. |
| Message Processor | Send scheduled messages. |
| Automation Processor | Execute configured workflows. |
| Analytics Processor | Refresh calculated metrics. |

## 10.2 Reliability Requirements

- Use retry with exponential backoff.
- Prevent duplicate job execution.
- Use idempotency keys where applicable.
- Record failed executions.
- Provide a way to retry failed operations.
- Avoid overlapping synchronization jobs.
- Implement appropriate execution timeouts.
- Support graceful recovery after service interruptions.

## 10.3 Automation Execution Example

```text
Estimate Synchronization
          |
          v
Estimate Record Updated
          |
          v
Check Estimate Eligibility
          |
          v
Is Follow-Up Required?
       /       \
     No         Yes
     |           |
    Stop         v
           Check Contact Consent
                  |
                  v
          Create Follow-Up Task
                  |
                  v
           Send Approved Message
                  |
                  v
           Record Message Result
                  |
                  v
           Update Analytics
```

---

# 11. Security and Compliance

Security is a core requirement because the platform will process customer and business information.

## 11.1 Authentication

- Secure login.
- Password hashing if password-based authentication is used.
- Session management.
- Account deactivation.
- Password reset.
- Optional multi-factor authentication.

## 11.2 Authorization

- Role-based permissions.
- Server-side permission checks.
- Restricted administrative functions.
- Protected integration settings.
- Restricted access to customer financial data.

## 11.3 Data Protection

- HTTPS for all connections.
- Encrypted integration credentials.
- Secure environment variables.
- Database access restrictions.
- Regular database backups.
- Audit logging.
- Secure error messages.

## 11.4 Communication Compliance

- Respect customer communication consent.
- Support unsubscribe and opt-out requests.
- Follow applicable SMS and email regulations.
- Maintain communication records.
- Separate promotional and transactional communications.

## 11.5 Data Retention

Define retention periods for:

- Customer communications.
- Automation logs.
- Campaign history.
- Audit logs.
- Synchronization logs.

Avoid retaining customer information longer than necessary.

---

# 12. Error Handling and Monitoring

The platform should provide visibility into integration and automation failures.

## 12.1 Error Categories

- Authentication errors.
- API request failures.
- Rate-limit errors.
- Database failures.
- Synchronization errors.
- Message delivery failures.
- Automation execution failures.
- AI provider errors.

## 12.2 Monitoring Dashboard

Display:

- Last successful synchronization.
- Failed synchronization jobs.
- Pending background jobs.
- Failed messages.
- Failed automations.
- API connection status.
- Recent system errors.

## 12.3 Recovery

The system should support:

- Manual synchronization.
- Retrying failed jobs.
- Reprocessing eligible automation events.
- Reconnecting Service Fusion.
- Reviewing error details.

---

# 13. Non-Functional Requirements

| Category | Requirement |
|---|---|
| Performance | Common dashboard requests should target a response time below 2 seconds under normal load. |
| Availability | The application should be designed for reliable business-hour usage. |
| Scalability | Architecture should support additional users and data without major restructuring. |
| Security | Sensitive operations must be authenticated and authorized. |
| Maintainability | Code should be modular and strongly typed. |
| Accessibility | Follow practical WCAG accessibility guidelines. |
| Responsiveness | Support desktop, tablet, and mobile screens. |
| Reliability | Background jobs should recover from temporary failures. |
| Data Integrity | Synchronization must prevent duplicate external records. |
| Observability | System activity and failures must be traceable. |

These are initial engineering targets and should be refined after observing actual usage.

---

# 14. Development Roadmap

## Phase 1: Discovery and Foundation

**Estimated duration: 1–2 weeks**

Tasks:

- Review Service Fusion API documentation.
- Verify API credentials.
- Test OAuth authentication.
- Inspect actual API responses.
- Identify supported resources.
- Define database relationships.
- Use the cloned Next.js foundation and its locked dependencies.
- Configure PostgreSQL and apply the inherited Prisma migrations.
- Adapt Auth.js onboarding, account management, and permissions for internal staff.
- Adapt the existing application shell to Nortech's navigation and branding.

Deliverable: Working application foundation with a verified Service Fusion connection.

## Phase 2: Service Fusion Integration

**Estimated duration: 1–2 weeks**

Tasks:

- Build API client.
- Implement customer synchronization.
- Implement estimate synchronization.
- Implement job synchronization.
- Implement invoice synchronization.
- Implement equipment synchronization if supported.
- Add synchronization logs.
- Implement error handling.
- Add manual sync controls.

Deliverable: Reliable local data synchronization.

## Phase 3: Dashboard and Business Analytics

**Estimated duration: 1–2 weeks**

Tasks:

- Build dashboard widgets.
- Implement financial calculations.
- Add revenue charts.
- Add estimate pipeline.
- Add job analytics.
- Add customer analytics.
- Add date filters.
- Add report exports.

Deliverable: Functional management dashboard.

## Phase 4: Estimate Recovery

**Estimated duration: 1–2 weeks**

Tasks:

- Build estimate monitoring.
- Implement follow-up eligibility rules.
- Build follow-up task management.
- Integrate email.
- Integrate SMS.
- Create communication templates.
- Track follow-up results.
- Build recovery analytics.

Deliverable: Working estimate recovery system.

## Phase 5: Customer Retention and Automation

**Estimated duration: 2–3 weeks**

Tasks:

- Implement customer segmentation.
- Build customer reactivation campaigns.
- Implement automation engine.
- Build message scheduling.
- Implement review requests.
- Add automation execution history.

Deliverable: Customer engagement automation.

## Phase 6: Advanced Features

**Estimated duration: 2–4 weeks**

Tasks:

- AI business assistant.
- Advanced revenue intelligence.
- Equipment maintenance opportunities.
- Scheduled reports.
- Additional analytics.

Deliverable: Advanced business intelligence platform.

## Phase 7: Testing and Deployment

**Estimated duration: 1–2 weeks**

Tasks:

- Integration testing.
- Authentication testing.
- Permission testing.
- Automation testing.
- API failure testing.
- Data consistency testing.
- User acceptance testing.
- Production deployment.
- Documentation.

Deliverable: Production-ready Nortech Operations Hub.

These estimates are preliminary and depend on API access, endpoint limitations, and available development resources.

---

# 15. Testing Requirements

## 15.1 Unit Testing

Test:

- Revenue calculations.
- Estimate eligibility.
- Customer segmentation.
- Invoice aging.
- Automation conditions.
- Permission checks.
- Data transformations.

## 15.2 Integration Testing

Test:

- Service Fusion authentication.
- API requests.
- Pagination.
- Data synchronization.
- Database writes.
- SMS delivery.
- Email delivery.
- Background processing.

## 15.3 End-to-End Testing

Test complete workflows:

1. Connect Service Fusion.
2. Synchronize an estimate.
3. Identify the estimate as pending.
4. Create a follow-up task.
5. Send an approved follow-up message.
6. Record the communication.
7. Synchronize the updated estimate.
8. Verify the resulting analytics.

## 15.4 Failure Testing

Simulate:

- Expired access token.
- API downtime.
- Rate-limit responses.
- Invalid customer information.
- Duplicate synchronization.
- Failed email delivery.
- Failed SMS delivery.
- Interrupted background jobs.

---

# 16. Deployment and Environment Configuration

## 16.1 Environments

The platform should support:

- Development.
- Staging.
- Production.

## 16.2 Environment Variables

The inherited app validates its environment in [src/env.js](src/env.js). Start with [.env.example](.env.example) for local setup.

```env
BASE_URL=
DATABASE_URL=
AUTH_SECRET=
NEXTAUTH_URL=
GOOGLE_SITE_VERIFICATION=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
NEXT_PUBLIC_IS_IN_MAINTENANCE=false
```

`NODE_ENV` defaults to `development` in the schema. `DATABASE_URL_TEST` configures the separate integration-test database. `NEXT_PUBLIC_SW_IN_DEV` enables the service worker for local HTTPS PWA testing.

Add the following proposed settings to the environment contract as their integrations are implemented.

```env
# Service Fusion
SERVICE_FUSION_CLIENT_ID=
SERVICE_FUSION_CLIENT_SECRET=
SERVICE_FUSION_REDIRECT_URI=
SERVICE_FUSION_API_BASE_URL=

# Encryption
ENCRYPTION_KEY=

# Email
RESEND_API_KEY=
EMAIL_FROM=

# SMS
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=

# AI
AI_PROVIDER_API_KEY=
```

Finalize provider variables and Service Fusion settings against the selected integrations and verified authorization flow. Background job configuration is deferred until that capability is prioritized.

Never commit `.env` files or credentials to GitHub.

## 16.3 Deployment Requirements

- Deploy the Next.js application.
- Provision PostgreSQL.
- Configure background processing when it is prioritized.
- Configure production environment variables.
- Configure application domain.
- Configure HTTPS.
- Configure database backups.
- Configure monitoring.
- Test integration connectivity after deployment.

---

# 17. MVP Definition

The initial MVP should not attempt to recreate all GoHighLevel functionality.

It should focus on the features that provide Nortech with the clearest operational and financial value.

## MVP Features

### Required

- [ ] User authentication.
- [ ] Role-based access control.
- [ ] Service Fusion API connection.
- [ ] Customer synchronization.
- [ ] Estimate synchronization.
- [ ] Job synchronization.
- [ ] Invoice synchronization.
- [ ] Centralized dashboard.
- [ ] Revenue reporting.
- [ ] Pending estimate monitoring.
- [ ] Estimate follow-up task management.
- [ ] Email follow-up.
- [ ] SMS follow-up.
- [ ] Communication history.
- [ ] Synchronization logs.
- [ ] Audit logs.

### Post-MVP

- [ ] Customer reactivation campaigns.
- [ ] Automated workflows.
- [ ] Review management.
- [ ] Invoice reminders.
- [ ] Equipment maintenance reminders.
- [ ] Advanced analytics.
- [ ] AI business assistant.
- [ ] Scheduled reports.

## MVP Acceptance Criteria

The MVP is ready for internal use when:

1. Authorized users can log in.
2. Service Fusion can be connected securely.
3. Customer, estimate, job, and invoice records synchronize correctly.
4. Duplicate records are prevented.
5. Dashboard metrics match their documented calculations.
6. Pending estimates can be identified.
7. Staff can create and manage follow-up tasks.
8. Authorized users can send approved communications.
9. Message delivery results are recorded.
10. Integration and automation failures are visible.
11. Unauthorized users cannot access restricted functions.
12. Management can use the dashboard to identify actual revenue opportunities.

---

# 18. Out of Scope

The initial product will NOT:

- Replace Service Fusion.
- Replace technician dispatching.
- Replace Service Fusion's job management.
- Replace Service Fusion's invoicing system.
- Replace its payment processing.
- Build a complete accounting system.
- Build a public website builder.
- Build a complete GoHighLevel clone.
- Automatically change operational records without explicit authorization.
- Automatically send unapproved marketing campaigns.
- Provide a public multi-tenant SaaS offering.

These limitations help keep the initial project focused.

---

# 19. Risks and Considerations

| Risk | Potential Impact | Mitigation |
|---|---|---|
| API limitations | Some planned features may not be possible. | Validate endpoints before development. |
| API downtime | Data synchronization may stop. | Retry and monitoring mechanisms. |
| Duplicate messages | Poor customer experience. | Idempotency and communication logs. |
| Incorrect revenue calculations | Misleading business decisions. | Document financial definitions. |
| Invalid customer data | Failed communication. | Validation and data quality checks. |
| Unauthorized access | Exposure of company information. | RBAC and secure authentication. |
| SMS costs | Increased operating expenses. | Usage monitoring and limits. |
| Over-automation | Unwanted customer communication. | Approval workflows and configurable rules. |
| Data synchronization delays | Outdated dashboard information. | Display last synchronization timestamps. |

---

# 20. Future Enhancements

Possible future capabilities include:

### AI-Powered Operations

- AI-generated daily business summaries.
- AI-assisted estimate follow-up drafts.
- Revenue opportunity recommendations.
- Customer behavior analysis.
- Natural-language business reporting.

### Advanced Revenue Recovery

- Identify estimates with high conversion potential.
- Prioritize follow-ups based on estimate value and age.
- Identify recurring customers with declining activity.
- Analyze lost estimate patterns.
- Compare campaign performance.

### Advanced Customer Management

- Customer relationship timeline.
- Customer engagement scoring.
- Customer segmentation.
- Service history insights.
- Maintenance contract opportunities.

### Business Intelligence

- Revenue forecasting.
- Seasonal demand analysis.
- Technician performance analysis.
- Service category profitability, where cost data is available.
- Customer retention analysis.

---

# 21. Product Principles and Development Guidelines

The following principles should guide all development decisions.

1. **Service Fusion remains the source of truth.** Do not create unnecessary replacements for existing operational features.

2. **Revenue first.** Prioritize features that help Nortech recover lost opportunities or generate additional business.

3. **Automation with control.** Important customer-facing actions must have configurable rules and appropriate approval mechanisms.

4. **Data accuracy over visual complexity.** A simple dashboard with correct financial figures is more valuable than an impressive dashboard with misleading numbers.

5. **Human oversight.** AI should assist employees and management, not make sensitive business decisions without approval.

6. **Reliable integrations.** All external API operations must handle errors, retries, and duplicate prevention.

7. **Security by design.** Customer and company data must be protected from the beginning.

8. **Build incrementally.** Implement the MVP before introducing advanced automation and AI features.

9. **Maintainable code.** Use TypeScript, clear module boundaries, validation, and reusable services.

10. **Measure actual business impact.** Every revenue-related automation should have measurable results.

---

# 22. Immediate Next Steps

Before beginning full development, complete these tasks:

- [x] Clone the Next.js foundation and align this specification with its stack.
- [ ] Confirm access to Nortech's Service Fusion Pro account.
- [ ] Verify the Service Fusion API credentials and OAuth flow.
- [ ] Review the official API documentation.
- [ ] Test customer API responses.
- [ ] Test estimate API responses.
- [ ] Test job API responses.
- [ ] Test invoice API responses.
- [ ] Confirm which fields are available for financial calculations.
- [ ] Verify whether Service Fusion supports relevant webhooks.
- [ ] Confirm the company's preferred SMS and email providers.
- [ ] Identify the initial application administrators.
- [ ] Confirm Nortech's preferred estimate follow-up policy.
- [ ] Confirm customer communication consent requirements.
- [ ] Finalize the MVP database schema.
- [ ] Create the GitHub repository.

---

# 23. Final Product Definition

**Nortech Operations Hub** is an internal revenue intelligence and customer automation platform that extends Service Fusion through additional analytics, customer engagement, and business automation capabilities.

Its primary purpose is to help Nortech:

- Recover revenue from pending estimates.
- Improve customer follow-ups.
- Generate repeat service opportunities.
- Monitor outstanding invoices.
- Improve customer retention.
- Understand business performance.
- Reduce repetitive administrative work.

The platform should evolve from a centralized business dashboard into an intelligent revenue operations system.

**The ultimate objective is not to replace Nortech's existing systems. It is to make the existing business operations more profitable, efficient, and data-driven.**

---

**Document End**

*Version 1.0.0 — Proposed Product Specification*  
*Nortech Operations Hub | Nortech Services*
