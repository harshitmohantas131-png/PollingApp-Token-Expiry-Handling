# Still In? – Bug Fix Log

Please document all the fixes you implemented below. For each fix, describe:
1. **The Problem**: What was going wrong?
2. **The Discovery**: How did you find it (e.g., Network Tab, console, code audit)?
3. **The Fix**: What code did you change and why?

---

## 🛠️ Your Fixes

### 1. Expired Token Returns Wrong HTTP Status (500 Instead of 401)
- **Problem**: When a token expires, the backend middleware `server/middleware/auth.js` throws a `TokenExpiredError`. The current catch block returns a generic `500 Internal Server Error` instead of a `401 Unauthorized` status. This prevents the frontend from identifying a session expiry.
- **Discovery**: Code audit of `server/middleware/auth.js` and observing that JWT verification errors are handled with a generic `500` status.
- **Solution**: Update the catch block to return `401 Unauthorized` specifically when the error is a `TokenExpiredError`.

### 2. Voting Logic Allows Duplicate Votes
- **Problem**: The backend route `server/routes/poll.js` checks if a user has already voted by comparing `req.user.email` (string) with items in `votedUserIds` (which stores numeric user IDs). This type mismatch causes the search to always return `undefined` (falsy), allowing users to vote infinitely.
- **Discovery**: Code audit of `server/routes/poll.js`. We observed `votedUserIds.find(id => id === req.user.email)` checks a number against a string and always fails.
- **Solution**: Replace the flawed search with a type-safe checks using `votedUserIds.includes(req.user.id)` (since both are numbers) to correctly identify if the user has already voted.

### 3. Frontend Ignores Authentication Errors
- **Problem**: In `client/src/api/client.js`, there is no Axios response interceptor to handle `401` errors globally. As a result, the frontend does not clear the invalid token/user from local storage or redirect to `/login` when unauthorized.
- **Discovery**: Code audit of `client/src/api/client.js` and checking that no global response handlers are present.
- **Solution**: Implement an Axios response interceptor that intercepts `401` responses, clears localStorage, and redirects the user to `/login`.

### 4. Polling Interval Keeps Running After Expiry
- **Problem**: The `setInterval` in `client/src/pages/Dashboard.jsx` continues to query `/api/poll` every 10 seconds even when the token/session expires, causing unnecessary network requests and leaking resources.
- **Discovery**: Code audit of `client/src/pages/Dashboard.jsx`.
- **Solution**: Stop the polling interval using `clearInterval` as soon as the session ends or user logs out, and redirect the user back to the login screen.

// Created by Harshit Mohanta