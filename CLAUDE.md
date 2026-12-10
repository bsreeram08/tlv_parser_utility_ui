# CLAUDE.md

## Commands

- Use Bun. `bun.lock` is the only lockfile.
- `bun run build` first runs `security:advisories`, which rejects the malicious `keyv@6.0.0` release. Don't bypass it.
- Deploy the verified `dist` build: `firebase deploy --only hosting --project srbwebapp-73021`

## UI and architecture rules

- Build new static UI from the source-owned Bearnie Astro components in `src/components/bearnie/`, and use Bearnie semantic tokens throughout.
- `src/components/ui/` is a compatibility layer of Radix-backed React primitives for the island, not shadcn-generated code.
- Only `src/islands/WorkspaceIsland.tsx` hydrates; keep it the single React island.
- Heavy tool views stay lazy-loaded through `src/tools/registry.ts`.

Project context and progress notes are in `memory-bank/`.
