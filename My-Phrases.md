My Phrases is your personal drawer of recordings. They are available in every stage and with every pack. Open it from the 🎙 **My Phrases** group of the palette.

![The My Phrases panel](images/phrases.png)

| # | On screen | What it does |
|---|---|---|
| 1 | Phrase name | Write the name **before** recording. Accents and symbols are converted; the limit is 72 characters |
| 2 | ● REC | Starts recording. It becomes ■ STOP; click again to finish and save |
| 3 | Import | Adds an audio file you already have |
| 4 | Microphone | Which microphone to use. Windows may ask for permission the first time |
| 5 | Level meter | Moves while you speak. If it stays still, the microphone is the wrong one |
| 6 | Ready | State: ready, recording, saved |
| 7 | Auto-trim | Removes the silence before and after the words. Leave it on |
| 8 | Normalize | Brings the loudest point of the recording to a standard value |
| 9 | Rally intercom filter | Makes the voice sound as if it came from a helmet intercom, with a faint hiss. A matter of taste |
| 10 | VOICE LEVEL | Evens out the volume. See below |
| 11 | Text to speak | Text for the synthetic voice |
| 12 | Generate & Save | Creates the audio from the text. See [Artificial voices](#artificial-voices-ai) |
| 13 | ▶ | Hear the phrase |
| 14 | 🎚 | Evens out this phrase only |
| 15 | + Insert | Adds the phrase to the selected note |
| 16 | 🗑 | Deletes the phrase, after a confirmation. Notes that use it stay silent at that point |

## Recording a phrase

1. Switch to **Hybrid** or **100% Custom**. In Game Voice recordings are locked.
2. Open **My Phrases** and write a name.
3. Press **● REC**, speak, then **■ STOP**.
4. Listen with **▶**. If you do not like it, record again with the same name: the new one replaces the old one.
5. Select a note and press **+ Insert**.

> The same name overwrites the old recording **without asking**.
>
> The three options (trim, normalise, filter) act when the recording is made. Changing them later does not affect phrases already saved. They also apply to recordings and AI voices made for a Voice Pack.

Speak as you would in the car: short, clear words, no "ehm". Keep the microphone at the same distance for all the phrases.

Whole-note recordings also appear here, with names such as `Nota_7542m_…`.

## Evening out the volume

Recordings made at different times have different volumes. The leveller makes them all equally loud.

The **VOICE LEVEL** slider goes from −28 to −10 dB. Closer to −10 is louder. The starting value, −14, suits most cases. The same controls are in the [Voice Pack Studio](Voice-Packs).

| Control | What it does |
|---|---|
| On new audio | Evens out each new recording, import or AI voice automatically. On from the start |
| Level all / Level the whole pack | Evens out everything that already exists, after a confirmation |
| 🎚 | Evens out a single recording |
| ↺ Originals | Puts back the recordings as they were before |

- It measures only the parts where you speak, not the silence.
- You can change the level as many times as you like: it always starts again from the original, so quality does not get worse.
- The originals are kept on your PC, inside the editor's data. If you replace the file by hand, the old original is no longer valid.
- Voice Packs imported from a `.zip` are not levelled automatically: whoever made them has already chosen the volume. You can still do it yourself.

## Artificial voices (AI)

If you do not want to use your voice, a speech service can read the text you write. This part is **optional** and needs a service of yours: the mod does not include one. The AI **only reads your text**; it does not decide what to write in the notes.

Open the settings with **AI / API Settings** (in the new layouts also from **Settings > Voice**).

![The AI settings](images/ai_modal.png)

| # | On screen | What it does |
|---|---|---|
| 1 | Provider | Local server on your PC, ElevenLabs, or OpenAI and compatible services |
| 2 | Voice ID / Voice name | The name or code of the voice to use |
| 3 | Endpoint URL | Address of the service. Each provider remembers its own. With ElevenLabs it is switched off, because it is not needed |
| 4 | API Key (cloud only) | The personal key the service gives you. Do not share it |
| 5 | Test text | The sentence used for the test |
| 6 | Test voice | Generates the sentence and plays it, on the default Windows audio device |

The settings are saved by themselves.

| Service | What to enter |
|---|---|
| **Local server** (Chatterbox, AllTalk, F5-TTS, XTTS) | The address of your server. The default is `http://127.0.0.1:8000/v1/audio/speech`. No key. Free, but you install and start the server yourself |
| **ElevenLabs** | Your key and the **Voice ID** copied from their site. Both are required |
| **OpenAI** | Your key. The right address appears by itself. Voice: for example `onyx`, which is also used if you leave it empty |

> The key is stored on your PC **without encryption**. Cloud services cost money and receive the text you write.
>
> Use only your own voice, synthetic voices, or the voice of someone who has agreed.
