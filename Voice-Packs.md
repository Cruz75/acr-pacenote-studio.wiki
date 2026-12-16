A Voice Pack is a co-driver made by you: a collection of recordings with a name, which you can use on every stage and give to others. The mod contains no Voice Pack: you make your own.

## Phrases or pack?

| | My Phrases | Voice Pack |
|---|---|---|
| Good for | a few personal remarks | a complete voice, or several voices |
| How many | one drawer | as many packs as you want, one active at a time |
| Categories | no | yes |
| Sharing | not directly | a single `.zip` file |
| Can read the game's original notes | no | yes, in 100% Custom, if the names match |

If the same name exists in both places, the one in the active pack is used.

## The Voice Pack Studio

Open it with **Voice Packs** (in the new layouts: **Settings > Voice**; in Classic, 📦 in the top bar). Close it with **✕ Close**.

![The Voice Pack Studio](images/vp_clean.png)

![The controls at the top](images/vp_controls.png)

### Managing packs

| # | On screen | What it does |
|---|---|---|
| 1 | VOICE PACK | The pack you are working on in this window |
| 2 | New pack name… | Name of the pack to create |
| 3 | + Create Pack | Creates an empty pack with that name |
| 4 | Export .zip | Creates `name_VoicePack.zip`, ready to be shared |
| 5 | Import .zip | Installs a pack you received. It asks for the name to use and makes the pack active |
| 6 | Folder | Opens the folder with the audio files in Windows Explorer |
| 7 | 🗑 | Deletes the pack and all its files, after a confirmation. It is permanent |
| 8 | AI Settings | The window described in [Artificial voices](My-Phrases#artificial-voices-ai) |

### Importing many files

| # | On screen | What it does |
|---|---|---|
| 9 | Bulk import | Drag files or whole folders here |
| 10 | Import Files (many) | Choose several files together |
| 11 | Import Folder | Everything inside the folder is imported, subfolders included |
| 12 | Keep original audio | On: the files are not trimmed or filtered. Off: the three options of My Phrases are applied. The volume is evened out in both cases if "On new audio" is on |
| 13 | Recognise game token names | On: a file named like a word of the game (`Left4`, `SX_4`, `Left 4`) takes its place. The others are added under their own name |
| 14 | DEFAULT CATEGORY | The category for files that are not in a subfolder |

### Volume, list and single recordings

| # | On screen | What it does |
|---|---|---|
| 15–18 | VOICE LEVEL | Level, on new audio, level the whole pack, originals. See [Evening out the volume](My-Phrases#evening-out-the-volume) |
| 19 | IN THE PACK | How many recordings there are |
| 20 | Search the pack… | Filters the list |
| 21 | All categories | Shows one category only |
| 22 | Show game calls without audio | Adds to the list the game's words you have not recorded yet. Needed only for a complete pack |
| 23 | New token… | Name of a single new recording, for example "Right 3 at the post" |
| 24 | Category | Its category |
| 25–27 | ● REC · File · AI | Three ways of creating that recording: microphone, file, synthetic voice reading the name |

### The rows

![A row of the pack](images/vp_row.png)

| # | On screen | What it does |
|---|---|---|
| 1 | Name | The name shown in the palette |
| 2 | Category | Type to change it. If the category does not exist, it is created |
| 3 | Left_3_dont_cut | The file name. It cannot be changed here |
| 4 | ▶ | Hear the recording |
| 5 | 🎚 | Even out this one only |
| 6 | 📂 | Replace it with a file |
| 7 | ● REC | Replace it with a new recording |
| 8 | ✨ AI | Replace it with a synthetic voice |
| 9 | ✕ | Remove it from the pack, after a confirmation |

## From a folder of files to a pack

The fastest way if you already have audio files. Accepted formats: WAV, MP3, OGG, M4A, FLAC, WEBM, AAC and OPUS, up to about 24 MB each.

1. Prepare a folder with subfolders. Each subfolder becomes a category.
2. Create a pack with **+ Create Pack**, or choose an existing one at the top. The files go into the pack shown there.
3. Drag the folder onto the dashed box and wait for the progress bar to finish.
4. If the volumes differ, press **Level the whole pack**.

Example:

```
MyVoice\Corners\Right 3 at the pole.mp3   -> category "Corners"
MyVoice\Dangers\Watch the drop.wav        -> category "Dangers"
MyVoice\Left4.wav                         -> recognised as the game's word "Left 4"
```

![Importing a folder](images/vp_drop.png)

> Files with the same name replace each other **without warning**, even if they are in different subfolders. Give each file its own name.

## A complete pack

With a recording for each of the game's words, your voice can read **any** stage in 100% Custom, without changing the notes.

![Words still missing](images/vp_missing.png)

- With **Show game calls without audio** on, the bar counts the words covered, out of 126, and lists the missing ones.
- You do not need all 126. Start with corners and distances: they are most of what you hear.
- **Generate Missing (AI)** creates them all with the synthetic voice. The AI reads the label literally ("Left 4", "Pause 0.5s"), so the result is often poor. For the game's words it is better to record them.
- To give a recording to a word with a file, name the file like the word: the names are in [Original words](Original-words).

## If a pack is missing

![A profile that needs a missing pack](images/banner.png)

It happens when you receive notes made with someone else's pack. A yellow line says so, with a purple **Import Voice Pack (.zip)** button at its right end. Ask them for the `.zip`, or close the message with ✕ and choose another pack.
