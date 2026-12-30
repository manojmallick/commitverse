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
