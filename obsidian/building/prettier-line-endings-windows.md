---
category: building
related:
  - MOC.md
status: current
updated: 2026-12-29
---

# `npm run lint` fails on CRLF checkouts

With Git `core.autocrlf=true` on Windows, `* text=auto` in [.gitattributes](../../.gitattributes) checks files out with CRLF, although the index holds LF.
[.prettierrc](../../.prettierrc) sets no `endOfLine`, so Prettier expects LF and reports the checked-out files as unformatted.

To tell a line-ending failure from a real style violation, run `npx prettier --check --end-of-line auto .`.
The expected lint behaviour is in the [client-language spec](../../openspec/specs/client-language/spec.md).
