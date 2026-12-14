# EOS loader project: team site

Planning site for team **group20** in the Embedded Operating Systems and
Architecture course (Politecnico di Torino). We are building the
**scratch-OS run-time program loader and shell**, small version: SFT1 files
and one RWX MPU region.

Live site: <https://shansolie.github.io/eos-team-site/>

The project code is **not** here. It lives in the course GitLab repository
`eos2026/group20`. This repository only holds the planning pages.

## Pages

| Page | What it shows |
|---|---|
| [`index.html`](index.html) | Start page with links to the two pages below |
| [`team-roles.html`](team-roles.html) | Who does what: the project in 5 steps, the roles, hand-offs, tests per role, phases, shared duties |
| [`work-order.html`](work-order.html) | What we do and in what order: dependencies, daily rules, task checklist per phase |

## Team

| Role | Member | Area | Requirements |
|---|---|---|---|
| A · Toolsmith | Hilmi | Program build, host tool `mkimage.py`, tests | R1, R2 |
| B · Interface | Jonas | Image reader, system calls 11–13, shell | R3, R4, R5 |
| C · Loader | Neud | SFT1 checks, copy, BSS, relocation | R6, R9 |
| D · Guard | Ebrar | MPU, faults, given life-cycle code, demo | R7, R8 |

Every member must be able to explain every part: the oral exam asks anyone
about anything.

## Updating the site

The pages are plain HTML with no build step. GitHub Pages publishes the
`main` branch.

**What you type on the page stays in your own browser.** The name boxes and
the task check marks are saved in that browser's `localStorage`. Teammates do
not see them, and neither do you on another device. To change something for
everyone, edit the file and push:

- **Names:** the `TEAM` object in `team-roles.html`.
- **Tasks and text:** the data arrays near the end of `team-roles.html` and
  `work-order.html`.

```bash
git pull
# edit the files
git add -A
git commit -m "Describe the change"
git push
```

The live site updates 1–2 minutes after the push. Reload it with
`Ctrl+F5`.

To preview locally, open the `.html` file in a browser. No server is
needed.
