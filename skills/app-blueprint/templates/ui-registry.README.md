# UI registry

Every shared UI component in this folder has one row here. **Read this before creating any UI piece.**

- If a component almost fits, extend it (new prop or variant) and update its row. Do not create a second one.
- A row describes what the component does today. "Single only" means nobody needed multiple yet, not "build another one".
- Pages import UI from this folder only. Third-party UI libraries are imported only here (lint enforces it).
- Contracts every component meets: tokens only, the shared control-height scale, dark mode, keyboard and focus, popups portaled above modals, mobile-usable, works with Field and react-hook-form.

| Component | Purpose | Key props | Variants | Notes |
|---|---|---|---|---|
| Button | | | | |
| Input | | | | |
| PasswordInput | | | | |
| Field | | | | |
| Select | | | | |
| DatePicker | | | | |
| DateRange | | | | |
| TimePicker | | | | |
| Switch | | | | |
| Modal | | | | |
| ConfirmDialog | | | | |
| Toast | | | | |
| DropdownMenu | | | | |
| SearchInput | | | | |
| Pagination | | | | |
| EmptyState | | | | |
| Skeletons | | | | |
