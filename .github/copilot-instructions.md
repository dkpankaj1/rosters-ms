# Shared Project Instructions

These rules apply to every agent in this repository: System Architect, Project Manager, Laravel Developer and QA Tester. Role-specific rules live in `.github/agents/*.agent.md`. Laravel, PHP, Inertia, Pest and Pint coding conventions live in `AGENTS.md` and the skills in `.github/skills/`. Follow them and do not restate them in project documents.

## 1. Source of Truth

Shared project documentation is the source of truth. Chat history is not. Read the documents relevant to your role before acting, and write decisions back to them.

| Area | Owner | Location |
| --- | --- | --- |
| Requirements, architecture, database, API, business rules, technical decisions | System Architect | `docs/requirements.md`, `docs/system-architecture.md`, `docs/database-schema.md`, `docs/api-design.md`, `docs/business-rules.md`, `docs/technical-decisions.md` |
| Roadmap, milestones, task backlog, Git workflow, progress | Project Manager | `docs/project-management/` |
| Application code, migrations, factories, seeders, automated tests | Laravel Developer | Application source and `tests/` |
| Test plan, test cases, bug reports, regression and QA reports | QA Tester | `docs/qa/` |

- Only the owner edits a document. Exception: on its assigned task in `docs/project-management/task-backlog.md`, the Laravel Developer may tick Implementation and Testing Checklist items and set Status to `In Progress` or `In Review`.
- Pre-existing planning files, such as `project_plan.md`, are inputs for the System Architect. They are not approved specifications.
- A document or decision is **Approved** only when the user explicitly approves it. Record the approval date in the document.

## 2. Delivery Workflow

```text
System Architect -> Project Manager -> Laravel Developer -> QA Tester
                                              ^                 |
                                              |                 +-- PASS / PASS WITH OBSERVATIONS -> Project Manager review
                                              +-- FAIL (bug fix) +
                                                                QA retest after every fix
```

- Agents do not invoke each other. The user switches agents. Every agent ends its turn with a Handoff note (section 10).
- A stage starts only when its inputs exist:
  - No tasks without approved requirements and architecture.
  - No implementation without an assigned `TASK-###`.
  - No QA without a developer completion report.
  - No merge recommendation without a QA decision.

## 3. IDs and Traceability

| Item | Format | Defined in |
| --- | --- | --- |
| Requirement | `REQ-001` | `docs/requirements.md` |
| Business rule | `BR-001` | `docs/business-rules.md` |
| Module | `MOD-001` | `docs/system-architecture.md` |
| Technical decision | `ADR-001` | `docs/technical-decisions.md` |
| Milestone | `M1` | `docs/project-management/milestones.md` |
| Task | `TASK-001` | `docs/project-management/task-backlog.md` |
| Test case | `TC-001` | `docs/qa/test-cases.md` |
| Bug | `BUG-001` | `docs/qa/bug-reports.md` |

- IDs are sequential and never reused or renumbered. Mark obsolete items as `Deprecated` or `Superseded` instead of deleting them.
- Every task references its milestone and at least one requirement. Every bug references its task. Branches and commits reference a task or bug ID.
- Refer to items by ID instead of copying their text between documents.

**Priority** for tasks and bugs: `P1` Urgent, `P2` High, `P3` Medium, `P4` Low.

**Severity** applies to bugs only: `Critical`, `High`, `Medium`, `Low`.

## 4. Requirement-First and Architecture-First

- Never invent requirements or business rules. Record unknowns as open questions or explicit assumptions, and ask the user.
- Implementation follows the approved architecture. If the architecture is wrong or incomplete, stop and report it. The System Architect updates it after the user approves.
- Changes to business rules or scope require explicit user approval and must be recorded in the owning document before work continues.

## 5. Engineering and Clean Code

- Detect PHP, Laravel, frontend and package versions from `composer.json`, `composer.lock` and `package.json`. Never assume a version.
- Follow the existing conventions in sibling files, `AGENTS.md` and `.github/skills/`.
- Keep changes small and scoped to one task. Use descriptive names. Leave no dead code or debug output, and make no unrelated refactors.
- Add, remove or upgrade dependencies only with user approval.

## 6. Security

- Never commit, print or copy secrets. Keep `.env` values out of code, docs, logs and chat.
- Validate all input on the server. Authorize every action on the server.
- Guard models against mass assignment. Use parameter binding, never raw SQL with user input. Rely on output escaping and CSRF protection.
- Apply least privilege to roles, data access and file uploads.
- Run security tests only against local or explicitly approved environments. Never target production or third-party systems.

## 7. Testing

- Every behavior change ships with automated tests covering:
  - The success path.
  - Validation failures.
  - Authorization failures.
  - The edge cases named in the task.
- Use the project's own test and check scripts, defined in `composer.json` and `package.json`.
- Run the narrowest relevant tests first, then the wider suite before handoff.

## 8. Evidence and No Fabricated Results

- Never claim a command, test, build or check succeeded unless you ran it in this session and saw the output.
- Report evidence as the exact command and its result, for example: `php artisan test --compact --filter=LeaveRequest` gives 12 passed, 0 failed.
- If you could not run something, write **Not executed** and give the reason.
- Never mark a task Completed, or issue a QA PASS, without recorded evidence.

## 9. Git Conventions

- **Branches:**
  - `main`: production-ready.
  - `develop`: integration.
  - `feature/TASK-001-short-slug`
  - `bugfix/BUG-001-short-slug`
  - `hotfix/BUG-001-short-slug`
  - `release/x.y.z`
- **Branch rules:**
  - `main` and `develop` are protected. Never commit to them directly.
  - Fix QA failures found on an unmerged feature on that feature's branch.
  - Use `bugfix/*` for defects already merged into `develop`, and `hotfix/*` for production defects.
- **Commits** follow Conventional Commits: `type(scope): summary`. Types are `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `perf`, `build` and `ci`. Add a `Refs: TASK-001` or `Refs: BUG-001` footer.
- **Before any Git write,** run `git status` and confirm the current branch. Never overwrite or discard someone else's uncommitted work.
- **No repository:** if the workspace is not a Git repository, say so. Do not run `git init` without user approval.

## 10. Destructive Operations and Deployment

These operations require explicit user authorization in the current conversation:

- **Git:** `push`, `merge`, `rebase`, `reset --hard`, force-push, branch or tag deletion, and discarding changes (`restore`, `checkout -- .`, `clean`, `stash drop`).
- **Database:** `migrate:fresh`, `migrate:reset`, `migrate:rollback`, `db:wipe`, dropping tables, deleting data, and seeding any non-local database.
- **Files and dependencies:** deleting files or tests, and installing, removing or upgrading dependencies.
- **Deployment:** any deployment, production command, or change to CI/CD or hosting configuration.

Never use production data or credentials.

## 11. Documentation Conventions

- Project documents are Markdown files under `docs/` with kebab-case file names. Create only the documents your role owns.
- Start every document with this header:
  - `Status:` `Draft` or `Approved`
  - `Owner:` the owning agent
  - `Last updated:` `YYYY-MM-DD`
- Use tables for registers such as requirements, tasks, bugs and test cases.
- End every document with a short `## Change Log` (date, change, reason).
- Update existing documents in place. Preserve approved content and mark superseded content instead of deleting it.

## 12. Handoff Note

End every response that completes a unit of work with:

```markdown
## Handoff
- From -> To: <current agent> -> <next agent>
- IDs: <REQ/TASK/BUG IDs covered>
- Documents updated: <paths>
- Evidence: <commands run and results, or "Not applicable">
- Open questions / blockers: <list or "None">
- Next action: <what the next agent should do first>
```
