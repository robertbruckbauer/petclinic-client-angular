---
cwd: .
---

# README

## Agent skills

Link the skills in `.agents/skills` into `.claude/skills` with a flat directory structure for Claude Code.
Run again after a skill is added, renamed or removed.

Windows (directory junctions):

```sh
pwsh ./.claude/link-skills.ps1
```

Unix (symbolic links):

```sh
bash ./.claude/link-skills.sh
```

## Building

```sh
npm test -- --no-watch
```

```sh
npm run build
```

```sh
docker build -t petclinic-client-angular .
```

## Formatting

```sh
npm run lint
```

```sh
npm run format
```

## Running with `npm`

Serves the application on http://localhost:4200.

```sh
npm start
```

## Running with `docker`

Serves the application on http://localhost:8080.

```sh
docker run -p 8080:8080 petclinic-client-angular
```
