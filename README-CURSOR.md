# Website Rebuilder — Cursor Agent guide

This repo’s skill and Python scripts work with **Cursor Agent** the same way they do with Claude Code: find outdated local-business sites, rebuild them, verify with screenshots, and produce a before/after pitch asset.

Agency context for Digital Pillars ([digitalpillars.co.uk](https://digitalpillars.co.uk)): UK digital agency (websites, software, AI automations). Website offer to frame in pitches: a professionally designed site with **no upfront development costs**, delivered as a **monthly managed website subscription**. Never invent or quote a price unless the user has confirmed it.

## Hard constraints

- Do **not** contact any businesses.
- Do **not** deploy preview sites unless the user explicitly asks.
- Preserve existing script behaviour; invent nothing a customer would rely on.
- Mark unverified testimonials/facts as `SAMPLE` / `CONFIRM`.

## Install (macOS)

From this repo root:

```bash
cd ~/Documents/repos/claude-website-rebuilder
pip3 install -r requirements.txt
playwright install chromium
```

**macOS + python.org Python:** HTTPS helpers (`scrape_site.py`, RDAP in `alive_check.py`) need CA certs. Either run `/Applications/Python 3.*/Install Certificates.command`, or:

```bash
export SSL_CERT_FILE="$(python3 -c 'import certifi; print(certifi.where())')"
export REQUESTS_CA_BUNDLE="$SSL_CERT_FILE"
```

Put that export in your shell profile if you run the skill often.

### Install the skill for Cursor

```bash
# Personal skill (recommended)
mkdir -p ~/.cursor/skills
cp -r skills/website-rebuilder ~/.cursor/skills/

# Or project-local (shared with anyone cloning the repo)
mkdir -p .cursor/skills
cp -r skills/website-rebuilder .cursor/skills/
```

Open Cursor on this repo folder so the agent can run `scripts/`.

## Use it

In Cursor Agent chat (from this folder), say something like:

> Use the website-rebuilder skill: find an ugly old website for a dental clinic in Manchester and rebuild it.

Or with a known URL:

> Use the website-rebuilder skill on https://their-old-site.com

The agent should score candidates, check they look alive, present a top pick + backup, and **only build after you approve**.

## Scripts (unchanged behaviour)

| Script | Role |
|---|---|
| `scripts/score_sites.py` | Score URLs for outdated signals |
| `scripts/alive_check.py` | Domain / SSL / shop activity / socials |
| `scripts/scrape_site.py` | Harvest text, links, optional image download |
| `scripts/shoot.py` | Desktop + mobile screenshots, overflow/console check, scroll video |
| `scripts/before_after.py` | Side-by-side BEFORE / AFTER image |
| `scripts/pitch_card.py` | Owner-facing pitch card (desktop + phone) |

Prefer `python3` on macOS. Optional: `CHROME_PATH` to point Playwright at an existing Chrome/Chromium.

## Cursor vs Claude Code

| Item | Claude Code | Cursor Agent |
|---|---|---|
| Skill path | `~/.claude/skills/` | `~/.cursor/skills/` or `.cursor/skills/` |
| Host app | Claude Code CLI | Cursor Agent in this repo |
| Web research | Claude web tools | Cursor **WebSearch** / **WebFetch** |
| Image generation | External (ChatGPT, Higgsfield, …) | Same externals; Cursor **GenerateImage** only when the user asks for images |
| Scripts | Same `scripts/` | Same `scripts/` |

## Missing / partial capabilities in Cursor

These are gaps relative to a full “hands-on” rebuild workflow — plan around them:

1. **Web research** — Works via WebSearch/WebFetch, but the agent must call those tools; there is no automatic browsing session. Google Maps checks are manual lookups through search/fetch (no Maps API).
2. **Image generation** — Not automatic inside the skill. Use an external model, or Cursor GenerateImage when the user explicitly requests images. Resize/compress with Pillow as in the skill.
3. **Interactive browser QA** — Visual QA is via `shoot.py` (Playwright), not a live headed browser the user drives.
4. **Outreach** — Scripts only produce assets. The agent must not email, call, form-submit, or message prospects.
5. **Deploy** — Still user-gated. Preview hosts (Pages / Vercel / Netlify) only when asked; add `noindex`.
6. **SSL on some macOS Pythons** — Without certifi / Install Certificates, `scrape_site.py` and parts of `alive_check.py` fail HTTPS verification (see install section).

## Quick verification (no prospect research)

```bash
# After pip + playwright install chromium
python3 -c "from playwright.async_api import async_playwright; print('playwright ok')"
python3 -c "from PIL import Image; print('pillow ok')"

# Serve a local fixture, then:
python3 scripts/shoot.py http://127.0.0.1:4812 index,services,portfolio,contact _shots
```

Expect `overflowX=0` on desktop and mobile, `console errors: none`, and `home-scroll.webm`.

## Related files

- Skill source: `skills/website-rebuilder/SKILL.md`
- Original Claude Code README: `README.md`
- Dependencies: `requirements.txt`
