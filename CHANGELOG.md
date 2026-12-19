# Changelog

## [1.5.2] — Yomichi

### Fixed
- NovelFire stopped working after the site moved to novelphoenix.com. The source is now called Novel Phoenix and works again: search, novel details, all chapters with titles, and chapter text
- Novels, reading progress and downloads saved under the old NovelFire name and addresses keep working

---

## [1.5.1] — Yomichi

### Changed
- New default color theme: a midnight background with a soft cyan accent (light mode uses a deeper cyan)
- The previous orange look is still available as the "Classic" preset in Settings
- The notification accent color now matches the new theme

---

## [1.5.0] — Yomichi

### Added
- Streak freeze: freeze today's streak from the Reading Stats screen, once per week (resets Monday)
- Two buttons in chapter selection mode to select all chapters above or below the selected ones
- "Choose" in the download menu to download a range of chapters (from chapter X to chapter Y)

### Fixed
- The last chapter of each page (for example chapter 50 or 150) was missing in paged chapter lists
- Closing a chapter no longer sends the chapter list back to page 1

---

## Earlier Yomichi releases (before 1.5.0)

### Added
- Add your own providers from Settings > Providers, with edit and delete
- Copy crash log button in About
- Releases built by a manually run GitHub Actions workflow with a chosen version number, signed with the Yomichi key

### Changed
- Renamed to Yomichi with a new icon, system splash, and "BY MCFOSTER" splash screen
- Accent colors in the reader bar, TTS player, voice selector, and chapter list now follow the app theme
- About page credits the original Novery project and notes that Yomichi is a fork
- Backup files are now named `yomichi_backup_...`
- Settings > About shows the real app version

### Fixed
- Text selection now works across any amount of text without crashing
- FreeWebNovel: search, covers, full chapter list, and a duplicated chapter title
- LibRead: chapter list stopped at 40 chapters
- NovelFire: chapters failed to load, and titles now show as "Chapter N: Title" for the whole list
- Update checker no longer shows an error when no release exists yet

---

## Novery (original project, forked at 1.0.2)

## [1.0.0] — 2025-02-14

### Initial Release

- Browse and search novels from 6 sources
- Customizable reader with continuous scroll and paged modes
- Text-to-Speech with background playback and media controls
- Download chapters for offline reading
- Library management with reading status tracking
- Personalized recommendations
- Material You theming with custom color support
- Reading statistics and history tracking
- Backup and restore (including QuickNovel import)
