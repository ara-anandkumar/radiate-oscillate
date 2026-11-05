# Radiate/Oscillate

An interactive audiovisual piece built in TouchDesigner. A webcam tracks both hands in real time, and your gestures drive the visuals and sound: the left hand picks what you see and hear, and the right hand changes how intense it feels.

*Independent project, November 2026.*

## How you play it

| Hand | Gesture | What it controls |
| --- | --- | --- |
| Left (`h1`) | Rotate a pinch (thumb and index finger) | Switches between two visual scenes (`star` ↔ `asterisk`), their color ramps and text overlays, and crossfades between two synth tracks |
| Right (`h2`) | Open or close a pinch (thumb-to-index distance) | Scales the visuals and sweeps a filter cutoff on the audio, so the piece grows and opens up as your hand spreads |

## How it works

```
Webcam ─► MediaPipe hand tracking ─► landmark parsing & gesture channels
                                          │
               ┌──────────────────────────┴─────────────────────────┐
     h1 pinch rotation                                   h2 pinch distance
               │                                                     │
   Switch TOPs (video, ramp, text)                     Transform TOP (scale)
   Cross CHOP (synth ↔ heaven_synth)                   Audio Filter CHOP (cutoff)
               │                                                     │
               └────────► composite, displace & layout ◄─────────────┘
                                          │
                          Window / Movie File Out + Audio Device Out
```

- **Hand tracking**: the MediaPipe component outputs 21 landmarks per hand. The `hand_tracking` network turns them into joint, helper and gesture channels such as `pinch_midpoint:rotation` and `pinch_midpoint:distance`.
- **Velocity and presence**: a per-hand `velocity` network takes slopes of the landmark positions, then filters and limits them. It also reports whether each hand is active, so motion reads smoothly and a hand dropping out of frame doesn't make the output jump.
- **Signal conditioning**: `clamp_math` (Math, Limit and Lag CHOPs) clamps and smooths the gesture values into usable ranges before they drive parameters.
- **Mapping**: Python expressions in the parameters bind gesture channels straight to operators. For example, the audio filter cutoff is `op('null3')['h2:pinch_midpoint:distance'] + 2.5`.
- **Interface overlay**: an `interface` network draws the tracked hand skeleton and gesture readouts over the camera feed.

## Running it

1. Install [TouchDesigner](https://derivative.ca/download) (macOS or Windows).
2. Download the [MediaPipe TouchDesigner plugin](https://github.com/torinmb/mediapipe-touchdesigner/releases). Put its `toxes/` folder (including `MediaPipe.tox` and `hand_tracking.tox`) next to `hand_tracking.toe`.
3. Add your own media under `media/` with these names, or point the Movie File In and Audio File In operators at other files:
   - `media/star.mp4`, `media/asterisk.mp4` (visual scenes)
   - `media/synth.mp3`, `media/heaven_synth.mp3` (audio layers)
4. Open `hand_tracking.toe`, allow camera access, and raise your hands in front of the webcam.

> The audio and video clips used in the original piece were made by other artists. They aren't included in this repository.

## Built with

TouchDesigner · MediaPipe (via [torinmb/mediapipe-touchdesigner](https://github.com/torinmb/mediapipe-touchdesigner)) · Python expressions

## Author

**Aradhana Anandkumar**, B.S. Data Science, San José State University
