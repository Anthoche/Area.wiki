## KiKonect Backend Interaction Diagrams

This page gathers the main backend interaction flows in Mermaid. Each diagram explains how a request moves through the API, services, database, and executor so you can reason about changes safely.

### System Overview
Context: the web/mobile clients call the HTTP API. The API delegates to auth and workflow services, which read/write PostgreSQL tables (`users`, `workflows`, `workflow_runs`, `jobs`, `google_tokens`, `github_tokens`). The triggerer creates runs/jobs; the executor later POSTs jobs to external `action_url`s. Interval workflows are kicked by an internal scheduler loop. Polling triggers (Gmail, GitHub, Weather, Reddit, YouTube, Air Quality, Crypto, NASA, Steam) run in background pollers. Non-manual workflows carry an `enabled` flag and can be started/stopped via API. The API also exposes `/about.json`, `/areas`, `/oauth/status`, and `/docs/` for discovery and API docs.
```mermaid
flowchart LR
  subgraph Frontend
    Web[React/Vite]
    Mobile[Flutter APK]
  end

  subgraph Backend
    API[HTTP API]
    AuthSvc[Auth Service]
    WFSvc[Workflow Service]
    Triggerer
    Executor
    GoogleInt[Google Integration]
    GithubInt[GitHub Integration]
    TrelloInt[Trello Integration]
    Weather[Weather Poller]
    Reddit[Reddit Poller]
    YouTube[YouTube Poller]
    AirQuality[Air Quality Poller]
    Crypto[Crypto Poller]
    NASA[NASA Poller]
    Steam[Steam Poller]
    DiscordInt[Discord Integration]
    SlackInt[Slack Integration]
    NotionInt[Notion Integration]
  end

  subgraph DB[PostgreSQL]
    Users[(users)]
    Workflows[(workflows\nenabled)]
    Runs[(workflow_runs)]
    Jobs[(jobs)]
    GTokens[(google_tokens)]
    GHTokens[(github_tokens)]
  end

  Web -->|/login /register /workflows /about.json /docs| API
  Mobile -->|API calls| API
  API --> AuthSvc
  API --> WFSvc
  API --> GoogleInt
  API --> GithubInt
  API --> TrelloInt
  API --> DiscordInt
  API --> SlackInt
  API --> NotionInt
  AuthSvc --> Users
  WFSvc --> Workflows
  GoogleInt --> GTokens
  GithubInt --> GHTokens
  GoogleInt -.actions/email/calendar.-> External[Google APIs]
  GithubInt -.actions/issue/pr.-> External[GitHub APIs]
  TrelloInt -.actions/card/list/move.-> External[Trello API]
  DiscordInt -.actions/message/embed.-> External[Discord API]
  SlackInt -.actions/message/blocks.-> External[Slack API]
  NotionInt -.actions/page/db.-> External[Notion API]
  WFSvc --> Triggerer
  Triggerer --> Runs
  Triggerer --> Jobs
  Executor --> Jobs
  Executor -->|POST action_url| External[Action URL]
  Jobs --> Runs
  WFSvc -.scheduler/cron.-> Triggerer
  Weather -.poller.-> Triggerer
  Reddit -.poller.-> Triggerer
  YouTube -.poller.-> Triggerer
  AirQuality -.poller.-> Triggerer
  Crypto -.poller.-> Triggerer
  NASA -.poller.-> Triggerer
  Steam -.poller.-> Triggerer
```

### Auth: Register & Login
Context: shows how accounts are created and authenticated. Register flow hashes the password, inserts the user, and returns it. Login loads the user by email, compares bcrypt, and returns the user or rejects.
```mermaid
sequenceDiagram
  participant FE as Frontend
  participant API as /register or /login
  participant Auth as Auth Service
  participant Store as DBStore
  participant DB as PostgreSQL (users)

  FE->>API: POST /register {email,password,firstname,lastname}
  API->>Auth: Register(ctx, email, password, fn, ln)
  Auth->>Auth: HashPassword(password)
  Auth->>Store: Create(user, passwordHash)
  Store->>DB: INSERT INTO users ...
  DB-->>Store: new user id
  Store-->>Auth: user with id
  Auth-->>API: user (json)
  API-->>FE: 201 Created

  FE->>API: POST /login {email,password}
  API->>Auth: Authenticate(ctx, email, password)
  Auth->>Store: GetByEmail(email)
  Store->>DB: SELECT ... FROM users WHERE email=$1
  DB-->>Store: user row + password_hash
  Store-->>Auth: user + hash
  Auth->>Auth: CheckPassword(hash, password)
  Auth-->>API: user
  API-->>FE: 200 OK
```

### Workflow Creation
Context: a client creates a workflow. The API validates JSON, the service enforces trigger rules (manual/webhook/interval + polling triggers), the store inserts the row, and the workflow is read back. For interval/polling triggers, `enabled` defaults to false (no `next_run_at` until the user starts it). Sensitive fields (e.g., `bot_token`, `token`, `api_key`) are encrypted in `trigger_config` before persistence.
```mermaid
sequenceDiagram
  participant FE as Frontend
  participant API as POST /workflows
  participant Svc as Workflow Service
  participant Store as Workflow Store
  participant DB as PostgreSQL (workflows)

  FE->>API: POST /workflows {name, trigger_type, action_url, trigger_config}
  API->>Svc: CreateWorkflow(ctx, payload)
  Svc->>Svc: validate trigger_type/config
  Svc->>Store: CreateWorkflow(...)
  Store->>DB: INSERT INTO workflows (...)
  DB-->>Store: id (enabled=false if non-manual)
  Store->>DB: SELECT workflow by id
  DB-->>Store: workflow row
  Store-->>Svc: workflow
  Svc-->>API: workflow
  API-->>FE: 201 Created (workflow json)
```

