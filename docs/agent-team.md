# Agent team

These custom agents will build Mona's Project Pulse dashboard. Their definitions live in `.github/agents/`.

| Agent | Model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Breaks down the request, delegates to specialists, checks the integrated result, and reports back. Does not implement. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 | Researches the repository and documentation, then plans steps, file ownership, dependencies, edge cases, and validation. Does not write code. | `.github/agents/planner.agent.md` |
| Designer | Gemini 3.7 Flash | Handles UI/UX, accessibility, information hierarchy, responsive layout, and visual design. | `.github/agents/designer.agent.md` |
| Coder | GPT-5.5 | Implements the app logic and files, adds run configuration when assigned, and validates the changes. | `.github/agents/coder.agent.md` |

## How the team works together

1. The Orchestrator asks the Planner for an implementation plan.
2. The Orchestrator splits the plan into phases and gives each specialist an explicit file scope.
3. The Designer and Coder work in parallel only when their files don't overlap and neither depends on the other's output.
4. The Orchestrator verifies the combined result and reports the outcome.

The target app is `app/index.html`, `app/styles.css`, and `app/project-data.json`, run with the **Run Project Pulse Dashboard** configuration in `.vscode/launch.json`.

I am using GitHub Copilot CLI on my local machine to orchestrate the work. The agents do not stage, commit, or push on their own; I control git operations through my prompts.
