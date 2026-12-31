# Setup — GitHub profile README (sagnikmukherjeecode)

This folder is **separate** (no changes to BriefReady or anything else). It contains a dark, matrix-inspired, professional GitHub profile README for `sagnikmukherjeecode`.

## Design intent

- **Professional + readable first** (easy for employers to scan)
- **Cool/futuristic matrix vibe** (green-on-dark, terminal-style headings)
- **Subtle motion only** (one typing SVG; optional snake is collapsed)
- **ASCII/quirky dev touches** (boot block, small Dumbledore ASCII, code blocks)

## 10 real profile/repos used as design references (patterns only)

No content was copied — only layout/formatting ideas.

1. https://github.com/abhisheknaiidu/awesome-github-profile-readme
2. https://github.com/DenverCoder1/DenverCoder1
3. https://github.com/Anmol-Baranwal/Anmol-Baranwal
4. https://github.com/rishavanand/github-profilinator
5. https://github.com/anuraghazra/anuraghazra
6. https://github.com/martonlederer/martonlederer
7. https://github.com/gautamkrishnar/gautamkrishnar
8. https://github.com/Platane/snk
9. https://github.com/abhisheknaiidu/abhisheknaiidu
10. https://github.com/CodeWhiteWeb/CodeWhiteWeb

## Authenticity / safety

Everything in the README is based on real info you gave or real public data:
- GitHub: `sagnikmukherjeecode` (Sagnik Mukherjee, sagniksomu2004@gmail.com)
- Real repos: `JAVA_LAB_24155346`, `Learning_Code`
- Languages you named: Java, Python, C++, C
- Codeforces handle (real): `dumbledore7007` (rating/max shown via **live official Codeforces API** badges/card)
- Fundamentals listed are general CS fundamentals (no fake certifications, no fake job/degree claims)

## Publish

1. Create a **public** repo named exactly `sagnikmukherjeecode` (same as your username).
2. Copy `README.md` from this folder into that repo's root `README.md`.
3. Push to `main`.

## Optional: enable the contribution snake

Create `.github/workflows/snake.yml` in the profile repo:

```yaml
name: Generate snake
on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: sagnikmukherjeecode
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark
      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Then run the workflow once from the Actions tab.
