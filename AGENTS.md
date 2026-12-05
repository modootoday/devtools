# devtools-public: rules

> Repository: `modootoday/devtools-public` (public).
> Role: the canonical source of developer tools published under the MIT license.
> Archetype: family. Owner: the maintainer, who decides every `npm publish`.

- **Boundary**: general developer tooling with no project-specific policy.
- **Dependencies**: each package stands alone; a dependency on a private package is not allowed.
- **Gate**: `bun run build`, `bun run typecheck`, `bun run test` and `bun run release:check` pass before a release.
- **Release**: public on npm. Rollback is the previous published version, pinned again by consumers.
- **Deploy**: none; nothing here runs as a service.
- **Env**: none at build time.
- Package rules stay in each package's `AGENTS.md`.
