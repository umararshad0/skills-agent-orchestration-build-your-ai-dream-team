# Project Pulse implementation plan

## Goal

Create a polished, accessible, static Project Pulse dashboard that helps Mona's contributors understand project names, owners, statuses, recent activity, and priorities.

## Implementation phases

1. **Prepare the data**
   - Coder creates `app/project-data.json`.
   - Include a top-level `projects` array and `name`, `owner`, `status`, `recentActivity`, and `priority` for every project.

2. **Define the dashboard experience**
   - Designer defines the information hierarchy, responsive layout, status badges, card affordances, and accessibility treatment.
   - Designer assigns a `.dashboard` layout and `.project-card` component style.

3. **Build the frontend**
   - Coder creates `app/index.html` with the exact title **Project Pulse**.
   - Reference `styles.css` and `project-data.json`, then render one `.project-card` per project with status, recent activity, and priority.
   - Coder creates `app/styles.css` with border-radius, box-shadow, readable typography, and a responsive layout.

4. **Configure the preview**
   - Coder creates `.vscode/launch.json`.
   - The `Run Project Pulse Dashboard` configuration serves the app directory with `python3 -m http.server 5500` and opens `http://localhost:%s/index.html`.

## Designer and Coder responsibilities

- **Designer:** Owns visual direction, accessible markup guidance, responsive behavior, status and priority treatment, and validation recommendations.
- **Coder:** Owns implementation of HTML, CSS, JSON, and launch configuration; keeps behavior deterministic and validates syntax.

## Dependencies

- The HTML and launch configuration depend on the finalized Project Pulse data fields.
- CSS depends on the HTML card structure and data-driven markup.
- The launch configuration depends on `app/index.html` existing and on the server root being the `app/` directory.

## Parallel work decisions

- Work in **parallel:** Designer can define layout and card behavior while Coder prepares `app/project-data.json`.
- Work sequentially: Coder should create the HTML and CSS after the card structure and data fields are established.
- The launch configuration can be prepared after `app/index.html` exists.

## Validation

Validation should confirm:

- All four output files exist.
- `app/project-data.json` parses as JSON and includes valid project records.
- `app/index.html` includes Project Pulse, links to `styles.css`, references `project-data.json`, and renders project cards.
- `app/styles.css` includes `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and responsive rules.
- `.vscode/launch.json` uses strict JSON, runs the server from `app/`, and opens `index.html` through `serverReadyAction`.

## Completion status

The implementation plan is complete and was used to build and validate Project Pulse.
