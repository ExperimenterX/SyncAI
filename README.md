# SyncAI | AI-Powered Academic Assistant

SyncAI is a full-stack AI student assistant designed to unify academic schedules, assignments, task management, course announcements, calendar workflows, contextual chat, and proactive wellness notifications into a single personalized student workspace.

Developed with Next.js, Python, PostgreSQL, and AWS, SyncAI combines intent-routed retrieval-augmented generation (RAG), large language models, real-time communication, and scheduled academic data collection to help students manage academic responsibilities through natural language.

## Project highlights

| Metric | Result |
| --- | --- |
| Active users | 100 |
| Chat response time | 1–3 seconds, including context assembly, multiple API calls, and cache misses |
| AI response evaluation | 50 queries assessed by 5 reviewers |
| User feedback | 30+ user testers, with a reported satisfaction score above 90 |

These metrics reflect the project's user adoption and evaluation during development.

## Product demonstration

### Desktop academic dashboard

The dashboard provides a consolidated view of academic progress, priority deadlines, courses, and weekly schedules.

![SyncAI desktop academic dashboard](./web_demo.png)

### Mobile experience

The responsive web application supports academic account authentication and conversational assistance on mobile devices.

<p align="center">
  <img src="./mobile_demo.jpeg" alt="SyncAI mobile sign-in with school email, Google and Microsoft" width="240" />
  &nbsp;&nbsp;
  <img src="./mob_demo-chat.png" alt="SyncAI mobile AI chat and study schedule demonstration" width="270" />
</p>

## Problem statement

University students manage academic information across multiple systems, including learning management platforms, assignment portals, discussion forums, and calendars. Fragmented information requires frequent manual checks and makes prioritizing coursework, planning study time, and maintaining academic wellness more difficult.

SyncAI addresses this challenge by:

- Consolidating academic information into a single student-specific workspace.
- Reconciling academic deadlines, announcements, and schedules.
- Providing context-grounded AI responses based on the student's own academic records.
- Supporting natural-language actions such as task creation and calendar updates.
- Delivering scheduled wellness notifications and proactive assistance.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Tailwind CSS, Radix UI, FullCalendar |
| Backend | Python, FastAPI, Pydantic |
| AI and retrieval | OpenAI API, AWS Bedrock, Meta Llama 3.3 70B, intent-routed RAG |
| Data and authentication | Supabase, PostgreSQL, Supabase Auth, Microsoft OAuth 2.0, JWT |
| Caching and background processing | Redis, ARQ |
| Communication | REST APIs, WebSockets |
| Academic integrations | Blackboard, Piazza, Gradescope, Google Calendar |
| AWS infrastructure | EC2, Secrets Manager, Route 53, AWS networking, AWS CDK, CloudFormation |
| Containerization | Docker, Docker Compose |
| Testing and evaluation | pytest, human-reviewed AI evaluation, user feedback |

## System architecture

SyncAI uses a responsive frontend connected to a modular Python backend, with structured relational data retrieval, an AI orchestration pipeline, real-time WebSocket communication, and scheduled background processing.

The diagram summarizes the multi-stage RAG architecture and application components developed during the project. The later provider routing and scheduling implementation are described in the corresponding sections below.

```mermaid
flowchart TB
    USER["Student"] --> WEB["Next.js web application"]
    WEB <-->|"OAuth and user session"| AUTH["Supabase Auth"]
    WEB <-->|"REST and WebSockets"| API["Python / FastAPI backend"]
    API --> INTENT["Intent classification"]
    INTENT <-->|"Query classification"| OPENAI["OpenAI API"]
    INTENT --> RETRIEVAL["Intent-routed context retrieval"]
    RETRIEVAL <--> DB[("Supabase / PostgreSQL")]
    RETRIEVAL <--> REDIS[("Redis")]
    RETRIEVAL --> AI["Response generation"]
    AI <-->|"Context-grounded inference"| BEDROCK["AWS Bedrock / Llama 3.3 70B"]
    AI --> ACTIONS["Structured response and action handling"]
    ACTIONS --> API
    ACTIONS --> DB
    WORKER["Scheduled collection and notification processing"] <--> REDIS
    WORKER --> DB
    WORKER <-->|"Academic data and calendar synchronization"| EXT["Academic platforms and Google Calendar"]
    VAULT["AWS Secrets Manager"] -.-> WORKER
```

