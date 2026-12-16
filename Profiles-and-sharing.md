## How profiles work

- A profile belongs to **one stage**. A profile called "Dry" in one stage has nothing to do with "Dry" in another.
- It contains the notes, the voice mode, the name of the pack, the call timing (Early/Normal/Late), the volume and the audio output. Bookmarks are separate: they belong to the stage. The recordings are not inside: they stay in the packs and in My Phrases.
- The last profile used in a stage is loaded by itself when you go back there.
- A stage with no profile starts with the original notes, **Game Voice** and **Normal** timing (from 0.52).
- For the names use letters, numbers, `_` and `-`. Other characters become `_`.

Where to find the commands: in the new layouts, the **⋯** menu next to the profile (**+ Profile**, Import, Export, Delete); in Classic, the buttons of the top bar. Choosing another profile from the menu loads it into the game at once. **Original (Stock)** is the game's and cannot be deleted or overwritten.

## Applying and saving

| | The game uses it now | Found again next time |
|---|---|---|
| You change something and do nothing else | no | no |
| **Apply Live** (Ctrl+Enter) | yes | no |
| **Save Profile** (Ctrl+S) | yes | yes |
| Choosing a profile from the menu | yes | — |

Apply with the car standing still, ideally at the start: the co-driver starts reading again from the new list, and during a run some calls may be skipped.

> If you change profile with unsaved changes, the editor asks you first. **If you leave the stage or close the game, they are lost without any warning.** As long as **Save Profile** is lit up (a yellow dot in Classic), you have not saved.
>
> If you are on **Stock**, Save Profile asks for a name, because Stock cannot be overwritten.

**Undo** (Ctrl+Z) and **Redo** (Ctrl+Y) work on the notes only, 60 steps, and start from zero when you change stage. They do not bring back deleted profiles, bookmarks, phrases or packs.

## Sharing notes with other players

**Export** creates a `.json` file in your Downloads folder, with the notes of the current stage, the voice mode, the name of the pack and the call timing. It does not contain recordings or bookmarks. If the notes use your pack, send its `.zip` too ([Voice Packs](Voice-Packs)). Phrases of My Phrases cannot be exported from here: put them in a pack instead.

To use a file you received:

1. Open **the same stage** in the game, same variant and same direction.
2. If there is a Voice Pack, import its `.zip` first.
3. **Import** and choose the `.json` file. The notes are applied at once.
4. **+ Profile** and give it a name, to keep them.

> If the file belongs to another stage, the editor tells you and asks whether to import it anyway: say no, or the notes end up in the wrong places. If it has already happened, **Ctrl+Z** brings back the previous notes; then **Apply Live**.

## Using a tablet or phone

In **Settings > Devices** (in Classic, the 📱 button) the editor shows the address to type in the browser of the tablet, and copies it. The tablet must be on the same Wi-Fi as the PC. The **Tablet** layout has large buttons for fingers: see [Editor layouts](Editor-layouts#tablet).

- The address contains an **access code**: only who has it can get in. Give it only to people you want to let in. To change it, delete `%LOCALAPPDATA%\PacenoteStudio\lan_code.txt` and restart the game.
- Windows Firewall must allow the connection, on private networks only (see [Installation](Installation#the-firewall-question)).
- The sound comes out of the PC, not of the tablet.
- You cannot record with the microphone of the tablet: browsers forbid it on this type of connection.
