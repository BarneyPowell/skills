# Barney's Hermes Skills

Reusable Hermes Agent skills for Barney's household agents.

## Skills

- [`media-requests`](./media-requests/SKILL.md) — request movies through Radarr using Barney's quality-profile brackets and safe download workflow.

## Usage

Install or copy individual skill directories into a Hermes profile's `skills/` directory, or symlink them from a local clone of this repository.

Example:

```bash
mkdir -p ~/.hermes/profiles/grace/skills/external
ln -s /path/to/skills/media-requests ~/.hermes/profiles/grace/skills/external/media-requests
```

Restart the profile/gateway or start a fresh session so Hermes reloads the skill index.