The application separates presentation, API handling, retrieval and AI orchestration, persistence, and scheduled workloads. This keeps the core application modular while allowing the API and background worker to run as separate processes.

## AI engineering: Multi-stage RAG

SyncAI implements retrieval-augmented generation without vector embeddings. The retrieval mechanism is designed around structured, user-specific academic information stored in PostgreSQL.

### Intent classification and context selection

The original multi-stage RAG implementation used OpenAI to classify incoming queries into one of five intent categories. The later backend implementation expanded the classifier to six intent categories. The detected intent determines which academic context is required, allowing the backend to select relevant information rather than load the student's entire academic history for every interaction.

The retrieval stage uses relational queries against Supabase/PostgreSQL to assemble student-specific assignments, schedules, tasks, wellness information, and related context.

AWS Bedrock-hosted Meta Llama 3.3 70B was used to generate context-grounded responses from the retrieved information. In the later backend iteration, the active generation path uses OpenAI GPT-4o, with the Bedrock implementation retained as an alternative provider path.

### Retrieval strategy

| Traditional vector-based retrieval | SyncAI's intent-routed retrieval |
| --- | --- |
| Retrieve semantically similar embedded text | Retrieve structured records relevant to the detected intent |
| Requires embedding generation and a vector index | Uses existing relational data in Supabase/PostgreSQL |
| Often optimized for unstructured document search | Optimized for student-specific academic entities, schedules, and time-sensitive information |

The approach is particularly useful when questions depend on known data relationships, deadlines, and ownership boundaries. It also avoids an additional embedding and vector-indexing pipeline for structured academic records.

### Structured responses and application actions

The assistant returns structured JSON responses that separate conversational text from application actions. The backend parses supported actions and routes them through application services, allowing conversations to produce changes such as adding tasks and updating calendar events.

This creates an interaction model in which the LLM interprets natural-language requests while application logic remains responsible for executing supported operations.

### Real-time communication

A WebSocket-based chat interface connects the backend AI pipeline to the frontend. The application supports conversation updates, optimistic message rendering, typing indicators, read receipts, and paginated chat history.

The project achieved response times of 1–3 seconds, including context construction, multiple API calls, and cache misses.

## Academic integration and synchronization

SyncAI was designed to connect academic platforms that have different access mechanisms and data formats.

- **Blackboard:** token-based integration work.
- **Piazza:** course announcements and discussions collected through a scraping library.
- **Gradescope:** assignments and related academic information collected through integration workflows.
- **Google Calendar:** calendar synchronization and supported scheduling operations.

After broader university authorization for direct integration was declined, the project used platform-specific access mechanisms and an AWS-based credential store to support the academic integration workflows. Fetched academic data was retained for up to seven days in the corresponding implementation.

### Scheduled collection and reconciliation

The original collection workflow used 30-minute polling alongside retrieval of missing academic context. The subsequent backend implementation moved periodic external synchronization into a dedicated Redis-backed ARQ worker, with source-specific scheduling and freshness policies.

| Scheduling policy | Implemented behavior in the later backend |
| --- | --- |
| Academic integrations | Independent 10- and 15-minute cron schedules for Gradescope and Piazza |
| Per-user synchronization throttle | Skip a user's sync when the previous sync occurred less than one hour ago |
| Gradescope full course refresh | Every 30 days; assignments refreshed independently |
| Piazza full course refresh | Every 10 days; announcements refreshed independently |
| Proactive processing | Daily briefing and a 30-minute deadline-risk scan |

Collected data is reconciled using external identifiers, course-to-platform mappings, idempotent upserts for mappings, and application-level deduplication of assignments and announcements. Per-user and per-item error handling helps isolate failures during background processing.

