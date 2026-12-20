# Redline Ridge

![Redline Ridge start screen with a motocross rider](screenshots/cover.jpg)

A side-scrolling motocross game for PC. Ride through **10 tracks and 89 zones**, from alpine ramps to a moonlit freight yard. Clear the gaps, time your landings and race your best run.

[**Download PC game · 12.82 MB**](https://github.com/faisal3233/Redline-Ridge/releases/download/v1.0/RedlineRidge_V13_PC.zip) · [**Download Unity project · 12.47 MB**](https://github.com/faisal3233/Redline-Ridge/releases/download/v1.0/RedlineRidge_V13_Unity_6000.5.2f1.zip) · [**Gameplay video (MP4)**](RedlineRidge_Gameplay.mp4)

## First ride

1. Download the PC game and extract the ZIP.
2. Open `index.html` in Chrome or Edge. The game runs offline with a keyboard.
3. Press **Enter**, hold **W** and tap **Space** at the cyan stripe. Press **C** to retry a missed jump from the current checkpoint.

All tracks are available from the start. Your best scores stay in the same browser profile when local storage is available. Keep the game in the same folder to preserve progress.

## Pick your line

| Foothills | Neon Storm |
| --- | --- |
| ![Bike rotating above an alpine ramp](screenshots/foothills.jpg) | ![Night ride through the city](screenshots/neon-storm.jpg) |
| Practice a backflip. The bike levels out before landing. | Clear the first barrier, ride low under the arch, then jump again. |
| **Sky Freight** | **Lava Ridge** |
| ![Spring jump in a moonlit cargo yard](screenshots/sky-freight.jpg) | ![Ride toward the exit in the volcanic canyon](screenshots/lava-ridge.jpg) |
| Take the purple spring or brake on landing to reach the lower container. | Hold the boost through Shutter Sprint to beat the closing gate. |

## Keyboard controls

| Keys | Action |
| --- | --- |
| W / ↑ | Accelerate |
| S / ↓ | Brake or shorten a jump |
| A / D or ← / → | Lift a wheel or rotate in the air |
| Space | Jump or trigger the second jump in Air Dash |
| Shift | Boost where available |
| C / R | Retry checkpoint / restart track |
| Esc or P | Pause or resume |
| L | Choose a level from the home, pause or results screen |
| G | Toggle your session ghost after a qualifying finish |
| M / N | Toggle effects / music |
| F / Q | Show FPS / switch browser resolution |

## Air Dash on Frost Peaks

![Airborne over the lower route in Frost Peaks](screenshots/frost-peaks.jpg)

Tap Space a second time in mid-air to skip the middle container, or land on it and jump again from the cyan stripe.

## Track progress

![All ten mission cards on a fresh save](screenshots/missions.jpg)

Finish a track to earn one star. Average 1,300 points per zone for two stars or 2,200 for three. Rings, clean landings and chained tricks raise your score. Finish in under three minutes to race a ghost of your best run during the current session.

## Open the Unity project

The Unity download contains the editable C# project for **Unity 6.5 (6000.5.2f1)**.

1. Extract the Unity ZIP. In Unity Hub, choose **Add project from disk** and select the `RedlineRidge` folder containing `Assets`, `Packages` and `ProjectSettings`.
2. Open `Assets/Scenes/Ridge.unity`, press **Play** and click the Game view.
3. Explore `Assets/Scripts/RidgeGame.cs` for bike physics, mission layouts, checkpoints and scoring.

The browser game and Unity project keep separate saves.

---

Gameplay footage was captured from the browser build using simulated keyboard inputs.

**Faisal Hussain** · [GitHub](https://github.com/faisal3233)
