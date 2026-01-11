# Database Schema

This document summarizes the database schema defined in `backend/resources/database_scheme.sql`.

---

## Overview

The database is split into two domains:
- **Workflow engine** (users, workflows, runs, jobs)
- **Area catalog** (services, capabilities, fields)

---

## Core Tables

### users
| Column | Type | Notes |
| --- | --- | --- |
| id | serial | PK |
| email | varchar(255) | unique |
| firstname | varchar(255) |  |
| lastname | varchar(255) |  |
| password_hash | text |  |
| created_at | timestamptz | default now() |

### workflows
| Column | Type | Notes |
| --- | --- | --- |
| id | serial | PK |
| user_id | int | FK -> users.id |
| name | varchar(255) |  |
| trigger_type | varchar(64) |  |
| trigger_config | jsonb | default {} |
| action_url | text |  |
| enabled | boolean | default true |
| next_run_at | timestamptz | nullable |
| created_at | timestamptz | default now() |

### workflow_runs
| Column | Type | Notes |
| --- | --- | --- |
| id | serial | PK |
| workflow_id | int | FK -> workflows.id |
| status | varchar(32) | pending/running/succeeded/failed |
| created_at | timestamptz |  |
| started_at | timestamptz | nullable |
| ended_at | timestamptz | nullable |
| error | text | nullable |

### jobs
| Column | Type | Notes |
| --- | --- | --- |
| id | serial | PK |
| workflow_id | int | FK -> workflows.id |
| run_id | int | FK -> workflow_runs.id |
| payload | jsonb |  |
| status | job_status | pending/processing/succeeded/failed |
| error | text | nullable |
| created_at | timestamptz |  |
| updated_at | timestamptz |  |
| started_at | timestamptz | nullable |
| ended_at | timestamptz | nullable |

### google_tokens
| Column | Type | Notes |
| --- | --- | --- |
| id | serial | PK |
| user_id | int | FK -> users.id |
| access_token | text |  |
| refresh_token | text |  |
| expiry | timestamptz |  |
| created_at | timestamptz |  |

### github_tokens
| Column | Type | Notes |
| --- | --- | --- |
| id | serial | PK |
| user_id | int | FK -> users.id |
| access_token | text |  |
| token_type | text |  |
| scope | text |  |
| created_at | timestamptz |  |

---

## Area Catalog Tables

### area_services
| Column | Type | Notes |
| --- | --- | --- |
| id | text | PK |
| name | text |  |
| enabled | boolean | default true |
| more_info | text | nullable |
| oauth_scopes | jsonb | nullable |
| created_at | timestamptz |  |
| updated_at | timestamptz |  |

### area_capabilities
| Column | Type | Notes |
| --- | --- | --- |
| service_id | text | FK -> area_services.id |
| id | text | capability id |
| kind | text | trigger or reaction |
| name | text |  |
| description | text | nullable |
| action_url | text | nullable |
| default_payload | jsonb | nullable |
| created_at | timestamptz |  |
| updated_at | timestamptz |  |

Primary key: (service_id, id)

### area_fields
| Column | Type | Notes |
| --- | --- | --- |
| id | serial | PK |
| service_id | text |  |
| capability_id | text |  |
| key | text | field name |
| type | text | string/number/array/object |
| required | boolean | default false |
| description | text | nullable |
| example | jsonb | nullable |
| created_at | timestamptz |  |
| updated_at | timestamptz |  |

Foreign key: (service_id, capability_id) -> area_capabilities(service_id, id)

---

## Relationships
- users 1..N workflows
- workflows 1..N workflow_runs
- workflows 1..N jobs
- workflow_runs 1..N jobs
- users 1..N google_tokens
- users 1..N github_tokens
- area_services 1..N area_capabilities
- area_capabilities 1..N area_fields
