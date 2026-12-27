<div align="center">

# CraftSpec (质感谱) 1.1.0

**Turn vague feedback like "the modal feels too stiff" into previewable, tunable, AI-ready design specs.**

[简体中文](README.md) | English

[Live Preview (GitHub Pages)](https://starscg.github.io/craftspec/) · [v1.1.0 Release](https://github.com/StarsCG/craftspec/releases/tag/v1.1.0) · [One-Line Skill Install](#one-line-agent-skill-install)

</div>

<p align="center">
  <img src="docs/assets/craftspec-1.1.0.gif" alt="CraftSpec 1.1.0 demo: streaming cadence, border beam, breathing aura, and simulated task progress" width="880">
</p>

Explore **100 interactive design effects** across 9 categories in a **single zero-dependency offline HTML file (~259 KB)** paired with a **local Agent Skill** (API `1.2.1`, vocabulary `1.2`). Preview effects live, compare side-by-side, share tuned parameters via URL, and export structured Markdown briefs or CSS straight to your coding agent.

*(The UI and briefs are in Chinese, with full English term names and searchable English keywords built in.)*

## What's New in 1.1.0

- **Rebranded to CraftSpec (质感谱)** (formerly *Xingse Design Vocabulary*).
- **Multi-open category accordion**: Open multiple categories at once or search across all groups; clearing search restores previous groups.
- **8 new motion & surface-feel terms (100 total)**: `#93 Token Streaming Cadence`, `#94 Thinking Accordion Motion` (simulated public progress), `#95 AI Breathing Aura`, `#96 Progressive Blur`, `#97 Border Beam`, `#98 Inner Rim Glow`, `#99 Hold to Confirm`, and `#100 Overscroll Rubber-banding` (preserving `#01–#92` IDs and defaults).
- **Shareable parameter deep links**: Append `#22?v=1,2.5` to reproduce tuned slider values. Online mode copies the full URL; local `file://` mode copies only the fragment to avoid exposing local paths.
- **3 starter mix examples**: Jump-start an empty mix with preset micro-feel combinations and export a Markdown spec.

<p align="center">
  <img src="docs/assets/themes-preview.png" alt="Light and Dark theme comparison" width="880">
</p>

## Downloads

| Use Case | File | First Step |
| --- | --- | --- |
| Browse offline or share | [craftspec-1.1.0.html](https://github.com/StarsCG/craftspec/releases/download/v1.1.0/craftspec-1.1.0.html) | Save locally and open in any browser |
| Let AI agents query specs & open demos | [craftspec-1.1.0.zip](https://github.com/StarsCG/craftspec/releases/download/v1.1.0/craftspec-1.1.0.zip) | Unzip and keep the `design-vocabulary/` folder |

Checksums are in [SHA256SUMS.txt](https://github.com/StarsCG/craftspec/releases/download/v1.1.0/SHA256SUMS.txt). No server, login, or paid API required.

## One-Line Agent Skill Install

Requires Node.js (v22+ recommended) for local CLI scripts. The skill folder stays `design-vocabulary/` for compatibility.

### Windows (PowerShell)

```powershell
# Standard ~/.agents/skills (use ~/.claude/skills for Claude Code, ~/.gemini/config/skills for Antigravity)
$zip="$env:TEMP\craftspec-1.1.0.zip"; Invoke-WebRequest "https://github.com/StarsCG/craftspec/releases/download/v1.1.0/craftspec-1.1.0.zip" -OutFile $zip; Expand-Archive $zip "$HOME\.agents\skills" -Force; Remove-Item $zip
```

### macOS / Linux (bash / zsh)

```bash
mkdir -p ~/.agents/skills && curl -fsSL "https://github.com/StarsCG/craftspec/releases/download/v1.1.0/craftspec-1.1.0.zip" -o /tmp/craftspec-1.1.0.zip && unzip -qo /tmp/craftspec-1.1.0.zip -d ~/.agents/skills && rm /tmp/craftspec-1.1.0.zip
```

```bash
cd ~/.agents/skills/design-vocabulary
node scripts/open.cjs --id 100
node scripts/query.cjs design --id 22 --values 1,2.5 --detail
```

## Local Data & Migration

The page reads `craftspec.v1` first and automatically imports `xingse.v1` when accessible within the same browser and storage scope (keeping the old key). Back up your old file and export important mixes before upgrading across domains or local file paths.

## Credits & License

- Inspired by [@RhymeTheDev](https://x.com/RhymeTheDev)'s *85 Design Terms for Vibe Coding* and the [Chinese community post](https://www.xiaoheihe.cn/app/bbs/link/6c2472f2ca32).
- Released under the [MIT License](LICENSE).
