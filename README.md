# Spectral

*An instrument for the recently departed.*

<img width="1672" height="941" alt="Ghostly Hands, Midnight Duet" src="https://github.com/user-attachments/assets/a727cf06-91b3-47e5-83e6-adc49396482f" />

**[Play Spectral](https://alanjacob387.github.io/spectral/)** · **[Devpost](https://devpost.com/software/spectral-7vgxre)**

Death is hard on musicians. Piano keys won’t budge. Guitar picks fall straight through your fingers. Even a theremin needs a body that can disturb an electric field. Spectral gives the recently departed a way back onstage: a browser instrument you play with hand gestures and your gaze. Bring a webcam and, if you like, a second ghost.

## A theremin for the afterlife

A theremin lets you shape pitch and volume without touching it. Spectral carries that idea into computer vision and gives each input a musical job. **Hand height sets pitch, hand shape selects chords and timbre, movement speed sets how hard a note strikes, and gaze places the sound in stereo.** Spreading your hands also changes volume and reverb. Since your eyes control pan, both hands stay free to play and shape the notes.

The app’s normal flow is click-free, from the open-palm launch through gaze calibration and performance. The browser may still ask for camera permission or require a one-time input to enable sound. If you’ve misplaced your corporeal form, ask a living bandmate to handle the paperwork.

## How to play

1. Open the [live demo](https://alanjacob387.github.io/spectral/) on a computer with a webcam and allow camera access.
2. Raise either open palm and hold it for about a second. The séance begins when the progress bar fills.
3. Fit your face into the on-screen outline and follow the nine lights with your eyes. The lights advance on their own.
4. Close your right hand to sound a note, then open it to release. Look left and right to hear the sound move. If the browser blocks audio, press any key or tap the sound prompt once.

| Gesture | What you control |
| --- | --- |
| Raise or lower your right hand | Choose a higher or lower pitch. Move it faster as you close your fist to strike harder. |
| Show 1, 2, or 3 fingers on your right hand, then close it | Select a single note, a minor chord, or a major chord, respectively. |
| Show 1–4 fingers on your left hand | Choose **Drift** (slow synth pad), **Haunt** (glassy FM bells), **Knock** (woody percussion), or **Wail** (a sliding, theremin-like voice). |
| Move your left hand up or down, or side to side | Adjust brightness or shift the octave, respectively. |
| Close your left hand or pinch thumb and index finger | Hold a note with a fist, or toggle the arpeggiator with a pinch. |
| Spread your hands apart | Increase volume and reverb. A bigger haunting needs a bigger room. |
| Look left or right | Pan the sound across the stereo field. |
| Bring two closed fists together | Silence your part. You may now leave dramatically. |

Try **Drift** first. Sustain a low chord, then look slowly from one side of the screen to the other. Headphones make the stereo movement easier to hear.

## Duet mode

Two ghosts can play side by side in front of the same webcam. Leave space between you and keep both players’ hands in frame. Spectral looks for three or four visible hands split into two groups and automatically opens a second player lane. Each player can choose a voice and play their own part. Both share the calibrated player’s gaze for stereo panning, so one player can steer the duet while both keep playing.

**Try this duet:** One ghost holds a low **Drift** chord while the other taps out a **Knock** rhythm. Then the player controlling gaze can sweep both parts from left to right.

## Under the hood

- **Hand-shape recognition with MediaPipe Hand Landmarker.** Spectral converts webcam landmarks into finger counts, fist and pinch states, hand position, and movement speed. Smoothing and separate open and close thresholds help keep a small tracking wobble from retriggering a gesture.
- **Webcam eye tracking with WebGazer.** A custom calibration flow records eye samples against nine known screen locations as the player follows a moving target. Spectral maps horizontal gaze to stereo pan, smooths the movement, and eases back to center when the gaze signal drops out.
- **Two players from one camera feed.** Spectral splits hands at the largest horizontal gap when the groups are far enough apart. It matches each group to the nearest recent player position to preserve instrument settings as the performers move.
- **Real-time synthesis with Tone.js.** Each player has their own synth voices, filter, and gain. The audio engine maps hand height to notes in a pentatonic scale, builds chords, and routes both parts through shared delay and reverb. **Wail** is monophonic and slides between pitches.
- **Browser-based performance.** The app uses HTML, CSS, and JavaScript. An on-screen display shows each player’s voice, note, octave, and mode alongside the current stereo pan. Webcam frames are processed in the browser.

## Run locally

```sh
git clone https://github.com/AlanJacob387/spectral.git
cd spectral
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) and allow webcam access. The app has no build step. It loads libraries and model assets from the web, so keep an internet connection for startup.

## Next from the underworld

We’d like to experiment with mouth tracking. Opening your mouth could add vibrato or swell a sustained note while your hands play chords and your eyes steer the stereo field. We’ll need a few volunteer ghosts willing to open their mouths without saying “boo.”

Built by [Cindy Zhang](https://github.com/Cindyzzz616) and [Alan Jacob](https://github.com/AlanJacob387) for **Hack-or-Treat 2026**, hosted by UofTHacks.
