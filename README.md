# Project Assignment: PlantCare API

**Project:** Industrial Maintenance & Work Order Management API  
**Difficulty:** Medium  
**Target:** Backend Internship Portfolio  
**Duration:** 6 weeks

---

## 1. Problem Statement

A factory operates many machines across multiple departments. Employees currently report machine problems and track repairs using paper forms or spreadsheets. This creates several problems:

- Employees cannot easily check the status of repair requests.
- Managers cannot see which technicians are responsible for each job.
- Machine maintenance history is incomplete or difficult to find.
- Spare-part usage and repair costs are not tracked consistently.
- Preventive maintenance may be missed.

### Your mission

Develop a RESTful Backend API that manages the maintenance process from reporting a machine problem through request review, work assignment, repair progress, completion, and maintenance-history storage.

The project is backend-focused. A frontend is not required.

---

## 2. User Roles

| Role | Responsibilities |
|---|---|
| `ADMIN` | Manage users, departments, and system data |
| `MANAGER` | Review requests, approve or reject them, assign technicians, and view reports |
| `TECHNICIAN` | View assigned work, update repair progress, and record repair results |
| `EMPLOYEE` | Submit maintenance requests and track their own requests |

Implement role-based access control. Do not rely only on hiding functions in a client application; enforce permissions in the API.

---

## 3. Functional Requirements

### Module 1: Authentication & Authorization

Implement:

