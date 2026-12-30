# Changelog

## Unreleased

### Added
- Responsive reference-inspired offline interface with procedural Canvas sky, ringed planet, mountains, lake and astronaut artwork.
- Dedicated My sky, Bug Catcher and Cards views with mobile bottom navigation.
- 1080 × 1350 PNG export, optional name, independent 2027 edition and optional game constellation.
- Settings for the seasonal welcome, reduced motion and versioned JSON backup/restore.
- Real desktop, mobile and exported-card screenshots using fictional test data.
- Architecture and repeatable manual testing documentation.

### Changed
- Reorganized the single-file app around explicit initialization, state, navigation, goals, game lifecycle, drawing and backup sections.
- Improved keyboard game handling, visible focus, restore validation and mobile layouts.

### Fixed
- Guarded unreadable local saves from silent overwrite.
- Added safe handling for restore cancellation, malformed JSON, duplicate IDs and invalid catch coordinates.
- Prevented long card titles and names from escaping safe canvas margins.
