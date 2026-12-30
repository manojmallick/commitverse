# Commitverse manual test checklist

Use an isolated browser profile and fictional data. Do not use personal browser state.

## Offline start and network

**Setup:** Copy `index.html` to an empty temporary directory. Disconnect from the network.
**Action:** Open the file directly, create a goal and use each main view.
**Expected:** Everything works without a server or reference folder; no console errors or network requests occur.

## Create, edit and reload planets

**Setup:** Start with empty disposable storage.
**Action:** Create one planet by typing a title and one using **Surprise me**. Edit step 1 twice, clear it, undo, switch planets and reload.
**Expected:** Exactly two planets exist, selection persists, isolated steps stay with their planets, Undo restores the latest cleared text and reload preserves IDs and data.

## Prompt preview and clipboard fallback

**Action:** Edit all three steps, open **Preview**, and use **Copy Copilot prompt**. Deny clipboard permission and repeat.
**Expected:** The preview and copied text include the goal, numbered steps and blank-step placeholders, with no journal notes. Denial shows selectable text and manual-copy guidance.

## Wins and gold stars

**Action:** Log two dated wins, edit one, cancel removal of one win, then remove the other. Reload.
**Expected:** Exactly one gold star remains, newest entries appear first, edits preserve count and removing one win removes only its star. The standalone sparkle button changes no count.

## Bug Catcher

**Action:** Complete a 30-second round using taps and Enter/Space. Restart, exit, switch tabs and hide the page in a second test. Then skip to Cards.
**Expected:** One timer runs; repeated key presses do not add extra catches; active state stops cleanly; only completed rounds replace the saved pattern and best score; real win count never changes.

## Card privacy and dimensions

**Action:** Export with no goal and no name, then with a long goal, a 60-character name and a private test note. Toggle the 2027 edition and constellation independently.
**Expected:** Preview and PNG match; files are exactly 1080 × 1350; no steps, dates, journal text or backup fields appear. Empty states show no invented wins.

## Backup and restore

**Action:** Export a version 1 backup and import it. Cancel a restore, then import malformed JSON, an unsupported version, duplicate goal IDs and invalid coordinates.
**Expected:** The valid round-trip preserves all state. Cancellation and every invalid import leave live state untouched and clear pending import data.

## Storage failure

**Setup:** Block `localStorage.setItem` in an isolated profile.
**Action:** Create goals, wins and a game round. Export JSON.
**Expected:** The app remains usable in memory, shows a storage warning and exports without silently overwriting an unreadable save.

## Accessibility and responsive layouts

**Action:** Test Tab/Shift+Tab, visible focus, Escape and dialog focus restoration. Enable Reduce motion. Check 360 × 800, 390 × 844, 768 × 1024, 1280 × 720 and 1363 × 936.
**Expected:** No horizontal overflow or covered controls, keyboard order is meaningful, motion is disabled when requested and all targets remain reachable.

## Targeted share-card and navigation regressions

**Setup:** Create goal A with a win, then goal B.
**Action:** Open Cards from A and B, then switch back to A. Repeat through B's **Make a card** button.
**Expected:** The selected card title and win count match the active goal; A, B and anonymous selections remain independently correct in preview and PNG.

**Action:** With a saved name and a win, select A, open Cards and choose **No goal — anonymous**. Export, switch to B in My sky, use Cards navigation and export again. Re-select anonymous on B.
**Expected:** Anonymous PNGs omit name, title and wins and match with unchanged settings. Switching to B updates the selection, preview, privacy notice and named PNG; re-selecting anonymous removes all private fields.

**Action:** Save a goal, reload and click **Win log** first.
**Expected:** The app stays on the active planet, My plan and Win log remain consistent, and no welcome form appears.

## Game constellation and interruption cleanup

**Action:** Complete a round with at least four catches, open **View pattern**, reload and reopen it. Navigate away, hide the page and return during a round.
**Expected:** The saved cyan pattern is visible in both the dialog and exported card when selected. Exit/navigation/page hiding reset timer, score, target and overlay without changing real wins or the saved completed pattern.

## Settings and restore boundaries

**Action:** Open Settings at phone width, use Close/Done and Escape, then deny preference storage. Import a 501st planet, 10,001st win, impossible date or invalid pattern coordinates.
**Expected:** Settings close and restore focus; warning text remains readable; blocked preference storage leaves the UI usable; limits and invalid dates are rejected before live state changes.

## Card text and privacy

**Action:** Export a 140-character title, a long unbroken word, a 60-character name and anonymous mode, with both constellation toggles.
**Expected:** Text wraps or shrinks inside safe margins, the planet remains clear, and no steps, dates or journal notes appear.

## Anonymous selection persistence

**Setup:** Create one planet, save a name and open Cards.
**Action:** Select **No goal — anonymous**, export, return to My sky, add a win, open Cards through navigation and export again.
**Expected:** Both PNGs and both previews omit the name, goal title and real wins. The privacy message names the hidden fields and the old download confirmation resets.

## Star overlay alignment

**Action:** Add two wins, reload at 390 × 844, reselection the same planet, switch Cards → My sky and rotate the device.
**Expected:** The win-star canvas and backdrop bounds match in CSS pixels, stars remain at the same stable positions and no pulse ring remains after reduced motion is enabled.

## Phone layout and touch targets

**Action:** Check 360 × 800, 390 × 844 and 410 × 854 at the top and after scrolling. Open an active goal and measure the Clear/Undo control.
**Expected:** The phone art has a 16–24 px gap before the active panel, Log a win and Make a card appear first, and Clear/Undo is at least 44 × 44 px.
