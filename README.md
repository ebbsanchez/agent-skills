# agent-skills

Agent skills by [@ebbsanchez](https://github.com/ebbsanchez), installable with the [skills CLI](https://skills.sh) into Claude Code, Cursor, GitHub Copilot, and 18+ other agents.

## Install

```bash
npx skills add ebbsanchez/agent-skills --skill warm-editorial-style
```

Or for Claude Code manually:

```bash
cp -r skills/warm-editorial-style ~/.claude/skills/
```

## Skills

### warm-editorial-style

Generate single-file HTML pages in a warm editorial design style — ivory paper background, clay-orange accent, serif headlines with mono labels, 1.5px borders, geometric SVG thumbnails, and a matching dark mode with toggle.

Includes:

- `SKILL.md` — design tokens and non-negotiable rules
- `references/style-guide.md` — full specification (light + dark palettes, component recipes)
- `references/template.html` — working reference implementation with light/dark toggle

Design language inspired by the [html-effectiveness examples](https://thariqs.github.io/html-effectiveness/) (Apache-2.0). Not affiliated with Anthropic.

## License

Apache-2.0
