# 🚀 Atlas PDM — Personal Development Manager (Salesforce + AI)

## 🧠 Overview

Atlas PDM is an intelligent personal assistant built on **Salesforce**, designed to help users define, track, and achieve their goals across different areas of life.

But this is not just another CRUD app.

Atlas PDM is built with:

* **Domain-Driven Design (DDD)**
* **Event-Driven Architecture (Sync + Async)**
* **Enterprise patterns (Unit of Work, Selector, Service)**
* **AI integration using Agentforce**

👉 The system reacts to user behavior and generates **real-time AI insights** based on actions.

---

## 🎯 Vision

Most productivity tools require users to constantly think, plan, and adjust.

Atlas changes that.

> Instead of asking “what should I do next?”, the system *tells you* — intelligently.

---

## ⚙️ Architecture Highlights

### 🧱 Core Patterns

* **Domain Layer (DDD)** → business rules encapsulated
* **Service Layer** → orchestration only
* **Selector Layer** → centralized SOQL
* **UnitOfWork (Enterprise)** → transaction management
* **Domain Events** → business-driven triggers
* **Event Dispatcher (Sync)** → immediate reactions
* **Platform Events (Async)** → scalable reactions
* **Agentforce AI Layer** → intelligent insights

---

## 🧩 Architecture Flow

```
LWC (UI)
 ↓
Service Layer
 ↓
Domain Layer (DDD)
 ↓
UnitOfWork
 ↓
Event Dispatcher (SYNC)
 ↓
DML (Database)
 ↓
Platform Events (ASYNC)
 ↓
Agentforce AI
 ↓
AI Insights stored + displayed
```

---

## 🔥 Key Feature — Intelligent Goal Completion

When a user completes a goal:

1. Domain validates business rules
2. Goal is updated via UnitOfWork
3. Domain Event is raised (`GoalCompletedEvent`)
4. Sync Handlers:

   * Update progress
   * Create log
5. Platform Event is published
6. Agentforce AI is triggered
7. AI generates a contextual insight
8. Insight is stored and displayed in UI

👉 The system **reacts automatically** — no manual interaction required.

---

## 🤖 AI Integration (Agentforce)

Atlas uses **real prompt orchestration**, not mock logic.

### Example Prompt

```
You are a personal development assistant.

User Context:
- Goal Name: Learn Apex Patterns
- Category: Professional
- Progress: 100%

Task:
1. Write a motivational message
2. Suggest next step
3. Keep it concise
```

### Example Output

> "You’ve successfully completed your professional goal—great discipline.
> Consider applying this knowledge in a real-world project to reinforce it."

---

## 📦 Data Model (Simplified)

* **Goal__c** → main entity
* **Task__c** → actionable steps
* **Goal_Log__c** → event logs
* **AI_Insight__c** → AI-generated insights
* **Goal_Event__e** → platform event

---

## 🗂️ Project Structure

```
force-app/
└── main/default/
    ├── classes/
    │   └── core/
    │       ├── domain/
    │       ├── service/
    │       ├── selector/
    │       ├── uow/
    │       ├── events/
    │       ├── dispatcher/
    │       ├── handlers/
    │       └── factory/
    │
    ├── lwc/
    │   ├── goalDashboard/
    │   ├── goalDetail/
    │
    ├── objects/
    ├── platformEvents/
    ├── triggers/
```

---

## 🧪 Example Use Case (End-to-End)

**Complete Goal Flow**

* User clicks "Complete Goal"
* Apex Service executes
* Domain enforces rules
* Event is raised
* Handlers execute (sync)
* Platform Event triggers AI
* AI generates insight
* Insight appears in UI

---

## 💡 Why This Project Matters

This project demonstrates:

* Real-world **Salesforce architecture patterns**
* Clean separation of concerns
* **Event-driven thinking**
* Integration of **AI into business workflows**
* Scalable, maintainable design

---

## 🚀 Future Enhancements

* Chat Assistant (LWC + AI)
* Multi-event intelligence (tasks, habits)
* Gamification system
* Daily AI coaching
* External integrations

---

## 🧑‍💻 About the Developer

Salesforce Developer focused on building:

* Scalable architectures
* Clean, maintainable code
* Intelligent systems with real business value

---

## 📌 Final Thought

Atlas PDM is not just about managing goals.

It’s about building a system that:

* Understands user behavior
* Reacts intelligently
* Helps people move forward

---

## ⭐ If you like this project

Give it a star ⭐ and feel free to connect or reach out!

---
