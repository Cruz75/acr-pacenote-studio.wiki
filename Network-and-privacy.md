What the Studio connects to, and what it never does.

## On your PC

The mod inside the game runs a small local server on port **47841**. The editor window talks to it at `http://127.0.0.1:47841`. This traffic does not leave your PC.

The server only answers requests that come from the editor itself: other websites open in your browser cannot send it commands.

## Tablets and phones (optional)

To use the editor from a tablet or phone, the server also accepts connections from your local network, but **only with the access code** contained in the address given by the editor (**Settings > Devices**, or 📱 in Classic). See [Profiles and sharing](Profiles-and-sharing#using-a-tablet-or-phone).

- The first time, Windows may ask whether to allow network access. If you only use the PC, refuse: everything keeps working.
- If you allow it, do it only on private networks you trust.
- To change the code, delete `%LOCALAPPDATA%\PacenoteStudio\lan_code.txt` and restart the game.

## Internet

The Studio goes on the internet in two cases only:

| What | When | What is sent | How to turn it off |
|---|---|---|---|
| **Check for new versions** | At most once a day, a few seconds after the editor opens | A plain request to the public GitHub API for the list of releases of this project. No data of yours, no identifier, no cookies. GitHub sees your IP address, as with any website | **About** (bottom right of the editor) > untick **Check for new versions** |
| **AI voices** | Only if you set up a cloud service and press a generate button | The text you want spoken and your API key, to the service you chose (ElevenLabs, OpenAI or compatible) | Do not set it up, or use a local server on your PC |

If GitHub does not answer (no internet, too many requests), nothing happens: no error, and it tries again at the next opening. The check only shows a line with a link: it **never downloads or installs anything by itself**.

The links in the **About** panel (wiki, issues, releases, Ko-fi) open in your browser only when you click them.

## What it never does

- No telemetry, statistics or crash reports are sent anywhere.
- Your notes, recordings, Voice Packs and bookmarks stay in `%LOCALAPPDATA%\PacenoteStudio` until you export and send them yourself.
- The game's files are not modified.

## Your keys

AI keys are stored on your PC **without encryption**, inside the editor's data (`%LOCALAPPDATA%\PacenoteStudio\edge-profile`). Do not share that folder with others.
