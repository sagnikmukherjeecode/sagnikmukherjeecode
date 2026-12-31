# Setup — GitHub profile README (sagnikmukherjeecode)

Separate folder; no changes to BriefReady or anything else.

## Layout
- **`assets/name_banner.svg`** — custom name banner: dark emerald gradient glow, large "SAGNIK MUKHERJEE" lettering, `@sagnikmukherjeecode`, animated accent line and `SM` monogram seal.
- **Typing intro** — animated green typing line (DenverCoder1 typing SVG).
- **Terminal grid** — four terminal windows in one two-column table (two windows per row): `neofetch`, `about.txt`, `now.log`, `contact.txt`.
- **Badge columns** — two stacked columns of `for-the-badge` shields.io badges: Languages & Tools (brand colors + logos) on the left, Focus & live Codeforces Rank/Rating/Max Rating on the right.
- **Stats** — Codeforces card, contribution streak, GitHub profile summary card.
- No long fundamentals section, no blue gradient capsules, no ASCII art.

## Badge reliability
- Brand hex is the shields.io message (`/badge/Python-3776AB?...&logo=python`), so the hex is used as the background color and hidden — clean label + logo only.
- All `&` in HTML `src` attributes are escaped as `&amp;` so `&section` / `&center` are not parsed as legacy HTML entities.
- All external URLs verified returning HTTP 200 SVG.

## Authenticity
- Sagnik Mukherjee / `@sagnikmukherjeecode` / sagniksomu2004@gmail.com
- Java, Python, C++, C; Linux, Bash, Git, GitHub, VS Code
- Codeforces `dumbledore7007` — rating/max/rank live from official API
- Fundamentals listed are genuine basics/interests only

## Publish
Repo: https://github.com/sagnikmukherjeecode/sagnikmukherjeecode (public, `main`).
Push updates with:

```bash
cd ~/Projects/github-profile-sagnikmukherjeecode
git push origin main
```
