# Perspective Amplification: website content

Source content for https://perspectiveamplification.co.uk/ (WordPress), which
describes open hardware and software for guitars and guitar electronics, and may
later sell PCBs or assembled units.

## Where things are

- `content/`: one Markdown file per page, with paths mirroring the page URLs
- `assets/`: schematic sources, exported SVGs, plots and photos
- `docs/style.md`: page template, level of explanation, maths. Read before writing
- `docs/status.md`: state of each page

Hardware and software design files live in their own repositories, with their own
licences. Link to them from pages; do not copy them here.

## Publishing

This repository is the master up to publication. Pages are pasted into WordPress
by hand; there is no automated publishing. How later edits flow back is not yet
decided: the suggested rule is to edit here and paste again. Ask before assuming
a file matches the live page.

The repository is public, so nothing private belongs in it.

## Rules

- Write in UK English, in the first person ("I").
- Never invent component values, measurements or design choices. Mark anything
  unconfirmed with *[Check: ...]*.
- Say where values come from. Keep those of an original circuit distinct from
  those of my design.
- Verify technical claims and calculations; cite the pages used under "Sources".
- Update `docs/status.md` when a page changes state.
