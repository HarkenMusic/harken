
# Contributing

## Branching
- `main` is protected and stable.
- Feature work happens on `wip/<area>-<feature>` branches.
- Open a PR to `main` when ready; include screenshots for UI changes.

## Commits
Use Conventional Commits:
- `feat(hui): add Reflections panel`
- `fix(hpe): correct Outmode loop timing`
- `chore(docs): update HRE architecture`

## Reviews
- Keep PRs small.
- Preserve HME/HPE/HUI contracts; do not modify frozen tags.
- Respect the "Approve: yes or no?" gate in descriptions.

## Running Locally
- If a Node toolchain is present: `npm ci && npm run dev` (or `build`).
- For pure HTML examples: open files in `examples/` directly in your browser.
