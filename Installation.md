## What you need

- Windows 10 or 11.
- Assetto Corsa Rally on Steam, up to date.
- Nothing else. The setup adds **UE4SS**, the component that loads mods, only if the game does not have it. **ACR Daily** is not needed; if you use it, the two live together.
- Microsoft Edge, already in Windows: the editor opens in an Edge window. Without Edge it opens in your default browser.
- A microphone, only if you want to record your voice.

## Install

1. Close the game.
2. Download `ACRPacenoteStudio-Setup.exe` from [Releases](https://github.com/Cruz75/acr-pacenote-studio/releases).
3. Run it and press **Install**. It finds the game by itself.
4. Start the game and enter a special stage. A small badge **PS 0.53** appears in a corner: the mod is alive.
5. Press **F11**, then **OPEN EDITOR**.

The setup is **not signed**, so Windows may show "Windows protected your PC". Press **More info**, then **Run anyway**, but only if you downloaded it from this project's Releases page. `SHA256SUMS.txt`, in the same release, lets you check the files.

### With the zip instead

Only if the game already has the folder `acr\Binaries\Win64\ue4ss\Mods`:

1. Close the game.
2. Right-click the zip, **Properties**, tick **Unblock** if it is there.
3. Extract it and copy the whole `PacenoteStudio` folder into `Mods`. The result must be `…\ue4ss\Mods\PacenoteStudio\enabled.txt`.

## Updating from an older version

Run the new setup as for a first installation, **without uninstalling**. It removes the old version from the game, and at the first start you find your profiles, recordings, Voice Packs, bookmarks and settings again. Close the editor window too, if it is open.

Your data is in `%LOCALAPPDATA%\PacenoteStudio`, the same for every version. Up to 0.43.0 every version had its own folder (`ACRPacenoteStudioV042` and the like): those are copied, not emptied. Once you have checked that everything is there, you can delete them.

With the zip: delete the old `ACRPacenoteStudio…` folder from `Mods` yourself and, if present, its line in `Mods\mods.txt`.

### How you hear about new versions

At most once a day the editor asks GitHub for the list of releases. If there is a newer one, a line appears in the bar at the bottom, with the link to the release page. It downloads nothing by itself. To turn the check off: **About** (bottom right of the editor) > **Check for new versions**.

![The About panel](images/about_panel.png)

## The firewall question

The first time, Windows may ask whether to allow network access. It is needed only to open the editor from a tablet or a phone. If you only use the PC, refuse: everything keeps working. If you allow it, do it only on private networks you trust.

Other devices get in only with the address given by the 📱 button of the editor, which contains an access code: give it only to people you want to let in. To change the code, delete `%LOCALAPPDATA%\PacenoteStudio\lan_code.txt` and restart the game.

## Uninstall

Close the game. Windows Settings > **Apps** > "ACR Pacenote Studio" > **Uninstall**. UE4SS is removed only if the setup added it and no other mod uses it.

With the zip: delete `PacenoteStudio` from `Mods`.

Profiles, recordings and packs stay in `%LOCALAPPDATA%\PacenoteStudio`. Delete that folder too only if you want to remove everything you made.

## If the Studio disappears

If it no longer appears after you removed ACR Daily, or switched off its real cars, ACR Daily has removed the UE4SS it had installed. Run the Studio setup again.
