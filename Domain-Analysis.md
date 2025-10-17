This document describes the domain of TaskUp, identifying key roles, entities, behaviors, and business rules to guide system design.

---

## 1. Actors / Roles

| Role                          | Description |
|-------------------------------|-------------|
| **Admin / Manager**        | Creates and assigns tasks, defines points and rewards, manages groups, tracks progress |
| **User / Employee / Participant** | Completes tasks, earns points, redeems rewards, tracks progress |
| **System**                     | Calculates points, tracks task completion, enforces business rules, sends notifications |

---

## 2. Key Entities / Concepts

| Entity                         | Description |
|--------------------------------|-------------|
| **Task**                       | A unit of work that can be assigned, completed, and tracked |
| **Reward**                     | Items or perks that users can redeem using points |
| **Point / Score**              | Assigned for task completion and tracked per user |
| **Group / Team / Community**   | Organizes users and tasks; managed by Managers |
| **Achievement**        | Gamification elements to incentivise participation |

---

## 3. Behaviors

- Users **earn points** upon completing tasks  
- Users **redeem points** to claim rewards  
- Users **track progress** via dashboards or notifications  
- Managers **monitor performance** and **adjust points or rewards** if necessary  
- System **calculates totals**, **checks for eligibility** for rewards/badges, and **sends alerts**  

---

## 4. Business Rules

- Each task can only be completed **once per user**  
- Rewards may have **stock limits** or **availability constraints**  
- Groups can have **multiple managers**  
- Achievements may be awarded based on **milestones or task streaks**  

---

## 5. UML

```mermaid
classDiagram
    %% Entities
    class Manager {
        +string name
        +string email
        +createTask()
        +assignTask()
        +defineReward()
    }

    class User {
        +string name
        +string email
        +int pointsBalance
        +completeTask()
        +redeemReward()
    }

    class Task {
        +string title
        +string description
        +int points
        +date dueDate
        +status
    }

    class Group {
        +string name
        +list members
        +list managers
    }

    class Reward {
        +string name
        +int costInPoints
        +int availability
        +redeem()
    }

    class Badge {
        +string name
        +string criteria
        +award()
    }

    %% Relationships
    Manager "1" -- "*" Task : assigns
    Manager "1" -- "*" Group : manages
    Manager "1" -- "*" User : couldBe
    User "1" -- "*" Task : completes
    User "1" -- "*" Reward : redeems
    User "*" -- "1" Group : belongsTo
    Task "*" -- "1" Group : belongsTo
    User "*" -- "*" Badge : earns