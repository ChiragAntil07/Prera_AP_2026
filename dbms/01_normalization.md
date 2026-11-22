# Database Normalization - Prera Application

## 1. Introduction

The Prera database uses PostgreSQL through Prisma. It contains four independent
relations:

- `EventSubmission`
- `WorkApplication`
- `Admin`
- `Feedback`

This document shows the transformation and functional dependencies used to verify
1NF, 2NF, 3NF, and BCNF.

## 2. Initial (unnormalized) representation

Form submissions can be represented as flat application payloads:

```text
EventSubmissionPayload(
  id, referenceId, organizerName, contactPerson, email, phone, organization,
  eventName, category, description, eventDate, location, expectedAudience,
  requirements, socialLinks, posterUrl, status, createdAt, updatedAt
)

WorkApplicationPayload(
  id, referenceId, fullName, email, phone, institution, studyYear, role,
  applicationType, skills, experience, motivation, linkedinUrl, portfolioUrl,
  resumeUrl, status, createdAt, updatedAt
)
```

Although these payloads are wide, they contain scalar values rather than
repeating groups. `skills`, `requirements`, and `socialLinks` are text fields,
not sets stored as repeated rows.

## 3. First Normal Form (1NF)

The final relations have one value per column per row and a primary key.

| Relation | Primary key | Alternate candidate key |
|---|---|---|
| EventSubmission | `id` | `referenceId` |
| WorkApplication | `id` | `referenceId` |
| Admin | `id` | `email` |
| Feedback | `id` | None |

### 3.1 EventSubmission in 1NF

`id`, `referenceId`, `organizerName`, `contactPerson`, `email`, `phone`,
`organization`, `eventName`, `category`, `description`, `eventDate`, `location`,
`expectedAudience`, `requirements`, `socialLinks`, `posterUrl`, `status`,
`createdAt`, `updatedAt`.

### 3.2 WorkApplication in 1NF

`id`, `referenceId`, `fullName`, `email`, `phone`, `institution`, `studyYear`,
`role`, `applicationType`, `skills`, `experience`, `motivation`, `linkedinUrl`,
`portfolioUrl`, `resumeUrl`, `status`, `createdAt`, `updatedAt`.

### 3.3 Admin in 1NF

`id`, `name`, `email`, `password`, `createdAt`, `updatedAt`.

### 3.4 Feedback in 1NF

`id`, `name`, `email`, `rating`, `message`, `status`, `createdAt`, `updatedAt`.

## 4. Second Normal Form (2NF)

Each final relation has a single-column primary key. Therefore there can be no
partial dependency on only part of a composite key.

Non-key attributes depend on the whole relation key:

- `id -> all attributes` for EventSubmission
- `id -> all attributes` for WorkApplication
- `id -> all attributes` for Admin
- `id -> all attributes` for Feedback

The unique alternate keys also determine the corresponding complete record:

- `referenceId -> all EventSubmission attributes`
- `referenceId -> all WorkApplication attributes`
- `email -> all Admin attributes`

Thus all relations satisfy 2NF.

## 5. Third Normal Form (3NF)

No non-key attribute is dependent on another non-key attribute.

| Relation | Candidate key(s) | Functional dependencies |
|---|---|---|
| EventSubmission | `id`, `referenceId` | `id -> all attributes`; `referenceId -> all attributes` |
| WorkApplication | `id`, `referenceId` | `id -> all attributes`; `referenceId -> all attributes` |
| Admin | `id`, `email` | `id -> all attributes`; `email -> all attributes` |
| Feedback | `id` | `id -> all attributes` |

Examples that do **not** create transitive dependencies include `status`,
`createdAt`, and `updatedAt`: they describe the submission or feedback record
itself rather than being determined through another non-key attribute.

Therefore the relations satisfy 3NF.

## 6. Boyce-Codd Normal Form (BCNF)

A relation is in BCNF if every determinant is a candidate key.

- EventSubmission determinants: `id` and `referenceId`; both are candidate keys.
- WorkApplication determinants: `id` and `referenceId`; both are candidate keys.
- Admin determinants: `id` and `email`; both are candidate keys.
- Feedback determinant: `id`; it is the candidate key.

No valid non-key determinant remains. The final schema is therefore in BCNF.

## 7. Benefits

- Submission and application details are stored only once per record.
- Unique reference IDs and admin emails prevent duplicate natural identifiers.
- Independent feedback, event, application, and admin tables avoid update anomalies.
- Status values can be indexed and updated without duplicating nested records.

## 8. Entity relationships

The four relations are independent application entities with no foreign-key
relationships in the current Prisma schema:

```mermaid
erDiagram
    EVENT_SUBMISSION {
        string id PK
        string referenceId UK
        string status
    }
    WORK_APPLICATION {
        string id PK
        string referenceId UK
        string status
    }
    ADMIN {
        string id PK
        string email UK
    }
    FEEDBACK {
        string id PK
        string status
        integer rating
    }
```
