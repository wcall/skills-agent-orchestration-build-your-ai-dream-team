# Project Pulse Dashboard Implementation Plan

## Summary

Build Mona's lightweight, contributor-friendly **Project Pulse** static dashboard. It
must make active projects, owners, status, recent activity, and priority/risk easy
to scan through accessible project cards, clear badges, readable spacing, and a
polished responsive layout. The app is static: project content comes from a
top-level `projects` JSON array and the browser renders it in `app/index.html`.

## File ownership and responsibilities

| Phase/owner | File(s) | Responsibility |
| --- | --- | --- |
| Designer | `app/styles.css` | Define the information hierarchy, responsive card grid, typography, spacing, focus states, status/priority treatments, contrast, and accessible visual affordances. Include deterministic `.dashboard` and `.project-card` selectors plus rounded cards (`border-radius`) and depth (`box-shadow`). |
| Coder | `app/index.html` | Create the semantic Project Pulse shell, title, accessible headings/labels, stylesheet reference, data loading/rendering, and visible `project-card` elements. Render each project's `name`, `owner`, `status`, `recentActivity`, and `priority`. Keep the initial view as the dashboard, never a directory listing. |
| Coder | `app/project-data.json` | Supply valid, deterministic fixture data with a top-level `projects` array. Every project object must contain `name`, `owner`, `status`, `recentActivity`, and `priority`. |
| Coder | `.vscode/launch.json` | Add strict JSON with no comments and a configuration named `Run Project Pulse Dashboard`. Serve from the app working directory with `python3 -m http.server 5500`, target `index.html`, and use `http://localhost:%s/index.html` in `serverReadyAction`. |

The Orchestrator owns coordination and integration review; the Planner owns this
plan and does not implement code. Designer and Coder report decisions, files
touched, validation, and remaining risk without staging, committing, or pushing.

## Ordered implementation steps

1. **Agree on contracts.** Orchestrator gives Designer and Coder this plan and
   confirms the JSON field names, the `project-card` class, and the launch
   configuration requirements before implementation.
2. **Parallel design and data work.** Designer implements only
   `app/styles.css`. Coder can independently create the fixture
   `app/project-data.json`; its schema is fixed above and does not depend on CSS.
3. **Build the page.** Coder creates `app/index.html`, using the agreed data
   contract and CSS hooks. It should load `project-data.json`, handle rendering
   deterministically, and provide useful error/fallback behavior if loading or
   data is invalid.
4. **Add runnable support.** Coder creates `.vscode/launch.json` and verifies
   that the server runs with its `cwd` set to `${workspaceFolder}/app`, serves
   port `5500`, and opens `index.html`.
5. **Integrate and review sequentially.** Orchestrator reviews all four files
   together, fixes or delegates any contract mismatch, then performs the
   validation checklist below. The launch smoke test follows file and syntax
   checks so failures are easier to diagnose.

## Dependencies and parallel-work rationale

- `app/index.html` depends on the stable JSON schema in
  `app/project-data.json` and on the CSS hooks supplied by Designer, so its
  final integration should follow agreement on those contracts.
- Designer's `app/styles.css` and Coder's `app/project-data.json` have no
  overlapping files or data dependency and can run **in parallel**. This
  shortens the critical path while preserving explicit ownership.
- Coder's HTML and launch configuration can be developed in parallel only after
  the page's target and server contract are agreed; otherwise they should be
  completed **sequentially**: page/data contract first, launch config second.
- Integrated review and browser validation must be **sequential** after all
  artifacts exist. The launch smoke test needs the completed HTML, CSS, and JSON,
  and only one owner should resolve cross-file issues.

## Design and implementation requirements

- Make the first view unmistakably a Project Pulse dashboard with multiple
  visible project cards, readable status badges, priority/risk emphasis, and
  contributor-friendly summaries.
- Use semantic HTML, logical heading order, meaningful labels, keyboard-visible
  focus, sufficient contrast, and responsive behavior for narrow screens.
- Use `.dashboard` for the dashboard layout and `.project-card` for every card.
  Cards must visibly use `border-radius` and `box-shadow`; do not make the
  dashboard a bare or unstyled page.
- Reference `styles.css` and `project-data.json` from `app/index.html`. Render
  `status`, `recentActivity`, and `priority` values, along with name and owner,
  from the project records rather than silently omitting fields.
- Keep `app/project-data.json` strict JSON with a top-level `projects` key whose
  value is an array. Include several representative records and all five
  required fields (`name`, `owner`, `status`, `recentActivity`, `priority`) on
  every record.
- Keep `.vscode/launch.json` strict JSON with no comments. The named
  **Run Project Pulse Dashboard** configuration must use `python3 -m http.server
  5500`, set `cwd` to `${workspaceFolder}/app`, and open
  `http://localhost:%s/index.html`, not the directory root.

## Edge cases and risks

- Empty, missing, malformed, or unexpectedly shaped `projects` data must not
  produce an unusable blank page; show an explicit empty/error message and
  avoid rendering undefined values.
- Missing optional-looking values, long project names/activity text, many
  projects, and narrow/mobile viewports must remain readable without overflow.
- Unknown status or priority values should retain accessible text and a safe
  default style rather than relying only on color.
- Data loaded through `file://` may be blocked by browser CORS rules; validation
  must use the configured HTTP server.
- Ensure `serverReadyAction` opens `/index.html` so the browser never lands on
  the Python directory listing. Avoid comments or trailing JSON syntax in either
  JSON file.
- Avoid inline assumptions that couple card count to fixture data; rendering
  should work when another valid project is added.

## Concrete validation expectations

Before handoff, Coder and Orchestrator should:

1. Confirm only the assigned artifacts are changed and all four files exist.
2. Run `python3 -m json.tool app/project-data.json` and
   `python3 -m json.tool .vscode/launch.json`; confirm the latter is strict JSON
   and contains `Run Project Pulse Dashboard`, `python3 -m http.server 5500`,
   `cwd` `${workspaceFolder}/app`, `index.html`, and
   `http://localhost:%s/index.html`.
3. Inspect `app/index.html` for the exact `Project Pulse` title, `styles.css`
   and `project-data.json` references, semantic/accessibility structure,
   `project-card` markup, and rendered `status`, `recentActivity`, and
   `priority` fields.
4. Inspect `app/styles.css` for `.dashboard`, `.project-card`,
   `border-radius`, `box-shadow`, responsive rules, readable spacing, contrast,
   and focus treatment.
5. Start `python3 -m http.server 5500` from `app/` (or use the launch
   configuration), open `http://localhost:5500/index.html`, and confirm the
   dashboard UI—not a directory listing—shows multiple populated cards.
   Check a narrow viewport and keyboard focus, then stop the server.
6. Exercise an empty or invalid data response where practical and confirm the
   page provides a visible, understandable fallback rather than an uncaught
   blank failure.

These checks align with the repository workflow checks: file existence,
Project Pulse and agent/file assignment references in this plan, JSON parsing,
the required CSS hooks and styling tokens, required project fields, and launch
name/target checks.

## Open questions

No product questions block implementation. Use the brief's lightweight static
scope and representative fixture values; future filtering, sorting, and richer
detail views are out of scope for this phase.
