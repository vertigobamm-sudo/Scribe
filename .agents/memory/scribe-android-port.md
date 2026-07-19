---
name: Scribe Android Port
description: Pure-Kotlin native Android app ported from Expo/RN Scribes app; EAS custom YAML build pipeline; tracks what's complete and what remains.
---

## Build config (all at Scribes/android/)
- EAS custom YAML: `.eas/build/release.yml` — checkout → gradle wrapper 8.10.2 → assembleDebug → upload APK
- AGP 8.7.0 · Kotlin 2.0.21 · Gradle 8.10.2 · minSdk 26 · compileSdk/targetSdk 35 · Java 17
- Package: `com.primaloptima.scribe`
- No Jetpack Compose — Views + ViewBinding + XML throughout
- **Why:** user wants a sideloadable APK via EAS Build with a custom YAML pipeline

## Architecture
- MVVM: ViewModel + LiveData, Room DB, Coroutines, Material Design 3
- DrawerLayout: left (notes list) + right (outline/pinned) drawers
- `ScribeEditText` wraps `InputConnectionWrapper` for smart pairs, skip-over, paired backspace, undo stack
- `ShortcutBarView` — scrollable bar above keyboard via `adjustResize`
- SharedPreferences (`PrefsManager`) mirrors exact RN string keys for all persisted state

## Fonts
- Playfair Display, Inter, JetBrains Mono — XML downloadable font families via Google Fonts provider
- Font cert arrays in `res/values/font_certs.xml`

## Complete file inventory (37 Kotlin + all resources)
**Data:** Note.kt, NoteDao.kt, WorldEntry.kt, WorldEntryDao.kt, AppDatabase.kt
**Util:** Models.kt, PrefsManager.kt, DefaultShortcuts.kt, DefaultThemes.kt, ThemeManager.kt, MarkdownUtil.kt, HistoryManager.kt, WritingStats.kt, SAFHelper.kt, ExportHelper.kt
**Views:** ScribeEditText.kt, ShortcutBarView.kt
**ViewModels:** EditorViewModel.kt, NoteListViewModel.kt, SheetsViewModel.kt, ShortcutsViewModel.kt, ThemeViewModel.kt
**Adapters:** NoteAdapter.kt, ShortcutAdapter.kt, ThemeAdapter.kt, WorldEntryAdapter.kt, HistoryAdapter.kt, OutlineAdapter.kt
**Activities:** MainActivity.kt, SettingsActivity.kt, ThemeListActivity.kt, ThemeEditActivity.kt, HistoryActivity.kt, SheetsActivity.kt, ShortcutsActivity.kt, GuideActivity.kt
**App:** ScribeApp.kt
**Layouts (17):** activity_main, activity_settings, activity_theme_list, activity_theme_edit, activity_history, activity_sheets, activity_shortcuts, activity_guide, item_note, item_theme, item_history, item_shortcut, item_world_entry, item_outline, dialog_edit_sheet, item_sheet_field, dialog_edit_shortcut
**Drawables (22):** all vector icons + bg_find_input, cursor_drawable, ic_launcher_background/foreground
**Mipmaps:** adaptive icon (anydpi-v26) + PNG placeholders mdpi→xxxhdpi

## Still to add (non-blocking for first build)
- `FloatingWindowView.kt` — draggable overlay note windows (not yet referenced anywhere, safe to add later)
- Feature docs: `docs/scribes-feature-inventory.md` already written

## Build command
```
cd Scribes/android && eas build --platform android --profile release --non-interactive
```
