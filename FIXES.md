# FIXES

## Bug 1: Missing comma in ServiceRequest model
- File: src/models/ServiceRequest.js
- Why it happened: A comma was missing after the `priority` field, so the file had a syntax error and the app, tests and lint could not run.
- Fix: Added the comma after the `priority` line.

## Bug 2: requireAdmin used = instead of ===
- File: src/middleware/auth.js
- Why it happened: `req.user.role = 'admin'` assigns the role instead of comparing it, so the check was always true and every logged-in user became an admin.
- Fix: Changed it to `req.user.role === 'admin'`.

## Bug 3: Any student could read another student's request
- File: src/routes/requests.js
- Why it happened: `GET /api/requests/:id` never checked the owner, while PUT and DELETE did.
- Fix: Added the `isOwnerOrAdmin` check and a 403 response for other students.

## Bug 4: Stats counted Closed requests as unresolved
- File: src/routes/requests.js
- Why it happened: The filter was `status != Resolved`, so `Closed` requests were counted as open.
- Fix: Now it only counts the open statuses (Submitted, Assigned, In Progress), kept in `OPEN_STATUSES` in src/utils/workflow.js.

## Bug 5: Status could skip steps
- File: src/utils/workflow.js
- Why it happened: `canTransition` returned `next > current`, so a request could jump forward over several steps (e.g. Submitted to Resolved).
- Fix: Changed it to `next === current + 1` so it only moves one step forward.

## Bug 6: Error handler leaked stack traces and gave 500 for bad input
- File: src/middleware/errorHandler.js (and an id check in src/routes/requests.js)
- Why it happened: The handler sent `err.stack` to the client, and an invalid id like `abc` caused a Mongoose CastError that came back as 500.
- Fix: The stack is only logged on the server, 500 errors send a generic message, Cast/Validation errors return 400, and invalid ids are rejected with 400 before reaching the database.

## Bug 7: Password hash returned in API responses
- File: src/models/User.js
- Why it happened: Register, login and `/me` returned the whole user document, including the bcrypt password hash.
- Fix: Added a `toJSON` transform that removes `password` from every user response.

## Bug 8: Mongoose duplicate index warning
- File: src/models/User.js
- Why it happened: The email index was defined twice, once with `unique: true` on the field and again with `userSchema.index(...)`, which printed a duplicate index warning on startup.
- Fix: Removed the extra `userSchema.index` line and kept `unique: true` on the field.
