# Notes for working on Tanker

## Every PR adds a changelog entry

`CHANGELOG.md` is the one complete list of changes, written for players. Every pull request must add at least one entry for it, in the same PR.

- Add your entries as `- ` bullets in a new file of your own in `changes/`, named after the change (such as `changes/pump-fix.md`). Don't edit `CHANGELOG.md` and don't add a build number or date: when the PR merges, the release workflow (`.github/workflows/release.yml`, using `tools/changelog.py`) publishes the build as `tanker.zip`, uses the waiting change files as its release notes, adds their entries to `CHANGELOG.md` under `## Build N · date` and deletes the files. Separate files mean two PRs never conflict over the changelog.
- Write for someone who plays the game and has never seen the code. Say what they will notice: what's new, what works differently, what got fixed. Use the names they see in game (tab and button names), not file, function or setting names.
- Plain English, full sentences, no jargon. Bold the opening words of the most important change.
- If a PR changes nothing in the game (docs, tests, tools), say so in one line, for example "No changes in the game. The README now explains installing."
- Mention anything the player must do, such as deleting an old ZIP, and say whether their save still works.
- Never edit the numbered build sections by hand, except to fix a mistake.
- If an older PR still adds to `## Coming next` in `CHANGELOG.md`, that works too, but move its entries to a file in `changes/` when you touch it.

## The author's name

The author is **MadMerick** everywhere in this repo and anything posted online: docs, changelog, code comments, commit messages and pull requests. Never use any other name for them.
