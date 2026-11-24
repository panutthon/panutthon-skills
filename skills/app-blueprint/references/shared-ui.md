# Shared UI: catalogue and contracts

These are **contracts, not looks**. Each project designs its own appearance; every primitive must still meet its contract. All live in `apps/web/src/components/ui`, each has a row in that folder's `README.md`, and pages import them from there only.

## Contract every primitive meets

- **Tokens only:** colours, radius, spacing, font come from tokens (see styling-and-fonts.md). No hard-coded hex values or font names.
- **One height scale:** inputs, selects, date pickers and buttons of the same size are the same height, so a filter row lines up.
- **Dark mode:** looks right in both themes with no per-page overrides.
- **Keyboard and focus:** reachable by Tab; Enter/Space activate; Esc closes the innermost open layer only; focus returns to the trigger on close; dialogs trap focus.
- **Inside modals:** popups (select menus, calendars, dropdowns) render in a portal or top layer so a modal's overflow does not clip them, and sit above the modal.
- **Mobile:** touch targets large enough for a finger; menus and pickers usable on a phone (bottom sheet or full-width where needed).
- **Forms:** works with react-hook-form through Field (label, required mark, hint, error message) without per-page glue.
- **i18n:** no hard-coded user-facing text; labels come from props or i18n keys.
- **Extend, never fork:** a new need becomes a prop or variant on the existing component and its registry row is updated.

## Core set: built at setup

| Component | Contract |
|---|---|
| Button | variants (primary, secondary, ghost, danger), sizes on the height scale, loading state that blocks double submit, icon slot |
| Input | value/onChange, prefix/suffix slot, disabled and read-only states |
| PasswordInput | Input with show/hide toggle |
| Field | wraps any control: label, required mark, hint, error from react-hook-form |
| Select | wraps the select library; **single and multiple** via a prop; clearable; searchable; async options; value in and out is the option value (not the option object); empty and loading states |
| DatePicker | wraps the date-picker library; value in and out as dayjs (or null) via the time helper; display format from one setting |
| DateRange | same library and value rules, `{ from, to }`; from ≤ to enforced |
| TimePicker | same value rules; minute step as a prop |
| Switch | boolean value/onChange, label |
| Modal | title, body, footer slot; sizes; closes on Esc and backdrop unless told not to; scroll inside body |
| ConfirmDialog | returns a promise that resolves true (confirmed) or false (cancelled); one host mounted at the app root; danger variant |
| Toast | wraps the toast library: success, error, info, promise; one toaster mounted at the app root |
| DropdownMenu | trigger + items; keyboard navigation; danger items |
| SearchInput | debounced value; clear button |
| Pagination | server-side: page, page size, total; page-size choices from one setting |
| EmptyState | icon, title, text, optional action |
| Skeletons | page, table and card skeletons matching real layout heights |

## On first need: contract here, built when a page needs it

| Component | Contract |
|---|---|
| BottomSheet | mobile panel sliding from the bottom; drag to close; back button closes it before leaving the page |
| FilterPopover | holds filter controls; shows active-filter count; apply / reset; Esc closes the popover, not the page's modal |
| FileInput / Attachment | type and size limits from one setting; shows original file names; preview for images and video |
| StatusPill / Tag | colour from a status-to-token map in one place |
| Avatar | image or initials fallback; sizes; optional click-to-zoom |
| ExportButton | Excel and/or PDF; uses the shared export helpers; PDF registers the project fonts (regular **and** bold) |
| RichText editor / view | one editor library; the view sanitizes HTML; links open in a new tab; images can be opened in the lightbox |
| ImageLightbox | full-screen image view; keyboard and swipe navigation |
| Charts | thin wrappers over one chart library, coloured from tokens |

## The registry

`apps/web/src/components/ui/README.md` (start it from the template) has one row per component: name, purpose, key props, variants, notes. Rules:
- Read it before creating any UI piece.
- Every new or extended component updates its row in the same change.
- A row describes what the component does **today**. "Single only" means nobody has needed multiple yet. It does not mean "build a second one".
