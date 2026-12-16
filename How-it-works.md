This page assumes you know nothing about rallying, pacenotes or mods.

## What a rally is

In a rally you drive alone against the clock on a closed road, called a **special stage**. There are no laps: you go from a start to a finish, and you often cannot see what is behind the next corner or crest.

Next to the driver sits the **co-driver**, who reads aloud a description of the road just before you get there. That description is a list of **pacenotes**. A good pacenote lets you arrive at a blind corner already knowing how tight it is.

## How to read a pacenote

A pacenote is a short sentence of standard words: *"Left 4, over crest, don't cut, 80"*.

| Word | What it tells you |
|---|---|
| Left 4 | A corner to the left, grade 4: fast, but not flat out |
| Over crest | The corner is on top of a rise: you will not see it coming |
| Don't cut | Stay off the inside: there is something there (a rock, a ditch, a log) |
| 80 | About 80 metres to the next event |

The number is the **grade**. In this game it goes from 6 to 1: **6 is the fastest** corner, **1 the slowest**. Tighter still are square corners and hairpins. All the words of the game are in [Original words](Original-words).

## What the mod does

The game has its own co-driver with ready-made notes. They are good, but they may be late for your driving, miss a danger you always hit, or use a word you would not choose. With Pacenote Studio you can:

- remove, change, move or add the calls of the game's co-driver;
- make a call earlier, so you have more time to react;
- record your own voice and have it played at the right moment;
- build a complete set of recordings (a [Voice Pack](Voice-Packs)) and switch the game's co-driver off;
- keep several versions of the notes for the same stage, for example one for dry and one for rain;
- share your notes and voices with other players.

## What it does not do

- It does not change the road, the car, the physics or your times.
- It does not write finished notes for you: [Auto Notes](Auto-Notes) are a draft to check.
- It contains no recorded voice. You bring your own.
- It does not modify the game's files. Your notes are swapped in while the game runs; without the mod, the game is exactly as before.

## How the pieces fit together

- **The game** runs the stage and plays the original co-driver.
- **The mod** lives inside the game: it swaps the notes and plays your audio.
- **The editor** is a separate window (Edge) where you change the notes. It talks to the mod.
- **Your data** (profiles, phrases, Voice Packs) is in `%LOCALAPPDATA%\PacenoteStudio`.

So **the editor works only while the game is running**. To edit a stage, that stage must be open in the game.

## The life of a call

Each note is pinned to a point of the road, measured in metres: its **distance**. The game does not wait until you reach that point: it starts speaking earlier, so that you have heard the whole sentence before the corner. How much earlier is decided by the game, not by the mod.

So when a call is late for you, the cure is to **move the note back** to a lower number of metres. If they are all late, **Early** moves them all together (see [The map](The-map#call-timing-early-normal-late)).

## Words used in this wiki

| Word | Meaning |
|---|---|
| Stage (PS) | The road you are driving. Its notes belong to it alone. PS is the name the badge and the editor use for the mod and for a stage |
| Note | One sentence of the co-driver, pinned to a point of the road |
| Block or token | One word or short phrase inside a note: "Left 4" is a block, "Over crest" another |
| Original blocks | The 126 words the game's co-driver can say |
| Phrase | A recording of yours, in [My Phrases](My-Phrases), available everywhere |
| Voice Pack | A named collection of recordings: your own co-driver |
| Profile | A saved version of the notes of one stage |
| Stock | The notes as the game ships them. Stock can never be overwritten |
| Distance | The position of a note along the road, in metres |
| Recce | Reconnaissance: looking at the road calmly, with a free camera, before driving it |
