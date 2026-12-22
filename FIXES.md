# Fixes and Improvements

## 1. Corrected a Syntax Error That Prevented the Application from Starting

**Affected file:** `src/models/ServiceRequest.js`

**Cause:** A missing comma after the priority field definition caused a JavaScript syntax error when the seed script was run.

**Resolution:** The missing comma was added to restore valid object syntax and allow the application to start normally.

## 2. Prevented Incorrect Admin Authorization

**Affected file:** `src/middleware/auth.js`

**Cause:** The authorization check used the assignment operator (`=`), which set the role value to `admin` rather than comparing it.

**Resolution:** The assignment operator was replaced with the strict equality operator (`===`) so that administrative access is granted only to users with the admin role.

## 3. Enforced the Service Request Workflow

**Affected file:** `src/utils/workflow.js`

**Cause:** The previous validation logic permitted a request to move from its current status to any later status. This allowed invalid transitions, such as moving directly from `Submitted` to `Closed`.

**Resolution:** Status validation now permits only the immediate next step in the workflow.

## 4. Corrected the Open-Request Statistics

**Affected file:** `src/routes/requests.js`

**Cause:** The open-request count included requests with all statuses except `Resolved`, even though `Closed` requests should also be excluded.

**Resolution:** The statistics logic now counts only requests with `Submitted`, `Assigned`, or `In Progress` status.

## 5. Restricted Student Access to Their Own Requests

**Affected file:** `src/routes/requests.js`

**Cause:** The route for retrieving one request did not verify whether the student was the owner of that request.

**Resolution:** The route now applies the same ownership and administrator checks already used by the edit and delete routes.

## 6. Removed Passwords from Returned User Records

**Affected file:** `src/models/User.js`

**Cause:** API responses could include the complete user document, exposing the password hash.

**Resolution:** The model now removes the password field before a user record is returned by an API response.

## 7. Improved Invalid-ID and Error Handling

**Affected file:** `src/middleware/errorHandler.js`

**Cause:** Invalid MongoDB IDs were handled as internal server errors and returned detailed stack traces.

**Resolution:** Invalid input now produces a `400 Bad Request` response, and stack trace information is no longer exposed to clients.

## Warning Resolved: Duplicate Email Index

**Affected file:** `src/models/User.js`

**Cause:** The email field was assigned a unique index through `unique: true`, while a separate `schema.index()` declaration added the same index again.

**Resolution:** The redundant `schema.index()` declaration was removed.