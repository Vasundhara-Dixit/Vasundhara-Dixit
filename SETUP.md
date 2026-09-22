# Setting this up on your GitHub profile

## What's static and what's live
- **Static** (built once, only rebuilt when you change the design or your photo): the banner,
  the lanyard badge, the toolkit/fields/heading graphics, the connect buttons, the footer.
  Rebuild them with `python scripts/build_static_assets.py`.
- **Live** (refreshed automatically by GitHub Actions): the GitHub Statistics, Contribution
  Graph, Trophies and Languages cards, the Featured Projects section, and the contribution
  snake. You never run these by hand — the workflows in `.github/workflows/` do it for you.

## 1. Create the repository
This kind of README only renders on your profile if it lives in a repository named
**exactly** your username: `Vasundhara-Dixit/Vasundhara-Dixit`, and that repository is public.
If you haven't already, create it on GitHub, then push everything in this folder to its
`main` branch.

## 2. Turn on write access for Actions
Both workflows commit back to the repo (one updates `README.md` and the live cards, the other
publishes the snake to an `output` branch), so they need write permission:
**Settings → Actions → General → Workflow permissions → "Read and write permissions" → Save.**

## 3. Add your repositories to Featured Projects (optional, any time)
Open `featured.yml` and list the repositories you want to show off:
```yaml
featured:
  - my-cool-project
  - name: another-repo
    description: "Optional hand-written sentence, otherwise one is generated for you."
```
Push the change (or just wait — it refreshes every 6 hours either way) and the section fills
in with the repo's real language, star count and a one-sentence description built only from
real data (its GitHub description, or the first line of its README, or its topics/language —
never invented).

## 4. Let it run
- **Update profile** runs every 6 hours, and also right away whenever you push a change to
  `featured.yml`, `README.template.md`, or the generator scripts. You can also trigger it
  manually from the **Actions** tab → *Update profile* → *Run workflow*.
- **Generate contribution snake** runs once a day and creates an `output` branch the first
  time it runs — you don't need to create it yourself.

Right now your account is brand new (no followers, no stars, one contribution), so the cards
will look correspondingly quiet — that's expected, not a bug, and they'll fill in as you use
GitHub. Nothing is padded with fake numbers.

## Changing the design later
1. Edit `scripts/banner.py`, `scripts/lanyard.py`, or `scripts/static_parts.py`.
2. Replace `assets/source/portrait.png` if you want a different photo.
3. Run `python scripts/build_static_assets.py` and commit the regenerated files in `assets/`.

## Files at a glance
```
README.template.md      edit THIS (not README.md) for wording/layout — README.md is generated
featured.yml             your featured-repo allowlist
scripts/
  common.py              shared theme constants
  banner.py               the animated hero banner (dark + light)
  lanyard.py              the swinging ID badge with the QR code
  static_parts.py         headings, toolkit, fields, buttons, footer
  cards.py                 the 4 live stat cards (stats/langs/trophies/activity)
  generate_profile.py      pulls real GitHub data and renders README.md + the live cards
  build_static_assets.py   (re)builds everything static — run only on a design change
assets/                  all artwork; assets/generated/ is rewritten by the Action
.github/workflows/
  update-profile.yml       refreshes the live cards + README on a schedule
  snake.yml                 refreshes the contribution snake on the output branch
```
