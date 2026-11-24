# Auth requirements

Auth is part of the base of every project. Build both sides at setup.

## API

- **Login** with username (or e-mail) and password; passwords hashed with bcrypt. Plan for a legacy hash format if users migrate from an older system: verify it once, then re-hash.
- **Tokens:** a short-lived JWT access token. If sessions must outlive it, use a refresh mechanism decided at setup (refresh token or sliding renewal). Token lifetimes come from env.
- **Remember me:** changes the session lifetime only, never what the token grants.
- **Throttling:** stricter rate limits on login, forgot-password and reset routes.
- **Account lockout:** after N failed attempts (N from config) the account locks for a period or until an admin unlocks it. Count and lock state are stored per account. The response does not reveal whether the username exists.
- **Forgot / reset password:** a single-use, expiring reset token; an e-mail from a branded template; the link uses the public front-end URL from env. Resetting clears the lockout.
- **Login log:** time, user, IP, user agent, success or failure reason. Admins can view it.
- **Account expiry / disable:** a disabled or expired account cannot log in, and existing tokens stop working on the next check.
- **Current-user mapper:** one function turns the user record into the session user returned by login, refresh and "current user" endpoints. The shape is a type in `packages/shared`. Every endpoint that returns the current user uses this mapper and nothing else.
- **Global guard:** every route is marked public, authenticated or requires-key (see permission.md); an unmarked route is denied. Self-service routes (current user, profile, change password, logout) are authenticated, never public.

## Web

- **One auth context** holds the session user and exposes login, logout and the permission resolver used by `useCan`.
- **`lib/http`** attaches the token, and on 401 clears the session and sends the user to login with a return-to path.
- **Return-to:** after login the user lands on the page they first asked for, if they may see it; otherwise on the home page.
- **Route guards:** a protected-route wrapper (logged in) and a permission-route wrapper (has key). A forbidden page shows a clear "no access" view instead of a blank screen.
- **Pages:** login, forgot password, reset password, login history (admin), my profile including change password.

## Adding a field to the user

New user data must reach the web the same way every time:
1. Add it to the user record and migration.
2. Add it to the session-user type in `packages/shared`.
3. Add it to the current-user mapper.
4. Make sure the web refreshes its stored session (re-login, refresh or a current-user fetch) so already-logged-in users do not carry a stale shape with the new field missing.

Skipping step 3 or 4 is the classic "field is undefined for some users" bug.
