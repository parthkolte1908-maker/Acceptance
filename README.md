# Acceptance
given-when-then

# Acceptance Criteria and Definition of Ready (DOR)

## College Event Management System

## 1. Introduction

Acceptance criteria are conditions that a user story must satisfy to be accepted.

We use the Given - When - Then framework.

- **Given:** Initial situation.
- **When:** User performs an action.
- **Then:** Expected result.

---

## 2. Acceptance Criteria for Six User Stories

### User Story 1: User Registration

As a student, I want to register an account so that I can access the system.

| Given | When | Then |
|---|---|---|
| Student is on registration page | Enters valid details | Account is created |
| Invalid email | Clicks Register | Error message appears |
| Email is already registered | Submits the form | Duplicate email is rejected |

### User Story 2: User Login

As a student, I want to log in to access my account.

| Given | When | Then |
|---|---|---|
| Account exists | Enters correct password | Login successful |
| Wrong password | Clicks Login | Error message appears |
| Required fields are empty | Clicks Login | Required field message appears |

### User Story 3: View Events

As a student, I want to view college events.

| Given | When | Then |
|---|---|---|
| Student is logged in | Opens Events page | Events are displayed |
| No events available | Opens Events page | No events message appears |

### User Story 4: Register for Event

As a student, I want to register for an event.

| Given | When | Then |
|---|---|---|
| Event is available | Clicks Register | Registration successful |
| Already registered | Clicks Register again | Duplicate registration rejected |
| Registration is closed | Tries to register | Registration closed message appears |

### User Story 5: Manage Events (Admin)

As an admin, I want to manage college events.

| Given | When | Then |
|---|---|---|
| Admin is logged in | Adds a new event | Event is created |
| Event exists | Updates event details | Changes are saved |
| Event is selected | Clicks Delete and confirms | Event is deleted |

### User Story 6: View Participants

As an admin, I want to view registered participants.

| Given | When | Then |
|---|---|---|
| Admin is logged in | Opens participant list | Participants are displayed |
| Participants are registered | Selects an event | Event participants are displayed |
| No participants registered | Opens participant list | No participants message appears |

---

## 3. Definition of Ready (DOR)

Definition of Ready (DOR) is a checklist used to ensure that a user story is clear, complete and ready before development begins.

### DOR Checklist

- [ ] User story is clearly written.
- [ ] Requirements are properly defined.
- [ ] Acceptance criteria are available.
- [ ] All required information is available.
- [ ] UI design is available if required.
- [ ] Dependencies are identified.
- [ ] Story is estimated by the development team.
- [ ] Product owner has approved the story.

---

## 4. Technologies Used

- HTML
- CSS
- Markdown
- Git
- GitHub

---

## 5. Conclusion

Acceptance criteria help the development team understand what needs to be implemented.

Definition of Ready ensures that every user story is properly understood, documented and approved before development begins.

Thus, Acceptance Criteria and DOR help in developing a quality College Event Management System.

---

**Project: College Event Management System**

**Document: Acceptance Criteria and DOR**
