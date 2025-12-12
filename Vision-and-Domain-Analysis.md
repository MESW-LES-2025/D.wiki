## TaskUp – _Turn every task into a win_

<table border="1" cellpadding="10">
  <!-- Vision row -->
  <tr>
    <td colspan="4" style="vertical-align: top; background-color:#f2f2f2;">
      <b><a href="#vision">Vision</a></b>
      <p>Make goal achievement fun, engaging, and rewarding through gamification — 
      helping companies, families, and communities stay motivated and recognized.</p>
    </td>
  </tr>

  <!-- Columns row -->
  <tr>
    <td style="vertical-align: top; text-align: left;">
      <b><a href="#target-group">Target Group</a></b>
      <p><b>Primary:</b> Companies and organizations.<br>
      <b>Secondary:</b> Families and communities.<br>
      <b>Users:</b> Admins, Managers, Organizers, Participants.</p>
    </td>
    <td style="vertical-align: top; text-align: left;">
      <b><a href="#needs">Needs Addressed</a></b>
      <p>Low engagement, poor visibility, lack of motivation, and ineffective reward systems — 
      solved through transparent and rewarding progress tracking.</p>
    </td>
    <td style="vertical-align: top; text-align: left;">
      <b><a href="#product">Product Overview</a></b>
      <p>TaskUp is a gamification platform turning tasks into achievements.<br>
      Features include task management, points system, rewards store, leaderboards, and analytics — adaptable to multiple contexts.</p>
    </td>
    <td style="vertical-align: top; text-align: left;">
      <b><a href="#company-goals">Company Goals</a></b>
      <ul>
        <li>Reach 100 000 registered users within 2 years.</li>
        <li>Increase user retention by demonstrating that engaged users are 3x more likely to complete tasks on time versus non-users.</li>
        <li>Achieve 90% user satisfaction with integration depth and reliability.</li>
        <li>Capture significant user bases in each segment of our target groups.</li>
      </ul>
    </td>
  </tr>
</table>

---

### 🎯 Vision

TaskUp aims to make goal achievement fun, engaging, and rewarding.
  
By gamifying daily tasks, goals, and achievements, TaskUp helps companies, families, and communities stay motivated, recognize contributions, and build a culture of collaboration and progress.

---

### 👥 Target Group

- **Primary:** Companies and organizations looking to boost engagement, motivation, and productivity.  
- **Secondary:** Families and communities who want to organize shared tasks, chores, or goals in a fun and rewarding way.  
- **Users:**  
  - **Admins/Managers/Organizers:** define tasks, goals, and rewards.  
  - **Participants/Members:** complete tasks, earn points, and exchange them for perks or recognition.

---

### 💡 Needs

Across workplaces, families, and communities, people often face challenges with:
- Low motivation or engagement in routine activities.  
- Lack of visibility and recognition for individual contributions.  
- Difficulty managing and tracking shared responsibilities.  
- Reward systems that feel arbitrary or uninspiring.  

TaskUp solves these by turning task completion into a transparent, rewarding, and enjoyable experience — transforming everyday goals into measurable progress.

---

### 📦 Product

TaskUp is a **gamification platform** that adapts to multiple contexts — corporate, family, or community-based.  

**Core features include:**
- **Task Management:** create and track shared or individual tasks.  
- **Points System:** earn points for completing activities, weighted by importance or effort.  
- **Rewards Store:** exchange points for rewards, privileges, or recognition defined by the group.  
- **Leaderboards & Badges:** encourage friendly competition and celebrate milestones.  
- **Analytics Dashboard:** gain insights on participation, engagement, and overall progress.  
- **Flexible Contexts:** works for companies, family groups, clubs, or volunteer organizations.

---

### 🎯 Company Goals

- Establish TaskUp as the leading platform for gamified productivity across work, family, and community environments.  
- Continuously improve engagement and motivation through simple, enjoyable, and rewarding task management.  
- Deliver a seamless experience for both organizers and participants, reducing friction in goal tracking and reward management.  
- Build strong integrations with popular tools and platforms to make TaskUp part of people's daily routines.  
- Ensure scalability, security, and adaptability to support diverse user groups and organizational sizes.  
- Foster a culture of recognition and progress — helping teams and individuals turn every task into a win.

---

## 🌍 Domain Analysis

This section describes the domain of TaskUp, identifying key roles, entities, behaviors, and business rules to guide system design.

### Actors / Roles

| Role                          | Description |
|-------------------------------|-------------|
| **Admin / Manager**        | Creates and assigns tasks, defines points and rewards, manages groups, tracks progress |
| **User / Employee / Participant** | Completes tasks, earns points, redeems rewards, tracks progress |
| **System**                     | Calculates points, tracks task completion, enforces business rules, sends notifications |

### Key Entities / Concepts

| Entity                         | Description |
|--------------------------------|-------------|
| **Task**                       | A unit of work that can be assigned, completed, and tracked |
| **Reward**                     | Items or perks that users can redeem using points |
| **Point / Score**              | Assigned for task completion and tracked per user |
| **Group / Team / Community**   | Organizes users and tasks; managed by Managers |
| **Achievement**        | Gamification elements to incentivise participation |

### Behaviors

- Users **earn points** upon completing tasks  
- Users **redeem points** to claim rewards  
- Users **track progress** via dashboards or notifications  
- Managers **monitor performance** and **adjust points or rewards** if necessary  
- System **calculates totals**, **checks for eligibility** for rewards/badges, and **sends alerts**

### Business Rules

1. Each task can only be completed **once per user**  
2. Rewards may have **stock limits** or **availability constraints**  
3. Groups can have **multiple managers**  
4. Achievements may be awarded based on **milestones or task streaks**

---

## 🗺️ Domain Model (UML)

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
```

---

## 📋 Requirements Overview

### Functional Requirements
1. **Task Management System**: Create, assign, track, and complete tasks with point values
2. **Points System**: Automatically calculate and track points per user based on task completion
3. **Rewards Store**: Allow users to browse and redeem rewards using accumulated points
4. **Leaderboards & Badges**: Display rankings and award achievements for milestones
5. **Analytics Dashboard**: Provide insights on participation, engagement, and overall progress
6. **Group Management**: Support multiple groups with flexible membership and management
7. **Notifications**: Alert users about task assignments, achievements, and reward availability

### Non-Functional Requirements
- **Performance**: Real-time point calculations and leaderboard updates
- **Security**: Role-based access control; secure user authentication and data protection
- **Scalability**: Support diverse organizational sizes from small families to large enterprises
- **Usability**: Intuitive interface for both organizers and participants; minimal learning curve
- **Flexibility**: Adaptable to multiple contexts (corporate, family, community)
- **Integration**: API support for connecting with popular productivity tools and platforms

---

## 🔄 Related Documentation
- [User Stories](./User-Stories)
- [Technology Stack](./Technology-Stack)
- [Acceptance Test Cases](./Acceptance-Test-Cases)
- [UI Mockups](./UI-Mockups)