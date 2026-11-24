# Permission

There is **no default permission model**. Each project designs its own. The **mechanism** is fixed, so whatever the design, there is exactly one place that defines rights and one way each side checks them.

## The mechanism (fixed)

1. **Keys** are defined once in `packages/shared/src/permissions`. A key names a screen or an action (for example `orders.view`, `orders.export`). Both apps import them; nobody types a key as a string literal.
2. **One resolver** answers "may this user do key K (on this record)?". Its inputs come from the session user (roles, user type, grants, scopes). The API uses it and the web uses the same logic or the same data, so the two never disagree.
3. **API:** one global guard. Every controller route carries exactly one of three markings: **public** (no login), **authenticated** (any logged-in user, for self-service routes such as current user, my profile, change password, logout), or **requires key K**. A route with no marking is denied. Never mark a self-service route public. Record-level scope is enforced in the service query, not only at the route.
4. **Web:** one route guard (`requires key K`) for pages; one `useCan(K)` hook for buttons and sections; the sidebar menu is generated from the same keys, so a hidden page never shows in the menu.
5. **Both sides ship together.** A UI check without the API check is not a permission. Never defer the API side to a follow-up.
6. **No ad hoc checks:** no `role === '…'`, `userType === …` or `isAdmin` comparisons in components, pages, controllers or services. If a rule cannot be expressed through the resolver, extend the resolver.

## Design questionnaire (ask at setup, before writing any permission code)

Ask the user and record the answers in the project's `CLAUDE.md` under "Permission design":

1. **Who uses the system?** List the user types (for example staff, customer, partner) and whether a type limits what roles it can hold.
2. **What carries the rights?** Roles only, rights per user, or roles with per-user overrides?
3. **How fine-grained?** Screen-level (can open the page), action-level (can export, approve, delete), or both?
4. **Where do rights live?** Editable at runtime by an admin (stored in the database with an admin matrix screen) or fixed in code (changes need a deploy)?
5. **Row-level scope?** Does a user see only some records (their own, their team, their sites or tenant)? Which entities, and is the scope part of the user's data or a separate assignment?
6. **Special modes?** Read-only users, temporary access, impersonation, super-admin. Which of these exist?
7. **What happens on denial?** Hide, disable with a tooltip, or show and explain? The default is to hide in menus and show a "no access" page on direct navigation.

Do not guess the answers or pick a role set. If the user says "decide for me", propose a concrete design in a few lines, get a yes, then record it.

## When the design changes later

Change the resolver and the key list. Pages and controllers that use keys through the mechanism do not change, which is the reason the mechanism exists.
