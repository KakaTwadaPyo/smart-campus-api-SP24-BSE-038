# Fixes

## Bug 1: Corrected a Syntax Error That Prevented the Application from Starting

- File: `src/models/ServiceRequest.js`

- Why it happened: A missing comma after the priority field definition caused a JavaScript syntax error when the seed script was run.

- Fix: The missing comma was added to restore valid object syntax and allow the application to start normally.

## Bug 2: Prevented Incorrect Admin Authorization

- File: `src/middleware/auth.js`

- Why it happened: The authorization check used the assignment operator (`=`), which set the role value to `admin` rather than comparing it.

- Fix: The assignment operator was replaced with the strict equality operator (`===`) so that administrative access is granted only to users with the admin role.

## Bug 3: Enforced the Service Request Workflow

- File: `src/utils/workflow.js`

- Why it happened: The previous validation logic permitted a request to move from its current status to any later status. This allowed invalid transitions, such as moving directly from `Submitted` to `Closed`.

- Fix: Status validation now permits only the immediate next step in the workflow.

## Bug 4: Corrected the Open-Request Statistics

- File: `src/routes/requests.js`

- Why it happened: The open-request count included requests with all statuses except `Resolved`, even though `Closed` requests should also be excluded.

- Fix: The statistics logic now counts only requests with `Submitted`, `Assigned`, or `In Progress` status.

## Bug 5: Restricted Student Access to Their Own Requests

- File: `src/routes/requests.js`

- Why it happened: The route for retrieving one request did not verify whether the student was the owner of that request.

- Fix: The route now applies the same ownership and administrator checks already used by the edit and delete routes.

## Bug 6: Removed Passwords from Returned User Records

- File: `src/models/User.js`

- Why it happened: API responses could include the complete user document, exposing the password hash.

- Fix: The model now removes the password field before a user record is returned by an API response.

## Bug 7: Improved Invalid-ID and Error Handling

- File: `src/middleware/errorHandler.js`

- Why it happened: Invalid MongoDB IDs were handled as internal server errors and returned detailed stack traces.

- Fix: Invalid input now produces a `400 Bad Request` response, and stack trace information is no longer exposed to clients.

## Warning: Duplicate Email Index

- File: `src/models/User.js`

- Why it happened: The email field was assigned a unique index through `unique: true`, while a separate `schema.index()` declaration added the same index again.

- Fix: The redundant `schema.index()` declaration was removed.