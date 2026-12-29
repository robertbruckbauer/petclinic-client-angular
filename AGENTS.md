# Agent Instructions

## Development

The best code is the code never written.
Ask the following questions:
- **Does this need to exist at all?**
Skip it (YAGNI principle).
- **Already in this codebase?**
Reuse it.
- **Native platform feature covers it?**
Use it.
- **Already-installed dependency solves it?**
Use it.

## Documentation

This repository has distinct documentation approaches with a clear separation of concerns:

- **`openspec`** — contains the normative behavior contracts for the implementation — requirements and scenarios are normative, not descriptive-after-the-fact.
- **`obsidian`** — contains the knowledge graph maintained exclusively by AI agents — never by direct human edit.

No documentation artifact references a file under `plans/` directly — a plan is a transient working document for a single change, not part of the durable documentation graph. A fact from a plan that needs to persist is written directly into the artifact instead.

This repository has a `README.md` acting as a command register for developers.
Update the command register on changes in the tooling.

## Truth model and precedence

This repository has distinct artifacts that can describe the same current-state fact. When two of them disagree, resolve in this order:

1. Code and tests — the ground truth.
2. `openspec` — the normative contract.
3. `obsidian/` — explanatory knowledge graph.

## Instructions

At the end of each successful request you MUST:

1. Format all files touched by any skill invoked.
2. Run the tests created or updated by any skill invoked and confirm they pass.
3. Invoke the `obsidian-maintainer` skill and update the knowledge graph.
4. Invoke the `consistency-checker` skill and report the result.

At the end of each request you MUST:
- Show a list of applied skills.
- Show a list of changed files.

## Checklists

For skill files (.agents/skills/**/SKILL.md):
- [ ] Has markdown front matter
- [ ] Has an empty line before and after a section heading
- [ ] Has non-empty unquoted `description` field
- [ ] Has `name` field matching the skill directory name
- [ ] Skill directory name is lower case with hyphens
- [ ] Borrowed skills contain a `CREDITS.md`

For asciidoc files (*.adoc)
- [ ] Has an empty line before and after a section heading
- [ ] Has a newline after each sentence in a paragraph.
- [ ] No line breaks within a sentence in a paragraph.
- [ ] Use `xref` directives when linking another asciidoc file.
- [ ] Use document-relative path in `xref` directives; do not redefine `:relfileprefix:` or `:relfilesuffix:` in the file.
- [ ] Use base path variable `{projectdir}` for `include` directives; do not redefine it in the file.

## Repository Structure

```
.
├── .agents/skills     # Agent skills
├── obsidian           # Knowledge graph
├── openspec           # Normative specifications
├── pages              # Source for GitHub pages
├── plans              # Implementation plans (not durable)
├── src                # Application source code and unit tests
├── AGENTS.md          # Instructions for agents
├── HUMANS.md          # Instructions for humans
├── README.md          # Command register
└── VERSION            # Version of this application
```

## Artifact locations

### `openspec`

| Artifact | Pattern | Location |
|---|---|---|
| OpenSpec capability spec | `spec.md` | `openspec/specs/{capability}/` |

### `obsidian`

| Artifact | Pattern | Location |
|---|---|---|
| Knowledge note | `{topic}.md` | `obsidian/{category}/` |
| Category map of contents | `MOC.md` | `obsidian/{category}/` |
| Vault index | `index.md` | `obsidian/` |

### `src`

| Artifact | Pattern | Location |
|---|---|---|
| Component | `{component}.ts`, `{component}.html`, `{component}.spec.ts` | `src/app/{component}/` |
| Application | `app.ts`, `app.html`, `app.spec.ts` | `src/app/` |
| Application config | `app.config.ts` | `src/app/` |
| Application routes | `app.routes.ts` | `src/app/` |
| Application runner | `main.ts`, `index.html`, `styles.css` | `src/` |