The current worker runs scheduled cron jobs rather than accepting on-demand jobs from the API. The conversational pipeline retrieves relevant stored academic records on demand, while calendar workflows can refresh stale calendar context when needed. Google Calendar supports bidirectional synchronization for supported event operations.

## Authentication and user-specific data

SyncAI implemented Microsoft OAuth restricted to university (.edu) accounts, with user-specific data isolation. The responsive frontend also supports school email/password and Google sign-in through Supabase Auth.

The system uses authenticated REST requests, JWT verification, application-level user ownership checks, and user-scoped context retrieval. Academic information is retrieved within the student's own application context rather than treating all records as a shared knowledge base.

AWS Secrets Manager separates integration-related credentials from the application's general academic data store.

## Redis caching and notification workflows

Redis was used for session state, cached user-specific context and responses, and background notification processing.

### Fixed-TTL caching

Context and response caching used a fixed five-minute TTL with no sliding expiration. This design prevents repeated access from indefinitely extending the lifetime of cached academic data during longer conversations.

The caching strategy balances reduced redundant retrieval against the requirement to keep academic deadlines and schedules reasonably fresh.

### Proactive wellness notifications

Redis-backed notification workflows supported scheduled wellness messages, delivery tracking, and up to three retry attempts.

The application distinguishes scheduled background work from interactive chat requests. Persisting proactive messages also allows users to retrieve them through conversation history.

## Deterministic academic prioritization

A subsequent intelligence-engine implementation complements the LLM pipeline with a deterministic priority scoring model. The model evaluates academic commitments across urgency, importance, risk of missing a commitment, workload pressure, context-switching cost, and relevance.

The scoring engine operates without an LLM call, making prioritization behavior explainable and testable. Ranked academic signals support the dashboard's actionable workspace and calendar planning workflows.

This separates reproducible academic decision logic from the language model's role in interpreting questions and generating conversational responses.

## Engineering decisions and trade-offs

| Architectural decision | Engineering rationale |
| --- | --- |
| Multi-stage AI pipeline | Separate intent classification, structured context retrieval, and final response generation |
| Relational RAG without embeddings | Retrieve precise student-specific academic data directly from PostgreSQL without maintaining a vector index |
| Fixed five-minute Redis TTL | Balance response efficiency with freshness of academic context |
| Scheduled collection and on-demand context retrieval | Separate periodic external synchronization from interactive context retrieval; use per-user throttling to limit redundant platform requests |
| REST and WebSockets | Use request-response APIs for application operations and persistent connections for interactive conversation |
| Structured JSON action contract | Separate model-generated conversational text from backend application operations |
| Separate background worker | Isolate periodic synchronization and scheduled notification workloads from interactive API requests |
| Deterministic priority scoring | Keep academic ranking reproducible and testable without relying on LLM judgment |
| Platform-specific integrations | Adapt to different authorization and data-access constraints across academic systems |

## AWS deployment and infrastructure

SyncAI was deployed using Docker on AWS, with EC2 for compute, AWS Secrets Manager for credentials, Route 53 for DNS, and AWS networking for deployment connectivity.

The project also includes infrastructure-as-code work using AWS CDK and CloudFormation. The containerized backend supports separate API, background worker, and Redis processes.

## Evaluation and project impact

The AI assistant was evaluated on a 50-query test set reviewed by five evaluators. User feedback was collected through forms from more than 30 testers, with a reported satisfaction score above 90.

The project reached 100 active users and achieved conversational response times of 1–3 seconds under the project evaluation conditions, including context building, multiple API calls, and cache misses.

Beyond human evaluation, the later backend contains 25 behavioral unit tests for the deterministic intelligence engine, providing a way to assess prioritization logic without invoking an LLM.

## Repository access

The SyncAI application is maintained in a private GitHub organization. This public repository provides a product demonstration and engineering architecture overview of the project without distributing its private source code.

The case study covers functionality developed across project iterations; it does not imply that every historical integration, provider configuration, or workflow is simultaneously active in the latest repository snapshot.
