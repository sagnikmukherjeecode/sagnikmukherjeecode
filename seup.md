# Setup — GitHub profile README (sagnikmukherjeecode)

Separate folder; no changes to BriefReady or anything else.

## Layout
- **`assets/name_banner.svg`** — custom name banner: dark emerald glow, large "SAGNIK MUKHERJEE" lettering, `@sagnikmukherjeecode`, animated accent line, `SM` monogram seal.
- **Typing intro** — animated green typing line.
- **Terminal grid (2 columns × 3 rows, two windows per row):**
  - `neofetch` — identity, clickable handle, clickable language/tool docs
  - `cat about.txt` — concise intro
  - `cat now.log` — clickable Codeforces handle & quantum basics link
  - `cat contact.txt` — clickable email / GitHub / Codeforces
  - `cmatrix` — `assets/cmatrix.svg`, SMIL-animated falling green matrix rain inside a terminal window
  - `cat links.txt` — clickable links to profile + real repos (`JAVA_LAB_24155346`, `Learning_Code`) + Codeforces + email
- **Badge columns + skillicons** — `skillicons.dev` icon row above two stacked columns of `for-the-badge` shields.io badges (Languages & Tools / Focus & live Codeforces Rank, Rating, Max Rating).
- **Stats** — Codeforces card + GitHub profile details card.

## Reliability
- All animation uses SMIL (`<animate>` / `<animateTransform>`), no CSS `@keyframes`, so it works inside GitHub's SVG sanitizer.
- Brand hex is the shields.io message (`/badge/Python-3776AB?...&logo=python`), so shields uses it as background and hides the hex text.
- All `&` in HTML `src` attributes are escaped as `&amp;` to avoid legacy-entity corruption.
- All 23 image URLs verified returning HTTP 200 SVG; terminal box lines aligned at exactly 42 visible characters.

## Authenticity
- Sagnik Mukherjee / `@sagnikmukherjeecode` / sagniksomu2004@gmail.com
- Real repos: `JAVA_LAB_24155346` (Java), `Learning_Code`
- Codeforces `dumbledore7007` (live rating/max/rank from official API)
- Genuine fundamentals/interests only; no fake certifications or claims

## Publish
Repo: https://github.com/sagnikmukherjeecode/sagnikmukherjeecode (public, `main`).
Push updates with:

```bash
cd ~/Projects/github-profile-sagnikmukherjeecode
git push origin main
```
