# Scribes — Complete Feature Inventory for Kotlin Port
> Generated from full source analysis. Used as the reference checklist throughout porting.

---

## 1. EDITOR (ScribeEditText)

### Smart Pair Characters
| Open | Close |
|------|-------|
| `"` | `"` |
| `'` | `'` |
| `(` | `)` |
| `[` | `]` |
| `{` | `}` |
| `` ` `` | `` ` `` |
| `"` (U+201C) | `"` (U+201D) |
| `'` (U+2018) | `'` (U+2019) |
| `«` | `»` |

### Auto-pair Insertion
- When user types an open char (`(`, `[`, `{`, `"`, `'`, `` ` ``), automatically insert the matching close char
- Place cursor BETWEEN the pair after insertion
- Do NOT insert close char if one already exists immediately after cursor

### Skip-over (Close char collision)
- When cursor sits immediately before a close char and user types that same close char → move cursor forward instead of inserting

### Smart Enter
- When cursor sits immediately before a close char and user presses Enter → move cursor past the close char instead of inserting a newline
- Normal Enter behavior in all other cases

### Paired Backspace
- When cursor is between a pair with nothing between them (e.g. cursor between `(` and `)`) → Backspace deletes BOTH chars
- Normal Backspace otherwise

### Undo / Redo Stack
- Separate from system undo
- 200-entry limit on each stack
- 700ms grouping window (edits within 700ms of each other merge into one undo step)
- Full stack cleared on Redo when new edit is made after undo
- Exposed via buttons in ShortcutBar: disabled (opacity 0.35) when stack is empty

### Autosave
- 500ms debounce after last keystroke
- Saves to Room database / SAF file
- Triggers history snapshot check

### Recovery Buffer
- Written on each autosave
- On note open: check if recovery buffer exists and differs from stored content
- Show inline banner offering to restore (with Restore / Dismiss actions)
- Clear buffer after restore or dismiss

### History Snapshots
- Gated by: time >= 3 min since last snapshot OR absolute diff >= 40 chars
- Maximum 20 snapshots per note
- In-memory watermark to skip disk I/O on every keystroke
- Content: full text + timestamp

### Typewriter Scroll
- Option: keeps the currently active line vertically centered in the visible area
- Accounts for keyboard height and shortcut bar height
- Spring-eased animation (mass 0.4, damping 22, stiffness 200)
- Resets on manual drag scroll (re-centers on next keystroke)
- Line index cached to avoid redundant scroll animations

### Preview / Read Mode
- Toggle Write / Read view with a floating button (pen / eye icon)
- Read mode renders Markdown using the custom parser
- Tap anywhere in read mode to return to write mode

### Word Count Badge (floating)
- Shows: words, chars, reading time (mins)
- Collapse to tiny badge (just word count) on tap
- Expand back on tap
- Saved dot indicator (accent colour) when autosave fires

### Goal Bar
- Thin (3px) bar at very top of editor
- Shows daily word goal progress (todayWords / dailyGoal)
- Pulses to 6px height when goal is reached
- Green when goal reached, accent colour otherwise

### Find & Replace Bar
- Shows inline at top of editor
- Regex support with escape
- Case-sensitive toggle
- Next / Previous navigation with wrap-around
- Replace One (at current match)
- Replace All (returns count)
- Close button

### Cursor Tracking / Scroll Snap
- In non-typewriter mode, after programmatic edits (auto-pair, smart enter, undo/redo, shortcut) scroll to keep cursor visible
- Places cursor at 40% from top of viewport (not fully centred)

---

## 2. SHORTCUT BAR

### Layout
- Horizontal scrollable row attached to top of keyboard (KeyboardStickyView / keyboard accessory view)
- Hidden in Zen mode
- Height reported to Editor for scroll calculations

### Fixed Buttons (left side)
- **Undo** — rotate-ccw icon; disabled + opacity 0.35 when nothing to undo; haptic on tap
- **Redo** — rotate-cw icon; disabled + opacity 0.35 when nothing to redo; haptic on tap
- Vertical divider after Undo/Redo

### Custom Shortcut Buttons
- One button per shortcut, label text
- Tap: apply shortcut to editor + haptic

### Add Button (right end)
- `+` icon; navigates to Shortcuts management screen

### Default Shortcuts (in order)
| ID | Label | Kind | Payload | Closing |
|----|-------|------|---------|---------|
| tab | Tab | insert | `    ` (4 spaces) | — |
| h1 | H1 | insert | `# ` | — |
| h2 | H2 | insert | `## ` | — |
| bold | B | wrap | `**` | `**` |
| italic | I | wrap | `*` | `*` |
| code | ‹› | wrap | `` ` `` | `` ` `` |
| quote | ❝ ❞ | pair | `"` (U+201C) | `"` (U+201D) |
| smartquote | ' ' | pair | `'` (U+2018) | `'` (U+2019) |
| paren | ( ) | pair | `(` | `)` |
| bracket | [ ] | pair | `[` | `]` |
| brace | { } | pair | `{` | `}` |
| blockquote | Quote | insert | `\n> ` | — |
| list | • | insert | `\n- ` | — |
| hr | — | insert | `\n\n---\n\n` | — |
| emdash | — | insert | ` — ` | — |
| ellipsis | … | insert | `…` | — |

### Shortcut Kinds
- **insert**: insert payload at cursor (replaces selection if any)
- **wrap**: wrap selection with open + close; if no selection, insert open+close and place cursor between
- **pair**: same as wrap (alias)

---

## 3. FILE MANAGEMENT (Left Drawer)

### Storage Modes
- **Vault Mode** (default): files stored in Room DB as plain text; structured as virtual folder tree
- **External Mode** (SAF): connect to a real Android directory; reads/writes actual files

### Virtual Vault
- Folders: path strings (e.g. `/`, `/Journal`, `/Drafts`)
- Notes: id, name, folderPath, ext (md/txt), content, createdAt, updatedAt
- Default sample notes on first launch: Welcome, Tips, January (in /Journal), On attention (in /Drafts)
- Default folders: `/`, `/Journal`, `/Drafts`
- Vault name customisable (default "My Vault")

### SAF External Folder
- Connect: picker dialog (ACTION_OPEN_DOCUMENT_TREE)
- Persist URI permission
- Scan entire tree recursively (batched 24 at a time for performance)
- File types supported: .md, .mdown, .markdown → shown as md; everything else → txt
- Folders shown only if they contain at least one file (hide empty subtrees)
- Cover images: looks for `Cover.jpg` (or any image) in each folder for thumbnail

### View Modes
- **Tree** (default): nested folder hierarchy
- **List**: flat list sorted by updatedAt descending
- **Folders**: grid with cover.jpg thumbnails; opens folder to show notes within

### Note Operations
- Create: new blank note in selected folder
- Rename: editable inline (in SAF mode, changes display name only, not filename on disk)
- Delete: confirmation, removes from vault/disk
- Move: change folderPath (vault only)
- Long-press → context menu: Pin top, Pin bottom, Open floating, Move, Delete

### Folder Operations
- Create subfolder (vault: virtual; SAF: real directory via SAF)
- Delete folder (vault only; moves notes to root)

### Note Sorting
- By updatedAt descending within each folder

### Active Note Tracking
- Persisted to SharedPreferences
- Auto-create new note if none active on launch and hydrated

---

## 4. RIGHT PANEL (SidePanel)

### Pinned Notes
- Two slots: **Top** and **Bottom**
- Each shows a read-only preview of a pinned note
- Long-press note in file list → Pin Top / Pin Bottom
- Both pinned at once: each gets 50% of the panel height
- Swipe from right edge to open/close panel

### Outline Tab
- Parses headers (H1–H4) from the active note in real time
- Tap a header → jumps editor to that line (jumpToLine)
- Shows header level as indent

---

## 5. FLOATING WINDOWS

- Each floating window shows a note's content (read-only)
- Draggable anywhere on screen
- Resizable (drag bottom-right corner)
- Collapse (minimize to title bar only)
- Maximize toggle
- Close (×)
- Z-order: tap brings to front
- Up to N windows open simultaneously
- Offset cascade: each new window offset by 28px from the previous
- Default size: 320×380

---

## 6. SEARCH OVERLAY

- Full-screen search over all notes
- Searches note names AND content
- Lazy-loads external file content on demand
- Results: note name, folder path, content snippet
- Tap result → open note in editor

---

## 7. HISTORY SCREEN

- Lists snapshots for the active note
- Per snapshot: word count, content snippet (first 80 chars), timestamp
- Tap → preview mode (read-only) with "Restore" banner at top
- Restore → replace current content; go back to editor
- "Back" from preview → return to snapshot list

---

## 8. EXPORT

### Formats
| Format | Method |
|--------|--------|
| .txt | Raw text, share via system intent |
| .md | Markdown text, share via system intent |
| .html | Full HTML document with inline CSS |
| .pdf | Print to PDF via Android PrintDocumentAdapter |
| .epub | ZIP container (OEBPS structure) |
| .docx | ZIP container (Word XML) |

### HTML Structure
- `<!DOCTYPE html>` with inline CSS
- Max-width 680px, Georgia font, auto margin
- Block elements: h1-h4, p, blockquote, code, pre, hr, ul/ol
- Inline: bold, italic, code, links

### EPUB Structure
- mimetype (STORE compression)
- META-INF/container.xml
- OEBPS/chapter1.xhtml
- OEBPS/content.opf (with dc:title, dc:language, dc:creator, dc:identifier)
- OEBPS/toc.ncx

### DOCX Structure
- [Content_Types].xml
- _rels/.rels
- word/document.xml (paragraphs)
- word/_rels/document.xml.rels

---

## 9. THEMES

### Built-in Themes
| ID | Name | Dark | Font | Bg Colour |
|----|------|------|------|-----------|
| paper | Paper | ❌ | serif (Playfair) | #f5efe4 |
| midnight | Midnight | ✅ | sans (Inter) | #0f0f12 |
| sepia | Sepia | ❌ | serif (Playfair) | #efe2c6 |
| typewriter | Typewriter | ❌ | mono (JetBrains Mono) | #fafaf7 |
| focus | Focus | ✅ | mono (JetBrains Mono) | #1a1a1a |

### Theme Data Model
```
id: String
name: String
isDark: Boolean
builtIn: Boolean
colors {
  background, surface, text, mutedText,
  accent, border, selection, toolbar, toolbarText
}
fontFamily: serif | serif-medium | serif-bold |
            sans | sans-medium | sans-semibold | sans-bold |
            mono | mono-medium
fontSize: Int (px)
lineHeight: Float (ratio, e.g. 1.7)
letterSpacing: Float (sp)
paragraphSpacing: Int (dp)
paddingHorizontal: Int (dp)
paddingVertical: Int (dp)
maxWidth: Int (dp)
backgroundImageUri: String? (file URI for custom bg)
backgroundImageOpacity: Float? (0–1)
```

### Font Families
- **serif**: Playfair Display 400
- **serif-medium**: Playfair Display 500
- **serif-bold**: Playfair Display 700
- **sans**: Inter 400
- **sans-medium**: Inter 500
- **sans-semibold**: Inter 600
- **sans-bold**: Inter 700
- **mono**: JetBrains Mono 400
- **mono-medium**: JetBrains Mono 500

### Theme Operations
- Apply (set active)
- Duplicate (clone, set builtIn=false)
- Edit (custom themes only)
- Delete (custom themes only; reverts to Paper if deleted was active)

### Theme Editor
- Live Markdown preview of editor appearance
- Identity: name
- Background: image URI, opacity slider
- Typography: font picker, size slider, line height, letter spacing
- Layout: padding H/V, max width
- Colors: 9 hex color inputs with live preview

---

## 10. SETTINGS

### Storage & Folders
- Current folder: vault name OR connected external folder name + path
- Connect external folder (SAF picker)
- Refresh external folder (re-scan)
- Disconnect external folder

### Appearance
- Active theme (link to Themes screen)
- Link to Theme Editor

### Writing
- Show word count (toggle)
- Typewriter mode (toggle)
- Line spacing: Compact (1.4×) / Comfortable (1.7×) / Spacious (2.0×)
- Editor font size: slider 14–22px (default 16)

### Writing Goals
- Daily word goal: numeric input (default 500)
- Shows: today's words, current streak, longest streak

---

## 11. WORLD BUILDING (Sheets)

### Tabs
- Characters
- Locations

### Sheet Fields
**Character template:**
- Role, Age, Appearance, Personality, Goal, Backstory

**Location template:**
- Region, Atmosphere, Key details, History

### Sheet Data Model
```
id: String
type: character | location
name: String
summary: String
fields: [{label, value}]
tags: String[]
imageUri: String? (photo from camera/gallery)
createdAt: Long
updatedAt: Long
```

### Operations
- Create (from template)
- Edit all fields inline
- Image picker (gallery/camera)
- Tag editor (add/remove tags)
- Delete (confirmation)
- Duplicate
- Search/filter by name

---

## 12. SHORTCUTS MANAGEMENT

### Shortcut Data Model
```
id: String
label: String
kind: insert | wrap | pair
payload: String
closing: String? (for wrap/pair)
```

### Operations
- Add custom shortcut
- Edit (label, kind, payload, closing)
- Delete
- Reorder (drag)
- Reset to defaults

---

## 13. WRITING STATS (Persistent)

| Field | Storage | Notes |
|-------|---------|-------|
| dailyGoal | SharedPrefs | default 500 |
| todayWords | SharedPrefs (per-date key) | resets each day |
| currentStreak | SharedPrefs (JSON) | days in a row |
| longestStreak | SharedPrefs (JSON) | all-time best |
| lastWriteDate | SharedPrefs (JSON) | YYYY-MM-DD |
| sessionWords | in-memory only | resets per session |

### Streak Logic
- Records on each `recordWordDelta(delta > 0)` call
- If lastWriteDate == today: no change
- If lastWriteDate == yesterday: streak++
- Otherwise: streak = 1
- longestStreak = max(longestStreak, currentStreak)

### Goal Celebration
- Haptic notification (success) when todayWords first crosses dailyGoal

---

## 14. ZEN MODE

- Double-tap on editor area → toggle zen mode
- Zen mode: hides top bar, hides shortcut bar
- Zen exit: small floating eye-off button (top right)
- Also accessible via overflow menu
- StatusBar hidden in zen mode

---

## 15. PERMISSIONS REQUIRED

| Permission | When | Reason |
|-----------|------|--------|
| READ_EXTERNAL_STORAGE (API < 33) | SAF connect | Read external files |
| WRITE_EXTERNAL_STORAGE (API < 29) | SAF file create | Write to external storage |
| READ_MEDIA_IMAGES (API >= 33) | Image picker | Sheet cover photos |
| CAMERA | Image picker | Capture new photo |
| INTERNET | None required | App is fully offline |

Note: Primary file access is via SAF (ACTION_OPEN_DOCUMENT_TREE) which does NOT require storage permissions — it uses URI grants. Traditional storage permissions only needed for image picker.

---

## 16. NAVIGATION STRUCTURE

```
MainActivity (DrawerLayout)
├── Left Drawer: NoteListFragment
│   ├── Vault/External switcher
│   ├── File tree / list / grid
│   └── New note / new folder buttons
├── Right Drawer: SidePanelFragment
│   ├── Pinned notes (top / bottom)
│   └── Outline (header list)
├── Main: Editor area
│   ├── Top bar (menu, title, search, more, sidebar buttons)
│   ├── ScribeEditText (custom)
│   ├── ShortcutBar (above keyboard)
│   ├── FloatingWindowsLayer
│   └── Find & Replace bar (inline)
└── Overlays
    ├── SearchOverlay (full-screen)
    ├── Export bottom sheet
    └── More menu popup

Secondary Activities (started from Menu / Settings):
├── SettingsActivity
├── ThemeListActivity → ThemeEditActivity
├── HistoryActivity
├── SheetsActivity
├── ShortcutsActivity
└── GuideActivity
```

---

## 17. DATA PERSISTENCE

| Data | Storage | Key |
|------|---------|-----|
| Notes + content | Room DB → notes table | — |
| Folders | Room DB → folders table | — |
| Active note ID | SharedPreferences | scribe.activeNote.v1 |
| Vault name | SharedPreferences | scribe.vaultName.v1 |
| External root URI | SharedPreferences | scribe.externalRoot.v1 |
| Themes (custom) | SharedPreferences JSON | scribe.themes.v1 |
| Active theme ID | SharedPreferences | scribe.activeTheme.v1 |
| Shortcuts | SharedPreferences JSON | scribe.shortcuts.v1 |
| Pinned items | SharedPreferences JSON | scribe.pinned.v1 |
| Floating windows | SharedPreferences JSON | scribe.floating.v1 |
| View mode | SharedPreferences | scribe.viewMode.v1 |
| Show word count | SharedPreferences | scribe.showWordCount.v1 |
| Typewriter mode | SharedPreferences | scribe.typewriterMode.v1 |
| Line spacing | SharedPreferences | scribe.lineSpacing.v1 |
| Editor font size | SharedPreferences | scribe.editorFontSize.v1 |
| Daily goal | SharedPreferences | scribe.dailyGoal.v1 |
| Writing streak | SharedPreferences JSON | scribe.streak.v1 |
| Today words | SharedPreferences | scribe.dailyWords.YYYY-MM-DD |
| History snapshots | SharedPreferences JSON | scribe.history.<noteId> |
| Recovery buffer | SharedPreferences | scribe.recovery.<noteId> |
| World entries (Sheets) | Room DB → world_entries table | — |
| Custom shortcuts | SharedPreferences JSON | scribe.shortcuts.v1 |
