Test cases mapped to user stories with executable scenarios in Gherkin format.

---

## 🔐 Epic 1: Authentication & Access

### <a name="at-01"></a>AT-01: User Registration & Login

**Related User Story**: [US-01](./User-Stories#us-01)  
**GitHub Issue**: [User Registration & Login](https://github.com/MESW-LES-2025/D/issues/1)

#### Test Case
```gherkin
Scenario: Successful user registration
  Given the user is on the registration page
  When the user enters email "newuser@example.com"
  And the user enters password "SecurePass123!"
  And the user confirms password "SecurePass123!"
  And the user clicks the "Register" button
  Then the user should receive a verification email
  And the user should see a success message "Registration successful"

Scenario: Successful login with valid credentials
  Given the user is on the login page
  And the user has a registered account with email "user@example.com"
  When the user enters email "user@example.com"
  And the user enters password "SecurePass123!"
  And the user clicks the "Login" button
  Then the user should be redirected to the dashboard
  And a session token should be stored
  And the session should persist for 24 hours

Scenario: Failed login with invalid credentials
  Given the user is on the login page
  When the user enters email "user@example.com"
  And the user enters password "WrongPassword"
  And the user clicks the "Login" button
  Then the user should see an error message "Invalid email or password"
  And the user should remain on the login page
```

---

### <a name="at-02"></a>AT-02: Role Assignment

**Related User Story**: [US-02](./User-Stories#us-02)  
**GitHub Issue**: [Role Assignment](https://github.com/MESW-LES-2025/D/issues/2)

#### Test Case
```gherkin
Scenario: Admin assigns Team Manager role to user
  Given the admin is logged in
  And the user "john@example.com" exists with role "Team Member"
  When the admin navigates to the user management page
  And the admin selects user "john@example.com"
  And the admin assigns role "Team Manager"
  And the admin clicks "Save"
  Then the user "john@example.com" should have role "Team Manager"
  And the user should receive a notification about role change

Scenario: User accesses features based on assigned role
  Given the user is logged in with role "Team Member"
  When the user navigates to the task management page
  Then the user should see the "View Tasks" option
  And the user should not see the "Create Task" option
```

---

### <a name="at-21"></a>AT-21: User Account Settings

**Related User Story**: [US-21](./User-Stories#us-21)  
**GitHub Issue**: [User Account Settings](https://github.com/MESW-LES-2025/D/issues/25)

#### Test Case
```gherkin
Scenario: Successful profile picture update
  Given the user is logged in
  And the user is on the account settings page
  When the user clicks on the profile picture upload button
  And the user selects a valid image file (PNG/JPG, < 5MB)
  And the user clicks "Save"
  Then the profile picture should be updated
  And the new picture should be displayed across the application
  And the user should see a success message "Profile picture updated successfully"

Scenario: Failed profile picture update with invalid file
  Given the user is logged in
  And the user is on the account settings page
  When the user clicks on the profile picture upload button
  And the user selects an invalid file (e.g., PDF or > 5MB)
  Then the user should see an error message "Invalid file format or size exceeds 5MB"
  And the profile picture should not be updated

Scenario: Successful name update
  Given the user is logged in
  And the user is on the account settings page
  When the user enters a new name "John Doe"
  And the user clicks "Save Changes"
  Then the user's name should be updated
  And the new name should be displayed in the user profile
  And the user should see a success message "Name updated successfully"

Scenario: Failed name update with empty field
  Given the user is logged in
  And the user is on the account settings page
  When the user clears the name field
  And the user clicks "Save Changes"
  Then the user should see an error message "Name cannot be empty"
  And the name should not be updated

Scenario: Successful password change
  Given the user is logged in with password "OldPass123!"
  And the user is on the account settings page
  When the user enters current password "OldPass123!"
  And the user enters new password "NewPass456!"
  And the user confirms new password "NewPass456!"
  And the user clicks "Change Password"
  Then the password should be updated
  And the user should see a success message "Password changed successfully"
  And the user should be able to login with the new password

Scenario: Failed password change with incorrect current password
  Given the user is logged in
  And the user is on the account settings page
  When the user enters current password "WrongPassword"
  And the user enters new password "NewPass456!"
  And the user confirms new password "NewPass456!"
  And the user clicks "Change Password"
  Then the user should see an error message "Current password is incorrect"
  And the password should not be updated

Scenario: Failed password change with mismatched passwords
  Given the user is logged in
  And the user is on the account settings page
  When the user enters current password "OldPass123!"
  And the user enters new password "NewPass456!"
  And the user confirms new password "DifferentPass789!"
  And the user clicks "Change Password"
  Then the user should see an error message "Passwords do not match"
  And the password should not be updated

Scenario: Successful account deletion
  Given the user is logged in with email "user@example.com"
  And the user is on the account settings page
  When the user clicks "Delete Account"
  And the user sees a confirmation dialog "Are you sure you want to delete your account? This action cannot be undone."
  And the user clicks "Confirm Delete"
  Then the user's account should be permanently deleted
  And all associated user data should be removed
  And the user should be redirected to the homepage
  And the user should see a message "Your account has been successfully deleted"

Scenario: Cancelled account deletion
  Given the user is logged in
  And the user is on the account settings page
  When the user clicks "Delete Account"
  And the user sees a confirmation dialog
  And the user clicks "Cancel"
  Then the account should not be deleted
  And the user should remain on the account settings page
```

---

## ✅ Epic 2: Task Management

### <a name="at-03"></a>AT-03: Create Task with Difficulty

**Related User Story**: [US-03](./User-Stories#us-03)  
**GitHub Issue**: [Create Task with Difficulty](https://github.com/MESW-LES-2025/D/issues/3)

#### Test Case
```gherkin
Scenario: Team manager creates task with difficulty level
  Given the team manager is logged in
  When the manager navigates to "Create Task" page
  And the manager enters title "Implement user authentication"
  And the manager enters description "Set up JWT-based authentication"
  And the manager selects difficulty "Hard"
  And the manager assigns to "jane@example.com"
  And the manager sets due date "2025-11-15"
  And the manager clicks "Create Task"
  Then the task should be created successfully
  And the task should have difficulty "Hard" with 3x point multiplier
  And the assignee should receive a notification
```

---

### <a name="at-04"></a>AT-04: View My Tasks

**Related User Story**: [US-04](./User-Stories#us-04)  
**GitHub Issue**: [View My Tasks](https://github.com/MESW-LES-2025/D/issues/4)

#### Test Case
```gherkin
Scenario: Team member views assigned tasks
  Given the team member is logged in as "jane@example.com"
  And the user has 3 assigned tasks
  When the user navigates to "My Tasks" page
  Then the user should see all 3 assigned tasks
  And each task should display title, difficulty, and due date
  And tasks should be sorted by due date (earliest first)

Scenario: Team member views tasks with no assignments
  Given the team member is logged in
  And the user has no assigned tasks
  When the user navigates to "My Tasks" page
  Then the user should see a message "No tasks assigned"
```

---

### <a name="at-23"></a>AT-23: View Task Details

**Related User Story**: [US-23](./User-Stories#us-23)   
**GitHub Issue**: [View Task Details](https://github.com/MESW-LES-2025/D/issues/49)

#### Test Case
```gherkin
Scenario: Opening the Task Details Sheet
Given the user is on any board or task list
And a task is visible
When the user clicks a task card
Then a Sheet should slide in from the right
And it should display all task details

Scenario: Viewing Core Information
Given the Task Details Sheet is open
When the user views the sheet
Then they should see the task title, description, status, priority, and assignee
And they should see creation and update timestamps

Scenario: Updating Information
Given the Task Details Sheet is open
When the user edits any editable field (title, description, status, priority, assignee)
Then the change should be saved
And the board should update instantly

Scenario: Viewing Activity
Given the Task Details Sheet is open
When the user navigates to the activity section
Then they should see a chronological list of all task events

Scenario: Closing the Sheet
Given the Task Details Sheet is open
When the user closes the sheet
Then the sheet should disappear
And the user should remain on the same board and scroll position
```

---

### <a name="at-05"></a>AT-05: Update Task Status

**Related User Story**: [US-05](./User-Stories#us-05)  
**GitHub Issue**: [Update Task Status](https://github.com/MESW-LES-2025/D/issues/5)

#### Test Case
```gherkin
Scenario: Team member updates task status to In Progress
  Given the team member is logged in
  And the user has a task with status "To Do"
  When the user clicks on the task
  And the user changes status to "In Progress"
  Then the task status should update to "In Progress"
  And the task should appear in the "In Progress" section
  And the team manager should see the updated status

Scenario: Team member completes a task
  Given the team member has a task with status "In Progress"
  When the user changes status to "Completed"
  Then the task status should update to "Completed"
  And points should be automatically calculated and added
  And the user should see a completion feedback message
```

---

### <a name="at-06"></a>AT-06: Edit Task

**Related User Story**: [US-06](./User-Stories#us-06)  
**GitHub Issue**: [Edit Task](https://github.com/MESW-LES-2025/D/issues/6)

#### Test Case
```gherkin
Scenario: Team manager edits task details
  Given the team manager is logged in
  And a task exists with title "Old Task Title"
  When the manager clicks "Edit" on the task
  And the manager changes title to "Updated Task Title"
  And the manager changes difficulty from "Easy" to "Medium"
  And the manager clicks "Save Changes"
  Then the task should be updated with new details
  And the assignee should receive a notification about changes
```

---

### <a name="at-07"></a>AT-07: Delete Task

**Related User Story**: [US-07](./User-Stories#us-07)  
**GitHub Issue**: [Delete Task](https://github.com/MESW-LES-2025/D/issues/7)

#### Test Case
```gherkin
Scenario: Team manager deletes a task
  Given the team manager is logged in
  And a task exists with title "Obsolete Task"
  When the manager clicks "Delete" on the task
  And the manager confirms deletion in the dialog
  Then the task should be removed from the task list
  And the task should be archived in the database
```

---

### <a name="at-08"></a>AT-08: View All Team Tasks

**Related User Story**: [US-08](./User-Stories#us-08)  
**GitHub Issue**: [View All Team Tasks](https://github.com/MESW-LES-2025/D/issues/8)

#### Test Case
```gherkin
Scenario: Team manager views all team tasks
  Given the team manager is logged in
  And the team has 10 tasks assigned to various members
  When the manager navigates to "Team Tasks" page
  Then the manager should see all 10 tasks
  And each task should show assignee, status, difficulty, and due date

Scenario: Team manager filters tasks by status
  Given the manager is on the "Team Tasks" page
  When the manager selects filter "In Progress"
  Then only tasks with status "In Progress" should be displayed
```

---

## 📊 Epic 3: Points & Progress

### <a name="at-09"></a>AT-09: View My Monthly Points

**Related User Story**: [US-09](./User-Stories#us-09)  
**GitHub Issue**: [View My Monthly Points](https://github.com/MESW-LES-2025/D/issues/9)

#### Test Case
```gherkin
Scenario: Team member views current month points
  Given the team member is logged in
  And the user has earned 150 points in October 2025
  When the user navigates to the dashboard
  Then the user should see "150 points" for the current month
  And the points should be displayed prominently on the dashboard
```

---

### <a name="at-10"></a>AT-10: Automatic Point Calculation

**Related User Story**: [US-10](./User-Stories#us-10)  
**GitHub Issue**: [Automatic Point Calculation](https://github.com/MESW-LES-2025/D/issues/10)

#### Test Case
```gherkin
Scenario: Points calculated automatically for Easy task
  Given the user completes a task with difficulty "Easy"
  And the base points for tasks is 10
  When the task status changes to "Completed"
  Then 10 points should be added to the user's balance

Scenario: Points calculated automatically for Hard task
  Given the user completes a task with difficulty "Hard"
  And the base points for tasks is 10
  When the task status changes to "Completed"
  Then 30 points should be added to the user's balance (10 × 3)
```

---

### <a name="at-11"></a>AT-11: View Point History

**Related User Story**: [US-11](./User-Stories#us-11)  
**GitHub Issue**: [View Point History](https://github.com/MESW-LES-2025/D/issues/11)

#### Test Case
```gherkin
Scenario: Team member views point history across months
  Given the team member is logged in
  And the user has earned points in September and October 2025
  When the user navigates to "Point History" page
  Then the user should see a chart with points per month
  And the user should see total points for each month
  And the user can filter by date range
```

---

## 👥 Epic 4: Team Performance

### <a name="at-12"></a>AT-12: View Team Statistics

**Related User Story**: [US-12](./User-Stories#us-12)  
**GitHub Issue**: [View Team Statistics](https://github.com/MESW-LES-2025/D/issues/12)

#### Test Case
```gherkin
Scenario: Team manager views team performance charts
  Given the team manager is logged in
  And the team has completed 50 tasks in October 2025
  When the manager navigates to "Team Statistics" page
  Then the manager should see a chart showing task completion over time
  And the manager should see points earned by each team member
  And the manager should see task status distribution
```

---

### <a name="at-13"></a>AT-13: Leaderboard

**Related User Story**: [US-13](./User-Stories#us-13)  
**GitHub Issue**: [Leaderboard](https://github.com/MESW-LES-2025/D/issues/13)

#### Test Case
```gherkin
Scenario: Team member views leaderboard
  Given the team member is logged in
  And there are 5 team members with various point totals
  When the user navigates to the "Leaderboard" page
  Then the user should see team members ranked by points
  And the user's own position should be highlighted
  And the leaderboard should show rank, name, and points

Scenario: Leaderboard updates in real-time
  Given the user is viewing the leaderboard
  When another team member completes a task
  Then the leaderboard should update automatically
  And rankings should adjust based on new point totals
```

---

### <a name="at-14"></a>AT-14: Periodic Performance Summary

**Related User Story**: [US-14](./User-Stories#us-14)  
**GitHub Issue**: [Periodic Performance Summary](https://github.com/MESW-LES-2025/D/issues/14)

#### Test Case
```gherkin
Scenario: Team manager receives weekly summary email
  Given the team manager has email notifications enabled
  And it is Monday morning
  When the weekly summary job runs
  Then the manager should receive an email summary
  And the email should contain tasks completed last week
  And the email should contain total points earned
  And the email should list top performers
```

---

## 🎮 Epic 5: Gamification

### <a name="at-15"></a>AT-15: Task Completion Feedback

**Related User Story**: [US-15](./User-Stories#us-15)  
**GitHub Issue**: [Task Completion Feedback](https://github.com/MESW-LES-2025/D/issues/15)

#### Test Case
```gherkin
Scenario: User receives feedback on task completion
  Given the team member is logged in
  When the user marks a task as "Completed"
  Then the user should see a celebration animation
  And the user should see a message "Great job! +30 points"
  And a toast notification should appear
```

---

### <a name="at-16"></a>AT-16: Achievements & Badges

**Related User Story**: [US-16](./User-Stories#us-16)  
**GitHub Issue**: [Achievements & Badges](https://github.com/MESW-LES-2025/D/issues/16)

#### Test Case
```gherkin
Scenario: User earns badge for completing 50 tasks
  Given the team member has completed 49 tasks
  When the user completes the 50th task
  Then the user should earn the "Task Master" badge
  And the user should see a badge unlock notification
  And the badge should appear in the user's profile

Scenario: User views earned badges
  Given the user has earned 3 badges
  When the user navigates to their profile
  Then the user should see all 3 badges displayed
  And each badge should show its name and unlock date
```

---

### <a name="at-17"></a>AT-17: Redeem Rewards

**Related User Story**: [US-17](./User-Stories#us-17)  
**GitHub Issue**: [Redeem Rewards](https://github.com/MESW-LES-2025/D/issues/17)

#### Test Case
```gherkin
Scenario: User redeems reward with sufficient points
  Given the user is logged in
  And the user has 500 points
  And a reward "Extra Day Off" costs 400 points
  When the user navigates to the rewards store
  And the user clicks "Redeem" on "Extra Day Off"
  And the user confirms redemption
  Then 400 points should be deducted from the user's balance
  And the user should have 100 points remaining
  And the reward should appear in redemption history

Scenario: User cannot redeem reward with insufficient points
  Given the user has 100 points
  And a reward costs 400 points
  When the user attempts to redeem the reward
  Then the user should see a message "Insufficient points"
  And the redemption should not proceed
```

---

## 🎯 Epic 6: Goals & Milestones

### <a name="at-18"></a>AT-18: Create Team Goals

**Related User Story**: [US-18](./User-Stories#us-18)  
**GitHub Issue**: [Create Team Goals](https://github.com/MESW-LES-2025/D/issues/18)

#### Test Case
```gherkin
Scenario: Team manager creates a team goal
  Given the team manager is logged in
  When the manager navigates to "Create Goal" page
  And the manager enters title "Complete 100 tasks this month"
  And the manager sets target "1000 points"
  And the manager sets deadline "2025-10-31"
  And the manager clicks "Create Goal"
  Then the goal should be created successfully
  And all team members should receive a notification
  And the goal should be visible on the team dashboard
```

---

### <a name="at-19"></a>AT-19: Track Goal Progress

**Related User Story**: [US-19](./User-Stories#us-19)  
**GitHub Issue**: [Track Goal Progress](https://github.com/MESW-LES-2025/D/issues/19)

#### Test Case
```gherkin
Scenario: Team member views goal progress
  Given a team goal exists with target 1000 points
  And the team has earned 600 points toward the goal
  When the user views the goals page
  Then the user should see a progress bar at 60%
  And the user should see "600 / 1000 points"
  And the user should see their individual contribution

Scenario: Goal progress updates in real-time
  Given the user is viewing the goals page
  When another team member completes a task
  Then the progress bar should update automatically
  And the point total should increase
```

---

### <a name="at-20"></a>AT-20: Goal Achievement Notification

**Related User Story**: [US-20](./User-Stories#us-20)  
**GitHub Issue**: [Goal Achievement Notification](https://github.com/MESW-LES-2025/D/issues/20)

#### Test Case
```gherkin
Scenario: Team receives notification when goal is achieved
  Given a team goal exists with target 1000 points
  And the team has 990 points
  When a team member completes a task earning 10+ points
  Then all team members should receive a notification "Goal achieved!"
  And a celebration animation should display on the dashboard
  And the goal status should change to "Completed"
```

---

## 🏢 Epic 7: Organizations

### <a name="at-02"></a>AT-22: Organization Creation

**Related User Story**: [US-22](./User-Stories#us-22)  
**GitHub Issue**: [Organization Creation](https://github.com/MESW-LES-2025/D/issues/27)

#### Test Case
```gherkin
Scenario: Successful organization creation
  Given the user is authenticated and logged in
  And the user is on the organization creation page
  When the user enters organization name "Tech Solutions Inc"
  And the user enters description "A technology consulting company"
  And the user uploads an organization avatar
  And the user selects visibility "Public"
  And the user clicks the "Create Organization" button
  Then the organization should be created successfully
  And the user should see a success message "Organization created successfully"
  And the user should be assigned as the organization owner
  And the user should be redirected to the organization dashboard
  And the organization URL slug should be "tech-solutions-inc"

Scenario: Failed organization creation with duplicate name
  Given the user is authenticated and logged in
  And an organization with name "Tech Solutions Inc" already exists
  When the user is on the organization creation page
  And the user enters organization name "Tech Solutions Inc"
  And the user enters description "Another company"
  And the user clicks the "Create Organization" button
  Then the user should see an error message "Organization name already exists"
  And no new organization should be created
  And the user should remain on the organization creation page

Scenario: Failed organization creation with invalid name
  Given the user is authenticated and logged in
  And the user is on the organization creation page
  When the user enters organization name ""
  And the user enters description "A company without a name"
  And the user clicks the "Create Organization" button
  Then the user should see an error message "Organization name is required"
  And no new organization should be created
  And the user should remain on the organization creation page

Scenario: Organization creation with minimal required fields
  Given the user is authenticated and logged in
  And the user is on the organization creation page
  When the user enters organization name "Minimal Org"
  And the user clicks the "Create Organization" button
  Then the organization should be created successfully
  And the organization should have default visibility "Private"
  And the organization should have no description
  And the organization should have a default avatar
  And the user should be assigned as the organization owner
```

---

## 🔄 Related Documentation
- [User Stories](./User-Stories)
- [UI Mockups](./UI-Mockups)
- [Vision & Domain Analysis](./Vision-and-Domain-Analysis)
- [Technology Stack](./Technology-Stack)