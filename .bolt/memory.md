# Project memory

## Product intent & audience

- School management application (domain "schooldesk") for Ujala Public School
- Core modules: admissions, fees, student records, notices, Wall of Fame, Question Paper Generator & Paper Vault, Staff Meetings, Teacher Diary & Copy Audit (+ General Copy Inspection), School Booklist & Syllabus
- Five user roles: **Admin**, **Teacher**, **Parent**, **Accountant**, **Office Assistant**
- Admin has exclusive control over account lifecycle (create, suspend, reactivate, remove Teacher & Parent accounts only; cannot remove own account). No self-registration.
- Staff Meetings, Teacher Diary & Audit, and syllabus generator controls hidden from Student/Parent roles

## Brand personality & voice

- TBD — no explicit voice/brand signals yet

## Visual design & UX direction

- Stack: Vite + React + Supabase + Tailwind CSS + lucide-react icons; `@/` path alias per `.bolt/prompt`
- Login page: username + password only; blue info box shows default password (tap-to-select, dark-mode readable); one-time "Create the first admin" bootstrap link, disabled after first admin exists
- Admin panel: User Accounts table (Username, Full Name, Role, Actions); CreateUserModal fields: username, full name, password, role
- WhatsApp reminder links via `https://wa.me/`, lazy window priming; salary slips also sent via WhatsApp message
- **Wall of Fame** ("Our shining stars"): side-by-side Junior/Senior cards — round photo, name, class, description, section badge; shared `WallOfFame` component; edit modal (Junior/Senior tabs) for Admin, Office Assistant, Accountant
- **Question Papers screen**: Generator + Saved Papers (inline editing, A4 print, answer key sheet, watermark footer)
- Content protection styling: `user-select: none` on sensitive tables; blur overlay + "Protected" badge for restricted roles; `@media print` hides sensitive content with a notice page
- **Print branding**: A4 templates render School Settings–uploaded logo via shared letterhead component and `SchoolLogo` image (never raw img); print CSS: `display: block !important`, `print-color-adjust: exact`; signature lines for office + Principal are the standard print footer pattern
- **Staff Meetings UI**: amber "Upcoming Staff Meeting — today" dashboard banner; "Pending Admin Approval" pills; agenda-suggestions panel, overdue badges, WhatsApp follow-ups; A4 minutes print; styles in `src/index.css`
- **Teacher Diary UI**: entries (date, period 1–8, assigned class/section + subject only, Classwork/Homework/Test type, description) via `NotebookPen`-icon screen. Admin/Office Assistant get full visibility with teacher + date filters and "Missing Diaries Today" button. "Verify Student Copy" modal per entry with Praise (1–5 ⭐) / Warning / Optional Fine outcome
- **Teacher Performance & Recognition Board**: read-only, on staff dashboard and inside diary; per-teacher gold stars, praise notes, warnings, fines; hidden from students/parents
- **General Copy Inspection tab** (inside Teacher Diary module, Admin & Office Assistant only): tab bar separates it from Daily Diary & Audit; checklist toggles, sample-student multi-select, Praise/Warning/Fine outcome, optional per-student parent notices, running register, A4 print report
- **Booklist & Uniform module** now has a tab bar including a "Term-wise Syllabus" tab; generator UI: class + subject pickers, index-photo upload (or pasted chapter list), "Read chapters with School Assistant" action, inline chapter moves between term columns (1st/2nd/Final Term) before save; read-only register shown to non-privileged roles; A4 print of all subjects' three-term plans
- Term-syllabus styles appended in `src/index.css` alongside other module style blocks

## Decisions, constraints & rationale

- Supabase Auth requires email → usernames map to pseudo-emails (`username@schooldesk.local`); account creation/removal via SECURITY DEFINER RPCs (not `signUp`)
- Default password `schooldesk123` fallback via DB function; known tradeoff, user informed
- Fee reminders: RPC `create_fee_reminder_notification`, idempotent upsert; notifications table `school_portal_notifications`
- WhatsApp number lookup checks student + parent + guardian + other-info; normalizes `03xxxxxxxxx` → `923xxxxxxxxx`; staff profiles carry `mobile_number`
- Wall of Fame: dedicated table + save RPC enforcing edit roles server-side
- **Paper Vault**: seal rules enforced in database; printed papers stamped `Confidential — Printed by [Role] on [Date & Time]`
- **Anti-copy guard** for Teacher, Office Assistant, Accountant (Admin unrestricted): blocks context menu, copy/cut/drag, screenshot shortcuts; blur overlay on blur/visibilitychange. Caveat: seal workflow is the real guarantee
- **Staff Meetings approval flow**: Admin meetings live immediately; Office Assistant meetings "Pending Admin Approval" in Approval Center (SECURITY DEFINER RPCs, alias-scoped subqueries). Overdue = due date passed + not completed
- Leave table is `school_staff_leave_requests` (unpaid leave) — used by live payroll functions
- **Payroll/fine flow**: fines deducted at the moment salary is **paid** (`admin_pay_staff_salary`); late-recorded fines roll into next month's payroll; fines ledger read directly (RLS allows staff reads)
- **Term-wise Syllabus (new)**: lives inside Booklist & Uniform as a tab; generation/edit/delete restricted to Admin + Office Assistant (controls hidden server-of-truth at UI level); OCR via the built-in School Assistant edge function (same call pattern as Question Paper Generator's image flow, reusing its image-scaling helper); chapters auto-split evenly across three terms, editable before save; saved syllabus is read-only for others; portal renders the shared Booklist panel so the class-matched read-only view reaches parents/students by passing the child's class in; Teacher Syllabus Completion page shows the published term syllabus below the tracker for alignment; A4 print uses the standard letterhead + signature-line pattern; dedicated DB migration/table
- Supabase management tool calls can time out; retry idempotent migrations and verify
- Verification loop: typecheck clean, lint 0 errors (5 pre-existing warnings), build succeeds

## Open questions & assumptions

- Full Supabase schema beyond documented tables/RPCs not recorded here
- Meeting archive "search by staff member" currently matches only the scheduler — offered to user, unconfirmed
- Supabase env var names, build target, Node version, package manager unconfirmed
- Teacher vs Parent permission details not yet specified
- Whether default-password fallback should be disabled for production
- Wall of Fame photo storage approach (Supabase storage vs base64) unconfirmed
- Whether anti-screenshot guard should extend to Parent role; paper photo uploads' storage mechanism unconfirmed
- Whether General Copy Inspection reports should be sendable via WhatsApp (currently print-only) — not clarified
- Term-syllabus chapter moves: whether changes to a published syllabus should notify teachers — not requested