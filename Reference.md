## All the shortcuts

| Where | Keys | Action |
|---|---|---|
| Game | F11 | Open or close the bar |
| Game | Alt+F6 | Add a bookmark |
| Game | Ctrl+F6 | Add a bookmark and record a voice note; again to finish |
| Game | Alt+F9 | Reload the mod |
| Wheel or gamepad | A button you choose | Bookmark, voice note, delete last, bar |
| Editor | Ctrl+S | Save Profile |
| Editor | Ctrl+Enter | Apply Live |
| Editor | Space | Listen |
| Editor | N | Note Here |
| Editor | Del | Delete the note |
| Editor | Ctrl+Z / Ctrl+Y | Undo / Redo |
| Editor | ↑ ↓ | Previous or next note |
| Editor | Esc | Cancel a drag |
| Editor | F5 | Reload the editor (it also refreshes the list of audio devices) |
| Palette | Ctrl + click | Select several recordings of the pack |
| Palette | Right click | Hear a recording, or rename a category |
| Map | Right click on the road | New note |
| Map | Wheel | Zoom |
| Flight speed | Shift + click on − or + | Change by 1 km/h instead of 5 |

The single-key shortcuts (Space, N, Del) and Ctrl+S / Ctrl+Enter do not act while you type in a field or while a window is open.

## Where the files are

Everything you make is in `%LOCALAPPDATA%\PacenoteStudio`. To open it press **Win+R** and paste that line. It is the same for every version, and updates do not touch it.

| Folder or file | Content |
|---|---|
| `profiles` | Your profiles |
| `audio` | My Phrases, the whole-note recordings and the voice notes of the bookmarks |
| `bookmarks.json` | The bookmarks of all stages |
| `voicepacks` | One folder for each Voice Pack |
| `active_profiles.json` | Last profile used in each stage |
| `ui_prefs.json` | Window preferences, badge position and the Ctrl+F6 microphone |
| `lang` | Your own editor languages |
| `buttons.json` | Buttons assigned to your devices |
| `lan_code.txt` | The access code for tablets and phones |
| `edge-profile` | Data of the editor window: AI settings, originals kept by the leveller, layout and other choices made in the editor |

> For a backup, close the game and the editor and copy the whole folder to a safe place. To restore it, put it back.

## Languages

The editor starts in English; Italian is included. Inside the game, bar and messages are in English only.

To add your own language:

1. Open the language menu (**Settings > Window**; in Classic, the flag) > **Open the languages folder**. It is `%LOCALAPPDATA%\PacenoteStudio\lang`.
2. Copy `en.json` into it from `…\Mods\PacenoteStudio\web\lang\en.json` and rename the copy with your language code, for example `fr.json`. Use only letters, numbers, `-` and `_` in the name.
3. Open it with a text editor and translate the text on the **right** of each line. Do not change the keys on the left. Keep what is between braces, like `{n}`, as it is. Only `<b>`, `<br>` and `<code>` work as formatting.
4. At the top, in `_meta`, set `name` (shown in the menu), `code` (two letters) and, if you like, `flag`: a small SVG image written as text.
5. Save as UTF-8 and choose your language in the menu. It shows how much of it is translated; what is missing stays in English. After editing the file again, close and reopen the editor.

Files in that folder survive mod updates. You can share yours: others only have to put it in the same folder.

## The game's words

All 126, with their meaning and file name: [Original words](Original-words).
