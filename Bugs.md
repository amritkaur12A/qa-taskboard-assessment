# QA Testing Report

## Application Tested
Taskboard

## Test Date
15 June 2026

## Tester
Amrit

## Bugs Found

### BUG-001: Task card layout breaks when task title exceeds the max length

**Category**
UI handling

**Severity:**
 Medium
 
**Priority:**
 P3

**Business Impact:**
This reduces readbility by creating a poor experience that can lead to lower user engagement and trust in the application.


**Description**
when a user add task's title having more that max characters allowed, sometime the app shows invalid input error on UI but in some scenarios the text overflow from the Task card.

**Steps**
1. Go to any project
2. Add task title having long length or exceed maxmimum allowed character length. use endpoint POST /api/projects/:id/tasks, with title as mandatory param in request body.
3. assign a status and add it.

When task title exceeds the maxmium allowed character length then in the app task card layout breaks and data gets overflow out of the card but either the app handles the long legth of the title correclty or it can show a relevant message like max character length reached.


**Screenshot**
"qa-taskboard-assessment\Screenshorts\Title length exceeds.png"



---

### BUG-002: While switching between multiple user role profiles, projects on the dashboard are not dynamically getting update as per the role.

**Category**
Security

**Priority:**
 P1
 
**Severity:**
 High

**Business Impact:**
As user from different role can temporarily view projects belong to other users after account switching, this can leads to unauthorized data exposure and a potential brech of access control requirement.


**Description**
While countinously swicthing from one role account to another, project on the dashboard are not getting updated dynamically until the page is refreshed.

**Steps**
1. Login with a Admin User and view the projects on the dashboard. Use enpoint POST /api/auth/login with valid email and password.
2. Now go to another tab sign out and again sign In with another account having viewer role.
3. view the projects on the dashboard for the viewer without refreshing the page.

**Expected**
When logged in account changes, projects on the dashboard must update automatically without requiring a manual refresh.

**Actual**
project on the dashboard are not getting updated dynamically until the page is refreshed. due to this viewer is able to see projects of Admin temporarily.

**Screenshot**
In the mentioned screenshot the profile loggedin is of ADMIN but only 1 project is visible to the Admin instead of 3.
"qa-taskboard-assessment\Screenshorts\Projects not updating.png"

---

### BUG-003: Same login password working for different role.

**Category**
Security

**Severity:**
High
 
**Priority:**
P1

**Business Impact:**
This leads to weaken Security and increases the changes of unautorized data access allowing users to potentially gain elevated privilege.

**Description**
While we are having different roles for different users like Admin, Member and viewer having specific access permissions assigned to each role. Then using same login password for all roles can weaken the Security.

**Steps**
1. Login with different roles like Admin, Viewer and member using same password. Use enpoint POST /api/auth/login with valid email and password.


**Expected**
Different password must be generated for different roles.

**Actual**
Same login password is working for all roles.

---

### BUG-004: Task count is not getting updated dynamically when a task is deleted in any project

**Category**
Data Integrity

**Severity:**
 medium
 
**Priority:**
 P2

**Business Impact:**
task count becomes in accurate when a task is deleted thus making users confused and can lead to incorrect decisions based on outdated data

**Description**
The total task count mentioned on each project card is not getting automatically updated when a task is deleted until refreshed manually.

**Steps**
1. Check the total task count of a project
2. open the project delete any task. Use endpoint DELETE /api/tasks/:id
3. check the updated count without refreshing the page.


**Expected**
total task count mentioned on each project card is not getting dynamically updated when a task is deleted until refreshed. Working fine when a new task is created.

**Actual**
total task count mentioned on each project card must get updated dynamically without manual refresh.  

