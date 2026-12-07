# Notes for coding agents

This file is for a coding agent that helps someone contribute to this repository. A person can
read it too. It sums up the rules. [CONTRIBUTING.md](CONTRIBUTING.md) is the full version, and it
wins where the two differ.

## What this repository is

The home of the DataCrafter community: bug reports, enhancement ideas, concept documents,
showcase entries, the member ledger, and the small script that builds the showcase site. It
holds no product code. [README.md](README.md) ("What is in this repository") maps every file and
folder.

## What a contribution looks like here

| The contributor wants to | What to prepare |
|---|---|
| Report a bug | A new Issue from the "Bug report" form. Fill in every field the form asks for. |
| Suggest an enhancement | A new Issue from the "Enhancement idea" form. State the problem before the idea. |
| Propose a concept or a specification change | One Markdown file under `concepts/`, problem first, then the proposal. |
| Show something they built | One folder under `showcase/entries/`. Its `entry.md` front matter is described in [showcase/README.md](showcase/README.md) ("The front matter"). |
| Report a security problem | Never an Issue or a pull request. Use private vulnerability reporting, as [SECURITY.md](SECURITY.md) says. |

A pull request adds **one** entry or **one** concept, and nothing else. It holds Markdown and
media only. Work through the checklist in `.github/PULL_REQUEST_TEMPLATE.md` before opening it.

## Rules an agent must not break

- **Do not edit `MEMBERS.md`.** The maintainer adds each member's row.
- **Media:** PNG, JPG or MP4 only, at most 10 MB each, images at least 1200 px wide, at most
  eight files per entry, and alt text for each one in the `media` list of `entry.md`
  (CONTRIBUTING.md, "Media limits").
- **Content:** screenshots and clips come from the public Demo instance or from made-up data
  with fake names that cannot match a real record. No frame shows a key value, a token, a URL
  with credentials or an internal hostname (CONTRIBUTING.md, "Content rules for screenshots and
  clips").
- **Licence:** the contributor keeps their copyright and gives the licence in CONTRIBUTING.md
  ("Contribution licence"). Do not add text or media the contributor has no right to give.
- **Name the DataCrafter version** that a showcase entry's media shows, in `entry.md`.
- **Do not publish the showcase site.** Only the maintainer publishes it. A merge publishes
  nothing.

## The showcase site

To check an entry before submitting it, build the site and run its test. Both need Python 3 and
no other packages:

```bash
python site/build.py
python -m unittest discover -s site
```

The build writes `site/dist`, which is never committed. Open `site/dist/index.html` to see the
result.

## Commits

- Use Conventional Commit subjects with a scope, for example `docs(showcase): add entry 012`.
- Stage only the files the contribution adds.
- Write plain English, in short sentences.
