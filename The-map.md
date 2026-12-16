The map is the fastest way to find and move notes. It shows the road from above, with one dot for each note.

> The pictures on this page come from the **Classic** layout. In the other layouts the same controls have the same names: the view buttons are icons on the map, **Call timing** is an icon too, and the recce controls are in the bar under the map. See [Editor layouts](Editor-layouts).

## What you see

![The whole stage](images/map_fit.png)

- **START** (green label): the beginning of the stage.
- **Dots**: the notes. The coloured stretch after a dot is the length of the corner.
- **AUTO** with an arrow: your car. **CAM**: the free camera, when it is on.
- **Grey numbers** along the road: the distance in metres.
- **Yellow labels with a star**: bookmarks, with the beginning of the comment. 🎙 means there is a voice note.

The metres are counted along the complete road, so a shortened or reversed stage does not necessarily start at 0. It is not a mistake.

**Colours.** Green: grade 6 or flat. Yellow: 5 and 4. Orange: 3 and 2. Red: grade 1 and hairpins. Pink: your audio. Light blue: distances, and the stretch where the call is spoken. Crests and similar features are purple. When a note has several blocks, the dot takes the colour of the most serious one: "Left 4 + Brake" is red because of the braking.

## Mouse on the map

| Action | Result |
|---|---|
| Wheel | Zoom in and out around the pointer |
| Drag an empty area | Move the map. This turns off Follow Live |
| Click a dot | Selects the note and flies the camera there |
| Click the road | Flies the camera to that point. The car stays where it is |
| Right-click the road | Creates a new empty note there |
| Drag a dot | Moves the note along the road |
| Click a star | Opens the bookmarks panel on that bookmark |
| Right-click a star | Deletes the bookmark |
| Drag the white handle | Changes the length of the corner |

![Pointer on the road](images/map_hover.png)

## A selected note

![A selected note on the map](images/map_anatomy.png)

| # | On screen | What it is |
|---|---|---|
| 1 | CALL 8381m | Where, according to the estimate, the voice starts. It also shows how many metres before the corner and how long the sentence lasts |
| 2 | Light blue line | Solid while the co-driver is speaking, dashed from the end of the sentence to the corner. The dashed part is your time to react |
| 3 | Dot | Start of the corner: the position of the note. Drag it to move the note |
| 4 | White handle | End of the corner. Drag it to make the corner longer or shorter, from 10 to 400 metres |

To move a note: zoom in until the dots are well separated, drag the dot along the road (it always stays on the road), release, then **Apply Live**. If you moved one by mistake, **Ctrl+Z**. For fine adjustments use the buttons in the [composer](Changing-a-note).

## View buttons

![View buttons in Classic](images/map_topleft.png)

| # | On screen | What it does |
|---|---|---|
| 1 | Fit Stage | Shows the whole stage |
| 2 | Follow Live | Keeps the map centred on the car, or on the camera when it is free. It switches off if you drag the map |
| 3 | Call X-Ray | Shows the speaking zone of **every** note, not just the selected one |
| 4–5 | Call Timing | The speed at which you expect to arrive, from 40 to 180 km/h. Used for the estimate and, with Early and Late, to work out how many metres to move the calls |
| 6 | Early | The co-driver speaks about 1.2 seconds earlier than usual, on the whole stage |
| 7 | Normal | The co-driver speaks when the game decides: about 3 seconds before the corner, according to the estimate |
| 8 | Late | The co-driver speaks about 1 second later than usual |
| 9 | Bookmarks | Opens and closes the [bookmarks panel](In-the-game#bookmarks) |

![Call X-Ray](images/map_xray.png)

## Call timing: Early, Normal, Late

Early and Late really change when you hear the calls, in every voice mode. Next to the buttons you read by how many metres: at 100 km/h, 33 m earlier or 28 m later. The choice reaches the game at once.

- The shift in metres is the same for the whole stage, so set the speed you usually drive at. Where you go slower the advance in seconds is longer, where you go faster it is shorter.
- The positions you see in the editor do not change: only the calls in the game move.
- With **Normal** the speed changes only the estimate and the "notes too close" warnings.
- Calls just after the start cannot be moved back beyond the line.
- It is saved with the profile. A stage with no profile always starts with Normal (from 0.52).

| Early | Normal | Late |
|---|---|---|
| ![Early](images/timing_early.png) | ![Normal](images/timing_normal.png) | ![Late](images/timing_late.png) |

The same note at 100 km/h: the estimated call starts 117 m, 83 m and 56 m before the corner. The estimate is never shorter than 25 m or longer than 260 m.

## When two notes are too close

If the co-driver is still reading one note when the next should begin, the second one arrives late. The editor looks for these cases with the same estimate and marks them in red on the map and with ⚠ in the list.

![Notes too close in the list](images/list_overlap.png)

Do not aim for zero. The game's original notes also trigger this warning: in one test stage there are 34 at 100 km/h and 102 at 160 km/h. Treat it as a hint of where to look; what matters is whether the calls sound right when you drive.

## Looking at the road without driving (recce)

The bar under the map drives the free camera in the game. Keep the game visible next to the editor and you can inspect every corner calmly. The car must be standing still, so do it in **Free Practice**: in the other modes the game disqualifies you.

![The recce controls](images/map_dock.png)

| # | On screen | What it does |
|---|---|---|
| 1–4 | -50m -10m +10m +50m | Move the camera along the road |
| 5 | ▶ Continuous Flight | The camera advances by itself at the speed on the right. The button becomes ⏸ Pause Flight |
| 6 | 55 | Ready-made speeds: 30, 55, 85 and 120 km/h |
| 7–9 | − 55 + | Exact speed, 5 to 250 km/h. The buttons change it by 5; with Shift held down, by 1. You can also type the number |
| 10 | Hood | Camera at about 2 m: what you see from the car |
| 11 | Roof | Camera at about 3 m: you see a little further |
| 12 | 3D Drone | Camera at about 22 m: you understand the shape of the corner |
| 13 | Back to Car | Ends the free camera. Do this before driving. Also in the [F11 bar](In-the-game#the-f11-bar) |
| 14 | + Note Here | Creates a new note where the camera is, or where the car is if the camera is off (key **N**) |

![Recce in progress](images/map_recce.png)

- While the camera is free, **calls are not read live**. To hear a note use Listen.
- The camera cannot leave the stage: it stops at the start and at the finish.
- A step button or a click on the map during a flight stops the flight. The same happens at the end of the stage.

> **Example: checking a whole stage.** Choose 3D Drone and 85 km/h, switch on Follow Live and start the flight. When a corner deserves attention, pause, switch to Hood to see it as a driver would, and correct the note. Then go on.
