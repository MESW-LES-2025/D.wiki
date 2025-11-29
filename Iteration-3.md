**Status**: On-Going             
**Duration**: 21 Nov - 5 Dezembro, 2025                  
**Sprint Goal**: Improve base features implemented

---

## 📋 Planned Work

This iteration focuses on completing the implementation of the main, basic features the application offers and continue to evolve them further.

---

## 🎯 User Stories Planned

| US-ID | Title | Value | Estimation | Related |
|-------|-------|-------|------------|---------|
| [US-06](./User-Stories#us-06) | Edit Task | Should-Have | 6 (around 4h) | [AT-06](./Acceptance-Test-Cases#at-06), [UI-09](./UI-Mockups#ui-09) |
| [US-15](./User-Stories#us-15) | Task Completion Feedback | Should-Have | 3 (around 4h) | [AT-15](./Acceptance-Test-Cases#at-15), [UI-03](./UI-Mockups#ui-03) |
| [US-07](./User-Stories#us-07) | Delete Task | Should-Have | 2 (around 1h) | [AT-07](./Acceptance-Test-Cases#at-07), [UI-09](./UI-Mockups#ui-09) |

**Total Story Points**: 11

---

## 🚀 Key Deliverables

### Infrastructure
- Enhanced task editing components with validation
- Task completion feedback system with notifications
- Task deletion with confirmation and cascading updates
- Real-time points recalculation engine

### Features
- Edit Task: In-line editing with permission-based access control
- Task Completion Feedback: Multi-level feedback system (ratings, comments, completion notes)
- Delete Task: Soft deletion with archive system and points reversal
- Real-time Points Synchronization: Instant points updates across all interfaces
- Completion Workflow: Status transitions with validation rules

### Database Updates
- Points recalculation on task edits/completion/deletion
- Monthly points aggregation updates
- Completion notification system
- Deletion impact analysis on user points

### Technical Focus
- React Components with hooks for state management
- Real-time Updates using WebSocket connections
- Form Validation with Formik/Yup for task editing

---

## 📊 Workflow at the start of Iteration

<img width="auto" height="auto" alt="iteration 3 - start" src="https://github.com/user-attachments/assets/40b4428e-2617-48e4-aa99-d12b37e93eb5" />


> **Note**: Visit the [GitHub Project Board](https://github.com/orgs/MESW-LES-2025/projects/4/views/1) for real-time status updates.

---

## 🔗 Related Documentation
- [User Stories](./User-Stories)
- [Acceptance Test Cases](./Acceptance-Test-Cases)
- [UI Mockups](./UI-Mockups)
- [Technology Stack](./Technology-Stack)
- [Vision & Domain Analysis](./Vision-and-Domain-Analysis)