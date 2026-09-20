# Acorn Scholarship Fund - Manual Test Plan

**Application:** Mentor Management System
**Document Version:** 1.0.0
**Last Updated:** September 20, 2026

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Test Environment and Prerequisites](#2-test-environment-and-prerequisites)
3. [Test Execution Guidelines](#3-test-execution-guidelines)
4. [General Tests (All Roles)](#4-general-tests-all-roles)
5. [Associate Role Tests](#5-associate-role-tests)
6. [Chair Role Tests](#6-chair-role-tests)
7. [Mentor Role Tests](#7-mentor-role-tests)
8. [Appendix A: Test Result Record](#appendix-a-test-result-record)
9. [Appendix B: Defect Report Template](#appendix-b-defect-report-template)

---

## 1. Introduction

### Purpose

This document describes the manual test plan for the Acorn Scholarship Fund
Mentor Management System. It is intended for a human tester executing tests
in a web browser. Each test case lists preconditions, steps, and expected
results.

### Scope

**In scope:**

- Login, logout, and navigation
- Role-specific dashboards and pages for the associate, chair, and mentor
  roles
- Form creation, validation, save, and submission
- Alert viewing and filtering
- Mentor-to-associate assignment
- Form review, approval, rejection, and document upload
- Board reports

**Out of scope:**

- Administrator functions (covered separately)
- Automated (Selenium) tests, which are specified in `doc/test_specs`
- Performance, load, and penetration testing

### References

- `doc/USER_MANUAL.md` - describes application features and workflows
- `doc/test_specs/` - automated Selenium test specifications
- `public/AGENT.md` - project guidelines and test account credentials

### Roles Under Test

| Role      | Summary of Responsibilities                                        |
| --------- | ------------------------------------------------------------------ |
| Associate | Create and submit scholarship/grant applications and payment forms |
| Chair     | Oversee mentors and associates, review and approve forms, reports  |
| Mentor    | Monitor assigned associates and their forms, communicate by alerts |

---

## 2. Test Environment and Prerequisites

### Environment

- Application deployed to Firebase Hosting (test environment) or served
  locally with the Firebase emulator suite
- Modern browser with JavaScript enabled (Chrome, Firefox, Safari, or Edge)
- Screen resolution of at least 1024x768
- Pop-up blocker disabled (required for board reports, which open a new tab)

### Test Accounts

One account per role is required.

### Test Data Preconditions

Before executing the role-specific sections, confirm the following test
data exists (create it through the application if missing):

1. The associate account is assigned to the mentor account. If not, a chair
   must assign one (see test CHR-08). Some mentor tests require an active
   assignment.
2. The associate has at least one saved (draft) form and one submitted form,
   so form lists and counts are non-empty.
3. At least one alert has been sent to each test account, so alert tables
   are non-empty.
4. A test invoice file (small PDF or image) is available on the tester's
   machine for upload tests.

---

## 3. Test Execution Guidelines

1. Execute tests in the order listed within each section. Later tests may
   depend on data created by earlier tests.
2. Record the result of each test (Pass / Fail / Blocked) using the template
   in Appendix A.
3. For any failure, file a defect using the template in Appendix B. Include
   screenshots where possible.
4. Unless a test says otherwise, start each test at the login page
   (`/index.html`) and log in with the account for the role being tested.
5. After each test, log out using the **Logout** button in the header
   (id `logout-btn`) unless the test states otherwise.
6. Do not use real student or employee data. Use fictitious names,
   addresses, and schools only.

---

## 4. General Tests (All Roles)

These tests apply to every role. Run them once per role.

### GEN-01: Successful Login

**Objective:** Verify a user can log in and lands on the role-specific
dashboard.

**Steps:**

1. Navigate to `/index.html`.
2. Enter the email and password for the role under test.
3. Click the **Login** button.

**Expected Result:** The user is authenticated and redirected to the
role-specific dashboard (`/associate/dashboard.html`, `/chair/dashboard.html`,
or `/mentor/dashboard.html`). The header shows the correct dashboard name.

### GEN-02: Failed Login

**Objective:** Verify invalid credentials are rejected.

**Steps:**

1. Navigate to `/index.html`.
2. Enter a valid email with an incorrect password.
3. Click the **Login** button.

**Expected Result:** The user stays on the login page and an error message
is displayed. No dashboard is reachable.

### GEN-03: Logout

**Objective:** Verify logout ends the session.

**Steps:**

1. Log in.
2. From the dashboard, click the **Logout** button (id `logout-btn`).

**Expected Result:** The user is redirected to `/loggedout.html`.
Navigating back to a dashboard URL requires logging in again.

### GEN-04: Dashboard (Menu) Button

**Objective:** Verify the header **Dashboard** button returns the user to
their dashboard from any page in their area.

**Steps:**

1. Log in and navigate to any sub-page (for example, the alerts page).
2. Click the **Dashboard** button (id `menu-btn`) in the header.

**Expected Result:** The user returns to their role-specific dashboard.

### GEN-05: Browser Back Navigation

**Objective:** Verify the browser back button works between pages.

**Steps:**

1. Log in and navigate from the dashboard to a sub-page, then to a
   detail page (for example, an alert detail).
2. Press the browser's back button twice.

**Expected Result:** Each back step returns to the previous page without
errors, and page content reloads correctly.

### GEN-06: Edit Profile

**Objective:** Verify a user can update their own profile.

**Steps:**

1. Log in and click **Edit Profile** on the dashboard.
2. Change the street address, unit, or ZIP code fields.
3. Save the profile.

**Expected Result:** A confirmation ("Profile has been saved") is shown,
and the user returns to the dashboard. Reopening Edit Profile shows the
updated values.

### GEN-07: Access Control Between Roles

**Objective:** Verify users cannot open pages belonging to another role.

**Steps:**

1. Log in as an associate.
2. Manually enter a chair page URL (for example, `/chair/dashboard.html`)
   in the address bar.

**Expected Result:** Access is denied or the user is redirected; chair data
is not displayed. Repeat with other role/URL combinations.

---

## 5. Associate Role Tests

Log in with the associate account for all tests in this section unless
stated otherwise.

### ASC-01: Dashboard Content

**Objective:** Verify the associate dashboard displays correctly.

**Steps:**

1. Log in as an associate.
2. Review the dashboard sections: My Profile, Create Forms, Alerts
   Received, and My Forms.

**Expected Result:**

- My Profile shows the associate's first name, last name, and assigned
  mentor name.
- Six form creation buttons are shown: Create Associate Scholarship
  Application, Create Associate Payment Form, Create Dependent Scholarship
  Application, Create Dependent Payment Form, Create Individual Grant
  Application, and Create Returning Recipient Notification.
- Alert counts (new and in-process) match the alerts table.
- The My Forms table lists the associate's forms with type, date, and
  status.

### ASC-02: View Alerts Received

**Objective:** Verify the associate can list and open received alerts.

**Steps:**

1. From the dashboard, click **View Alerts Received**.
2. Note the alerts table contents.
3. Click the first alert row to open it.

**Expected Result:** The alerts page lists received alerts with date,
status, and title. Opening an alert shows its full detail, including
status, sender, and description.

### ASC-03: Alert Filtering

**Objective:** Verify alert filters work.

**Steps:**

1. On the alerts page, set Alert Type to **Task** and click **Refresh**.
2. Set a From Date and To Date range and click **Refresh**.
3. Change Sort By to **Sender** and click **Refresh**.

**Expected Result:** The table refreshes each time and shows only alerts
matching the selected filters, in the chosen sort order.

### ASC-04: Create and Save an Associate Scholarship Application

**Objective:** Verify the associate scholarship application can be filled
in and saved as a draft.

**Steps:**

1. From the dashboard, click **Create Associate Scholarship Application**.
2. Confirm the Associate Profile and Address sections are pre-filled from
   the profile.
3. Fill in the remaining required fields:
   - Cypress Department
   - Date Hired (use the date picker)
   - Average Hours Per Week (a number from 1 to 100)
   - Work Status (Full Time, Part Time, or PRN)
   - Educational Institution
   - Program/Degree
   - Enrollment Status
   - How did you choose your field of study? (at least 50 characters)
   - What are your career goals and aspirations? (at least 50 characters)
4. Check the signature checkbox.
5. Click **Save**.

**Expected Result:** A confirmation alert appears. After accepting it, the
form is stored as a draft. The form appears in the My Forms table with an
in-progress/draft status.

### ASC-05: Field Validation on the Scholarship Application

**Objective:** Verify invalid input is rejected.

**Steps:**

1. Open a saved draft application (or start a new one).
2. Enter each of the following invalid values, attempt to save, and note
   the result:
   - ZIP code with 4 digits
   - Average Hours Per Week of 0 and of 101
   - An essay answer shorter than 50 characters
   - A required field left blank
3. Correct the values and save.

**Expected Result:** Each invalid entry produces a clear validation error
and the form is not saved until all entries are valid.

### ASC-06: Submit an Application

**Objective:** Verify a completed application can be submitted.

**Steps:**

1. Open a saved draft application with all required fields complete.
2. Click **Submit**.
3. Return to the dashboard.

**Expected Result:** The form status changes to Submitted in the My Forms
table. The submitted form can no longer be edited.

### ASC-07: Save vs. Submit Behavior

**Objective:** Verify the difference between Save and Submit.

**Steps:**

1. Create a new application, fill in a few fields, and click **Save**.
2. From the dashboard, reopen the form and confirm the entered values are
   retained and still editable.
3. Complete and submit the form.
4. Attempt to reopen it for editing.

**Expected Result:** Saved forms retain data and remain editable. Submitted
forms are read-only.

### ASC-08: Cancel Discards Changes

**Objective:** Verify the Cancel button abandons the form.

**Steps:**

1. Start a new application and enter some data.
2. Click **Cancel** (confirm the prompt if one appears).

**Expected Result:** The user returns to the dashboard and the unsaved data
is not stored as a form.

### ASC-09: Dependent Scholarship Application

**Objective:** Verify the dependent application can be created and saved.

**Steps:**

1. From the dashboard, click **Create Dependent Scholarship Application**.
2. Fill in the associate information and all dependent fields (name, email,
   phone, address, education information, and both essays).
3. Check both the associate and dependent signature checkboxes.
4. Click **Save**.

**Expected Result:** The form saves successfully and appears in the My
Forms table.

### ASC-10: Associate Payment Form with Invoice Upload

**Objective:** Verify the payment form and its invoice upload.

**Steps:**

1. From the dashboard, click **Create Associate Payment Form** (select the
   associate payment option on the selection page if prompted).
2. Fill in the required fields, including:
   - Educational Institution
   - Scholarship Amount (between $1 and $4000)
   - Institution mailing address
3. Click **Upload Invoice**, select the test PDF or image file, and confirm
   the upload succeeds.
4. Click **Submit**.

**Expected Result:** The invoice uploads without error, the form submits,
and the My Forms table shows the payment form as submitted.

### ASC-11: Payment Amount Validation

**Objective:** Verify scholarship amount limits are enforced.

**Steps:**

1. Start an associate payment form.
2. Enter an amount of 0, then an amount over 4000, attempting to save each
   time.

**Expected Result:** Both out-of-range amounts are rejected with a clear
error message.

### ASC-12: Individual Grant Application

**Objective:** Verify the individual grant application can be created.

**Steps:**

1. From the dashboard, click **Create Individual Grant Application**.
2. Complete all required fields.
3. Save the form, then reopen it and submit it.

**Expected Result:** The grant application saves and submits successfully
and is listed in My Forms.

### ASC-13: My Forms Status Tracking

**Objective:** Verify form statuses update as forms progress.

**Steps:**

1. Create one form and save it as a draft.
2. Create and submit a second form.
3. Review the My Forms table on the dashboard.

**Expected Result:** The draft shows an in-progress status and the
submitted form shows Submitted. After a chair or mentor acts on a form
(see chair tests), the associate sees the updated status on the dashboard
and receives an alert.

---

## 6. Chair Role Tests

Log in with the chair account for all tests in this section unless stated
otherwise.

### CHR-01: Dashboard Content and Counts

**Objective:** Verify the chair dashboard displays correct information.

**Steps:**

1. Log in as a chair.
2. Review each dashboard section: My Profile, Mentors, My Alerts,
   Associates, and Forms.

**Expected Result:**

- My Profile shows the chair's first and last name (read-only fields).
- Mentors section shows the total mentor count and the number of
  unassigned mentors.
- Associates section shows the total associate count and the number of
  unassigned associates.
- Forms section shows counts of submitted scholarship applications,
  chair-approved applications, submitted and chair-approved grant
  applications, and new and unfinished payment forms.
- Counts agree with the records visible through the View Mentors, View
  Associates, and View Forms pages.

### CHR-02: View Mentors and Mentor Detail

**Objective:** Verify the mentor list and detail pages.

**Steps:**

1. From the dashboard, click **View Mentors**.
2. On the mentors page, click the **View Mentor** link on the first row.
3. Return using the page's **Back** button.

**Expected Result:** The mentors page lists all mentors. The detail page
shows the selected mentor's information. Back returns to the mentors list.

### CHR-03: View Associates and Associate Detail

**Objective:** Verify the associate list and detail pages.

**Steps:**

1. From the dashboard, click **View Associates**.
2. Click the **View Associate** link on the first row.
3. Review the associate's details, including mentor assignment.

**Expected Result:** The associates page lists all associates with their
mentor assignments. The detail page shows the selected associate's
information.

### CHR-04: Assign a Mentor to an Associate

**Objective:** Verify the chair can assign a mentor to an unassigned
associate.

**Precondition:** At least one associate has no mentor (see the unassigned
count on the dashboard).

**Steps:**

1. From the dashboard, click **View Associates**.
2. Open an unassigned associate and choose the option to select a mentor.
3. On the Select Mentor page, review the mentor table, including each
   mentor's current mentee count.
4. Select one mentor using the checkbox in that row.
5. Click **Assign Mentor**.

**Expected Result:** A confirmation message names the assigned mentor and
associate. The unassigned associate count on the dashboard decreases by
one, and the associate's detail page now shows the mentor.

### CHR-05: Assign Mentor Validation

**Objective:** Verify assignment requires a selection.

**Steps:**

1. Open the Select Mentor page for an associate.
2. Click **Assign Mentor** without checking any mentor checkbox.

**Expected Result:** An error message ("No mentor has been selected") is
shown and no assignment is made.

### CHR-06: View and Filter Alerts Received

**Objective:** Verify the chair can view and filter received alerts.

**Steps:**

1. From the dashboard, click **View Alerts Received**.
2. Apply each filter: Alert Type (Information, Task), Alert Status, and a
   From/To date range. Click **Refresh** after each change.
3. Open an alert via its **View Alert** link.

**Expected Result:** The table refreshes to show only matching alerts. The
alert detail shows title, type, date, status, sender, and description.

### CHR-07: View Alerts Sent

**Objective:** Verify the chair can review alerts they have sent.

**Steps:**

1. From the dashboard, click **View Alerts Sent**.
2. Apply filters and open a sent alert.

**Expected Result:** Sent alerts are listed with correct status
information, and the detail view matches what was sent.

### CHR-08: View Forms List

**Objective:** Verify the forms list and its filters.

**Steps:**

1. From the dashboard, click **View Forms**.
2. Filter by form type and by status. Refresh after each change.
3. Open a submitted scholarship application.

**Expected Result:** The forms list shows applications and payment forms
matching the filters. Opening a form shows its full contents in read-only
fields, along with its name, status, status date, and signed flag.

### CHR-09: Approve a Form by Chair

**Objective:** Verify the chair approval step.

**Steps:**

1. Open a submitted scholarship application from the forms list.
2. Enter an approved amount in the Approval section (within the allowed
   range).
3. Click **Approve by Chair**.
4. Return to the dashboard.

**Expected Result:** The form status changes to reflect chair approval.
The chair-approved applications count on the dashboard increases, and the
submitted applications count decreases accordingly.

### CHR-10: Approve a Form by Board

**Objective:** Verify the board approval step.

**Precondition:** At least one form has chair approval.

**Steps:**

1. Open a chair-approved form from the forms list.
2. Click **Approve by Board**.

**Expected Result:** The form status advances to board-approved, and the
dashboard counts update.

### CHR-11: Reject a Form

**Objective:** Verify a form can be rejected with a reason.

**Steps:**

1. Open a submitted form from the forms list and choose the reject option.
2. On the Reject Form page, confirm the form type and applicant name are
   displayed.
3. Enter a rejection reason and confirm the rejection prompt.

**Expected Result:** A confirmation ("This form has been rejected") is
shown. The form returns to draft status for the applicant, and the
applicant receives a task alert containing the rejection reason.

### CHR-12: Reject Validation

**Objective:** Verify rejection requires a reason.

**Steps:**

1. Open the Reject Form page for a submitted form.
2. Leave the reason blank and attempt to reject.
3. Enter a reason longer than 2000 characters and attempt to reject.

**Expected Result:** Both attempts are rejected with clear error messages,
and the form status does not change.

### CHR-13: Upload a Document to a Form

**Objective:** Verify the chair can attach a document to a form.

**Steps:**

1. Open a form from the forms list.
2. Click **Upload Document** and select the test file.

**Expected Result:** The document uploads successfully and is associated
with the form.

### CHR-14: Board Reports

**Objective:** Verify the board approval reports.

**Precondition:** Pop-up blocker is disabled.

**Steps:**

1. From the dashboard, click **View Reports**.
2. Confirm the From Date defaults to 120 days before today and the To Date
   defaults to today.
3. Click **Open Scholarship Report**.
4. Click **Open Individual Grant Report**.
5. Repeat with a custom date range.

**Expected Result:** Each report opens in a new browser tab and lists the
board-approved forms for the selected period and type.

### CHR-15: Edit Chair Profile

**Objective:** Verify the chair can update their own profile.

**Steps:**

1. From the dashboard, click **Edit Profile**.
2. Update an address field and save.

**Expected Result:** A save confirmation is shown and the change persists
when the profile is reopened.

---

## 7. Mentor Role Tests

Log in with the mentor account for all tests in this section unless stated
otherwise. The mentor account must have at least one assigned associate
(see Section 2 prerequisites).

### MNT-01: Dashboard Content

**Objective:** Verify the mentor dashboard displays correctly.

**Steps:**

1. Log in as a mentor.
2. Review the dashboard sections: My Profile, My Associates, My Alerts,
   and Forms.

**Expected Result:**

- My Profile shows the mentor's first and last name.
- My Associates table lists the associates assigned to this mentor, with
  last name, first name, and dependents.
- Alert counts (new and in-process) match the alerts table.
- Forms counts show new and unfinished applications, grant applications,
  and payment forms for the mentor's associates.

### MNT-02: Mentor with No Assignments

**Objective:** Verify dashboard behavior when the mentor has no associates.

**Precondition:** A mentor account with no assignments (have a chair
unassign or use a fresh mentor account).

**Steps:**

1. Log in as the unassigned mentor.

**Expected Result:** The My Associates table shows a "no data" message
instead of rows, and the page loads without errors.

### MNT-03: View Associate Detail

**Objective:** Verify the mentor can view an assigned associate.

**Steps:**

1. From the dashboard, click the **View Associate** link on a row of the
   My Associates table.
2. Review the associate's information.
3. Return to the dashboard.

**Expected Result:** The associate detail page shows the selected
associate's profile information.

### MNT-04: View Associates List

**Objective:** Verify the View Associates button.

**Steps:**

1. From the dashboard, click **View Associates**.

**Expected Result:** The associates page lists only the associates
assigned to this mentor, not other mentors' associates.

### MNT-05: View and Filter Alerts

**Objective:** Verify alert viewing and filtering for the mentor.

**Steps:**

1. From the dashboard, click **View Alerts Received**.
2. Apply type, status, and date range filters, clicking **Refresh** after
   each.
3. Open an alert and read its detail.
4. Return to the dashboard and click **View Alerts Sent**.

**Expected Result:** Received and sent alerts are listed correctly,
filters narrow the results as expected, and alert details display fully.

### MNT-06: View Forms for Assigned Associates

**Objective:** Verify the mentor can review their associates' forms.

**Steps:**

1. From the dashboard, click **View Forms**.
2. Filter the list by form type and status.
3. Open a submitted form.

**Expected Result:** The list shows forms belonging to the mentor's
assigned associates. The form detail is read-only and matches what the
associate submitted.

### MNT-07: Form Counts Accuracy

**Objective:** Verify dashboard form counts match the forms list.

**Steps:**

1. Note the new and unfinished application, grant, and payment form counts
   on the dashboard.
2. Open the forms list and count the matching records.

**Expected Result:** The dashboard counts agree with the filtered lists.

### MNT-08: Scholarship Agreement Document

**Objective:** Verify the scholarship agreement page renders correctly.

**Steps:**

1. Open the agreement page (`/mentor/agreement.html`) for an associate as
   directed by the workflow in use.

**Expected Result:** The agreement displays the associate's name and the
full agreement text, formatted for printing and signature.

### MNT-09: Award Letters

**Objective:** Verify the associate and dependent award letters.

**Steps:**

1. Open the associate award letter page (`/mentor/award_assoc.html`).
2. Open the dependent award letter page (`/mentor/award_depend.html`).

**Expected Result:** Each letter renders with the recipient name, award
amount, school, and date populated, and is formatted as a printable
letter.

### MNT-10: Edit Mentor Profile

**Objective:** Verify the mentor can update their own profile.

**Steps:**

1. From the dashboard, click **Edit Profile**.
2. Update an address field and save.

**Expected Result:** A save confirmation is shown and the change persists
when the profile is reopened.

---

## Appendix A: Test Result Record

Copy this table for each test run.

| Test ID | Date | Tester | Result (Pass/Fail/Blocked) | Defect ID | Notes |
| ------- | ---- | ------ | -------------------------- | --------- | ----- |
| GEN-01  |      |        |                            |           |       |
| GEN-02  |      |        |                            |           |       |
| ...     |      |        |                            |           |       |

---

## Appendix B: Defect Report Template

For each failure, record:

- **Defect ID:** (assigned by tracker or tester)
- **Test ID:** (for example, ASC-06)
- **Date and tester:**
- **Role and account used:**
- **Browser and version:**
- **Steps to reproduce:** (numbered, from login)
- **Expected result:**
- **Actual result:**
- **Screenshots or error messages:** (attach or paste)
- **Severity:** (Blocker / Major / Minor / Cosmetic)

---

**Copyright (c) 2026 Acorn Scholarship Fund Inc. All Rights Reserved.**

