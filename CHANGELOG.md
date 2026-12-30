# Changelog

## Unreleased

### Added
- Embedded exact supplied sky, 2027 lettering, planet mark and bug PNG assets plus Poppins and DM Sans fonts.
- Exact-art portrait card composition using the supplied sky crop.
- Responsive reference-matched offline interface using the supplied sky, lettering, mark and bug artwork.
- Dedicated My sky, Bug Catcher and Cards views with mobile bottom navigation.
- 1080 × 1350 PNG export, optional name, independent 2027 edition and optional game constellation.
- Settings for the seasonal welcome, reduced motion and versioned JSON backup/restore.
- Real desktop, mobile and exported-card screenshots using fictional test data.
- Architecture and repeatable manual testing documentation.

### Changed
- Reorganized the single-file app around explicit initialization, state, navigation, goals, game lifecycle, drawing and backup sections.
- Improved keyboard game handling, visible focus, restore validation and mobile layouts.

### Fixed
- Kept card privacy notices synchronized with the final public card selection.
- Fixed phone primary-action ordering and landscape panel overflow.
- Corrected active-goal selection when opening Cards from a planet.
- Reconciled startup and navigation state after reload and restore.
- Restored saved constellation rendering and live game trail.
- Reset interrupted game timers, target and overlays cleanly.
- Added dismissible phone Settings controls and safe preference writes.
- Kept long card text within reserved canvas areas.
- Added planet/win/pattern limits, strict calendar-date validation and stable two-axis win-star coordinates.
- Guarded unreadable local saves from silent overwrite.
- Added safe handling for restore cancellation, malformed JSON, duplicate IDs and invalid catch coordinates.
- Prevented long card titles and names from escaping safe canvas margins.
