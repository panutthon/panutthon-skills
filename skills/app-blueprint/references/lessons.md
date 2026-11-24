# Lessons: pitfalls seen in real internal systems

Each of these happened more than once. The rules in SKILL.md exist to prevent them.

**Component forks drift.** A page needed a multi-select, the shared Select was single-only, so a second component appeared. Months later there were several selects with different heights, keyboard behaviour and dark-mode bugs, and a restyle had to touch every one. Extend the shared one instead.

**Popups clipped or hidden inside modals.** Select menus and calendars rendered inside a modal's scroll container were cut off or appeared behind the modal. Primitives must portal their popups (or use the top layer) and sit above the modal.

**Esc closes the wrong layer.** Pressing Esc in a popover inside a modal closed the modal and lost the user's input. Esc must close only the innermost layer. Test it whenever layers nest.

**Ad hoc role checks outlive the design.** Checks like `role === 'manager'` scattered across components were missed when the permission model changed, leaving screens open or wrongly closed. Every check goes through keys and the resolver.

**UI-only permission.** A button was hidden but the API still accepted the call. Both sides ship together.

**New user field is undefined.** A field was added to the user table, but the web kept a stored session from before, or one endpoint built the user object by hand. Use one current-user mapper and refresh the stored session (see auth.md).

**Naive vs UTC timestamps.** Mixing "stored as local time" with code that assumed UTC shifted dates by hours, broke "today" filters near midnight, and moved calendar items. Decide once and convert only in the time helper.

**Migration not applied in one environment.** Code went out to an environment whose database lacked the new column. Apply migrations as part of the start command, and check migration status before declaring a deploy done.

**Missing env var in production.** A feature worked in development, but production lacked a new key, such as the public URL used in e-mail links. Validate env at start-up, and keep `.env.example` complete.

**Thai bold missing in PDF.** PDF export registered only the regular Thai font, so bold headers printed as empty boxes. Register regular and bold from the shared font files.

**CDN fonts on an intranet.** Fonts loaded from a public CDN failed on networks without internet access, and the layout shifted. Self-host.

**A second library for the same job.** Someone preferred another toast or date library and added it for one page. Two styles, two APIs, and twice the bundle. Swap inside the wrapper or keep the owner.

**Filters that only work client-side.** Lists filtered in the browser broke once data grew past one page. Lists use server-side pagination and filtering from the start.

**Inline copies of business constants.** Status codes typed as numbers in several files went out of sync between web and API. Constants live in `packages/shared`.
