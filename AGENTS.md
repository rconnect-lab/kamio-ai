# Repository workflow

- Read the existing README and relevant project guidance before changing files. Preserve existing project context and work in progress.
- For complex development, use the roles in `.agents/skills/`: architect, builder, UI reviewer (when relevant), and independent QA verifier. Simple tasks do not require unnecessary delegation.
- Establish acceptance criteria and permission boundaries from the request. QA defines criteria independently of the implementation, and does not make implementation changes.
- Make the smallest justified change, run permitted reproducible checks, and distinguish verified results from blocked or unverified results. Use the templates in `docs/codex-team/templates/` where no existing project record applies.
- Do not include secrets, personal data, private links, or production records in test fixtures or evidence. Publishing, external messages, deployments, data changes, and permission changes require separate authorization where applicable.
