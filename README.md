# Commitverse

Turn a goal into a planet. Light a star for every win.

Commitverse is a private, offline goal tracker with a pixel-art night sky. Break a goal into three steps, log small wins and save a picture of your progress.

[Live Demo](https://commitverse-two.vercel.app)

The hosted site and the offline file use separate browser storage. Transfer progress between them with **Settings and backups → Export JSON** and **Restore JSON**.

![Commitverse desktop welcome screen](docs/images/desktop.png)

## Quick start

Save the actual [index.html](index.html) file and open it directly in a modern browser. No installation, server or internet connection is needed.

From the repository’s [index.html page](https://github.com/manojmallick/commitverse/blob/main/index.html), choose **Download raw file** (the download icon) and save it as `index.html`. The repository file link above is for browsing; the raw file itself is fully offline.

## Try it in a minute

Create “Learn five piano chords”, add “Practise C major for ten minutes” as a step, then use **Log a win** to record a dated accomplishment. Open **Cards**, enter an optional name and download a personal portrait.

## How it works

Each planet keeps its own title, three editable steps and journal. The plan autosaves, while **Copy Copilot prompt** and **Preview** make the current goal and numbered steps easy to reuse. Only manually logged wins earn gold stars. The 30-second **Bug Catcher** is a separate game: catches form a cyan constellation and never change real wins.

The optional **Commit to 2027** card edition is independent of the welcome screen. Card privacy is intentional: the goal title and optional name are public on the picture, while steps, journal text and backup details stay private.

## Gallery

<a href="docs/images/mobile.png"><img src="docs/images/mobile.png" alt="Commitverse mobile active-goal view" width="390"></a>

*Mobile active-goal view with fictional data.*

<a href="docs/images/card.png"><img src="docs/images/card.png" alt="Commitverse exported card" width="540"></a>

*Example 1080 × 1350 card exported through Download PNG.*

## Privacy and backups

Progress stays in this browser’s `localStorage`; there is no account or sync. Moving the file, clearing site data or switching browsers may make old progress unavailable.

Open **Settings and backups**, choose **Export JSON**, and keep the downloaded `commitverse-backup.json`. To restore, choose **Restore JSON**, inspect the planet count, then confirm **Replace local goals**. Restoring replaces current progress, and backups contain private journal notes.

## Controls and accessibility

Use Tab and Shift+Tab to move between controls, Enter or Space to activate buttons, and Enter or Space to catch bugs during a round. Focus remains visible, dialogs support Escape and restore focus, and **Reduce motion** can override system and local animation preferences.

## Development

- [Architecture](docs/architecture.md)
- [Manual test checklist](tests/manual.md)
- [Changelog](CHANGELOG.md)

Open [index.html](index.html) directly for offline development. The screenshots are in `docs/images/`; the app itself has no build step or runtime dependencies.

## Credits

GitHub Copilot Fusion assisted with implementation and documentation. The sky illustration was created with ChatGPT image generation. The pixel lettering, planet mark and bug were supplied as design assets. Poppins and DM Sans are used under the SIL Open Font License. All artwork and fonts are embedded directly in `index.html`; no external asset or font service is used. The application footer remains “Built with GitHub Copilot Fusion”.
