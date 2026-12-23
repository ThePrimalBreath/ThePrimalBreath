# House style

One page that makes every repo match. The `github-flow` skill reads this file first; edit a choice here and new repos follow it. Everything below is a choice, not a GitHub rule, unless marked **(GitHub)**.

## Identity

| Item | Rule |
|---|---|
| Author, copyright, `module.prop` author | Primal Breath (always exactly this) |
| Repo names | lowercase kebab-case, descriptive |
| Description | sentence fragment, no trailing period, equals the README tagline, under about 100 chars |
| Topics | 4-8, lowercase-hyphen, include platform (`android`) and kind (`root-module`, `kernelsu`, `magisk`, `apatch`, `app`) **(GitHub: max 20, 50 chars each)** |
| Pins | six, same order as the hub project table **(GitHub limit)** |

## README

1. Header image as the title, then a bold one-line pitch
2. One badge row, in this order: Release, Build, Downloads (modules and apps), License; style `flat-square` in the colours below; 3-6 badges
3. One visual (screenshot or GIF)
4. Features, Install, Usage, Limitations, Contributing, Credits, License
5. Relative links for repo files, alt text on every image, alerts sparingly
6. Root tools, modules and kernels lead with a `> [!CAUTION]` risk note (WildKernels and APatch do)
7. A project that is no longer maintained gets a visible status note or badge (ReAppzuku uses an `EOL` badge) and is marked in the hub table

## Files

- Inherited from `ThePrimalBreath/.github`: CONTRIBUTING, SECURITY, SUPPORT, PR template, generic issue forms, `labels.json`
- In every project: README, LICENSE, CHANGELOG (Keep a Changelog), `.github/dependabot.yml`, `.github/release.yml`
- Modules also carry their own `.github/ISSUE_TEMPLATE/` (a repo-level folder replaces the inherited one **(GitHub)**), `build.sh`, `update.json`, and two workflows

## Versions and releases

- Tags `vMAJOR.MINOR.PATCH`; modules also bump an integer `versionCode` every release
- Commit messages: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`)
- Release notes are generated from labels using `release.yml`: breaking-change, enhancement, bug, dependencies
- Licence chosen per project; recorded in the README and `LICENSE`

## Visual

The look is the **Primal Design System**, and it wins over anything else here on questions of style.

- `assets/header.png` as the page title: black ground, the project's mark, its name in Morpheus, the four-colour strip
- Badges: label `#1f092e`, value `#3f6e17`; the build badge keeps its own pass or fail colour
- Rune divider at the foot of each page, in dark and light versions, beside plain English
- `assets/social-preview.png`, 1280x640, same layout everywhere **(GitHub: under 1 MB)**
- Real logos only; the Dethbus badge always sits on black
- The Morpheus font file is never committed, because its licence doesn't allow it
- Tone: plain words, sentence case, no hype, no emoji

## Quality gate

Run `check_repo.py` from the skill on a repo before the first release and after any large change. Zero FAIL, and every WARN explained.
