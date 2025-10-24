## 👨‍💼 Team Manager

### Scenario: Manager assigns difficulty levels to tasks
**Given** a manager is creating or editing a task  
**When** they select a difficulty level "Hard"  
**Then** the system should assign the correct base points  
**And** the difficulty should appear in the task list  

### Scenario: Manager lists all team tasks
**Given** a manager is logged in  
**When** they open the Team Tasks dashboard  
**Then** they should see all tasks for their team with assignee, status, and due date  

### Scenario: Manager tracks team progress
**Given** a manager has active tasks assigned to their team  
**When** they open the Progress Overview tab  
**Then** they should see completion percentages and leaderboards updated in real time  

### Scenario: Manager creates and assigns tasks
**Given** a manager is logged in  
**When** they create a new task and assign it to users  
**Then** those users should see the task in their task list  
**And** the system should send notifications  

### Scenario: Manager sets team goals
**Given** a manager wants to define a new goal  
**When** they create a goal with start and end dates  
**Then** the goal should be visible to all team members  
**And** progress should update automatically  

---

## 👤 Regular User

### Scenario: User sees total points for current month
**Given** a user is logged in  
**When** they open their dashboard  
**Then** their total monthly points should be displayed correctly  

### Scenario: User views assigned tasks
**Given** a user has pending tasks  
**When** they open "My Tasks"  
**Then** all pending tasks should be listed with title, due date, and points  

### Scenario: User marks task as completed
**Given** a user has a pending task  
**When** they mark it as complete  
**Then** the system should award points and update their leaderboard position  

### Scenario: User views leaderboard
**Given** multiple users belong to the same team  
**When** one user opens the leaderboard  
**Then** they should see their rank and points relative to others  

### Scenario: User receives feedback on completion
**Given** a user completes a task  
**When** the completion is processed  
**Then** they should see a confirmation message with points earned  
**And** receive any eligible rewards or badges  

---

## 🏅 Goal Achiever User

### Scenario: Goal achiever collects points
**Given** a goal achiever completes a task  
**When** the system calculates points  
**Then** their total points should increase accordingly  

### Scenario: Goal achiever redeems rewards
**Given** a goal achiever has enough points  
**When** they redeem a reward  
**Then** the system should deduct the points and confirm redemption  

### Scenario: Goal achiever views team goal progress
**Given** the team has an active goal  
**When** the goal achiever opens the goal page  
**Then** they should see the progress bar and their personal contribution  

---

## 😅 Lazy User

### Scenario: Lazy user receives incentive or challenge
**Given** a user has not completed tasks recently  
**When** the system checks for inactivity  
**Then** the system should send a motivational challenge notification  

### Scenario: Lazy user sees impact on team
**Given** a user belongs to a team with visible performance data  
**When** they open the team dashboard  
**Then** they should see how their participation affects team performance  

---

## ⚙️ System

### Scenario: System notifies users of updates
**Given** a manager updates a task or goal  
**When** the system processes the change  
**Then** all affected users should receive notifications  

### Scenario: System calculates points based on difficulty
**Given** a completed task has a defined difficulty level  
**When** the system processes completion  
**Then** the correct point multiplier should be applied  

### Scenario: System displays real-time leaderboard
**Given** multiple users complete tasks  
**When** any user views the leaderboard  
**Then** rankings should be displayed in real time  

### Scenario: System sends periodic summaries to managers
**Given** a new reporting period starts  
**When** the scheduled summary job runs  
**Then** managers should receive a summary of team progress  