### OAuth Login (Google/GitHub)
Context: the frontend redirects users to the provider consent screen, then the backend exchanges the code for a token and stores it. If `user_id` is present (from an existing session), the token is attached to that user.
```mermaid
sequenceDiagram
  participant FE as Frontend
  participant API as /oauth/*/login
  participant OAuth as Provider OAuth
  participant DB as PostgreSQL (tokens)

  FE->>API: GET /oauth/google/login or /oauth/github/login
  API-->>FE: 302 redirect to provider consent
  FE->>OAuth: authorize
  OAuth-->>FE: redirect with code
  FE->>API: GET /oauth/*/callback?code=...
  API->>OAuth: exchange code for token
  OAuth-->>API: access_token (+scope)
  API->>DB: INSERT token
  API-->>FE: token_id (+user info)
```

### Manual Trigger (POST /workflows/{id}/trigger)
Context: a user-triggered run. The API checks the workflow exists, then the triggerer creates a run + job with the payload. It returns 202 immediately; execution happens asynchronously in the executor.
```mermaid
sequenceDiagram
  participant FE as Frontend
  participant API as /workflows/{id}/trigger
  participant Svc as Workflow Service
  participant Triggerer
  participant Store as Workflow Store
  participant DB as PostgreSQL

  FE->>API: POST payload
  API->>Svc: Trigger(ctx, workflowID, payload)
  Svc->>Store: GetWorkflow(id)
  Store->>DB: SELECT workflow WHERE id=$1
  DB-->>Store: workflow row
  Store-->>Svc: workflow
  Svc->>Triggerer: EnqueueRun(workflowID, payload)
  Triggerer->>Store: CreateRun(workflowID)
  Store->>DB: INSERT INTO workflow_runs
  DB-->>Store: run id
  Triggerer->>Store: CreateJob(workflowID, runID, payload)
  Store->>DB: INSERT INTO jobs
  DB-->>Store: job id
  Triggerer-->>Svc: run (pending)
  Svc-->>API: run
  API-->>FE: 202 Accepted
```

### Start/Stop Non-Manual Workflow (POST /workflows/{id}/enabled?action=enable|disable)
Context: non-manual workflows (interval/webhook) can be paused or resumed. Enabling an interval sets `next_run_at` to now so the scheduler picks it up on the next tick; disabling clears `next_run_at`.
```mermaid
sequenceDiagram
  participant FE as Frontend
  participant API as /workflows/{id}/enabled?action=enable|disable
  participant Svc as Workflow Service
  participant Store as Workflow Store
  participant DB as PostgreSQL

  FE->>API: POST action=enable/disable
  API->>Svc: SetEnabled(ctx, id, enabled)
  Svc->>Store: SetEnabled(id, enabled, now)
  Store->>DB: UPDATE workflows SET enabled=?, next_run_at=?
  DB-->>Store: rows affected
  Store-->>Svc: ok
  Svc-->>API: status enabled/disabled
  API-->>FE: 200 OK
```

### Webhook Trigger (POST /hooks/{token})
Context: an external caller hits a tokenized URL. The service finds the webhook workflow by token, enqueues run + job, and returns 202. The payload is stored with the job and executed later.
```mermaid
sequenceDiagram
  participant Ext as External Caller
  participant API as /hooks/{token}
  participant Svc as Workflow Service
  participant Store as Workflow Store
  participant Triggerer
  participant DB as PostgreSQL

  Ext->>API: POST /hooks/{token} {payload}
  API->>Svc: TriggerWebhook(ctx, token, payload)
  Svc->>Store: FindWorkflowByToken(token)
  Store->>DB: SELECT ... WHERE trigger_type='webhook' AND trigger_config->>'token'=token
  DB-->>Store: workflow row
  Store-->>Svc: workflow
  Svc->>Triggerer: EnqueueRun(workflowID, payload)
  Triggerer->>Store: CreateRun / CreateJob
  Store->>DB: INSERT run + job
  Triggerer-->>Svc: run
  Svc-->>API: run
  API-->>Ext: 202 Accepted
```

### Interval Scheduler + Executor Loop
Context: simplified view of the background workers.  
- Scheduler: finds interval workflows that are due, advances `next_run_at`, enqueues runs/jobs.  
- Executor: pulls the next pending job, POSTs it to `action_url`, and marks success/failure.
```mermaid
flowchart TD
  Scheduler["Scheduler loop\n(every 30s)"] -->|due interval? claim & bump next_run_at| Enqueue[Enqueue run + job]
  Enqueue --> Jobs[(jobs table)]
  Executor["Executor loop\n(every 2s)"] -->|fetch next pending| Jobs
  Jobs --> Executor
  Executor -->|POST payload| Action[action_url]
  Executor -->|mark success/failure| Jobs
```

### Polling Triggers (Gmail/GitHub/Weather/Reddit/YouTube/Air Quality/Crypto/NASA/Steam)
Context: polling workers query external APIs on an interval, detect changes, and enqueue jobs for matching workflows.
```mermaid
flowchart TD
  Poller["Poller loop\n(Gmail/GitHub/Weather/Reddit/YouTube/Air Quality/Crypto/NASA/Steam)"] -->|ListWorkflowsByTrigger| Store[Workflow Store]
  Store --> Poller
  Poller -->|Fetch external data| APIs[External APIs]
  Poller -->|New event? enqueue| Triggerer
  Triggerer --> Runs[(workflow_runs)]
  Triggerer --> Jobs[(jobs)]
```
*Last update: January 2026*