- User registration (if enabled by the system's policy).
- Login and logout.
- Password hashing using bcrypt.
- JWT access-token authentication.
- Refresh-token handling and token revocation.
- Role-based authorization.
- Protected API routes.
- Validation for authentication requests.

### Module 2: User & Department Management

Implement:

- Create, read, update, and deactivate users.
- Assign users to departments.
- Manage department records.
- Search and filter users by role or department.
- Prevent deactivated users from signing in.

### Module 3: Asset Management

Manage factory machines and equipment.

Each asset should include:

- Unique asset code.
- Name.
- Model or serial number.
- Location.
- Department.
- Operational status.
- Created and updated timestamps.

Implement:

- Create, view, update, and deactivate assets.
- Search assets by code or name.
- Filter by department and status.
- View an asset's maintenance history.
- Prevent new maintenance requests for inactive assets.

### Module 4: Maintenance Requests

Employees use this module to report machine problems.

Implement:

- Submit a request for an asset.
- Describe the problem.
- Set a priority (`LOW`, `MEDIUM`, `HIGH`, `URGENT`).
- View request details.
- List and filter requests.
- Track request status.
- Cancel a request when cancellation rules allow it.

Optional: support image attachments.

### Module 5: Work Order Management

Managers use this module to turn approved requests into repair jobs.

Implement:

- Review maintenance requests.
- Approve or reject requests.
- Record the reviewer's decision and note.
- Create a work order from an approved request.
- Assign a technician.
- Allow the assigned technician to accept the job.
- Record repair findings and work performed.
- Complete and close work orders.

### Module 6: Work Order Tracking

Implement:

- Update work-order status.
- Record every status transition.
- Store the user who made each change.
- Store timestamps and notes.
- Calculate repair duration.
- Provide a work-order history endpoint.

Suggested status flow:

`PENDING -> APPROVED -> ASSIGNED -> IN_PROGRESS -> COMPLETED -> CLOSED`

Additional terminal states may include `REJECTED` and `CANCELLED`.

Define and enforce valid transitions. For example, a work order cannot be closed before repair is completed.

### Module 7: Spare Parts Management

Implement:

- Create and update spare-part records.
- View current stock quantities.
- Record spare parts used in a work order.
- Check stock before usage.
- Calculate the cost of parts used.
- Prevent stock from becoming negative.
- Keep a record of stock movements.

Use a database transaction when recording part usage and reducing stock. Both operations must succeed or both must roll back.

### Module 8: Dashboard & Reports

Provide API endpoints for:

- Total maintenance requests.
- Requests grouped by status and priority.
- Open and completed work orders.
- Work orders grouped by technician.
- Machines with the most maintenance requests.
- Total spare-part cost.
- Average repair duration.

Use query parameters for date ranges and department filters where appropriate.

---

## 4. Business Rules

| ID | Rule |
|---|---|
| BR-01 | Users must authenticate before accessing protected endpoints. |
| BR-02 | Employees may submit requests but cannot approve them. |
| BR-03 | Managers may approve or reject requests. |
| BR-04 | A work order must have an assigned technician before work begins. |
| BR-05 | A technician may update only work orders assigned to them. |
| BR-06 | A work order cannot be closed before it is completed. |
| BR-07 | Every status change must create a history record. |
| BR-08 | Spare-part usage cannot exceed available stock. |
| BR-09 | Recording part usage and reducing stock must happen in one database transaction. |
| BR-10 | Inactive assets cannot receive new maintenance requests. |
| BR-11 | A request must not generate multiple work orders. |
| BR-12 | Users cannot change a work order to an invalid status. |

Add appropriate database constraints and application-level checks. Consider concurrent requests when updating stock.

---

## 5. Suggested Database Design

Create a relational database using PostgreSQL and Prisma ORM.

| Table | Purpose |
|---|---|
| `departments` | Factory departments |
| `users` | User accounts and roles |
| `assets` | Machines and equipment |
| `maintenance_requests` | Repair requests submitted by employees |
| `work_orders` | Approved repair jobs |
| `work_order_updates` | Status-change and progress history |
| `maintenance_plans` | Preventive-maintenance schedules |
| `spare_parts` | Spare-part catalog and stock |
| `work_order_parts` | Parts consumed by work orders |
| `stock_movements` | Stock-in and stock-out records |
| `refresh_tokens` | Refresh-token records and revocation |

### Database design requirements

- Define a primary key for every table.
- Define foreign keys and referential actions.
- Make user email and asset code unique.
- Add `created_at` and `updated_at` where appropriate.
- Use suitable indexes for frequently filtered fields.
- Use decimal types for monetary values.
- Store timestamps consistently (prefer UTC).
- Decide how to handle deletion of records referenced by maintenance history.
- Prevent duplicate work orders for the same request.
- Use migrations; do not rely on manually editing the production database.

The schema is a starting point. You are responsible for choosing the exact fields, relationships, constraints, and indexes.

---

## 6. REST API Requirements

Use consistent resource naming, HTTP methods, status codes, pagination, and error responses.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/auth/register` | Register a user |
| `POST` | `/api/auth/login` | Sign in |
| `POST` | `/api/auth/refresh` | Refresh an access token |
| `POST` | `/api/auth/logout` | Revoke a refresh token |
| `GET` | `/api/users` | List users |
| `POST` | `/api/users` | Create a user |
| `GET` | `/api/assets` | List assets |
| `POST` | `/api/assets` | Create an asset |
| `GET` | `/api/assets/:id` | Get asset details |
| `PATCH` | `/api/assets/:id` | Update an asset |
| `POST` | `/api/maintenance-requests` | Submit a repair request |
| `GET` | `/api/maintenance-requests` | List repair requests |
| `GET` | `/api/maintenance-requests/:id` | Get request details |
| `PATCH` | `/api/maintenance-requests/:id/review` | Approve or reject a request |
| `POST` | `/api/work-orders` | Create a work order |
| `GET` | `/api/work-orders` | List work orders |
| `GET` | `/api/work-orders/:id` | Get work-order details |
| `PATCH` | `/api/work-orders/:id/assign` | Assign a technician |
| `PATCH` | `/api/work-orders/:id/status` | Change work-order status |
| `GET` | `/api/work-orders/:id/history` | View work-order history |
| `POST` | `/api/work-orders/:id/parts` | Record parts used |
| `GET` | `/api/reports/summary` | Get dashboard summary |

You may adjust the endpoints when you design the API. Document every endpoint in Swagger/OpenAPI.

### API quality requirements

- Validate request bodies, parameters, and query strings.
- Use appropriate HTTP status codes.
- Implement pagination for list endpoints.
- Support filtering and sorting where useful.
- Return a consistent error-response format.
- Avoid exposing password hashes, tokens, or internal secrets.
- Do not trust user IDs or roles supplied by the client; derive identity from the authenticated session/token.

---

## 7. Technology Stack

Use the following stack:

| Technology | Purpose |
|---|---|
| Node.js | Runtime |
| Express 5 | Backend framework |
| TypeScript | Programming language |
| PostgreSQL | Relational database |
| Prisma ORM | Database access and migrations |
| Zod | Input validation |
| bcrypt | Password hashing |
| JWT | Authentication |
| Vitest | Unit testing |
| Supertest | API integration testing |
| Docker Compose | Local development environment |
| Swagger / OpenAPI | API documentation |
| GitHub Actions | Continuous integration |

You may use equivalent tools only if you document the reason.

---

## 8. Suggested Project Structure

```text
plantcare-api/
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── src/
│   ├── config/
│   ├── middlewares/
│   │   ├── auth.middleware.ts
│   │   ├── role.middleware.ts
│   │   └── error.middleware.ts
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── departments/
│   │   ├── assets/
│   │   ├── maintenance-requests/
│   │   ├── work-orders/
│   │   ├── spare-parts/
│   │   └── reports/
│   ├── utils/
│   ├── app.ts
│   └── server.ts
├── tests/
│   ├── unit/
│   └── integration/
├── docs/
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── package.json
├── tsconfig.json
└── README.md
```

Keep controllers focused on HTTP input/output. Put business rules in services, database access behind a clear data-access boundary where useful, and validation in schemas.

---

## 9. Development Roadmap

### Week 1 — Project Setup & Database

Tasks:

- Create the GitHub repository.
- Initialize Node.js, Express, and TypeScript.
- Configure environment variables.
- Start PostgreSQL using Docker Compose.
- Design the ER diagram.
- Create Prisma models and migrations.
- Create seed data.

**Deliverable:** A running project connected to a migrated and seeded database.

### Week 2 — Authentication & Users

Tasks:

- Implement registration and login.
- Hash passwords with bcrypt.
- Implement access and refresh tokens.
- Implement logout and refresh-token revocation.
- Add authentication middleware.
- Add role-based authorization.
- Implement user and department endpoints.
- Test permission boundaries.

**Deliverable:** Working authentication and user management.

### Week 3 — Assets & Maintenance Requests

Tasks:

- Implement asset management.
- Add search, filtering, and pagination.
- Implement maintenance-request creation.
- Implement request listing and detail endpoints.
- Add request cancellation rules.
- Add validation and error handling.

**Deliverable:** Employees can report machine problems and track requests.

### Week 4 — Work Orders & Tracking

Tasks:

- Implement request review.
- Create work orders from approved requests.
- Assign technicians.
- Implement valid status transitions.
- Record status history and repair notes.
- Calculate repair duration.
- Test role permissions and invalid transitions.

**Deliverable:** Complete repair workflow.

### Week 5 — Spare Parts, Reports & Testing

Tasks:

- Implement spare-part management.
- Record stock movements.
- Implement transactional part usage.
- Prevent negative stock under concurrent requests.
- Implement report endpoints.
- Add unit and integration tests.
- Test failure and edge cases.

**Deliverable:** Core backend features and automated tests.

### Week 6 — Deployment & Documentation

Tasks:

- Finalize Dockerfile and Docker Compose.
- Generate Swagger/OpenAPI documentation.
- Configure GitHub Actions to run checks and tests.
- Deploy the API and database.
- Write installation and usage instructions.
- Prepare sample accounts and demo data.
- Verify the project from a clean setup.

**Deliverable:** A documented, tested, and deployable backend portfolio project.

---

## 10. Testing Requirements

Write tests for both successful and unsuccessful cases.

| Feature | Example test cases |
|---|---|
| Authentication | Correct password, wrong password, expired token |
| Authorization | Employee attempts manager-only action |
| Assets | Duplicate asset code, inactive asset |
| Requests | Request for inactive asset, unauthorized cancellation |
| Work orders | Duplicate work order, invalid status transition |
| Assignment | Assign inactive user, technician updates another technician's job |
| Spare parts | Sufficient stock, insufficient stock, concurrent usage |
| Reports | Empty results, date filters, department filters |

At minimum, test the important business rules. Do not measure success only by code coverage percentage.

---

## 11. Deliverables

Submit the following:

1. **Source code:** GitHub repository with a clear commit history.
2. **Database design:** ER diagram, Prisma schema, and migrations.
3. **API documentation:** Swagger/OpenAPI with request and response examples.
4. **Tests:** Unit tests, integration tests, and test results.
5. **Deployment:** Docker configuration and a working demo API.
6. **Documentation:** README, installation guide, architecture overview, and API usage instructions.

### Definition of Done

- [ ] Authentication and authorization work correctly.
- [ ] Asset and maintenance-request endpoints work.
- [ ] Work-order workflow is complete.
- [ ] Database transactions protect stock updates.
- [ ] Important business rules have automated tests.
- [ ] Swagger documentation is available.
- [ ] Docker can start the application and database.
- [ ] GitHub Actions runs checks and tests.
- [ ] A clean installation follows the README successfully.
- [ ] A demo environment or reproducible local demo is available.

---

## 12. Evaluation Criteria

| Category | Score |
|---|---:|
| Database design | 15 |
| API design | 15 |
| Business logic | 20 |
| Authentication & security | 15 |
| Testing | 15 |
| Code quality | 10 |
| Documentation & deployment | 10 |
| **Total** | **100** |

---

## 13. Rules & Constraints

- Use Node.js, Express 5, TypeScript, PostgreSQL, and Prisma.
- Use Git feature branches and meaningful commits.
- Do not put all business logic in controllers.
- Validate all external input.
- Implement centralized error handling.
- Never commit secrets or real credentials.
- Use database migrations.
- Test business rules and failure cases.
- Document important design decisions.
- Keep the project at medium difficulty: finish the core workflow before adding optional features.

---

## 14. First Tasks — Start Here

Do not implement all modules at once. Complete these tasks in order:

1. Create the GitHub repository: `plantcare-api`.
2. Draw the ER diagram and explain each relationship.
3. Design the Prisma schema.
4. Initialize Express and TypeScript.
5. Configure PostgreSQL and Prisma.
6. Run the first migration.
7. Create seed data for departments, users, and assets.

**First challenge:** Design the ER diagram before writing application code. Be prepared to explain why each table exists, how tables relate, which fields must be unique, and how the database protects maintenance history.

