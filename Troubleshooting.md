| What happens | Why, and what to do |
|---|---|
| The game disqualifies me while I work on the notes | You stayed still with the car outside Free Practice. Restart the stage and work in **Free Practice** |
| There is no badge in the game and F11 does nothing | The mod is not loaded. Run the setup again and check that `…\ue4ss\Mods\PacenoteStudio\enabled.txt` exists. If only the badge is missing, it may be switched off (**Settings > Window > icon in game**) |
| The Studio disappeared after removing ACR Daily | ACR Daily removed the UE4SS it had installed. Run the Studio setup again |
| F11 works but the editor does not open | Look for it in the Windows taskbar or with **Alt+Tab**. If it is not there, open `http://127.0.0.1:47841` in Edge with the game running |
| The editor says OFFLINE | The game is closed, or the mod has not finished starting. Enter a stage and wait a few seconds |
| "Communication error with the local server" | The game has been closed or has crashed. Start it again. Unsaved changes may be lost |
| The map is empty | Enter the stage properly, up to the start line. If it stays empty, press **F5** in the editor, then **Alt+F9** in the game |
| I am stuck in the free camera | **BACK TO CAR** in the F11 bar, or **Back to Car** under the map |
| I changed a note but hear the old one | Press **Apply Live**. Then check that the block is not crossed out |
| A block is crossed out with 🔇 | It cannot be heard in the voice mode you are using. Change mode, or replace the block |
| I do not hear my recordings | Check, in this order: voice mode (not Game Voice), active pack, volume, audio output. Then try ▶ on the single recording |
| I hear the wrong recording in a corner | Notes were added or removed and not applied. **Apply Live** with the car standing still |
| In 100% Custom nobody speaks | There is no pack, or the pack does not have those words. The list shows "silent blocks" |
| On a new stage the co-driver speaks again although I use 100% Custom | Normal from 0.52: a stage without a profile starts in Game Voice. Choose the mode and save a profile for that stage |
| There is no countdown | Normal in 100% Custom. Use Hybrid if you want it |
| The calls are late | If all of them are, choose Early. If only one, move that note back by 20–30 metres |
| My voice is distorted | Lower the volume to 100% or less, and the level to −16 dB |
| The microphone does not work | Choose the right one in the menu. In Windows: Settings > Privacy > Microphone, allow desktop apps and Edge. From a tablet, recording is not possible |
| The Ctrl+F6 voice note is empty or gives an error | Open **Bookmarks**, choose the microphone at the bottom and press **Test**. If you hear yourself, it is the right one. The bookmark stays in place in any case |
| The wheel button does nothing | Open the buttons window again and check the assignment. If the device is "not connected", plug it back in: it is searched every 5 seconds. If Windows sees it as a keyboard, make it send Alt+F6 or Ctrl+F6 |
| The AI test fails | Local: is the server running? OpenAI: is the key correct? ElevenLabs: have you entered both key and Voice ID? |
| The notes I imported are in the wrong place | The file belongs to another stage, variant or direction. **Ctrl+Z**, then **Apply Live** |
| The editor does not stay above the game | Set the game to Borderless or windowed |
| The tablet cannot connect | Same Wi-Fi? Firewall allowed? Is the network set as private in Windows? Did you use the whole address, with its code? |
| Windows says "Windows protected your PC" | The setup is not signed. **More info** > **Run anyway**, only if you downloaded it from this project's [Releases](https://github.com/Cruz75/acr-pacenote-studio/releases) |
| The game closes by itself | Remove the mod and try again to find out whether it is the cause. Then report it, as below |

## Asking for help

Open an [issue](https://github.com/Cruz75/acr-pacenote-studio/issues) with:

- what you were doing, in which stage and in which voice mode;
- the version (bottom right of the editor, **About**);
- a screenshot;
- the file `acr\Binaries\Win64\ue4ss\UE4SS.log`, copied **before restarting the game**: at every start it is written again from zero.
