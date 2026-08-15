Title:  
Event-Driven Task Reconciliation System with Temporal Consistency and Auditability  

Background:  
You are tasked with building a system that reconciles task state changes across multiple asynchronous event sources—mirroring the complexity of real-world distributed task management. Your prior work on the Full-Stack Task Manager Application demonstrates familiarity with MERN stack, React state management, and RESTful APIs. However, this problem introduces a new layer: **event-driven reconciliation** where state changes arrive out-of-order, duplicate, or conflict, requiring deterministic resolution and full auditability. The system must handle temporal ambiguity and state drift while maintaining consistency across multiple event sources. This mirrors real-world challenges in distributed systems, such as syncing state between client devices and servers, or reconciling edits from multiple users.  

Problem Statement:  
Design and implement a system that ingests asynchronous task state events from two or more sources (e.g., user actions, external syncs, or background processes) and applies them to a central task state. Events may arrive out-of-order, duplicate, or conflict. Your system must:  
- Reconstruct the current state of each task from the event stream  
- Detect and resolve conflicts deterministically  
- Maintain a complete, immutable audit trail of all events and decisions  
- Replay events to reproduce decisions  
- Ensure idempotency and consistency  

The system must be built using React.js, Node.js, Express.js, MongoDB, and JavaScript, leveraging your existing stack. The core challenge lies in managing **event ordering**, **state reconciliation**, and **auditability** under realistic edge cases.  

Scope:  
This system tracks a single entity: a **Task**. Each task has a unique ID, title, status (e.g., 'to-do', 'in-progress', 'completed'), dueDate, and lastModified timestamp. Events represent state changes (e.g., status update, due date change, title edit). Events may originate from:  
1. **User actions** (via React frontend)  
2. **External syncs** (via Node.js backend)  
3. **Background processes** (e.g., automated reminders or cleanup)  

Events are not guaranteed to be ordered by time. The system must reconstruct the current state of each task from the stream of events, applying changes in a way that is consistent with business logic and audit requirements.  

MVP Scope:  
The MVP must implement the following components:  
1. **Event Ingestion Layer** – A REST API endpoint (`POST /events`) to accept incoming events with:  
   - `eventId` (unique identifier)  
   - `taskId`  
   - `eventType` (e.g., 'status_update', 'due_date_change', 'title_edit')  
   - `eventData` (e.g., `{ status: 'in-progress' }`)  
   - `timestamp` (ISO string)  
   - `source` (e.g., 'user', 'sync', 'background')  

2. **Event Reconciliation Engine** – A backend service that:  
   - Stores events in MongoDB  
   - Applies them to a **current task state**  
   - Detects and resolves conflicts (e.g., two status updates with different values)  
   - Maintains a **reconciliation log** for each task  
   - Ensures idempotency: same event twice → no side effects  

3. **State Query & Audit API** – A REST endpoint (`GET /tasks/:id`) that returns:  
   - The current task state  
   - A list of events that led to it  
   - The reconciliation decision for each conflicting event  

4. **Event Replay Capability** – A CLI or API endpoint (`POST /replay/:taskId`) that replays all events for a task to reproduce the current state  

All components must be implemented using the candidate’s stack: React.js for UI, Node.js + Express.js for backend, MongoDB for persistence.  

Advanced/Bonus Scope:  
- Support for **event versioning**: each event has a version number; replay must support partial replay (e.g., replay from version 5 to 10)  
- Add **real-time sync** via WebSockets to update React UI when task state changes  
- Implement **event filtering** by source, type, or timestamp  
- Add **conflict resolution policies** (e.g., "latest wins", "user wins", "source priority")  
- Support **task history** with time-travel UI (React) to view state at any point in time  

Functional Requirements:  
- The system must accept events via `/events` with all required fields  
- Events must be stored in MongoDB with a unique index on `eventId`  
- The reconciliation engine must:  
  - Reconstruct the current task state from all events  
  - Detect conflicting events (same taskId, same field, different values)  
  - Apply a deterministic resolution strategy (e.g., prioritize 'user' events over 'sync', or use timestamp as tiebreaker)  
  - Log each resolution decision in the reconciliation log  
- The `/tasks/:id` endpoint must return:  
  - `current`: current state of the task  
  - `events`: list of all events  
  - `resolutions`: list of decisions made during reconciliation  
- The `/replay/:taskId` endpoint must replay all events and return the resulting state  
- The system must be idempotent: reprocessing the same event must not change the state  

Non-Functional Requirements:  
- Deterministic behavior: same input → same output  
- Auditability: all events and decisions must be traceable  
- Replayability: events must be replayable in any order  
- Performance: handle up to 100 events per second on a single thread  
- Memory: avoid memory leaks during replay or large event streams  
- Testability: include unit and integration tests  

Constraints:  
- Use only: React.js, Node.js, Express.js, MongoDB, JavaScript, HTML5, CSS3, SQL  
- Do not use: ML/LLM, distributed systems, Kubernetes, external APIs beyond FakeStore, or cloud infrastructure  
- Do not use: Redis, Kafka, RabbitMQ, or message brokers  
- Do not use: OAuth, JWT, or authentication (keep it simple)  
- Do not use: policy engines or predefined rules like "Always prefer Salesforce"  

Deliverables:  
1. Submission — Public GitHub repository URL (required)  
2. Repository contents —  
   - Backend code (Node.js + Express.js)  
   - Frontend (React.js) with UI to submit events and view task state  
   - Sample event fixtures (≥5) covering edge cases  
   - Audit/resolution output from reconciliation  
   - Replay output (state after replay)  
3. Test Suite — Automated tests covering:  
   - Duplicate events  
   - Conflicting events  
   - Late events  
   - Missing events  
   - Replay consistency  
4. Documentation — README with:  
   - Clone → setup → run → test instructions  
   - How to trigger replay  
   - Where fixtures and audit outputs are located