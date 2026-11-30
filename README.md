# HD2 Loadout Planner

Canonical, self-contained tools for evaluating Helldivers 2 loadouts.

- `dive-planner.html` — the planner and its current portable state.
- `ttk-lab.html` — the damage/TTK model used to derive enemy capability ratings.

## Working with Claude and Codex

1. Open `dive-planner.html` in a browser.
2. Make ownership, capability, rule, enemy-tuning or dive changes.
3. Click **Download portable snapshot** in the header.
4. Replace `dive-planner.html` in this repository with the downloaded file before the next assistant edits it.

The portable snapshot embeds the complete planner payload in the HTML. That
payload is authoritative and is not replaced by browser `localStorage`, so the
same file presents the same ownership and capabilities in every browser and to
either assistant. Browser storage may still be written for compatibility with
old builds, but portable builds do not read it as their source of truth.

## Development rule

Treat the repository version as canonical. Do not continue from a browser-only
copy or an older Claude Artifact without first exporting a portable snapshot.
