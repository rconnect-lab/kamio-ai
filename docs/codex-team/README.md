# Four-role Codex workflow

A repository-local, Markdown-only workflow for separating design, implementation, UI verification and independent quality review. It introduces no executables, dependencies, service connections or global settings.

## Roles and acceptance evidence

| Requirement | Role | Evidence |
|---|---|---|
| Requirements and acceptance criteria | `codex-team-architect` | Design, boundaries, test plan |
| Minimal implementation | `codex-team-builder` | Reviewed diff, actual check command and result |
| Actual UI behavior when applicable | `codex-team-ui-reviewer` | Observed route, viewport, result, evidence |
| Independent sign-off | `codex-team-qa-verifier` | Condition-by-condition result; no self-certification |

Sequence: define the original requirements and acceptance conditions, implement, verify actual UI only when relevant, then perform independent QA. Record implementation and QA separately. A missing tool, an unrun test, or an unavailable interface is not a pass. Do not make up evidence. For simple work, avoid unnecessary parallelism.

## Use

Open the repository in an approved Codex environment and use the skill picker or explicitly reference the applicable skill. Verify that the four repository-local skills are actually discovered by that client before relying on them. Follow existing project guidance; use `templates/DONE.md` and `templates/PROGRESS.md` for new records only if the project has no existing authoritative format. All sample/test data must be synthetic and contain no secrets or personal data. Real external actions and production changes require appropriate authorization.

## Compatibility and removal

The package uses the repository-local `.agents/skills/<name>/SKILL.md` format. Discovery and delegation depend on the client and its capabilities; the presence of the files alone does not establish that the roles ran. Removal should target only the introduced files after review; preserve existing repository files and later changes. No force-push or history rewrite is necessary.

Official specifications: [Build skills](https://learn.chatgpt.com/docs/build-skills), [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents). This is an original workflow, not an official OpenAI package.
