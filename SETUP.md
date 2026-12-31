# Setup — GitHub profile README (sagnikmukherjeecode)

Separate folder; no changes to BriefReady or anything else.

## Files
- `README.md` — compact, terminal-outlined profile README
- `assets/header.svg` — SMIL-animated terminal identity header (cycles name / role / motto / stack)
- `assets/donut.svg` — SMIL-animated slow-spinning `donut.c` ASCII torus
- `assets/wizard_ascii.svg` — small, high-definition SMIL-animated colored ASCII art of a cartoon mystic wizard, converted from a raster image
- `assets/stack.svg` — **local** terminal-style badge grid (20 skills); no broken external badge URLs
- `assets/wizard_source.png` / `assets/wizard_source.svg` — the original illustration used for the ASCII render
- `SETUP.md` / `seup.md` — this file

## Why this rebuild
- **Badges that actually render:** the stack is a local SVG badge grid instead of external shields.io URLs (previous URLs displayed hex color codes as badge text).
- **GitHub-safe animation:** every SVG uses SMIL `<animate>` only — no CSS `@keyframes` or `<style>` blocks that GitHub's SVG sanitizer can strip.
- **No overflow:** terminal boxes are 64 chars wide max (including borders), so they never wrap on GitHub's content width.
- **No wireframe trees:** fundamentals use flat `·` lists inside terminal windows instead of `├── │ └──` branches.
- **Cohesive terminal outline:** every section (including the header, donut, wizard, and badge grid) lives inside a terminal frame with prompt, title bar, and borders.

## Attribution
- `wizard_ascii.svg`: derived from `wizard_source.png`, an original cartoon mystic wizard illustration created for this profile (`wizard_source.svg`). No third-party copyrighted image used.
- `donut.svg`: based on the classic `donut.c` ASCII torus projection (public-domain concept; frames generated directly).

## Authenticity
- Sagnik Mukherjee / `@sagnikmukherjeecode` / sagniksomu2004@gmail.com
- Languages: Java, Python, C++, C; tools: Bash, Linux, Git, GitHub, VS Code
- Fundamentals: DSA, OOP, complexity, memory/low-level, debugging, discrete math, quantum computing basics (interest/basics)
- Codeforces: `dumbledore7007` (rating/max from official Codeforces API)

## Publish
Repo: https://github.com/sagnikmukherjeecode/sagnikmukherjeecode (public, default branch `main`).
Push updates with:

```bash
cd ~/Projects/github-profile-sagnikmukherjeecode
git push origin main
```
