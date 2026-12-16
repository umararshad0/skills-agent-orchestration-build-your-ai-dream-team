# Project Pulse Agent Team

Project Pulse is built through a coordinated team of specialist agents from `.github/agents/`.

## Orchestrator

- **Model:** Claude Opus 5.5 (copilot)
- **Definition:** `.github/agents/orchestrator.agent.md`
- **Responsibility:** Coordinates the Planner, Designer, and Coder; breaks the request into phases, manages dependencies and file ownership, and validates the integrated result.

## Planner

- **Model:** Claude Opus 5.5 (copilot)
- **Definition:** `.github/agents/planner.agent.md`
- **Responsibility:** Researches the repository and Project Pulse brief, creates an implementation strategy, identifies dependencies and parallel work, and sets validation expectations.

## Designer

- **Model:** Gemini 3.7 Flash (copilot)
- **Definition:** `.github/agents/designer.agent.md`
- **Responsibility:** Owns visual hierarchy, accessibility, responsive behavior, status treatment, card styling, and the polished dashboard experience.

## Coder

- **Model:** GPT-5.5 (copilot)
- **Definition:** `.github/agents/coder.agent.md`
- **Responsibility:** Implements `app/index.html`, `app/styles.css`, `app/project-data.json`, and the preview configuration while following the plan and design decisions.

## How the team works together

The Orchestrator receives the Project Pulse goal and asks the Planner to produce a practical plan with file assignments and dependencies. The Planner defines the implementation phases while the Designer makes layout and accessibility decisions and the Coder implements the static app files. The Orchestrator keeps design and implementation scopes separate, coordinates integration, and performs the final handoff.
