**Status**: Ended  
**Duration**: 24 Oct - 7 Nov, 2025  
**Sprint Goal**: Establish project foundation, authentication system, and basic task management

---

## 📋 Planned Work

This iteration focused on setting up the project infrastructure, implementing user authentication, role assignment, and creating the core task management functionality with team goals.

---

## 🎯 User Stories Planned

| US-ID | Title | Value | Estimation | Related |
|-------|-------|-------|------------|---------|
| [US-01](./User-Stories#us-01) | User Registration & Login | Must-Have | 5 (around 1 day) | [AT-01](./Acceptance-Test-Cases#at-01), [UI-01](./UI-Mockups#ui-01), [UI-02](./UI-Mockups#ui-02) |
| [US-02](./User-Stories#us-02) | Role Assignment | Must-Have | 3 (around 4h) | [AT-02](./Acceptance-Test-Cases#at-02), [UI-11](./UI-Mockups#ui-11) |
| [US-03](./User-Stories#us-03) | Create Task with Difficulty | Must-Have | 5 (around 1 day) | [AT-03](./Acceptance-Test-Cases#at-03), [UI-08](./UI-Mockups#ui-08) |
| [US-04](./User-Stories#us-04) | View My Tasks | Must-Have | 3 (around 4h) | [AT-04](./Acceptance-Test-Cases#at-04), [UI-07](./UI-Mockups#ui-07) |
| [US-18](./User-Stories#us-18) | Create Team Goals | Should-Have | 5 (around 1 day) | [AT-18](./Acceptance-Test-Cases#at-18), [UI-03](./UI-Mockups#ui-03) |

**Total Story Points (planned)**: 21

---

## 🚀 Key Deliverables

### Infrastructure
- Basic UI components (shadcn/ui + Tailwind CSS)
- Better Auth integration

### Features
- User registration and login system
- Role-based access control (Team Manager / Team Member)
- Task creation with difficulty levels (Easy, Medium, Hard)
- Task listing and viewing
- Team goals creation and management
- Basic dashboard layout with navigation

### Database Schema
- Users table with role support
- Tasks table with difficulty and assignee
- Goals table with targets and deadlines
- Sessions table for authentication

---

## 📊 Project Backlog

![Project Backlog - Iteration 1](https://github.com/MESW-LES-2025/D/blob/main/docs/images/Iteration%201%20-%20Start.png)

> **Note**: Visit the [GitHub Project Board](https://github.com/orgs/MESW-LES-2025/projects/4/views/1) for real-time status updates.

---

## 🎯 User Stories Implemented

| US-ID | Title | Value | Estimation | Related |
|-------|-------|-------|------------|---------|
| [US-01](./User-Stories#us-01) | User Registration & Login | Must-Have | 5 (around 1 day) | [AT-01](./Acceptance-Test-Cases#at-01), [UI-01](./UI-Mockups#ui-01), [UI-02](./UI-Mockups#ui-02) |
| [US-21](./User-Stories#us-21) | User Account Settings | Should-Have | 5 (around 1 day) | [AT-21](./Acceptance-Test-Cases#at-21), [UI-05](./UI-Mockups#ui-05) |

Completed story points: 10 / 21 (≈ 48%)

---

## 📑 Sprint Retrospective

### What went well
- Repository and environment were set up correctly and early.
- Tasks were reasonably divided across the iteration duration.
- User Stories were well structured and prioritized.
- Chosen User Stories aligned with system priorities.

### What didn't go well / should be improved
- Team coordination and management can be improved — clearer ownership and daily syncs recommended.
- Learning curve with unfamiliar frameworks/libraries impacted velocity.
- Some estimations were optimistic; consider using historical velocity for next planning.
- Agile ceremonies need more consistent enforcement (shorter planning, clearer acceptance criteria).

### How we will improve
- Establish clearer task ownership and accountability guidelines
- Increase peer programming sessions to address knowledge gaps (during class)
- Conduct more frequent individual progress check-ins
- Improve communication for quicker problem-solving
- Schedule mid-sprint reviews to adjust priorities as needed

### Workflow at the end of Iteration
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/650603d7-aaf1-4242-b85e-301909a5090f" />

> **Note**: Visit the [GitHub Iteration Board](https://github.com/orgs/MESW-LES-2025/projects/4/views/4) for this iteration's full backlog.

---

## ✅ Features Implemented

Implemented (Done)
- User Registration
- User Account Settings

Already worked on (In Progress)
- Role Assignment (US-02)
- Create Task with Difficulty (US-03)
- View My Tasks (US-04)

### Screenshots
#### User Registration
![User Registration](https://github.com/user-attachments/assets/c9d2c61c-c296-4e5f-af5d-6c75ee094eeb)
#### User Authorization
![User Authorization](https://github.com/user-attachments/assets/1744a0f9-4354-488f-974c-e79151792c19)
#### User Account Settings
![Account Settings](https://github.com/user-attachments/assets/c930e9cf-1ebc-4db4-a4da-a1b060034ca9)
---

## 🔗 Related Documentation
- [User Stories](./User-Stories)
- [Acceptance Test Cases](./Acceptance-Test-Cases)
- [UI Mockups](./UI-Mockups)
- [Technology Stack](./Technology-Stack)
- [Vision & Domain Analysis](./Vision-and-Domain-Analysis)
